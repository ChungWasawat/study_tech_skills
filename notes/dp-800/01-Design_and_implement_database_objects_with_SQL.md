# Module 1
## intro
- database object design decisions are more permanent than app code because changing design cost a lot by locking tables or production disruption like 
  - changing table from rowstore to columnstore
  - retrofitting temporal history tracking
  - switching from identity column to sequence objects 
- always consider these in design
  - performance > reduce query time
  - data integrity > ensure data consistency and accuracy
  - maintenance > organized design simplifies database administration
  - AI capabilities > proper data structures enable AI feature integration
  - scalability > partitioning enables handling of large datasets efficiently

## what I'll learn
### table design and implementation
- [ ] choose appropriate data types
- [ ] know difference of rowstore vs columnstore index 
### specialized table types
- [ ] know when to use these

| table types | scenarios |
| --- | --- |
| in-memory | high throughput |
| temporal | audit trails |
| external | Fabric lakehouse integration | 
| LEDGER | compliance-critical app |
| GRAPH | complex relationship |
### constraint and validation 
- [ ] know how to implement primary key, foreign key, unique constraints, CHECK constraints, DEFAULT value
### advanced features
- [ ] know how to work with JSON columns in cloud native apps
- [ ] know how to implement indexes optimized for specific platform's query engine
- [ ] know how to use SEQUENCE objects for distributed ID generation patterns
### partitioning strategies
- [ ] know how to design and implement table and index partitioning for large database: hyperscale db, multi-TB db, time-series db

# Module 2
## SQL server-based platform
trade off between control and management (less control/ low cost/ low administration)
| Type | SQL server |
| --- | --- |
| Physical- on premises | SQL server on local machine |
| Virtual | SQL server Private cloud |
| IaaS | SQL server on Azure VM |
| PaaS | Azure SQL managed instance and Azure SQL database |
| SaaS | -- |

## [Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview)
It is fully managed PaaS database (enterprise-grade performance and availability-99.99% SLA) 

