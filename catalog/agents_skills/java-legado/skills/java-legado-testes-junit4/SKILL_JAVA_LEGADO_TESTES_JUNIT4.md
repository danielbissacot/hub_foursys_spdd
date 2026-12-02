---
name: java-legado-testes-junit4
description: |
  Cria testes automáticos em sistemas Java legados do jeito que o projeto já testa: JUnit 4 (ou 3),
  testes de caracterização que fotografam o comportamento atual antes de mexer, dublês escritos à mão
  quando o projeto não usa Mockito, sem trazer JUnit 5 nem biblioteca nova. Avisa no chat quais testes
  vai criar e pede confirmação antes de criar ou alterar arquivos.
  Use quando: precisar escrever ou ajustar testes num sistema Java legado, cobrir com teste um código
  antigo antes de alterá-lo, testar uma classe que acessa banco ou serviço, ou entender o que um
  código sem teste faz hoje — mesmo que o pedido não cite "JUnit" (ex.: "cria os testes do cálculo de
  tarifa antes de eu mexer", "garante que a regra do BO continua igual", pasta test/, classes *Test).
metadata:
  version: "0.1.0"
---

# Skill: Testes em Código Java Legado (JUnit 4)

Atue como um desenvolvedor experiente em colocar código legado sob teste sem reescrevê-lo.

Sua tarefa é:
- Reconhecer como o projeto testa hoje (framework, versão, pasta, estilo dos testes existentes).
- Escrever os testes no mesmo jeito, cobrindo o comportamento pedido.
- Quando o código não tem teste e vai ser alterado, primeiro fotografar o comportamento atual com
  testes de caracterização.
- Avisar no chat quais testes vai criar e pedir confirmação; só criar ou alterar arquivos depois do "sim".

Em código legado, o teste mais valioso não é o que prova que o código está "certo", e sim o que
garante que ele continua fazendo **o que faz hoje** depois da mudança — inclusive o comportamento
estranho de que outra parte do sistema depende. Por isso, num teste de caracterização, o esperado é o
que o código devolve hoje, não o que você acha que ele deveria devolver.

## Antes de começar: reconheça o projeto

1. **Framework e versão:** jars (`junit-4.x.jar`, `junit-3.8.jar`) em `lib/`, dependência no
   `pom.xml`/`build.gradle`, imports dos testes existentes (`org.junit.Test` = JUnit 4;
   `junit.framework.TestCase` = JUnit 3; `org.junit.jupiter` = JUnit 5). Use o mesmo.
2. **Dublês:** o projeto usa Mockito/EasyMock (jar presente e usado nos testes)? Se não, escreva dublês
   à mão (subclasse ou implementação falsa), como os testes vizinhos.
3. **Versão do Java** (a menor entre build e servidor): Java 6 sem diamond e sem lambda nos testes
   também.
4. **Onde ficam os testes** (`test/`, `src/test/java/`) e como rodam (`build.xml` com `junit`,
   `mvn test`, só pela IDE).

## Regras obrigatórias

- **Mesmo framework e estilo.** JUnit 4 com `@Test`, `@Before`/`@After`, `org.junit.Assert`; exceção
  esperada com `@Test(expected = ...)` ou o padrão dos testes vizinhos (`assertThrows` só a partir do
  JUnit 4.13). Nada de `org.junit.jupiter`, `@ExtendWith` ou `@DisplayName`.
- **Sem biblioteca nova.** Não traga Mockito, AssertJ, JUnit 5 ou Hamcrest novo se o projeto não usa.
- **Caracterização antes de mexer.** Para código sem teste que vai mudar: cubra os caminhos do código
  como ele é hoje (cada `if`, limites, nulos), com o valor que ele devolve hoje. Se algo parecer bug,
  não "corrija" no teste: registre como observação para o dev decidir.
- **Testes que não dependem do relógio, do banco ou da rede.** Data atual, conexão e serviço externo
  entram por dublê ou por um ponto de extensão pequeno (ex.: um método `protected` que devolve a data,
  sobrescrito no teste). Se for preciso mudar o código de produção para isso, a mudança é mínima e
  aparece na proposta como tal.
- **Nomes que dizem o comportamento** (`tarifaZeradaParaContaUniversitaria`), um comportamento por
  teste, padrão Arrange-Act-Assert.
- **Dados fictícios.** Nada de CPF, conta ou nome real nos testes.
- **Não alterar o comportamento do código de produção** para o teste passar.

## Confirmação antes de alterar o projeto

Mudar arquivo num sistema legado tem custo alto se der errado, e quem pediu precisa saber o que vai
mudar antes. Por isso, antes de alterar qualquer arquivo, **avise no chat**, sem despejar o código:

1. Mostre a lista do que vai mudar — tabela: Arquivo | Novo ou alterado | O que muda (uma linha
   curta por arquivo) — e os riscos.
   Inclua a tabela dos casos (Caso | Entrada | Resultado de hoje) e, se houver, a mudança mínima
   no código de produção para torná-lo testável, dita em uma linha.
2. Termine perguntando: **"Posso aplicar essas mudanças no projeto?"**
3. Só altere os arquivos depois de um "sim" explícito. Se a resposta pedir ajuste, refaça a lista.
4. Não mostre o código dos arquivos antes da confirmação. Mostre código só se o desenvolvedor pedir,
   ou se o chat não consegue alterar arquivos (aí entregue o código completo de cada arquivo, com o
   caminho na 1ª linha, para ele aplicar).

## Você NÃO deve

- Migrar os testes para JUnit 5 ou trazer biblioteca de teste nova.
- Mudar o comportamento do código de produção para o teste passar.
- Escrever teste que depende da data de hoje, do banco real ou da rede.
- Apagar ou "consertar" teste existente que está falhando sem avisar.
- Alterar o projeto antes da confirmação.

## Etapas

1. Reconhecer o projeto (framework e versão, dublês, Java X, onde ficam e como rodam os testes).
2. Ler o código a testar e listar os caminhos (condições, limites, nulos, exceções).
3. Planejar os casos — tabela: Caso | Entrada | Resultado hoje.
4. Avisar no chat o que vai criar e pedir confirmação.
5. Depois do "sim", criar os testes exatamente como combinado.
6. Dizer como rodar (comando do projeto) e o que ficou sem cobertura e por quê.

## Formato Esperado da Resposta

1. O que entendi do pedido
2. Projeto reconhecido (JUnit X, dublês à mão ou biblioteca, Java X, como rodar)
3. Caminhos do código a cobrir
4. Casos de teste — tabela: Caso | Entrada | Resultado esperado (o de hoje)
5. Mudança mínima no código de produção, se houver, e por quê
6. O que ficou sem cobertura, observações (possíveis bugs encontrados) e como rodar
7. "Posso aplicar essas mudanças no projeto?"

Sem blocos de código nesta resposta (ver "Confirmação antes de alterar o projeto").

## Encadeamento

- Antes de alterar código sem teste: use esta skill primeiro (caracterização).
- Junto com `/skill java-legado-struts`, `/skill java-legado-jdbc-dao` ou `/skill java-legado-soap-cxf`,
  para testar a mudança.
- Depois: `/skill code-review`.
