# Revisão Arquitetural e Clean Code — *Service de Envio* (C#)

> Projeto analisado: `SoftwareEnvio/labview_cSharp`  
> Componentes principais relacionados a envio: `MQTTRest/MQTTUploads.cs`, `MQTTRest/RestUploads.cs`, `Azure/AzureUploads.cs`, `Azure/BlobUploads.cs`, utilitários (`Utils/LogWriter.cs`, `Utils/HardwareMonitor.cs`) e modelo de mensagens (`Mensagens/Minuto.cs`, `Mensagens/Segundo.cs`).  
> **Objetivo:** propor melhorias arquiteturais, padrões, boas práticas de código e operação em produção.

---

## 1) Diagnóstico

- **Acoplamento elevado** entre código de orquestração (leitura de filas/arquivos), lógica de domínio (montagem das mensagens) e infra (REST, MQTT, Azure Blob).  
- **Seleção de método de envio em runtime** (REST/MQTT/Azure) feita de forma imperativa; faltam **Strategy/Factory** para isolar políticas de envio.  
- **Tratamento de erros** disperso; há exceções customizadas (ex.: `TokenExpiration`) mas sem uma **política de resiliência** consistente (retries, backoff, circuit breaker).  
- **I/O de arquivos** e processamento potencialmente longos rodando no **thread pool** sem controle de **backpressure** ou **limites de paralelismo**.  
- **Logging** manual e textual; faltam **logs estruturados**, **correlação**, e **telemetria** (métricas/traces).  
- **Configuração** lida via INI e `App.config`; faltam **opções tipadas**, **validação**, e **segredos externos** (ex.: Key Vault).  
- **Modelos de mensagem** misturam DTOs e regras; faltam **contratos** e **validação de schema**.  
- **Testabilidade** reduzida por **estáticos** e ausência de **DI/Interfaces**.

---

## 2) Arquitetura proposta (alto nível)

```
labview_cSharp
├─ Application
│  ├─ Orchestrators (ex.: FileQueueOrchestrator, MessagePump)
│  ├─ Services (ex.: IAudioPipeline, IMinuteAggregator)
│  └─ Contracts (DTOs e comandos)
├─ Domain
│  ├─ Entities/ValueObjects (ex.: Medicao, Spectrum)
│  ├─ Policies (ex.: Regras de agregação/validação)
│  └─ Events (ex.: MinutoGeradoEvent)
├─ Infrastructure
│  ├─ Messaging
│  │  ├─ MQTT (IMqttClient, MqttClientImpl)
│  │  └─ REST (IRestClient, RestClientImpl)
│  ├─ Storage (IAudioStorage → AzureBlobStorage)
│  ├─ Auth (ITokenProvider → OAuth/JWT)
│  └─ Monitoring (ILogging, IMetrics, ITracing)
└─ Bootstrap
   └─ Composition Root (DI, config, wiring)
```

**Padrões-chave**:  
- **Strategy** para escolher o método de envio (REST/MQTT/Azure) sem `ifs` espalhados.  
- **Factory/Abstract Factory** para construir `ISendClient` conforme config.  
- **Template Method / Pipeline** para o fluxo: *Ler ➜ Validar ➜ Enriquecer ➜ Persistir ➜ Enviar*.  
- **CQRS leve**: comandos de envio separados de consultas/monitoramento.  
- **Adapter** para encapsular bibliotecas externas (MQTTnet, RestSharp).

---

## 3) Contratos e DI (exemplo de interfaces)

```csharp
public interface IMessageSender
{
    Task SendAsync(MedicaoMinuto payload, CancellationToken ct);
}

public interface IAudioStorage
{
    Task<Uri> UploadAsync(string path, string contentType, CancellationToken ct);
}

public interface ITokenProvider
{
    Task<string> GetAccessTokenAsync(CancellationToken ct);
}
```

**Injeção de dependência** via `Microsoft.Extensions.DependencyInjection` no *Composition Root* (ex.: `Program.cs`). Evitar `static` stateful (facilita testes).

---

## 4) Strategy para seleção do envio

```csharp
public enum SendMethod { Rest, Mqtt, Azure }

public sealed class SenderFactory
{
    private readonly IServiceProvider _sp;
    public SenderFactory(IServiceProvider sp) => _sp = sp;

    public IMessageSender Create(SendMethod method) => method switch
    {
        SendMethod.Rest  => _sp.GetRequiredService<RestMessageSender>(),
        SendMethod.Mqtt  => _sp.GetRequiredService<MqttMessageSender>(),
        SendMethod.Azure => _sp.GetRequiredService<AzureMessageSender>(),
        _ => throw new NotSupportedException()
    };
}
```

