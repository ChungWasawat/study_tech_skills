# Module 1
## intro
- basic T-SQL isn't enough as apps grow: running totals over time, validating complex patterns, similar names despite typos, traversing hierarchies (org chart)
- without advanced T-SQL -> data processed in app code
  - large datasets move across the network
  - duplicates what the database can already do
  - loses performance of set-based operations
- solve it inside the database engine -> where data processing is most efficient
- applies to SQL Server, Azure SQL Database, SQL database in Fabric

## what I'll learn
- [ ] CTEs: organize complex queries + traverse hierarchical data
- [ ] window functions: ranking, aggregation, analytics across rows
- [ ] JSON functions: parse, construct, transform JSON
- [ ] regular expressions: pattern matching, validation, text manipulation
- [ ] fuzzy string matching: approximate matches
- [ ] graph queries with `MATCH`: relationship traversal
- [ ] correlated queries: row-by-row comparisons
- [ ] error handling for production-ready code

# Module 2
## [common table expressions](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql) (CTE)
- temporary named result set that exists only during ONE statement -> no cleanup needed
- defined with `WITH`, then used by the next `SELECT`, `INSERT`, `UPDATE`, `DELETE`
```
WITH CTE_Name (Column1, Column2)
AS
(
    SELECT Column1, Column2
    FROM SomeTable
    WHERE SomeCondition = 'Value'
)
SELECT * FROM CTE_Name;
```
### CTE vs derived tables / subqueries
| advantage | reason |
| --- | --- |
| readability | complex query split into named logical sections |
| self-referencing | recursive CTE -> hierarchy traversal |
| multiple references | same CTE used many times without rewriting it |
| modular design | build complex queries by creating many CTEs step by step |

## nonrecursive CTE
- query doesn't reference itself -> simplify joins, multi-step calculations
- many CTEs separated by `,` -> later CTE can use earlier ones
- tip: start with the most granular transformation -> aggregate/filter step by step -> each CTE easy to test
```
WITH SalesSummary AS
(
    SELECT ProductID,
           SUM(OrderQty) AS TotalQuantity,
           SUM(LineTotal) AS TotalRevenue,
           COUNT(DISTINCT SalesOrderID) AS OrderCount
    FROM SalesLT.SalesOrderDetail
    GROUP BY ProductID
)
SELECT p.Name AS ProductName, ss.TotalQuantity, ss.TotalRevenue,
       ss.TotalRevenue / NULLIF(ss.TotalQuantity, 0) AS AverageUnitPrice -- NULLIF -> no divide by zero
FROM SalesLT.Product AS p
INNER JOIN SalesSummary AS ss ON p.ProductID = ss.ProductID
ORDER BY ss.TotalRevenue DESC;

-- multiple CTEs
WITH CategorySales AS
(
    SELECT p.ProductCategoryID, SUM(sod.LineTotal) AS CategoryRevenue
    FROM SalesLT.Product AS p
    INNER JOIN SalesLT.SalesOrderDetail AS sod ON p.ProductID = sod.ProductID
    GROUP BY p.ProductCategoryID
),                                       --here comma, no second WITH
RankedCategories AS
(
    SELECT ProductCategoryID, CategoryRevenue,
           RANK() OVER (ORDER BY CategoryRevenue DESC) AS RevenueRank
    FROM CategorySales                   -- uses the first CTE
)
SELECT pc.Name AS CategoryName, rc.CategoryRevenue, rc.RevenueRank
FROM RankedCategories AS rc
INNER JOIN SalesLT.ProductCategory AS pc ON rc.ProductCategoryID = pc.ProductCategoryID
WHERE rc.RevenueRank <= 5;
```

## [recursive CTE](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql#guidelines-for-defining-and-using-recursive-common-table-expressions)
- anchor member (starting rows) + `UNION ALL` + recursive member (references the CTE itself)
- common use: org hierarchy (employee -> manager)
- default limit 100 levels -> `OPTION (MAXRECURSION n)` to change, `0` = unlimited (risk infinite loop)
```
WITH EmployeeHierarchy AS
(
    -- anchor: top-level managers (no manager above this)
    SELECT EmployeeID, FirstName, LastName, ManagerID,
           0 AS Level,  --base/ anchor
           CAST(FirstName + ' ' + LastName AS NVARCHAR(500)) AS HierarchyPath
    FROM HumanResources.Employee
    WHERE ManagerID IS NULL

    UNION ALL --here

    -- recursive: employees who report to rows already found
    SELECT e.EmployeeID, e.FirstName, e.LastName, e.ManagerID,
           eh.Level + 1,
           CAST(eh.HierarchyPath + ' > ' + e.FirstName + ' ' + e.LastName AS NVARCHAR(500))
    FROM HumanResources.Employee AS e
    INNER JOIN EmployeeHierarchy AS eh ON e.ManagerID = eh.EmployeeID --here self-reference
)
SELECT EmployeeID, FirstName, LastName, Level, HierarchyPath
FROM EmployeeHierarchy
ORDER BY HierarchyPath;
```

### generate sequences
- numbers or dates without a physical numbers table -> date ranges, fill gaps, test data
```
-- every date of the current month
WITH DateSequence AS
(
    -- get the first of current month
    SELECT CAST(DATEADD(MONTH, DATEDIFF(MONTH, 0, GETDATE()), 0) AS DATE) AS DateValue
    UNION ALL
    SELECT DATEADD(DAY, 1, DateValue)
    FROM DateSequence
    WHERE DateValue < EOMONTH(GETDATE())
)
SELECT DateValue, DATENAME(WEEKDAY, DateValue) AS DayName
FROM DateSequence
OPTION (MAXRECURSION 31); --allow up to 31 iterations (max days in month)

-- orders per day in 2024, 0 for days without orders
WITH Numbers AS
(
    SELECT 1 AS n --base
    UNION ALL
    SELECT n + 1 FROM Numbers WHERE n < 366 -- fixed: lesson used 1000 -> fails with MAXRECURSION 366
),
DateRange AS
(
    SELECT DATEADD(DAY, n - 1, '2024-01-01') AS OrderDate
    FROM Numbers
    WHERE DATEADD(DAY, n - 1, '2024-01-01') <= '2024-12-31'
)
SELECT dr.OrderDate, COALESCE(COUNT(soh.SalesOrderID)) AS OrderCount
FROM DateRange AS dr
LEFT JOIN SalesLT.SalesOrderHeader AS soh ON CAST(soh.OrderDate AS DATE) = dr.OrderDate
GROUP BY dr.OrderDate
ORDER BY dr.OrderDate
OPTION (MAXRECURSION 366);
```

