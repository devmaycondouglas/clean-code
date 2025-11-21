### Componentes/Funções Puros

São funções que não dependem de meio externo. São funções que dependem somente dos parâmetros enviados para ela.

Exemplo que não seria interessante de seguir:
```tsx
function Header() {
    function createUser() {}

    return (
        <button onClick={createUser}>
            Confirmar
        </button>
    )
}

function App() {
    return (
        <div>
            <Header />

            <main></main>
        </div>
    )
}
```

Nesse caso o componente Header não pode ser utilizado em outros locais por conta que ele já tem um comportamento definido que no caso seria a função de *createUser*, nesse caso não é interessante pois dá um entendimento que esse componente só funciona em um caso, e que não deixa eu ser um componente/função pura. Então para corrigir isso seria o seguinte.

```tsx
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

function App() {
    function handleCreateuser() {}

    return (
        <div>
            <Header onCreateUser={handleCreateuser} />

            <main></main>
        </div>
    )
}
```

Veja que o componentamento da função do *onClick* do botão ficou desacoplado, então caso algum outro local do sistema precisar utilizar este componente de *Header* então pode utilizar passando um comportamento para o Header com a propridade *onCreateUser* mostrado no exemplo.

