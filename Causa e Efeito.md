### Causa e Efeito

Esse problema é quando é criado uma várivel observando a causa e não o efeito sendo que o interessante é realizar o comportamento contrário. Exemplo:

###### Exemplo Incorreto
```tsx
function Button() {
    const isButtonDisabled = true

    return (
        <button disabled={isButtonDisabled}>
            <Icon>

            <span>
                {isButtonDisabled ? "Carregando" : "Enviar"}
            </span>
        </button>
    )
}
```

Neste exemplo acima o que está é que a várivel "isButtonDisabled", foi criada pensando no efeito de desabilitar o botão, tudo bem até aqui, o problema mesmo é por conta que é está sendo utilizada para outro contexto, que no caso seria para o texto no botão, sendo "Carregando" ou "Enviar", porém o que não faz sentindo mostrar o texto "Carregando" quando o botão estiver disabilitado, sendo assim para a mesma variável ser utilizada em outros locais, seria interessante mudar o nome da variável pensando no efeito dela, por exemplo, imagina que esse botão está em um formuário, então quando o formuário for enviado seria necessário deixar o botão desabilitado e mostrar o texto "Carregando", então pode mudar o nome da variável para *"isFormSubmitting"*, assim estaria correto.