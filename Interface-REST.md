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