### [Hyperscale Service tier](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tier-hyperscale)
- not a single node database that has constrain -> more flexible for actual capacity use / more replicas to handle read operations
### [Serverless Compute tier](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview)
- demand beyond capacity: auto-scale based on that / database in idle state: pause -pay only storage not compute, resume -pay both compute and storage like normal
- recommendation: design with connection retry logic to handle resume delays and avoid long-running transactions that prevent auto-pause
### Features
- [intelligent query processing](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing) and [automatic tuning](https://learn.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-overview) analyze workload patterns to recommend or create indexes automatically
- automatic plan correction can detect and fix query regressions when proper indexing and statistics are used
- Azure SQL database has 99.99% SLA for [high availability](https://learn.microsoft.com/en-us/azure/azure-sql/database/high-availability-sla-local-zone-redundancy), so no worries about redundancy topology
## Migrate for [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview)
- compatibility: the database provides near 100% compatibility with the latest SQL server Enterprise edition (recent version with automatic patching)
- network isolation: [virtual network integration](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/connectivity-architecture-overview) provides security isolation
- PaaS benefits: its capabilities handle backups, high availability, maintenance

### Best for most lift-and-shift migrations to the cloud
- fully managed service for both single instance and instance pool
  - [managed instance link](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/managed-instance-link-feature-overview) uses distributed availability groups to synchronize data from sql server to azure, enabling
    - hybrid scenarios
    - read offloading
    - disaster recovery
    - minimal downtime migrations
  - [in-memory otp](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/in-memory-oltp-overview) enables memory-optimized tables and natively complied stored procedures for latency sensitive workloads
- single instance
  - sql server surface area
  - virtual network support
- instance pool
  - resource sharing between multiple instances
  - simplified performance management
  - features
    - SQL server agent
    - Service broker
    - linked servers
    - cross database queries with three-part naming
    - database mail

## [SQL server on Azure virtual machine](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview)
- IaaS service provides
  - control sql server instance
  - database engine configuration
  - OS configuration
    - OS version is customized to offer maximum compatibility for software requirement 
- [SQL IaaS agent extension](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-iaas-agent-extension-automate-management) unlocks management capabilities
  - automated backups
  - automatic patching during maintenance windows
  - Azure Key Vault integration
  - tempdb configuration through Azure portal
  - validation: [SQL best practices assessment](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-assessment-for-sql-vm) compares current configuration against recommended settings
  - I/O performance analysis: identify storage bottlenecks
  - high availability:
    - [always on availability groups](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-overview)
    - [failover cluster instances](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/failover-cluster-instance-overview) with full control over replica placement and failover behaviour 

## [SQL database in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/database/sql/overview)
- use the same SQL database engine as Azure SQL database
  - OLTP capabilities with built-in analytics integration
  - eliminating traditional separation between operational and analytical data stores
- automatically integrates with Fabric's analytics ecosystem
- [automatic mirroring](https://learn.microsoft.com/en-us/fabric/database/sql/mirroring-overview) replicates changes from operational tables into OneLake as Delta Parquet files, so no slow down in transaction processing
- Fabric synchronizes changes in data without requiring ETL pipelines, triggers, extra configuration, meaning newly created table available for read-only analytics view through [SQL analytics endpoint](https://learn.microsoft.com/en-us/fabric/database/sql/sql-analytics-endpoint)
- query across multiple data sources using familiar three-part naming syntax to join your SQL database with other Fabric warehouses, lakehouses, and even other SQL databases in [cross-database queries](https://learn.microsoft.com/en-us/fabric/database/sql/query-sql-analytics-endpoint)
- Intelligent performance features works in background
  - [automatic index creation](https://learn.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-overview): monitor query patterns and creates indexes without manual intervention
- support AI development with semantic search and RAG
- database portability is supported through [SqlPackage](https://learn.microsoft.com/en-us/fabric/database/sql/sqlpackage) for .bacpac/.dacpac operations, [Fabric source control](https://learn.microsoft.com/en-us/fabric/cicd/cicd-overview) for git integration, [GraphQL APIs](https://learn.microsoft.com/en-us/fabric/database/sql/graphql-api) for modern API interfaces 

# Module 3
## Design best practices
- use appropriate data types: not too big to reduce storage and improve performance
- consider table size early: estimate row size + table size to plan storage size and indexing
- implement meaningful constraints: data quality at database level
- plan for growth: think of scalability for future data volume
- index strategically: use/ set index columns because it is used in `WHERE`, `JOIN`, `ORDER BY` clauses
- choose columnstore for analytics: use columnstore indexs for large tables with analytical queries (aggregating function)
- normalize when appropriate: balance normalization with query performance needs (1F-3F?)
- monitor row and page compression: enable compression for large tables to save storage

## Data types
- numeric: `INT`, `BIGINT`, `DECIMAL`, `FLOAT`
- string: `VARCHAR`, `CHAR` for fixed-length, `NVARCHAR`
- date/time: `DATE`, `DATETIME2`, `DATETIMEOFFSET`
- binary (document/ image): `VARBINARY`, `IMAGE`
- special: `UNIQUEIDENTIFIER` (for GUIDs), `XML` for XML, `JSON` (for JSON in SQL 2025+) 

### data types criteria
| comparison | reason |
| --- | --- |
| `NVARCHAR` (2B) vs `VARCHAR` (1B) | `NVARCHAR` for unicode, `VARCHAR` for ascii |
| `DECIMAL` () vs `FLOAT` () | `DECIMAL` for financial data to avoid rounding errors |
| `UNIQUEIDENTIFIER` (16B) vs `INT` (4B) | `UNIQUEIDENTIFIER` not good for `JOIN` because it slows down the operation |
| `DATETIME` vs `DATETIME2` | `DATETIME2` is more precision than `DATETIME` |

## note
### table type in analytics
- fact table for measurable events
- dimension table for analysis context 

# Module 4
index helps for query but not for `INSERT`, `UPDATE`, `DELETE` operations

## Index types
### rowstore index
- good for transactional workloads to retrieve complete records and preform frequent updates
#### [a clustered index](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described#clustered)
```
-- Create clustered index on primary key (defines physical row order)
CREATE CLUSTERED INDEX IX_Product_ProductID 
ON Product(ProductID);
```
- use index to go through b tree then find the row there
- best when need efficient range queries, stable, narrow keys or a natural sort order
#### [a non-clustered index](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described#nonclustered)
```
-- Create non-clustered index on frequently searched column
CREATE NONCLUSTERED INDEX IX_Product_Category 
ON Product(Category) 
INCLUDE (ProductName, Price);
```
- separate b tree (for index and row id) and table (for row id and info)
- need fast lookups for specific predicates, joins, sorting patterns that don't align with the clustered key 
### columnstore index
#### architecture
- organize data into rowgroups, each containing up to 1048576 rows
- each rowgroup is compressed independently
- inserting data creates deltastore-temporary rowstore using b tree index, deltastore accumulates row at least 102400 then tuple-mover compresses it into columnstore
  - but bulk loads of 102400 or more bypass the deltastore

#### columnstore criteria
| scenario | columnstore? | reason |
| --- | --- | --- |
| data warehouse fact table | yes | some columns are frequently used for analytics so it will be faster |
| reporting databases | yes | read-heavy workloads with aggregate queries |
| historical data | yes | rarely updated data that frequently analyze; high compression ratios |
| small tables <1M | no | overhead outweighs benefits; not effective compression with the number of rows |
| high-frequency updates/deletes | no | fragmentation from not really deleting the data, just marking as deleted |
| single row lookups | no | it needs to go to many columns for the row (rowstore is better) |

#### clustered columnstore index -CCI
```
-- Create clustered columnstore index (replaces clustered rowstore)
CREATE CLUSTERED COLUMNSTORE INDEX CCI_SalesHistory
ON SalesHistory;
```
- just a columnar table
- perform poorly in row based operation
#### non-clustered columnstore index -NCCI
```
-- Rebuild to improve compression
ALTER INDEX CCI_SalesHistory ON SalesHistory REBUILD;
```
- all data in rowstore and specific columns in columnar table
- good at both transactional queries and analytical queries on the same table

#### note
```
-- Check columnstore health
SELECT 
    object_name(object_id) AS TableName,
    state_desc,
    total_rows,
    deleted_rows,
    size_in_bytes / 1024 / 1024 AS SizeMB
FROM sys.dm_db_column_store_row_group_physical_stats
WHERE object_id = OBJECT_ID('SalesHistory');
```
- basic health check query for columnstore

# Module 5
SQL server support specialized table types designed for specific scenarios and workloads beyond standard disk-based tables
- [in-memory](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/overview-and-usage-scenarios)
- [temporal](https://learn.microsoft.com/en-us/sql/relational-databases/tables/temporal-tables)
- [external](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql)
- [LEDGER](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-overview)
- [GRAPH](https://learn.microsoft.com/en-us/sql/relational-databases/graphs/sql-graph-overview)

## [in-memory optimized tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables)
- use memory for read operation instead of disk like traditional table, data is kept with lock-free, optimistic concurrency
- SQL server still writes transaction logs to disk to ensure durability in the next 
- size is still limited so it doesn't support `VARCHAR(MAX)`, `NVARCHAR(MAX)`, `VARBINARY(MAX)`

### benefits for specific workloads
- session state storage: web app with 1M of concurrent sessions
- real-time analytics: financial trading systems requiring microsecond latency
- high-frequency OLTP: order processing systems handling 10000+ transactions/ sec
- caching layer: frequently accessed reference data (product catalogs, app? configurations)
- staging tables: ETL processes with intensive insert/update operations

```
-- Create in-memory optimized table
CREATE TABLE dbo.OrderCache (
    OrderID INT PRIMARY KEY NONCLUSTERED,
    CustomerID INT,
    OrderDate DATETIME2,
    Amount DECIMAL(10,2),
    INDEX IX_CustomerID NONCLUSTERED (CustomerID)
) WITH (MEMORY_OPTIMIZED = ON, DURABILITY = SCHEMA_AND_DATA); --here
```

## [temporal tables](https://learn.microsoft.com/en-us/sql/relational-databases/tables/temporal-tables)
- when there is change in a row, SQL server automatically stores previous version in a linked history table with timestamps so it takes more storage than traditional SQL

### benefits
- answer question like "what was this employee's salary on ...", "show me all products that were in stock last quarter"
- example usage:
  - compliance and auditing: financial records requiring complete change history
  - troubleshooting: investigating account balances at the time disputed transactions occurred
  - trend analysis: analysing how product prices changed over quarters
  - data recovery: reverting accidental updates without restoring backups
  - [slowly changing dimensions](https://learn.microsoft.com/en-us/fabric/data-factory/slowly-changing-dimension-type-two)
- easy to implement without code to get transparent history tracking (good for data changes history log and point in time analysis -[creating temporal table system](https://learn.microsoft.com/en-us/sql/relational-databases/tables/creating-a-system-versioned-temporal-table))

```
-- Create temporal table with automatic history tracking
CREATE TABLE Employee (
    EmployeeID INT PRIMARY KEY,
    EmployeeName NVARCHAR(100),
    Department NVARCHAR(50),
    SysStartTime DATETIME2 GENERATED ALWAYS AS ROW START,
    SysEndTime DATETIME2 GENERATED ALWAYS AS ROW END,
    PERIOD FOR SYSTEM_TIME (SysStartTime, SysEndTime)
) WITH (SYSTEM_VERSIONING = ON); --here

-- Query historical data
SELECT * FROM Employee
FOR SYSTEM_TIME AS OF '2026-01-01' 
WHERE EmployeeID = 1;
```

## external tables
- like staging tables for many external storages without really storing the data
- enables [data visualisation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-guide)
### when to use
- data lake integration: query parquet/csv files in [Azure data lake storage](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction) without importing
- data exploration: analyze raw data before deciding what to import
- cost optimization: avoid duplicating data from storing another one for analytics or else
- federated queries: join external databases in one place
- archival storage: able to access historical data stored in cheaper blob storage
### constraints
- no data movement or storage duplication
- often slower than native tables due to network latency, file parsing
- read-only (in most scenarios)
- limited indexing and optimization
```
-- Create external table pointing to data lake
CREATE EXTERNAL TABLE dbo.ExternalSalesData ( --here
    OrderID INT,
    CustomerID INT,
    OrderAmount DECIMAL(10,2),
    OrderDate DATE
) WITH (
    LOCATION = '/raw/sales/',
    DATA_SOURCE = DataLakeSource,
    FILE_FORMAT = ParquetFormat
);
```
## LEDGER table
- transaction modification needs cryptographic verification like blockchain
- easy for auditors to verify no alteration
- hidden columns
- verify modification using [built-in system](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-ledger-transactions-transact-sql) and [procedure](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-verify-database-ledger-transact-sql)
### when to use
- financial transactions: payment processing
- supply chain: tracking product origin
- legal records: contract, agreements
- healthcare: prescription records
- government: voting records
### types
- updatable: can `UPDATE` and `DELETE` while tracking all changes cryptographically (similar to temporal table about having previous version in a history table)
- append-only: complete verification about changes but might cause more storage
```
-- Create ledger table
CREATE TABLE dbo.FinancialTransaction (
    TransactionID INT PRIMARY KEY IDENTITY,
    AccountNumber NVARCHAR(20),
    Amount DECIMAL(15,2),
    TransactionType NVARCHAR(20)
) WITH (LEDGER = ON);

-- Append-only ledger provides immutability
CREATE TABLE dbo.AuditLog (
    LogID INT PRIMARY KEY IDENTITY,
    EventDescription NVARCHAR(500),
    EventTimestamp DATETIME2
) WITH (LEDGER = ON, APPEND_ONLY = ON); --here
```
## [graph tables](https://learn.microsoft.com/en-us/sql/relational-databases/graphs/sql-graph-architecture)
- having at least two tables for node and edge
- node = entity, edge = relationship
- easier to create than traditional SQL (node-info; edge-from, to, relationship type)
- optimal for complex relationship
### structure
- node tables store hidden `$node_id` to identify each node, edge tables store `$edge_id`, `$from_id`, `to_id` to maintain connections
```
-- Create graph tables --here
CREATE TABLE Person AS NODE;
CREATE TABLE Manages AS EDGE;
CREATE TABLE Knows AS EDGE;

-- Insert nodes
INSERT INTO Person VALUES (1, 'Alice'), (2, 'Bob'), (3, 'Charlie');

-- Insert edges (relationships)
INSERT INTO Manages VALUES (1, 2), (2, 3);

-- Query relationships
SELECT Person1.name, Person2.name 
FROM Person AS Person1, Manages, Person AS Person2
WHERE MATCH (Person1-(Manages)->Person2) --syntax to find relationship type
AND Person1.id = 1;
```

# Module 6
- constraints enforce rules inside the database engine, so every `INSERT`, `UPDATE`, `DELETE` is checked no matter where it comes from app, script, bulk import
- app-level validation can be bypassed and differs between apps -> constraints are the last line of defense

| problem | constraint |
| --- | --- |
| orphaned records | `FOREIGN KEY` |
| duplicate data | `UNIQUE` |
| invalid data | `CHECK` |
| missing critical data | `NOT NULL` |
| referential inconsistency | `FOREIGN KEY` |

## Types of Constraints
### [PRIMARY KEY](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints#primary-key-constraints)
- unique + not null for every row (entity integrity)
- only one per table
- engine automatically creates a unique index for it
```
CREATE TABLE Customer (
    CustomerID INT PRIMARY KEY IDENTITY(1,1), --here
    EmailAddress NVARCHAR(100) NOT NULL
);
```
### [FOREIGN KEY](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints#referential-integrity)
- referential integrity: child row must point to an existing parent row -> no orphaned records
- [cascading actions](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints#referential-integrity) when parent changes: `CASCADE`, `SET NULL`, `SET DEFAULT`
- [FK indexing](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints#indexes-on-foreign-key-constraints): FK column is not indexed automatically -> index it yourself because it is used in `JOIN`
```
CREATE TABLE Order (
    OrderID INT PRIMARY KEY IDENTITY,
    CustomerID INT NOT NULL,
    OrderDate DATETIME2,
    FOREIGN KEY (CustomerID) REFERENCES Customer(CustomerID) --here
);
```
  
### [UNIQUE](https://learn.microsoft.com/en-us/sql/relational-databases/tables/unique-constraints-and-check-constraints#unique-constraints)
- no duplicates in non-PK columns (e.g. email)
- allows `NULL`, but only ONE `NULL` per column (unique nonclustered index enforce this requirement)
```
CREATE TABLE Product (
    ProductID INT PRIMARY KEY,
    SKU NVARCHAR(50) UNIQUE, --here
    ProductName NVARCHAR(100)
);
```
  
### [CHECK](https://learn.microsoft.com/en-us/sql/relational-databases/tables/unique-constraints-and-check-constraints#check-constraints)
- limits values with a logical expression (`TRUE` or `FALSE`)
- `NULL` evaluates to `UNKNOWN` -> passes the CHECK as `NULL` counted as `FALSE`
  - add `NOT NULL` if the value is required
```
CREATE TABLE Employee (
    EmployeeID INT PRIMARY KEY,
    HireDate DATE,
    Salary DECIMAL(10,2),
    CHECK (Salary >= 20000), --here
    CHECK (HireDate <= GETDATE())
);
```
### [DEFAULT](https://learn.microsoft.com/en-us/sql/relational-databases/tables/specify-default-values-for-columns)
- fills a value when `INSERT` omits the column
- always name it, otherwise the system-generated name is different in each environment (dev/test/prod) -> painful for deployment scripts
```
CREATE TABLE Activity (
    ActivityID INT PRIMARY KEY IDENTITY,
    Description NVARCHAR(200),
    CreatedDate DATETIME2 CONSTRAINT DF_Activity_CreatedDate DEFAULT GETUTCDATE(), --here
    IsActive BIT CONSTRAINT DF_Activity_IsActive DEFAULT 1
);
```

## [SEQUENCE](https://learn.microsoft.com/en-us/sql/relational-databases/sequence-numbers/sequence-numbers) vs IDENTITY
- sequence = standalone object that generates numbers, **not tied to any table**
- identity = simple auto-increment for one table only

| scenario | sequence? | reason |
| --- | --- | --- |
| one number series shared across many tables | yes | identity belongs to one table |
| need the number before `INSERT` | yes | `NEXT VALUE FOR` can be called alone |
| reserve a block of numbers at once | yes | `sp_sequence_get_range` |
| restart / cycle values | yes | `CYCLE`, `ALTER SEQUENCE ... RESTART` |
| change spec after creation | yes | `ALTER SEQUENCE` |
| simple auto-increment key on one table | no | identity is enough |

### limitations
- [values are not protected after insertion](https://learn.microsoft.com/en-us/sql/relational-databases/sequence-numbers/sequence-numbers#limitations) (can be updated)
- uniqueness is not enforced -> add `UNIQUE`/PK yourself
- numbers are used even if the transaction rolls back -> gaps
- [creating sequence statement](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-sequence-transact-sql) like below code block
```
-- Create sequence
CREATE SEQUENCE OrderNumber --here
    START WITH 1000
    INCREMENT BY 1
    MINVALUE 1000
    MAXVALUE 999999
    NO CYCLE;

-- use inline during INSERT
INSERT INTO Orders (CustomerID, OrderNumber, OrderDate)
VALUES (100, NEXT VALUE FOR OrderNumber, GETDATE());

-- get value before INSERT
DECLARE @NextOrderNum INT = NEXT VALUE FOR OrderNumber;

-- reserve 100 numbers at once
DECLARE @FirstSeq SQL_VARIANT, @LastSeq SQL_VARIANT;
EXEC sp_sequence_get_range
    @sequence_name = N'OrderNumber',
    @range_size = 100,
    @range_first_value = @FirstSeq OUTPUT,
    @range_last_value = @LastSeq OUTPUT;

-- reset
ALTER SEQUENCE OrderNumber RESTART WITH 1000;
```

## note
- `Order` is a reserved word > use `[Order]` or `Orders` as table name
- can't insert an explicit value into an `IDENTITY` column unless `SET IDENTITY_INSERT ... ON`

# Module 7
- relational tables work best when every row has the same columns
- variable attributes -> many mostly-empty columns or many split tables
- [JSON column](https://learn.microsoft.com/en-us/sql/relational-databases/json/json-data-sql-server): keep predictable fields in normal columns + store the variable part as JSON
  - e.g. product catalog: name, price, category as columns / size+color (shirt), processor+screen (laptop), author (book) in JSON -> new product type needs no `ALTER TABLE`

## when to use JSON columns
- query and index semi-structured data with SQL, no separate NoSQL database

| scenario | example |
| --- | --- |
| user preferences | theme, language, notification options differ per user |
| API responses | nested data that changes when the provider updates the API |
| audit logs | before/after states that adapt as schemas evolve |
| multi-tenant apps | each customer needs different custom fields |
| flexible metadata | tags, labels, properties vary by record |

## create and query JSON columns
- SQL Server 2025+: [native `JSON` type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/json-data-type) (binary format) -> more efficient read, write (partial update), compression than `NVARCHAR(MAX)`
- older versions: store JSON in `NVARCHAR(MAX)`
### [JSON functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/json-functions-transact-sql)
- `JSON_VALUE` -> get a scalar value (string, number)
- `JSON_QUERY` -> get an object or array
- `JSON_MODIFY` -> update a property (works on `NVARCHAR(MAX)`)
- `.modify()` method -> update one property without rewriting the whole document (native `JSON` type, preview)
- index a JSON property: `JSON` column can't be an index key -> create a computed column with `JSON_VALUE` then index that column
```
-- Create table with native JSON type (SQL Server 2025+)
CREATE TABLE ConfigurationData (
    ConfigID INT PRIMARY KEY,
    ConfigSettings JSON NOT NULL --JSON type
);

-- Insert JSON documents as string
INSERT INTO ConfigurationData (ConfigID, ConfigSettings)
VALUES (1, '{"theme":"dark","language":"en","notifications":true}');

-- Query JSON properties
SELECT ConfigID,
       JSON_VALUE(ConfigSettings, '$.theme') AS Theme, -- JSON functions here
       JSON_VALUE(ConfigSettings, '$.language') AS Language,
       JSON_QUERY(ConfigSettings, '$') AS FullConfig
FROM ConfigurationData;

-- Update a single property (SQL Server 2025+ preview)
UPDATE ConfigurationData
SET ConfigSettings.modify('$.theme', 'light')
WHERE ConfigID = 1;

-- Alternative: JSON_MODIFY
UPDATE ConfigurationData
SET ConfigSettings = JSON_MODIFY(CAST(ConfigSettings AS NVARCHAR(MAX)), '$.notifications', CAST(0 AS BIT))
WHERE ConfigID = 1;

-- Index frequently queried JSON property via computed column
ALTER TABLE ConfigurationData
ADD ThemeValue AS JSON_VALUE(ConfigSettings, '$.theme'); 

CREATE INDEX IX_Theme ON ConfigurationData(ThemeValue);
```

## combine relational and JSON
| data | where to store | reason |
| --- | --- | --- |
| every row has same fields and types | normal columns | type validation, simpler queries, direct indexing |
| fields vary by row | JSON column | no schema change for new attributes |

- validate required JSON properties with `CHECK` + `JSON_PATH_EXISTS`
```
-- Product with flexible metadata (SQL Server 2025+)
CREATE TABLE ProductMetadata (
    ProductID INT PRIMARY KEY,
    AdditionalAttributes JSON NOT NULL
        CHECK (JSON_PATH_EXISTS(AdditionalAttributes, '$.weight') = 1),   --here
    FOREIGN KEY (ProductID) REFERENCES Product(ProductID)                 --assume Product table has created
);

INSERT INTO ProductMetadata (ProductID, AdditionalAttributes)
VALUES (1, '{"dimensions":{"length":10,"width":5,"height":8},"weight":2.5,"color":"blue"}');

-- Query nested JSON properties
SELECT ProductID,
       JSON_VALUE(AdditionalAttributes, '$.weight') AS Weight,
       JSON_VALUE(AdditionalAttributes, '$.dimensions.length') AS Length 
FROM ProductMetadata;
```

## JSON design principles
- JSON for semi-structured data only: not for data with consistent schema
- index frequently queried paths: create computed columns for JSON properties often
- validate required properties: use `CHECK` + `JSON_PATH_EXISTS` to ensure if the required fields exist
- JSON complements relational design, doesn't replace it

## note
- outside the lesson: `CREATE JSON INDEX` indexes paths inside a `JSON` column directly (generally available in SQL Server 2025, Azure SQL DB/MI, Fabric SQL; not in SQL Server 2022 or earlier)
  - syntax: `CREATE JSON INDEX ix ON t (json_col) FOR ('$.a', '$.b')`
  - column must be `JSON` type + table needs a clustered primary key
  - one JSON index per `JSON` column; paths can't overlap (`$.a` + `$.a.b` not allowed)
  - offline only (`ONLINE = ON` errors), not usable in index hints, no `LIKE` / `IS NULL` support with `JSON_VALUE` yet
  - computed column + index is still valid and the only option on SQL Server 2022 and earlier

# Module 8
- partitioning decisions are nearly permanent
  - bad partition key -> slower than an unpartitioned table
  - repartitioning multi-TB table = full rebuild + hours of downtime
- [table partitioning](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes): split a large table into partitions but it's still ONE logical table -> each partition can be maintained, archived, queried independently

## partitioning concepts
- partition function -> how data is divided (boundary values)
- partition scheme -> maps partitions to filegroups
- partitioning column -> decides which partition each row goes to

### benefits
- performance
  - partition elimination: only read partitions that match `WHERE`
  - parallel processing (via CPU cores) across partitions
  - statistics (aggregation functions) per partition
  - shallower b-tree per partition because of less rows than the whole table
- operations
  - rebuilding index per partition is easy because other partitions can remain online while the target partition has to rebuild as writing operations can cause messy arrangement. 
  - fast archive with partition switching (metadata only -> in seconds)
  - tiered storage (old partitions on cheaper storage)
- example:
  - 1.2 TB transactions table
    - monthly partitions -> date queries 10-20x faster
    - index rebuild 6 hrs -> 20 min per partition
    - archive 4-hr locks -> seconds, storage cost -40%

### partitioning criteria
| scenario | partitioning? | reason |
| --- | --- | --- |
| 80%+ of queries filter on one column (date, region) | yes | partition elimination reads only relevant partitions |
| regular archival of old data | yes | switch partitions out in seconds instead of `DELETE` |
| rebuild indexes on recent data only | yes | rebuild current partition, others stay online |
| multi-TB table with tiered storage | yes | move old partitions to cheaper storage |
| queries scan full table or filter on many columns | no | all partitions scanned -> worse than unpartitioned |
| single-row lookups / small range scans | no | overhead without benefit |
| no column matches query patterns | no | can't choose a good key |

```
-- Partition function (date ranges)
-- RANGE RIGHT for datetime > same-day values stay together
CREATE PARTITION FUNCTION PF_OrderDate (DATETIME2) -- partition function
    AS RANGE RIGHT FOR VALUES 
    ('2024-01-01', '2024-04-01', '2024-07-01', '2024-10-01');

-- create Partition scheme -> single filegroup (recommended)
-- multiple filegroups only for tiered storage or independent backups
CREATE PARTITION SCHEME PS_OrderDate --here
    AS PARTITION PF_OrderDate ALL TO ([PRIMARY]);

-- Partitioned table includes partition column in PK for clustered index alignment
CREATE TABLE Orders (
    OrderID INT NOT NULL,
    OrderDate DATETIME2 NOT NULL,
    CustomerID INT,
    Amount DECIMAL(10,2),
    CONSTRAINT PK_Orders PRIMARY KEY (OrderID, OrderDate)
) ON PS_OrderDate(OrderDate); 
```
- 4 boundaries -range right-> 5 partitions (before 2024:'2024-01-01', '2024-01-01':'2024-04-01', '2024-04-01':'2024-07-01', '2024-07-01':'2024-10-01', '2024-10-01':after )

## partitioning strategies
- partition key is the most important decision
  - query patterns: 80%+ of queries filter on it
  - even distribution: no single partition holds 90% of rows
  - maintenance alignment: date column for time-based archival
  - stability: value doesn't change after `INSERT`

### range partitioning
- most common values for partition: time-series, sequential data (invoice number, order ID), numeric ranges (salary bands, price tiers)

| pattern of partition range | when to use |
| --- | --- |
| daily | high volume, short retention |
| weekly | medium volume, 6-12 months retention |
| monthly | most common, balances partition count and size |
| quarterly | lower volume, multi-year retention |
| yearly | archive, long-term history |

```
-- RANGE RIGHT > 5 partitions: <100000, 100000-199999, 200000-299999, 300000-399999, >=400000
CREATE PARTITION FUNCTION PF_InvoiceNumber (INT)
    AS RANGE RIGHT FOR VALUES
    (100000, 200000, 300000, 400000);
```
### categorical values
- `RANGE` also works on strings (region, tenant, department) > placed by sort order
```
CREATE PARTITION FUNCTION PF_Region (NVARCHAR(50))
    AS RANGE LEFT FOR VALUES ('East', 'North', 'South', 'West'); --here

CREATE PARTITION SCHEME PS_Region
    AS PARTITION PF_Region ALL TO ([PRIMARY]);

CREATE TABLE RegionalData (
    DataID INT NOT NULL,
    Region NVARCHAR(50) NOT NULL,
    Value DECIMAL(10,2),
    CONSTRAINT PK_RegionalData PRIMARY KEY (DataID, Region)
) ON PS_Region(Region);
```
#### RANGE LEFT vs RANGE RIGHT
- `RANGE LEFT` -> boundary value belongs to the partition on its left (`<`)
- `RANGE RIGHT` -> boundary value belongs to the partition on its right (`>=`)  (natural for dates (`'2024-04-01'` starts Q2))

## index partitioning
- aligned index
  - same partition scheme as the table (default for nonclustered indexes to inherit table's partition scheme)
  - fast partition switching, simpler maintenance, better elimination
- nonaligned index
  - different partitioning or none from primary key
  - can't use partition switching
  - not supported on tables with >1000 partitions
- use aligned when: archive via switching, rebuild partitions independently, queries filter on partition key
```
-- Partitioned (aligned) non-clustered index
CREATE NONCLUSTERED INDEX IX_Orders_Customer
    ON Orders(CustomerID)
    ON PS_OrderDate(OrderDate);

-- Partitioned columnstore index
CREATE NONCLUSTERED COLUMNSTORE INDEX IX_SalesData_CS
    ON SalesData(Revenue, Region)
    ON PS_SalesDate(SaleDate);
```

## manage partition operations
- common operations:
  - querying partition metadata
  - adding new partitions as data grows
  - removing old partitions during archival
- functions for the operations
  - [`$PARTITION` function](https://learn.microsoft.com/en-us/sql/t-sql/functions/partition-transact-sql) -> which partition a value goes to
  - [`ALTER PARTITION FUNCTION`](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-partition-function-transact-sql) -> `SPLIT RANGE` (add boundary), `MERGE RANGE` (remove boundary)
```
-- View partition information
SELECT
    $PARTITION.PF_OrderDate(OrderDate) AS PartitionNumber, --here
    MIN(OrderDate) AS MinDate,
    MAX(OrderDate) AS MaxDate,
    COUNT(*) AS [RowCount]
FROM Orders
GROUP BY $PARTITION.PF_OrderDate(OrderDate)
ORDER BY PartitionNumber;

-- Add new boundary > Oct-Dec partition becomes Oct + Nov-Dec
ALTER PARTITION FUNCTION PF_OrderDate()
    SPLIT RANGE ('2024-11-01'); --here

-- Remove boundary > merge pre-2024 partition with Q1 2024
ALTER PARTITION FUNCTION PF_OrderDate()
    MERGE RANGE ('2024-01-01'); --here
```
- archive pattern: `ALTER TABLE ... SWITCH PARTITION` old data out to an archive table -> then `MERGE RANGE` the empty partition
- plan ahead: in a scheme with several filegroups, run `ALTER PARTITION SCHEME ... NEXT USED` before `SPLIT`

## best practices
- align indexes with table partitions (same scheme for tables and indexes)
- monitor data distribution + check partition elimination in execution plans
- automate partition management: add partitions before the last boundary is reached, archive old ones
- avoid over-partitioning: millions of rows per partition, not thousands
- include partition key in PK for clustered index alignment


# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/design-implement-database-objects/9-exercise-create-database-objects)
