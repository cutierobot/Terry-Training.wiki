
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


```csharp
public interface IRepository<T> where T : class
{
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> GetByIdAsync(int id);
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}
```

# Unit of Work
It seems  *Unit of Work* is often used with _Repository_ pattern, from what I can tell. In simple language, Unit of Work is a group of things that needs to be done 100% all together or not at all. Think SQL transaction with 3 `UPDATE`'s if if errors on the second `UPDATE` it will revert the first one. This is my understanding of it anyway from



# Steps to create
1. Create _Models_ of db tables
2. Create a base repository, e.g. `IRepositoryBase` and `RepositoryBase`, for basic CRUD operations
3. For each _Model_ create a _Repository_ and interfaces for each model, using the `RepositoryBase`. This is for model specific operations, such as getAllOrdersOnThisDate
4. Create the `UnitOfWork` class in *Persistence*, `IUnitOfWork` is saved in *Application/Interfaces/*
5. Then use the _UnitOfWork_ class in your services implementation.


## Ways to implement the UnitOfWork class

### OG way
This approach is the most common. Co-pilot default used it and [this medium article](https://medium.com/@robhutton8/entity-framework-vs-repository-pattern-vs-unit-of-work-9fa093bd59e4) also used it.


```c#
public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;
    
    public IRepository<User> Users { get; private set; } // this is OG way
    public IRepository<Order> Orders { get; private set; }

    public UnitOfWork(AppDbContext context, IRepository<User> users, IRepository<Order> orders)
    {
        _context = context;
        Users = users;
        Orders = orders;
    }

    public async Task<int> CompleteAsync()
    {
        return await _context.SaveChangesAsync();
    }

    public void Dispose()
    {
        _context.Dispose();
    }
}
```


### GetRepository way
This approach is used in [this](https://medium.com/@differentiate.function/understanding-unit-of-work-in-c-and-its-implementation-with-entity-framework-core-613552995237) example online

```c#
public class UnitOfWork : IDisposable
{
    private readonly AppDbContext _context;
    private readonly Dictionary<Type, object> _repositories = new Dictionary<Type, object>();

    public IRepository<Customer> CustomerRepository => GetRepository<Customer>();
    public IRepository<Order> OrderRepository => GetRepository<Order>();

    public UnitOfWork(AppDbContext context)
    {
        _context = context;
    }

    public void Commit()
    {
        _context.SaveChanges();
    }

    public void Dispose()
    {
        _context.Dispose();
    }

    private IRepository<T> GetRepository<T>() where T : class
    {
        if (_repositories.ContainsKey(typeof(T)))
        {
            return (IRepository<T>)_repositories[typeof(T)];
        }

        var repository = new Repository<T>(_context.Set<T>());
        _repositories.Add(typeof(T), repository);
        return repository;
    }
}
```

According to AI co-pilot, this is the "lazy property accessor pattern"

**Pros of Your Approach**

✔ Lazy Instantiation: The repository is only instantiated when accessed, which can improve performance and memory usage, especially if some repositories aren’t used in certain transactions. ✔ Less Code in Constructor: Avoids manually injecting each repository, making the UnitOfWork constructor cleaner. ✔ Flexible Repository Management: If GetRepository<T>() is well-implemented, it can provide a centralized logic for repository retrieval.

**Cons of Your Approach**

✖ Implicit Dependencies: The actual repository instances are hidden inside GetRepository<T>(), making it harder to see what repositories the UnitOfWork depends on. ✖ Potential for Errors: If GetRepository<T>() isn’t implemented correctly, it could return incorrect repositories or fail at runtime. ✖ Less Predictable Lifecycle Management: Explicitly passing repositories via constructor makes the dependencies clearer and easier to manage.

### IServiceProvider

This example can be found [in this medium article](https://arifoglutarik.medium.com/unit-of-work-and-repository-patterns-with-dependency-injection-in-c-060184ccc21e)
```c#
public class UnitOfWork : IUnitOfWork, IDisposable
{
    private readonly DbContext _context;
    private readonly IServiceProvider _serviceProvider;
    private bool _disposed = false;

    public UnitOfWork(DbContext context, IServiceProvider serviceProvider)
    {
        _context = context;
        _serviceProvider = serviceProvider;
    }

    public IUserRepository UserRepository => _serviceProvider.GetService<IUserRepository>();
    public IOrderRepository OrderRepository => _serviceProvider.GetService<IOrderRepository>();

    public async Task<int> CompleteAsync()
    {
        return await _context.SaveChangesAsync();
    }

    protected virtual void Dispose(bool disposing)
    {
        if (!_disposed)
        {
            if (disposing)
            {
                _context.Dispose();
            }
        }
        _disposed = true;
    }

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }
}
```

According to Co-pilot AI 

> Rather than injecting specific repositories directly, IServiceProvider allows the UnitOfWork class to request dependencies on-demand from the DI container. This can be useful when dealing with a large number of repositories.

**Pros of Using `IServiceProvider`**

✔ Scalability – No need to manually add each repository to the constructor; repositories are dynamically retrieved. ✔ Flexibility – Works well when repositories vary across different services. ✔ Reduced Boilerplate Code – No need for multiple constructor parameters.

**Cons of Using `IServiceProvider`**

✖ Hidden Dependencies – Harder to track which repositories the Unit of Work relies on. ✖ Potential Misconfiguration – If DI isn’t set up correctly, repositories might not be resolved properly, leading to runtime errors. ✖ Performance Considerations – Retrieving services dynamically adds slight overhead compared to direct injection.

# References
[Repository Pattern Implementation in ASP.NET Core](https://medium.com/net-core/repository-pattern-implementation-in-asp-net-core-21e01c6664d7)

[Repository Pattern with AutoMapper in .Net Core](https://amrelsher07.medium.com/repository-pattern-with-automapper-in-net-core-213918e2e36b)

[Entity Framework vs Repository Pattern vs Unit of Work](https://medium.com/@robhutton8/entity-framework-vs-repository-pattern-vs-unit-of-work-9fa093bd59e4)

[Unit of Work and Repository Patterns in C#](https://arifoglutarik.medium.com/unit-of-work-and-repository-patterns-with-dependency-injection-in-c-060184ccc21e)

[Understanding Unit of Work in C# and Its Implementation with Entity Framework Core](https://medium.com/@differentiate.function/understanding-unit-of-work-in-c-and-its-implementation-with-entity-framework-core-613552995237)

[Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)](https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application)

[Understanding the Unit of Work Pattern in C#](https://code-maze.com/csharp-unit-of-work-pattern/)