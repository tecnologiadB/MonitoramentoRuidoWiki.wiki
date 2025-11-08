# Sistema de Monitoramento de Ruído

## 1. Visão Geral

O **Sistema de Monitoramento de Ruído** realiza medições acústicas contínuas (por segundo e por minuto) em estações físicas equipadas com hardware industrial, microfones de precisão, estação meteorológica Vaisala e conectividade LTE.

O processamento local é realizado pelo **LabVIEW**, que coleta os dados dos equipamentos, aplica lógica de aquisição e gera arquivos binários (`.bin`) e outros artefatos (como `.xml` e arquivos de áudio). Esses arquivos são consumidos por aplicações auxiliares em **C#** e **Python**, responsáveis por:

- Conversão e normalização dos dados;
- Geração de arquivos de áudio comprimidos;
- Envio dos dados para APIs REST;
- Publicação em tópicos **MQTT**;
- Persistência em **PostgreSQL**;
- Disponibilização dos dados para o **frontend PHP**, que apresenta gráficos, relatórios e indicadores.

A solução é instalada em um **mini PC industrial** localizado na estação de monitoramento e pode integrar-se a ambientes de nuvem ou data centers do cliente.

---

## 2. Componentes Principais

| Componente         | Tecnologia              | Responsabilidade Principal                                                                 |
|--------------------|-------------------------|--------------------------------------------------------------------------------------------|
| LabVIEW            | LabVIEW (NI)            | Aquisição de dados, controle do sonômetro, geração de `.bin`, `.xml` e acionamento de executáveis. |
| SoftwareEnvio      | C# (.NET)               | Monitorar arquivos gerados pelo LabVIEW, tratar medições, converter áudio e enviar via REST/MQTT. |
| SoftwareExportacao | C#                      | Exportar relatórios/dados do sonômetro, gerar XML/JSON normalizado.                       |
| VaisalaConfigure   | Python                  | Configuração automatizada dos sensores Vaisala via porta serial/USB.                      |
| API Backend        | C# (.NET API)           | Receber medições via REST, validar e persistir dados em PostgreSQL.                       |
| Mensageria         | MQTT (NanoMQ/Mosquitto) | Canal assíncrono de distribuição das medições.                                            |
| Frontend Web       | PHP                     | Visualização de dados, gráficos, relatórios e dashboards.                                 |
| Banco de Dados     | PostgreSQL              | Armazenamento histórico de medições, eventos e metadados.                                 |

---

## 3. Arquitetura Geral (Mermaid)

### 3.1 Visão de Conexão dos Componentes

```mermaid
flowchart LR
    classDef modulo fill:#E0F2FE,stroke:#0284C7,stroke-width:1px,color:#111;
    classDef backend fill:#DCFCE7,stroke:#16A34A,stroke-width:1px,color:#111;
    classDef sensor fill:#FEF3C7,stroke:#D97706,stroke-width:1px,color:#111;
    classDef infra fill:#F3E8FF,stroke:#7C3AED,stroke-width:1px,color:#111;
    classDef frontend fill:#FEE2E2,stroke:#DC2626,stroke-width:1px,color:#111;

    S(Sensores de Ruido / Sonometro / Vaisala):::sensor
    LV(LabVIEW):::modulo
    SE(SoftwareEnvio - C#):::modulo
    SX(SoftwareExportacao - C#):::modulo
    VC(VaisalaConfigure - Python):::modulo
    API(API .NET / REST):::backend
    MQ(MQTT Broker - NanoMQ):::backend
    DB[(PostgreSQL)]:::infra
    WEB(Frontend PHP):::frontend

    S --> LV
    LV -->|Gera .bin/.xml/audio| SE
    LV -->|Exporta dados| SX
    LV -->|Chama configuracao| VC
    SE -->|Envia JSON via REST| API
    SE -->|Publica topicos| MQ
    SX -->|Envia dados normalizados| API
    API -->|Persiste medicoes| DB
    MQ -->|Streaming / Integracoes| API
    WEB -->|Consulta dados| API
```

### 3.2 Visão de Fluxo End-to-End

