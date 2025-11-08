### 🎯 VaisalaConfigure (Python)

** 🎯 Objetivo:** Configuracao padronizada dos sensores Vaisala.

** ⚙️Comportamento:**

- Execucao sob demanda via LabVIEW;
- Deteccao de porta serial/USB;
- Envio de comandos de configuracao e calibracao;
- Escrita de parametros em `config.ini` para uso pelos demais componentes.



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