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
