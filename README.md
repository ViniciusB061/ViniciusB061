<img src="img/topo.svg" width="100%" alt="Vinicius Borges, desenvolvedor full stack em Brasília. 270+ commits, 190+ arquivos de teste e 8 registros semanais.">

Meu código fica em repositórios privados da empresa. Por isso, registro aqui o que entrego a cada semana, sem expor dados nem regras internas.

## 🛠️ Tecnologias

<img src="img/tecnologias.svg" width="100%" alt="Front-end: JavaScript, HTML5, CSS3, Chart.js. Back-end: Node.js, Express, Socket.IO, OpenAPI. Dados: PostgreSQL. Robôs: Python, Selenium, Puppeteer. Qualidade: testes automatizados, ESLint, Git, GitHub.">

## 📌 Projetos em destaque

### 🔗 API de integração entre sistemas

Consulta várias fontes e devolve tudo em um só formato.

- Usa cache e deduplicação para não repetir consultas
- Limita a quantidade de requisições
- Tem especificação OpenAPI

`Node.js` `Express` `PostgreSQL` `OpenAPI`

### 🤖 Robôs de preenchimento de propostas

Preenchem propostas nos portais de parceiros que não oferecem API para a operação.

- Conferem os campos preenchidos
- Evitam envio em dobro
- Devolvem o resultado para o sistema

`Python` `Selenium` `Node.js`

📖 [Ler o estudo de caso](estudos/robos-de-preenchimento.md)

### 🤝 Integrações com parceiros via API

Simulam, criam e acompanham propostas direto pelo sistema.

- Enviam em segundo plano, com tempo limite
- Atualizam o status automaticamente

`Node.js` `Express` `API REST`

### 📊 Dashboard de vendas

Reúne os resultados de vendas em gráficos e tabelas.

- Layout responsivo
- Tema escuro

`JavaScript` `Chart.js` `HTML` `CSS`

### ⏱️ Banco de horas

Calcula o saldo de horas por trecho do dia.

- Recalcula períodos
- Confere os valores antes de gravar

`Node.js` `PostgreSQL` `Testes automatizados`

---

## 📅 Registro de atividades

### 29/12/2026 a 01/01/2027

Linguagens da semana: JavaScript

**Correção de bloqueio indevido na validação antes da digitação**  
Ajuste em validação que barrava propostas válidas por exigir um cadastro específico inexistente. A regra passa a aceitar o cadastro geral e mantém o bloqueio dos casos não permitidos.  
`JavaScript` `Testes automatizados`

### 18/12/2026 a 29/12/2026

Linguagens da semana: JavaScript · HTML · CSS

**Robô para obter e enviar links de formalização**  
Automação de navegador que busca e envia links pendentes e os grava no contrato. Registra cada tentativa antes do envio para evitar mensagem repetida e tem limite de tempo e parada de emergência.  
`Node.js` `PostgreSQL` `Puppeteer` `JavaScript` `HTML` `CSS` `Testes automatizados`

**Previsão de retorno em dias úteis com avisos diários**  
A previsão contava dias corridos e era refeita a cada webhook. Passa a contar dias úteis e feriados desde a entrada, mostra o andamento no painel, avisa responsáveis uma vez por dia e emite eventos.  
`Node.js` `Express` `PostgreSQL` `JavaScript` `HTML` `CSS` `Testes automatizados`

**Novo status de reprovação no fluxo de contratos**  
Status final criado no banco de dados, no backend e nas telas, com janela própria para registrar a reprovação, indicador no painel fora da produção total e bloqueio de transições indevidas.  
`Node.js` `Express` `PostgreSQL` `Puppeteer` `JavaScript` `HTML` `CSS` `Testes automatizados`

**Cálculo de refinanciamento para novas integrações**  
A janela de cálculo ganha duas opções que usam a média ponderada de cada contrato em vez de tabela fixa, conferem as condições por faixa de parcelas e registram o motivo do resultado.  
`Node.js` `PostgreSQL` `JavaScript` `HTML` `Testes automatizados`

**Tratamento de recusas no envio de contratos a parceiros**  
Dados ausentes passam a ser pedidos ou preenchidos antes do envio, e um retorno antes tratado como erro genérico ganha situação própria, com orientação na tela em vez de novo link.  
`Node.js` `Express` `PostgreSQL` `Puppeteer` `JavaScript` `Testes automatizados`

<details>
<summary>Ver semanas anteriores</summary>

### 11/12/2026 a 18/12/2026

Linguagens da semana: JavaScript · HTML · CSS

**Tela de digitação de propostas por API com dois parceiros**  
Tela que reúne dados do cliente, simulação, escolha da condição e envio da proposta por API. Rascunhos podem ser retomados e uma trava evita proposta em duplicidade entre os parceiros.  
`Node.js` `Express` `PostgreSQL` `Puppeteer` `JavaScript` `HTML` `CSS` `Testes automatizados`

**Robô de atualização de status de portabilidades**  
Robô baixa o relatório do portal em horários fixos, cruza as propostas por identificador e atualiza os status. Histórico de execuções com exportação de planilha.  
`Node.js` `Express` `PostgreSQL` `Puppeteer` `JavaScript` `HTML` `CSS` `Testes automatizados`

**Envio de documentos em PDF para integração com parceiro**  
Imagens de documentos são convertidas em PDF de uma página e enviadas em base64 sem prefixo, após conferir o tipo do arquivo pelos bytes e bloquear formatos não aceitos.  
`Node.js` `Express` `PostgreSQL` `Testes automatizados`

**Validação prévia de endereço e cálculo automático mais completo**  
Barra o envio quando falta o número do endereço, pedindo o dado antes. No cálculo automático, a recusa por limite deixa de encerrar o processo e as demais tabelas continuam sendo testadas.  
`Node.js` `Express` `PostgreSQL` `Puppeteer` `JavaScript` `Testes automatizados`

**Dashboard com filtro e métricas por categoria de produto**  
Seletor de categoria filtra cards, tabela, métricas e exportação. Métricas podem ser calculadas sobre uma categoria e duplicadas, com suporte no backend.  
`Node.js` `PostgreSQL` `JavaScript` `HTML` `CSS` `Testes automatizados`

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