## CTE with data modification
- complex filtering for `INSERT`/`UPDATE`/`DELETE`
```
WITH DiscontinuedProducts AS
(
    SELECT ProductID
    FROM SalesLT.Product
    WHERE SellEndDate < DATEADD(YEAR, -2, GETDATE())
      AND ProductID NOT IN (SELECT DISTINCT ProductID
                            FROM SalesLT.SalesOrderDetail
                            WHERE ModifiedDate > DATEADD(YEAR, -1, GETDATE()))
)
UPDATE SalesLT.Product
SET DiscontinuedDate = GETDATE()
WHERE ProductID IN (SELECT ProductID FROM DiscontinuedProducts); 
```

# Module 3
## [window functions](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql)
- `GROUP BY` aggregates collapse rows -> lose row detail
- window function -> calculate across related rows but KEEP every row
```
function_name(arguments) OVER (
    [PARTITION BY partition_expression]   -- split rows into groups
    [ORDER BY order_expression]           -- order inside each group
    [ROWS | RANGE frame_specification]    -- frame relative to current row
)
```
```
-- running total per customer
SELECT CustomerID, SalesOrderID, OrderDate, TotalDue,
       SUM(TotalDue) OVER (PARTITION BY CustomerID ORDER BY OrderDate) AS RunningTotal
FROM SalesLT.SalesOrderHeader
ORDER BY CustomerID, OrderDate;
```
- `ORDER BY` in `OVER` + no frame -> default `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` -> cumulative
- no `ORDER BY` in `OVER` -> whole partition

## [ranking functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/ranking-functions-transact-sql)
| function | ties | example (3 tied at top, then next) |
| --- | --- | --- |
| `ROW_NUMBER()` | always unique, no ties | 1, 2, 3, 4 |
| `RANK()` | same rank, then skips numbers | 1, 1, 1, 4 |
| `DENSE_RANK()` | same rank, no gaps | 1, 1, 1, 2 |
| `NTILE(n)` | splits rows into n roughly equal groups | `NTILE(4)` puts the lowest 25% of rows (by sort order) in group 1 and the highest 25% in group 4. |
- `ROW_NUMBER()` -> exactly one row per rank (top N per group)
- `RANK()`/`DENSE_RANK()` -> keep tie information in reports
```
-- rank restarts per category -> filter = 1 for most expensive per category
SELECT pc.Name AS Category, p.Name AS Product, p.ListPrice,
       ROW_NUMBER() OVER (PARTITION BY p.ProductCategoryID ORDER BY p.ListPrice DESC) AS CategoryPriceRank 
FROM SalesLT.Product AS p
INNER JOIN SalesLT.ProductCategory AS pc ON p.ProductCategoryID = pc.ProductCategoryID
WHERE p.ListPrice > 0;
```

## aggregate window functions
- `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` + `OVER` -> keep row details
```
SELECT SalesOrderID, OrderDate, TotalDue,
       SUM(TotalDue) OVER (ORDER BY OrderDate, SalesOrderID) AS RunningTotal,
       AVG(TotalDue) OVER (ORDER BY OrderDate, SalesOrderID) AS RunningAverage,
       COUNT(*)      OVER (ORDER BY OrderDate, SalesOrderID) AS OrderNumber
FROM SalesLT.SalesOrderHeader;
```

## window frames: ROWS vs RANGE
- `ROWS` -> counts physical rows
- `RANGE` -> rows with the same `ORDER BY` value are treated together (peers)
- boundaries:
  - `UNBOUNDED PRECEDING`: From the partition start
  - `n PRECEDING`: `n` rows before current row
  - `CURRENT ROW`: The current row
  - `n FOLLOWING`: `n` rows after current row
  - `UNBOUNDED FOLLOWING`: To the partition end
```
-- moving average of last 3 orders
SELECT SalesOrderID, OrderDate, TotalDue,
       AVG(TotalDue) OVER (
           ORDER BY SalesOrderID
           ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ) AS MovingAvg3Orders
FROM SalesLT.SalesOrderHeader
ORDER BY OrderDate;
```

## analytical functions
- read values from other rows without self-joins -> time series, trends
| function | returns |
| --- | --- |
| `LAG(col, n, default value (no found cell))` | value n rows before (default n = 1) |
| `LEAD(col, n, default value)` | value n rows after |
| `FIRST_VALUE(col)` | first row of the frame |
| `LAST_VALUE(col)` | last row of the frame -> needs explicit frame |
| `PERCENT_RANK()` | 0-1, share of rows with lower value |
| `CUME_DIST()` | share of rows with value <= current |
```
SELECT SalesOrderID, OrderDate, TotalDue,
       LAG(TotalDue, 1, 0)  OVER (ORDER BY OrderDate, SalesOrderID) AS PreviousOrderTotal, --here
       LEAD(TotalDue, 1, 0) OVER (ORDER BY OrderDate, SalesOrderID) AS NextOrderTotal
FROM SalesLT.SalesOrderHeader;
```

| SalesOrderID | OrderDate | TotalDue | PreviousOrderTotal | NextOrderTotal | ChangeFromPrevious |
|---:|:---|---:|---:|---:|---:|
| 71774 | 2008-06-01 | 972.785 | 0 | 87.083 | 972.785 |
| 71776 | 2008-06-01 | 87.083 | 972.785 | 42452.65 | -885.702 |
| 71780 | 2008-06-01 | 42452.65 | 87.083 | 43962.79 | 42365.567 |
| 71782 | 2008-06-01 | 43962.79 | 42452.65 | 0 | 1510.14 |

```
SELECT ProductID, Name, ListPrice, ProductCategoryID,
       FIRST_VALUE(Name) OVER (PARTITION BY ProductCategoryID ORDER BY ListPrice DESC) AS MostExpensiveInCategory,
       LAST_VALUE(Name) OVER (
           PARTITION BY ProductCategoryID ORDER BY ListPrice DESC
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING --here without this -> stops at current row
       ) AS LeastExpensiveInCategory
FROM SalesLT.Product
WHERE ListPrice > 0;
```

| ProductID | Name | ListPrice | ProductCategoryID | MostExpensiveInCategory | LeastExpensiveInCategory |
|---:|:---|---:|---:|:---|:---|
| 749 | Road-150 Red, 62 | 3578.27 | 5 | Road-150 Red, 62 | LL Road Frame - Red, 58 |
| 750 | Road-150 Red, 44 | 3578.27 | 5 | Road-150 Red, 62 | LL Road Frame - Red, 58 |
| 722 | LL Road Frame - Red, 58 | 337.22 | 5 | Road-150 Red, 62 | LL Road Frame - Red, 58 |
| 771 | Mountain-100 Silver, 38 | 3399.99 | 6 | Mountain-100 Silver, 38 | Mountain-500 Black, 52 |

