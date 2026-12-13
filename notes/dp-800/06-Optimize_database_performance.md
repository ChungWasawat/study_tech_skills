# Module 1
## intro
- scenario: e-commerce app on Azure SQL Database, holiday sale -> throughput drops, timeouts
  - under-provisioned? table scans instead of seeks? blocking chains? bad plan?
  - each question -> different tool + different fix
- performance problems rarely have one cause: hardware config x concurrency x query execution x workload
- slow query at peak can cascade into an outage; wrong isolation level -> stale reads or long blocking

## what I'll learn
- [ ] recommend configurations: service tiers, compute tiers, resource limits
- [ ] isolation levels + concurrency controls (consistency vs throughput)
- [ ] analyze queries with execution plans + DMVs
- [ ] monitor/tune with Query Store + Query Performance Insight
- [ ] find and fix blocking + deadlocks with DMVs + Extended Events

# Module 2
## [resource models](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-sql-database-vcore)
| model | what | notes |
| --- | --- | --- |
| vCore | choose cores, memory, storage, hardware, tier separately | maps to on-prem CPU/memory, reserved pricing + Azure Hybrid Benefit, recommended for new deployments + migrations |
| DTU | CPU + memory + I/O bundled into one unit (Basic, Standard, Premium) | simple preconfigured packages, no separate resource dimensions |

## vCore service tiers
| feature | General Purpose | Business Critical | Hyperscale |
| --- | --- | --- | --- |
| storage | remote (Azure Blob/premium storage), 5-10 ms latency | local SSD, 1-2 ms latency | decoupled page servers + local SSD cache |
| max storage | 4 TB | 4 TB | 128 TB |
| max IOPS per vCore | 320 | 4,000 | 5,500 |
| HA replicas | 1 (spare node, no read replica) | Always On AG, 3 secondaries, 1 free readable | 0-4 HA replicas + named replicas |
| failover | Service Fabric moves compute, reattaches remote files | fastest (synchronous replicas) | configurable |
| best for | budget, moderate latency | low latency, high I/O, ~2.7x GP cost | large DBs, fast scaling without data copy |

## compute tiers
| tier | billing | use |
| --- | --- | --- |
| provisioned | fixed vCores, hourly | predictable workload |
| [serverless](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview) | auto-scale vCores, per second | intermittent/dev; GP + Hyperscale; auto-pause only GP |

## match config to workload
| need | choose |
| --- | --- |
| consistent < 2 ms latency | Business Critical |
| > 4 TB or fast growth | Hyperscale |
| read-heavy | BC free read replica / Hyperscale named replicas |
| predictable cost | GP provisioned |
| intermittent usage | serverless (GP/Hyperscale) |
| highest availability | Business Critical |

