At first these 3 things might not seem related but they are. In short *Entities* are the database tables representations, *DTO's* allow transfer of data to different layers and only exposing table columns that need to be exposed.

## Entities
DB table Product represented in EF Core.
```c#
public class Product
{
    [Key]
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public int Stock { get; set; }
    public int Reserved { get; set; }
    
    public ICollection<OrderLine> OrderLines { get; } // Reference to another DB table, see Issue #2 for more details
}
```

## DTO's

DTO's are Data Transfer Object's. Allow's us to seperate the db table from the data so that we can expose it to our API.

```c#
public class ProductDTO
{
    public int Id { get; set; } //PK
    public string Name { get; set; }
    public string Description { get; set; }
    public int Stock { get; set; }
    public int Reserved { get; set; }
    
    public ICollection<OrderLineDTO> OrderLines { get; }
}
```

## AutoMapper
Use AutoMapper to convert *Product* including *OrderLine* collection to a *ProductDTO*. Have not done a lot of research into it. will put more details here once I learn more as well.

AutoMapper removes the need to manual map object-to-object. As we are using Clean Architecture we maintain different models for different layers. Domain Models / Entities hold our database buisness logic tables. DTO's hold's the data we want to send and receive from our users.

Follow [this](https://supino0017.medium.com/automapper-for-object-mapping-in-net-8-5b20a034de8c) for a good explanation and diagram

