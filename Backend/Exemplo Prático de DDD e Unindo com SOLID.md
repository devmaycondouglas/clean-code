### Exemplo Prático de DDD

Para exemplo, é interessante pensar que seu software é uma representação de algo no mundo real, para que seja menos parte técnica, tipo a escolha de banco de dados. Interesante pensar na plataforma sem coisas externa, podendo criar partes da plataforma mesmo sem banco de dados ou até mesmo criar testes que englobam algumas funcionalidades.

Exemplo:

Estrutura de pastas, separando em subdomínios:

server.ts
-> repositories
    order-repository.ts
    -> postgres
        postgres-order-repository.ts
-> use-cases
    submit-order.ts
-> domain
    -> purchases
        custumer.ts
        order.ts
    -> logistics
        recipient.ts


```ts
// order-repository.ts

export interface OrdersRepository {
    create: (order: Order) => Promise<void>
}

// postgres-order-repository.ts

export class PostgresOrdersRepository implements OrdersRepository {
    async create(order: Order): Promise<void> {
        // salva o order no banco de dados
    }
}

// customer.ts

export class Custumer {
    public name: string
    public email: string
    public document: string

    constructor (name: string, email: string, document: string) {
        this.name = name
        this.email = email
        this.document = document
    }
}

// order.ts

export class Order {
    public total: string
    public createdAt: string
    public custumerDocument: string

    constructor (total: string, custumerDocument: string) {
        this.total = total
        this.createdAt = new Date()
        this.custumerDocument = custumerDocument
    }
}

// recipient.ts

class Recipient {
    public street: string
    public number: number
    public zipcode: string

    constructor (street: string, number: number, zipcode: string) {
        this.street = street
        this.number = number
        this.zipcode = zipcode
    }
}

// submit-order.ts

interface SubmitOrderRequest {
    custumerDocument: string
    total: number
}

export class SubmitOrder() {
    private orderRepository: OrdersRepository

    constructor (orderRepository: OrdersRepository) {
        this.orderRepository = orderRepository
    }

    async execute({ customerDocument, total }: SubmitOrderRequest) {
        const order = new Order(total, customerDocument)

        await this.orderRepository.create(order)
    }
}

// server.ts

const submitOrder = SubmitOrder(
    new PostgresOrdersRepository()
)

submitOrder.execute()
```