## database-level settings
### MAXDOP
- max threads per query; default **8** (older DBs before Sept 2020 = 0 unlimited -> one analytic query starves OLTP)
- avoid MAXDOP 0 in production; can set different value for secondaries; override per query
```
ALTER DATABASE SCOPED CONFIGURATION SET MAXDOP = 8;                     --here
ALTER DATABASE SCOPED CONFIGURATION FOR SECONDARY SET MAXDOP = 4;
SELECT ... FROM dbo.Orders OPTION (MAXDOP 1);                           -- per query
```
### [automatic tuning](https://learn.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-overview)
| option | does | default |
| --- | --- | --- |
| `FORCE_LAST_GOOD_PLAN` | regression detected -> force previous faster plan | ON |
| `CREATE_INDEX` | create + verify missing indexes | OFF |
| `DROP_INDEX` | drop unused/duplicate indexes (never unique/PK) | OFF |
- every change validated (30 min - 72 h) -> reverted automatically if worse
```
ALTER DATABASE CURRENT
SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON, CREATE_INDEX = ON, DROP_INDEX = OFF); --here
```
### compatibility level
- new DBs -> 170 (highest); existing DBs never upgraded automatically (BACPAC import keeps source level)
| level | unlocks |
| --- | --- |
| 150 | batch mode on rowstore, table variable deferred compilation, scalar UDF inlining |
| 160 | parameter sensitive plan (PSP) optimization, CE feedback |
| 170 | optional parameter plan optimization |
- upgrade: Query Store baseline -> upgrade in test -> compare -> force old plan if regression
```
ALTER DATABASE CURRENT SET COMPATIBILITY_LEVEL = 170; --here
```
### OPTIMIZE_FOR_AD_HOC_WORKLOADS
- many single-use plans crowd out reused ones -> first run caches only a small stub, full plan on 2nd run
```
ALTER DATABASE SCOPED CONFIGURATION SET OPTIMIZE_FOR_AD_HOC_WORKLOADS = ON; --here
```
### accelerated database recovery (ADR)
- always ON in Azure SQL DB (can't disable)
- constant recovery time, instant rollback, aggressive log truncation
- row versions in **persistent version store (PVS)** inside the database (not tempdb) -> uses DB storage
- write-heavy -> more page splits/log -> keep transactions short, fewer aborts
```
SELECT persistent_version_store_size_kb  -- off-row versions only
FROM sys.dm_tran_persistent_version_store_stats; --here
```

# Module 3
## concurrency side effects
| effect | what | example |
| --- | --- | --- |
| dirty read | read another transaction's UNcommitted data | discounted price later rolled back |
| nonrepeatable read | same row read twice -> different value (other tx committed in between) | stock count changes |
| phantom read | same query twice -> new rows appear | new orders in last hour |
- matters most for multi-statement transactions (read -> rules -> write)
```
-- oversell: both read stock = 1, both buy -> StockCount = -1
-- fix: lock the row when reading, or update conditionally
UPDATE Products SET StockCount = StockCount - 1
WHERE ProductID = 42 AND StockCount > 0;   --here
IF @@ROWCOUNT = 0 THROW 50001, 'Out of stock', 1;
```

## [isolation levels](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)
| level | concurrency | dirty | nonrepeatable | phantom | readers vs writers block? |
| --- | --- | --- | --- | --- | --- |
| READ UNCOMMITTED | pessimistic | yes | yes | yes | no |
| READ COMMITTED (SQL Server default) | pessimistic | no | yes | yes | yes |
| REPEATABLE READ | pessimistic | no | no | yes | yes |
| SERIALIZABLE | pessimistic (range locks) | no | no | no | yes |
| READ COMMITTED SNAPSHOT (RCSI) | optimistic (versions) | no | yes | yes | no |
| SNAPSHOT | optimistic (versions) | no | no | no | no (update conflicts) |
- RCSI: statement sees data as of statement start; **default in Azure SQL DB**; no code change
- SNAPSHOT: whole transaction sees data as of transaction start; same row updated by 2 tx -> update conflict error
```
ALTER DATABASE CURRENT SET ALLOW_SNAPSHOT_ISOLATION ON;  -- already ON in Azure SQL DB
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;                --here per session
BEGIN TRANSACTION;
    -- many queries, same point-in-time data
COMMIT;
```

## [optimized locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking)
- always ON in Azure SQL DB, works with RCSI
- transaction ID (TID) locking -> one lock on the transaction ID instead of many row/key locks -> less lock escalation
- lock after qualification (LAQ) -> read latest committed version without lock, check predicate, lock only qualifying rows (needs RCSI)

## choose isolation level
- start with default RCSI + optimized locking
- SNAPSHOT -> multi-query report needing the same point in time
- SERIALIZABLE -> only when phantoms cause real errors (double-booking) -> more blocking + deadlocks
- keep transactions short, never wait for user input/API inside a transaction

# Module 4
## [execution plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans)
| plan | how | shows |
| --- | --- | --- |
| estimated | `SET SHOWPLAN_XML ON` / Display Estimated Execution Plan | operators + estimated rows, query NOT run |
| actual | `SET STATISTICS XML ON` / Include Actual Execution Plan | + actual rows, time, memory grants, warnings |
- data flows right -> left (rightmost operators read tables, leftmost returns result)
- estimated 100 vs actual 10,000 rows -> stale statistics -> `UPDATE STATISTICS`

## common plan issues
| sign | meaning | fix |
| --- | --- | --- |
| Table/Index Scan on big table | reads every row | index on filter column (scan OK for small tables) |
| Index Seek | targeted, efficient | - |
| estimated << actual rows | stale stats -> wrong join type, small memory grant | `UPDATE STATISTICS` |
| Key Lookup | nonclustered index missing columns -> extra lookup per row | `INCLUDE` columns (bigger index, slower writes) |
| thick arrows early | many rows flowing | missing filter/index |
| green missing index text | optimizer suggestion | right-click -> Missing Index Details -> review |

## [operator](https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference) warnings (yellow triangle)
| warning | fix |
| --- | --- |
| missing statistics | create/update statistics |
| excessive memory grant | update stats, filter earlier |
| no join predicate | fix `ON` clause (Cartesian product) |
| implicit conversion | match parameter type to column (`nvarchar` vs `varchar`) -> seek instead of scan |
| sort/hash spill to tempdb | update stats, reduce rows before sort |

## DMVs
- plans explain ONE query; DMVs find WHICH queries to look at
- permission: `VIEW DATABASE STATE` (Azure SQL DB), `VIEW SERVER STATE` (SQL Server)

| DMV | use |
| --- | --- |
| `sys.dm_exec_query_stats` | aggregated stats of cached plans -> most expensive queries |
| `sys.dm_exec_sql_text` / `sys.dm_exec_query_plan` | text / plan for a handle |
| `sys.dm_exec_requests` | currently running: wait type, blocking session, CPU, reads |
| `sys.dm_db_missing_index_*` | missing index suggestions + improvement estimate |
| `sys.dm_exec_sessions` | connected sessions, host, program |
| `sys.dm_os_waiting_tasks` | waiting tasks + resources |
```
-- top 10 by avg CPU (times in microseconds)
SELECT TOP 10
    qs.total_worker_time / qs.execution_count AS avg_cpu_time,
    qs.execution_count,
    qs.total_logical_reads / qs.execution_count AS avg_logical_reads,
    SUBSTRING(st.text, (qs.statement_start_offset / 2) + 1,
        ((CASE qs.statement_end_offset WHEN -1 THEN DATALENGTH(st.text)
          ELSE qs.statement_end_offset END - qs.statement_start_offset) / 2) + 1) AS query_text
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS st  --here
ORDER BY avg_cpu_time DESC;

-- running now
SELECT r.session_id, r.status, r.wait_type, r.wait_time, r.blocking_session_id, r.cpu_time, r.logical_reads, t.text
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.session_id > 50   -- skip system sessions
ORDER BY r.cpu_time DESC;

-- missing indexes
SELECT mid.statement AS table_name, mid.equality_columns, mid.inequality_columns, mid.included_columns,
       migs.avg_total_user_cost * migs.avg_user_impact * (migs.user_seeks + migs.user_scans) AS improvement_measure --here
FROM sys.dm_db_missing_index_groups AS mig
INNER JOIN sys.dm_db_missing_index_group_stats AS migs ON migs.group_handle = mig.index_group_handle
INNER JOIN sys.dm_db_missing_index_details AS mid ON mig.index_handle = mid.index_handle
ORDER BY improvement_measure DESC;
```
- missing index = suggestion, test read gain vs write cost first
- workflow: DMVs find expensive query -> plan shows why (scan, stale stats, key lookup)

# Module 5
## [Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
- historical baseline -> diagnose regressions after deployments; ON by default in Azure SQL DB
| store | keeps |
| --- | --- |
| plan store | all plans of a query over time |
| runtime stats store | CPU, duration, reads, rows per plan per time interval |
| wait stats store | waits per query/plan by wait type |

## SSMS Query Store views
| view | use |
| --- | --- |
| Regressed Queries | queries worse than before (after deployment) -> compare plans |
| Top Resource Consuming Queries | daily tuning start point |
| Queries With High Variation | parameter sensitivity / data skew |
| Queries With Forced Plans | manage forced plans |
| Query Wait Statistics | waits by category (CPU, Lock, Buffer IO, Memory) + queries |
```
-- top 10 by avg duration last hour (microseconds)
SELECT TOP 10 qt.query_sql_text, q.query_id, p.plan_id,
       ROUND(CONVERT(FLOAT, SUM(rs.avg_duration * rs.count_executions))
             / NULLIF(SUM(rs.count_executions), 0), 2) AS avg_duration,
       SUM(rs.count_executions) AS total_executions
FROM sys.query_store_query_text AS qt
INNER JOIN sys.query_store_query AS q ON qt.query_text_id = q.query_text_id
INNER JOIN sys.query_store_plan AS p ON q.query_id = p.query_id
INNER JOIN sys.query_store_runtime_stats AS rs ON p.plan_id = rs.plan_id --here
WHERE rs.last_execution_time > DATEADD(HOUR, -1, GETUTCDATE())
GROUP BY qt.query_sql_text, q.query_id, p.plan_id
ORDER BY avg_duration DESC;
```

## force a plan / Query Store hints
- force plan = quick rollback while you find root cause
- hints = change query behavior without changing app code
```
EXEC sp_query_store_force_plan @query_id = 42, @plan_id = 17;     --here
EXEC sp_query_store_unforce_plan @query_id = 42, @plan_id = 17;

EXEC sp_query_store_set_hints @query_id = 42, @query_hints = N'OPTION (MAXDOP 1)';
EXEC sp_query_store_set_hints @query_id = 42, @query_hints = N'OPTION (RECOMPILE)';  -- parameter sensitivity
EXEC sp_query_store_set_hints @query_id = 42, @query_hints = N'OPTION (MAXDOP 1, MAX_GRANT_PERCENT = 10)';
EXEC sp_query_store_clear_hints @query_id = 42;

ALTER DATABASE CURRENT SET QUERY_STORE (WAIT_STATS_CAPTURE_MODE = ON); -- wait stats per query
```

## [Query Performance Insight](https://learn.microsoft.com/en-us/azure/azure-sql/database/query-performance-insight-use) (QPI)
- Azure portal: database -> Intelligent Performance -> Query Performance Insight
- default top 5 CPU queries; Custom tab: Duration/Execution count, 24h/week/month, 5/10/20 queries, Sum/Max/Min/Avg
- query detail: CPU, duration, execution count charts
- Database Advisor annotations (create index, parameterize) -> apply from portal
- needs Query Store active; top 5-20 only

## best practices
- capture mode `AUTO`, size-based cleanup `AUTO`
- check Regressed Queries after deployments, stats updates, index changes
- plan forcing = short-term -> fix root cause
- most common problem: out of space -> silently READ_ONLY
```
SELECT actual_state_desc, desired_state_desc, current_storage_size_mb, max_storage_size_mb, readonly_reason
FROM sys.database_query_store_options;  --here READ_ONLY vs READ_WRITE

ALTER DATABASE CURRENT SET QUERY_STORE (MAX_STORAGE_SIZE_MB = 1024);
ALTER DATABASE CURRENT SET QUERY_STORE CLEAR;  -- or remove all data
```

# Module 6
## blocking
- one session holds a lock, another needs a conflicting lock -> waits until commit/rollback
- RCSI (default in Azure SQL) -> readers don't block; writer vs writer + higher isolation still block
- **head blocker** = top of the chain (its own `blocking_session_id` = 0)
```
-- blocked sessions
SELECT r.session_id, r.blocking_session_id, r.wait_type, r.wait_time, r.wait_resource, t.text, r.status
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.blocking_session_id <> 0      --here
ORDER BY r.wait_time DESC;
-- 55 <- 52, 60 <- 52 -> session 52 is the head blocker -> check it in sys.dm_exec_sessions
```

| scenario | fix |
| --- | --- |
| long-running query | optimize, index, touch fewer rows |
| sleeping session with open transaction (timeout/cancel without rollback) | `SET XACT_ABORT ON` |
| app didn't fetch all rows | fetch to completion |
| session rolling back (after KILL/deadlock) | wait; avoid huge batches at peak (ADR makes rollback fast) |
| orphaned connection (client crash) | `KILL <session_id>;` |
- resolve: find head blocker -> will it finish? -> orphaned -> `KILL` -> check plan/indexes
- prevent: short transactions, commit quickly, `XACT_ABORT ON`, no user interaction inside transactions

## [deadlocks](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide)
- circular wait: A holds row 1 wants row 2, B holds row 2 wants row 1
- deadlock monitor checks every 5 s (down to 100 ms when frequent) -> kills cheapest victim -> error **1205**

## capture deadlocks (Extended Events)
| platform | how |
| --- | --- |
| SQL Server / Managed Instance | `system_health` session captures by default |
| Azure SQL Database | create database-scoped session on `sqlserver.database_xml_deadlock_report` |
```
CREATE EVENT SESSION [deadlocks] ON DATABASE
ADD EVENT sqlserver.database_xml_deadlock_report   --here
ADD TARGET package0.ring_buffer
WITH (STARTUP_STATE = ON, MAX_MEMORY = 4 MB);
GO
ALTER EVENT SESSION [deadlocks] ON DATABASE STATE = START;
GO
-- read the ring buffer
SELECT d.value('(/event/@timestamp)[1]', 'datetime2') AS deadlock_time,
       d.query('/event/data[@name=''xml_report'']/value/deadlock') AS deadlock_xml
FROM (SELECT CAST(target_data AS XML) AS rb
      FROM sys.dm_xe_database_sessions AS s
      INNER JOIN sys.dm_xe_database_session_targets AS t
          ON CAST(t.event_session_address AS BINARY(8)) = CAST(s.address AS BINARY(8))
      WHERE s.name = N'deadlocks' AND t.target_name = N'ring_buffer') AS ring_buffer
CROSS APPLY rb.nodes('/RingBufferTarget/event[@name=''database_xml_deadlock_report'']') AS xevent(d)
ORDER BY deadlock_time DESC;
```
- deadlock graph: **victim-list** (killed tx), **process-list** (queries, isolation, lock modes), **resource-list** (locked resources, owners/waiters)
- Azure portal can alert on deadlocks

## prevent + handle deadlocks
- same object access order (standardize via procedures)
- short transactions
- RCSI + optimized locking
- indexes to narrow scans (fewer locks)
- Query Store plan forcing if a plan change caused it
- app: retry on 1205 with random delay (1-3 s + random)
```
DECLARE @retry int = 0;
WHILE @retry < 3
BEGIN
    BEGIN TRY
        BEGIN TRANSACTION;
        -- data modifications
        COMMIT TRANSACTION;
        BREAK;                                  -- success
    END TRY
    BEGIN CATCH
        IF XACT_STATE() <> 0 ROLLBACK TRANSACTION;
        IF ERROR_NUMBER() = 1205 AND @retry < 2 --here deadlock victim -> retry
        BEGIN
            SET @retry += 1;
            WAITFOR DELAY '00:00:01';
        END
        ELSE THROW;
    END CATCH
END;
```

## note
- lesson's MAXDOP code had no values -> `SET MAXDOP = 8`, `OPTION (MAXDOP 1)`
- Business Critical: 1 primary + 3 secondaries, one secondary readable for free (read scale-out)
- `ALLOW_SNAPSHOT_ISOLATION` is already ON by default in Azure SQL DB (lesson says you must enable it -> true for SQL Server)
- lesson's oversell example doesn't actually show isolation behavior (both SELECTs before UPDATEs; under REPEATABLE READ it deadlocks) -> fix with conditional `UPDATE ... WHERE StockCount > 0` or `WITH (UPDLOCK, HOLDLOCK)` on the read
- execution plans flow right -> left (lesson says left to right)
- lesson's blocking query filters `blocking_session_id <> 0` so it can't show the head blocker row itself -> find ids that appear in `blocking_session_id` but aren't blocked
- lesson's retry block had no loop ("retry logic here") -> I wrote a WHILE loop version
- Query Store durations/CPU in microseconds

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/optimize-database-performance/07-exercise-optimize-query-performance)

# Summary
- config: vCore vs DTU, GP / BC / Hyperscale by latency, storage, availability; provisioned vs serverless
- isolation: consistency vs concurrency, RCSI + optimized locking default in Azure SQL DB
- plans + DMVs: scans, estimate errors, key lookups, warnings, expensive queries, missing indexes
- Query Store: force plans, hints without code change, QPI in portal
- blocking/deadlocks: head blocker via `sys.dm_exec_requests`, Extended Events deadlock graph, short tx, same order, retry 1205
- links
  - [vCore purchasing model](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-sql-database-vcore)
  - [locking and row versioning guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)
  - [execution plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans)
  - [Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
  - [Query Performance Insight](https://learn.microsoft.com/en-us/azure/azure-sql/database/query-performance-insight-use)
  - [resolve blocking in Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/understand-resolve-blocking)
  - [deadlocks guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide)
