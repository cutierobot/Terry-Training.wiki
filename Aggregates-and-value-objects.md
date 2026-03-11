# Aggregates
> A group of domain/entities and valueObjects that should be treated as one whole unit for data changes.

A *aggregate* is a group of;
- domain/entities
- value objects

It could also be a single domain/entity (aggregate root or root entity). It is apart of the *Domain Model Layer*.

## Key Characteristics

### Aggregate root
A aggregate root is the **only** entity in the *aggregate* that outside code can reference. The aggregate root is commonly referred to as a "gatekeeper"

For me I think it's like a BA at work. Clients shouldn't talk to the developers directly but talk to the BA that then communicates with the Developer.

### Enforces Invariants
> An invariant is a rule that must always be true.

Often it is business rules. The *aggregate* ensures that these rules are valid each time the *aggregate* is saved.

i.e 
- Customers can not place a order for a product we do not have stock of
- for each product and quantity added to a order ensure the stock number for that product is updated as well.

### Defines a Transaction Boundary
> All changes to an aggregate must be saved atomically.

any operation that changes is apart of one transaction.

# ValueObjects


# References
https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/net-core-microservice-domain-model

# Aggregates
> A group of domain/entities and valueObjects that should be treated as one whole unit for data changes.

A *aggregate* is a group of;
- domain/entities
- value objects

It could also be a single domain/entity (aggregate root or root entity). It is apart of the *Domain Model Layer*.

## Key Characteristics

### Aggregate root
A aggregate root is the **only** entity in the *aggregate* that outside code can reference. The aggregate root is commonly referred to as a "gatekeeper"

For me I think it's like a BA at work. Clients shouldn't talk to the developers directly but talk to the BA that then communicates with the Developer.

### Enforces Invariants
> An invariant is a rule that must always be true.

Often it is business rules. The *aggregate* ensures that these rules are valid each time the *aggregate* is saved.

i.e 
- Customers can not place a order for a product we do not have stock of
- for each product and quantity added to a order ensure the stock number for that product is updated as well.

### Defines a Transaction Boundary
> All changes to an aggregate must be saved atomically

one aggregate typically means one transaction.

# ValueObjects


# References
https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/net-core-microservice-domain-model

[The Aggregate pattern ](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model#the-aggregate-pattern)

https://medium.com/@mariammaurice/aggregate-root-design-101-ddd-clean-architecture-net-9-f13a8ee3843b