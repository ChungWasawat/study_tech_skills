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
## why AI endpoints need security
- when SQL calls an AI model (embeddings, chat), 3 things are at stake:
  - data: rows sent in the prompt leave the database
  - cost: every call is billed per token -> a loop or abuse = big bill
  - the model/deployment itself (prompts, fine-tuned model)
- risks: data exfiltration (unauthorized transfer/ removal to external location) through crafted prompts, cost spikes, someone probing the model
- Azure SQL / Fabric SQL call the model over HTTPS from T-SQL -> authenticate with an API key or (better) **managed identity**

## 2 identities, 2 permissions
- the user/app never talks to the model directly:
  - app identity -> SQL: needs `EXECUTE` on the procedure that calls AI
  - SQL server's identity -> Azure OpenAI: needs an Azure RBAC role on the AI resource
- troubleshooting: SQL login works but the call returns HTTP 401/403 -> the SECOND hop is missing (server identity not assigned the role, or wrong credential)

## Managed Identity for AI services
1. enable the system-assigned managed identity on the SQL logical server (portal / CLI)
2. give that identity an RBAC role on the AI resource, e.g. **Cognitive Services OpenAI User** (call models) or Cognitive Services User
3. create a database scoped credential with `IDENTITY = 'Managed Identity'` -> SQL requests a token for the AI resource at call time, no key stored
```
# PowerShell: role assignment for the SQL server's identity
$sqlIdentity = (Get-AzSqlServer -ServerName myserver -ResourceGroupName myrg).Identity.PrincipalId
New-AzRoleAssignment -ObjectId $sqlIdentity `
    -RoleDefinitionName "Cognitive Services OpenAI User" `
    -Scope "/subscriptions/{sub-id}/resourceGroups/{rg}/providers/Microsoft.CognitiveServices/accounts/{aoai-name}"
```
```
-- credential name = endpoint URL (sp_invoke_external_rest_endpoint matches it by URL)
CREATE DATABASE SCOPED CREDENTIAL [https://myopenai.openai.azure.com]
WITH IDENTITY = 'Managed Identity',
SECRET = '{"resourceid": "https://cognitiveservices.azure.com"}';   -- token audience, not a key
```

