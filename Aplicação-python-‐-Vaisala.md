# Revisão Arquitetural e Clean Code — *Service do Vaisala* (C#)

> Baseado no artefato fornecido (`VaisalaConfigure/config.ini`). O ZIP não contém código-fonte `.cs`, `.csproj` ou `.sln`. A seguir, uma revisão especializada **focada no serviço que consome esse INI**, com recomendações de arquitetura, padrões, resiliência, segurança e operação — típicas de integrações **Vaisala (serial/telemetria)** + **Sonômetro** + persistência/streaming.

---

## 1) Diagnóstico do que o INI sugere

Observado no `config.ini`:
- **[Sonometro]**: conexão a equipamento (IP/usuário/senha/SN/CIC).
- **[Vaisala]**: leitura por porta serial (`COM3`) com taxas distintas de amostragem para **vento**, **PTU** (pressão/temperatura/umidade) e **chuva**.
- **[streamingDados]**, **[ConfigPadrão]**, **[PeriodoLimites]**, **[config Placa NI]**: parâmetros operacionais (armazenamento, limites de ruído, sensores de vento/chuva, períodos, canal NI).
- Valores numéricos usam **vírgula como separador decimal** (padrão pt-BR), e há **segredos em texto plano** (user/senha).

**Riscos imediatos:**
- **Segurança:** credenciais em INI (`user`/`senha`) e possível exposição em logs/artefatos.
- **Robustez:** parsing sensível a cultura (`,` como decimal), risco de falhas intermitentes em **porta serial** e **tempo de leitura** sem *timeouts/retries* padronizados.
- **Operação:** parâmetros críticos sem **validação**/schema; mudanças em runtime podem quebrar o serviço silenciosamente.
- **Acoplamento:** probabilidade de lógica de leitura de sensores + regras de negócio + I/O (banco/arquivo) num bloco monolítico.

---

## 2) Arquitetura alvo (limpa e testável)

```
VaisalaService
├─ Application
│  ├─ Orchestrators (VaisalaPolling, SonometroSync)
│  ├─ UseCases (PublicarMedidas, PersistirAmostras, CalcularIndicadores)
│  └─ Contracts (DTOs: VentoDto, PtuDto, ChuvaDto, NivelRuidoDto)
├─ Domain
│  ├─ Entities (Medida, JanelaTemporal, LimitesRuido, Periodo)
│  ├─ ValueObjects (VelocidadeVento, Direcao, UmidadeRelativa, Temperatura, Pressao, Chuva)
│  └─ Policies (Cálculo LAeq/LAmax, detecção de tonal/impulsivo, limites por período)
└─ Infrastructure
   ├─ Vaisala (IVaisalaGateway → SerialPort impl)
   ├─ Sonometro (ISonometroGateway → TCP/IP impl)
   ├─ Storage (ITelemetriaStore → DB/Blob/CSV)
   ├─ Streaming (IEventBus → MQTT/REST/gRPC)
   ├─ Config (IOptions<*> com provider de INI)
   └─ Observability (Logging/Metrics/Tracing)
```

**Padrões recomendados:** Adapter (gateways de dispositivo), Strategy (formato/algoritmo de cálculo), Factory (seleção de leitores), Pipeline (ingestão → validação → enrich → persistência/publicação), State (janela/período diurno/vespertino/noturno).

---

## 3) Configuração tipada + validação (evitar *magic strings*)

- Use `Microsoft.Extensions.Configuration` com **provider INI** + `Options` tipadas + **DataAnnotations/FluentValidation**.
- Centralize *binding* e validação na *Composition Root*.

