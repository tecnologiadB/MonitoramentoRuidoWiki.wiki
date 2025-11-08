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



### SoftwareEnvio (C#)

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

### SoftwareExportacao (C#)

**Objetivo:** Exportar dados consolidados do sonometro usando SDK oficial.

**Responsabilidades:**

- Execucao agendada (ex.: 2x ao dia);
- Comunicacao com dispositivos B&K via bibliotecas especificas;
- Geracao de XML com medicoes detalhadas;
- Conversao XML → modelo interno → JSON;
- Envio via REST para a API ou escrita em diretorio monitorado;
- Geracao de logs de operacao (`traces.txt`).

---

### VaisalaConfigure (Python)

**Objetivo:** Configuracao padronizada dos sensores Vaisala.

**Comportamento:**

- Execucao sob demanda via LabVIEW;
- Deteccao de porta serial/USB;
- Envio de comandos de configuracao e calibracao;
- Escrita de parametros em `config.ini` para uso pelos demais componentes.