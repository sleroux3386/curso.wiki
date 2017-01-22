# Glossário de termos usados na KEEP

# C

## [Cliente](#user-content-cliente-1)

# I

## [Interface](#user-content-interface-1)

## [Interface REST](#user-content-interface-rest-1)

## [Implementação de uma interface](#user-content-implementação-de-uma-interface-1)

# O

## [OAI-PMH](#user-content-oai-pmh-1)

# S

## [Stylesheet](#user-content-stylesheet-1)

# X

## [XSLT](#user-content-xslt-1)

---
###Cliente

A palavra "cliente" é muitas usada para descrever um programa escrito numa dada linguagem (JAVA, por exemplo) para simplificar a utilização de algo (serviço web, a maior parte dos casos). No caso do Weebox, por exemplo, o core oferece um conjunto de operações baseadas em pedidos HTTP e em mensagens em XML. Se fosse necessário escrever XML e fazer pedidos HTTP sempre que se fizesse uma nova aplicação. era muito complicado. Existe por isso um cliente para o core do Weebox, escrito em JAVA, que simplifica MUITO a utilização dos serviços. Este cliente é escrito em JAVA e é utilizado pela aplicação "community", pela aplicação "manager", pelos meus scripts de migração, entre outros.

###Interface

Na programação, uma interface é "algo" que te permite utilizar um dado software, serviço ou biblioteca sem que precises de saber como aquilo foi implementado. 

