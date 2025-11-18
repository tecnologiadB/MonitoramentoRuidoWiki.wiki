# C4 Model - Sistema de Monitoramento de Ruido

## C4 - Level 1: System Context

```mermaid
flowchart TB

    classDef person fill:#fef3c7,stroke:#d97706,color:#111;
    classDef system fill:#e0f2fe,stroke:#0284c7,color:#111;
    classDef external fill:#f3e8ff,stroke:#7c3aed,color:#111;

    User[Usuario]:::person
    System[Monitoramento de Ruido]:::system
    CorporateSystem[Sistema Corporativo]:::external
    BackendServidor[Servidor Backend]:::external

    User --> System
    System --> BackendServidor
    System --> CorporateSystem
    BackendServidor --> User
```

## C4 - Level 2: Container View
```mermaid
flowchart TB
    classDef pc fill:#e0f2fe,stroke:#0284c7,color:#111;
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#111;
    classDef db fill:#f3e8ff,stroke:#7c3aed,color:#111;
    classDef web fill:#fee2e2,stroke:#dc2626,color:#111;

    subgraph EstacaoLocal [Estacao de Monitoramento Local]
        LV[LabVIEW]:::pc
        SE[SoftwareEnvio .NET]:::pc
        SX[SoftwareExportacao .NET]:::pc
        VC[VaisalaConfigure Python]:::pc
        MQTTLocal[MQTT Broker Local]:::pc
    end

    subgraph Backend [Servidor Central]
        API[API Backend .NET]:::backend
        DB[PostgreSQL]:::db
        Frontend[Portal Web PHP]:::web
    end

    LV --> SE
    LV --> SX
    LV --> VC

    SE --> MQTTLocal
    SE --> API

    SX --> API

    API --> DB
    Frontend --> API
```

## C4 - Level 3: Component View - Estacao Local

### Aplicação C# - Subscriber
```mermaid
flowchart TB
    SE[SoftwareEnvio]
    FileWatcher[Monitor de Arquivos]
    Validator[Validador]
    AudioProcessor[Processador de Audio]
    JsonMapper[Montador JSON]
    RestClient[Cliente REST]
    MqttClient[Cliente MQTT]
    Logger[Logger TXT]

    SE --> FileWatcher
    FileWatcher --> Validator
    Validator --> AudioProcessor
    AudioProcessor --> JsonMapper
    JsonMapper --> RestClient
    JsonMapper --> MqttClient
    RestClient --> Logger
    MqttClient --> Logger
```

### Aplicação C# - Sonômetro
```mermaid
flowchart TB
    SX[SoftwareExportacao]
    SDK[SDK Sonometro]
    XMLParser[Parser XML]
    JsonMapper2[Conversor JSON]
    RestClient2[Cliente REST]
    Logger2[Logger TXT]

    SX --> SDK
    SDK --> XMLParser
    XMLParser --> JsonMapper2
    JsonMapper2 --> RestClient2
    RestClient2 --> Logger2
```

### Aplicação python - Vaisala
```mermaid
flowchart TB
    VC[VaisalaConfigure]
    SerialScanner[Scanner Serial]
    SerialComm[Modulo Serial]
    ConfigMgr[Gerenciador Config]
    Logger3[Logger TXT]

    VC --> SerialScanner
    SerialScanner --> SerialComm
    SerialComm --> ConfigMgr
    ConfigMgr --> Logger3
    SerialComm --> Logger3
```

### C4 - Backend API
```mermaid
flowchart TB
    API[API Backend]
    Controller[Controller]
    Validator[Validador]
    Rules[Regras Negocio]
    Repository[Repository]
    DB[PostgreSQL]

    API --> Controller
    Controller --> Validator
    Validator --> Rules
    Rules --> Repository
    Repository --> DB
```

### C4 - Portal Web
```mermaid
flowchart TB
    Web[Portal Web]
    Auth[Autenticacao]
    Charts[Graficos]
    APIClient[Cliente API]

    Web --> Auth
    Web --> Charts
    Charts --> APIClient
    Auth --> APIClient
```