**Benefício:** `Program`/Orchestrator fica limpo; adicionar novos canais não toca código existente (**OCP**).

---

## 5) Resiliência (Polly)

Aplicar **retry com backoff exponencial**, **circuit breaker** e **time-outs** por operação:

```csharp
var retry = Policy
  .Handle<HttpRequestException>()
  .OrResult<HttpResponseMessage>(r => (int)r.StatusCode >= 500)
  .WaitAndRetryAsync(5, i => TimeSpan.FromSeconds(Math.pow(2, i)));

var breaker = Policy
  .Handle<HttpRequestException>()
  .CircuitBreakerAsync(handledEventsAllowedBeforeBreaking: 5,
                       durationOfBreak: TimeSpan.FromMinutes(1));

var resilientPolicy = Policy.WrapAsync(retry, breaker);
```

Para MQTT, re-conectar com **jitter** e **limites**; para Blob, tratar `429/5xx` e **idempotência** (re-upload seguro).

---

## 6) Backpressure e paralelismo controlado

- Usar **`Channel<T>`** (System.Threading.Channels) para enfileirar trabalho.  
- **Configurável**: tamanho do buffer, número de *workers*.  
- **Cancelamento** via `CancellationToken`.  
- **`SemaphoreSlim`** para limitar *uploads/envios* simultâneos.  

```csharp
var channel = Channel.CreateBounded<WorkItem>(capacity: 200);
var workers = Enumerable.Range(0, degreeOfParallelism)
    .Select(_ => Task.Run(() => WorkerAsync(channel.Reader, ct)));
```

---

## 7) Logging, métricas e tracing

- **Logs estruturados** (Serilog) com correlação (`CorrelationId`, `station`, `fileName`, `messageId`).  
- **OpenTelemetry** (Activity/TraceId) exportando para **Application Insights / Prometheus**.  
- **Níveis**: `Information` (eventos de negócio), `Debug` (diagnóstico), `Warning/Error` (falhas).  
- Evitar manipular arquivos de log manualmente (como em `LogWriter`); preferir **sink** confiável.

Exemplo Serilog:
```csharp
Log.Logger = new LoggerConfiguration()
  .Enrich.FromLogContext()
  .WriteTo.Console()
  .WriteTo.File("logs/envio-.log", rollingInterval: RollingInterval.Day)
  .CreateLogger();
```

---

## 8) Configuração segura e tipada

- Migrar de INI/App.config para **`IOptions<T>`** (JSON/YAML).  
- **Validação** de opções com `FluentValidation`/`DataAnnotations`.  
- **Segredos** (tokens, senhas) via **Azure Key Vault** ou variáveis de ambiente.  
- **Strong typing** evita `string.Replace("\"", "")` e parsing frágil.

```csharp
public sealed class EnvioOptions
{
    public SendMethod Method { get; init; }
    public string Broker { get; init; }
    public int Port { get; init; }
    public Uri RestEndpoint { get; init; }
    // ...
}
```

---

## 9) Modelagem de mensagens e validação

- Definir **DTOs imutáveis** para `Minuto`, `Segundo`, `Spectrum`.  
- **Versionar** contratos (`v1`, `v2`) e incluir `schemaVersion`.  
- **Validação** com `FluentValidation` e/ou **JSON Schema**; rejeitar/encaminhar para **fila de `dead-letter`**.

```csharp
public record MedicaoMinuto(string Id, DateTimeOffset Timestamp, float? VentoVelMed /*...*/);
```

---

## 10) Pipelines de áudio (Blob)

- Encapsular NAudio/LAME em serviço `IAudioPipeline`.  
- **Streams** (evitar buffers gigantes).  
- **MD5/ETag** para idempotência; nome de blob determinístico (ex.: `station/yyy/MM/dd/HH/mm/{hash}.mp3`).  
- **ContentType** correto e metadados úteis (station, duration, sha256).

---

## 11) Segurança

- **TLS 1.2+** obrigatório (REST/MQTT).  
- **Pinning** opcional do certificado do broker se aplicável.  
- **OAuth2/JWT** com `ITokenProvider` e **cache com expiração** (evita `TokenExpiration` via polling).  
- **Least privilege** em SAS/Blob, expiração curta e *renewal* automático.

---

## 12) Clean Code e SOLID (ações concretas)

1. **Remover estáticos** com estado (**SRP**, testabilidade).  
2. **Extrair métodos** longos e nomear por intenção.  
3. **Encapsular literais mágicos** em constantes/opções.  
4. **Async all the way**; evitar `Task.Run` para I/O.  
5. **Usar `await using`** para streams/clients descartáveis.  
6. **`ConfigureAwait(false)`** em libs.  
7. **Nullable reference types** e **analisadores** (`.editorconfig`, Roslyn analyzers).  
8. **SonarQube**/Quality Gates (mínimo 80% coverage em Application/Domain).

