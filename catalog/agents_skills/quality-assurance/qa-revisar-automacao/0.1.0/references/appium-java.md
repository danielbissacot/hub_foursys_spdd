# Appium + Java (mobile)

Use quando o repositório de automação for Appium com Java (com ou sem Cucumber).

- Page Objects separados por plataforma, ou com `@AndroidFindBy` / `@iOSXCUITFindBy` na mesma classe; prefira **accessibility id**.
- Esperas explícitas (`WebDriverWait` + `ExpectedConditions`); **nunca** `Thread.sleep`.
- Driver criado e encerrado por hooks (`@Before` / `@After` do Cucumber ou JUnit/TestNG); sem driver estático compartilhado entre threads.
- Steps do Cucumber finos: delegam para page objects; sem lógica de negócio no step.
- Capabilities e URLs de grid/device farm via configuração ou variável de ambiente, nunca no código.
- Screenshot anexado em falha (hook `@After` com `scenario.attach`).
- Massa compartilhada com testes web/API: arquivo de massa versionado ou gerado, nunca dados reais.
- Rastreabilidade: mantenha no `.feature` a tag `@id:TC-...` que veio dos Casos de Teste do HUB.
- Rodar só o que foi criado: `mvn -q test -Dtest=<Classe>` ou `-Dcucumber.filter.tags="@id:TC-..."`, conforme o projeto.