```sql
SELECT 
    Name,
    ListPrice,
    PERCENT_RANK() OVER (ORDER BY ListPrice) AS PercentRank,
    CUME_DIST() OVER (ORDER BY ListPrice) AS CumulativeDistribution
FROM SalesLT.Product
WHERE ListPrice > 0
ORDER BY ListPrice;
```

| Name | ListPrice | PercentRank | CumulativeDistribution |
|:---|---:|---:|---:|
| Patch Kit/8 Patches | 2.29 | 0.0 | 0.0081 |
| Road Tire Tube | 3.99 | 0.0081 | 0.0162 |
| Touring Tire Tube | 4.99 | 0.0162 | 0.0243 |
| Road-150 Red, 62 | 3578.27 | 0.9919 | 1.0 |


# Module 4
## [JSON functions](https://learn.microsoft.com/en-us/sql/relational-databases/json/json-data-sql-server)
### extract values
| function | returns |
| --- | --- |
| `JSON_VALUE` | scalar (string, number, boolean) as `NVARCHAR(4000)` -> cast for calculations |
| `JSON_QUERY` | object or array as JSON string |
- path starts with `$`, dot for properties, `[0]` for array index (0-based)
```
DECLARE @json NVARCHAR(MAX) = N'{"customer":{"id":12345,"name":"Contoso Ltd"},
                                 "items":[{"product":"Widget","qty":5},{"product":"Gadget","qty":3}]}';
SELECT JSON_VALUE(@json, '$.customer.name') AS CustomerName, -- Contoso Ltd
       JSON_QUERY(@json, '$.items') AS ItemsArray,            -- [{"product":"Widget","qty":5}, ..]
       JSON_VALUE(@json, '$.items[0].product') AS FirstProduct; --here Widget
```

### [OPENJSON](https://learn.microsoft.com/en-us/sql/t-sql/functions/openjson-transact-sql)
- table-valued function -> JSON into rows
- no schema -> columns `key`, `value`, `type` (0 null, 1 string, 2 number, 3 boolean, 4 array, 5 object)
- `WITH` clause -> map properties to typed columns
- `CROSS APPLY` to use with table rows; NULL JSON rows dropped -> `OUTER APPLY` keeps them
```
DECLARE @json NVARCHAR(MAX) = N'[{"id":1,"name":"Widget","price":29.99},
                                 {"id":2,"name":"Gadget","price":49.99}]';
SELECT * FROM OPENJSON(@json); -- key / value / type
```
| key | value | type |
|---:|:---|---:|
| 0 | `{"id": 1, "name": "Widget", "price": 29.99}` | 5 |
| 1 | `{"id": 2, "name": "Gadget", "price": 49.99}` | 5 |
| 2 | `{"id": 3, "name": "Gizmo", "price": 19.99}` | 5 |

```
SELECT ProductID, ProductName, Price
FROM OPENJSON(@json)
WITH (                                   --here explicit schema
    ProductID INT '$.id',
    ProductName NVARCHAR(100) '$.name',
    Price DECIMAL(10,2) '$.price'
);
```

| ProductID | ProductName | Price |
|---:|:---|---:|
| 1 | Widget | 29.99 |
| 2 | Gadget | 49.99 |
| 3 | Gizmo | 19.99 |

```
-- JSON column in a table
SELECT o.OrderID, items.ProductName, items.Quantity
FROM Orders AS o
CROSS APPLY OPENJSON(o.OrderDetails)     --here
WITH (ProductName NVARCHAR(100) '$.product', Quantity INT '$.qty') AS items;
```


### construct JSON
- `JSON_OBJECT` (key: value pairs) + `JSON_ARRAY` (list of values) -> SQL Server 2022+, can be nested
- `JSON_ARRAYAGG` -> aggregate grouped rows into one JSON array (with `GROUP BY`) -> API-style output
  - older versions: use FOR JSON PATH`
 
#### OBJECT
```
SELECT JSON_OBJECT('id': ProductID, 'name': Name, 'price': ListPrice) AS ProductJson 
FROM SalesLT.Product WHERE ProductID = 680;
```
result
- `{"id":680,"name":"HL Road Frame - Black, 58","price":1431.50} -- return as JSON`
#### ARRAY
```
SELECT JSON_ARRAY('SQL Server', 'Azure SQL Database', 'SQL Database in Fabric') AS Platforms;
```
result
```
Platforms
-------------------------------------------------------["SQL Server","Azure SQL Database","SQL Database in Fabric"]
```
#### nested object
```
-- nested object
SELECT JSON_OBJECT(
    'orderId': soh.SalesOrderID,
    'customer': JSON_OBJECT('id': c.CustomerID, 'name': c.CompanyName),
    'totals': JSON_OBJECT('subtotal': soh.SubTotal, 'tax': soh.TaxAmt, 'total': soh.TotalDue)
) AS OrderJson
FROM SalesLT.SalesOrderHeader AS soh
INNER JOIN SalesLT.Customer AS c ON soh.CustomerID = c.CustomerID
WHERE soh.SalesOrderID = 71774;
```
result
```
OrderJson
--------------------------------------------------------------------------------
{"orderId":71774,"orderDate":"2008-06-01","customer":{"id":29825,"name":"Contoso"},"totals":{"subtotal":880.35,"tax":70.43,"total":972.79}}
```
#### ARRAYAGG
```
-- array of objects per category
SELECT pc.Name AS Category,
       JSON_ARRAYAGG(JSON_OBJECT('id': p.ProductID, 'name': p.Name, 'price': p.ListPrice)) AS Products --here
FROM SalesLT.ProductCategory AS pc
INNER JOIN SalesLT.Product AS p ON pc.ProductCategoryID = p.ProductCategoryID
GROUP BY pc.ProductCategoryID, pc.Name;
```
result
```
CustomerID   CompanyName           OrderIds
----------   -------------------   ------------------
29825        Contoso Retail        [71774,71776,71780]
29847        Adventure Works       [71782,71784]
```


### validate and check
| function / mode | result |
| --- | --- |
| lax mode (default) | missing path -> `NULL` |
| strict mode | missing path -> error |
| `ISJSON(x)` | 1 valid, 0 invalid, `NULL` for `NULL` |
| `JSON_PATH_EXISTS(json, path)` | 1 path exists, 0 not |
| `JSON_CONTAINS(json, value, path)` | 1 value found at path, 0 not |

#### JSON_VALUE
```
SELECT JSON_VALUE(@json, 'lax $.description');    -- NULL
SELECT JSON_VALUE(@json, 'strict $.description'); --here error
```
result
```
LaxResult
---------
NULL

