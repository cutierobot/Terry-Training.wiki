Thought it might be wise to document my progress every once in a while and acknowledge the milestones, however small. Tonight signifies the first successful post request sent and db connection successful.


# What has been done so far
- dbContext setup
- 4 Projects (Application, Persistence, Domain, and API)
- Fluent Validator for Product
    - [This](https://medium.com/@lucas.and227/fluent-validation-with-net-core-da0d9da73c8a) Medium article was very helpful
- Get Product by Id API call
- create new Product, with checking
- ProductDTO
- Most if not all the Models for the dbTables

# Learning Takeaways

## 1. Names of files matter and need to match up to class names
First biggest issue I had was Issue [#4](https://github.com/cutierobot/Terry-Training/issues/4), where you can see my final post on that issue after I figured it out [here](https://github.com/cutierobot/Terry-Training/issues/4#issuecomment-2772350101). The main issue was the filename and the class inside the file where called differently so were being used interchangeably in the code, which caused the issue.

## 2. Dbset dbtable, not random other name
This was caused by my copy and pasting of code form around the place and not thinking to much about it. I added 's' to everything as that is what I was seeing everywhere. I did not stop to question it. Once I did realised taht was the issue. It was more apparent when it was trying to to a LINQ query equivilant to 

```SQL
SELECT TOP 1 Products.[Name]
, Products.[Description]
, Products.[Stock]
FROM Products
WHERE Products.[Name] = @Name
    AND Products.[Description] = @Description;
```
as the db table is not `Products` but `Product`.


```c#
public DbSet<Product> Product { get; set; }
// AND NOT
public DbSet<Product> Products { get; set; }
```

as the template for the DBSet should be
```c#
public DbSet<ModelName> dbTableName { get; set; }
```


# Still to Go
- Rename *TerryTrainingService* to *ProductService* (No idea why it was not called that when I created it)
- UnitOfWork learn about and set up
- Repository learn about and set up
- OrderAggregate learn about and set up
- ValueObjects learn about and set up
- AutoMapper learn about and set up
- Add other methods but as not Implemented yet tags
- Get Mentor Terry to go over what I have done so far to make sure I am on the right track