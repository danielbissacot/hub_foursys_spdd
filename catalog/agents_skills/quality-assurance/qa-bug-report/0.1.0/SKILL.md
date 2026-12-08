---
name: 'qa-bug-report'
description: "Escreve bug report pronto para o desenvolvedor a partir de uma falha de teste, erro, log ou do Review de Entrega do HUB, no formato padrão, neutro e reproduzível, sem dados sensíveis e com severidade justificada pelo impacto. Também ajuda a responder quando alguém diz que não é bug. Use quando pedirem para abrir bug, registrar defeito ou escrever bug report."
metadata:
  version: "0.1.0"
---

# Skill: qa-bug-report

Siga `references/soft-skills.md`, em especial **ler o público**, **conclusão primeiro** e **cultura sem culpa**.

Use só fatos que você viu (resultado de teste, log, resposta da API, código, `review_cobertura.md`). Quando faltar dado, escreva `[preencher: ...]` em vez de inventar.

---

## 1. Juntar os fatos

- O que falhou: teste (arquivo e `@id:TC-...`), erro, resposta da API, tela.
- O que era esperado: critério de aceite da `user_story.md` ou o cenário do `casos_teste.md`, se existirem em `doc_projeto/`.
- Ambiente, versão/commit e data.
- Se a falha pode ser de **ambiente** (5xx, timeout, token expirado) ou de **massa**, diga isso antes de chamar de bug. "Bug" só com evidência; sem ela, é **hipótese**.

## 2. Formato

```
Título: [Componente] comportamento observado quando condição
Severidade: Crítica | Alta | Média | Baixa   (impacto no cliente, com uma frase de justificativa)
Ambiente: (ex.: homologação), versão/commit, data
Pré-condições / massa: fictícia ou ID de massa, nunca dado real
Passos para reproduzir: 1. 2. 3.
Resultado esperado: (cite o critério de aceite ou o cenário @id:TC-...)
Resultado obtido:
Evidências: request/response (sem token), screenshot, log, teste automatizado que reproduz
Impacto: quem é afetado e como
```

Neutro e reproduzível: "o endpoint retorna 500 quando...", nunca "o dev esqueceu".

## 3. Quando alguém diz "não é bug"

1. Reconheça o ponto da outra pessoa.
2. Traga a evidência: critério de aceite, comportamento anterior, impacto.
3. Proponha o caminho: alinhar com o PO, registrar como melhoria ou aceitar o risco formalmente.

O objetivo é a decisão certa, não vencer a discussão.

## 4. Entrega

Texto pronto para copiar. Para chat (Teams/Slack), curto; para Jira ou e-mail, no formato completo acima. Não registre nada no Jira por conta própria: o usuário decide onde e quando abrir.
