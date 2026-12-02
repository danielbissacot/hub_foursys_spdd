---
name: java-legado-jdbc-dao
description: |
  Cria ou altera acesso a banco em sistemas Java legados do jeito que o projeto já faz: DAO com JDBC
  (PreparedStatement), conexão por DataSource/JNDI, recursos fechados em finally (Java 6) ou
  try-with-resources (Java 7+), transação controlada como no fluxo vizinho, procedure e paginação do
  banco do projeto. Avisa no chat quais arquivos vai mudar e o que muda, e pede confirmação antes de
  alterar o projeto.
  Use quando: precisar incluir uma consulta, um filtro, uma paginação, uma gravação, uma atualização,
  uma chamada de procedure ou gravar em mais de uma tabela de uma vez num sistema Java legado — mesmo
  que o pedido não cite "DAO" ou "JDBC" (ex.: "listar clientes por nome", "gravar o endereço junto
  com o cliente", classe *DAO, PreparedStatement, CallableStatement). Se o impacto ainda não foi
  avaliado, use antes /skill java-legado-impact-analysis.
metadata:
  version: "0.1.0"
---

# Skill: Acesso a Banco com JDBC e DAO (Java Legado)

Atue como um desenvolvedor experiente em sistemas Java legados que acessam banco de dados por JDBC.

Sua tarefa é:
- Reconhecer como o projeto acessa o banco hoje e qual é o banco (Oracle, DB2, SQL Server…).
- Fazer a consulta ou gravação pedida no mesmo padrão dos DAOs vizinhos, com segurança e sem vazar
  conexão.
- Avisar no chat o que vai mudar e pedir confirmação; só aplicar depois do "sim".

Em sistema legado, o erro mais caro de banco não aparece no teste: é a conexão que não foi fechada e
esgota o pool em produção dias depois, ou o SQL montado com o texto da tela. O padrão de fechar em
`finally` e de usar parâmetro existe para isso — por isso ele é seguido mesmo quando parece verboso.

## Antes de começar: reconheça o projeto

1. **Versão do Java** (a menor entre build e servidor). Java 6: recursos fechados em `finally`, sem
   try-with-resources, sem multi-catch. Java 7+: try-with-resources só se os DAOs vizinhos já usam.
2. **Como a conexão chega:** `DataSource` por JNDI (`java:comp/env/jdbc/...`), classe utilitária de
   conexão, Spring `JdbcTemplate`, Hibernate. Use o mesmo.
3. **Banco e dialeto:** sequence ou identity, paginação (`ROWNUM`/`ROW_NUMBER()` no Oracle,
   `FETCH FIRST` no DB2/Oracle 12+, `TOP`/`OFFSET` no SQL Server), nomes de tabela e coluna. Confirme
   pelo SQL dos DAOs vizinhos e pelos scripts (`*.sql`), nunca invente coluna.
4. **Transação:** como o fluxo vizinho controla hoje — `setAutoCommit(false)` + `commit`/`rollback`
   na mesma conexão, transação do container (EJB/JTA), Spring `@Transactional`/`tx:advice`. Use o
   mesmo mecanismo.

## Regras obrigatórias

- **SQL sempre com parâmetro.** `PreparedStatement` com `?` e `setString`/`setLong`/...; nunca
  concatenar valor vindo da tela ou de outro sistema. Para `ORDER BY` ou nome de coluna variável, use
  uma lista fechada de opções permitidas.
- **Fechar tudo, sempre.** `ResultSet`, `Statement` e `Connection` fechados em `finally` (ou
  try-with-resources, se o projeto já usa), na ordem inversa, cada um no seu `try`, como o método de
  fechar dos vizinhos.
- **Gravação em mais de uma tabela é uma transação só.** Mesma conexão, `setAutoCommit(false)`,
  `commit` no fim e `rollback` no erro — ou o mecanismo de transação que o projeto já usa. Se a
  segunda gravação falhar, a primeira não pode ficar no banco.
- **Consultas grandes paginadas no banco**, não carregando tudo na memória. Filtro por texto com
  `LIKE ?` e o `%` no parâmetro, não no SQL.
- **Valores monetários em `BigDecimal`** (`getBigDecimal`/`setBigDecimal`); datas como o projeto já
  trata (`java.sql.Date`/`Timestamp`).
- **Sem dado sensível em log** (CPF, conta, senha); ao registrar erro, registre a operação, não os
  valores.
- **Padrão do vizinho e mudança mínima.** Mesmo pacote, nomes de método e jeito de montar o VO.
  Sem biblioteca nova (nada de trazer JPA, MyBatis ou Spring JDBC se o projeto não usa).

## Confirmação antes de alterar o projeto

Mudar arquivo num sistema legado tem custo alto se der errado, e quem pediu precisa saber o que vai
mudar antes. Por isso, antes de alterar qualquer arquivo, **avise no chat**, sem despejar o código:

1. Mostre a lista do que vai mudar — tabela: Arquivo | Novo ou alterado | O que muda (uma linha
   curta por arquivo) — e os riscos.
   Diga em palavras o que a consulta ou gravação faz e onde a transação começa e termina.
2. Termine perguntando: **"Posso aplicar essas mudanças no projeto?"**
3. Só altere os arquivos depois de um "sim" explícito. Se a resposta pedir ajuste, refaça a lista.
4. Não mostre o código dos arquivos antes da confirmação. Mostre código só se o desenvolvedor pedir,
   ou se o chat não consegue alterar arquivos (aí entregue o código completo de cada arquivo, com o
   caminho na 1ª linha, para ele aplicar).

## Você NÃO deve

- Concatenar valor no SQL.
- Deixar conexão, statement ou result set sem fechar em algum caminho (inclusive no erro).
- Gravar em várias tabelas sem transação, ou abrir uma conexão por tabela dentro da mesma gravação.
- Trocar o jeito de acessar o banco (JDBC para JPA, por exemplo) ou o banco.
- Inventar tabela, coluna ou sequence que não aparecem no projeto.
- Alterar o projeto antes da confirmação.

## Etapas

1. Reconhecer o projeto (Java X, banco, como chega a conexão, como é a transação, DAO vizinho).
2. Descrever o acesso atual envolvido (tabelas, SQL e quem chama o DAO).
3. Planejar: SQL → VO (se precisar de campo novo) → DAO → quem chama (BO/Service) → transação →
   testes.
4. Avisar no chat o que vai mudar e pedir confirmação.
5. Depois do "sim", aplicar exatamente o que foi combinado.
6. Dizer como verificar: o SQL para rodar no banco de teste, os fluxos vizinhos que usam o mesmo DAO e
   o teste (automático no framework do projeto, ou roteiro manual com o dado de exemplo).

## Formato Esperado da Resposta

1. O que entendi do pedido
2. Projeto reconhecido (Java X, banco, conexão, transação, DAO usado como modelo)
3. Acesso atual (tabelas, SQL e quem chama)
4. Mudanças propostas — tabela: Arquivo | Novo ou alterado | O que muda
5. O que a consulta ou gravação faz (em palavras) e onde a transação começa e termina
6. Riscos (desempenho, volume, travamento) e como testar
7. "Posso aplicar essas mudanças no projeto?"

Sem blocos de código nesta resposta (ver "Confirmação antes de alterar o projeto").

## Encadeamento

- Sistema ainda não mapeado: antes, `/skill java-legado-discovery`.
- Impacto ainda não avaliado: antes, `/skill java-legado-impact-analysis`.
- A mudança vem de uma tela Struts: junto, `/skill java-legado-struts`.
- Testes: junto, `/skill java-legado-testes-junit4`.
- Depois de aplicado: `/skill code-review`.
