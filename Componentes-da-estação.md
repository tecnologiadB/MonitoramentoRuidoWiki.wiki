### Componentes

| Componente         | Tecnologia              | Responsabilidade Principal                                                                 |
|--------------------|-------------------------|--------------------------------------------------------------------------------------------|
| LabVIEW            | LabVIEW (NI)            | Aquisição de dados, controle do sonômetro, geração de `.bin`, `.xml` e acionamento de executáveis. |
| SoftwareEnvio      | C# (.NET)               | Monitorar arquivos gerados pelo LabVIEW, tratar medições, converter áudio e enviar via REST/MQTT. |
| SoftwareExportacao | C#                      | Exportar relatórios/dados do sonômetro, gerar XML/JSON normalizado.                       |
| VaisalaConfigure   | Python                  | Configuração automatizada dos sensores Vaisala via porta serial/USB.                      |


### Visão de Fluxo End-to-End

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

### Instalador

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


