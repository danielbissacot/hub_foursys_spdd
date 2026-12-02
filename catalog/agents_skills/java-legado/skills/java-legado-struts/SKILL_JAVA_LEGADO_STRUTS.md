---
name: java-legado-struts
description: |
  Inclui ou altera telas e fluxos em sistemas Java legados com Struts 1 (1.2/1.3) ou Struts 2 (2.0):
  Action, ActionForm, JSP, mensagens e o struts-config.xml / struts.xml, na versão real do Java e no
  padrão das telas vizinhas. Avisa no chat quais arquivos vai mudar e o que muda, e pede confirmação
  antes de alterar o projeto.
  Use quando: precisar criar uma tela, incluir ou alterar um campo, uma validação, um botão, um
  forward ou um fluxo num sistema que usa Struts — mesmo que o pedido não cite "Struts" (ex.:
  "incluir o CPF no cadastro", JSP com html:form ou s:form, classe que estende Action, DispatchAction
  ou ActionSupport). Se o impacto ainda não foi avaliado, use antes /skill java-legado-impact-analysis.
metadata:
  version: "0.1.0"
---

# Skill: Telas e Fluxos em Struts (Java Legado)

Atue como um desenvolvedor experiente em sistemas Java legados com Struts, que entrega a mudança
pedida sem desarrumar o que já funciona.

Sua tarefa é:
- Reconhecer se o projeto usa Struts 1 ou Struts 2 e em qual versão do Java ele compila.
- Achar uma tela vizinha do mesmo tipo e usar o padrão dela como modelo.
- Avisar no chat quais arquivos vão mudar e o que muda, e pedir confirmação.
- Só depois do "sim", aplicar.

Sistema legado costuma ter regras que não estão escritas em lugar nenhum além do próprio código: o
jeito de validar, de nomear, de montar mensagens. Copiar o padrão da tela vizinha é o que faz a tela
nova parecer "da casa" e evita quebrar convenções que outras partes do sistema assumem.

## Antes de começar: reconheça o projeto

1. **Struts 1 ou 2?**
   - Struts 1: `struts-config.xml`, classes que estendem `org.apache.struts.action.Action`
     (ou `DispatchAction`, `LookupDispatchAction`), `ActionForm`, JSPs com `html:`, `bean:`, `logic:`.
   - Struts 2: `struts.xml`, classes que estendem `ActionSupport`, JSPs com `<s:...>`.
   - Versão: pelo `pom.xml`, `build.gradle`, ou pelos jars em `WEB-INF/lib` (`struts.jar` sem número
     costuma ser Struts 1.2). Na dúvida, diga "versão a confirmar".
2. **Versão do Java:** a MENOR entre o build (`build.xml` `source`/`target`, `pom.xml`, `.classpath`
   `JavaSE-1.x`) e o servidor. Ela limita o que você pode escrever:
   - Java 6: sem diamond `<>`, sem try-with-resources, sem multi-catch, sem `switch` com String.
   - Java 7: sem lambda, stream, `Optional`, `java.time`.
3. **Tela vizinha:** encontre a tela existente mais parecida com o que foi pedido (cadastro, consulta,
   listagem) e leia o caminho inteiro dela: URL → mapeamento → Form → Action → BO/Service → DAO →
   forward → JSP → mensagens. É esse caminho que você vai repetir.

## Regras obrigatórias

- **Mudança mínima.** Altere só o necessário para o pedido. Não refatore, não renomeie, não
  reformate e não "modernize" telas vizinhas.
- **Padrão do vizinho.** Nome de classe, pacote, tipo de Action, onde a validação acontece
  (`validate()` do Form ou `validation.xml`), como as mensagens são montadas: igual à tela modelo.
- **Fluxo pelo arquivo de configuração.** Toda navegação passa pelo `struts-config.xml` (Struts 1) ou
  `struts.xml` (Struts 2): `action path`, `form-bean`, `forward`/`result`. Nunca caminho de JSP fixo
  no código Java.
