### Condicionais

A primeira coisa seria interessante evitar a *negativa*

###### Exemplo incorreto

```js

const isUserOlderThan18YearsOld = true
const isUserLivesInBrazil = true

if (!isUserOlderThan18YearsOld && !isUserLivesInBrazil) {}

```

###### Exemplo correto
```js

const isUserYoungerThan18YearsOld = true
const doesUserLivesOutsideBrazil = true

if (!isUserYoungerThan18YearsOld && !doesUserLivesOutsideBrazil) {}

```

##### return x else
###### normalmente é utilizado dessa forma com else
```js
function isUserOlderThan18YearsOld(user) {
    if (!user) {
        return { error: true }
    } else {
        return user.age >= 18
    }
}
```

###### mas pode ser utilizado dessa forma sem o else
```js
function isUserOlderThan18YearsOld(user) {
    if (!user) {
        return { error: true }
    }
    
    return user.age >= 18
}
```

Seria interessante utilizar o else somente quando o *early return* é difícil entender quando o return será utilizado. Não existe um padrão ou uma regra, porém é algo que poderia ser efitado e/ou melhorado.

##### Condicionais aninhadas
Outra dica interessante seria *evitar condicionais aninhadas*, principalmente se for utilizado as *condições ternárias*. Se caso necessário precisar criar uma função com *early return*.