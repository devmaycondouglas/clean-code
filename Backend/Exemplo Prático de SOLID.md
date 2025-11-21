### Exemplo Prático de SOLID

```ts
// Digamos que dentro da loja, aceite forma de pagamento: billet, credit e debit

interface Card {
    number: number
    cvv: number;
    expiration: number;
}

interface PaymentMethod {
    getDiscountAmount: (amount: number) => number;
}

class Billet implements PaymentMethod {
    getDiscountAmount(amount: number) {
        return amount * 0.1
    }
}

class Credit implements PaymentMethod, Card {
    private installments: number
    private number: number
    private cvv: number
    private expiration: number

    constructor(
        installments: number,
        number: number,
        cvv: number,
        expiration: number,
    ) {
        this.number = number
        this.cvv = cvv
        this.expiration = expiration
        this.installments = installments
    }
    
    getDiscountAmount(amount: number) {
        if (this.installments === 1) return amount * 0.05

        if (this.installments <= 6) return amount * 0.02

        return 0
    }
}

class Debit implements PaymentMethod, Card {
    private number: number
    private cvv: number
    private expiration: number

    constructor(
        number: number,
        cvv: number,
        expiration: number,
    ) {
        this.number = number
        this.cvv = cvv
        this.expiration = expiration
    }
    
    getDiscountAmount(amount: number) {
        return amount * 0.05
    }
}

// -- responsabilidade de calcular desconto de um pedido
class CalculateOrderDiscount {
    private paymentMethod: PaymentMethod

    constructor(paymentMethod: PaymentMethod ) {
        this.paymentMethod = paymentMethod
    }

    public execute({ amount, paymentMethod }: { amount: number; }) {
        return this.paymentMethod.getDiscountAmount(amount)
    }
}

class SubmitOrderInvoice {
    public execute() {
        // emissão da nota
    }
}

class CreateOrder {
    public execute() {
        // CalculateOrderDiscount
        // SubmitOrderInvoice
    }
}
```