# 👋 Olá, eu sou o Vinicius!

💻 **Desenvolvedor full stack**, do front-end ao robô que automatiza o processo.  
🏦 Trabalho com sistemas para o mercado de **crédito consignado**.

📍 **Brasília, Distrito Federal**

---

## 🧑‍💻 Sobre mim

Desenvolvo telas, APIs REST, integrações com parceiros e automação de processos (RPA). Meu código fica em repositórios privados, então uso este espaço para registrar o que entrego a cada semana.

---

## 🛠️ Tecnologias e ferramentas

- 🟨 **JavaScript**
- 🟧 **HTML** e **CSS**
- 🟩 **Node.js** e **Express**
- 🐘 **PostgreSQL**
- 🐍 **Python** e **Selenium** (RPA)
- 📊 **Chart.js**
- 🔧 **Git / GitHub**

---

## 📌 No que eu trabalho

| Área | O que faço | Tecnologias |
| --- | --- | --- |
| Front-end | Dashboards e telas responsivas, com tema escuro | JavaScript, HTML, CSS, Chart.js |
| Back-end | APIs REST e integrações entre sistemas | Node.js, Express, PostgreSQL |
| RPA | Robôs que automatizam tarefas repetitivas | Python, Selenium |

---

## 📅 Registro de atividades

### 27/11/2026 a 02/12/2026

**Front-end**
- Carteira: cards de parceiro em carrossel, cor neutra, logos novos e tabela mais enxuta
- Cartões de contrato em carrossel, com layout mais enxuto
- Selo de status no cartão de contratos por parceiro
- Seletor de parcelas na consulta, disponível para todos os parceiros
- Card de margem de aumento na consulta, na fileira de margens do topo
- Cálculo da margem de aumento na consulta
- Digitação com modo contrato novo, acessado por seta a partir da margem de aumento
- Contrato novo: bloqueio por tipo, ajuste de textos e correções da revisão final
- Margem de aumento: correções da revisão final

**RPA**
- Correção no robô que devolvia dados do atendimento anterior

### 24/11/2026 a 27/11/2026

**Front-end**
- Nova coluna com etiqueta colorida de classificação na listagem de contratos do dashboard
- Cartões de consulta compactos, com carrossel vertical
- Cartão por contrato com separação entre aprovados e reprovados
- Seleção da instituição no cartão de consulta para montar a proposta
- Correção de quebra de linha em valores longos no cartão, que antes eram cortados

**Back-end**
- Desenho, plano e funções puras para identificar a classificação da proposta e montar seu cabeçalho
- Cabeçalho e dados de identificação revisados na proposta em PDF e em imagem
- Preservação, nos dados em JSON da proposta calculada, de campo usado na geração da imagem
- Cálculo do cartão por contrato baseado na tabela vigente
- Ajustes nos fluxos de simulação das integrações com parceiros

**Testes**
- Cobertura de testes para o dashboard

### 17 a 24/11/2026

**Front-end**
- Dashboard de vendas refeito: layout responsivo, tema escuro, gráficos de linha e rosca em Chart.js, tabela com cabeçalho fixo e rolagem interna
- Histórico das últimas consultas em três telas

**Back-end**
- API REST para integração entre sistemas: cache, deduplicação de requisições e limite de uso
- Especificação OpenAPI e guia de instalação da API
- Migração de uma integração legada para a API de outro parceiro
- Busca extraída para um serviço reutilizável, com testes de caracterização antes do refactor

**RPA (Python)**
- Cinco versões do agente publicadas, incluindo um robô novo
- Conferência dos campos preenchidos e bloqueio de casos não permitidos

**CI**
- Correção dos erros de lint que quebravam o pipeline da `main`
