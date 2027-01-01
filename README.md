# Automação E2E com Cypress — Automation Exercise

Projeto de automação dos casos **TC01, TC02, TC03, TC04, TC05, TC08, TC09, TC10, TC15 e TC16** do site [Automation Exercise](https://www.automationexercise.com/).

O objetivo é demonstrar organização de testes E2E, reutilização de ações, dados de teste e execução em CI.

## Visão geral

- **Framework:** Cypress
- **Linguagem:** JavaScript
- **Padrões:** Page Objects e Custom Commands
- **Dados:** fixtures e e-mails gerados dinamicamente
- **Relatórios:** Mochawesome
- **CI:** GitHub Actions
- **Base URL:** https://www.automationexercise.com

## Cenários automatizados

| ID | Cenário | Arquivo |
|---|---|---|
| TC01 | Registrar usuário e excluir conta | `authentication.cy.js` |
| TC02 | Login com credenciais válidas | `authentication.cy.js` |
| TC03 | Login com credenciais inválidas | `authentication.cy.js` |
| TC04 | Logout | `authentication.cy.js` |
| TC05 | Cadastro com e-mail já existente | `authentication.cy.js` |
| TC08 | Listar produtos e validar detalhes | `products-and-subscription.cy.js` |
| TC09 | Pesquisar produtos | `products-and-subscription.cy.js` |
| TC10 | Inscrever-se na newsletter | `products-and-subscription.cy.js` |
| TC15 | Cadastro antes do checkout e compra | `orders.cy.js` |
| TC16 | Login antes do checkout e compra | `orders.cy.js` |

## Organização

```text
cypress/
├── e2e/          # cenários de teste
├── fixtures/     # dados estáticos de apoio
├── pages/        # Page Objects
└── support/
    ├── commands.js
    └── e2e.js
```

Os comandos customizados concentram ações reutilizáveis, como criação de conta, login, exclusão de conta, inclusão de produto no carrinho e checkout. As classes de página mantêm as interações e verificações específicas de cada tela.

## Execução local

Pré-requisitos: Node.js 20 ou versão LTS compatível e npm.

```bash
npm ci
npm run cy:open
```

Execução headless:

```bash
npm test
```

Execução no Chrome:

```bash
npm run cy:run:chrome
```

## Integração contínua

O workflow `.github/workflows/cypress-manual.yml` pode ser executado:

- automaticamente em `push` para a branch `main`;
- automaticamente em `pull_request` direcionado à branch `main`;
- manualmente em **Actions**, permitindo selecionar o navegador.

A pipeline instala as dependências com `npm ci`, executa os testes em modo headless e publica os relatórios Mochawesome como artefatos. Screenshots são preservados quando ocorre falha.

[Consultar execuções do GitHub Actions](https://github.com/DouglasHF94/automation-exercise-cypress/actions).

## Escopo e limitações

Os cenários exercitam o site público do Automation Exercise. Como a aplicação é externa ao projeto, a disponibilidade e eventuais mudanças no site podem afetar a execução dos testes. Os casos de checkout usam dados fictícios de teste.

---
**Projeto de portfólio — QA Automation / Cypress / JavaScript.**
