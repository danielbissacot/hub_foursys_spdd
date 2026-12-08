# Padrões de automação de testes

Referência comum das skills de QA do HUB. **O padrão que já existe no repositório de automação vence este arquivo**: quando o projeto faz diferente e funciona, siga o projeto e aponte a diferença só se ela trouxer risco.

## Estratégia
- **Pirâmide**: muitos testes de API/contrato, menos de UI, poucos ponta a ponta.
- Toda regra de negócio crítica tem pelo menos um teste de API. A UI valida a experiência e a integração.
- Teste de UI que também valida o corpo da resposta: espere a resposta na própria page object e não duplique a validação de contrato que já existe no teste de API.

## Stacks
O HUB não impõe ferramenta. Use a do repositório de automação. Referências disponíveis nesta skill:

| Camada | Exemplos comuns | Referência |
|---|---|---|
| Web | Playwright (JS/TS) com Page Object | `playwright.md` |
| API | Playwright `request`, REST Assured, cliente HTTP do projeto, com service por domínio | `playwright.md` (para Playwright) |
| Mobile | Appium + Java, Page Objects por plataforma | `appium-java.md` |
| BDD | Cucumber / Playwright-BDD | seção Gherkin abaixo |

Para outras ferramentas (Cypress, Selenium, Karate...), siga o padrão do repositório e as regras gerais abaixo.

## Gherkin
- Palavras-chave em **inglês** (`Feature`, `Scenario`, `Given`, `When`, `Then`, `And`), com o texto em português. É o formato que o "Exportar para Xray" do HUB aceita.
- Declarativo e de negócio ("When consulto o extrato do mês"), não imperativo ("When clico no botão Buscar").
- Um comportamento por cenário; um `When` principal.
- `Scenario Outline` + `Examples` para variações de dados.
- Mantenha as tags que vieram dos Casos de Teste do HUB: `@id:TC-<STACK>-<nnn>`, `@smoke`, `@regression`, `@negative`, `@edge-case`, `@critical`, `@pendente-po`.
- Reutilize steps existentes antes de criar novos.

## Boas práticas obrigatórias
- **Seletores**: `data-testid` / accessibility id > role + nome acessível > texto > CSS. XPath só em último caso e com justificativa.
- **Esperas**: nunca espera fixa (`sleep`, `waitForTimeout`, `Thread.sleep`). Use auto-wait, asserção que espera, espera pela resposta ou espera explícita.
- **Independência**: cada teste cria a própria massa ou usa massa isolada. Nenhum teste depende da ordem de execução.
- **Asserções**: valide o resultado de negócio, não só o status 200.
- **Evidência**: anexe request/response nos testes de API e screenshot nas falhas de UI, sem token.
- **Segredos**: token e senha vêm de variável de ambiente ou cofre, nunca do código.
- **Nomes**: em português, no padrão `[Jornada] deve <comportamento> quando <condição>`.

## Definition of Done de um teste automatizado
- [ ] Passa 3 vezes seguidas localmente (sem instabilidade)
- [ ] Roda na pipeline
- [ ] Segue Page Object / service e o padrão de seletores do projeto
- [ ] Sem dado real ou segredo
- [ ] Rastreável ao cenário (`@id:TC-...`) e, se houver, à chave do Test no Xray
- [ ] Falha com mensagem que explica o problema