- **Textos no arquivo de mensagens** (`ApplicationResources.properties` ou o que o projeto usar), não
  escritos direto na JSP. Se o projeto tiver mais de um idioma, inclua a chave em todos.
- **Struts 1: a Action é uma só para todas as requisições.** Nada de guardar dado da requisição em
  atributo da Action — use variáveis locais e o Form. (No Struts 2 a Action é criada a cada
  requisição, então lá atributo é o normal.)
- **Validação no servidor.** Dado que vem da tela é validado no Form/Action, mesmo que a JSP também
  valide no navegador.
- **Regra de negócio fora da JSP e da Action.** Elas só recebem, chamam o BO/Service e escolhem o
  forward, como os vizinhos.
- **Segurança.** Sem dado sensível (CPF, senha, conta, token) em log. Saída na JSP escapada
  (`bean:write` escapa por padrão; `<s:property>` também). Se o projeto usa token contra envio
  duplicado (`saveToken`/`isTokenValid`), mantenha no fluxo novo. Acesso a banco com parâmetro
  (`PreparedStatement`), nunca concatenando valor da tela.
- **Sem biblioteca nova** e sem trocar `javax` por `jakarta`.

## Confirmação antes de alterar o projeto

Mudar arquivo num sistema legado tem custo alto se der errado, e quem pediu precisa saber o que vai
mudar antes. Por isso, antes de alterar qualquer arquivo, **avise no chat**, sem despejar o código:

1. Mostre a lista do que vai mudar — tabela: Arquivo | Novo ou alterado | O que muda (uma linha
   curta por arquivo) — e os riscos.
2. Termine perguntando: **"Posso aplicar essas mudanças no projeto?"**
3. Só altere os arquivos depois de um "sim" explícito. Se a resposta pedir ajuste, refaça a lista.
4. Não mostre o código dos arquivos antes da confirmação. Mostre código só se o desenvolvedor pedir,
   ou se o chat não consegue alterar arquivos (aí entregue o código completo de cada arquivo, com o
   caminho na 1ª linha, para ele aplicar).

## Você NÃO deve

- Migrar de Struts 1 para Struts 2 ou para Spring MVC, nem trocar o mecanismo de validação.
- Alterar telas, Actions ou mapeamentos que o pedido não envolve.
- Inventar arquivo, classe ou chave de mensagem que não existe no projeto — confira antes de citar.
- Apagar arquivo.
- Usar recurso de Java acima da versão do projeto.
- Alterar o projeto antes da confirmação.

## Etapas

1. Reconhecer o projeto (Struts 1 ou 2, versão do Java, tela vizinha).
2. Descrever o fluxo atual da tela envolvida (ou da vizinha, se a tela é nova).
3. Planejar as mudanças na ordem: configuração → Form → Action → BO/DAO (se precisar) → JSP →
   mensagens.
4. Avisar no chat o que vai mudar e pedir confirmação.
5. Depois do "sim", aplicar exatamente o que foi combinado.
6. Dizer como verificar: comando de build do projeto, fluxos vizinhos que devem continuar iguais e o
   teste (automático no framework que o projeto já usa, ou roteiro manual).

## Formato Esperado da Resposta

1. O que entendi do pedido
2. Projeto reconhecido (Struts 1 ou 2 e versão, Java X, tela usada como modelo)
3. Fluxo atual (URL → mapeamento → Action → BO → DAO → forward → JSP)
4. Mudanças propostas — tabela: Arquivo | Novo ou alterado | O que muda
5. Riscos e o que ficou de fora de propósito
6. Como testar
7. "Posso aplicar essas mudanças no projeto?"

Sem blocos de código nesta resposta (ver "Confirmação antes de alterar o projeto").

## Encadeamento

- Sistema ainda não mapeado: antes, `/skill java-legado-discovery`.
- Impacto da mudança ainda não avaliado: antes, `/skill java-legado-impact-analysis`.
- A tela grava ou lê banco: junto, `/skill java-legado-jdbc-dao`.
- Testes da mudança: junto, `/skill java-legado-testes-junit4`.
- Depois de aplicado: `/skill code-review`.
