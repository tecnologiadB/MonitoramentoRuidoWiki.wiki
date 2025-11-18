

A solução de monitoramento de ruído tem como objetivo coletar, processar e armazenar dados de medições sonoras obtidas em campo, garantindo que os valores capturados pelos sensores sejam transmitidos de forma confiável para o servidor central.
A solução possui 2 ambientes:



| Ambiente | Função / Responsabilidade |
|----------|----------------------------|
| **Estação de Monitoramento (Computador Industrial)** | Responsável pela aquisição dos dados, execução das aplicações locais e comunicação com os sensores e instrumentos de medição. |
| **Servidor On-Premises** | Responsável por receber, armazenar e disponibilizar os dados coletados para visualização via website e integração com outros sistemas. |



1. ## 🌐 Diagrama de Componentes — Ambientes Industrial e On-Premises

```mermaid
graph LR
    %% =======================
    %% AMBIENTE 1: COMPUTADOR INDUSTRIAL
    %% =======================
    subgraph PC Industrial

        LV[LabView]
        FileBin[(file.bin)]
        MsgBin[(mensagem.bin)]
        PubApp[C# - Publisher]

        %% Fluxo principal
        LV -->|Escreve| FileBin
        LV -->|Escreve| MsgBin
        FileBin -->|Leitura| PubApp
        MsgBin -->|Leitura| PubApp

        %% Isolamento das configuracoes
        subgraph -
            CfgSono[C# - Config Sonometro]
            CfgVaisala[Python - Config Vaisala]
        end

        %% Execucoes auxiliares
        LV -->|Executa| CfgSono
        LV -->|Executa| CfgVaisala
        CfgSono -->|Retorna diretório do XML | LV
    end

    %% =======================
    %% AMBIENTE 2: ON-PREMISES
    %% =======================
    subgraph OnPrem [Ambiente dB - On-Premises]
        Backend[C# - Backend]
        NanoMQ[(NanoMQ - Broker MQTT)]
        DB[(SGBD PostgreSQL)]
        Site[Website]

        %% Comunicacao entre Publisher e Backend
        PubApp -->|HTTPS| Backend

        %% MQTT Publish/Subscribe
        PubApp -->|MQTT-PUB| NanoMQ
        Backend -->|MQTT-SUB| NanoMQ

        %% Conexao com Banco de Dados
        Backend -->|JDBC| DB

        %% Comunicacao Website <-> Backend
        Site <--> |WebSocket| Backend
    end
```  
## 💡 2. Descrição dos Componentes

| **Componente** | **Descrição** |
|-----------------|----------------|
| **LabView** | Plataforma de programação gráfica usada para **aquisição e controle dos dispositivos de medição**. Responsável por coletar e processos dados, também por executar aplicações auxiliares para configurações dos dispositivos. |
| **mensagem.bin** | Arquivo binário gerado pelo LabView contendo os **objetos de medições** (valores sonoros e metadados) a serem enviados ao servidor. |
| **file.bin** | Arquivo binário gerado pelo LabView com os **diretórios e referências dos arquivos associados às medições. |** 
| **C# - Publisher** | Aplicação responsável por **ler os arquivos binários**, realizar **transformação dos dados** (parse e normalização) e **enviar as informações ao servidor** via HTTPS e MQTT. |
| **C# - Config Sonometro** | Aplicação responsável por **configurar o Sonômetro**, enviar comandos de calibração e solicitar geraração do **XML com as leituras do equipamento**. |
| **Python - Config Vaisala** | Aplicação responsável pela **configuração e calibração do dispositivo Vaisala**, utilizado para medir variáveis ambientais como temperatura, umidade e pressão. |
| **C# - Backend** | Serviço backend hospedado no servidor on-premises que **recebe e processa os dados enviados pelo Publisher**, armazena-os no banco de dados e expõe endpoints e WebSockets para o website. |
| **NanoMQ - Broker MQTT** | Serviço de **mensageria MQTT** responsável por **encaminhar eventos** entre o Publisher e o Backend, garantindo **desacoplamento e resiliência** nas comunicações. |
| **SGBD PostgreSQL** | Banco de dados relacional utilizado para **armazenar os valores de medição**, metadados e histórico de comunicação. |
| **Website** | Aplicação web utilizada para **visualização em tempo real e análise histórica** das medições coletadas. |


## 🔄 3. Fluxo de Dados

1. **Coleta de dados (LabView)**  
   O LabView se comunica com os dispositivos de monitoramento, realizando leituras contínuas das medições.  
   Os valores capturados são gravados em dois arquivos binários:  
   - `file.bin` → contém metadados e caminhos de gravação.  
   - `mensagem.bin` → contém os valores de ruído (dB) e parâmetros técnicos.


2. **Publicação de Dados (C# - Publisher)**  
   O Publisher monitora os arquivos binários gerados pelo LabView.  
   Ao detectar novas medições, ele realiza o **parse**, normaliza as informações e as envia para o **Backend**:  
   - via **HTTPS (REST)** — para persistência síncrona.  
   - via **MQTT (NanoMQ)** — para comunicação assíncrona e integração em tempo real.
   - via **Abstração do cliente** - para envio dos dados para um servidor do cliente (Caso vale)

3. **Processamento e Armazenamento (Servidor On-Premises)**  
   O **Backend** recebe as mensagens publicadas e grava os dados processados no **banco de dados PostgreSQL** através de uma conexão JDBC.  
   O **NanoMQ** atua como intermediário entre Publisher e Backend, assegurando **entrega garantida** e **resiliência a falhas**.

5. **Visualização e Consumo (Website)**  
   O **Website** consome as informações via **WebSocket**, permitindo atualização em tempo real das medições.  
   Usuários podem acessar gráficos, históricos e indicadores de níveis de ruído diretamente pela interface web.