-- Strict mode raises: Property cannot be found on the specified JSON path.
```
#### ISJSON
```
SELECT 
    ISJSON('{"name": "test"}') AS ValidJson,      -- Returns 1
    ISJSON('not valid json') AS InvalidJson,       -- Returns 0
    ISJSON(NULL) AS NullJson;                      -- Returns NULL
```
result
| ValidJson | InvalidJson | NullJson |
|---:|---:|:---|
| 1 | 0 | NULL |
#### JSON_PATH_EXIST
```
DECLARE @json NVARCHAR(MAX) = N'{"customer": {"name": "Contoso", "tier": "Gold"}}';
SELECT 
    JSON_PATH_EXISTS(@json, '$.customer.name') AS HasName,
    JSON_PATH_EXISTS(@json, '$.customer.email') AS HasEmail;
```
result
| HasName | HasEmail |
|---:|---:|
| 1 | 0 |
#### JSON_CONTAINS
```
DECLARE @tags NVARCHAR(MAX) = N'{"tags":["sql","database","azure"]}';
SELECT JSON_CONTAINS(@tags, '"sql"', '$.tags') AS HasSqlTag; -- 1
```
result
| HasSqlTag | HasPythonTag |
|---:|---:|
| 1 | 0 |

### optimize with computed columns
- reason: parsing JSON for every row is expensive -> computed column extracts the property
  - virtual (default) or `PERSISTED` (stored physically)
- index the computed column -> index seek instead of scan
- computed column make json properties used in `WHERE`, `JOIN`, `ORDER BY`
```
ALTER TABLE Products
ADD ProductCategory AS JSON_VALUE(ProductData, '$.category') PERSISTED,
    ProductPrice AS CAST(JSON_VALUE(ProductData, '$.price') AS DECIMAL(10,2)) PERSISTED; --here cast for range queries

CREATE INDEX IX_Products_Category ON Products(ProductCategory);
CREATE INDEX IX_Products_Price ON Products(ProductPrice);
```
result
| ProductID | ProductName | ProductCategory |
|---:|:---|:---|
| 101 | Wireless Mouse | Electronics |
| 102 | USB Keyboard | Electronics |
| 103 | HD Monitor | Electronics |

### [FOR JSON](https://learn.microsoft.com/en-us/sql/relational-databases/json/format-query-results-as-json-with-for-json-sql-server)
- relational query result -> JSON (`FOR JSON PATH` or `FOR JSON AUTO`)
- dot in column alias -> nested object
```
SELECT p.ProductID, p.Name, pc.Name AS CategoryName
FROM SalesLT.Product AS p
INNER JOIN SalesLT.ProductCategory AS pc ON p.ProductCategoryID = pc.ProductCategoryID
WHERE p.ListPrice > 1000
FOR JSON PATH, ROOT('products'); --here {"products":[...]}

SELECT p.ProductID AS 'product.id', p.Name AS 'product.name' --here nested
FROM SalesLT.Product AS p
WHERE p.ProductID = 680
FOR JSON PATH;
-- [{"product":{"id":680,"name":"HL Road Frame - Black, 58"}}]
```
result
`[{"product":{"id":680,"name":"HL Road Frame - Black, 58","category":"Road Frames"}}]`

# Module 5
## [regular expressions](https://learn.microsoft.com/en-us/sql/relational-databases/regular-expressions/overview)
- `LIKE` only has `%` (any char) and `_` (single char) -> regex for real pattern matching, validation, text transformation
- SQL Server 2025 + SQL database in Fabric (older versions: CLR or app code)
- regex syntax = ECMAScript (same as JavaScript)

| pattern | meaning | example |
| --- | --- | --- |
| `.` | any one character | `a.c` -> abc, a1c |
| `*` | 0 or more | `ab*c` -> ac, abc, abbc |
| `+` | 1 or more | `ab+c` -> abc, abbc (not ac) |
| `?` | 0 or 1 | `colou?r` -> color, colour |
| `^` / `$` | start / end of string | `^Hello`, `world$` |
| `[abc]` / `[^abc]` | character class / negated | `[aeiou]`, `[^0-9]` |
| `\d` / `\w` | digit / word character | `\d{3}`, `\w+` |
| `{n}` / `{n,m}` | exactly n / between n and m | `\d{4}`, `\d{2,4}` |

## regex functions
| function | returns | use for |
| --- | --- | --- |
| `REGEXP_LIKE` | 1 match / 0 not | validation, filtering in `WHERE` |
| `REGEXP_REPLACE` | string with all matches replaced | cleansing, standardizing, masking |
| `REGEXP_SUBSTR` | matching part of string | extract data from text |
| `REGEXP_INSTR` | start position of match (0 = none) | find where a pattern is |
| `REGEXP_COUNT` | number of matches | count words, digits |
| `REGEXP_SPLIT_TO_TABLE` | table (`value`) | split string by pattern |
| `REGEXP_MATCHES` | table (`match_value`, `match_id`) | every match as a row |
- flags argument: `'i'` -> case-insensitive

```
-- REGEXP_LIKE
SELECT CustomerID, EmailAddress
FROM SalesLT.Customer
WHERE REGEXP_LIKE(EmailAddress, '@(contoso|adventure-works|fabrikam)\.com$') = 1; 

SELECT Name FROM SalesLT.Product
WHERE REGEXP_LIKE(Name, 'frame', 'i') = 1; -- case-insensitive

-- REGEXP_REPLACE with capture groups $1 $2 $3
SELECT REGEXP_REPLACE(
           REGEXP_REPLACE(Phone, '[^\d]', ''),          -- remove non-digits
           '^(\d{3})(\d{3})(\d{4})$', '($1) $2-$3'      
       ) AS StandardizedPhone
FROM SalesLT.Customer;

-- Swap first and last name
DECLARE @name NVARCHAR(100) = 'Smith, John';
SELECT REGEXP_REPLACE(@name, '^(\w+),\s*(\w+)$', '$2 $1') AS SwappedName;
-- Returns: John Smith

-- Mask credit card numbers (show last 4 digits only)
DECLARE @card NVARCHAR(20) = '4532-1234-5678-9012';
SELECT REGEXP_REPLACE(@card, '\d(?=[\d-]{4,})', '*') AS MaskedCard;
-- Returns: ****-****-****-9012

