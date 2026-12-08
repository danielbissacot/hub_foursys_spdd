---
name: 'qa-automatizar-cenarios'
description: "Transforma os cenários dos Casos de Teste do HUB (doc_projeto/<história>/qa/casos_teste.md) ou um cenário informado em testes automatizados no padrão do repositório de automação (Playwright, Appium/Java, Cucumber ou o que o projeto usa), roda os testes criados e entrega o resultado real. Mantém o ID @id:TC-... para rastreabilidade e Xray. Não faz commit nem push. Use quando pedirem para automatizar cenários, casos de teste ou uma história já testada."
metadata:
  version: "0.1.0"
---

# Skill: qa-automatizar-cenarios

Continua o fluxo de QA do HUB depois dos **Casos de Teste (BDD)**: pega os cenários e transforma em teste automatizado que roda.

> Plano de Testes → Casos de Teste (BDD) → **Automatizar cenários** → Revisar automação (`qa-revisar-automacao`) → Review de Entrega → Relatório de Qualidade

Siga sempre `references/soft-skills.md` e `references/padroes-automacao.md`. Conforme a stack, use também `references/playwright.md` ou `references/appium-java.md`.

---

## 1. Encontrar os cenários

1. **Casos de Teste do HUB (preferência):** procure `doc_projeto/*/qa/casos_teste.md` (ou `doc_projeto/qa/casos_teste.md`).
   - Mais de uma história: liste as pastas e pergunte qual automatizar.
   - O arquivo está no repositório da aplicação e o repositório de automação é outro: peça para adicionar a pasta da aplicação ao workspace (**File → Add Folder to Workspace**) ou para informar o caminho do arquivo.
2. **Cenário informado:** se o usuário colou um cenário ou Gherkin, use-o.
3. **Nada encontrado:** diga isso e sugira gerar antes os Casos de Teste pelo HUB (**Foursys QA: Casos de Teste (BDD)**). Não invente cenários.

## 2. Escolher o que automatizar

- Aceite: **todos**, por ID (`TC-SPR-001;TC-SPR-003`) ou por tag (`@critical`, `@smoke`).
- Sem indicação: proponha começar pelos `@critical` e `@smoke` e confirme antes de seguir.
- Cenários com **`@pendente-po`** dependem de suposição que o PO ainda não confirmou: **não automatize sem o usuário confirmar**. Liste-os à parte.
- Mostre a lista escolhida (ID + título, uma linha cada) e confirme antes de escrever código.

## 3. Descobrir o padrão do repositório (antes de escrever)

1. Identifique a stack de automação (ex.: `playwright.config.*`, `pom.xml` com Appium/Cucumber, `cypress.config.*`, `build.gradle`).
2. Abra **pelo menos um teste existente do mesmo tipo** (API ou tela) e as classes que ele usa: page objects, services, steps, fixtures, helper de evidência e de token, estrutura de pastas.
3. Diga em 1 linha qual arquivo é o **modelo** e o que vai reutilizar.
4. Não existe teste parecido no repositório: **pergunte** qual arquivo seguir antes de criar.

## 4. Implementar cada cenário

- **Copie o padrão, não invente:** mesmos imports, mesmas classes de page/service, mesma forma de chamar a API, mesmo helper de evidência, mesmos hooks (`beforeEach`/`afterEach`/`dispose`), mesma pasta, mesmos nomes e tags.
- **Reutilize o que existe:** endpoint já tem service → use o método dele. Endpoint novo → crie o método **no service existente** do mesmo domínio. Não crie cliente HTTP, helper, framework ou dependência nova.
- **Nunca invente seletor, endpoint ou campo.** Sem o DOM, a tela ou o contrato: peça o HTML/print/contrato, ou deixe `TODO seletor: confirmar` explícito e avise.
- **Rastreabilidade:** mantenha o ID do cenário (`@id:TC-...`) como tag ou no título do teste, e a chave do Test no Xray se o time usar.
- **Asserções do cenário:** cada `Then` vira uma asserção de resultado de negócio, não só de status.
- **Massa:** fictícia, criada ou isolada por teste. Nunca dado real. Token e senha só por variável de ambiente ou cofre.
- BDD (Cucumber / Playwright-BDD): reaproveite steps existentes; steps finos, lógica na page/service; palavras-chave Gherkin em inglês.

## 5. Rodar o que foi criado

- Rode **só os testes criados ou alterados** (ver comando nas referências da stack). Mostre o resultado real. **Nunca diga que passou sem rodar.**
- Falhou por erro da automação (seletor, import, sintaxe): corrija e rode de novo.
- Falhou porque a aplicação se comporta diferente do cenário: **não mascare o teste**. Registre como achado (possível bug ou cenário desatualizado) e sugira `qa-bug-report`.
- Falhou por ambiente (5xx, timeout, 401): diga que não é falha da automação e o que falta (token, URL, massa).
- Teste novo passou: rode mais 2 vezes para checar estabilidade, quando o tempo permitir.

## 6. Entregar

Sem despejar código. Entregue:

1. Veredito em 1 linha (ex.: "5 de 6 cenários automatizados; 4 passaram, 1 falhou por massa").
2. Tabela: `ID do cenário | Arquivo | O que o teste valida | Resultado (✅/❌/⏸️)`.
3. **Arquivos criados ou alterados**, com uma frase do que mudou em cada um. Trecho de código só se o usuário pedir.
4. Modelo usado (arquivo) e o que foi reutilizado.
5. Pendências: `@pendente-po` não automatizados, `TODO seletor`, massa que falta, testes sem chave do Xray.
6. Próximos passos: revisar com `qa-revisar-automacao`; commit e push **só se o usuário pedir**.

## Regras

- Não faz commit nem push.
- Não altera testes fora do escopo, baselines ou pipeline sem confirmação.
- Não altera o código da aplicação.
- Sem espera fixa, sem dado real, sem token no código.