```csharp
public sealed class SonometroOptions
{
    public bool Conectar { get; init; }
    public string Ip { get; init; } = "";
    public string User { get; init; } = "";
    public string Senha { get; init; } = "";
    public string Sn { get; init; } = "";
    public int Cic { get; init; }
}

public sealed class VaisalaOptions
{
    public bool Comunicacao { get; init; }
    public string Canal { get; init; } = "COM1";
    public TimeSpan TaxaVento { get; init; }   // ex: 60s
    public TimeSpan TaxaPTU { get; init; }     // ex: 12s
    public TimeSpan TaxaChuva { get; init; }   // ex: 12s
}
```
> **Dica:** converta `60,000000` do INI para `TimeSpan.FromSeconds(60)` usando **CultureInfo** apropriada.

Validação (exemplo):
```csharp
RuleFor(x => x.TaxaVento).GreaterThan(TimeSpan.FromSeconds(1)).LessThan(TimeSpan.FromMinutes(10));
RuleFor(x => x.Canal).NotEmpty().Matches(@"^COM\d+$");
```

---

## 4) Cultura e parsing (vírgula decimal)

- Leia numéricos com `CultureInfo("pt-BR")` **apenas na fronteira** (binding do INI).  
- **Dentro do domínio**, use tipos fortes (`TimeSpan`, `decimal`, `double`), evitando strings/números sem unidade.
- Ao serializar JSON para APIs/streaming, use `InvariantCulture` para estabilidade.

```csharp
var br = new CultureInfo("pt-BR");
var segundos = double.Parse(ini["Vaisala"]["taxaVendo"], NumberStyles.Float, br);
var taxaVento = TimeSpan.FromSeconds(segundos);
```

---

## 5) Gateway Serial robusto (IVaisalaGateway)

- Encapsule `System.IO.Ports.SerialPort` em `IVaisalaGateway` com **open/close idempotentes**, **timeouts**, **retries** com **Polly** e **CancellationToken**.
- Implemente **frame parsing** (linha/CRC) e **validação de pacote**.  
- Use **fila interna** (`Channel<T>`) para desacoplar leitura de processamento.

```csharp
public interface IVaisalaGateway
{
    Task OpenAsync(CancellationToken ct);
    IAsyncEnumerable<VaisalaFrame> ReadAsync(CancellationToken ct); // streaming
    Task CloseAsync();
}
```

**Resiliência sugerida:**
- Retry com *backoff* + *jitter* para `OpenAsync`.
- *Timeout* de leitura por frame; descarte/contabilize frames inválidos.
- Circuit breaker para falhas repetidas (alarme).
- Reabrir porta em falhas (com limites).

---

## 6) Orquestração por *Scheduler* interno

- Timers independentes para **vento**, **PTU** e **chuva** (valores do INI), usando `PeriodicTimer` ou *cron expression* simples.  
- Cada *timer* publica **comando** (ex.: `ColetarVento`) em `Channel<T>`; *workers* processam e persistem/publicam.
- Evite `Thread.Sleep`; use `await timer.WaitForNextTickAsync(ct)`.

---

## 7) Sonomêtro (TCP/IP) como Adapter

- Interface `ISonometroGateway` com operações de **calibração**, **medição** e **consulta de indicadores (LAeq/LAmax)**.  
- Padronize *timeouts*, *retries* e **tradução de erros** (ex.: `SonometerUnavailableException`).  
- Nunca exponha `user/senha` em logs; use **DelegatingHandler** ou `CredentialCache`.

---

## 8) Observabilidade (SRE)

- **Serilog** com correlação (`StationId`, `SerialPort`, `FrameType`, `Period`).
- **Métricas** Prometheus/AppInsights: `vaisala_frames_total`, `vaisala_invalid_frames_total`, `read_latency_ms`, `reconnects_total`, `sonometro_requests_total`, `export_latency_ms`.
- **Health Checks**: liveness (processo), readiness (porta aberta e resposta recente), degradations (alto % de frames inválidos).

---

## 9) Padrões de domínio (limites e períodos)

- Modele `Periodo` (diurno/vespertino/noturno) e **regras** com **Strategy**: seleciona limites de `ConfigPadrão`/`PeriodoLimites` pela hora atual e condição (vento/chuva).  
- Encapsule detecção de **ruído tonal** e **impulsivo** como estratégias configuráveis (feature flags).

