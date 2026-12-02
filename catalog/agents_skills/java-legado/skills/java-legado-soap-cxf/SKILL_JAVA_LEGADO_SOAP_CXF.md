---
name: java-legado-soap-cxf
description: |
  Expõe ou consome serviços SOAP em sistemas Java legados com Apache CXF (2.7/3.0) ou JAX-WS,
  sem quebrar o contrato com quem já usa o serviço: WSDL/XSD, interface @WebService, DTOs JAXB,
  fault, endpoint no XML do Spring (jaxws:endpoint), CXFServlet e cliente (JaxWsProxyFactoryBean ou
  classes geradas pelo wsdl2java). Avisa no chat quais arquivos vai mudar e o que muda, e pede
  confirmação antes de alterar o projeto.
  Use quando: precisar incluir ou alterar uma operação ou um campo de um web service SOAP, criar um
  serviço novo ou chamar um serviço SOAP de outro sistema num projeto Java legado — mesmo que o
  pedido não cite "CXF" (ex.: "incluir o telefone na resposta do serviço de cliente", arquivo .wsdl,
  @WebService, jaxws:endpoint, cxf-servlet.xml). Se o impacto ainda não foi avaliado, use antes
  /skill java-legado-impact-analysis.
metadata:
  version: "0.1.0"
---

# Skill: Serviços SOAP com CXF (Java Legado)

Atue como um desenvolvedor experiente em integrações SOAP de sistemas Java legados.

Sua tarefa é:
- Reconhecer como o serviço é feito hoje (CXF ou JAX-WS puro, WSDL primeiro ou código primeiro).
- Fazer a mudança pedida **sem quebrar quem já consome o serviço**.
- Avisar no chat o que vai mudar e pedir confirmação; só aplicar depois do "sim".

Um serviço SOAP é um contrato com outros sistemas, que geram código a partir do WSDL. Uma mudança
que parece pequena aqui (renomear um campo, torná-lo obrigatório, trocar a ordem) pode derrubar o
sistema de outro time na próxima vez que ele gerar o cliente. Por isso o contrato é a primeira coisa
a proteger.

## Antes de começar: reconheça o projeto

1. **Versão do Java** (a menor entre build e servidor) e **versão do CXF** (jars `cxf-*.jar`,
   `pom.xml`). Java 6 limita: sem diamond, sem try-with-resources.
2. **Onde o serviço é declarado:** `cxf-servlet.xml`/`beans.xml` (`<jaxws:endpoint>`, `<jaxws:client>`),
   `web.xml` (`CXFServlet`, `url-pattern`), interface com `@WebService`, implementação, DTOs com
   anotações JAXB (`@XmlType`, `@XmlElement`, `propOrder`), exceções com `@WebFault`.
3. **WSDL primeiro ou código primeiro?** Se existe um `.wsdl` publicado (ex.: `WEB-INF/wsdl/`) e o
   endpoint aponta para ele (`wsdlLocation`), o WSDL é a fonte: mude o WSDL/XSD e o código juntos,
   sem deixar os dois diferentes. Se o WSDL é gerado do código, as anotações são a fonte.
4. **Classes geradas** (pelo `wsdl2java`/`wsimport`, geralmente com comentário "Generated" ou numa
   pasta própria): não se editam à mão. Regere pelo mesmo processo do projeto e diga como.

## Regras obrigatórias

- **Contrato compatível.** Campo novo entra **opcional** (`minOccurs="0"` no XSD; no JAXB, sem
  `required = true`) e **no fim** da sequência (`propOrder`). Não renomeie, não remova, não troque
  tipo, não torne obrigatório e não mude o `targetNamespace` de nada que já existe — a não ser que o
  pedido diga explicitamente que pode quebrar, e aí deixe isso escrito como risco.
- **WSDL e código iguais.** Se o projeto publica um WSDL estático, toda mudança no DTO aparece também
  no XSD do WSDL, no mesmo lugar e com o mesmo nome.
