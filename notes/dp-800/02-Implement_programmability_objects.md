# Module 1
## intro
- [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-technical-documentation) programmability objects -> encapsulate logic, reuse code, enforce business rules inside the database
  - [views](https://learn.microsoft.com/en-us/sql/relational-databases/views/views)
  - [stored procedures](https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/stored-procedures-database-engine)
  - [user-defined functions](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/user-defined-functions)
  - [DML triggers](https://learn.microsoft.com/en-us/sql/relational-databases/triggers/dml-triggers)
- scenario: e-commerce database (orders, inventory, reporting) has these problems
  - same `JOIN` queries written again and again across apps
  - business logic scattered in app code -> hard to maintain
  - some data changes need automatic validation and logging
  - complex calculations repeated in many queries -> inconsistent results
  - solution: centralize logic in database objects -> maintainability + security

## what I'll learn
- [ ] views: virtual tables that simplify data access and act as a security boundary
- [ ] stored procedures: precompiled T-SQL blocks for complex operations and data modifications (Run several commands together)
- [ ] scalar functions: reusable calculation that returns ONE value
- [ ] table-valued functions: return a result set(table) usable in queries
- [ ] triggers: automatic response to data changes or database events

# Module 2
## [views](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-view-transact-sql)
- virtual table based on a `SELECT` -> stores no data, reads base tables every time it's queried
- hides `JOIN`, calculations, filters from app code
- security layer: users get access to the view's columns without access to base tables

```
CREATE VIEW Sales.CustomerOrders
AS
SELECT
    c.CustomerID,
    c.CustomerName,
    c.Email,
    o.OrderID,
    o.OrderDate,
    o.TotalAmount
FROM Sales.Customers c
INNER JOIN Sales.Orders o ON c.CustomerID = o.CustomerID;

-- query the view like a table
SELECT * FROM Sales.CustomerOrders
WHERE CustomerName = 'Contoso Ltd';

-- calculated column -> CASE logic lives in one place
CREATE VIEW Sales.OrderSummary
AS
SELECT
    OrderID,
    CustomerID,
    OrderDate,
    TotalAmount,
    CASE                                  --here
        WHEN TotalAmount < 100 THEN 'Small'
        WHEN TotalAmount < 1000 THEN 'Medium'
        ELSE 'Large'
    END AS OrderSize
FROM Sales.Orders;
```

## design considerations
- balance simplicity, performance, security
- name columns explicitly, no `SELECT *` -> view stays consistent when base tables change
- `WITH CHECK OPTION` -> `INSERT`/`UPDATE` through the view must still match the view's `WHERE`
  - not in `WHERE` scope -> reject the command
- one view = one purpose -> separate views for separate use cases, not one big complex view
```
-- explicit columns + filter
CREATE VIEW Sales.ActiveCustomers
AS
SELECT CustomerID, CustomerName, Email, Phone
FROM Sales.Customers
WHERE IsActive = 1;

-- WITH CHECK OPTION
CREATE VIEW Sales.HighValueOrders
AS
SELECT OrderID, CustomerID, OrderDate, TotalAmount
FROM Sales.Orders
WHERE TotalAmount > 1000
WITH CHECK OPTION; --here -> inserting TotalAmount = 500 through this view is rejected
```

## when to use views
| scenario | view? | reason |
| --- | --- | --- |
| complex query used by many apps/users | yes | logic centralized, optimize/change in one place |
| restrict column or row access | yes | combine with permissions |
| present data in another format (reporting) | yes | simplified version with calculated fields |
| performance-critical query, same result every time | indexed view (materialized views) | stores result set physically |
| calculation that needs parameters | no -> function | views can't take parameters |
| data modification logic | no -> stored procedure | procedures handle changes + transactions |

# Module 3
## [stored procedures](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql)
- compiled collection of T-SQL/SQL statements stored and run as one unit
- execution plan cached after first run -> faster next executions
- reusable server-side code -> less network traffic, data access logic in one place
- control how apps touch data: validate input + log changes before modifying, instead of direct table access

## basic stored procedure
- `CREATE PROCEDURE` with schema-qualified name, body inside `BEGIN`/`END`
- `SET NOCOUNT ON` -> no "rows affected" message (just alert) -> less network traffic
```
CREATE PROCEDURE dbo.GetCustomerOrders --here
AS
BEGIN
    SET NOCOUNT ON;

    SELECT OrderID, CustomerID, OrderDate, TotalAmount
    FROM dbo.Orders
    ORDER BY OrderDate DESC;
END
```

## parameters
- input: `@name datatype`, default value -> optional parameter
- output: `OUTPUT` keyword -> caller declares a variable and passes it with `OUTPUT`
```
-- optional input parameters
CREATE PROCEDURE dbo.GetCustomerOrdersByDate
    @CustomerID int,
    @StartDate datetime = NULL, -- default -> optional
    @EndDate datetime = NULL
AS
BEGIN
    SET NOCOUNT ON;

    SELECT OrderID, OrderDate, TotalAmount
    FROM dbo.Orders
    WHERE CustomerID = @CustomerID
        AND (@StartDate IS NULL OR OrderDate >= @StartDate)
        AND (@EndDate IS NULL OR OrderDate <= @EndDate)
    ORDER BY OrderDate DESC;
END

-- output parameter
CREATE PROCEDURE dbo.CalculateOrderTotal
    @OrderID int,
    @TotalAmount decimal(10,2) OUTPUT --here
AS
BEGIN
    SET NOCOUNT ON;

    SELECT @TotalAmount = SUM(Quantity * UnitPrice)
    FROM dbo.OrderDetails
    WHERE OrderID = @OrderID;

    RETURN 0; -- error signal
END

-- call it (not in the lesson)
DECLARE @Total decimal(10,2);
EXEC dbo.CalculateOrderTotal @OrderID = 1, @TotalAmount = @Total OUTPUT;
SELECT @Total;
```

## [error handling](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql)
- `TRY...CATCH` like exception handling in other languages
- in `CATCH`: `ERROR_MESSAGE()`, `ERROR_SEVERITY()`, `ERROR_STATE()` -> error details
- check `@@TRANCOUNT > 0` before `ROLLBACK`
```
CREATE PROCEDURE dbo.InsertCustomerOrder
    @CustomerID int,
    @OrderDate datetime,
    @TotalAmount decimal(10,2)
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY --here
        BEGIN TRANSACTION; --tran +1

        -- Validate customer exists
        IF NOT EXISTS (SELECT 1 FROM dbo.Customers WHERE CustomerID = @CustomerID)
        BEGIN
            RAISERROR('Customer does not exist.', 16, 1);
        END
        -- Insert order if pass
        INSERT INTO dbo.Orders (CustomerID, OrderDate, TotalAmount)
        VALUES (@CustomerID, @OrderDate, @TotalAmount);

        COMMIT TRANSACTION; --tran -1
        RETURN 0;
    END TRY
    BEGIN CATCH --here
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        DECLARE @ErrorMessage nvarchar(4000) = ERROR_MESSAGE();
        DECLARE @ErrorSeverity int = ERROR_SEVERITY();
        DECLARE @ErrorState int = ERROR_STATE();

        RAISERROR(@ErrorMessage, @ErrorSeverity, @ErrorState);
        RETURN -1; --error signal
    END CATCH
END
```

## best practices
- schema-qualified names: `dbo.Orders` not `Orders` -> clear, unambiguous name resolution
- validate parameters first (fail fast) so no need to compute another command
- no `SELECT *` -> list columns
- meaningful names with a verb: `GetActiveCustomersByRegion`, `UpdateCustomerAddress`, `DeleteExpiredOrders`
- no `sp_` prefix -> reserved for system procedures, SQL Server searches `master` first -> overhead
```
-- parameter validation
IF @CustomerID IS NULL OR @CustomerID <= 0
BEGIN
    RAISERROR('CustomerID must be a positive integer.', 16, 1);
    RETURN -1;
END

-- Good
CREATE PROCEDURE dbo.GetCustomerOrders
-- Avoid
CREATE PROCEDURE dbo.sp_GetCustomerOrders
```

# Module 4
## [scalar functions](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql)
- 0+ parameters -> returns ONE value of a declared data type (`RETURNS`)
- unlike stored procedures, can be used inside expressions: `SELECT`, `WHERE`, anywhere a column or variable fits like other [T-SQL expression](https://learn.microsoft.com/en-us/sql/t-sql/language-reference)
- reuse + consistency across apps
- using [`CREATE FUNCTION`](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql) statement
```
-- syntax pattern
CREATE FUNCTION schema_name.function_name
(
    @parameter1 datatype,
    @parameter2 datatype
)
RETURNS return_datatype
AS
BEGIN
    -- logic
    RETURN @result
END

-- example
CREATE FUNCTION dbo.CalculateSalesTax
(
    @Amount DECIMAL(10,2),
    @TaxRate DECIMAL(5,4)
)
RETURNS DECIMAL(10,2) -- return one value
AS
BEGIN
    DECLARE @TaxAmount DECIMAL(10,2)
    SET @TaxAmount = @Amount * @TaxRate
    RETURN @TaxAmount
END
```

## business logic in functions
- business rule in one place -> change the function once instead of every query
```
CREATE FUNCTION dbo.GetEmployeeTenure
(
    @HireDate DATE
)
RETURNS INT
AS
BEGIN
    DECLARE @Tenure INT
    SET @Tenure = DATEDIFF(YEAR, @HireDate, GETDATE()) --here GETDATE() -> non-deterministic
    RETURN @Tenure
END

-- usage
SELECT EmployeeName, HireDate,
       dbo.GetEmployeeTenure(HireDate) AS YearsOfService
FROM Employees
WHERE dbo.GetEmployeeTenure(HireDate) >= 5
```
- non-deterministic (uses `GETDATE()`) -> can't be used in indexed views (materialized views) or indexes on computed columns
  - make it deterministic: pass the current date as a parameter

## best practices
- deterministic when possible -> same input = same output -> more optimizations allowed
- no side effects: don't modify database state or depend on external resources
- performance: on large tables the function can run once per row in `SELECT`/`WHERE` -> consider an inline table-valued function instead
```
-- deterministic, no side effects, returns input as-is if not 10 chars
CREATE FUNCTION dbo.FormatPhoneNumber
(
    @PhoneNumber VARCHAR(10)
)
RETURNS VARCHAR(14)
AS
BEGIN
    DECLARE @FormattedNumber VARCHAR(14)

    IF LEN(@PhoneNumber) = 10
        SET @FormattedNumber = '(' + SUBSTRING(@PhoneNumber, 1, 3) + ') ' +
                               SUBSTRING(@PhoneNumber, 4, 3) + '-' +
                               SUBSTRING(@PhoneNumber, 7, 4)
    ELSE
        SET @FormattedNumber = @PhoneNumber --handles other format

    RETURN @FormattedNumber
END
```

## modify and manage
- `ALTER FUNCTION` -> change definition, keeps permissions and dependencies (no drop needed)
- `DROP FUNCTION IF EXISTS` -> no error in deployment scripts if it's already gone
- check `sys.sql_expression_dependencies` before dropping -> find objects that depend on it
```
ALTER FUNCTION dbo.CalculateSalesTax --here
(
    @Amount DECIMAL(10,2),
    @TaxRate DECIMAL(5,4)
)
RETURNS DECIMAL(10,2)
AS
BEGIN
    DECLARE @TaxAmount DECIMAL(10,2)
    SET @TaxAmount = ROUND(@Amount * @TaxRate, 2) -- updated: rounding
    RETURN @TaxAmount
END

DROP FUNCTION IF EXISTS dbo.CalculateSalesTax --here
```

# Module 5
## [table-valued functions](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/create-user-defined-functions-database-engine#TVF) (TVF)
- reusable query logic that returns a result set -> use like a table or view
- unlike stored procedures, can be used in `FROM`, `JOIN`, `SELECT`

| type | structure | performance |
| --- | --- | --- |
| inline TVF | use return(single `SELECT`), table structure inferred | optimizer treats it like a parameterized view -> usually better plans |
| multi-statement TVF | `BEGIN...END`, return table declared explicitly | many statements/complex logic possible but optimizer sees a "black box" -> worse estimates |

## inline TVF
```
CREATE FUNCTION dbo.GetCustomerOrders
(
    @CustomerID INT
)
RETURNS TABLE -- tell this is TVF
AS
RETURN -- inline one
(
    SELECT OrderID, OrderDate, TotalAmount, Status
    FROM Sales.Orders
    WHERE CustomerID = @CustomerID
);

-- use it like a table
SELECT OrderID, OrderDate, TotalAmount
FROM dbo.GetCustomerOrders(1001)
WHERE OrderDate >= '2024-01-01';
```

## multi-statement TVF
- declare return table variable with columns -> fill it with `INSERT` -> `RETURN`
- room for extra processing, error handling, conditions
```
CREATE FUNCTION dbo.GetProductSalesSummary
(
    @StartDate DATE,
    @EndDate DATE
)
RETURNS @SalesSummary TABLE -- TVF
(
    ProductID INT,
    ProductName NVARCHAR(100),
    TotalQuantity INT,
    TotalRevenue DECIMAL(18,2),
    AveragePrice DECIMAL(18,2)
)
AS
BEGIN --multi-statement
    INSERT INTO @SalesSummary
    SELECT
        p.ProductID,
        p.ProductName,
        SUM(od.Quantity),
        SUM(od.Quantity * od.UnitPrice),
        AVG(od.UnitPrice)
    FROM Production.Products p
    INNER JOIN Sales.OrderDetails od ON p.ProductID = od.ProductID
    INNER JOIN Sales.Orders o ON od.OrderID = o.OrderID
    WHERE o.OrderDate BETWEEN @StartDate AND @EndDate
    GROUP BY p.ProductID, p.ProductName;

    RETURN;
END;
```

## TVF in queries
- join TVF results with other tables
- [`CROSS APPLY`](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql#using-apply) -> calls the function once per outer row -> pass a column value as the parameter (python lambda apply)
  - `OUTER APPLY` -> same but keeps outer rows with no result (like `LEFT JOIN`)
- `INNER JOIN` is for inline TVF that don't need row-by-row evaluation
```
SELECT c.CustomerName, o.OrderID, o.TotalAmount
FROM Customers c
CROSS APPLY dbo.GetCustomerOrders(c.CustomerID) o --here
WHERE o.Status = 'Completed';
```

# Module 6
## [triggers](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-trigger-transact-sql)
- special stored procedure that runs automatically when an event happens (not called explicitly)
- data integrity, business rules, automation without app code

| category | fires on |
| --- | --- |
| DML trigger | `INSERT`, `UPDATE`, `DELETE` on table data |
| [DDL trigger](https://learn.microsoft.com/en-us/sql/relational-databases/triggers/ddl-triggers) | schema changes: `CREATE`, `ALTER`, `DROP` |

## DML triggers
| type | when it runs | use for |
| --- | --- | --- |
| `AFTER` | after the statement completes (tables only) | validate changes, update related tables, log changes |
| `INSTEAD OF` | replaces the statement | modify views that can't be updated directly, complex logic |

- `inserted` / `deleted` pseudo-tables hold copies of affected 

| operation | `inserted` | `deleted` |
| --- | --- | --- |
| `INSERT` | new rows | empty |
| `DELETE` | empty | removed rows |
| `UPDATE` | new values | old values |

```
-- AFTER INSERT: reduce stock when order details are added
CREATE TRIGGER tr_UpdateInventory
ON Sales.OrderDetails
AFTER INSERT --here
AS
BEGIN
    UPDATE p
    SET QuantityInStock = QuantityInStock - i.Quantity
    FROM Inventory.Products p
    INNER JOIN inserted i ON p.ProductID = i.ProductID; --here pseudo-table
END;

-- INSTEAD OF UPDATE on a view
CREATE TRIGGER tr_UpdateOrderView
ON Sales.OrderSummaryView
INSTEAD OF UPDATE --here
AS
BEGIN
    UPDATE o
    SET OrderStatus = i.OrderStatus,
        ModifiedDate = GETDATE()
    FROM Sales.Orders o
    INNER JOIN inserted i ON o.OrderID = i.OrderID;
END;
```

## triggers for specific events
- one trigger can list many events (`INSERT, UPDATE, DELETE`) -> only when the same logic applies
- separate trigger per operation is recommended -> precise control, easier maintenance
- `UPDATE(column)` -> check if a specific column was changed -> skip unnecessary work
```
-- log only price changes
CREATE TRIGGER tr_LogPriceChanges
ON Products.Catalog
AFTER UPDATE
AS
BEGIN
    IF UPDATE(Price) -- check if Price is updated to not waste compute time
    BEGIN
        INSERT INTO Audit.PriceHistory (ProductID, OldPrice, NewPrice, ChangeDate)
        SELECT d.ProductID, d.Price, i.Price, GETDATE()
        FROM deleted d
        INNER JOIN inserted i ON d.ProductID = i.ProductID
        WHERE d.Price <> i.Price;
    END;
END;

-- one audit trigger for all operations
CREATE TRIGGER tr_AuditEmployeeChanges
ON HR.Employees
AFTER INSERT, UPDATE, DELETE --here
AS
BEGIN
    DECLARE @Operation NVARCHAR(10);

    IF EXISTS (SELECT * FROM inserted) AND NOT EXISTS (SELECT * FROM deleted)
        SET @Operation = 'INSERT';
    ELSE IF EXISTS (SELECT * FROM inserted) AND EXISTS (SELECT * FROM deleted)
        SET @Operation = 'UPDATE';
    ELSE
        SET @Operation = 'DELETE';

    INSERT INTO Audit.EmployeeLog (EmployeeID, Operation, ChangeDate)
    SELECT COALESCE(i.EmployeeID, d.EmployeeID), @Operation, GETDATE()
    FROM inserted i
    FULL OUTER JOIN deleted d ON i.EmployeeID = d.EmployeeID;
END;
```

## best practices
- runs on every qualifying statement -> keep trigger code minimal
- slow/complex work -> log/queue it and process asynchronously in a separate job
- avoid recursion (trigger fires itself again) -> `RECURSIVE_TRIGGERS` database option + design to prevent loops
- unhandled error in a trigger -> rolls back the trigger AND the original statement
- document triggers -> they run invisibly
```
-- queue large orders instead of processing inside the trigger
CREATE TRIGGER tr_QueueLargeOrders
ON Sales.Orders
AFTER INSERT
AS
BEGIN
    INSERT INTO Processing.OrderQueue (OrderID, TotalAmount, QueuedDate)
    SELECT OrderID, TotalAmount, GETDATE()
    FROM inserted
    WHERE TotalAmount > 10000; --here
END;

-- validation trigger -> THROW rolls back the statement
CREATE TRIGGER tr_ValidateOrderDate
ON Sales.Orders
AFTER INSERT, UPDATE
AS
BEGIN
    IF EXISTS (SELECT * FROM inserted WHERE OrderDate > GETDATE())
    BEGIN
        THROW 50001, 'Order date cannot be in the future', 1; --here
    END;
END;
```

# Module 7
## choose when to use each option
| capability | views | stored procedures | functions | triggers |
| --- | --- | --- | --- | --- |
| accept parameters | no | yes | yes | no |
| modify data | limited (one base table) | yes | no | yes |
| return result sets | yes | yes | yes (TVF) | no |
| use in `SELECT`/`JOIN` | yes | no | yes | no |
| transaction control | no | yes | no | yes |
| automatic execution | no | no | no | yes |
| execution plan caching | no | yes | varies | yes |

- inline TVF -> expanded into the query plan (like a view) -> good plans
- multi-statement TVF + scalar functions -> "black box" to optimizer -> bad row estimates, worse plans

## choose based on requirements
- views
  - simplify complex joins or commonly filtered data
  - security layer: control visible columns and rows
  - stable interface over tables that might change
  - no parameters, no modifying values
- stored procedures
  - complex business logic with many statements
  - modify many tables in one transaction
  - input + output parameters or result sets
  - error handling + transaction control
- functions
  - reusable calculation used inside queries
  - parameterized result sets (TVF)
  - logic directly in `SELECT`, `WHERE`, `JOIN`
  - deterministic results for indexing
- triggers
  - automatic response to data changes
  - business rules beyond what constraints can do
  - audit logs of data changes
  - sync related data across tables automatically

## decision scenarios
| scenario | object | reason |
| --- | --- | --- |
| 5-table join used by many reports | view | hides complexity, no parameters |
| process order: check stock, insert order, update inventory | stored procedure | many changes in one transaction |
| shipping cost from weight + destination | scalar function | reusable calculation in queries |
| all orders of a customer in a date range | table-valued function | parameterized result set usable in `JOIN` |
| log every change to `Salary` column | trigger | automatic, transparent audit trail |
| read-only employee data without SSN | view | security layer hiding sensitive columns |

## common mistakes
- scalar function in `WHERE` on a large table -> runs per row -> use inline TVF or rewrite
- trigger for logic that fits a stored procedure -> hidden, hard to debug -> trigger only when automatic execution is essential
- views nesting other views -> hard to optimize and maintain -> keep them shallow
- stored procedure when a function fits better -> need result in `SELECT`? function is cleaner than `EXEC` + temp table

## note
- lesson's `INNER JOIN dbo.GetCustomerOrders(c.CustomerID) o ON 1=1` doesn't run -> a normal `JOIN` can't pass an outer column into a function, use `CROSS APPLY`/`OUTER APPLY` (so I left it out)
- lesson's `CROSS APPLY dbo.GetProductSalesSummary('2024-01-01', '2024-12-31')` runs but is just a cross join -> every customer paired with every product, meaningless (also left out)
- trigger examples: lesson wrote `UPDATE Inventory.Products ... FROM Inventory.Products p` -> I changed to `UPDATE p` (update the alias) -> clearer; the lesson's form also works when the table appears only once in `FROM`, but if it appears more than once, exactly one reference must have no alias
- `AFTER` triggers only work on tables; on views only `INSTEAD OF`
- `RAISERROR` in `CATCH` replaces the original error number with 50000 -> `THROW;` (no arguments) re-raises the original error
- `DATEDIFF(YEAR, ...)` counts year boundaries, not complete years -> 2020-12-31 to 2021-01-01 = 1
- `CASE` in `Sales.OrderSummary`: `NULL` TotalAmount falls into `ELSE` -> labelled 'Large'
- recursion: `RECURSIVE_TRIGGERS` (database) covers direct recursion; trigger A -> B -> A is controlled by the `nested triggers` server option
- execution plan caching "no" for views is misleading: a view has no plan of its own, its definition is compiled into the plan of the query that uses it
# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/implement-programmability-objects/8-exercise-implement-programmability-objects)

# Summary
- [CREATE VIEW](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-view-transact-sql)
- [CREATE PROCEDURE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql)
- [CREATE FUNCTION](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql)
- [CREATE TRIGGER](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-trigger-transact-sql)
