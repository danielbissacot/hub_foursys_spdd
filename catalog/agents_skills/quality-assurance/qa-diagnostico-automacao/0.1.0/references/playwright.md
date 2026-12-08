# Playwright (JS/TS)

Use quando o repositório de automação for Playwright.

- Seletores: `getByTestId` > `getByRole({ name })` > `getByLabel` / `getByText` > CSS. Evite XPath.
- Asserções que esperam (`await expect(locator).toBeVisible()`), nunca `waitForTimeout`.
- Page Object: locators no construtor, ações como métodos assíncronos com nome de negócio (`consultarExtrato`), sem `expect` dentro da page (exceto esperas de estado).
- Validação de resposta na UI: registre `page.waitForResponse(r => r.url().includes('/x') && r.ok())` **antes** da ação que dispara a chamada.
- API: `request.newContext` dentro do service, `dispose()` no `afterEach` / `afterAll`, evidência anexada com `test.info().attach` (sem token).
- `test.step('...')` para trechos de negócio: melhora o relatório.
- Dados de teste e token vêm de env/fixture, nunca escritos no código.
- Rastreabilidade: mantenha o ID do cenário do HUB no teste, como tag (`test('...', { tag: '@id:TC-NOD-001' }, ...)`) ou no título, e a chave do Xray se o time usar.
- Rodar só o que foi criado: `npx playwright test caminho/do/arquivo.spec.ts`.
