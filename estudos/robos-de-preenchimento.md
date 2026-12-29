# Estudo de caso: robôs que preenchem propostas em portais de parceiros

> Os nomes, telas, regras e dados do sistema foram omitidos, porque o código é privado.

## O problema

Parte dos parceiros não oferece API para enviar propostas. A equipe precisava abrir o portal de cada um e digitar de novo dados que já estavam no sistema interno. Era um trabalho repetitivo, sujeito a erro de digitação, e o resultado ainda tinha de ser copiado de volta.

## A solução

Robôs que recebem os dados do sistema, preenchem o portal como uma pessoa faria e devolvem o resultado.

```mermaid
flowchart LR
    A[Sistema interno] --> B[Fila de trabalho]
    B --> C[Robô]
    C --> D[Portal do parceiro]
    D --> E[Leitura do resultado]
    E --> A
    C -. falha .-> F[Imagem da tela e motivo]
    F -.-> A
```

- **Robôs de preenchimento:** em Python e Selenium, rodam em um aplicativo no computador da equipe, com o navegador visível para acompanhamento.
- **Robôs de consulta e atualização:** em Node.js e Puppeteer, rodam no servidor, sem depender do computador de ninguém.

## Linguagens e tecnologias

| Parte | Tecnologias |
|---|---|
| Robôs de preenchimento | Python, Selenium |
| Aplicativo no computador da equipe | Python, CustomTkinter, PyInstaller |
| Robôs de consulta e atualização | JavaScript, Node.js, Puppeteer |
| Servidor e fila de trabalho | Node.js, Express, API REST |
| Banco de dados | PostgreSQL |
| Leitura de planilhas dos portais | SheetJS |
| Testes automatizados | unittest (Python), node:test (Node.js) |

## Os desafios

**Não enviar a mesma proposta duas vezes.** Se a conexão cai logo depois do envio, o robô não sabe se deu certo. Por isso, a repetição automática só é permitida antes do envio. No robô que dispara mensagens, a tentativa é registrada no banco de dados antes do clique: na dúvida, ele não repete.

**Entender o que deu errado.** Nos robôs de preenchimento mais novos, quando uma etapa falha, ficam guardados a imagem da tela e o motivo. Assim, dá para investigar sem precisar repetir o caso.

**Continuar de onde parou.** Em consultas longas, se o servidor cai, o robô guarda o item atual, pausa e retoma quando a conexão volta, sem refazer o que já foi entregue.

**Testar sem criar propostas de verdade.** Parte dos robôs tem um modo de ensaio, que percorre o portal e para antes do envio. As regras têm testes automatizados que simulam o portal e o servidor.

**Aprender um portal novo sem expor dados.** Criei um gravador que registra os passos de uma pessoa no portal e serve de base para criar o robô. Por padrão, ele guarda só o formato do que foi digitado, não o conteúdo.

## Minha participação

O aplicativo dos robôs foi construído em equipe. Desenvolvi o gravador de passos e robôs de preenchimento e de atualização, e participei da estrutura que eles compartilham.

## O que aprendi

Preencher a tela é a parte mais simples. O que torna um robô confiável é saber quando parar, quando não repetir e como explicar o que aconteceu.

[← Voltar ao perfil](https://github.com/ViniciusB061)
