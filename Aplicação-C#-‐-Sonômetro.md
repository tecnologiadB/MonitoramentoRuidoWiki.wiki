### SoftwareExportacao (C#)

**Objetivo:** Exportar dados consolidados do sonometro usando SDK oficial.

**Responsabilidades:**

- Execucao agendada (ex.: 2x ao dia);
- Comunicacao com dispositivos B&K via bibliotecas especificas;
- Geracao de XML com medicoes detalhadas;
- Conversao XML → modelo interno → JSON;
- Envio via REST para a API ou escrita em diretorio monitorado;
- Geracao de logs de operacao (`traces.txt`).




```mermaid
flowchart TD
    A[Inicio - Agendamento ou comando do LabVIEW] --> B[Carregar configuracoes de exportacao]
    B --> C[Inicializar SDK do sonometro]
    C --> D[Detectar dispositivo conectado]
    D --> E{Dispositivo disponivel?}
    E -- Nao --> F[Registrar erro em traces.txt] --> Z[Fim]
    E -- Sim --> G[Solicitar medicoes detalhadas ao dispositivo]
    G --> H[Receber dados e gerar arquivos XML ou estruturas internas]
    H --> I[Mapear dados para modelo padrao]
    I --> J[Montar JSON normalizado para API]
    J --> K[Enviar POST para endpoint de medicoes ou relatorios]
    K --> L{Resposta HTTP 200?}
    L -- Nao --> M[Registrar erro em traces.txt] --> Z
    L -- Sim --> N[Registrar sucesso em traces.txt] --> Z[Fim]
```

**Pontos chave:**

- Focado em medicoes historicas ou consolidadas.
- Usa bibliotecas oficiais do fabricante do sonometro.
- Publica dados estruturados diretamente na API Backend.
- Mantem trilha de auditoria em `traces.txt`.