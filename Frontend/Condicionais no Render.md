### Condicionais no Render

```tsx

...
<div>
{todos.length === 0 && (<span>Nenhum resultado</span>)}
</div>
...

```

Em vez dessa código acima, utilize algo mais excuto e objetivo, evitando condicionais no render, tipo:

```tsx

...
const isTodoListEmpty = todos.length === 0
...

<div>
{isTodoListEmpty && (<span>Nenhum resultado</span>)}
</div>
...

```