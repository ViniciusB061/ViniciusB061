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

### 04/12/2026 a 11/12/2026

**Front-end**
- Tela de configurações com novo visual
- Novo campo nos dados pessoais do cadastro de usuários
- Coluna de oportunidades na aba de reprovados, com ranking de parceiros
- Aprovação por aba separa parceiros em API, robô e só tabulação, com robôs conforme a aba
- Coluna de assinatura em contratos exibindo o link de formalização
- Calculadora de saldo devedor no fluxo de análise

**Back-end**
- Proposta de portabilidade com refinanciamento via API em integração com parceiro
- Envio de proposta em segundo plano, com tempo limite definido e bloqueio de envio duplicado
- Parceiro via API na aba de contratos novos, com trava de contrato novo
- Margem de aumento no fluxo e aba de contratos novos restrita a um parceiro
- Ajuste de códigos de operação na conta do cliente e na portabilidade em integração com parceiro
- Textos de atendimento revisados e novo agente de análise

### 02/12/2026 a 04/12/2026

**RPA**
- Robô de digitação para contrato novo com escolha de condição e anexo de documento, fora do lote do robô
- Proteção contra proposta duplicada quando a confirmação falha

**Back-end**
- Mapper e job de contrato novo com anexo obrigatório fora do lote, e rotas do agente para escolha de condição e anexo
- Print da autorização obrigatório na digitação para contrato de parceiro
- Portabilidade com refinanciamento, acompanhamento de status e anexo de documento na integração com parceiro
- Banco de horas: saldo do dia por trecho (entrada com tolerância, almoço e saída), aplicado só sem escala
- Banco de horas: limite do débito com 2 batidas, saída estimada por trecho e importação ordenando as batidas
- Sugestão de abono de horas pelo saldo negativo do dia e por previsto menos trabalhado no dia em andamento
- Script de recálculo de período com conferência do saldo antes de gravar, somando o período inteiro e pulando quem tem escala

**Front-end**
- Modal de escolha de condição por job e mensagem clara para erro de endereço não localizado

**CI**
- Testes do lote, de navegador e das telas de consulta atualizados para carrossel horizontal e cartão enxuto, com ajuste de lint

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
