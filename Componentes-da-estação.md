# ⚙️ Componentes do Sistema

| 🧩 **Componente**     | 🖥️ **Tecnologia** | 🧠 **Responsabilidade Principal** |
|------------------------|-------------------|----------------------------------|
| **LabVIEW**            | LabVIEW (NI)      | Aquisição de dados, controle do sonômetro, geração de arquivos `.bin`, `.xml`, e acionamento de executáveis. |
| **SoftwareEnvio**      | C# (.NET)         | Monitora arquivos gerados pelo LabVIEW, trata medições, converte áudio e envia via **REST/MQTT**. |
| **SoftwareExportacao** | C#                | Exporta relatórios/dados do sonômetro e gera **XML/JSON** normalizado. |
| **VaisalaConfigure**   | Python            | Configura automaticamente os sensores **Vaisala** via porta **serial/USB**. |

---

# 🔄 Diagrama de sequência - Coleta de dados

```mermaid
sequenceDiagram
    participant V as Vaisala
    participant M as Microfone
    participant S as Sonômetro
    participant NI as Placas NI
    participant L as LabView

    V ->> L: Envia dados meteorológicos
    M ->> S: Envia sinais elétricos
    M ->> NI: Envia sinais elétricos
    S ->> L: Gera parâmetros acústicos
    NI ->> L: Digitaliza sinal
```

# 🔄 Diagrama de sequência - Configuração de equipamentos

```mermaid
sequenceDiagram
    participant L as LabView
    participant CS as CSharp-Sonômetro
    participant S as Sonômetro
    participant PY as Python-Vaisala
    participant V as Vaisala

    L ->> CS: Executa 
    CS ->> S: Aplica configuração

    L ->> PY: Executa 
    PY ->> V: Aplica configuração
```

# 🔄 Diagrama de sequência - Processamento de dados

```mermaid
sequenceDiagram
    participant L as LabView
    participant AB as ArquivosBin
    participant CS as CSharp-Envio
    participant API as Servidor


    L ->> AB: Escreve arquivos binários
    CS ->> AB: Lê arquivos binários

    CS ->> API: Envia dados via API
    CS ->> API: Envia dados via MQTT
```
# 🔄 Diagrama de sequência - Geração de relatório

```mermaid
sequenceDiagram
    participant L as LabView
    participant CS as Csharp-Sonômetro
    participant AB as ArquivosBin

    L ->> CS: Executa Csharp-Sonômetro
    CS -->> L: Retorna diretório
    L ->> AB: Escreve diretório em ArquivosBin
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