```mermaid
sequenceDiagram
    participant S as Sensores (B&K/Vaisala)
    participant L as LabVIEW
    participant C1 as SoftwareEnvio (C#)
    participant C2 as SoftwareExportacao (C#)
    participant P as VaisalaConfigure (Python)
    participant A as API REST (.NET)
    participant M as MQTT Broker
    participant DB as PostgreSQL
    participant F as Frontend PHP

    S->>L: Envia medicoes acusticas e ambientais
    L->>L: Processa e grava arquivos (.bin/.xml/audio)
    L->>C2: Executa exportarProj (exportacao XML/relatorios)
    L->>C1: Executa labview_cSharp (envio automatico)
    L->>P: Executa configuracao Vaisala (sob demanda)

    C1->>C1: Monitora arquivos, valida tamanho, converte audio
    C1->>M: Publica mensagens MQTT (sucesso/erro)
    C1->>A: POST /medicoes (JSON normalizado)

    C2->>A: POST /medicoes ou /relatorios (dados agregados)

    A->>DB: Persiste dados de medicoes e eventos
    F->>A: GET /medicoes e /relatorios para exibicao em graficos
```

---

## 4. Estrutura do Instalador

Extrato simplificado com base em `estrutura_completa.txt`:

```text
C:.
├── EstacaoRuido.exe              # Aplicacao principal (launcher)
├── EstacaoRuido.ini / config.ini # Configuracoes gerais
├── ConfiguradorVaisala/
│   └── VaisalaConfig.exe         # Configuracao sensores Vaisala (Python empacotado)
├── Envio/
│   ├── labview_cSharp.exe        # SoftwareEnvio (C#)
│   ├── audio.json / period.json  # Configuracao de audio e periodos
│   ├── *.dll                     # MQTTnet, NAudio, RestSharp, Azure, etc.
│   └── Log/
│       ├── LogMQTTUpload.txt
│       └── LogRestUpload.txt
├── Exportacao/
│   ├── exportarProj.exe          # SoftwareExportacao (C#)
│   ├── bibliotecas B&K / SDK 2250
│   └── traces.txt
├── LAME/
│   └── lame.exe / lame_enc.dll   # Conversao MP3
├── Instaladores/
│   ├── dotnet-sdk-8.x
│   ├── windowsdesktop-runtime
│   └── drivers e ferramentas
└── Log/                          # Logs adicionais
```

---

## 5. Detalhamento por Sistema

### 5.1 LabVIEW

**Funcoes principais**

- Interface de configuracao e operacao da estacao;
- Controle do sonometro e sensores;
- Geracao de arquivos binarios (`file.bin`) e de audio (`.wav`);
- Registro de caminho dos arquivos e parametros em estruturas lidas pelas aplicacoes C#;
- Disparo dos executaveis:
  - `labview_cSharp.exe` (SoftwareEnvio);
  - `exportarProj.exe` (SoftwareExportacao);
  - `VaisalaConfig.exe` (VaisalaConfigure), quando necessario.

---

### 5.2 SoftwareEnvio (C#)

**Objetivo:** Automatizar o envio das medicoes para o backend de forma confiavel.

**Responsabilidades:**

1. **Monitoramento**
   - Observa arquivo(s) de mensagens (`Mensagem.bin` ou equivalente) e pastas configuradas;
   - Executa em intervalo configuravel (ex.: 20 segundos);
   - Ignora arquivos vazios.

2. **Mapeamento e Validacao**
   - Le o conteudo do arquivo;
   - Converte para objetos de dominio (medicao, estacao, parametros);
   - Aplica regras de negocio (faixas validas, obrigatoriedade de campos);
   - Direciona registros invalidos para log/erro.

3. **Tratamento de Audio**
   - Localiza arquivos `.wav` associados;
   - Converte para `.mp3` usando LAME/NAudio;
   - Gera `base64` para envio quando necessario.

4. **Envio REST**
   - Constrói JSON de medicao conforme contrato da API;
   - Realiza `POST /medicoes`;
   - Implementa tratamento de resposta e retentativas quando aplicavel.

5. **Envio MQTT**
   - Publica eventos em topicos, por exemplo:
     - `estacao/{id}/medicao/sucesso`
     - `estacao/{id}/medicao/erro`
   - Permite integracoes em tempo real e monitoramento.

