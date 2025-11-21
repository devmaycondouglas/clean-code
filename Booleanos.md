### Código limpo em booleanos

Digamos que queremos criar uma constante para armezenar se o usuário é maior de idade, então poderia fazer assim:

errado => const userMajority = true/false

correto => const isUserOnMajority = true/false

errado  => const disabled = true/false
correto => const isDisabled = true/false

- Prestando atenção no "is" no exemplo acima, podendo ser também, em alguns casos: 'is', 'does', 'has'

correto => const userHasGroup = true/false

Importante: quando for criar uma variável para armezenar um booleano, então faça como se estivesse fazendo um pergunta, por exemplo:
 - Está desabilitado ?
 - Está carregando ?
 - Usuário tem grupo ?
 - Usuário é maior de idade ?

