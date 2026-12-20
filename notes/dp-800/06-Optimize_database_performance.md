# Module 1
## intro
- scenario: online shop on Azure SQL DB gets slow and times out during a sale
- "slow" has many causes -> each needs a different tool

| cause | tool | module |
| --- | --- | --- |
| database too small | service tier / settings | 2 |
| sessions read/lock the same rows | isolation levels | 3 |
| one bad query | execution plan + dynamic management views/ DMVs | 4 |
| query got slower after a change | Query Store | 5 |
| sessions wait on each other / deadlock | blocking DMVs + Extended Events | 6 |

```mermaid
flowchart LR
    A[it's slow] --> B{all queries or one?}
    B -->|all| C[check tier / resources]
    B -->|one| D[plan + DMVs]
    D --> E{was it fast before?}
    E -->|yes| F[Query Store: regression]
    A --> G{waiting, not running?}
    G -->|yes| H[blocking / deadlocks]
```

## what I'll learn
- [ ] recommend configurations: service tiers, compute tiers, resource limits
- [ ] isolation levels + concurrency controls (consistency vs throughput)
- [ ] analyze queries with execution plans + DMVs
- [ ] monitor/tune with Query Store + Query Performance Insight
- [ ] find and fix blocking + deadlocks with DMVs + Extended Events

# Module 2
## [resource models](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-sql-database-vcore)
- first decision when sizing Azure SQL Database: how you buy resources

| model | what you choose | why pick it |
| --- | --- | --- |
| vCore | number of cores, hardware generation, service tier, storage, separately | maps to on-prem sizing (8 cores on-prem -> ~8 vCores), reserved capacity + Azure Hybrid Benefit discounts, recommended for new deployments and migrations |
| DTU | one bundled unit of CPU + memory + IO (Basic, Standard, Premium) | simple fixed packages; but you can't scale CPU without also paying for IO |

- exam angle: "need to control CPU and storage independently" / "use existing SQL licenses" -> vCore

## vCore service tiers
- the tier decides the storage architecture, which decides latency, max size and availability

| feature | General Purpose | Business Critical | Hyperscale |
| --- | --- | --- | --- |
| storage | remote premium storage separating from compute, ~5-10 ms IO latency | local SSD on the compute node (same node), ~1-2 ms | independent page servers + local SSD cache on compute |
| max data size | 4 TB | 4 TB | 128 TB |
| IOPS per vCore | ~320 | ~4,000 | ~5,500 (cache dependent) |
| HA | 1 node + spare; on failure compute moves and reattaches remote files | Always On Availability Group: 1 primary + 3 secondaries, 1 readable for free | 0-4 High Availability replicas + named replicas |
| failover | slower (new node must start + warm cache) | fastest (synchronous replicas ready) | fast; depends on replicas |
| best for | most workloads, budget | low latency, IO heavy, critical OLTP (~2.7x GP cost for the same vcore) | very large or fast-growing DBs; scale without copying data, fast backups/restores |

- why Hyperscale scales fast: storage is separate from compute, so adding compute or a replica doesn't copy the data

## compute tiers

| tier | billing | use |
| --- | --- | --- |
| provisioned | fixed vCores, billed hourly whether used or not | steady, predictable workloads |
| [serverless](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview) | min-max vCores, scales automatically, billed per second for what's used | intermittent / unpredictable use, dev/test |

- serverless is available in General Purpose and Hyperscale; **auto-pause** (no compute bill while idle) only in General Purpose
- downside of auto-pause: first connection after a pause waits for resume (cold start), cache is empty -> not for apps that need instant response

## match config to workload

| need | choose | reason |
| --- | --- | --- |
| consistent < 2 ms IO latency | Business Critical | local SSD |
| > 4 TB or fast growth | Hyperscale | up to 128 TB, no data copy on scale |
| read-heavy reports | BC free readable secondary / Hyperscale named replicas | offload reads (`ApplicationIntent=ReadOnly`) |
| predictable cost | GP provisioned | fixed hourly price |
| used a few hours a day | serverless (GP for auto-pause) | pay per second, pause when idle |
| highest availability | Business Critical (zone redundant) | 3 synchronous secondaries |

## database-level settings
- after the tier, a few settings change how Azure SQL Database uses those resources:
  - parallelism
  - query optimization
  - recovery

