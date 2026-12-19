# Module 1
## intro
- scenario: one `Orders` table shared by many companies, with customer phone numbers
- goal: each person sees only what they need, and every access leaves a trace

| question | feature |
| --- | --- |
| can I read the table? | permissions |
| which rows are mine? | Row-Level Security |
| how much of the phone can I see? | Dynamic Data Masking |
| who can read the raw value / key? | encryption |
| how does the app sign in without a password? | Entra ID + managed identity |
| who did what? | auditing |

```mermaid
flowchart LR
    U[user / app] -->|Entra ID, managed identity| P{permissions}
    P -->|allowed| R[RLS: my rows only]
    R --> M[masking: hide part of a column]
    M --> D[(data, encrypted)]
    D -.-> A[audit log]
```
- defense in depth: each layer stops a different threat -> one mistake doesn't expose everything

## what I'll learn
- [ ] encryption: Always Encrypted + column-level encryption
- [ ] Dynamic Data Masking
- [ ] Row-Level Security
- [ ] object-level permissions with roles and schemas
- [ ] passwordless access with Microsoft Entra ID + Managed Identity
- [ ] auditing
- [ ] secure AI model endpoints
- [ ] secure GraphQL, REST, MCP endpoints

# Module 2
## why several kinds of encryption?
- data can be stolen in different places: the database files / backups on disk, the network between app and server, or by someone querying the server (incl. admins)
- each encryption feature protects a different place -> pick by the threat, not by "more encryption is better"
- TLS (`Encrypt=True` in the connection string) protects data in transit; the 3 features below are about the data in the database

## encryption layers

| layer | protects against | where data is decrypted | key held by | app change? |
| --- | --- | --- | --- | --- |
| [TDE](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) | stolen data files, log files, backups | automatically by the engine when pages are read into memory | SQL Server: certificate in `master`; Azure SQL: service-managed key by default, or your own key in Key Vault (BYOK) | no |
| [column-level encryption](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/encrypt-a-column-of-data) | users who can read the table but don't have the key | in the engine, when T-SQL calls `DECRYPTBYKEY` | inside the database (master key -> certificate -> symmetric key); you control who can open it | yes, queries call encrypt/decrypt functions |
| [Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine) | everyone on the server side, incl. DBAs and cloud operators | only in the client driver | outside SQL (Azure Key Vault, Windows cert store, HSM) | driver + connection setting |

- TDE is "transparent": anyone who can `SELECT` still sees plaintext -> it does NOT protect from users with valid permissions, only from someone who walks away with a file or backup
- TDE is on by default in Azure SQL Database and Fabric -> in those platforms your real decision is how to protect specific columns
- common combination: TDE as baseline for everything + Always Encrypted for a few highly sensitive columns (SSN, salary, card number)

| risk | pick | why |
| --- | --- | --- |
| someone steals a backup / disk | TDE | files are encrypted at rest; normal queries unaffected |
| a stored procedure must decrypt one column for some users | column-level encryption | decryption happens in T-SQL, controlled by key permissions |
| even the DBA must not read salaries | Always Encrypted | the server never has the key, so the DBA sees only ciphertext |
| need range search (`Salary > 50000`) on encrypted data | Always Encrypted with secure enclaves | normal Always Encrypted only supports equality (deterministic) |

## Always Encrypted
- idea: the client driver encrypts values before sending them and decrypts results after receiving them -> the engine stores and compares ciphertext only
- that's why the DBA can't read the data: the keys never reach the server
- **key hierarchy** (2 keys)
  - column encryption key (CEK): the key that actually encrypts the column data. stored in the database, but only in encrypted form
  - column master key (CMK): protects (encrypts) the CEK. stored outside SQL (Azure Key Vault, Windows Certificate Store, HSM). the database only stores metadata = where the CMK lives
