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
e querias normalizar a data de nascimento para o formato dd/mm/yyyy. Podias criar uma XSLT, que quando era aplicado ao XML acima, criava o seguinte XML:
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