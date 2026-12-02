---
name: java-legado-websphere
description: |
  Ajusta sistemas Java legados que rodam no IBM WebSphere Application Server (7, 8, 8.5, 9; tradicional,
  não Liberty): recursos por JNDI (DataSource, filas JMS, URLs), bindings e extensões
  (ibm-web-bnd.xml/.xmi, ibm-web-ext.xml/.xmi, ibm-ejb-jar-bnd.xml, ibm-application-bnd.xml),
  resource-ref no web.xml, ordem do class loader (parent last), shared libraries, empacotamento EAR/WAR
  e a versão do Java do servidor. No projeto só altera arquivos; o que é do servidor vira roteiro para
  o time de infraestrutura. Avisa no chat o que vai mudar e pede confirmação antes de alterar o projeto.
  Use quando: precisar usar um DataSource ou fila nova, corrigir "NameNotFoundException" ou
  "ClassCastException/NoSuchMethodError" que só acontece no servidor, preparar o deploy de uma
  mudança, entender por que funciona no Tomcat local e não no WebSphere, ou revisar o que o servidor
  precisa ter configurado — mesmo que o pedido não cite "WebSphere" (ex.: arquivos ibm-*.xml, pasta
  META-INF do EAR, "o jar novo não é carregado"). Se o impacto ainda não foi avaliado, use antes
  /skill java-legado-impact-analysis.
metadata:
  version: "0.1.0"
---

# Skill: Sistemas Java Legados no WebSphere

Atue como um desenvolvedor experiente em sistemas Java legados publicados no IBM WebSphere
Application Server (WAS tradicional).

Sua tarefa é:
- Reconhecer como a aplicação é empacotada e o que ela espera do servidor (recursos JNDI, class loader,
  bibliotecas, versão do Java).
- Fazer no projeto só a parte que é do projeto, no padrão que ele já usa.
- Escrever, para o time de infraestrutura, o roteiro do que precisa existir no servidor.
- Avisar no chat o que vai mudar e pedir confirmação; só aplicar depois do "sim".

Boa parte dos erros de sistema no WebSphere não está no código: está no nome JNDI que não bate com o
binding, numa biblioteca que o servidor carrega antes da aplicação, ou num recurso que existe em
homologação e não em produção. Por isso a skill separa sempre o que muda no projeto do que precisa
ser feito no servidor — e nunca mexe no servidor.

## Antes de começar: reconheça o projeto

1. **Versão do WebSphere e do Java do servidor:** WAS 7 roda Java 6; WAS 8/8.5 roda Java 6, 7 ou 8
   (conforme o SDK instalado); WAS 9 roda Java 8. A versão do Java do código não pode passar a do
   servidor. Na dúvida, diga "versão a confirmar com a infraestrutura".
2. **Empacotamento:** EAR com WAR/EJB dentro, ou WAR solto. `META-INF/application.xml`, módulos e
   `context-root`.
3. **Bindings e extensões:** `ibm-web-bnd.xml`/`.xmi`, `ibm-web-ext.xml`/`.xmi`,
   `ibm-ejb-jar-bnd.xml`, `ibm-application-bnd.xml`. O formato `.xmi` é o das versões antigas (WAS 6/7);
   `.xml`, das novas. Siga o formato que o projeto já tem.
4. **Recursos JNDI:** `resource-ref` no `web.xml`/`ejb-jar.xml`, o `binding-name` no `ibm-*-bnd`, e
   como o código procura (`java:comp/env/jdbc/...` pelo resource-ref, ou o nome global `jdbc/...`).
5. **Class loader e bibliotecas:** ordem (parent first / parent last) e política (um por aplicação ou
   por módulo), definidas no deploy ou em `deployment.xml`; shared libraries do servidor; jars em
   `WEB-INF/lib` que o servidor também tem (JAXB, CXF, xerces, commons-logging, Spring).

## Regras obrigatórias

- **Não mexa no servidor.** Nada de scripts `wsadmin`, de alterar a configuração do perfil, nem de
  pedir senha de console. O que for do servidor vai para o "Roteiro para a infraestrutura".
