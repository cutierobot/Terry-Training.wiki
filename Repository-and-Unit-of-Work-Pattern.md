
<img width="770" alt="image" src="https://github.com/user-attachments/assets/0542d4f9-5708-4fa7-979a-4e0afe3b9e51" />


One Unit of Work --> Multiple Repositories

Both of these patterns are intended to be used to seperate the business logic and data access layers. Getting to this part of your code assumes you already have your _Models_ entities created and have a _DBContext_ already to go.

**NOTE:** My Mentor's notes say that _UnitOfWork_ and _Repositories_ go in the _Persistence_ folder

# Repository

- For each _Entity_ type, there should be a matching _Repository_
- There are 2 things
    - Repository Interface
    - Repository Class
- Will serve us all our CRUD operations

# Unit of Work
It seems  *Unit of Work* is often used with _Repository_ pattern, from what I can tell. In simple language, Unit of Work is a group of things that needs to be done 100% all together or not at all. Think SQL transaction with 3 `UPDATE`'s if if errors on the second `UPDATE` it will revert the first one. This is my understanding of it anyway from

# References
[Repository Pattern Implementation in ASP.NET Core](https://medium.com/net-core/repository-pattern-implementation-in-asp-net-core-21e01c6664d7)

[Repository Pattern with AutoMapper in .Net Core](https://amrelsher07.medium.com/repository-pattern-with-automapper-in-net-core-213918e2e36b)

[Entity Framework vs Repository Pattern vs Unit of Work](https://medium.com/@robhutton8/entity-framework-vs-repository-pattern-vs-unit-of-work-9fa093bd59e4)

[Unit of Work and Repository Patterns in C#](https://arifoglutarik.medium.com/unit-of-work-and-repository-patterns-with-dependency-injection-in-c-060184ccc21e)

[Understanding Unit of Work in C# and Its Implementation with Entity Framework Core](https://medium.com/@differentiate.function/understanding-unit-of-work-in-c-and-its-implementation-with-entity-framework-core-613552995237)

[Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)](https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application)

[Understanding the Unit of Work Pattern in C#](https://code-maze.com/csharp-unit-of-work-pattern/)