# Vinicius Borges

**Desenvolvedor full stack** · JavaScript, Node.js, PostgreSQL e Python  
📍 Brasília, Distrito Federal

Desenvolvo sistemas para o mercado de crédito consignado: da tela que a equipe usa à API que conversa com o parceiro e ao robô que preenche o portal quando não existe API.

**Mais de 200 commits** na versão principal do sistema · **Mais de 100 arquivos de teste** criados

> Meu código fica em repositórios privados da empresa. Por isso, registro aqui o que entrego a cada semana, sem expor dados nem regras internas.

---

## 🛠️ Tecnologias

**Front-end**  
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

**Back-end e banco de dados**  
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)

**Automação (RPA)**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white) ![Puppeteer](https://img.shields.io/badge/Puppeteer-40B5A4?style=flat-square&logo=puppeteer&logoColor=white)

**Qualidade e ferramentas**  
![Testes automatizados](https://img.shields.io/badge/Testes%20automatizados-455A64?style=flat-square) ![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white)

---

## 📌 Projetos em destaque

### API de integração entre sistemas
Reúne consultas de fontes diferentes em um único formato de resposta. Usa cache, deduplicação e limite de requisições para evitar consultas repetidas, e tem especificação OpenAPI.  
`Node.js` `Express` `PostgreSQL` `OpenAPI`

### Robôs de preenchimento de propostas
Automatizam portais de parceiros que não oferecem API para a operação. Conferem os campos preenchidos, evitam envio em dobro e devolvem o resultado para o sistema.  
`Python` `Selenium` `Node.js`

### Integrações com parceiros via API
Simulam, criam e acompanham propostas, com envio em segundo plano, tempo limite e atualização automática de status.  
`Node.js` `Express` `API REST`

### Dashboard de vendas
Gráficos e tabelas para acompanhar resultados, com layout responsivo e tema escuro.  
`JavaScript` `Chart.js` `HTML` `CSS`

### Banco de horas
Apura o saldo por trecho do dia e recalcula períodos, conferindo os valores antes de gravar.  
`Node.js` `PostgreSQL` `Testes automatizados`

---

## 📅 Registro de atividades

### 04/12/2026 a 11/12/2026

Linguagens da semana: JavaScript · Python · HTML · CSS

**Envio de propostas por API em segundo plano**  
Integração que cria a proposta completa no sistema do parceiro, etapa que antes era digitada à mão. O envio roda em segundo plano, com tempo limite e bloqueio de duplicidade.  
`Node.js` `Express` `PostgreSQL` `JavaScript` `Testes automatizados`

**Robô de digitação para portal sem API**  
Automação que preenche a proposta no portal do parceiro quando a API não cobre a operação. A pessoa escolhe as condições na tela e o robô devolve o resultado.  
`Node.js` `Express` `PostgreSQL` `Python` `Selenium` `Puppeteer` `JavaScript` `Testes automatizados`

**Nova chance para propostas reprovadas**  
Cálculo que avalia cada proposta reprovada nas regras de outros parceiros e mostra na listagem o primeiro que pode aprovar, com filtro no cabeçalho.  
`Node.js` `Express` `PostgreSQL` `Puppeteer` `JavaScript` `CSS` `Testes automatizados`

**Novo visual da tela de configurações**  
Tela refeita com opções em cartões, retorno visual imediato e layout adaptado ao celular, nos temas claro e escuro.  
`JavaScript` `HTML` `CSS`

### 02/12/2026 a 04/12/2026

Linguagens da semana: JavaScript · Python · HTML

**Integração de propostas com acompanhamento automático**  
Criação da proposta pela API do parceiro, com anexo de documentos e tarefa agendada que atualiza o status a cada cinco minutos.  
`Node.js` `Express` `PostgreSQL` `JavaScript` `Testes automatizados`

**Robô para contratos novos**  
O robô lê as condições disponíveis no portal, espera a escolha na tela e conclui o preenchimento com o documento anexado. Uma falha na confirmação não gera proposta em dobro.  
`Node.js` `Express` `PostgreSQL` `Python` `Selenium` `Puppeteer` `JavaScript` `Testes automatizados`

**Banco de horas calculado por trecho**  
Saldo do dia apurado por entrada, almoço e saída, com tolerância. Inclui script que recalcula períodos e confere o saldo antes de gravar.  
`Node.js` `PostgreSQL` `Testes automatizados`

<details>
<summary>Ver semanas anteriores</summary>

### 27/11/2026 a 02/12/2026

Linguagens da semana: JavaScript · CSS · HTML

**Cálculo de margem na tela de consulta**  
A consulta calcula a margem de aumento disponível, mostra o valor em um cartão e leva direto ao preenchimento do contrato novo.  
`JavaScript` `HTML` `CSS` `Testes automatizados`

**Cartões de contrato em carrossel**  
Cartões e tabelas mais enxutos nas telas de consulta e de carteira, para comparar mais contratos sem rolar a página.  
`JavaScript` `HTML` `CSS` `Testes automatizados`

**Simulação com diferentes quantidades de parcelas**  
Seletor que recalcula a consulta para todos os parceiros conforme a quantidade de parcelas escolhida.  
`JavaScript` `HTML` `Testes automatizados`

### 24/11/2026 a 27/11/2026

Linguagens da semana: JavaScript · CSS · HTML

**Comparação de parceiros por contrato**  
Cada contrato ganhou um cartão que separa os parceiros aprovados dos reprovados. A proposta é montada a partir do parceiro escolhido.  
`Node.js` `Express` `PostgreSQL` `Puppeteer` `JavaScript` `HTML` `CSS` `Testes automatizados`

**Proposta em PDF e imagem com identificação do cliente**  
Cabeçalho gerado por funções puras e testadas, com o mesmo resultado no PDF e na imagem.  
`Node.js` `Puppeteer` `JavaScript` `Testes automatizados`

**Classificação de contratos no dashboard**  
Nova coluna com etiqueta colorida que identifica o tipo de cada contrato na listagem.  
`Node.js` `Puppeteer` `JavaScript` `HTML` `CSS` `Testes automatizados`

### 17/11/2026 a 24/11/2026

Linguagens da semana: JavaScript · Python · HTML · CSS

**API REST para integração entre sistemas**  
API que entrega consultas de fontes diferentes em um formato único, com cache, deduplicação e limite de requisições. Acompanha especificação OpenAPI e guia de instalação.  
`Node.js` `Express` `PostgreSQL` `OpenAPI` `Testes automatizados`

**Dashboard de vendas refeito**  
Novo layout com gráficos de linha e de rosca e tabela com rolagem interna.  
`JavaScript` `HTML` `CSS` `Chart.js`

**Refatoração protegida por testes**  
Busca extraída de uma rota para um serviço reutilizável. Testes de caracterização escritos antes garantiram que a resposta da tela não mudasse.  
`Node.js` `Express` `PostgreSQL` `Testes automatizados`

**Novo robô de preenchimento**  
Automação para mais um tipo de proposta, com conferência dos campos preenchidos e bloqueio dos casos não permitidos.  
`Node.js` `PostgreSQL` `Python` `Selenium` `JavaScript` `Testes automatizados`

**Substituição de integração legada**  
Integração antiga trocada pela API de outra plataforma, com um cliente HTTP único reaproveitado por duas integrações.  
`Node.js` `Express` `PostgreSQL` `JavaScript` `Testes automatizados`

</details>