- how a read works: SQL returns ciphertext + the encrypted CEK -> driver asks Key Vault to unwrap the CEK with the CMK -> driver decrypts the values -> app sees plaintext
- so access control = who can use the CMK in Key Vault (e.g. the app's identity), separated from who administers SQL

```mermaid
sequenceDiagram
    participant App as app + driver
    participant SQL as SQL database
    participant KV as Key Vault (CMK)
    App->>SQL: query
    SQL-->>App: ciphertext + encrypted CEK
    App->>KV: unwrap CEK with CMK
    KV-->>App: CEK
    Note over App: decrypt -> app sees 50000
    Note over SQL: never has the key
```

```
-- CMK = metadata pointing to the key store (the key itself stays in Key Vault)
CREATE COLUMN MASTER KEY MyCMK
WITH (
    KEY_STORE_PROVIDER_NAME = 'AZURE_KEY_VAULT',
    KEY_PATH = 'https://mykeyvault.vault.azure.net/keys/MyCMK/abc123'
);

-- CEK stored encrypted by the CMK (encrypted value is generated by SSMS / PowerShell, not typed by hand)
CREATE COLUMN ENCRYPTION KEY MyCEK
WITH VALUES (
    COLUMN_MASTER_KEY = MyCMK,
    ALGORITHM = 'RSA_OAEP',
    ENCRYPTED_VALUE = 0x01700000016C006F00...
);

CREATE TABLE Employees (
    EmployeeID int PRIMARY KEY,
    SSN char(11) COLLATE Latin1_General_BIN2       -- deterministic encryption on strings requires a BIN2 collation
        ENCRYPTED WITH (
            ENCRYPTION_TYPE = DETERMINISTIC,
            ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256',
            COLUMN_ENCRYPTION_KEY = MyCEK),
    Salary money
        ENCRYPTED WITH (
            ENCRYPTION_TYPE = RANDOMIZED,
            ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256',
            COLUMN_ENCRYPTION_KEY = MyCEK)
);
```

### deterministic vs randomized
- the encryption type decides what SQL can still do with the ciphertext

| type | encrypt 50000 twice gives | SQL can do | weakness | choose when |
| --- | --- | --- | --- | --- |
| deterministic | same ciphertext | `=`, joins, `GROUP BY`, `DISTINCT`, index lookups | repeated values show patterns (e.g. few distinct values like gender can be guessed) | you look rows up by the value: `WHERE SSN = @ssn` |
| randomized | different ciphertext each time | nothing (no compare, no index) | none of the above | you only read the value after finding the row another way (salary by EmployeeID) |

- neither type supports `>`, `<`, `BETWEEN`, `LIKE` -> those need Always Encrypted with **secure enclaves** (computations happen inside a protected memory area on the server)
- client requirements:
  - compatible driver (ADO.NET / Microsoft.Data.SqlClient, JDBC, ODBC)
  - connection string `Column Encryption Setting=Enabled`
  - queries must use parameters (`@ssn`), not literals -> the driver can only encrypt parameter values; the parameter type must match the column type exactly

## column-level encryption (T-SQL)
- the engine does the encryption, so DBAs with access to the key CAN decrypt -> weaker than Always Encrypted, but flexible and no driver change
- key hierarchy inside the database: database master key -> certificate -> symmetric key
- who can decrypt = who has permission to open the symmetric key / use the certificate
- the encrypted value is binary -> the column must be `varbinary`; you `CONVERT` back after decrypting
- pattern: open key -> `ENCRYPTBYKEY` / `DECRYPTBYKEY` -> close key. if the key isn't open, `DECRYPTBYKEY` returns NULL (no error) -> common "why is it NULL?" trap
```
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'StrongPassword123!';
CREATE CERTIFICATE SensitiveDataCert WITH SUBJECT = 'Certificate for sensitive data encryption';
CREATE SYMMETRIC KEY SensitiveDataKey
WITH ALGORITHM = AES_256
ENCRYPTION BY CERTIFICATE SensitiveDataCert;

-- encrypt
OPEN SYMMETRIC KEY SensitiveDataKey DECRYPTION BY CERTIFICATE SensitiveDataCert;
INSERT INTO CustomerData (CustomerID, CreditCardNumber)          -- CreditCardNumber is varbinary
VALUES (1, ENCRYPTBYKEY(KEY_GUID('SensitiveDataKey'), '4111-1111-1111-1111'));
CLOSE SYMMETRIC KEY SensitiveDataKey;

-- decrypt (key must be open again)
OPEN SYMMETRIC KEY SensitiveDataKey DECRYPTION BY CERTIFICATE SensitiveDataCert;
SELECT CustomerID, CONVERT(varchar(20), DECRYPTBYKEY(CreditCardNumber)) AS CardNumber
FROM CustomerData;
CLOSE SYMMETRIC KEY SensitiveDataKey;
```

# Module 3
## [Dynamic Data Masking](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking) (DDM)
- problem: the support agent needs the row (to confirm "the phone ending in 5678") but shouldn't see the whole phone number
- DDM changes only what is DISPLAYED in query results for users without `UNMASK`. the stored value is unchanged, no app change
- example: stored `0812345678` -> agent sees `XXX-XXX-5678`, supervisor with `UNMASK` sees `0812345678`
- it's a convenience/privacy feature, NOT a security boundary:
  - filters still work on the real value -> `WHERE Salary > 100000` returns exactly who earns over 100000 even if every displayed salary is 0
  - users who can run ad-hoc queries can guess values this way -> use it with permissions/RLS, never instead of encryption
  - `db_owner` / `CONTROL` always see real data

| function | output | note |
| --- | --- | --- |
| `default()` | strings `XXXX`, numbers `0`, dates `1900-01-01` | full mask by data type |
| `email()` | `jXXX@XXXX.com` | first letter + constant suffix |
| `random(start, end)` | random number in the range | numeric only, different on each query |
| `partial(prefix, "padding", suffix)` | e.g. `partial(0,"XXX-XXX-",4)` -> `XXX-XXX-5678` | keep first/last n characters |

```
CREATE TABLE Customers (
    CustomerID int PRIMARY KEY,
    Email varchar(100) MASKED WITH (FUNCTION = 'email()'),
    Phone varchar(20) MASKED WITH (FUNCTION = 'partial(0, "XXX-XXX-", 4)'),
    CreditCardNumber varchar(19) MASKED WITH (FUNCTION = 'partial(0, "XXXX-XXXX-XXXX-", 4)'),
    Income decimal(18,2) MASKED WITH (FUNCTION = 'random(10000, 100000)'),
    SSN char(11) MASKED WITH (FUNCTION = 'default()')
);

-- add / remove a mask on an existing column
ALTER TABLE Customers ALTER COLUMN DateOfBirth ADD MASKED WITH (FUNCTION = 'default()');
ALTER TABLE Customers ALTER COLUMN DateOfBirth DROP MASKED;
```

## UNMASK permission
- by default everyone without `UNMASK` sees masked values
- `UNMASK` only changes the display -> the user still needs `SELECT` to read the table at all
- granularity: database-wide always; schema / table / column level from SQL Server 2022 and in Azure SQL Database
- `ALTER ANY MASK` lets someone add or drop masks -> effectively lets them unmask data, so keep it tight
```
GRANT UNMASK TO DataAnalyst;                              -- whole database
GRANT UNMASK ON SCHEMA::Sales TO SalesManager;            -- one schema
GRANT UNMASK ON Customers TO CustomerService;             -- one table
GRANT UNMASK ON Customers(Phone) TO CallbackSupervisors;  -- one column

-- role-based pattern: same SELECT, only one role can unmask
CREATE ROLE MaskedDataViewers;
GRANT SELECT ON Customers TO MaskedDataViewers;
CREATE ROLE UnmaskedDataViewers;
GRANT SELECT ON Customers TO UnmaskedDataViewers;
GRANT UNMASK ON Customers TO UnmaskedDataViewers;
ALTER ROLE MaskedDataViewers ADD MEMBER SupportStaff;
ALTER ROLE UnmaskedDataViewers ADD MEMBER ComplianceOfficer;
```

| scenario | DDM enough? | reason |
| --- | --- | --- |
| support agent confirms last 4 digits of a phone | yes | only display matters, agent has no ad-hoc query tool |
| dev/test team needs realistic-looking data | yes (with care) | they see structure, not values; better: copy masked/anonymized data |
| analyst with SSMS must not learn salaries | no | can infer values with `WHERE`; use encryption or deny the column |
| DBA must not see card numbers | no | db_owner sees unmasked data; use Always Encrypted |

# Module 4
## [Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security) (RLS)
- problem: company 42 and company 51 share `dbo.Orders`. without RLS every query in the app must remember `WHERE TenantID = @me` -> one forgotten WHERE = data leak
- RLS moves that rule into the database: the same `SELECT OrderID FROM dbo.Orders` returns different rows depending on who runs it
- applies automatically to every access path: ad-hoc queries, views, procedures, ORMs
- typical uses: multi-tenant SaaS, sales reps see their own customers, managers see their team

| component | what it is |
| --- | --- |
| security predicate | inline table-valued function `WITH SCHEMABINDING`. called for each row: if it returns a row, the row is allowed; if it returns no row, the row is denied (it does not return true/false) |
| [security policy](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-security-policy-transact-sql) | attaches the predicate function to one or more tables, can be switched on/off |

### filter vs block predicates
- **filter**: silently removes rows the user may not see from `SELECT`, `UPDATE`, `DELETE`. no error -> the row simply "doesn't exist" for that user
- **block**: raises an error when a write would break the rule
  - `AFTER INSERT` / `AFTER UPDATE`: check the NEW row values -> stops inserting a row for another tenant or moving your row to another tenant
  - `BEFORE UPDATE` / `BEFORE DELETE`: check the CURRENT row -> mostly redundant if a filter exists (filtered rows can't be updated/deleted anyway)
- why a block is needed: with only a filter, agent 42 can run `UPDATE Orders SET TenantID = 51 WHERE OrderID = 101` -> it succeeds and order 101 disappears from their own view (and lands in company 51's data)

```mermaid
flowchart LR
    A[101 company 42] --> P{belongs to my company?}
    B[102 company 51] --> P
    C[103 company 42] --> P
    P -->|yes| S[returned: 101, 103]
    P -->|no| H[hidden: 102]
    W[UPDATE 101 SET TenantID = 51] --> K{new row still mine?}
    K -->|no| X[block predicate: error]
```

| company 42 agent tries to | rule that applies | result |
| --- | --- | --- |
| read all orders | filter | only 101 and 103 returned |
| update order 102 (company 51) | filter | 0 rows affected, no error |
| move order 101 to company 51 | block AFTER UPDATE | error |
| insert an order for company 51 | block AFTER INSERT | error |

### identifying the user
- per-user database logins -> use `USER_NAME()` / `DATABASE_PRINCIPAL_ID()` / `IS_MEMBER()` in the predicate
- apps with one shared login (most web apps) -> the app sets the tenant on each connection with `sp_set_session_context`, the predicate reads `SESSION_CONTEXT()`
  - only the trusted app code may set it, from a verified token, never from a value the end user sent
  - use `@read_only = 1` so later code on the same connection can't change it
- GO = "send everything above to the server now" (some statements must be alone in a batch)
```
CREATE SCHEMA Security;
GO
-- shared-login app: tenant comes from session context
CREATE FUNCTION Security.fn_TenantAccessPredicate(@TenantID int)
RETURNS TABLE
WITH SCHEMABINDING
AS
RETURN SELECT 1 AS fn_TenantAccessPredicate_Result
    WHERE @TenantID = CAST(SESSION_CONTEXT(N'TenantID') AS int);
GO
-- app runs this right after opening the connection
EXEC sp_set_session_context @key = N'TenantID', @value = 42, @read_only = 1;

-- per-user logins: own rows, or everything for the manager role
CREATE FUNCTION Security.fn_SalesRepPredicate(@SalesRepID int)
RETURNS TABLE
WITH SCHEMABINDING
AS
RETURN SELECT 1 AS fn_SalesRepPredicate_Result
    WHERE @SalesRepID = DATABASE_PRINCIPAL_ID()      -- only works if SalesRepID stores database user ids
       OR IS_MEMBER('SalesManagers') = 1;
GO

-- Once you've defined your predicate functions, create a security policy that applies them to tables:
-- one policy can cover several tables
CREATE SECURITY POLICY TenantSecurityPolicy
ADD FILTER PREDICATE Security.fn_TenantAccessPredicate(TenantID) ON dbo.Orders,
ADD FILTER PREDICATE Security.fn_TenantAccessPredicate(TenantID) ON dbo.OrderDetails
WITH (STATE = ON);

-- filter + block: reps can't create or move rows to another rep
CREATE SECURITY POLICY SalesSecurityPolicy
ADD FILTER PREDICATE Security.fn_SalesRepPredicate(SalesRepID) ON dbo.CustomerAccounts,
ADD BLOCK PREDICATE Security.fn_SalesRepPredicate(SalesRepID) ON dbo.CustomerAccounts AFTER INSERT,
ADD BLOCK PREDICATE Security.fn_SalesRepPredicate(SalesRepID) ON dbo.CustomerAccounts AFTER UPDATE
WITH (STATE = ON);
```

## hierarchical access
- managers should see their own rows + everyone below them -> predicate walks the org chart with a recursive CTE
- cost: the predicate runs for every row checked -> recursion on a big table is slow; alternatives: precomputed access table, `hierarchyid`
```
CREATE FUNCTION Security.fn_HierarchyPredicate(@OwnerID int)
RETURNS TABLE
WITH SCHEMABINDING
AS
RETURN
    WITH EmployeeHierarchy AS (
        SELECT EmployeeID, ManagerID FROM dbo.Employees
        WHERE EmployeeID = DATABASE_PRINCIPAL_ID()
        UNION ALL
        SELECT e.EmployeeID, e.ManagerID
        FROM dbo.Employees e
        INNER JOIN EmployeeHierarchy h ON e.ManagerID = h.EmployeeID
    )
    SELECT 1 AS fn_HierarchyPredicate_Result
    WHERE @OwnerID IN (SELECT EmployeeID FROM EmployeeHierarchy);
```

## manage policies
- `STATE = OFF` disables a policy without dropping it (troubleshooting) -> everyone sees everything while it's off
- `dbo` / admins are not exempt: if the predicate doesn't match them, they see 0 rows too. but anyone with `ALTER ANY SECURITY POLICY` can turn it off -> that permission = full access
```
ALTER SECURITY POLICY TenantSecurityPolicy WITH (STATE = OFF);
ALTER SECURITY POLICY TenantSecurityPolicy ADD FILTER PREDICATE Security.fn_TenantAccessPredicate(TenantID) ON dbo.Shipments;
ALTER SECURITY POLICY TenantSecurityPolicy DROP FILTER PREDICATE ON dbo.Orders;

-- which tables are protected by what
SELECT p.name AS PolicyName, p.is_enabled, o.name AS TableName, pred.predicate_definition
FROM sys.security_policies p
INNER JOIN sys.security_predicates pred ON p.object_id = pred.object_id
INNER JOIN sys.objects o ON pred.target_object_id = o.object_id;
```

# Module 5
## [permission hierarchy](https://learn.microsoft.com/en-us/sql/relational-databases/security/permissions-hierarchy-database-engine)
- permissions exist at levels: server -> database -> schema -> object (table, view, procedure) -> column
- a grant at a higher level flows down: `SELECT` on a schema = `SELECT` on every table in it, including tables created later
- so grant at the highest level that is still correct -> fewer grants to manage, new tables are covered automatically
```
GRANT SELECT ON SCHEMA::Sales TO SalesAnalyst;
GRANT EXECUTE ON SCHEMA::Reports TO ReportingUsers;
```

## GRANT / REVOKE / DENY

| statement | effect | trap |
| --- | --- | --- |
| [`GRANT`](https://learn.microsoft.com/en-us/sql/t-sql/statements/grant-transact-sql) | gives a permission | |
| [`REVOKE`](https://learn.microsoft.com/en-us/sql/t-sql/statements/revoke-transact-sql) | removes a GRANT or DENY that was given directly to that principal | it's an "undo", not a block -> if the user still gets the permission through a role, they still have it |
| [`DENY`](https://learn.microsoft.com/en-us/sql/t-sql/statements/deny-transact-sql) | explicitly blocks; wins over GRANTs from roles | exception: a column-level GRANT overrides a table-level DENY (legacy behavior) |

- "user can still read after REVOKE?" -> check role membership, then check effective permissions with `fn_my_permissions` (run as that user)
- `DENY` doesn't apply to `db_owner` / sysadmin members
```
GRANT SELECT ON dbo.Customers TO CustomerServiceRole;
GRANT INSERT, UPDATE ON dbo.Orders TO OrderProcessingRole;
DENY SELECT ON dbo.EmployeeSalaries TO HRAssistants;        -- blocks even if a role grants it
REVOKE INSERT ON dbo.Customers FROM CustomerServiceRole;    -- removes only this direct grant
```

## role-based access + schema separation
- don't grant to individual users -> grant to [roles](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles) named after job functions, then add users to roles. a person changes job = change membership, not 20 grants
- roles can be nested (a role can be a member of another role)
- [schemas](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/create-a-database-schema) group objects by purpose (Sales, HR, api) -> one grant per role per schema
- fixed roles: `db_datareader` (read all), `db_datawriter` (write all), `db_owner` (everything) -> broad, prefer custom roles for least privilege
```
CREATE ROLE DataReaders;
CREATE ROLE DataWriters;
GRANT SELECT ON SCHEMA::dbo TO DataReaders;
GRANT INSERT, UPDATE, DELETE ON SCHEMA::dbo TO DataWriters;
ALTER ROLE DataReaders ADD MEMBER JohnSmith;

CREATE SCHEMA Sales AUTHORIZATION dbo;
CREATE SCHEMA HR AUTHORIZATION dbo;
GRANT SELECT, INSERT, UPDATE ON SCHEMA::Sales TO SalesTeam;
GRANT CONTROL ON SCHEMA::HR TO HRAdministrators;            -- CONTROL = every permission on the schema
```

## passwordless: [Microsoft Entra authentication](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-overview)
- SQL authentication = username + password stored in the database and in the app config -> can leak, must be rotated, no MFA, no central disable when someone leaves
- Entra ID: identities managed centrally, MFA and conditional access, disable once and access to every database stops
- works with Azure SQL Database, Azure SQL Managed Instance, SQL Server 2022+ (Azure Arc), SQL database in Fabric
- a server needs an `Entra admin` set first; then create contained users `FROM EXTERNAL PROVIDER` for users, groups, apps
```
CREATE USER [app-service-identity] FROM EXTERNAL PROVIDER;    -- managed identity (by resource name)
CREATE USER [developer@contoso.com] FROM EXTERNAL PROVIDER;   -- person
CREATE USER [DataAnalystsGroup] FROM EXTERNAL PROVIDER;       -- Entra group -> manage membership in Entra
ALTER ROLE db_datareader ADD MEMBER [developer@contoso.com];
ALTER ROLE db_datawriter ADD MEMBER [app-service-identity];
```

## [managed identity](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- an Entra identity that Azure creates for a resource (App Service, Function, VM, the SQL server itself) -> Azure gets and rotates the tokens, the app never sees a secret
- flow: App Service (managed identity) -> Entra issues a token -> SQL maps it to the database user -> user's roles decide permissions
- best option for Azure-hosted apps: nothing to leak because there's no password anywhere

| type | lifecycle | use when |
| --- | --- | --- |
| system-assigned | created and deleted with one resource | one app, one identity; deleting the app cleans up |
| user-assigned | standalone resource, attach to many | several apps need the same permissions, or the identity must survive redeploying/replacing the app |

```
CREATE USER [MyWebApp] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [MyWebApp];
ALTER ROLE db_datawriter ADD MEMBER [MyWebApp];

-- connection string(no password) to use managed identity authentication
Server=tcp:myserver.database.windows.net,1433;Database=mydb;Authentication=Active Directory Managed Identity;Encrypt=True;
-- user-assigned: also add User Id=<client id of the identity>
```

## secure connection strings
- never put credentials in code or source control -> store them in Azure Key Vault or app settings / environment variables
- use managed identity to eliminate credentials from connection string entirely
- `Encrypt=True;TrustServerCertificate=False` -> encrypted connection AND the server certificate is validated (stops man-in-the-middle)
- network: firewall rules + private endpoints (module 8)
- if a service principal is unavoidable: secret in Key Vault + rotation regularly; certificate auth is stronger than a shared client secret

## view permissions
```
-- what has been granted to a principal
SELECT
    prin.name AS PrincipalName,
    perm.permission_name,
    perm.state_desc AS PermissionState,
    obj.name AS ObjectName
FROM sys.database_permissions perm
INNER JOIN sys.database_principals prin ON perm.grantee_principal_id = prin.principal_id
LEFT JOIN sys.objects obj ON perm.major_id = obj.object_id
WHERE prin.name = 'SalesAnalyst';

-- effective permissions of the CURRENT user on an object (includes roles)
SELECT * FROM fn_my_permissions('Sales.Orders', 'OBJECT');
-- to check another user: EXECUTE AS USER = 'X'; ... ; REVERT;
```
- `sys.database_permissions` shows only direct grants -> `fn_my_permissions` shows what the user really has after roles

# Module 6
## why audit?
- the other features prevent access; auditing records what actually happened -> needed to investigate incidents and to prove compliance (GDPR, HIPAA, PCI DSS, SOX)
- answers: who logged in (or failed), who changed permissions, who read or changed sensitive tables, when, from where
- trade-off: more events = more storage, more overhead, harder to find the important rows -> capture what a regulation or investigation needs
- Azure services: SQL Server, Azure SQL, SQL databases in Microsoft Fabric offer built-in audit capabilities without requiring application changes.

## auditing options

| platform | how | where logs go |
| --- | --- | --- |
| [SQL Server Audit](https://learn.microsoft.com/en-us/sql/relational-databases/security/auditing/sql-server-audit-database-engine) | built on Extended Events, configured in T-SQL | file, Windows Security log, Windows Application log |
| [Azure SQL Database auditing](https://learn.microsoft.com/en-us/azure/azure-sql/database/auditing-overview) | service feature, configured at server or database level | Azure Blob Storage, Log Analytics, Event Hubs |
| SQL database in Fabric | Fabric activity logging + Microsoft Purview | Purview / Fabric admin tools |

- Azure SQL: a server-level policy applies to all databases on the logical server (database policy adds to it, doesn't replace it)

| Azure destination | use for |
| --- | --- |
| Blob Storage | cheap long-term evidence; immutable storage if logs must not be deleted |
| Log Analytics | search with KQL, dashboards, alerts |
| Event Hubs | stream to another SIEM (Splunk, Sentinel, etc.) |

## SQL Server auditing
- 2 objects:
  - **server audit** = WHERE events are written (target + behavior on failure)
  - **audit specification** = WHAT is captured. server audit specification for server-wide events (logins, server permission changes); database audit specification for events inside one database (reads/changes on tables, role changes)
- many specifications can write to one server audit
```
-- 1. server audit -> file
CREATE SERVER AUDIT SecurityAudit
TO FILE (FILEPATH = 'C:\AuditLogs\', MAXSIZE = 100 MB, MAX_ROLLOVER_FILES = 10)
WITH (QUEUE_DELAY = 1000, ON_FAILURE = CONTINUE);

-- 2. enable it (created OFF)
ALTER SERVER AUDIT SecurityAudit WITH (STATE = ON);

-- 3. server-level events
CREATE SERVER AUDIT SPECIFICATION ServerAuditSpec
FOR SERVER AUDIT SecurityAudit
ADD (FAILED_LOGIN_GROUP),
ADD (SUCCESSFUL_LOGIN_GROUP),
ADD (SERVER_PERMISSION_CHANGE_GROUP)
WITH (STATE = ON);

-- 4. database-level events
USE MyDatabase;
GO
CREATE DATABASE AUDIT SPECIFICATION DatabaseAuditSpec --database audit = object?, databaseauditspec = name?
FOR SERVER AUDIT SecurityAudit
ADD (SELECT, INSERT, UPDATE, DELETE ON dbo.SensitiveData BY public),   -- BY public = everyone
ADD (EXECUTE ON SCHEMA::dbo BY public),
ADD (DATABASE_ROLE_MEMBER_CHANGE_GROUP)
WITH (STATE = ON);
```
- `QUEUE_DELAY` = ms events may wait in a buffer before being written. 0 = synchronous (safest, slowest); higher = less overhead but events can be lost in a crash
- `ON_FAILURE` = what happens if the audit can't write:
  - `CONTINUE`: keep working, events lost
  - `SHUTDOWN`: stop the server (strict compliance: no unaudited activity allowed)
  - `FAIL_OPERATION`: fail the audited action, server stays up

## Azure SQL auditing
- configured as a resource setting (portal, ARM/Bicep, PowerShell, CLI, Azure Policy to enforce it on all servers), not with `CREATE SERVER AUDIT`
  - ARM,  Azure Policy offer granular control
  - Azure SQL auditing to Log Analytics powerful query and alerting capabilities using KQL (in elastic stack) -> simplified security monitoring and compliance reporting 
- default action groups capture logins + all completed batches
  ```
  T-SQL
  -- Enable auditing to blob storage (configured in Azure portal)
    ALTER DATABASE AUDIT SPECIFICATION AzureAuditSpec
    ADD (SELECT, INSERT, UPDATE, DELETE ON DATABASE::MyDatabase BY public)
    WITH (STATE = ON);
  ```
```
{
  "properties": {
    "state": "Enabled",
    "storageEndpoint": "https://myauditlogs.blob.core.windows.net",
    "retentionDays": 90,
    "auditActionsAndGroups": [
      "SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP",
      "FAILED_DATABASE_AUTHENTICATION_GROUP",
      "BATCH_COMPLETED_GROUP"
    ]
  }
}
```

## audit action groups

| category | action group | captures |
| --- | --- | --- |
| authentication | `SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP` | successful logins |
| authentication | `FAILED_DATABASE_AUTHENTICATION_GROUP` | failed logins (password guessing) |
| permission changes | `DATABASE_PERMISSION_CHANGE_GROUP` | GRANT / REVOKE / DENY |
| permission changes | `DATABASE_ROLE_MEMBER_CHANGE_GROUP` | adding/removing role members |
| permission changes | `DATABASE_PRINCIPAL_CHANGE_GROUP` | create/alter/drop users |
| data access | `BATCH_COMPLETED_GROUP` | every batch with its text (very high volume) |
| data access | `SELECT`/`INSERT`/`UPDATE`/`DELETE` on objects | targeted reads/changes tracking on sensitive tables |
| schema changes | `SCHEMA_OBJECT_CHANGE_GROUP` | create/alter/drop of tables, views, procs |
| schema changes | `DATABASE_OBJECT_CHANGE_GROUP` | DDL on database objects |

- start focusing on logins, permission changes, sensitive tables rather than capturing everything and widen if needed

| question | what to capture | why |
| --- | --- | --- |
| who changed order 101? | `UPDATE` on dbo.Orders | login events only say who connected, not what they did |
| who gave Bob db_owner? | `DATABASE_ROLE_MEMBER_CHANGE_GROUP` | role membership changes |
| is someone guessing passwords? | failed authentication group + alert | |
| which end user did it, when the app uses one login? | audit + app's own user log | audit shows the app identity; match by time / session context |

- an audit record shows the statement, not always the old and new values -> for row history use temporal tables or CDC

## query audit logs
```
-- SQL Server: read .sqlaudit files
SELECT event_time, action_id, succeeded, session_server_principal_name AS UserName,
       database_name, object_name, statement
FROM fn_get_audit_file('C:\AuditLogs\*.sqlaudit', DEFAULT, DEFAULT)
WHERE event_time > DATEADD(day, -7, GETUTCDATE())
ORDER BY event_time DESC;
```
```
--KQL
// Azure SQL -> Log Analytics (KQL): who ran the most SELECTs in 7 days
AzureDiagnostics
| where Category == "SQLSecurityAuditEvents"
| where TimeGenerated > ago(7d)
| where action_name_s == "SELECT"
| summarize count() by client_ip_s, server_principal_name_s
| order by count_ desc
```

## retention and protection
- keep logs SEPARATE from the audited database and from its admins -> an attacker (or a bad admin) who controls the database shouldn't be able to delete the evidence
- immutable blob storage (WORM) + lifecycle management to move old logs to cool/archive tiers
- retention by regulation (financial records often 7 years/ thai regulation: 5years?) -> set it, and test that you can actually retrieve old logs
- alerts: failed sign-ins, permission changes outside maintenance windows, unusual volume of reads

# Module 7
- Learn unit: [Configure secure access to AI services](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/7-secure-model-endpoints)

```mermaid
flowchart LR
    APP[app] -->|"1. EXECUTE procedure (needs role)"| SQL[Azure SQL]
    SQL -->|"2. managed identity token (needs RBAC role)"| AI[Azure OpenAI / Azure ML]
    SQL -.->|"3. log every call"| LOG[(AIEndpointLog)]
```

## Understand model endpoint security concerns
- model endpoints risks:
  - process sensitive data
  - cost money per call
  - may expose intellectual property (fine-tuned models)
  - example
      - someone gains unauthorised access:
        - data exfiltration through crafted prompts pull data out
        - cost from excessive API calls run up the bill
        - IP theft -> probing a proprietary model's behavior
- protection = authentication + authorization + monitoring
- Azure SQL / Fabric SQL call AI services from stored procedures or functions over HTTP -> authenticate with an API key or **Managed Identity**

## Configure Managed Identity for AI services
- Managed Identity -> no API key stored in the database or app code; Azure manages the credential
- 3 steps:

| step | where | what |
| --- | --- | --- |
| 1 | Azure portal / CLI | enable the system-assigned managed identity on the Azure SQL server |
| 2 | Azure RBAC | give that identity a role on the Azure OpenAI resource |
| 3 | T-SQL | create a database scoped credential that uses Managed Identity |

- step 1: verify the identity exists
```
-- The managed identity is enabled in Azure portal or via Azure CLI
-- Verify the identity exists
SELECT * FROM sys.dm_external_provider_certificate_store;
```
> alternative: check the identity in the portal instead: SQL server -> Security -> Identity. source: [managed identity in Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-azure-ad-user-assigned-managed-identity)

- step 2: assign the role
```
# Get the managed identity principal ID from Azure SQL
$sqlIdentity = (Get-AzSqlServer -ServerName myserver -ResourceGroupName myrg).Identity.PrincipalId

# Assign Cognitive Services User role on the Azure OpenAI resource
New-AzRoleAssignment -ObjectId $sqlIdentity `
    -RoleDefinitionName "Cognitive Services User" `
    -Scope "/subscriptions/{sub-id}/resourceGroups/{rg}/providers/Microsoft.CognitiveServices/accounts/{aoai-name}"
```
> Extra: for calling Azure OpenAI models, the role usually used is **Cognitive Services OpenAI User**, which is narrower than Cognitive Services User. source: [Azure OpenAI RBAC](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/role-based-access-control)

- step 3: [database-scope credential](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-scoped-credential-transact-sql) -> tells SQL to get a token for the Cognitive Services scope 
```
CREATE DATABASE SCOPED CREDENTIAL AzureOpenAICredential
WITH IDENTITY = 'Managed Identity',
SECRET = '{"resourceId": "https://cognitiveservices.azure.com/"}';
```
- `SECRET` here is not a password -> it says which Azure resource to request a token for

## Implement secure endpoint calls
- use external REST endpoint invocation to call AI services with `sp_invoke_external_rest_endpoint`
- the pattern has 3 parts:

| part | why |
| --- | --- |
| external data source | points to the AI endpoint + credential |
| stored procedure | the only way users reach the endpoint |
| role with `EXECUTE` | only chosen users can call it -> cost + sensitive data control |

- part 1: external data source
```
CREATE EXTERNAL DATA SOURCE AzureOpenAI
WITH (
    TYPE = REST,
    LOCATION = 'https://myopenai.openai.azure.com',
    CREDENTIAL = AzureOpenAICredential
);
```
> extra: `sp_invoke_external_rest_endpoint` doesn't use an external data source. It takes the URL and a credential directly, and the procedure below never references `AzureOpenAI`. source: [sp_invoke_external_rest_endpoint](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql)

- part 2: the procedure
```
CREATE PROCEDURE dbo.GetEmbedding
    @InputText nvarchar(max),
    @Embedding nvarchar(max) OUTPUT
AS
BEGIN
    DECLARE @payload nvarchar(max) = JSON_OBJECT('input': @InputText);
    DECLARE @response nvarchar(max);

    EXEC sp_invoke_external_rest_endpoint
        @url = 'https://myopenai.openai.azure.com/openai/deployments/text-embedding/embeddings?api-version=2024-02-01',
        @method = 'POST',
        @payload = @payload,
        @credential = AzureOpenAICredential,
        @response = @response OUTPUT;

    SET @Embedding = JSON_VALUE(@response, '$.data[0].embedding');
END;
```
> extra, 2 fixes. source: [sp_invoke_external_rest_endpoint](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql), [JSON_VALUE](https://learn.microsoft.com/en-us/sql/t-sql/functions/json-value-transact-sql)
> - the credential name must match the URL being called -> name it `[https://myopenai.openai.azure.com]`
> - the API body is wrapped under `$.result`, and the embedding is an array. `JSON_VALUE` only returns scalars, so an array gives NULL (lax mode) or an error (strict mode)
```
-- fixed lines
CREATE DATABASE SCOPED CREDENTIAL [https://myopenai.openai.azure.com]
WITH IDENTITY = 'Managed Identity', SECRET = '{"resourceid": "https://cognitiveservices.azure.com"}';
...
        @credential = [https://myopenai.openai.azure.com],
...
    SET @Embedding = JSON_QUERY(@response, '$.result.data[0].embedding');
```

- part 3: role 
```
-- Create a role for AI feature access
CREATE ROLE AIFeatureUsers;
GRANT EXECUTE ON dbo.GetEmbedding TO AIFeatureUsers;

-- Add specific users to the role
ALTER ROLE AIFeatureUsers ADD MEMBER [app-service-identity];
```
- important: limit which database users can invoke AI endpoints -> calls cost money + can process sensitive data

## Secure Azure Machine Learning endpoints
- same pattern as Azure OpenAI: Managed Identity access + credential

| endpoint type | how it's secured |
| --- | --- |
| real-time inference | credential + external data source (code below) |
| batch inference | data goes to storage to trigger a pipeline to run -> secure that storage with Managed Identity |

```
CREATE DATABASE SCOPED CREDENTIAL AMLCredential
WITH IDENTITY = 'Managed Identity',
SECRET = '{"resourceId": "https://ml.azure.com/"}';

CREATE EXTERNAL DATA SOURCE AMLEndpoint
WITH (
    TYPE = REST,
    LOCATION = 'https://myworkspace.region.inference.ml.azure.com',
    CREDENTIAL = AMLCredential
);
```

## Implement endpoint monitoring
- monitor usage -> detect anomalies + keep cost under control
- 3 steps: logging table -> procedures write a row per call -> query for heavy callers
- step 1: logging table (lesson code)
```
CREATE TABLE dbo.AIEndpointLog (
    LogID int IDENTITY PRIMARY KEY,
    CallTimestamp datetime2 DEFAULT SYSUTCDATETIME(),
    CallerPrincipal nvarchar(128) DEFAULT ORIGINAL_LOGIN(),
    EndpointName nvarchar(256),
    InputLength int,
    ResponseStatus int,
    DurationMs int
);
```
- `DEFAULT` columns fill themselves: time of the call + who is logged in

- step 2: procedure that logs each call (lesson code)
```
CREATE PROCEDURE dbo.GetEmbeddingWithLogging
    @InputText nvarchar(max),
    @Embedding nvarchar(max) OUTPUT
AS
BEGIN
    DECLARE @StartTime datetime2 = SYSUTCDATETIME();
    DECLARE @response nvarchar(max);
    DECLARE @status int;

    -- Make the AI call
    EXEC sp_invoke_external_rest_endpoint
        @url = 'https://myopenai.openai.azure.com/openai/deployments/text-embedding/embeddings?api-version=2024-02-01',
        @method = 'POST',
        @payload = JSON_OBJECT('input': @InputText),
        @credential = AzureOpenAICredential,
        @response = @response OUTPUT;

    -- Log the call
    INSERT INTO dbo.AIEndpointLog (EndpointName, InputLength, ResponseStatus, DurationMs)
    VALUES ('text-embedding', LEN(@InputText), 200, DATEDIFF(millisecond, @StartTime, SYSUTCDATETIME()));

    SET @Embedding = JSON_VALUE(@response, '$.data[0].embedding');
END;
```
> extra, fixes. source: [EXECUTE](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/execute-transact-sql), [sp_invoke_external_rest_endpoint](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql)
> - `@payload = JSON_OBJECT(...)` doesn't compile -> EXEC parameters must be a value or a variable, not a function call
> - status is hardcoded `200` -> failed calls are logged as successes; read the real code from the response
> - same credential name and `JSON_QUERY` fixes as above
```
-- fixed lines
    DECLARE @payload nvarchar(max) = JSON_OBJECT('input': @InputText);
    EXEC sp_invoke_external_rest_endpoint ..., @payload = @payload, @credential = [https://myopenai.openai.azure.com], ...;
    SET @status = JSON_VALUE(@response, '$.response.status.http.code');
    INSERT INTO dbo.AIEndpointLog (EndpointName, InputLength, ResponseStatus, DurationMs)
    VALUES ('text-embedding', LEN(@InputText), @status, DATEDIFF(millisecond, @StartTime, SYSUTCDATETIME()));
    SET @Embedding = JSON_QUERY(@response, '$.result.data[0].embedding');
```

- step 3: find heavy callers 
```
-- Find users making excessive AI calls
SELECT CallerPrincipal, COUNT(*) AS CallCount, AVG(DurationMs) AS AvgDuration
FROM dbo.AIEndpointLog
WHERE CallTimestamp > DATEADD(hour, -1, SYSUTCDATETIME())
GROUP BY CallerPrincipal
HAVING COUNT(*) > 100
ORDER BY CallCount DESC;
```
- tip: alert on call spikes or calls from unexpected principals -> could mean compromised credentials or an app bug

## [Secure AI features](https://learn.microsoft.com/en-us/fabric/data-science/ai-services/ai-services-overview) in Microsoft Fabric
- Fabric doesn't use database scoped credentials + Managed Identity (Azure SQL) for this -> workspace roles + capacity-based access (at workspace level)

| setting | effect |
| --- | --- |
| workspace role Contributor or higher | can use AI features (AI skills, Copilot) |
| capacity metrics + activity logs | monitor AI usage |
| Fabric data protection features | control which data AI features can access |

# Module 8
- Learn unit: [Secure GraphQL, REST, and MCP endpoints](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/8-secure-graphql-rest-mcp-endpoints)

```mermaid
flowchart LR
    G[GraphQL] --> AUTH[authentication + authorization / event hubs]
    R[REST] --> AUTH
    M[MCP / AI agent] --> AUTH
    AUTH --> NET[network: Private Link / firewall] --> DB[(Azure SQL)]
```

## Understand endpoint types and risks

| endpoint | risk | security focus |
| --- | --- | --- |
| GraphQL | clients build flexible, complex queries -> unintended data, heavy resource use | introspection, entity/field permissions, query limits |
| REST | structured, well-known patterns | authentication, per-endpoint authorization, input validation |
| MCP | AI agents may try operations humans wouldn't; prompt injection | read-only, deny lists, row limits, logging, validation |

## Secure GraphQL endpoints
- GraphQL on Azure SQL / Fabric SQL comes from [Data API builder -DAB](https://learn.microsoft.com/en-us/azure/data-api-builder/overview) or Fabric's GraphQL API
- 3 controls: authentication, authorization, query controls
- control 1: disable introspection (reveal types, fields, relationships) in production + authentication 
```
{
  "runtime": {
    "rest": { "enabled": false },
    "graphql": {
      "enabled": true,
      "path": "/graphql",
      "allow-introspection": false --prevent attackers can't discover your schema structure
    }
  },
  "authentication": {
    "provider": "AzureAD",
    "jwt": {
      "audience": "api://my-graphql-api",
      "issuer": "https://login.microsoftonline.com/{tenant-id}/v2.0"
    }
  }
}
```
> extra: in a real DAB config, `authentication` sits under `runtime.host` (`"runtime": { "host": { "authentication": {...} } }`), not at the top level. source: [DAB configuration reference](https://learn.microsoft.com/en-us/azure/data-api-builder/reference-configuration)

- control 2: entity-level permissions -> which role can do what, and which fields
```
{
  "entities": {
    "Customer": {
      "source": "dbo.Customers",
      "permissions": [
        { "role": "authenticated", "actions": ["read"] },
        { "role": "admin", "actions": ["*"] }
      ]
    },
    "Order": {
      "source": "dbo.Orders",
      "permissions": [
        {
          "role": "authenticated",
          "actions": ["read"],
          "fields": {
            "include": ["OrderID", "OrderDate", "Status"],
            "exclude": ["InternalNotes", "CostPrice"] --sensitive columns
          }
        }
      ]
    }
  }
}
```

| role | Customer | Order |
| --- | --- | --- |
| authenticated | read | read, only OrderID / OrderDate / Status |
| admin | everything | (no rule -> no access) |

- `InternalNotes`, `CostPrice` excluded -> even signed-in users can't read them
- tip: limit query depth/complexity -> stops denial-of-service queries; DAB has built-in protection

## Secure REST endpoints
- DAB or custom REST endpoints need authentication + per-endpoint authorization
- option 1: DAB permissions + database policy 
```
{
  "entities": {
    "Product": {
      "source": "dbo.Products",
      "rest": { "enabled": true, "path": "/products" },
      "permissions": [
        {
          "role": "anonymous",
          "actions": [
            { "action": "read", "policy": { "database": "@item.IsPublic eq true" } }
          ]
        },
        { "role": "inventory-manager", "actions": ["create", "read", "update"] },
        { "role": "admin", "actions": ["*"] }
      ]
    }
  }
}
```

| role | can do | rows |
| --- | --- | --- |
| anonymous | read | only `IsPublic = true` (database policy = row filter) |
| inventory-manager | create, read, update | all |
| admin | everything | all |

- option 2: custom endpoint on a stored procedure -> security check inside the database 
```
CREATE PROCEDURE api.GetCustomerOrders
    @CustomerID int
AS
BEGIN
    -- Verify the caller has access to this customer
    IF NOT EXISTS (
        SELECT 1 FROM dbo.CustomerAccess
        WHERE CustomerID = @CustomerID
        AND UserPrincipal = ORIGINAL_LOGIN()
    )
    BEGIN
        THROW 50401, 'Unauthorized access to customer data', 1;
        RETURN;
    END

    SELECT OrderID, OrderDate, TotalAmount
    FROM dbo.Orders
    WHERE CustomerID = @CustomerID;
END;
```
- no row in `CustomerAccess` for this login + customer -> error, otherwise return the orders
> extra): behind DAB every call uses DAB's own connection, so `ORIGINAL_LOGIN()` is DAB's identity, not the end user. Pass the user's claims with `set-session-context` and check `SESSION_CONTEXT()` instead. source: [DAB row-level security / session context](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/security/row-level-security)

## Secure MCP endpoints
- extra care: AI systems may pass along untrusted user input
- limit what MCP can do:

| control | why |
| --- | --- |
| read-only when writes aren't needed | an agent can't change data |
| explicitly deny tables with credentials/config | never exposed |
| limit result size | stops exfiltration through huge queries |
| log all MCP operations | security monitoring |

- config example
```
{
  "mcpServers": {
    "sqlDatabase": {
      "transport": "stdio",
      "authentication": {
        "type": "azure-identity",
        "scope": "https://database.windows.net/.default"
      },
      "security": {
        "allowedOperations": ["read"],
        "deniedTables": ["dbo.Passwords", "dbo.APIKeys"],
        "maxRowsReturned": 1000
      }
    }
  }
}
```

- prompt injection defense: validate AI-generated queries
```
CREATE PROCEDURE mcp.ExecuteQuery
    @QueryDescription nvarchar(max),
    @GeneratedQuery nvarchar(max) OUTPUT
AS
BEGIN
    -- Validate the generated query doesn't access restricted objects
    IF @GeneratedQuery LIKE '%sys.%' OR @GeneratedQuery LIKE '%INFORMATION_SCHEMA%'
    BEGIN
        THROW 50403, 'Access to system objects not permitted', 1;
        RETURN;
    END

    -- Ensure query is read-only
    IF @GeneratedQuery LIKE '%INSERT%' OR @GeneratedQuery LIKE '%UPDATE%'
       OR @GeneratedQuery LIKE '%DELETE%' OR @GeneratedQuery LIKE '%DROP%'
    BEGIN
        THROW 50403, 'Write operations not permitted', 1;
        RETURN;
    END

    -- Execute the validated query
    EXEC sp_executesql @GeneratedQuery;
END;
```
- important: never trust AI-generated queries -> use **allow lists** of permitted tables/operations, not attempts to block bad patterns
> extra: the example above is itself a block list. It's easy to bypass (for example `EXEC('DEL'+'ETE ...')`), and it blocks harmless queries (a column named `LastUpdated` matches `%UPDATE%`). The safer approach is a login with only `SELECT` on allowed tables. source: lesson's own Important note + [principle of least privilege](https://learn.microsoft.com/en-us/sql/relational-databases/security/securing-sql-server)

## Implement network security
- whatever the endpoint type, protect the network layer -> defense in depth: unauthorized networks can't reach the database even if app security is bypassed
- keep traffic on the Microsoft network with [Private Link](https://learn.microsoft.com/en-us/azure/azure-sql/database/private-endpoint-overview) or service endpoints:

| where | do |
| --- | --- |
| App Service hosting the API | configure virtual network integration |
| Azure SQL Database | use private endpoints |
| Microsoft Fabric | enable managed private endpoints |

- firewall rules
```
-- Azure SQL: Configure firewall rules
-- Deny all public access, allow only specific IPs or virtual networks
EXECUTE sp_set_firewall_rule
    @name = 'AllowAppService',
    @start_ip_address = '10.0.0.1',
    @end_ip_address = '10.0.0.255';
```
> extra: `10.0.0.x` are private addresses. IP firewall rules are for public source IPs. Traffic from a VNet subnet uses VNet rules (service endpoints), and private endpoints give the server a private IP in your VNet. source: [Azure SQL network access](https://learn.microsoft.com/en-us/azure/azure-sql/database/network-access-controls-overview)

## note
- lesson's Azure SQL TDE text mixed in SQL Server: Azure uses a service-managed key by default or a customer-managed key in Key Vault; "certificate in master" is the SQL Server setup
- `DATABASE_PRINCIPAL_ID()` returns the database user id -> lesson's sales rep / hierarchy examples only work if those columns store database user ids
- `DATABASE_PERMISSION_CHANGE_GROUP` is valid in BOTH server and database audit specifications: in a server spec it covers permission changes in every database on the server, in a database spec only that database -> choose by scope (I said it was database-only before, that was wrong)
- `SESSION_CONTEXT`-based RLS only works if trusted app code sets the value from a verified sign-in. `@read_only = 1` stops later changes on the same logical connection, but it does NOT check that the first value was correct (my addition, lesson didn't mention it)

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/9-exercise-implement-security-features)

# Summary
- defense in depth: permissions (table) + RLS (rows) + DDM (display) + encryption (where data is readable) + auditing (evidence)
- encryption choice by threat: stolen files -> TDE; decrypt in T-SQL for some users -> column encryption; hide from DBAs -> Always Encrypted
- DDM is display only (inference via WHERE, admins see real data); RLS = filter hides, block errors
- REVOKE undoes a grant, DENY blocks; grant to roles at schema level
- managed identity removes passwords for apps AND for SQL calling AI; 2 hops = 2 permissions
- audit: server audit (where) + specification (what); keep logs separate + immutable
- APIs: limit rows (policy) and fields (include/exclude), allow lists for MCP, private endpoints for network
- links
  - [Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine)
  - [Dynamic Data Masking in Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/dynamic-data-masking-overview)
  - [Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security)
  - [Microsoft Entra authentication](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-overview)
  - [Azure SQL auditing](https://learn.microsoft.com/en-us/azure/azure-sql/database/auditing-overview)
  - [Data API builder authorization](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/security/authorization)
