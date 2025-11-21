### Números Mágicos

São cálculos que são adicionados no código que não são facéis de serem entendidos por uma pessoa que nunca realizou manutenção no código e não sabe o contexto.

Exemplo simples - Digamos que queremos criar uma função de para ser executada em um determinado tempo, tipo 30 dias, o que poderia ser feito:

```js
setTimeout(() => {}, 2592000000)
```

Nesse caso o número *2592000000* não tem um significado para quem não conhecia o intuito da função, então poderia melhorar fazendo isso forma:

```js
setTimeout(() => {}, 1000 * 60 * 60 * 24 * 30)
```

Mas ainda pode melhorar, assim:

```js

const INTERVAL_30_DAYS = 1000 * 60 * 60 * 24 * 30

setTimeout(() => {}, INTERVAL_30_DAYS)
```

Observação: o código pode melhor ainda mais

Exemplo Avançado - Isso é interessante para retornar o formato do valor.

```js
function calculateDiscount(priceInCents, discountAmountInPercentage) {
    // retorna desconto
}
```