SELECT REGEXP_REPLACE(Description, '\s+', ' ') FROM Products;                 -- many spaces -> one
SELECT REGEXP_REPLACE(HtmlContent, '<[^>]+>', '') FROM WebPages;              -- strip HTML tags

-- REGEXP_SUBSTR(source, pattern, start_position, occurrence, flags, capture_group)
SELECT REGEXP_SUBSTR(EmailAddress, '@(.+)$', 1, 1, '', 1) AS Domain -- capture domain mail address
FROM SalesLT.Customer;

-- REGEXP_INSTR(source (need), pattern  (need), start, occurrence, return_option, flags)
-- Find position of email domain
SELECT 
    EmailAddress,
    REGEXP_INSTR(EmailAddress, '@') AS AtPosition,
    REGEXP_INSTR(EmailAddress, '\.[a-z]+$', 1, 1, 0, 'i') AS TldPosition
FROM SalesLT.Customer
WHERE EmailAddress IS NOT NULL;

-- REGEXP_COUNT
SELECT Name, REGEXP_COUNT(Name, '\w+') AS WordCount FROM SalesLT.Product;

-- REGEXP_SPLIT_TO_TABLE
-- Split on multiple delimiters (comma, semicolon, or pipe)
DECLARE @data NVARCHAR(200) = 'apple,banana;cherry|date';
SELECT value AS Fruit
FROM REGEXP_SPLIT_TO_TABLE(@data, '[,;|]');

-- Assuming Products table has a Tags column with comma-separated values
SELECT 
    p.ProductID,
    p.Name,
    t.value AS Tag
FROM Products AS p
CROSS APPLY REGEXP_SPLIT_TO_TABLE(p.Tags, ',\s*') AS t;

-- REGEXP_MATCHES
-- Find all numbers in a string
DECLARE @text NVARCHAR(200) = 'Order 12345 contains 3 items totaling $99.99';
SELECT match_value, match_id
FROM REGEXP_MATCHES(@text, '\d+\.?\d*');
-- Returns: 12345, 3, 99.99
```

# Module 6
## [fuzzy string matching](https://learn.microsoft.com/en-us/sql/t-sql/functions/string-functions-transact-sql)
- real data is messy (typos, abbreviations) -> find similar but not identical records -> data quality, duplicate detection, flexible search
- edit distance (Levenshtein) = minimum insert/delete/substitute to turn one string into another -> lower = more similar
- similarity score -> higher = more similar
- expensive so prefilter the candidate set using other criteria first

| function | range | best for |
| --- | --- | --- |
| `EDIT_DISTANCE(a, b)` | 0 = identical, higher = more different | threshold on number of edits |
| `EDIT_DISTANCE_SIMILARITY(a, b)` | 0-100, 100 = identical | strings of different lengths, longer text (addresses, descriptions) |
| `JARO_WINKLER_DISTANCE(a, b)` | 0-1, 1 = identical (>0.9 strong) | short strings like names, rewards matching prefix |


```
SELECT EDIT_DISTANCE('color', 'colour'),                -- 1
       EDIT_DISTANCE('database', 'databaes'),           -- 2
       EDIT_DISTANCE_SIMILARITY('color', 'colour'),     -- ~85
       JARO_WINKLER_DISTANCE('MARTHA', 'MARHTA');       -- ~0.96

-- customers similar to a search
DECLARE @searchName NVARCHAR(100) = 'Jon Smith';
SELECT CustomerID, FirstName + ' ' + LastName AS FullName,
       EDIT_DISTANCE(@searchName, FirstName + ' ' + LastName) AS EditDistance
FROM SalesLT.Customer
WHERE EDIT_DISTANCE(@searchName, FirstName + ' ' + LastName) <= 3 
ORDER BY EditDistance;

-- possible duplicate products (self-join, p1 < p2 avoids pairs twice)
SELECT p1.Name, p2.Name, EDIT_DISTANCE(p1.Name, p2.Name) AS EditDistance
FROM SalesLT.Product AS p1
INNER JOIN SalesLT.Product AS p2 ON p1.ProductID < p2.ProductID
WHERE EDIT_DISTANCE(p1.Name, p2.Name) <= 5;

-- at least 70% similar
SELECT ProductID, Name, EDIT_DISTANCE_SIMILARITY('Mountain Bike Frame', Name) AS SimilarityScore
FROM SalesLT.Product
WHERE EDIT_DISTANCE_SIMILARITY('Mountain Bike Frame', Name) >= 70; 

-- name matching
SELECT CustomerID, FirstName, LastName
FROM SalesLT.Customer
WHERE JARO_WINKLER_DISTANCE('John', FirstName) > 0.85
  AND JARO_WINKLER_DISTANCE('Smythe', LastName) > 0.85; 
```
- threshold depends on length: 5-10 chars -> 1-2 edits, longer -> 3-5

## performance
- compares every character of both strings -> 1M rows = 1M calculations
- reduce candidates first: indexed `LIKE`, exact match on related fields, range filters -> then fuzzy match
```
-- not good: fuzzy on whole table
SELECT * FROM LargeCustomerTable
WHERE EDIT_DISTANCE_SIMILARITY('John Smith', FullName) > 70;

-- better: prefilter first
SELECT * FROM LargeCustomerTable
WHERE FullName LIKE 'J%' --filter first
  AND EDIT_DISTANCE_SIMILARITY('John Smith', FullName) > 70;
```

# Module 7
## [graph queries](https://learn.microsoft.com/en-us/sql/relational-databases/graphs/sql-graph-overview)
- networks (social, org hierarchy, recommendations, fraud) -> `MATCH` easier than many joins
- node = entity, edge = relationship, direction matters (Alice knows Bob != Bob knows Alice)
- graph tables work with normal relational features (joins, indexes, T-SQL)
```
-- relational: many joins
SELECT p1.Name, p2.Name
FROM Person AS p1
INNER JOIN Friendship AS f ON p1.PersonID = f.Person1ID
INNER JOIN Person AS p2 ON f.Person2ID = p2.PersonID;

-- graph: pattern matching
SELECT Person1.Name, Person2.Name
FROM Person AS Person1, Friendship, Person AS Person2
WHERE MATCH(Person1-(Friendship)->Person2); --here
```

## node and edge tables
| table | created with | hidden columns |
| --- | --- | --- |
| node | `CREATE TABLE ... AS NODE` | `$node_id` (added automatically)  |
| edge | `CREATE TABLE ... AS EDGE` | `$edge_id`, `$from_id`, `$to_id` |
- edge can store relationship properties (date, weight, type)
- insert edge -> look up `$node_id` with subqueries (not business keys)
```
CREATE TABLE dbo.Person (
    PersonID INT PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Department NVARCHAR(50)
) AS NODE; 

