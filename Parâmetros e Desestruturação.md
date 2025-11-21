### Parâmetros e Desestruturação

Essa dica consiste em quando for utilizar os parâmetros das funções para passar para as outras funções filhas, utilizas uma sintaxe de desestruturação, exemplo:

```ts
import { IData } from "./types"

function createUserRoute(body: IData) {
    createUserController(body)
}

function createUserController(data: IData) {
    createUserRepository.create(data)
}

const createUserRepository = {
    create(data: IData) {}
}

```

Vendo esse código, está tudo funcionando, correto, mas pensa o seguinte, digamos que cada função esteja em um arquivo separado e que cada função utilize uma interface herdada da interface de IData onde seria o parâmetro da função *create*. Nesse caso ainda estaria funcionando utilizando o código do exemplo acima, porém pensando bem, não seria interessante deixar mais explícito, os dados que estão sendo passados para cada função, deixando dessa forma:

```ts
import { IUserrepositoryData, IUserRouteBody, IUserController } from "./types"

function createUserRoute(body: IUserController) {
    const { email, fullName, age, isSuperUser, ...rest } = body

    createUserController({
        email,
        fullName,
        age,
        isSuperUser
    })
}

function createUserController(data: IUserRouteBody) {
    const { email, fullName, age, ...rest } = body

    createUserRepository.create({
        email,
        fullName,
        age
    })
}

const createUserRepository = {
    create(data: IUserrepositoryData) {}
}

```

E ainda tem mais, prefira utilizar objetos para os parâmetros das funções e devolva em objetos também deixando assim parâmetros e retornos de funções nomeadas.