Por exemplo, podes ter uma interface que define uma função de login, que recebe dois parâmetros (o nome de utilizador e a password) e te devolve sim ou não. Não te interessa saber como a função esá implementada, se usa uma base de dados ou um ficheiro para verificar as credenciais... Apenas precisas de saber que tens de lhe dar o nome de utilizador e a password e vais receber como resposta sim ou não (em programação, usam-se Strings para parãmetros / variáveis de texto, como é o caso do nome de utilizador e da password, e usam-se Booleanos para variáveis do tipo sim / não. 

Uma interface pode depois ter várias implementações.

Na KEEP, muitas vezes ouves falar em interface REST.

###Interface REST

Existem várias formas de implementar serviços web. As duas mais conhecidas são o SOAP e o REST.

O SOAP é uma maneira "antiga" de fazer as coisas. Neste tipo de serviços, tudo está bem controlado. Tens todos os tipos de mensagens trocadas definidas, suporta "estado" (ou, pode existir alguma relação entre 2 pedidos aos serviço, como por exemplo, criar uma sessão), etc. Isto torna este tipo de serviço bastante pesado (sempre que usas um serviço SOAP, para além dos dados propriamente dito, também é enviada muita informação de controlo). O SOAP é usado muito no Archeevo (se bem que eles já têm alguns serviços REST).

O REST é uma maneira mais "recente" de fazer as coisas... É mais livre, orientado aos recursos, não tem estado (ou seja, os pedidos são sempre independentes uns dos outros) e baseia-se na troca de informação em XML. Isso faz com que este tipo de serviços seja mais leve e de mais fácil utilização. Este tipo de serviço é usado muito no RODA e no Weebox (no Weebox, aquilo podia estar melhor... não se mexe nos serviços há muitos anos...).

No HTTP, existem várias operações. Quando navegas na internet, por exemplo, ao clicar num link estás a fazer um GET a uma página. Quando preenches um formulário e carregues em "submeter", muitas vezes é feito um POST para um serviço (o POST permite, por exemplo, enviar muito mais informação). Para além destes dois (GET e POST), existe ainda o PUT, o DELETE e vários outros. Tens mais informação [aqui](http://www.w3schools.com/tags/ref_httpmethods.asp).

Imagina por exemplo que queres criar um serviço REST para a gestão de utilizadores. 

1 - Defines a estrutura XML do utilizador. Por exemplo:
```xml
<utilizador>
  <id>sguimaraes</id>
  <nome>Sara Guimarães</nome>
  <nascimento>17/10/1991</nascimento>
  <qualidades>mais que muitas</qualidades>
</utilizador>
```
2 - Defines a interface do teu serviço:

GET /users -> Retorna a lista de todos os utilizadores em XML

GET /users/sguimaraes -> Retorna o XML do utilizador sguimaraes

PUT /users -> Cria um novo utilizador (ao fazeres um PUT, podes, por exemplo, colocar o XML do utilizador no pedido)

DELETE /users/sguimaraes -> Apaga o utilizador sguimaraes

etc...

Este conjunto de operações que podes efetuar fazendo pedidos HTTP chama-se interface REST. Podes, por exemplo, espreitar os serviços REST disponibilizados pelo RODA [aqui](http://roda.eark.keep.pt/api-docs) (é um RODA antigo, mas dá pra teres uma ideia).

###Implementação de uma interface

Uma interface apenas define o comportamento esperado de algo... Podes ter uma interface que define uma função e login, que recebe 2 parâmetros (nome e password) e retorna sim ou não.

A implementação de uma  interface é que faz toda a "magia". Continuando com o exemplo do login, podes ter uma implementação que se baseia numa base de dados (ou seja, verifica na base de dados se existe um utilizador com aquelas credenciais e retorna sim ou não), podes ter outra implementação que se baseia num ficheiro de texto, etc...

No caso do Weebox, por exemplo, o core possui uma interface definida, que tem os métodos de "criar registo", "atualizar registo", entre muitos outros... Depois, existe uma única implementação desta  interface, que guarda toda a informação em ficheiros... Se um dia se criar uma nova implementação do core, que use uma base de dados para guardar as coisas, por exemplo, os clientes que usam o core (como é o caso do community e do manager) não precisam de ser alterados, pois a  interface não foi alterada (ou seja, para criares um registos continuas a precisar de enviar um registo para o core... a implementação é que decide se guarda o registo em ficheiro, em base de dados, ou noutro sistema qualquer).

###OAI-PMH

OOLA

###Stylesheet

Ver [XSLT](#user-content-xslt-1)

###XSLT

XSLT (Extensible Stylesheet Language Transformations) é uma linguagem que permite transformar um XML noutro XML. Esta transformação pode ter os mais diversos objetivos:
* Transformar alguns campos do XML original, mantendo o mesmo formato
* Filtrar campos do XML original
* Transformar o XML original noutro formato 

O "Transformar alguns campos do XML original, mantendo o mesmo formato" é pouco usado na KEEP (pelo menos, nos produtos que mexo), mas pode ser bastante prático. Imagina que tinhas o seguinte registo:
```xml
<colaborador>
  <id>sguimaraes</id>
  <nome>Sara Umbelina Macedo Guimarães</nome>
  <nascimento>17 de Outubro de 1991</nascimento>
</colaborador>
```
e querias normalizar a data de nascimento para o formato dd/mm/yyyy. Podes criar uma XSLT, que aplicada ao XML acima, cria o seguinte XML:
```xml
<colaborador>
  <id>sguimaraes</id>
  <nome>Sara Umbelina Macedo Guimarães</nome>
  <nascimento>17/10/1991</nascimento>
</colaborador>
```
O "Filtrar campos do XML original" é pouco usado na KEEP (pelo menos, nos produtos que mexo), mas pode ser bastante prático. Imagina que tinhas o seguinte registo:
```xml
<colaborador>
  <id>sguimaraes</id>
  <nome>Sara Umbelina Macedo Guimarães</nome>
  <nascimento>17 de Outubro de 1991</nascimento>
  <qualidades>Todas e mais algumas</qualidades>
</colaborador>
```
e querias querias obter um XML que apenas tivesse o teu id e o teu nome. Podes facilmente criar uma XSLT que, quando aplicado ao XML acima, retorna o seguinte XML:
```xml
<colaborador>
  <id>sguimaraes</id>
  <nome>Sara Umbelina Macedo Guimarães</nome>
</colaborador>
```

Por último, falta abordar o "Transformar o XML original noutro formato". Esta funcionalidade é MUITO utilizada na KEEP (o RODA 2 baseia-se nisso, o Retrievo que estou a refazer baseia-se nisso... acho que o koha também usa XSLT na parte do OAI). Imagina por exemplo que tinhas o mesmo registo anterior:
```xml
<colaborador>
  <id>sguimaraes</id>
  <nome>Sara Umbelina Macedo Guimarães</nome>
  <nascimento>17 de Outubro de 1991</nascimento>
  <qualidades>Todas e mais algumas</qualidades>
</colaborador>
```
e queres criar um HTML que representa esta informação. Podes criar um XSLT cuja saída quando aplicada ao XML acima é:
```xml
<div id="sguimaraes">
   <div class="nome">Sara Umbelina Macedo Guimarães</div>
   <div class="nascimento">17 de Outubro de 1991</div>
   <div class="qualidades">Todas e mais algumas</div>
</div>
```