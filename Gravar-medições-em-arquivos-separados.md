# 🧩 Recomendação — Segregar a Geração e o Consumo de Arquivos de Medições Sonoras

---

## 🧠 Descrição do Problema
Atualmente, o componente responsável por gerar as medições sonoras/acústicas gera  **dois arquivos binários** e continua escrevendo neles em tempo real, enquanto uma **aplicação C# realiza a leitura simultânea** desses mesmos arquivos para processar e enviar os dados (via API ou MQTT).  

Esse modelo de **leitura e escrita concorrente no mesmo arquivo** pode ocasionar:
- corrupção parcial de dados;  
- bloqueios de arquivo (file locking) durante a escrita;  
- inconsistência temporal nas leituras;  
- dificuldade de escalar o sistema para uma frequência de envio menor.  

Em resumo, há **acoplamento direto entre a coleta e o processamento**, o que limita a robustez e dificulta a aplicação de padrões de integração.

---

## 💥 Impacto Causado
- **Risco de corrupção ou perda de dados** por conflitos de acesso simultâneo.  
- **Dificuldade de escalar** a solução para múltiplos consumidores ou destinos de dados (API, MQTT, Banco, etc.).
- **Dependência temporal** entre a geração e o processamento — se um falhar, o outro é impactado.  

> **Nível de impacto:** 🟡

---

## 🔗 Referência da Solução
- [Microsoft Azure Architecture Center — Event-Driven Architecture Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-driven-architecture)  
- [AWS Prescriptive Guidance — Decoupling Producers and Consumers](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/decouple-producer-consumer.html)  
- [Enterprise Integration Patterns — Message Queue & Event Channel](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageChannel.html)  
- [Martin Fowler — Event-Driven Architecture Overview](https://martinfowler.com/articles/201701-event-driven.html)  

---

## ⚙️ Como Aplicar
1. **Separar as responsabilidades de geração e leitura:**
   - O labView deve apenas **gerar os arquivos**, preferencialmente com um **timestamp único** (ex: `measurement_2025-11-02T10-30-00.bin`).  
   - A aplicação C# deve processar **apenas arquivos já concluídos**, nunca os que estão em escrita.  
   - É recomendável que o labview crie o arquivo com uma extensão temporária (exemplos : .lock, .temp) e somente após a escrita, utilize o padrão final. Assim a aplicação que processa os arquivos, saberá se o arquivo já foi escrito ou não.

2. **Processar arquivo:**
   - A aplicação processadora irá obter os arquivos na extensão final, fará o processamento (regras já aplicadas hoje) e posteriormente irá realocar o arquivo entre duas opções de pastas: concluídos ou falhas.

3. **Geração de relatório (opcional):**
   - Pode se criar novo serviço na aplicação do C# que irá obter todos os arquivos nas pastas (concluídos ou falhas) e processa-los (gerar relatório, enviar via API...) para fins de auditoria das medições que foram processadas com sucesso ou não.