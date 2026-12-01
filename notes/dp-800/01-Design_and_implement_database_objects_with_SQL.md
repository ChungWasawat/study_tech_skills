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