## call the endpoint: [`sp_invoke_external_rest_endpoint`](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql)
- system procedure that sends an HTTPS request from T-SQL and returns the response as JSON
- response = envelope: `$.response.status.http.code` + the API body under `$.result`
- wrap the call in your own procedure -> grant `EXECUTE` on it to a role instead of letting everyone call endpoints directly (controls cost + which data is sent)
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
        @credential = [https://myopenai.openai.azure.com],
        @response = @response OUTPUT;

    -- embedding is an ARRAY -> JSON_QUERY (JSON_VALUE returns only scalars, gives NULL here)
    SET @Embedding = JSON_QUERY(@response, '$.result.data[0].embedding');
END;

-- only this role can trigger AI calls
CREATE ROLE AIFeatureUsers;
GRANT EXECUTE ON dbo.GetEmbedding TO AIFeatureUsers;
ALTER ROLE AIFeatureUsers ADD MEMBER [app-service-identity];
```
- Azure Machine Learning endpoints: same pattern, credential with resourceid `https://ml.azure.com/`; batch inference -> storage access also through managed identity
- send only the fields the model needs -> don't put whole customer rows in prompts

## monitor AI calls
- log every call: who called, which endpoint, input size, real HTTP status, duration -> detect abuse, cost spikes, failing credentials
- alert on spikes or on principals that shouldn't call at all (compromised credential or app bug in a loop)
```
CREATE TABLE dbo.AIEndpointLog (
    LogID int IDENTITY PRIMARY KEY,
    CallTimestamp datetime2 DEFAULT SYSUTCDATETIME(),
    CallerPrincipal nvarchar(128) DEFAULT ORIGINAL_LOGIN(),  -- login that opened the connection
    EndpointName nvarchar(256),
    InputLength int,
    ResponseStatus int,          -- read from $.response.status.http.code, don't hardcode
    DurationMs int
);

-- callers with > 100 calls in the last hour
SELECT CallerPrincipal, COUNT(*) AS CallCount, AVG(DurationMs) AS AvgDuration
FROM dbo.AIEndpointLog
WHERE CallTimestamp > DATEADD(hour, -1, SYSUTCDATETIME())
GROUP BY CallerPrincipal
HAVING COUNT(*) > 100;
```

## Fabric
- no credentials to manage: access comes from workspace roles + the capacity
- Contributor or higher can use AI features (AI skills / data agents, Copilot) -> assign roles carefully
- monitor capacity metrics + activity logs for AI usage

# Module 8
## data API endpoint types
- apps and AI agents increasingly reach the database through APIs instead of SQL connections -> the API becomes the security boundary
- read-only access can still leak (cost price, other customers' orders) -> limit both rows AND fields

| endpoint | example risk | main controls |
| --- | --- | --- |
| GraphQL | client asks for any field it can discover (`CostPrice`), deeply nested heavy queries | introspection off, entity/field permissions, depth limits |
| REST | client changes the order ID in the URL to someone else's | authentication, per-request ownership check, input validation |
| MCP | AI agent asks for "all customer data" or is prompt-injected into running something | read-only, allow list of tools/tables, row limits, logging |

## secure GraphQL ([Data API builder](https://learn.microsoft.com/en-us/azure/data-api-builder/overview))
- Data API builder (DAB) generates REST + GraphQL endpoints from a JSON config -> security is declared in that config
- introspection lets clients list every type and field -> disable in production so the schema isn't advertised
- permissions per role per entity; `fields.include/exclude` -> excluded fields can't be read even by authenticated users
- authentication: DAB validates JWTs from Entra ID (`audience` = your API, `issuer` = your tenant); the role comes from the token
```
{
  "runtime": {
    "rest": { "enabled": false },
    "graphql": { "enabled": true, "path": "/graphql", "allow-introspection": false },
    "host": {
      "authentication": {
        "provider": "AzureAD",
        "jwt": {
          "audience": "api://my-graphql-api",
          "issuer": "https://login.microsoftonline.com/{tenant-id}/v2.0"
        }
      }
    }
  },
  "entities": {
    "Order": {
      "source": "dbo.Orders",
      "permissions": [
        {
          "role": "authenticated",
          "actions": [ { "action": "read",
            "fields": { "include": ["OrderID", "OrderDate", "Status"], "exclude": ["InternalNotes", "CostPrice"] } } ]
        }
      ]
    }
  }
}
```

## secure REST
- each role gets actions: `create`, `read`, `update`, `delete`, `*`
- **database policy** = row filter written in OData style, DAB adds it to the WHERE clause -> e.g. anonymous users only see public products
- example (public catalog): all products -> row rule `IsPublic = true` -> field rule Name + Price only -> `CostPrice` never leaves the API
```
"Product": {
  "source": "dbo.Products",
  "rest": { "enabled": true, "path": "/products" },
  "permissions": [
    { "role": "anonymous",
      "actions": [ { "action": "read", "policy": { "database": "@item.IsPublic eq true" } } ] },
    { "role": "inventory-manager", "actions": ["create", "read", "update"] },
    { "role": "admin", "actions": ["*"] }
  ]
}
```
- custom endpoints on stored procedures -> put the ownership check inside the procedure, so it's enforced however it's called
```
CREATE PROCEDURE api.GetCustomerOrders
    @CustomerID int
AS
BEGIN
    IF NOT EXISTS (SELECT 1 FROM dbo.CustomerAccess
                   WHERE CustomerID = @CustomerID AND UserPrincipal = ORIGINAL_LOGIN())
        THROW 50401, 'Unauthorized access to customer data', 1;

    SELECT OrderID, OrderDate, TotalAmount FROM dbo.Orders WHERE CustomerID = @CustomerID;
END;
```
- careful: behind DAB every request uses DAB's own connection identity -> `ORIGINAL_LOGIN()` is DAB, not the end user. pass the verified user claim (DAB can put claims into `SESSION_CONTEXT`) and check that instead

## secure MCP
- MCP (Model Context Protocol) lets AI agents call tools such as "query the database" -> the agent's queries are generated, not written by a developer, so treat them as untrusted
- controls:
  - read-only when writes aren't needed
  - **allow list** of tables/operations (only what's permitted works), not a block list (easy to bypass, and blocks harmless words)
  - deny credential/config tables explicitly
  - cap rows returned -> limits how much can leak in one call
  - log every operation
  - prefer specific tools ("get order status by id") over a generic "run any SQL" tool
```
{
  "mcpServers": {
    "sqlDatabase": {
      "transport": "stdio",
      "authentication": { "type": "azure-identity", "scope": "https://database.windows.net/.default" },
      "security": {
        "allowedOperations": ["read"],
        "deniedTables": ["dbo.Passwords", "dbo.APIKeys"],
        "maxRowsReturned": 1000
      }
    }
  }
}
```

## network security
- a second layer in case app-level security is bypassed
- server firewall: turn off public access or allow only specific public IPs
- virtual network rules / **Private Link (private endpoint)**: the database gets a private IP inside your VNet, traffic stays on the Microsoft network; DNS must resolve the server name to that private IP
- App Service hosting the API -> VNet integration to reach the private endpoint
- Fabric: managed private endpoints
- network path doesn't replace permissions -> SQL permissions and RLS still apply on a private connection
```
-- run in master: server-level rule for PUBLIC IPs
EXECUTE sp_set_firewall_rule
    @name = 'AllowAppService',
    @start_ip_address = '203.0.113.1',
    @end_ip_address = '203.0.113.255';
```

## note
- lesson's Azure SQL TDE text mixed in SQL Server: Azure uses a service-managed key by default or a customer-managed key in Key Vault; "certificate in master" is the SQL Server setup
- lesson only adds `AFTER INSERT/UPDATE` block predicates. fine with a filter predicate present, because filtered rows can't be updated/deleted anyway; without a filter you'd also need `BEFORE UPDATE/DELETE`
- `DATABASE_PRINCIPAL_ID()` returns the database user id -> lesson's sales rep / hierarchy examples only work if those columns store database user ids
- lesson's AI example read the embedding with `JSON_VALUE` -> returns NULL for arrays, changed to `JSON_QUERY`; body sits under `$.result`
- lesson's logging procedure passed `@payload = JSON_OBJECT(...)` straight into EXEC -> EXEC parameters can't be expressions, use a variable; it also hardcoded status 200 -> read the real status
- DAB: `authentication` belongs under `runtime.host`
- lesson's MCP `mcp.ExecuteQuery` used a `LIKE '%UPDATE%'` block list -> bypassable and blocks harmless columns like `LastUpdated`; contradicts its own allow-list advice, left out
- lesson's firewall example used `10.0.0.x` (private) addresses -> IP firewall rules are for public IPs; VNet traffic uses VNet rules or private endpoints
- `DATABASE_PERMISSION_CHANGE_GROUP` was in the lesson's SERVER audit spec -> it's database-level, belongs in the database audit spec
- the RLS role/tenant examples assume `SESSION_CONTEXT` is set by trusted code; lesson didn't mention `@read_only = 1` (my addition)

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/9-exercise-implement-security-features)

# Summary
- defense in depth: permissions (table) + RLS (rows) + DDM (display) + encryption (where data is readable) + auditing (evidence)
- encryption choice by threat: stolen files -> TDE; decrypt in T-SQL for some users -> column encryption; hide from DBAs -> Always Encrypted
- DDM is display only (inference via WHERE, admins see real data); RLS = filter hides, block errors
- REVOKE undoes a grant, DENY blocks; grant to roles at schema level
- managed identity removes passwords for apps AND for SQL calling AI; 2 hops = 2 permissions
- audit: server audit (where) + specification (what); keep logs separate + immutable; audit -> accountability that meets compliance requirements while managing costs
- APIs: limit rows (policy) and fields (include/exclude), allow lists for MCP, private endpoints for network
- links
  - [Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine)
  - [Dynamic Data Masking in Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/dynamic-data-masking-overview)
  - [Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security)
  - [Microsoft Entra authentication](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-overview)
  - [Azure SQL auditing](https://learn.microsoft.com/en-us/azure/azure-sql/database/auditing-overview)
  - [Data API builder authorization](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/security/authorization)
