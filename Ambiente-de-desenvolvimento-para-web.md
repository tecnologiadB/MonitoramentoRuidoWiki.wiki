# 🧩 Recomendação — Criar ambiente de desenvolvimento para os produtos web

---

## 🧠 Descrição do Problema
Atualmente, a infraestrutura web opera em um **ambiente único**, sem distinção entre os ambientes de **desenvolvimento**, **homologação** e **produção**.  
Essa configuração dificulta o controle de mudanças e aumenta o risco de incidentes, pois **testes e deploys experimentais ocorrem diretamente no ambiente produtivo**, podendo gerar indisponibilidade, inconsistências de dados ou impactos diretos nos usuários finais.  

---

## 💥 Impacto Causado

- **Risco elevado** de falhas em produção por alterações não testadas.  
- **Ambiente instável**, prejudicando tanto o time de desenvolvimento quanto a experiência do cliente final.  

> **Nível de impacto:** 🔴 Alto

---

## 🔗 Referência da Solução
- ISO/IEC 27001 Anexo A.12.1.4

---

## ⚙️ Como Aplicar
1. **Definir ambientes distintos**: `dev` e `prod`, cada um com sua própria infraestrutura (Para o cenário da dB Acústica, não existe necessidade de ambiente para homologação)
2. Aplicar conceitos de [pipeline CI/CD](https://github.com/tecnologiadB/MonitoramentoRuidoWiki/wiki/Pipeline-CI-CD) para automação de deploys
3. **Utilizar variáveis de ambiente** para parametrizar configurações sem expor segredos no código.  
4. **Estabelecer políticas de acesso e permissões** diferenciadas — apenas usuários autorizados devem poder alterar o ambiente de produção.  
