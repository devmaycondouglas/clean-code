### Composição vs Customização

Exemplo de customização:

```tsx
interface IInputProps {
    label?: string;
    errorMessage?: ReactNode;
}

function Input({ label, errorMessage }: IInputProps) {
    return (
        <div>
            {label ? <label>{label}</label> : null}

            <input type="text" />

            {errorMessage ? <p>{errorMessage}</p> : null}
        </div>
    )
}
```

E agora imagina que o botão precise de ícone, então cria uma propriedade de ícone para o input e então esse ícone pode ficar na esquerda, na direita ou até mesmo em ambos. E isso começa a customizar muito o componente de Input. o seria interessante para corrigir isso, siga:

```tsx
interface RootProps {
    children?: ReactNode;
}

export function Root({ children }: RootProps) {
    return (
        <div>
            {children}
        </div>
    )
}

export function FormField({ children }: RootProps) {
    return (
        <input />
    )
}

interface LabelProps extends LabelHTMLAttributes<HTMLLabelElement> {}

export function Label({ ...props }: LabelProps) {
    return (
        <label {...props} />
    )
}


interface ErrorMessageProps {
    message: string
}

export function ErrorMessage({ message }: ErrorMessageProps) {
    return (
        <div>
            {label ? <label>{label}</label> : null}

            <input type="text" />

            {errorMessage ? <p>{errorMessage}</p> : null}
        </div>
    )
}

interface IconProps {
    children: ReactNode;
}

export function Icon({ children }: IconProps) {
    return (
        <span>{children}</span>
    )
}
```

E então agora fica o código mais organizado, veja os exemplos como ficaria a utilização do componente Input

```tsx
import Input from "./Input"

...
<Input 
    label="Label do input"
    errorMessage="Aconteceu um erro de validação"
/>
...
```

E poderia piorar mais caso acontecesse o caso de o componente Input precisar do ícone e posição do Ícone ou caso tenha outras propriedades. E agora como ficaria com o novo Input.

```tsx
import * as Input from "./Input"

...
<Input.Root>
    <Input.Label htmlFor="name" id="name-label"/>

    <Input.Icon>
        <svg />
    </Input.Icon>

    <Input.FormField />

    <Input.ErrorMessage message="Erro de validação" />
</Input.Root>
...
```