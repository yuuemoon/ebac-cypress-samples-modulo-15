# Módulo 15 — Integração contínua com Cypress

Exercício do módulo 15 da formação Engenheiro de Qualidade de Software da EBAC. Fork do [projeto base oficial](https://github.com/EBAC-QE/ebac-cypress-samples), preservando os 20 arquivos de teste de exemplo do Cypress.

## Pré-requisitos

- Node.js 22
- Git
- Google Chrome
- Java 17 para gerar e visualizar o relatório Allure

## Execução local

```bash
git clone https://github.com/yuuemoon/ebac-cypress-samples-modulo-15.git
cd ebac-cypress-samples-modulo-15
npm install
npx cypress verify
npm test
```

O projeto usa as páginas públicas de exemplo do Cypress; não requer um servidor do Hub de Leitura.

Para executar interativamente: `npx cypress open`.

## Relatório Allure

Após executar os testes, os resultados e evidências são gerados em `allure-results/`. Para visualizar o relatório localmente:

```bash
npm run report
```

Para gerar o relatório estático:

```bash
npm run report:generate
```

A configuração do Cypress habilita os vídeos de execução. O package-lock.json foi gerado pelo npm durante o pipeline do GitHub Actions e versionado para registrar as dependências exatas. O script `pretest` limpa os resultados antigos antes de cada execução, evitando duplicação no relatório.

## GitHub Actions

O workflow [teste-ci.yml](.github/workflows/teste-ci.yml) executa os testes no Ubuntu com Node.js 22 e Chrome a cada push na main, pull request destinado à main ou acionamento manual. O resultado de cada teste permanece no log da execução; uma falha faz o job falhar, mesmo quando o relatório é gerado.

- [GitHub Actions](https://github.com/yuuemoon/ebac-cypress-samples-modulo-15/actions)
- [Relatório Allure no GitHub Pages](https://yuuemoon.github.io/ebac-cypress-samples-modulo-15/) (disponível após a publicação com sucesso).

O relatório é gerado e enviado como artefato do pipeline. A publicação usa o GitHub Pages via Actions, com as permissões restritas ao job de publicação da branch main. Pull requests executam os testes, mas não publicam o relatório.

A fonte de publicação em Settings > Pages deve ser GitHub Actions. Essa opção permite atualizar o relatório automaticamente sem token pessoal ou commit em uma branch de publicação.

## Compatibilidade

O Cypress 15.21.2 mantém a linha 15 do projeto oficial e corrige a incompatibilidade com Chrome 158 ou posterior (erro `* is not a valid URL`). A estrutura e os 20 arquivos do projeto base foram mantidos.

O cenário de .end() em misc.cy.js utiliza os dois campos do formulário de exemplo, pois a página pública do Kitchen Sink removeu a tabela antiga .misc-table. O objetivo do cenário foi preservado; nenhum teste foi excluído.
