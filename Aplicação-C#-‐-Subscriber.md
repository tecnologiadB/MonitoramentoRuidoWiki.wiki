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
