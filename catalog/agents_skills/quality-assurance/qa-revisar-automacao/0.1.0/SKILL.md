---
name: 'qa-revisar-automacao'
description: "Revisa código de testes automatizados (PR, branch, arquivos ou o que a skill qa-automatizar-cenarios gerou) com foco no que é próprio de teste: falso positivo, teste instável, espera fixa, massa compartilhada, cobertura do risco e padrão do projeto. Feedback construtivo classificado (bloqueante, importante, sugestão, detalhe) e veredito. Não altera código. Use quando pedirem para revisar automação, testes ou PR de QA."
metadata:
  version: "0.1.0"
---

# Skill: qa-revisar-automacao

Revisão de **código de teste**. Complementa a skill `code-review` do HUB, que revisa código de produção: aqui o foco são os problemas que só aparecem em automação.

Siga `references/soft-skills.md`, em especial **feedback construtivo**, e `references/padroes-automacao.md`. **Não altere código**: só revise e sugira.

---

## 1. Definir o alvo

- PR, branch, arquivos ou código colado. Sem indicação: as mudanças da branch atual em relação à branch principal (`git diff` local, sem push nem fetch).
- Se os testes vieram dos Casos de Teste do HUB, abra também o `doc_projeto/<história>/qa/casos_teste.md` para conferir se cada `@id:TC-...` foi coberto como pedido.

## 2. O que avaliar (por ordem de importância)

1. **Confiabilidade**
   - Falso positivo: teste que passa sem validar nada (sem asserção, asserção só de status, `try/catch` que engole erro, asserção em variável e não no resultado).
   - Falso negativo: teste que falha por motivo alheio ao comportamento.
   - Instável: espera fixa, dependência de ordem, massa compartilhada, horário/data fixos, seletor frágil.
2. **Cobertura do risco**: valida o resultado de negócio ou só o status? Faltam caminhos de erro e bordas que o cenário pedia? O `Then` do cenário virou asserção?
3. **Segurança**: token, senha ou dado real no código, log ou evidência; SSL desligado sem justificativa.
4. **Padrão do projeto**: Page Object / service, seletores, nomes, evidência, hooks, estrutura de pastas, tags `@id:TC-...`.
5. **Manutenção**: duplicação, acoplamento, legibilidade, mensagens de asserção.

## 3. Formato da entrega

- Abra com 1–2 pontos **específicos** que estão bons.
- Agrupe por 🔴 bloqueante · 🟡 importante · 🔵 sugestão · ⚪ detalhe.
- Em cada ponto: `arquivo:linha` → o quê → por quê (risco) → como corrigir (descrição; código curto só quando ajudar).
- Se houver `casos_teste.md`: tabela `ID do cenário | Coberto? | Observação`.
- Feche com o veredito: **aprovar**, **aprovar com ajustes** ou **precisa de mudanças**, e o que falta para aprovar.
- Próximo passo: aplicar os 🔴 e 🟡 (pode usar `qa-automatizar-cenarios`).

## Tom

Fale do código, não da pessoa ("este teste pode passar sem validar...", e não "você esqueceu..."). Se a pessoa for iniciante, explique o conceito por trás de cada 🔴 e 🟡 com um exemplo curto.
