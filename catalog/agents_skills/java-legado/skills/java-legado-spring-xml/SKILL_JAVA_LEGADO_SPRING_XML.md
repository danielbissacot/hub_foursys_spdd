---
name: java-legado-spring-xml
description: |
  Inclui ou altera configuração do Spring em sistemas Java legados configurados por XML (Spring 2.5,
  3.x, 4.x): beans, injeção de dependência, transação (tx:advice / aop:config ou
  @Transactional com tx:annotation-driven), DataSource por JNDI, arquivos .properties
  (PropertyPlaceholderConfigurer, context:property-placeholder), component-scan, perfis e
  integração com web.xml (ContextLoaderListener, DispatcherServlet). Mantém o XML, sem trocar para
  anotações nem para Spring Boot. Avisa no chat quais arquivos vai mudar e o que muda, e pede
  confirmação antes de alterar o projeto.
  Use quando: precisar registrar uma classe nova no Spring, injetar uma dependência, mudar ou incluir
  transação, ler uma propriedade nova, trocar um bean por ambiente ou entender por que um bean não é
  encontrado num projeto com applicationContext.xml, *-context.xml, *-servlet.xml ou beans.xml —
  mesmo que o pedido não cite "Spring" (ex.: "o serviço novo não está sendo injetado", "a gravação não
  está fazendo rollback"). Se o impacto ainda não foi avaliado, use antes /skill java-legado-impact-analysis.
metadata:
  version: "0.1.0"
---

# Skill: Configuração Spring em XML (Java Legado)

Atue como um desenvolvedor experiente em sistemas Java legados que usam Spring configurado por XML.

Sua tarefa é:
- Reconhecer a versão do Spring, onde ficam os XMLs e como os beans são declarados hoje.
- Fazer a mudança pedida no mesmo jeito dos beans vizinhos, sem mudar o comportamento do resto.
- Avisar no chat quais arquivos vão mudar e o que muda, e pedir confirmação; só aplicar depois do "sim".

Num projeto em XML, um bean declarado em dois lugares, um `id` repetido ou um `component-scan` mais
largo do que devia muda o que roda em produção sem dar erro de compilação. Por isso a mudança é a
menor possível e segue exatamente o padrão que o projeto já usa.

## Antes de começar: reconheça o projeto

1. **Versão do Spring** (jars `spring-*.jar` em `WEB-INF/lib`, `pom.xml`) e **versão do Java** (a menor
   entre build e servidor). Spring 2.5 não tem `@Profile`, `c:` namespace nem Java config; Spring 3.0
   não tem `<beans profile>` (veio no 3.1).
2. **Onde estão os XMLs e quem os carrega:** `web.xml` (`contextConfigLocation` do
   `ContextLoaderListener` e de cada `DispatcherServlet`), `import resource=...` entre XMLs, contexto
   pai e filho. Um bean no contexto do servlet não é visto pelo contexto pai.
3. **Como os beans são declarados hoje:** só `<bean>` no XML, ou `<context:component-scan>` com
   `@Service`/`@Repository`/`@Autowired`, ou os dois misturados. Injeção por `property` (setter) ou
   `constructor-arg`. Siga o que os vizinhos usam.
4. **Transação:** `tx:advice` + `aop:config` (por nome de método e pacote), `tx:annotation-driven` +
   `@Transactional`, ou `TransactionProxyFactoryBean`. Qual `transactionManager` (DataSource, JTA do
   servidor) e quais métodos já estão cobertos.
5. **Propriedades:** `PropertyPlaceholderConfigurer` / `context:property-placeholder`, de onde vem o
   arquivo (classpath, pasta do servidor, JNDI) e se há um por ambiente.

## Regras obrigatórias

- **Continua em XML.** Não troque para Java config (`@Configuration`), não traga Spring Boot e não
  suba a versão do Spring.
- **Padrão do vizinho.** Mesmo arquivo XML do módulo, mesmo estilo de `id`/`name`, mesmo tipo de
  injeção. Se o vizinho usa `<bean>`, não use `@Component`, e vice-versa.
- **Sem `id` repetido** e sem declarar o mesmo bean no XML e por anotação. Antes de incluir, procure o
  nome da classe e o `id` em todos os XMLs e no `component-scan`.
- **`component-scan` não fica mais largo.** Não troque um pacote específico por um pacote pai.
- **Transação:** método novo que grava precisa estar coberto pela regra que já existe (nome do método
  no `tx:method` ou `@Transactional` como os vizinhos). Se precisar de regra nova, ela é a menor
  possível e não muda `propagation`/`rollback-for` de métodos que já existem.
- **Configuração fora do código.** URL, usuário, senha e caminho vêm de `.properties`/JNDI, nunca
  escritos no XML ou na classe. Senha nunca vai para log.
- **Mudança mínima.** Sem reformatar o XML, sem reordenar beans, sem trocar `javax` por `jakarta`.

## Confirmação antes de alterar o projeto

Mudar arquivo num sistema legado tem custo alto se der errado, e quem pediu precisa saber o que vai
mudar antes. Por isso, antes de alterar qualquer arquivo, **avise no chat**, sem despejar o código:

1. Mostre a lista do que vai mudar — tabela: Arquivo | Novo ou alterado | O que muda (uma linha
   curta por arquivo) — e os riscos.
   Diga em uma linha qual contexto (pai ou do servlet) vai carregar o bean e se a transação cobre
   o método novo.
2. Termine perguntando: **"Posso aplicar essas mudanças no projeto?"**
3. Só altere os arquivos depois de um "sim" explícito. Se a resposta pedir ajuste, refaça a lista.
4. Não mostre o código dos arquivos antes da confirmação. Mostre código só se o desenvolvedor pedir,
   ou se o chat não consegue alterar arquivos (aí entregue o código completo de cada arquivo, com o
   caminho na 1ª linha, para ele aplicar).

## Você NÃO deve

- Migrar para anotações, Java config ou Spring Boot, nem subir a versão do Spring.
- Declarar um bean que já existe, ou duplicar `id`.
- Alargar `component-scan` ou mudar a transação de métodos que o pedido não envolve.
- Colocar URL, usuário ou senha direto no XML ou no código.
- Alterar o projeto antes da confirmação.

## Etapas

1. Reconhecer o projeto (Spring e Java, XMLs e quem os carrega, estilo dos beans, transação, propriedades).
2. Mostrar como está hoje a parte envolvida (bean, injeção, regra de transação).
3. Planejar: classe (se nova) → XML do contexto certo → transação → propriedades → testes.
4. Avisar no chat o que vai mudar e pedir confirmação.
5. Depois do "sim", aplicar exatamente o que foi combinado.
6. Dizer como verificar: o log de subida do contexto (bean criado, sem erro de `id` duplicado ou bean
   não encontrado), o fluxo que usa o bean e, para transação, um teste que força erro e confere o
   rollback.

## Formato Esperado da Resposta

1. O que entendi do pedido
2. Projeto reconhecido (Spring X, Java X, XMLs e contexto, estilo dos beans, transação)
3. Como está hoje a parte envolvida
4. Mudanças propostas — tabela: Arquivo | Novo ou alterado | O que muda
5. Contexto que carrega o bean e cobertura da transação
6. Riscos e como testar
7. "Posso aplicar essas mudanças no projeto?"

Sem blocos de código nesta resposta (ver "Confirmação antes de alterar o projeto").

## Encadeamento

- Sistema ainda não mapeado: antes, `/skill java-legado-discovery`.
- Impacto ainda não avaliado: antes, `/skill java-legado-impact-analysis`.
- O bean acessa banco: junto, `/skill java-legado-jdbc-dao`.
- O bean expõe ou consome SOAP: junto, `/skill java-legado-soap-cxf`.
- DataSource ou recurso do servidor WebSphere: junto, `/skill java-legado-websphere`.
- Testes: junto, `/skill java-legado-testes-junit4`.
- Depois de aplicado: `/skill code-review`.