### MAXDOP
- max degree of parallelism = max number of threads one query may use
- why it matters: a single big analytic query with unlimited parallelism can take every core and starve the many small OLTP queries
- Azure SQL DB default **8**; databases created before Sept 2020 may still have 0 (= unlimited)
- avoid 0 in production because it counts unlimited parallelism; you can set a different value for readable secondaries (reporting) and override per query
```
ALTER DATABASE SCOPED CONFIGURATION SET MAXDOP = 8;                 
ALTER DATABASE SCOPED CONFIGURATION FOR SECONDARY SET MAXDOP = 4;   -- read replicas
SELECT ... FROM dbo.Orders OPTION (MAXDOP 1);                       -- one query, no parallelism
```

### [automatic tuning](https://learn.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-overview)
- if query optimizer doesn't pick the best plan: stat -> stale, data distribution shift, slower plan than yesterday
- Azure watches the workload (through Query Store) and fixes the problems itself

| option | does | default |
| --- | --- | --- |
| `FORCE_LAST_GOOD_PLAN` | a query gets a new, slower plan (plan regression) -> force the previous faster plan | ON |
| `CREATE_INDEX` | create indexes it thinks are missing, then verify they help | OFF |
| `DROP_INDEX` | drop unused / duplicate indexes (never unique or PK) | OFF |

- every action is validated (30 min to 72 h of measurements) and reverted automatically if performance got worse -> low risk to enable
```
ALTER DATABASE CURRENT
SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON, CREATE_INDEX = ON, DROP_INDEX = OFF);
```

### compatibility level
- decides which optimizer behaviors (Intelligent Query Processing features) the database uses
- new databases get the latest (170); existing databases keep their level forever unless you change it (also a BACPAC-file import keeps the source level) -> migrated DBs often miss newer features

| level | unlocks |
| --- | --- |
| 150 | batch mode on rowstore, table variable deferred compilation, scalar user-defined function -UDF inlining |
| 160 | parameter sensitive plan (PSP) optimization, cardinality estimation (CE) feedback |
| 170 | optional parameter plan optimization |

- upgrading can make some queries slower -> safe process: Query Store captures a baseline -> raise level in test -> compare -> force the old plan for any query that regressed
```
ALTER DATABASE CURRENT SET COMPATIBILITY_LEVEL = 170;
```

### OPTIMIZE_FOR_AD_HOC_WORKLOADS
- problem: apps that build SQL strings (not parameterized) create thousands of plans used once -> plan cache fills with junk, useful plans get evicted
- ON -> first execution caches only a small stub; full plan cached only if the same query runs a second time
```
ALTER DATABASE SCOPED CONFIGURATION SET OPTIMIZE_FOR_AD_HOC_WORKLOADS = ON;
```

