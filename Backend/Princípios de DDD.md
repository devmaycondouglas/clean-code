### Princípios de DDD - Domain-Driven Design - Design Orientado ao Domínio

É uma abordagem para desenvolvimento de software criada por Eric Evans, com o foco em alinhar o código com o domínio do negócio. Ou seja: DDD é sobre entender profundamente o problema que o software resolve, e modelar o código para refletir esse entendimento.

Vamos para o exemplo: Digamos que estamos criando uma plataforma de educação, então:

- Domínio: Educação

- Subdomínios:
    -> Logística
    -> Faturamento
    -> Pagamento
    -> Estoque

- Domain Experts: Normalmente tem conhecimento sobre os subdomínios e ajudam na criação das entidades e casos de uso.

- Entidades: São atores dentro de cada subdomínio
- Casos de Uso: Casos/Cenários que as entidades agem ou podem agir.

----

Exemplo: Pegar as **ordens de pedido** e *emitir* **notas fiscais**

----

