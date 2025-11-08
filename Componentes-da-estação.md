# ⚙️ Componentes do Sistema

| 🧩 **Componente**     | 🖥️ **Tecnologia** | 🧠 **Responsabilidade Principal** |
|------------------------|-------------------|----------------------------------|
| **LabVIEW**            | LabVIEW (NI)      | Aquisição de dados, controle do sonômetro, geração de arquivos `.bin`, `.xml`, e acionamento de executáveis. |
| **SoftwareEnvio**      | C# (.NET)         | Monitora arquivos gerados pelo LabVIEW, trata medições, converte áudio e envia via **REST/MQTT**. |
| **SoftwareExportacao** | C#                | Exporta relatórios/dados do sonômetro e gera **XML/JSON** normalizado. |
| **VaisalaConfigure**   | Python            | Configura automaticamente os sensores **Vaisala** via porta **serial/USB**. |

---

# 🔄 Visão de Fluxo End-to-End

```mermaid
sequenceDiagram
    autonumber
    participant S as 🌡️ Sensores (B&K / Vaisala)
    participant L as 🧩 LabVIEW
    participant C1 as 📤 SoftwareEnvio (C#)
    participant C2 as 📊 SoftwareExportacao (C#)
    participant P as 🐍 VaisalaConfigure (Python)
    participant A as 🌐 API REST (.NET)
    participant M as 📡 MQTT Broker
    participant DB as 🗄️ PostgreSQL
    participant F as 💻 Frontend (PHP)

    S->>L: Envia medições acústicas e ambientais
    L->>L: Processa e grava arquivos (.bin / .xml / áudio)
    L->>C2: Executa exportarProj (geração XML / relatórios)
    L->>C1: Executa labview_cSharp (envio automático)
    L->>P: Executa configuração Vaisala (sob demanda)

    C1->>C1: Monitora arquivos, valida tamanho, converte áudio
    C1->>M: Publica mensagens MQTT (status sucesso / erro)
    C1->>A: POST /medicoes → JSON normalizado

    C2->>A: POST /relatorios → dados agregados

    A->>DB: Persiste medições e eventos
    F->>A: GET /medicoes e /relatorios → exibição em gráficos
```
---
# ⚙️ Estrutura do instalador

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
