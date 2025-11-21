### Evite Syntatic Sugars

Nada mas é que coisas específicas das linguagens de programação.

```js
const numberInString = "8648364"

const number = +numberInString // Isso aqui é uma função do próprio javascript para transformar uma string númerica em números, no caso transforma o tipo.
```

Podemos ver esse código e pensar o que seria isso, se isso estaria bem legível, então seria interessante fazer o seguinte.

```js
const numberInString = "8648364"

const number = parseInt(numberInString)
```

Outro exemplo:

```js
const numberInString = "8648364"

const number = Number(numberInString)
const isNumberNotNull = Boolean(numberInString)
const numberAsString = String(numberInString)
```