### SoftwareExportacao (C#)

**Objetivo:** Exportar dados consolidados do sonometro usando SDK oficial.

**Responsabilidades:**

- Execucao agendada (ex.: 2x ao dia);
- Comunicacao com dispositivos B&K via bibliotecas especificas;
- Geracao de XML com medicoes detalhadas;
- Conversao XML → modelo interno → JSON;
- Envio via REST para a API ou escrita em diretorio monitorado;
- Geracao de logs de operacao (`traces.txt`).