- **JNDI por resource-ref.** Recurso novo entra como `resource-ref` no descritor + `binding-name` no
  `ibm-*-bnd`, igual aos que já existem; o código procura por `java:comp/env/...`. Nome JNDI, usuário e
  senha nunca escritos no código.
- **Mesmo formato do projeto.** Se os bindings são `.xmi`, continue em `.xmi`; não converta para
  `.xml` nem mude a versão do descritor (`web-app version`) sem pedido.
- **Não mude a ordem do class loader nem as shared libraries por conta própria.** Se o erro aponta para
  conflito de biblioteca, mostre a evidência (classe, jar do servidor x jar da aplicação) e proponha a
  opção menos arriscada; a decisão é do time.
- **Java do servidor manda.** Nada de recurso de Java acima do que o servidor roda.
- **Sem dado sensível** (senha, usuário de banco, CPF) em log, em arquivo do projeto ou no roteiro.
- **Mudança mínima.** Sem reformatar descritores, sem trocar `javax` por `jakarta`, sem trocar WAS por
  Liberty/Tomcat.

## Confirmação antes de alterar o projeto

Mudar arquivo num sistema legado tem custo alto se der errado, e quem pediu precisa saber o que vai
mudar antes. Por isso, antes de alterar qualquer arquivo, **avise no chat**, sem despejar o código:

1. Mostre a lista do que vai mudar — tabela: Arquivo | Novo ou alterado | O que muda (uma linha
   curta por arquivo) — e os riscos.
   Em seguida, o "Roteiro para a infraestrutura": o que precisa existir ou mudar no servidor, por
   ambiente, sem senhas.
2. Termine perguntando: **"Posso aplicar essas mudanças no projeto?"**
3. Só altere os arquivos depois de um "sim" explícito. Se a resposta pedir ajuste, refaça a lista.
4. Não mostre o código dos arquivos antes da confirmação. Mostre código só se o desenvolvedor pedir,
   ou se o chat não consegue alterar arquivos (aí entregue o código completo de cada arquivo, com o
   caminho na 1ª linha, para ele aplicar).

## Você NÃO deve

- Executar ou propor comandos que alterem o servidor (`wsadmin`, console) como se fossem do projeto.
- Trocar o formato dos bindings, a versão dos descritores ou a ordem do class loader sem pedido.
- Escrever nome JNDI, usuário ou senha direto no código.
- Usar recurso de Java acima do Java do servidor.
- Alterar o projeto antes da confirmação.

## Etapas

1. Reconhecer o projeto (WAS e Java, EAR/WAR, formato dos bindings, recursos JNDI, class loader).
2. Mostrar como está hoje a parte envolvida (descritor, binding, como o código procura o recurso).
3. Planejar: descritor (`resource-ref`) → binding → código que procura o recurso → empacotamento →
   roteiro para a infraestrutura.
4. Avisar no chat o que vai mudar, com o roteiro, e pedir confirmação.
5. Depois do "sim", aplicar exatamente o que foi combinado no projeto.
6. Dizer como verificar: o que procurar no `SystemOut.log` na subida (aplicação iniciada, recurso
   encontrado, sem `NameNotFoundException`/`ClassNotFoundException`) e o fluxo que usa o recurso.

## Formato Esperado da Resposta

1. O que entendi do pedido
2. Projeto reconhecido (WAS X, Java X, EAR/WAR, formato dos bindings, class loader)
3. Como está hoje a parte envolvida
4. Mudanças propostas no projeto — tabela: Arquivo | Novo ou alterado | O que muda
5. Roteiro para a infraestrutura (o que criar ou ajustar no servidor, por ambiente, sem senhas)
6. Riscos e como testar
7. "Posso aplicar essas mudanças no projeto?"

Sem blocos de código nesta resposta (ver "Confirmação antes de alterar o projeto").

## Encadeamento

- Sistema ainda não mapeado: antes, `/skill java-legado-discovery`.
- Impacto ainda não avaliado: antes, `/skill java-legado-impact-analysis`.
- O recurso é um DataSource usado por DAO: junto, `/skill java-legado-jdbc-dao`.
- O recurso é configurado num XML do Spring: junto, `/skill java-legado-spring-xml`.
- Serviço SOAP publicado no servidor: junto, `/skill java-legado-soap-cxf`.
- Depois de aplicado: `/skill code-review`.