CREATE TABLE dbo.Knows (
    ConnectionDate DATE,
    ConnectionStrength INT -- 1-10
) AS EDGE; 

INSERT INTO dbo.Person (PersonID, Name, Department)
VALUES (1, 'Alice Johnson', 'Engineering'), (2, 'Bob Smith', 'Marketing'), (3, 'Carol Davis', 'Engineering');

SELECT $node_id, PersonID, Name FROM dbo.Person;

-- edge: Alice knows Carol
INSERT INTO dbo.Knows ($from_id, $to_id, ConnectionDate, ConnectionStrength)
SELECT (SELECT $node_id FROM dbo.Person WHERE Name = 'Alice Johnson'), 
       (SELECT $node_id FROM dbo.Person WHERE Name = 'Carol Davis'),
       '2022-06-01', 8;
```

## [MATCH](https://learn.microsoft.com/en-us/sql/t-sql/queries/match-sql-graph)
- `(Node1)-(Edge)->(Node2)` -> edge from Node1 to Node2
- `(Node1)<-(Edge)-(Node2)` -> edge from Node2 to Node1
- chain patterns for multi-hop (friends of friends) -> each edge alias only once per `MATCH`
```
-- who reports to whom
SELECT Employee.Name AS Employee, Manager.Name AS Manager, r.StartDate
FROM dbo.Person AS Employee, dbo.ReportsTo AS r, dbo.Person AS Manager
WHERE MATCH(Employee-(r)->Manager); 