6. **Limpeza e Logs**
   - Apos sucesso, marca/limpa dados processados;
   - Em falha, registra em arquivos de log (`LogMQTTUpload.txt`, `LogRestUpload.txt`).

---

### 5.3 SoftwareExportacao (C#)

**Objetivo:** Exportar dados consolidados do sonometro usando SDK oficial.

**Responsabilidades:**

- Execucao agendada (ex.: 2x ao dia);
- Comunicacao com dispositivos B&K via bibliotecas especificas;
- Geracao de XML com medicoes detalhadas;
- Conversao XML → modelo interno → JSON;
- Envio via REST para a API ou escrita em diretorio monitorado;
- Geracao de logs de operacao (`traces.txt`).

---

### 5.4 VaisalaConfigure (Python)

**Objetivo:** Configuracao padronizada dos sensores Vaisala.

**Comportamento:**

- Execucao sob demanda via LabVIEW;
- Deteccao de porta serial/USB;
- Envio de comandos de configuracao e calibracao;
- Escrita de parametros em `config.ini` para uso pelos demais componentes.

---

### 5.5 API Backend (.NET)

**Objetivo:** Ser o ponto central de recepcao e exposicao dos dados.

**Funcoes:**

- Validar e processar medicoes recebidas via REST;
- Persistir dados em PostgreSQL;
- Disponibilizar endpoints de consulta para o frontend e integracoes externas;
- Monitorar integridade via endpoint `/status`.

---

### 5.6 Mensageria MQTT

**Objetivo:** Oferecer canal leve e assincrono para eventos de medicao e alerta.

**Boas praticas sugeridas:**

- Topicos:
  - `estacoes/{id}/medicoes`
  - `estacoes/{id}/erros`
  - `estacoes/{id}/status`
- Autenticacao e TLS quando publicado fora da rede local;
- Possibilidade de consumidores adicionais (integracao com Azure, sistemas legados, etc.).

---

### 5.7 Frontend PHP

**Objetivo:** Visualizacao em tempo real e analitica basica.

**Responsabilidades:**

- Consultar APIs (`/medicoes`, `/relatorios`, `/status`);
- Exibir graficos de niveis de ruido, series historicas e alarmes;
- Permitir filtros por estacao, periodo e tipo de metrica.

---

## 6. OpenAPI (YAML) - Exemplo de Especificacao

```yaml
openapi: 3.0.3
info:
  title: API de Monitoramento de Ruido
  version: 1.0.0
  description: >
    API responsavel por receber, validar, armazenar e disponibilizar medicoes acusticas
    provenientes das estacoes de monitoramento de ruido.
servers:
  - url: https://api.monitoramento.local/v1
    description: Ambiente de producao (exemplo)
  - url: https://api-hml.monitoramento.local/v1
    description: Ambiente de homologacao (exemplo)

paths:
  /medicoes:
    post:
      summary: Recebe uma medicao ou lote de medicoes da estacao
      operationId: enviarMedicoes
      requestBody:
        required: true
        content:
          application/json:
            schema:
              oneOf:
                - $ref: '#/components/schemas/Medicao'
                - type: array
                  items:
                    $ref: '#/components/schemas/Medicao'
      responses:
        '200':
          description: Medicoes recebidas e processadas com sucesso.
        '400':
          description: Erro de validacao dos dados.
        '500':
          description: Erro interno ao processar a requisicao.

  /medicoes/{idEstacao}:
    get:
      summary: Lista medicoes por estacao
      operationId: listarMedicoesPorEstacao
      parameters:
        - name: idEstacao
          in: path
          required: true
          schema:
            type: string
        - name: dataInicio
          in: query
          required: false
          schema:
            type: string
            format: date-time
        - name: dataFim
          in: query
          required: false
          schema:
            type: string
            format: date-time
      responses:
        '200':
          description: Lista de medicoes.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Medicao'
        '404':
          description: Estacao nao encontrada.

  /relatorios:
    get:
      summary: Retorna informacoes consolidadas de medicoes
      operationId: obterRelatorios
      parameters:
        - name: tipo
          in: query
          schema:
            type: string
            enum: [diario, semanal, mensal]
      responses:
        '200':
          description: Dados consolidados de medicoes.
        '500':
          description: Erro interno.

  /status:
    get:
      summary: Status da API e das integracoes principais
      operationId: obterStatus
      responses:
        '200':
          description: API operacional.
        '503':
          description: Indisponibilidade parcial ou geral.

components:
  schemas:
    Medicao:
      type: object
      required:
        - idEstacao
        - timestamp
        - nivelRuido
      properties:
        idEstacao:
          type: string
          description: Identificador unico da estacao.
        timestamp:
          type: string
          format: date-time
        nivelRuido:
          type: number
          format: float
          description: Nivel de ruido (ex.: Leq, dB(A)).
        temperatura:
          type: number
          format: float
          nullable: true
        umidade:
          type: number
          format: float
          nullable: true
        pressao:
          type: number
          format: float
          nullable: true
        latitude:
          type: number
          format: float
          nullable: true
        longitude:
          type: number
          format: float
          nullable: true
        arquivoAudioBase64:
          type: string
          description: Conteudo de audio MP3 codificado em base64, quando aplicavel.
          nullable: true
        origemMensagem:
          type: string
          description: Origem (REST, MQTT, Exportacao).
          nullable: true
        metadados:
          type: object
          additionalProperties: true
          nullable: true
```

