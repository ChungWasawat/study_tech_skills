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

### Managed Instance