---

## 13) Observabilidade de negócio

- Métricas: `envio_sucesso_total`, `envio_falha_total`, `latencia_envio_ms`, `tamanho_audio_bytes`, `retries_total`.  
- Dimensões: `station`, `method`, `endpoint`, `status_code`.  
- Alarmes: taxa de falha > 3% por 5 min, latência p95 > X ms, fila/backlog > N itens.

---

## 14) Exemplo de *Orchestrator* enxuto

```csharp
public sealed class EnvioOrchestrator : BackgroundService
{
    private readonly SenderFactory _factory;
    private readonly IOptions<EnvioOptions> _opts;
    private readonly Channel<MedicaoMinuto> _channel;

    public EnvioOrchestrator(SenderFactory factory, IOptions<EnvioOptions> opts, Channel<MedicaoMinuto> channel)
      => (_factory, _opts, _channel) = (factory, opts, channel);

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        var sender = _factory.Create(_opts.Value.Method);
        await foreach (var m in _channel.Reader.ReadAllAsync(ct))
            await sender.SendAsync(m, ct);
    }
}
```

---

## 15) Testes

- **Unitários**: políticas de retry, serialização JSON, nomes de blobs, validações.  
- **Integração**: emuladores (Azurite), **MQTT broker** local, **WireMock** para REST.  
- **Contratos** (Pact) entre produtor/consumidor de API.  
- **Carga** (k6) com arquivos de áudio reais para validar throughput.

---

## 16) Operação e CI/CD

- **Pipelines** com `dotnet test`, **analisadores**, **SAST** (GL/ADO), **SBOM** e *vulnerability scanning*.  
- **Feature flags** para trocar método de envio sem deploy.  
- **Health checks** (`/health`, `/ready`) reportando broker/REST/Blob.  
- **Containers**: rodar como **worker** .NET (não WinForms), `USER` não-root, `readOnlyRootFs` quando possível.

---

## 17) Roadmap de refatoração (prático, em fases)

1. **Fase 1 — Fundamentos**
   - Introduzir **DI**, **Options** tipadas, **Serilog** e **Polly**.
   - Extrair `IMessageSender` (REST/MQTT/Azure) e `IAudioStorage`.
2. **Fase 2 — Fluxo**
   - Implementar **Channel** com backpressure; separar Orchestrator.
   - Adotar **DTOs imutáveis** + validação com `FluentValidation`.
3. **Fase 3 — Observabilidade/Segurança**
   - OpenTelemetry, métricas, health checks; segredos no **Key Vault**.
4. **Fase 4 — Testes e Hardening**
   - Suite unitária/integrada; cobertura; *load tests*; hardening de rede/TLS.

---

## 18) Checklist rápido (copiável)

- [ ] DI configurado (`ServiceCollection`) e remoção de *statics* stateful  
- [ ] `IMessageSender` + `SenderFactory` com Strategy  
- [ ] Retries/backoff/circuit breaker (Polly) por operação  
- [ ] Logs estruturados + correlação + métricas OTel  
- [ ] Options tipadas + validação + segredos externos  
- [ ] DTOs imutáveis + validação de contrato  
- [ ] Canal de processamento com limites e cancelamento  
- [ ] Testes (unit/integration/contract) + Quality Gate  
- [ ] Health checks + readiness/liveness  
- [ ] Nomes de blob determinísticos + idempotência

---

## 19) Observações específicas por arquivo

- **`MQTTUploads.cs`**: extrair cliente MQTT para `IMqttClientAdapter`; isolar reconexão com política de retry; medir *throughput* e *latência* por tópico.  
- **`RestUploads.cs`**: substituir `RestSharp` por `HttpClientFactory` + Polly; cabeçalhos padrão; *timeouts* explícitos; evitar strings literais com endpoints.  
- **`AzureUploads.cs` / `BlobUploads.cs`**: usar `Azure.Storage.Blobs` com `BlobClient` e `OpenReadAsync`/`UploadAsync` usando *streams*; validar `ContentType`/`MD5`.  
- **`LogWriter.cs`**: migrar para Serilog; remover manipulação manual de arquivo e *markers* (`<--`).  
- **`Mensagens/*.cs`**: separar DTOs de regras; adicionar `JsonPropertyName`/`JsonIgnoreCondition.WhenWritingNull` com `System.Text.Json` performático.

---

## 20) Resultado esperado

- Código **mais limpo e testável**, fácil de estender novos canais de envio.  
- **Menos incidentes** (retries/circuit breaker), **observável** (logs/metrics/traces) e **seguro** (TLS, Key Vault).  
- **Throughput estável** com **backpressure** e paralelismo controlado.