---

## 10) Segurança

- **Remova credenciais do INI**: use **variáveis de ambiente**/Key Vault; mantenha apenas `UserRef`/`SecretRef` no INI.  
- **Mascarar** segredos em logs/erros.  
- Executar serviço com **privilégios mínimos**; restringir ACL do arquivo INI.  
- Assinar o binário e, se possível, usar **integridade do caminho** (AppLocker).

---

## 11) Persistência e idempotência

- Se escrever CSV/DB, use **nomes determinísticos** com *timestamp* UTC e **hash** do conteúdo para evitar duplicidades.  
- `ITelemetriaStore` assíncrono com *batching* e *backpressure* (limites de fila); `CancellationToken` em todo o caminho.

---

## 12) Clean Code (ações concretas)

1. **Remover `static` stateful**; injetar dependências via DI.
2. **Evitar literais mágicos** (e.g., `"COM3"`, `"taxaVendo"`); use **const/enums** e Options.
3. **Métodos curtos por intenção** (ex.: `TryParseFrame`, `MapToDto`, `ApplyPeriodLimits`).
4. **Tipos fortes** para unidades (ex.: `Angle`, `MetersPerSecond`).
5. **`await using`**/`using` em *IDisposable* (porta serial/streams).
6. **Tratamento de exceções** granular + logs com contexto e *correlation id*.
7. **Tests**: mocks de `IVaisalaGateway`/`ISonometroGateway`; *golden files* para frames reais.

---

## 13) Exemplo de Composition Root (.NET Worker)

```csharp
Host.CreateDefaultBuilder(args)
    .ConfigureAppConfiguration((ctx, cfg) =>
    {   cfg.addIniFile("config.ini", optional:false, reloadOnChange:true); })
    .ConfigureServices((ctx, services) =>
    {   services.AddOptions<SonometroOptions>().Bind(ctx.Configuration.GetSection("Sonometro")).ValidateDataAnnotations();
        services.AddOptions<VaisalaOptions>().Bind(ctx.Configuration.GetSection("Vaisala"));
        services.AddSingleton<IVaisalaGateway, SerialVaisalaGateway>();
        services.AddSingleton<ISonometroGateway, TcpSonometroGateway>();
        services.AddHostedService<VaisalaWorker>();
        services.AddLogging(b => b.AddSerilog());
    })
    .Build()
    .Run();
```

---

## 14) Testes e simulação

- Emule porta serial via **`com0com`** ou *loopback*; construa **frames de teste** com ruído/erros propositais.
- *Replay* de dados reais (PCAP/CSV) para testes de regressão.
- **Contract tests** para DTOs de telemetria exportados (schema JSON).

---

## 15) Checklist rápido (copiável)

- [ ] `Options` tipadas + validação para todas as seções do INI  
- [ ] Remoção de segredos do INI; uso de Key Vault/variáveis de ambiente  
- [ ] Gateways `IVaisalaGateway`/`ISonometroGateway` com *timeouts/retries* (Polly)  
- [ ] Orquestração com *timers* independentes + `Channel<T>` e *backpressure*  
- [ ] Logs estruturados + métricas + health checks  
- [ ] Parsing com `CultureInfo("pt-BR")` na borda; domínio invariável  
- [ ] Deteção de tonal/impulsivo como **Strategy** configurável  
- [ ] Persistência idempotente + nomes determinísticos  
- [ ] Testes com *mocks* + *replay* de frames reais  
- [ ] Execução com privilégios mínimos e ACL do INI restrita

---

### Resultado esperado

- Serviço **robusto e observável**, pronto para operar 24/7 com reconexão transparente e alarme rápido.
- **Código limpo e modular**, capaz de evoluir (novos sensores/formatos) sem *ripple effects*.
- **Segurança e compliance** melhoradas (segredos fora do INI, logs seguros).