---

## 7. Diagramas de Fluxo (Somente Mermaid)

### 7.1 Fluxo Geral (Estacao → Backend → Frontend)

```mermaid
flowchart LR
    subgraph Estacao_Local
        LV(LabVIEW)
        SE(SoftwareEnvio)
        SX(SoftwareExportacao)
        VC(VaisalaConfigure)
    end

    subgraph Backend
        API(API .NET)
        MQ(MQTT Broker)
        DB[(PostgreSQL)]
    end

    subgraph Portal
        WEB(Frontend PHP)
    end

    LV --> SE
    LV --> SX
    LV --> VC

    SE -->|POST /medicoes| API
    SE -->|Publish MQTT| MQ
    SX -->|POST dados| API

    API --> DB
    MQ --> API

    WEB -->|GET /medicoes, /relatorios| API
```

### 7.2 Fluxo do SoftwareEnvio (Detalhado)

```mermaid
flowchart TD
    A[Inicio - Ciclo de verificacao] --> B{Arquivo .bin alterado?}
    B -- Nao --> Z[Fim do ciclo / Aguardar proximo intervalo]
    B -- Sim --> C{Tamanho maior que 0 bytes?}
    C -- Nao --> Z
    C -- Sim --> D[Ler registros do arquivo]
    D --> E{Validacao ok?}
    E -- Nao --> E1[Registrar erro de validacao e publicar MQTT erro] --> Z
    E -- Sim --> F[Localizar arquivos wav relacionados]
    F --> G[Converter wav para mp3]
    G --> H[Gerar base64 do audio se necessario]
    H --> I[Montar JSON da medicao]
    I --> J[Enviar POST /medicoes]
    J --> K{HTTP 200?}
    K -- Nao --> K1[Registrar erro e publicar MQTT erro] --> Z
    K -- Sim --> L[Publicar MQTT sucesso]
    L --> M[Limpar ou marcar dados processados]
    M --> Z[Fim do ciclo]
```

---

## 8. Recomendações Arquiteturais

1. **Escalabilidade & Resiliencia**
   - Introduzir fila local ou banco leve para garantir reenvio;
   - Considerar uso de IoT Edge / Service Bus / RabbitMQ como backbone.
2. **Observabilidade**
   - Centralizar logs em solucao como Grafana + Loki;
   - Coletar metricas para API, MQTT, falhas de envio.
3. **Versionamento & CI/CD**
   - Repositorios dedicados para cada componente;
   - Pipelines automatizados de build, testes e empacotamento.
4. **Seguranca**
   - TLS fim-a-fim (estacoes → API);
   - Autenticacao via API Key/JWT;
   - Controle de acesso no frontend.
5. **Documentacao Continua**
   - Publicar este `.md` na wiki do cliente;
   - Manter OpenAPI como referencia oficial do contrato de integracao.

---

Este arquivo foi ajustado para compatibilidade com renderizadores Mermaid comuns (incluindo ambientes mais restritivos), removendo quebras, caracteres especiais e sintaxes que poderiam causar erros.
