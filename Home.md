Welcome to the Terry-Training wiki!
# rider
to set .NET version go to
Preferences → Build, Execution, Deployment → Toolset and Build

and set ".NET CLI executable path"
<img width="573" height="56" alt="image" src="https://github.com/user-attachments/assets/d978752d-9591-4764-b847-8015260b18fd" />


# SQL Setup


```sh
docker pull mcr.microsoft.com/azure-sql-edge
```

```sh
docker run --cap-add SYS_PTRACE -e 'ACCEPT_EULA=1' -e 'MSSQL_SA_PASSWORD=YourStrongPassword!' -p 1433:1433 --name sqlserver -d mcr.microsoft.com/azure-sql-edge
```

Connection details for vscode or whatever else you use will be

**Server**: localhost or 127.0.0.1<br/>
**Port**: 1433<br/>
**Username**: sa<br/>
**Password**: YourStrongPassword!<br/>

Just follow everything in [this article](https://medium.com/@aleksej.gudkov/how-to-set-up-a-local-sql-server-on-an-m1-mac-88d0ff0fed4c)

```SQL

--- Create Database
CREATE DATABASE OrderDB;

CREATE TABLE dbo.Product (
    [Id]          INT IDENTITY(1,1)   NOT NULL, 
    [Name]        NVARCHAR(200)       NOT NULL,
    [Description] NVARCHAR(2000)      DEFAULT '',
    [Stock]       INT                 DEFAULT 0,
    [Reserved]    INT                 DEFAULT 0,
    CONSTRAINT PK_Product PRIMARY KEY CLUSTERED (Id)
);


CREATE TABLE dbo.Customer (
    [Id]          INT IDENTITY(1,1)   NOT NULL, -- Didn't specify Pk but I just assumed it was supposed to be
    [GivenName]   VARCHAR(100)        NOT NULL,
    [Surname]     VARCHAR(100)        NOT NULL,
    [Address1]    VARCHAR(1000)       NOT NULL,
    [Address2]    VARCHAR(1000)       NOT NULL,
    [City]        VARCHAR(100)        NOT NULL,
    [PostCode]    VARCHAR(10)         NOT NULL,
    [Country]     VARCHAR(100)        NOT NULL,
    CONSTRAINT PK_Customer PRIMARY KEY CLUSTERED (Id)
);

CREATE TABLE dbo.[Order] (
    [Id]          INT IDENTITY(1,1)   NOT NULL, 
    [CustomerId]  INT                 NOT NULL,
    [Completed]   BIT                 NOT NULL DEFAULT 0,
    CONSTRAINT PK_Order PRIMARY KEY CLUSTERED (Id),
    CONSTRAINT FK_Customer_CustomerId FOREIGN KEY (CustomerId) REFERENCES dbo.Customer(Id),
);

CREATE TABLE dbo.OrderLine (
    [Id]          INT IDENTITY(1,1)   NOT NULL, 
    [OrderId]     INT                 NOT NULL,
    [ProductId]   INT                 NOT NULL,
    [Quantity]    INT                 NULL DEFAULT 0,
    [UnitPrice]   DECIMAL(10, 2)      NULL DEFAULT 00.00, -- DOUBLE is not valid in T-SQL 
    CONSTRAINT PK_OrderLine PRIMARY KEY CLUSTERED (Id),
    CONSTRAINT FK_Product_Id FOREIGN KEY (ProductId) REFERENCES dbo.Product(Id),
    CONSTRAINT FK_Order_OrderId FOREIGN KEY (OrderId) REFERENCES dbo.[Order](Id),
);

```
