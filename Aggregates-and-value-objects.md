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

any operation that changes is apart of one transaction.

# ValueObjects
Are objects where we care only about there contents and not there identity. Entities are examples of us caring about the identity. THink Customer entity where it would be possible to have 2 customers with the same name john smith, but that's fine as we have the customerId (Identity) to distinguish them from each other. Address or Currency are examples that don't need identies.

There are two main qualities of Value Objects:

- They are immutable
- They have no identity

The most important quality of value objects is immutability. The values of a value object can't change once an object is created. If you want to change an individual value, you need to replace the entire value object.

## When To Use Value Objects?

- The concept is defined by its value, not identity.
- You want to enforce invariants (e.g., “email must be valid”).
- You want to avoid passing raw primitives around.
- You want safer, more expressive domain models.


## Identity vs Value
### Identity
Entities have identities as they are defined what _who_ it is and not what data it holds. "Even if two entities have the same values, they are still different if their identities differ."

```plain
Customer A: Id = 1, Name = "John Smith"
Customer B: Id = 2, Name = "John Smith"
```
Customer A and Customer B are not the same customer.


### Value
Value objects have no identities as "A Value Object is defined only by the data it contains. If two value objects have the same values, they are considered the same — completely interchangeable."


```plain
var price1 = new Money(10, "USD");
var price2 = new Money(10, "USD");
```
price1 and price2 are the same

# Primitive Types
Basic built in types, int, string that kind of thing.

# Primitive obsession
Code smell where you realy to much on using primitive types instead of using meaningful concepts.

# References
https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/net-core-microservice-domain-model

[The Aggregate pattern ](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model#the-aggregate-pattern)

https://medium.com/@mariammaurice/aggregate-root-design-101-ddd-clean-architecture-net-9-f13a8ee3843b

[Value Objects in .NET (DDD Fundamentals) by Milan Jovanovic](https://www.milanjovanovic.tech/blog/value-objects-in-dotnet-ddd-fundamentals#implementing-value-objects)

https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/implement-value-objects#important-characteristics-of-value-objects

https://dev.to/chakewitz/implementing-domain-driven-design-with-c-and-entity-framework-1dm9

https://www.dandoescode.com/blog/ddd-modelling-aggregates-vs-entities