-- multi hop relationship
-- friends of friends (2 hops) -> separate aliases k1, k2 (can't use the same k twice)
SELECT DISTINCT Person1.Name AS Person, Person3.Name AS FriendOfFriend
FROM dbo.Person AS Person1, dbo.Knows AS k1, dbo.Person AS Person2,
     dbo.Knows AS k2, dbo.Person AS Person3
WHERE MATCH(Person1-(k1)->Person2-(k2)->Person3) 
  AND Person1.Name = 'Alice Johnson'
  AND Person3.Name <> Person1.Name;
```

## [SHORTEST_PATH](https://learn.microsoft.com/en-us/sql/relational-databases/graphs/sql-graph-shortest-path)
- variable-length traversal -> mark repeated tables with `FOR PATH`
- quantifier `+` (1 or more) or `{1,3}` (1 to 3 hops)
- functions with `WITHIN GROUP (GRAPH PATH)`: `LAST_VALUE`, `COUNT`, `STRING_AGG`
```
SELECT StartPerson.Name,
       LAST_VALUE(ReachablePerson.Name) WITHIN GROUP (GRAPH PATH) AS ReachablePerson,
       COUNT(ReachablePerson.Name) WITHIN GROUP (GRAPH PATH) AS Distance
FROM dbo.Person AS StartPerson,
     dbo.Knows FOR PATH AS k,              
     dbo.Person FOR PATH AS ReachablePerson
WHERE MATCH(SHORTEST_PATH(StartPerson(-(k)->ReachablePerson){1,3})) --find from 1 hop to 3 hop result
  AND StartPerson.Name = 'Alice Johnson';
```

## graph vs relational
| scenario | graph? | reason |
| --- | --- | --- |
| relationships are the main focus | yes | `MATCH` patterns are clearer |
| variable or unknown depth | yes | `SHORTEST_PATH` handles it |
| network data (social, hierarchy, routes) | yes | natural fit |
| query would need many self-joins | yes | one `MATCH` instead |
| simple fixed-depth relationships | no | normal joins are enough |
| mostly filtering/aggregating attributes | no | tabular model fits |
| team knows normal SQL better | no | easier maintenance |
| performance is critical and FK is enough | no | normal SQL gives better performance |

## troubleshooting
| problem | cause | fix |
| --- | --- | --- |
| no results | arrow direction differs from how edges were inserted | check `$from_id`/`$to_id` direction |
| syntax error with repeated edge | same edge alias twice in one `MATCH` | separate alias per hop |
| `SHORTEST_PATH` fails | tables not marked `FOR PATH` | add `FOR PATH` |
| edge points to nothing | business key used instead of `$node_id` | insert with `$node_id` subqueries |
- graph + `MATCH`: SQL Server 2017+, Azure SQL DB; `SHORTEST_PATH`: SQL Server 2019+

# Module 8
## [correlated subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries)
- subquery references a column of the outer query -> runs once per outer row (like a nested loop)
- normal subquery runs once, fixed result
- optimizer often rewrites it as a join internally
```
-- non-correlated: runs once
SELECT ProductID, Name, ListPrice
FROM SalesLT.Product
WHERE ListPrice > (SELECT AVG(ListPrice) FROM SalesLT.Product);

-- correlated: per outer row -> above the average of ITS category
SELECT p1.ProductID, p1.Name, p1.ListPrice
FROM SalesLT.Product AS p1
WHERE p1.ListPrice > (
    SELECT AVG(p2.ListPrice)
    FROM SalesLT.Product AS p2
    WHERE p2.ProductCategoryID = p1.ProductCategoryID --here outer reference
);
```

## [EXISTS](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/exists-transact-sql)
- true/false, stops at first match -> `SELECT 1` because values don't matter
- `NOT EXISTS` -> "never ordered", "all products above $100" (no product <= 100)
```
-- customers with at least one order
SELECT CustomerID, FirstName, LastName
FROM SalesLT.Customer AS c
WHERE EXISTS (SELECT 1 FROM SalesLT.SalesOrderHeader AS soh WHERE soh.CustomerID = c.CustomerID); 

-- customers who never ordered
SELECT CustomerID, FirstName, LastName
FROM SalesLT.Customer AS c
WHERE NOT EXISTS (SELECT 1 FROM SalesLT.SalesOrderHeader AS soh WHERE soh.CustomerID = c.CustomerID); -expect boolean more than int

-- categories where ALL products > $100
SELECT pc.ProductCategoryID, pc.Name
FROM SalesLT.ProductCategory AS pc
WHERE NOT EXISTS (SELECT 1 FROM SalesLT.Product AS p
                  WHERE p.ProductCategoryID = pc.ProductCategoryID AND p.ListPrice <= 100);
```

## correlated subquery in SELECT
- per-row value without `GROUP BY`
- must return ONE value -> wrap with `MAX()`/`MIN()`/`SUM()` if it could return many
```
SELECT c.CustomerID, c.FirstName,
       (SELECT COUNT(*) FROM SalesLT.SalesOrderHeader AS soh WHERE soh.CustomerID = c.CustomerID) AS OrderCount, 
       (SELECT MAX(soh.OrderDate) FROM SalesLT.SalesOrderHeader AS soh WHERE soh.CustomerID = c.CustomerID) AS LastOrderDate
FROM SalesLT.Customer AS c;
```

## top N per group
- is a choice when window functions aren't available or logic is too complex for window functions
```
-- A: TOP 3 inside IN
SELECT pc.Name AS Category, p.Name AS Product, p.ListPrice
FROM SalesLT.Product AS p
INNER JOIN SalesLT.ProductCategory AS pc ON p.ProductCategoryID = pc.ProductCategoryID
WHERE p.ProductID IN (
    SELECT TOP 3 p2.ProductID
    FROM SalesLT.Product AS p2
    WHERE p2.ProductCategoryID = p.ProductCategoryID
    ORDER BY p2.ListPrice DESC                 
);

-- B: count rows priced higher -> fewer than 3 = top 3 (keeps ties at 3rd place)
SELECT pc.Name AS Category, p.Name AS Product, p.ListPrice
FROM SalesLT.Product AS p
INNER JOIN SalesLT.ProductCategory AS pc ON p.ProductCategoryID = pc.ProductCategoryID
WHERE (SELECT COUNT(*) FROM SalesLT.Product AS p2
       WHERE p2.ProductCategoryID = p.ProductCategoryID AND p2.ListPrice > p.ListPrice) < 3;
```

## compare consecutive rows
- previous row by `TOP 1 ... ORDER BY` -> but `LAG()`/`LEAD()` usually faster + more readable
```
SELECT 
    soh.SalesOrderID,
    soh.OrderDate,
    soh.TotalDue,
    (
        SELECT TOP 1 soh2.TotalDue
        FROM SalesLT.SalesOrderHeader AS soh2
        WHERE soh2.CustomerID = soh.CustomerID
          AND soh2.OrderDate < soh.OrderDate
        ORDER BY soh2.OrderDate DESC
    ) AS PreviousOrderTotal
FROM SalesLT.SalesOrderHeader AS soh
ORDER BY soh.CustomerID, soh.OrderDate;

-- LAG()
SELECT
    soh.SalesOrderID,
    soh.OrderDate,
    soh.TotalDue,
    LAG(soh.TotalDue) OVER (
        PARTITION BY soh.CustomerID
        ORDER BY soh.OrderDate, soh.SalesOrderID
    ) AS PreviousOrderTotal
FROM SalesLT.SalesOrderHeader AS soh
ORDER BY soh.CustomerID, soh.OrderDate, soh.SalesOrderID;
```

## choose approach
| approach | when |
| --- | --- |
| correlated subquery | compare row to a value calculated from its own attributes, `EXISTS`/`NOT EXISTS`, one related value with complex logic |
| join | columns from many tables, simple relationships |
| window function | running totals, rankings, previous(LAG)/next(LEAD) row -> more efficient |
| CTE | reuse a calculated result, split logic into named steps |

## Performance considerations

Correlated subqueries run once for every outer row, so on large tables a poorly designed one can run thousands or millions of times.

How to optimize:
* **Index the correlation columns:** index the columns that link the subquery to the outer query (e.g., `ProductCategoryID`) so each lookup is a seek, not a full table scan.
* **Use composite indexes:** if the subquery also filters or aggregates on other columns, index them together, e.g., `(ProductCategoryID, ListPrice)`.
* **Consider alternatives:** joins or window functions are often faster. For max per group, `ROW_NUMBER()` usually beats a correlated `MAX()`.
* **Check execution plans:** use `SET STATISTICS IO ON` and the actual execution plan to see whether the optimizer turns the subquery into a join or runs it row by row.
* **Test with realistic data:** a query that's fast on a small test set can be slow on production-sized tables, so benchmark before you deploy.

# Module 9
## [error handling with TRY...CATCH](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql)
- unhandled errors -> unclear messages, half-finished transactions, inconsistent data
- benefits: data integrity, easier debugging (line, procedure, message), meaningful user messages for user exp, error log table, graceful degradation (continue working rather than crashing)
- error in `TRY` -> jumps to `CATCH`
- can't catch: compile errors (syntax, missing objects), severity 20+ that closes the connection
```
BEGIN TRY
    SELECT 1/0; -- Msg 8134 divide by zero
END TRY
BEGIN CATCH 
    PRINT 'An error occurred';
END CATCH;
```

## error functions (only inside CATCH)
| function | returns |
| --- | --- |
| `ERROR_NUMBER()` | error number (2627 = duplicate key) |
| `ERROR_MESSAGE()` | full message text |
| `ERROR_SEVERITY()` | severity 0-25 |
| `ERROR_STATE()` | state number |
| `ERROR_LINE()` | line number |
| `ERROR_PROCEDURE()` | procedure/trigger name (`NULL` for ad hoc query) |
- log first, then re-raise
- after `THROW` or `RAISERROR`, the error functions return to `NULL` if called again
```
BEGIN TRY
    -- Attempt an operation that might fail
    INSERT INTO SalesLT.Customer (CustomerID, FirstName, LastName)
    VALUES (1, 'Test', 'Customer');  -- Duplicate key causes error
END TRY
BEGIN CATCH
    -- Log error details to a table using the ERROR_* functions
    INSERT INTO ErrorLog (
        ErrorTime,
        ErrorNumber,
        ErrorSeverity,
        ErrorState,
        ErrorProcedure,
        ErrorLine,
        ErrorMessage
    )
    VALUES (
        GETDATE(),
        ERROR_NUMBER(),       -- The error number (e.g., 2627 for duplicate key)
        ERROR_SEVERITY(),     -- Severity level (0-25)
        ERROR_STATE(),        -- Error state for debugging
        ISNULL(ERROR_PROCEDURE(), 'Ad hoc query'),  -- NULL if not in a procedure
        ERROR_LINE(),         -- Line number where error occurred
        ERROR_MESSAGE()       -- Full error message text
    );

    -- Re-raise the error to the calling application
    THROW;
END CATCH;
```

## transactions
- `@@TRANCOUNT > 0` before `ROLLBACK` because
  - error may happen before `BEGIN TRANSACTION`
  - some errors already rolled back before `CATCH`
  - rollback without transaction -> another error
```
BEGIN TRY
    BEGIN TRANSACTION; -- @@TRANCOUNT += 1, set @@TRANCOUNT = 0 if doesn't exist 
    UPDATE SalesLT.Product SET ListPrice = ListPrice * 1.05 WHERE ProductCategoryID = 5;
    UPDATE SalesLT.SalesOrderHeader SET Freight = Freight * 1.05 WHERE CustomerID = 12345;
    COMMIT TRANSACTION; -- @@TRANCOUNT -=1
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0          
        ROLLBACK TRANSACTION; -- Undo all changes from this transaction (both UPDATE)
    THROW;
END CATCH;
```

## [THROW](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/throw-transact-sql) vs RAISERROR
| error | `THROW` | `RAISERROR` |
| --- | --- | --- |
| custom error | `THROW 50001, 'message', 1;` | `RAISERROR('message', 16, 1);` |
| error number | must be >= 50000 | ad hoc message -> 50000 |
| re-raise original error | `THROW;` (no arguments) keeps original number | replaces it |
| formatted message | no | printf style `%s`, `%d` |
| recommended | new code | formatting or matching to old patterns |
```
CREATE PROCEDURE ProcessOrder
    @OrderID INT,
    @Quantity INT
AS
BEGIN
    BEGIN TRY
        IF @Quantity <= 0
            THROW 50001, 'Quantity must be greater than zero.', 1; --here
        IF NOT EXISTS (SELECT 1 FROM Orders WHERE OrderID = @OrderID)
            THROW 50002, 'Order not found.', 1;

        UPDATE Orders SET Quantity = @Quantity WHERE OrderID = @OrderID;
    END TRY
    BEGIN CATCH
        EXEC LogError;  -- Log the error before reraising
        THROW;
    END CATCH;
END;

-- RAISERROR with values
RAISERROR('Insufficient stock for product "%s". Available: %d, Requested: %d',
          16,  -- severity
          1,   -- state
          @ProductName, @CurrentStock, @RequestedQty); 
```

## nested error handling
- outer procedure owns the transaction (begin/commit/rollback)
- inner procedure doesn't roll back, just `THROW;` up -> transaction handling in one place
```
CREATE PROCEDURE OuterProcedure
AS
BEGIN
    BEGIN TRY
        BEGIN TRANSACTION;
        UPDATE SomeTable SET Column1 = 'Value';
        EXEC InnerProcedure;          -- error propagates here
        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION; --only outer rolls back
        THROW;
    END CATCH;
END;
GO
CREATE PROCEDURE InnerProcedure
AS
BEGIN
    BEGIN TRY
        UPDATE AnotherTable SET Column2 = 'Value';
    END TRY
    BEGIN CATCH
        THROW; -- no rollback here
    END CATCH;
END;
```

## [XACT_ABORT](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-xact-abort-transact-sql)
- `SET XACT_ABORT ON` -> any runtime error rolls back the whole transaction, even without TRY...CATCH
- best practice: `XACT_ABORT ON` + TRY...CATCH for procedures with many operations
```
SET XACT_ABORT ON;

BEGIN TRY
    BEGIN TRANSACTION;
    EXEC Procedure1;
    EXEC Procedure2;
    EXEC Procedure3;
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION; -- edge cases
    EXEC LogError; -- Rolling back by XACT_ABORT doesn't clear them.
    THROW;
END CATCH;
```

## Notes

### Errors / wrong results in lesson code
- Recursive CTE: Numbers CTE goes to 1000 but uses `MAXRECURSION 366` -> error 530. Fixed with `n < 366`.
- `TotalDue` is a computed column in AdventureWorksLT -> `UPDATE ... SET TotalDue` fails. Changed to `Freight`.
- `HumanResources.Employee` with `FirstName`/`ManagerID` doesn't exist in AdventureWorks(LT) -> treat the hierarchy example as a pattern only.
- Graph sample data only inserts Alice -> Bob (ReportsTo) and Alice -> Carol (Knows) -> "who knows Alice" and "friends of friends" return nothing.
- Regex comment says "XX-XXXX", but `[A-Z0-9]{4,6}` allows 4-6 characters.
- `REGEXP_REPLACE` backreferences use `\1`, `\2` (not `$1` as in the lesson) -> e.g. `'(\1) \2-\3'`.
- Regex engine is RE2 (lesson says ECMAScript) -> no lookahead/lookbehind, so the credit-card mask `\d(?=[\d-]{4,})` likely fails (not tested).

### General gotchas
- Window functions: ordering only by `OrderDate` (ties) -> `LAG`/moving averages can change between runs. Add a unique tiebreaker (`SalesOrderID`).
- `LAST_VALUE` without a frame: default `RANGE ... CURRENT ROW` includes peers -> returns the last tied row, not always the current row. Use `ROWS BETWEEN ... UNBOUNDED FOLLOWING`.
- `JSON_OBJECT`/`JSON_ARRAY` = SQL Server 2022+. `JSON_ARRAYAGG` = Azure SQL + SQL Server 2025. `JSON_CONTAINS` = SQL Server 2025 only (preview).
- `REGEXP_LIKE` returns a boolean -> use `WHERE REGEXP_LIKE(...)`, not `= 1`.
- `REGEXP_INSTR` 5th argument (return_option): `0` = start of match, `1` = position after the match.
- Jaro-Winkler is NOT phonetic: it compares characters and the common prefix. Phonetic = `SOUNDEX`/`DIFFERENCE`.
- Fuzzy prefilter `LIKE 'Jo%'` misses typos in the first letters -> prefilter carefully.
- `THROW` state range is 0-255 (lesson says 1-255). `THROW` doesn't give a stack trace.
- `XACT_ABORT ON`: the transaction is already rolled back when CATCH runs, so a `LogError` insert there is kept. Without it, logging inside the open transaction gets rolled back.

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/write-advanced-sql-code/10-exercise-write-advanced-sql-code)

# Summary
- recursive CTE = standard for hierarchies (org chart, bill of materials)
- window functions with `OVER` -> analytics without collapsing rows, instead of self-joins
- `JSON_OBJECT` + `JSON_ARRAYAGG` build JSON from rows, `OPENJSON` turns JSON into rows
- `JARO_WINKLER_DISTANCE` for names, `EDIT_DISTANCE_SIMILARITY` for longer strings
- always check `@@TRANCOUNT` before `ROLLBACK` in `CATCH`
- `SET XACT_ABORT ON` + TRY...CATCH for full transaction protection
- links
  - [WITH common_table_expression](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql)
  - [window functions (OVER)](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql)
  - [JSON data in SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/json/json-data-sql-server)
  - [regular expressions](https://learn.microsoft.com/en-us/sql/relational-databases/regular-expressions/overview)
  - [graph processing](https://learn.microsoft.com/en-us/sql/relational-databases/graphs/sql-graph-overview)
  - [TRY...CATCH](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql)
