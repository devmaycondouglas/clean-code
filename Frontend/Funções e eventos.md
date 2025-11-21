### Funções e eventos

Padronizando funções e eventos utilizando os prefixos ["handle" e "on"]

- Quando uma função for criada e ela for acionada a partir de um evento do usuário, é interessante utilizar o prefixo "handle", exemplo:

```js
function handleSubmitForm() {}
```


- Quando for uma função que será recebida por uma propriedade, é utilizado o prefixo "on"

```js
interface IHeaderProps {
    onCreateUser: () => void;
}

function Header({ onCreateUser }: IHeaderProps) {
    return (
        <button onClick={onCreateUser}>
            Confirmar
        </button>
    )
}
```