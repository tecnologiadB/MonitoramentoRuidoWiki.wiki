# 📋 Componentes da Estação — Tabela Resumida

##  Fora da Estação

| Componente | Descrição |
|-----------|-----------|
| **Microfone** | Sensor que capta os sinais acústicos e converte em sinais elétricos (transdutor). |
| **Vaisala** | Sensor meteorológico responsável por medir chuva, vento, umidade, temperatura e pressão. |

---

##  Dentro da Estação

| Componente | Descrição |
|-----------|-----------|
| **Sonômetro** | Lê o sinal elétrico convertido pelo microfone, processa os sinais e gera os parâmetros acústicos. |
| **Placas NI DAQ 9250+** | Conversor analógico-digital responsável por realizar a digitalização dos sinais. |
| **NI USB-9171** | Placa que envia os dados digitalizados via USB para o computador industrial. |
| **Modem + Antena** | Permite conectividade à internet. |
| **Conversor Serial–USB** | Faz a integração do sensor Vaisala com o PC industrial através do hub USB. |

---

## 📝 Observações

| Dado Processado | Origem | Frequência | Meio de Envio |
|-----------------|--------|------------|----------------|
| Sinais digitalizados | Placas NI | A cada **1 minuto** | **MQTT** |
| Parâmetros acústicos | Sonômetro | **2x ao dia** | **API** |