### accelerated database recovery (ADR)
- always ON in Azure SQL DB (can't turn off)
- keeps row versions so recovery and rollback don't need to replay a long log -> constant recovery time, instant rollback even of huge transactions, log can be truncated aggressively
- versions stored in the **persistent version store (PVS)** inside the database (not tempdb) -> uses database storage
- write-heavy workloads -> more version data; keep transactions short and avoid many aborted transactions so PVS cleanup keeps up
```
SELECT persistent_version_store_size_kb     -- grows if a long transaction prevents cleanup
FROM sys.dm_tran_persistent_version_store_stats;
```

# Module 3
## why isolation levels matter
- many users read and write the same rows at the same time. the isolation level decides what one transaction may see of another's unfinished work
- stricter = more correct, but more locking/blocking; looser = faster, but possible wrong reads

## concurrency side effects

| effect | what happens | example |
| --- | --- | --- |
| dirty read | read data another transaction hasn't committed yet (may be rolled back) | you show a discounted price that the other transaction then cancels |
| nonrepeatable read | read the same row twice in one transaction, get different values | stock count changes between your check and your update |
| phantom read | run the same query twice, new rows appear | "orders in the last hour" returns 10, then 11 |
| lost update | two transactions read, both update, one overwrites the other | |

- matters most for multi-step transactions: read -> decide -> write. a single `UPDATE` statement is safe on its own

### example: oversell
- two buyers, stock = 1. both `SELECT StockCount` (1), both decide "OK", both `UPDATE` -> stock = -1
- READ COMMITTED doesn't stop this: the read lock is released right after reading
- fix: make the check and the change one atomic statement, or lock the row when reading
```
UPDATE Products SET StockCount = StockCount - 1
WHERE ProductID = 42 AND StockCount > 0;     -- check + change in one statement
IF @@ROWCOUNT = 0 THROW 50001, 'Out of stock', 1;

-- or: SELECT ... FROM Products WITH (UPDLOCK, HOLDLOCK) WHERE ProductID = 42; inside the transaction
```

## [isolation levels](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)
- 2 approaches:
  - **pessimistic (locking)**: readers take shared locks -> writers wait for readers and readers wait for writers
  - **optimistic (row versioning)**: readers read the last committed VERSION of the row -> no waiting, cost is version storage

| level | type | dirty | nonrepeatable | phantom | readers and writers block each other? |
| --- | --- | --- | --- | --- | --- |
| READ UNCOMMITTED (`NOLOCK`) | locking | yes | yes | yes | no |
| READ COMMITTED (SQL Server default) | locking | no | yes | yes | yes |
| REPEATABLE READ | locking (holds read locks) | no | no | yes | yes |
| SERIALIZABLE | locking (range locks -more than just read rows, including all values in range -> more cost) | no | no | no | yes, most (higher chance of deadlock) |
| READ COMMITTED SNAPSHOT (RCSI) | versioning | no | yes | yes | no |
| SNAPSHOT | versioning | no | no | no | no (but update conflicts) |

- **row-versioning**: it stores previous version in version store/ persistent version store because accelerated database recovery is always enabled
- **RCSI**: each statement sees data as committed when the STATEMENT started. default in Azure SQL DB, no code change (it changes how READ COMMITTED behaves at database level)
- **SNAPSHOT**: the whole transaction sees data as of when the TRANSACTION started -> a report with 5 queries gets one consistent picture. if two snapshot transactions update the same row, the second gets an update conflict error (3960) -> must retry
```
ALTER DATABASE CURRENT SET ALLOW_SNAPSHOT_ISOLATION ON;  -- already ON in Azure SQL DB, needed on SQL Server
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;                -- per session
BEGIN TRANSACTION;
    -- several queries, all see the same point in time
COMMIT;
```

## [optimized locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking)
- always ON in Azure SQL DB; optimized locking + RCSI reduce the number of locks writers hold
- **transaction ID (TID) locking**: instead of holding a lock on every modified row until commit, the transaction holds one lock on its TID, other rows need to wait to modify the same row -> far less lock memory, lock escalation (row locks -> table lock) rarely happens
- **lock after qualification (LAQ)**: an `UPDATE ... WHERE` checks the predicate on the latest committed version without acquiring lock, then locks only rows that actually qualify and release as the row update is complete -> fewer blocked updates. needs RCSI

## choose isolation level

| situation | level | why |
| --- | --- | --- |
| normal OLTP in Azure SQL | default RCSI + optimized locking | readers don't block, little locking |
| multi-query report needing one consistent point in time | SNAPSHOT | transaction-level consistency without blocking writers |
| phantoms cause real bugs (double-booking a seat) | SERIALIZABLE, only in that transaction | range locks stop new rows; but more blocking + deadlocks |
| approximate counts on a busy system | READ UNCOMMITTED | rarely justified; can read rows twice or miss rows |

- whatever the level: keep transactions short, never wait for user input or an external API call while a transaction is open

# Module 4
## [execution plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans)
- execution plan = the steps the optimizer chose to run a query (which index, which join type, in which order). reading it tells you WHY one query is slow

| plan | how | shows |
| --- | --- | --- |
| estimated | `SET SHOWPLAN_XML ON` / Display Estimated Execution Plan (in SSMS) | chosen operators + estimated row counts; query is NOT run (safe on prod) |
| actual | `SET STATISTICS XML ON` / Include Actual Execution Plan (in SSMS) | everything above + actual rows, time, memory grant, runtime warnings (query runs) |

- 2 ways to read the same plan, both correct:

| direction | follows | meaning |
| --- | --- | --- |
| left -> right, top -> bottom (lesson) | control flow | the leftmost operator (SELECT) starts and asks its child operators for rows, which ask their children... |
| right -> left | data flow | rows are produced by the rightmost operators (table/index reads) and flow left to the result; arrow thickness = row count |

- for tuning, start at the right (where data is read: scans, seeks, row estimates), then follow the arrows left
- most important check: estimated vs actual rows. estimate 100, actual 10,000 -> statistics are stale/missing -> optimizer picked a plan for the wrong amount of data (wrong join type, too small memory grant -> spill) -> `UPDATE STATISTICS`

## common plan issues

### [operator](https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference) types

| operator types | how it works | fix/ how it's good |
| --- | --- | --- |
| Table / Clustered Index Scan on a big table | reads every row to find a few | index on the filter column (a scan is fine for small tables or when most rows are needed) |
| Index Seek | goes straight to the matching rows | good at finding a few rows from large table  |

### other issues

| sign | meaning | fix |
| --- | --- | --- |
| estimated << actual rows | stale statistics, leading to choose inefficient method like nested loop join instead of hash join  | `UPDATE STATISTICS` or enabling automatic statistics |
| Key Lookup (with nested loops) | nonclustered index found the rows but lacks some selected columns -> one extra lookup per row | add those columns with `INCLUDE` (bigger index, slower writes), with the key still is the nonclustered index not those include |
| thick arrows early in the flow | many rows read then filtered late | filter/ use index earlier |
| green "Missing Index" text in execution plan | optimizer suggestion | right click it -> missing index details -> review suggestion before creating; it doesn't consider other queries or write cost |

> added (not in lesson): what "Missing Index Details" generates. source: [missing index suggestions](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/tune-nonclustered-missing-index-suggestions)

```
-- key lookup operators
CREATE NONCLUSTERED INDEX IX_Orders_CustomerID
ON dbo.Orders (CustomerID)                                  -- key column: used to search (WHERE)
INCLUDE (OrderDate, TotalAmount, ShippingAddress);          -- included: just carried along for SELECT
```

## operator warnings (yellow triangle)

| warning | meaning | fix |
| --- | --- | --- |
| missing statistics | optimizer guessed row counts instead of using actual data distribution | create/update statistics on the columns |
| excessive memory grant | reserved much more memory than used -> other queries wait for memory | update stats, filter earlier |
| no join predicate | Cartesian product (every row x every row) | fix the `ON` clause |
| implicit conversion | column and parameter types differ (`varchar` column, `nvarchar` parameter) -> SQL converts every row -> scan instead of seek | match parameter type to column |
| sort/hash spill to tempdb | memory grant too small, work written to disk | update stats, reduce rows before sorting |

## DMVs
- a plan explains ONE query; dynamic management views tell you WHICH current queries to look at (most CPU, most reads, running now, waiting)
- permission: `VIEW DATABASE STATE` (Azure SQL DB), `VIEW SERVER STATE` (SQL Server)
- `sys.dm_exec_query_stats` only covers plans still in cache -> resets on restart/eviction (Query Store keeps history)

| DMV | use |
| --- | --- |
| `sys.dm_exec_query_stats` | aggregated stats per cached plan -> most expensive queries |
| `sys.dm_exec_sql_text` / `sys.dm_exec_query_plan` | text / plan for a handle (used with CROSS APPLY) |
| `sys.dm_exec_requests` | queries running right now: wait type, blocking session, CPU, reads |
| `sys.dm_db_missing_index_*` | missing index suggestions + estimated benefit |
| `sys.dm_exec_sessions` | connected sessions: host, program, login, open transactions |
| `sys.dm_os_waiting_tasks` | tasks waiting and on which resource |

```
-- Find the most expensive queries
-- top 10 by average CPU (microseconds)
SELECT TOP 10
    qs.total_worker_time / qs.execution_count AS avg_cpu_time,
    qs.execution_count,
    qs.total_logical_reads / qs.execution_count AS avg_logical_reads,
    SUBSTRING(st.text, (qs.statement_start_offset / 2) + 1,
        ((CASE qs.statement_end_offset WHEN -1 THEN DATALENGTH(st.text)
          ELSE qs.statement_end_offset END - qs.statement_start_offset) / 2) + 1) AS query_text
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS st      -- handle -> text
ORDER BY avg_cpu_time DESC;
-- SUBSTRING cuts out the one statement from a batch/procedure (offsets are in bytes, nvarchar = 2 bytes)
-- high avg_logical_reads -> often point to missing index/ inefficient plan from heavy I/O
-- careful to interpret: 1 massive query once a day > thousands moderate queries per hour

-- Check currently executing queries
-- running now
SELECT 
    r.session_id, 
    r.status, 
    r.wait_type, r.wait_time,  -- identify whether a query is waiting on locks or other resources
    r.blocking_session_id, 
    r.cpu_time, r.logical_reads, 
    t.text
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.session_id > 50   -- skip system sessions
ORDER BY r.cpu_time DESC; -- add logical reads to find I/O heavy queries
-- sys.dm_exec_requests = snapshot of every currently running request

-- Discover missing indexes
-- missing indexes, ranked by estimated benefit
-- sys.dm_db_missing_index_details shows the table, equality/ inequality columns, included columns
-- sys.dm_db_missing_index_group_stats provides an improvement measure that estimates the cost reduction
SELECT  mid.statement AS table_name, 
        mid.equality_columns, 
        mid.inequality_columns, 
        mid.included_columns,
        migs.avg_total_user_cost * migs.avg_user_impact * (migs.user_seeks + migs.user_scans) AS improvement_measure
FROM sys.dm_db_missing_index_groups AS mig
INNER JOIN sys.dm_db_missing_index_group_stats AS migs ON migs.group_handle = mig.index_group_handle
INNER JOIN sys.dm_db_missing_index_details AS mid ON mig.index_handle = mid.index_handle
ORDER BY improvement_measure DESC; -- sort all missing index recommendation
```
- missing-index suggestions: put equality columns first, then inequality, include the rest; check for overlap with existing indexes and the write cost before creating
- this is only for query in cache so every new query needs to test query performance and write overhead before adding them to production
- workflow: DMVs find the expensive query -> its plan shows why (scan, stale stats, key lookup, implicit conversion) -> fix -> measure again

## monitor active sessions and waiting tasks
- `sys.dm_exec_sessions` -> every authenticated session: sign-in time, host name, program name, cumulative CPU + reads
- `sys.dm_os_waiting_tasks` -> which tasks are waiting right now, and on what resource
- combine them -> "who is connected, and what are they stuck on?" -> essential for blocking + resource contention (module 6)

| DMV | answers |
| --- | --- |
| `sys.dm_exec_sessions` | authenticated session: who is connected, from where, with which app, how much CPU/reads so far |
| `sys.dm_os_waiting_tasks` | which task is waiting, wait type, how long, blocked by which session |

> extra: example queries. source: [sys.dm_exec_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-exec-sessions-transact-sql), [sys.dm_os_waiting_tasks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-waiting-tasks-transact-sql)
```
-- user sessions, heaviest first
SELECT session_id, login_name, host_name, program_name, login_time, status, cpu_time, logical_reads
FROM sys.dm_exec_sessions
WHERE is_user_process = 1
ORDER BY cpu_time DESC;

-- what those sessions are waiting on
SELECT wt.session_id, s.login_name, s.program_name,
       wt.wait_type, wt.wait_duration_ms, wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
JOIN sys.dm_exec_sessions AS s ON wt.session_id = s.session_id
WHERE s.is_user_process = 1
ORDER BY wt.wait_duration_ms DESC;
```
- `is_user_process = 1` -> skip SQL's own background sessions
- `wait_type` starting with `LCK_` = waiting for a lock (blocking); `PAGEIOLATCH_` = waiting for disk reads
- `blocking_session_id` -> which session holds what this task needs

# Module 5
## [Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
- the plan cache only knows "now". Query Store is a flight recorder inside the database: it keeps queries, their plans and runtime stats over time -> you can answer "what changed since yesterday?"
- main use: plan regressions (a deploy, a stats update or a compat level change gives a query a worse plan)
- ON by default in Azure SQL DB; survives restarts because it's stored in the database via asynchronously writing from production (minimize overhead).
  - can configure the retention period, maximum storage size, and capture mode using `ALTER DATABASE SET QUERY_STORE` options.

| store | keeps |
| --- | --- |
| plan store | every execution plan a query has had |
| runtime stats store | CPU, duration, reads, rows per plan per time interval |
| wait stats store | what each query waited on (CPU, lock, IO, memory) |

## SSMS Query Store views

| view | use |
| --- | --- |
| video: Regressed Queries | queries slower than before -> compare old and new plan |
| Top Resource Consuming Queries | daily tuning starting point |
| Queries With High Variation | fluctuation detect: same query sometimes fast, sometimes slow -> parameter sensitivity / data skew |
| text and images: Queries With Forced Plans | see and manage currently forced plans |
| Query Wait Statistics | waits by category -> which queries wait on locks vs IO vs CPU |


```
-- top 10 by avg duration in the last hour (microseconds)
SELECT TOP 10 qt.query_sql_text, q.query_id, p.plan_id,
       ROUND(CONVERT(FLOAT, SUM(rs.avg_duration * rs.count_executions))
             / NULLIF(SUM(rs.count_executions), 0), 2) AS avg_duration,
       SUM(rs.count_executions) AS total_executions
FROM sys.query_store_query_text AS qt                                        -- query text
INNER JOIN sys.query_store_query AS q ON qt.query_text_id = q.query_text_id  -- query metadata 
INNER JOIN sys.query_store_plan AS p ON q.query_id = p.query_id              -- execution plan
INNER JOIN sys.query_store_runtime_stats AS rs ON p.plan_id = rs.plan_id     -- runtime stat
WHERE rs.last_execution_time > DATEADD(HOUR, -1, GETUTCDATE())
GROUP BY qt.query_sql_text, q.query_id, p.plan_id
ORDER BY avg_duration DESC;
-- chain: query text -> query -> plan -> runtime stats; avg weighted by executions
```

## force a plan / Query Store hints
### force plan
- tell SQL optimizer to always use a known good plan for a query -> fast rollback of a regression while you find the real cause (stats, index, code) [useful during deployment]

```
EXEC sp_query_store_force_plan @query_id = 42, @plan_id = 17;        
EXEC sp_query_store_unforce_plan @query_id = 42, @plan_id = 17;      
```

### Query Store hints
- attach a query hint (`MAXDOP`, `RECOMPILE`, memory grant limits) to a query by its id -> change behavior without changing app code (useful for third-party apps)

```
EXEC sp_query_store_set_hints @query_id = 42, @query_hints = N'OPTION (MAXDOP 1)';    -- limit a query to a single thread
EXEC sp_query_store_set_hints @query_id = 42, @query_hints = N'OPTION (RECOMPILE)';   -- recompile plan per execution, for parameter sensitivity
EXEC sp_query_store_set_hints @query_id = 42, @query_hints = N'OPTION (MAXDOP 1, MAX_GRANT_PERCENT = 10)';  -- combine multiple hints in a single call
EXEC sp_query_store_clear_hints @query_id = 42;                                       -- remove a hint
```

### Analyze wait statistics per query

```
ALTER DATABASE CURRENT 
SET QUERY_STORE (WAIT_STATS_CAPTURE_MODE = ON);  -- per-query waits, not just at the server level
```

### what to use

| problem | tool |
| --- | --- |
| query got a worse plan after a change | force the previous plan |
| query is slow for some parameter values only | `RECOMPILE` hint (or PSP optimization at compat 160) |
| query uses too many cores / too much memory | hint `MAXDOP` / `MAX_GRANT_PERCENT` |
| can't change the app's SQL | Query Store hints |

## [Query Performance Insight](https://learn.microsoft.com/en-us/azure/azure-sql/database/query-performance-insight-use) (QPI)
- Azure portal view built on Query Store for people who don't want to write DMV queries:
  - database -> Intelligent Performance -> Query Performance Insight
- default: top 5 queries by CPU;
  - Custom tab:
    - metric (CPU, duration, execution count)
    - period (24 h, week, month)
    - 5/10/20 queries
    - aggregation (sum/max/min/avg)
- click a query -> CPU, duration and execution count charts (3 charts) + query text
- shows Database Advisor recommendations (create index, parameterize) as annotations -> apply from the portal
- limits: needs Query Store running; only shows top 5-20 queries

## best practices
- capture mode = `AUTO` (ignores tiny one-off queries), size-based cleanup = `AUTO` (remove old data)
  - filter out infrequent queries and queries with negligible resource consumption
- check Regressed Queries after deployments, statistics updates, index changes, compat level upgrades
- forced plans are a temporary fix -> they can break later if the schema changes; for permanent, fix the root cause through index tuning, statistics updates, or query rewrites
- most common Query Store problem: it runs out of space and silently switches to READ_ONLY -> stops collecting, nobody notices
  - check `sys.database_query_store_options`
    ```
    SELECT actual_state_desc, desired_state_desc, current_storage_size_mb, max_storage_size_mb, readonly_reason
    FROM sys.database_query_store_options;    -- actual READ_ONLY while desired READ_WRITE = problem
    ```
  - `actual_state_desc` shows `READ_ONLY` while `desired_state_desc` shows `READ_WRITE`, Query Store switched itself. The `readonly_reason` column tells you why. To restore normal operation, increase the maximum storage size or clear old data:
    ```
    ALTER DATABASE CURRENT SET QUERY_STORE (MAX_STORAGE_SIZE_MB = 1024);
    ALTER DATABASE CURRENT SET QUERY_STORE CLEAR;   -- or remove all collected data
    ```

# Module 6
## blocking
- normal and short-lived: one session holds a lock, another needs a conflicting lock on the same resource (row, page, table) -> waits until the first commits or rolls back
- problem when it's long: one long transaction can make dozens of sessions wait -> app timeouts that look like "the database is down"
- with Read Committed Snapshot Isolation -RCSI (Azure SQL default) readers don't block writers, so remaining blocking is mostly writer vs writer, or sessions using higher isolation
- **head blocker** = session at the top of the chain: it blocks others but isn't blocked itself (`blocking_session_id = 0`) -> fixing it releases the whole chain

```mermaid
flowchart LR
    S52[session 52: open transaction, blocking_session_id = 0] -->|blocks| S55[session 55 waits]
    S52 -->|blocks| S60[session 60 waits]
    S55 -->|blocks| S61[session 61 waits]
```
- fix session 52 -> 55, 60, 61 all continue

```
-- who is blocked and by whom
SELECT r.session_id, r.blocking_session_id, r.wait_type, r.wait_time, r.wait_resource, t.text, r.status
FROM sys.dm_exec_requests AS r                            
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.blocking_session_id <> 0
ORDER BY r.wait_time DESC;
-- e.g. 55 blocked by 52, 60 blocked by 52 -> 52 is the head blocker
-- 52 may be idle ("sleeping" with an open transaction) so it's not in dm_exec_requests -> look in sys.dm_exec_sessions (open_transaction_count)
```

| cause of the head blocker | details | fix | Azure SQL DB handles by default |
| --- | --- | --- | --- |
| long-running query | one hold lock for a while and others wait for it | optimize query: adding index/rewriting to touch fewer rows (batch process) | yes: RCSI doesn't block read query |
| sleeping session with uncommitted transaction | client timed out/cancelled -> no rollback sent  | `SET XACT_ABORT ON` so errors/timeouts roll back the transaction | no: RCSI and ADR can't handle exclusive write lock | 
| app didn't fetch all result rows | rows that aren't fetched yet are locked | fetch to completion | no: RCSI and ADR can't handle exclusive write lock | 
| session rolling back after KILL / deadlock | sessions continue to hold lock during rolling back too | wait; avoid huge batches at peak (ADR makes rollback fast) | yes: ADR prepare for the case |
| orphaned connection | server doesn't detect disconnection immediately after client crashs or workstation restarts  | `KILL <session_id>;` | no: RCSI and ADR can't handle exclusive write lock | 

- resolve active blocking:
  - find head blocker
  - evaluate 1. what is it doing? 2. will it finish soon? by itself or need external help?
  - if it's orphaned/idle -> `KILL`
  - review execution plan: fix the cause (plan, indexes, app transaction handling)
- prevent: short transactions, commit quickly, `XACT_ABORT ON` in app code, no user interaction or API calls inside a transaction
- Accelerated Database Recovery (ADR) undo changes almost instantaneously regardless of transaction size  

## [deadlocks](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide)
- blocking resolves itself when the holder finishes; a deadlock never does: A holds row 1 and wants row 2, B holds row 2 and wants row 1 -> both wait forever

```mermaid
flowchart LR
    A[transaction A] -->|holds| R1[row 1]
    B[transaction B] -->|holds| R2[row 2]
    A -.wants.-> R2
    B -.wants.-> R1
```

- the deadlock monitor checks every 5 s (more often, down to 100 ms, when deadlocks are frequent)
- picks a victim (the cheapest to roll back, or lower `DEADLOCK_PRIORITY`)
- rolls it back
- send error **1205** to that client; the other transaction continues

## capture deadlocks (Extended Events)
- to fix a deadlock you need the deadlock graph: which statements, which locks, in which order

| platform | how |
| --- | --- |
| SQL Server / Managed Instance | built-in `system_health` session already captures deadlock reports -> query the report from its ring buffer using `sys.dm_xe_session_targets` and `sys.dm_xe_sessions` |
| Azure SQL Database | create a database-scoped event session for `sqlserver.database_xml_deadlock_report` -> query it using the database-scoped DMVs `sys.dm_xe_database_sessions` and `sys.dm_xe_database_session_targets` |

```
CREATE EVENT SESSION [deadlocks] ON DATABASE
ADD EVENT sqlserver.database_xml_deadlock_report
ADD TARGET package0.ring_buffer                  -- in memory; event_file to keep longer
WITH (STARTUP_STATE = ON, MAX_MEMORY = 4 MB);
GO
ALTER EVENT SESSION [deadlocks] ON DATABASE STATE = START;
GO

-- Query deadlock events from the ring buffer
DECLARE @tracename sysname = N'deadlocks';

-- read the ring buffer: one row per deadlock with its XML graph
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
- reading the graph:
  - **victim-list**: which transaction was killed
  - **process-list**: each session's statement, isolation level, lock mode it wanted
  - **resource-list**: the locked resource -objects/keys, who owns and who waits
- Azure portal can also alert on deadlock count

## prevent + handle deadlocks

| technique | prevent/ handle | why it helps |
| --- | --- | --- |
| access objects in the same order everywhere (e.g. always Orders then OrderLines) | prevent | a cycle can't form if everyone locks in the same order; procedures make it easy to standardize |
| short transactions | prevent | locks held for less time -> less chance of overlap |
| RCSI + optimized locking(Azure SQL DB) | prevent | readers take no shared locks; writers hold fewer locks |
| indexes that narrow scans | prevent | a scan locks many rows it doesn't need at the time |
| Query Store plan forcing | prevent | if a new plan (e.g. scan instead of seek) started the deadlocks, then forcing previous plan reduce deadlock |
| retry on 1205 in the app | handle | deadlocks can't be fully prevented -> victim retries after a short random delay |

```
DECLARE @retry int = 0;
WHILE @retry < 3
BEGIN
    BEGIN TRY
        BEGIN TRANSACTION;
        -- data modifications
        COMMIT TRANSACTION;
        BREAK;                                  -- success, leave the loop
    END TRY
    BEGIN CATCH
        IF XACT_STATE() <> 0 ROLLBACK TRANSACTION;
        IF ERROR_NUMBER() = 1205 AND @retry < 2 -- deadlock victim -> try again
        BEGIN
            SET @retry += 1;
            WAITFOR DELAY '00:00:01';           -- better: random 1-3 s so both don't retry together
        END
        ELSE THROW;                             -- other errors, or out of retries
    END CATCH
END;
```

## note
- `ALLOW_SNAPSHOT_ISOLATION` is already ON in Azure SQL DB (lesson says you must enable it -> true for SQL Server)
- lesson's oversell example doesn't really show isolation behavior (both SELECTs run before both UPDATEs; under REPEATABLE READ it would deadlock) -> fix with a conditional `UPDATE` or `UPDLOCK, HOLDLOCK`
- plan reading direction: lesson's left -> right = control flow, right -> left = data flow; both are valid
- lesson's blocking query filters `blocking_session_id <> 0`, so the head blocker itself isn't in the result -> look for ids that appear as blockers but aren't blocked
- lesson's retry block had no loop ("retry logic here") -> wrote a WHILE version
- Query Store and `dm_exec_query_stats` times are in microseconds

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/optimize-database-performance/07-exercise-optimize-query-performance)

# Summary
- config: vCore vs DTU; GP / BC / Hyperscale by latency, size, availability; provisioned vs serverless; MAXDOP, automatic tuning, compat level
- isolation: consistency vs concurrency; RCSI + optimized locking by default in Azure SQL DB; SNAPSHOT for consistent reports; SERIALIZABLE only when needed
- plans + DMVs: DMVs find the query, plan explains it (scans, estimate errors, key lookups, implicit conversions)
- Query Store: history, regressions, force plans, hints without code change; QPI in portal; watch for READ_ONLY
- blocking: find head blocker, `XACT_ABORT ON`, short transactions; deadlocks: Extended Events graph, same access order, retry 1205
- links
  - [vCore purchasing model](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-sql-database-vcore)
  - [locking and row versioning guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)
  - [execution plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans)
  - [Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
  - [Query Performance Insight](https://learn.microsoft.com/en-us/azure/azure-sql/database/query-performance-insight-use)
  - [resolve blocking in Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/understand-resolve-blocking)
  - [deadlocks guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide)
