# 🚀 **SoftwareEnvio (C#)**  

> Sistema responsável por automatizar o **envio das medições** ao backend de forma **confiável, rastreável e resiliente**.  
> Atua como elo entre o **LabVIEW** (coleta) e a **API REST/MQTT** (backend).

---

## 🎯 **Objetivo**

Automatizar o envio das medições para o backend, garantindo confiabilidade, validação e registro de erros.

---

## ⚙️ **Responsabilidades Principais**

### 1️⃣ **Monitoramento**
- Observa arquivos de mensagens (`Mensagem.bin` ou equivalentes) e diretórios configurados.  
- Executa em intervalo configurável (ex.: **20 segundos**).  
- Ignora arquivos vazios ou incompletos.

---

### 2️⃣ **Mapeamento e Validação**
- Lê o conteúdo dos arquivos binários.  
- Converte em **objetos de domínio** (medição, estação, parâmetros).  
- Aplica **regras de negócio** (faixas válidas, obrigatoriedade de campos).  
- Registros inválidos são direcionados para **log/erro**.

---

### 3️⃣ **Tratamento de Áudio**
- Localiza arquivos `.wav` associados às medições.  
- Converte para `.mp3` usando **LAME/NAudio**.  
- Gera **Base64** para envio embutido quando necessário.

---

### 4️⃣ **Envio REST**
- Constrói **JSON de medição** conforme o contrato da API.  
- Executa `POST /medicoes`.  
- Implementa **tratamento de resposta** e **retentativas automáticas**.

---

### 5️⃣ **Envio MQTT**
- Publica eventos em tópicos para integração em tempo real:
- Facilita o **monitoramento remoto** das transmissões.

---

### 6️⃣ **Limpeza e Logs**
- Após sucesso, marca ou remove dados processados.  
- Em falha, registra logs:
  - `LogMQTTUpload.txt`  
  - `LogRestUpload.txt`  

---

# 🔄 **Fluxo Detalhado — SoftwareEnvio**

```mermaid
    A[🏁 Início - Ciclo de verificação] --> B{Arquivo .bin alterado?}
    B -- ❌ Não --> Z[Fim do ciclo / Aguardar próximo intervalo]
    B -- ✅ Sim --> C{Tamanho > 0 bytes?}
    C -- ❌ Não --> Z
    C -- ✅ Sim --> D[Ler registros do arquivo]
    D --> E{✔️ Validação OK?}
    E -- ❌ Não --> E1[Registrar erro de validação<br/>Gravar em Log.txt] --> Z
    E -- ✅ Sim --> F[Localizar arquivos WAV relacionados]
    F --> G[Converter WAV para MP3]
    G --> H[Gerar Base64 do áudio se necessário]
    H --> I[Montar JSON da medição]
    I --> J{📊 Tipo de medição?}
    J -- 🕒 Minuto/Segundo --> JM[Publicar no MQTT (tópico de medição em tempo real)]
    J -- ⏱️ Período --> JP[Enviar POST /medicoes para API REST]
    JM --> L[Gravar status em Log.txt]
    JP --> K{HTTP 200 OK?}
    K -- ❌ Não --> K1[Registrar erro no Log.txt] --> Z
    K -- ✅ Sim --> L[Registrar sucesso no Log.txt]
    L --> M[Limpar ou marcar dados processados]
    M --> Z[✅ Fim do ciclo]
