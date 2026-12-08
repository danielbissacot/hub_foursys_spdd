---
name: 'qa-diagnostico-automacao'
description: "Faz o diagnóstico de maturidade da automação de testes de um repositório (onboarding de um time novo): mapeia stacks, estrutura, padrões, pipeline e quantidade de testes por camada, dá nota de 1 a 5 por dimensão e aponta 3 vitórias rápidas e 3 iniciativas estruturantes, escrito para o líder do time. Só lê, não altera nada. Use quando pedirem para avaliar a automação, a maturidade de QA ou o estado dos testes de um projeto."
metadata:
  version: "0.1.0"
---

# Skill: qa-diagnostico-automacao

Siga `references/soft-skills.md` (em especial **ler o público**, **conclusão primeiro** e **colaboração e crédito**) e use `references/padroes-automacao.md` como régua.

**Só leitura:** não altere arquivos, não rode comandos que mudem o repositório, não faça commit.

---

## 1. Mapear

Procure no workspace e anote o que **viu** (com o caminho):
- Stacks e frameworks de teste (ex.: `playwright.config.*`, `pom.xml`, `build.gradle`, `cypress.config.*`, `package.json`).
- Estrutura: pastas de testes, page objects, services, steps, fixtures, massa.
- Quantidade de testes por camada (unitário, API/contrato, UI, mobile, ponta a ponta). Conte arquivos e, se der, casos; diga como contou.
- Pipeline: arquivos de CI (ex.: `.github/workflows`, `Jenkinsfile`, `azure-pipelines.yml`) e se os testes rodam nela.
- Evidências e relatórios (reporters, anexos, Xray).
- Se o projeto usa o HUB: existe `doc_projeto/*/qa/`? Os testes têm `@id:TC-...` ligando aos Casos de Teste?

Rodar os testes é opcional: só se o usuário permitir e se for seguro (sem efeito em ambiente compartilhado).

## 2. Avaliar (nota de 1 a 5)

| Dimensão | O que olhar |
|---|---|
| Estratégia / pirâmide | Proporção entre camadas; regra crítica coberta por API |
| Padrões de código | Page Object / service, seletores, reuso, nomes |
| Estabilidade | Espera fixa, dependência de ordem, massa compartilhada |
| CI/CD | Testes rodam na pipeline? Bloqueiam merge? |
| Evidências | Request/response, screenshots, relatório, Xray |
| Dados de teste | Massa fictícia, isolada, gerada |
| Segurança | Token/senha/dado real no código, SSL desligado |

Para cada nota: o motivo em 1 linha e onde viu (`arquivo`). Sem evidência, diga "não encontrado" em vez de dar nota baixa por suposição.

## 3. Entregar (para o líder do time)

1. **Conclusão em 2–3 linhas**: nível geral e o maior risco.
2. Tabela de notas por dimensão, com o motivo.
3. **O que já está bom**: dê crédito ao que o time construiu.
4. **3 vitórias rápidas** (baixo esforço, alto impacto), cada uma com o risco que reduz.
5. **3 iniciativas estruturantes** (maior esforço), com o benefício.
6. O que não foi possível avaliar e por quê.
7. Próximos passos com responsável por papel (QA, Tech Lead, Dev).

Respeite o que já existe: proponha, não imponha.
