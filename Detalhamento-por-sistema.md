## 1. Fluxos Detalhados das Tres Aplicacoes Principais

### 1.1 Fluxo Detalhado - SoftwareEnvio (C#)

```mermaid
flowchart TD
    A[Inicio - Ciclo de verificacao] --> B{Arquivo de medicoes alterado?}
    B -- Nao --> Z[Fim do ciclo e aguarda proximo intervalo]
    B -- Sim --> C{Tamanho maior que zero?}
    C -- Nao --> Z
    C -- Sim --> D[Ler registros do arquivo de medicoes]
    D --> E{Validacao ok?}
    E -- Nao --> E1[Registrar erro em log e publicar MQTT erro] --> Z
    E -- Sim --> F[Localizar arquivos wav associados]
    F --> G[Converter wav para mp3]
    G --> H[Gerar base64 do audio se necessario]
    H --> I[Montar JSON da medicao]
    I --> J[Enviar POST /medicoes para API Backend]
    J --> K{Resposta HTTP 200?}
    K -- Nao --> K1[Registrar erro e publicar MQTT erro] --> Z
    K -- Sim --> L[Publicar MQTT sucesso]
    L --> M[Limpar ou marcar medicoes processadas]
    M --> Z[Fim do ciclo]
```

**Pontos chave:**

- Execucao ciclica (cron ou loop interno).
- Tratamento de medicoes e audio no mesmo fluxo.
- Uso de MQTT para sinalizar sucesso/erro.
- Contrato padrao com API Backend via JSON.

---

### 1.2 Fluxo Detalhado - SoftwareExportacao (C#)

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

---

### 1.3 Fluxo Detalhado - VaisalaConfigure (Python)

```mermaid
flowchart TD
    A[Inicio - Chamado pelo LabVIEW ou operador] --> B[Carregar parametros desejados para o sensor]
    B --> C[Identificar portas seriais ou USB disponiveis]
    C --> D{Porta encontrada?}
    D -- Nao --> E[Registrar erro de comunicacao e encerrar] --> Z[Fim]
    D -- Sim --> F[Estabelecer comunicacao com sensor Vaisala]
    F --> G[Enviar comandos de configuracao]
    G --> H[Receber respostas do sensor]
    H --> I{Configuracao aplicada com sucesso?}
    I -- Nao --> J[Registrar erro em log] --> Z[Fim]
    I -- Sim --> K[Atualizar arquivos de configuracao locais]
    K --> Z[Fim]
```

**Pontos chave:**

- Executado sob demanda (primeira instalacao, manutencao, troca de sensor).
- Utiliza porta serial/USB.
- Garante que as configuracoes do sensor estejam alinhadas com parametros esperados pelo restante da solucao.

---

## 2. API Backend - Visao de Fluxo (Complementar)

```mermaid
flowchart TD
    A[Receber POST /medicoes] --> B[Validar JSON e campos obrigatorios]
    B --> C{Valido?}
    C -- Nao --> D[Retornar HTTP 400 e registrar erro]
    C -- Sim --> E[Aplicar regras de negocio e consistencia]
    E --> F{Dados consistentes?}
    F -- Nao --> G[Retornar erro e registrar ocorrencia]
    F -- Sim --> H[Gravar medicao no PostgreSQL]
    H --> I[Registrar sucesso em log]
    I --> J[Retornar HTTP 200]
```

