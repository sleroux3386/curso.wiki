# Glossário de termos usados na KEEP

# I

## [Implementação de uma interface](#user-content-implementação-de-uma-interface-1)

## [Interface](#user-content-interface-1)

###Interface

Na programação, uma interface é "algo" que te permite utilizar um dado software, serviço ou biblioteca sem que precises de saber como aquilo foi implementado. 

Por exemplo, podes ter uma interface que define uma função de login, que recebe dois parâmetros (o nome de utilizador e a password) e te devolve sim ou não. Não te interessa saber como a função esá implementada, se usa uma base de dados ou um ficheiro para verificar as credenciais... Apenas precisas de saber que tens de lhe dar o nome de utilizador e a password e vais receber como resposta sim ou não (em programação, usam-se Strings para parãmetros / variáveis de texto, como é o caso do nome de utilizador e da password, e usam-se Booleanos para variáveis do tipo sim / não. 

Uma interface pode depois ter várias implementações.

Na KEEP, muitas vezes ouves falar em interface REST).

###Implementação de uma interface

Uma interface apenas define o comportamento esperado de algo... É quase como uma máquina de café... Dás-lhe uma cápsula e água, e obténs como resultado um café quentinho... Não te interessa saber como funciona internamente a máquina... Sabes que se colocares uma cápsula e água, o resultado vai ser sempre o mesmo (quer seja Nespresso, Delta, Dolce Gusto, etc...).

A implementação de uma  interface é que faz toda a "magia". Continuando com a analogia da máquina de café (que tem uma interface que recebe como parâmetros uma cápsula de café e água), podes ter várias implementações desta interface: Nespresso, Delta, etc... E nestas implementações é que programas toda a funcionalidade.

No caso do Weebox, por exemplo, o core possui uma interface definida, que tem os métodos de "criar registo", "atualizar registo", entre muitos outros... Depois, existe uma única implementação desta  interface, que guarda toda a informação em ficheiros... Se um dia se criar uma nova implementação o core, que use uma base de dados para guardar as coisas, por exemplo, os clientes que usam o core (como é o caso do community e do manager) não precisam de ser alterados, pois a  interface não foi alterada (ou seja, para criares um registos continuas a precisar de enviar um registo para o core... a implementação é que decide se guarda o registo em ficheiro, em base de dados, ou noutro sistema qualquer).

## Interface

## Interface REST



# S

# X