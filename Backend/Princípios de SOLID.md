### Princípios de SOLID

###### Resumo

| Princípio | Nome                  | Ideia principal                                   |
| --------- | --------------------- | ------------------------------------------------- |
| S         | Single Responsibility | Uma classe = um motivo para mudar                 |
| O         | Open/Closed           | Aberto para extensão, fechado para modificação    |
| L         | Liskov Substitution   | Subclasses devem poder substituir as superclasses |
| I         | Interface Segregation | Interfaces pequenas e específicas                 |
| D         | Dependency Inversion  | Dependa de abstrações, não de implementações      |

##### Em Detalhes

- S (SRP - Single Responsability Principle) - Princípio da responsabilidade única
    -> Uma classe deve ter apenas uma responsabilidade, ou seja, fazer uma única tarefa.

    ❌ Exemplo ruim onde uma classe tem duas responsabilidades: gerar e salvar o relatório.:
    
    ```python
    class Report:
        def generate(self):
            # gera o relatório
            pass

        def save_to_file(self):
            # salva no disco
            pass

    ```
    ✅ Exemplo melhor onde divide as responsabilidades:

    ```python
    class ReportGenerator:
        def generate(self):
            pass

    class ReportSaver:
        def save_to_file(self, report):
            pass

    ```

- O (OCP - Open/Closed Principle) - Princípio do Aberto/Fechado
    -> As classes devem estar abertas para extensão, mas fechadas para modificação. Ou seja, você deve adicionar novos comportamentos sem alterar o código existente.

    ❌ Exemplo ruim

    ```python
    class Discount:
        def calculate(self, type, price):
            if type == "student":
                return price * 0.5
            elif type == "vip":
                return price * 0.2

    ```

    ✅ Exemplo melhor:

    ```python
    class Discount:
        def calculate(self, price):
            pass

    class StudentDiscount(Discount):
        def calculate(self, price):
            return price * 0.5

    class VIPDiscount(Discount):
        def calculate(self, price):
            return price * 0.2
    ```

    ➡️ Se você quiser um novo tipo de desconto, cria uma nova classe, sem modificar as antigas.

- L (LSP - Liskov Substitution Principle) - Princípio da Substituição de Liskov
    -> Subclasses devem poder substituir suas superclasses sem quebrar o código.

    ❌ Exemplo ruim

    ```python
    class Bird:
        def fly(self):
            pass

    class Penguin(Bird):
        def fly(self):
            raise Exception("Penguins can't fly!")
    ```

    ➡️ Aqui, um Penguin não pode substituir Bird, pois quebra o comportamento esperado.

    ✅ Exemplo melhor:

    ```python
    class Bird:
        pass

    class FlyingBird(Bird):
        def fly(self):
            pass

    class Penguin(Bird):
        def swim(self):
            pass

    ```
    
    Agora as classes respeitam seus comportamentos.

- I (ISP - Interface Segregation Principle) - Princípio da Segregação de Interface
    -> Evite criar interfaces grandes e genéricas. Os clientes não devem ser forçados a implementar métodos que não usam.

    ❌ Exemplo ruim

    ```python
    class Worker:
        def work(self):
            pass

        def eat(self):
            pass
    ```

    ➡️ Se criarmos um robô, ele teria que implementar *eat()*, o que não faz sentido.

    ```python
    class Workable:
        def work(self):
            pass

    class Eatable:
        def eat(self):
            pass

    class Human(Workable, Eatable):
        pass

    class Robot(Workable):
        pass

    ```

    Agora cada classe implementa apenas o que faz sentido para ela.

- D (DIP - Dependency Inversion Principle) - Princípio da Inversão de Dependência
    -> Dependa de abstrações (interfaces), não de implementações concretas. Isso reduz o acoplamento entre módulos.

    ❌ Exemplo ruim

    ```python
    class MySQLDatabase:
        def connect(self):
            pass

    class UserService:
        def __init__(self):
            self.db = MySQLDatabase()

    ```

    ➡️ UserService está acoplado ao MySQLDatabase.

    ✅ Exemplo melhor

    ```python
    class Database:
        def connect(self):
            pass

    class MySQLDatabase(Database):
        def connect(self):
            pass

    class UserService:
        def __init__(self, db: Database):
            self.db = db

    ```
    
    ➡️ Agora UserService depende de uma interface abstrata, e você pode trocar MySQLDatabase por outro banco facilmente.
