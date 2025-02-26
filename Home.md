Welcome to the Terry-Training wiki!


# SQL Setup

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