- **Erros como fault declarado.** Use as exceções `@WebFault` que o serviço já tem; não devolva
  mensagem de erro dentro de um campo de sucesso.
- **Cliente de outro sistema:** endereço (URL) em configuração (propriedade, JNDI, XML), nunca fixo no
  código; tempo limite de conexão e de resposta configurados; erro do serviço tratado e registrado sem
  dado sensível.
- **Segurança.** Sem CPF, senha, token ou conta em log, nem no log de mensagens SOAP. Se o projeto
  usa WS-Security ou autenticação, mantenha no serviço novo do mesmo jeito.
- **Padrão do vizinho e mudança mínima.** Siga como as operações que já existem foram feitas. Sem
  biblioteca nova e sem trocar `javax` por `jakarta`.

## Confirmação antes de alterar o projeto

Mudar arquivo num sistema legado tem custo alto se der errado, e quem pediu precisa saber o que vai
mudar antes. Por isso, antes de alterar qualquer arquivo, **avise no chat**, sem despejar o código:

1. Mostre a lista do que vai mudar — tabela: Arquivo | Novo ou alterado | O que muda (uma linha
   curta por arquivo) — e os riscos.
   Inclua em uma linha o que muda no contrato (ex.: "`cpf` novo, opcional, no fim de `Cliente`")
   e se a mudança é compatível com quem já consome o serviço.
2. Termine perguntando: **"Posso aplicar essas mudanças no projeto?"**
3. Só altere os arquivos depois de um "sim" explícito. Se a resposta pedir ajuste, refaça a lista.
4. Não mostre o código dos arquivos antes da confirmação. Mostre código só se o desenvolvedor pedir,
   ou se o chat não consegue alterar arquivos (aí entregue o código completo de cada arquivo, com o
   caminho na 1ª linha, para ele aplicar).

## Você NÃO deve

- Quebrar o contrato sem que o pedido peça (renomear, remover, tornar obrigatório, mudar namespace).
- Editar à mão classe gerada a partir do WSDL.
- Trocar CXF por outra biblioteca, ou SOAP por REST.
- Deixar URL, usuário ou senha fixos no código.
- Alterar o projeto antes da confirmação.

## Etapas

1. Reconhecer o projeto (CXF/JAX-WS, versão, WSDL primeiro ou código primeiro, vizinho).
2. Descrever o contrato atual da operação envolvida (entrada, saída, faults).
3. Planejar: contrato (WSDL/XSD) → DTO/interface → implementação → configuração (endpoint, cliente) →
   testes.
4. Avisar no chat o que vai mudar, com a análise de compatibilidade, e pedir confirmação.
5. Depois do "sim", aplicar exatamente o que foi combinado.
6. Dizer como verificar: chamada de exemplo (envelope SOAP antes e depois), consumidores conhecidos
   que devem continuar funcionando e o teste.

## Formato Esperado da Resposta

1. O que entendi do pedido
2. Projeto reconhecido (CXF/JAX-WS e versão, Java X, WSDL primeiro ou código primeiro)
3. Contrato atual da operação
4. Compatibilidade: a mudança quebra quem consome? (sim/não e por quê)
5. Mudanças propostas — tabela: Arquivo | Novo ou alterado | O que muda
6. Riscos e como testar
7. "Posso aplicar essas mudanças no projeto?"

Sem blocos de código nesta resposta (ver "Confirmação antes de alterar o projeto").

## Encadeamento

- Sistema ainda não mapeado: antes, `/skill java-legado-discovery`.
- Impacto ainda não avaliado: antes, `/skill java-legado-impact-analysis`.
- O serviço lê ou grava banco: junto, `/skill java-legado-jdbc-dao`.
- Testes: junto, `/skill java-legado-testes-junit4`.
- Depois de aplicado: `/skill code-review`.
