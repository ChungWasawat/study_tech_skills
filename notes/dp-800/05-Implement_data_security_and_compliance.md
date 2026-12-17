# DP-800 · 05 · Data security and compliance

## 1. Which part needs protection?

[Microsoft Learn · Unit 1](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/1-introduction)

A support agent opens an order. What should they see?

| Who runs the same query? | Orders returned | Phone on order 101 |
|---|---|---|
| User without read access | Query denied | — |
| Company 42 agent | 101, 103 | XXX-XXX-5678 |
| Company 42 supervisor | 101, 103 | 0812345678 |
| Company 51 agent | 102 | Order 101 hidden |

- **Permissions** → Can I read the table?
- **Row-Level Security** → Which orders belong to me?
- **Masking** → How much of the phone number can I see?
- **Encryption** → Where is the data readable? Who can use the key?
- **Auditing** → Who accessed or changed it?

## 2. Encryption · Where does it happen?

[Microsoft Learn · Unit 2](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/2-design-implement-data-encryption)

**Can SQL Server read the salary?** Follow one path at a time. The green boxes show where encryption happens.

```mermaid
flowchart TD
    subgraph Client["Client application"]
        A["Salary = 50000"]
        B["Always Encrypted<br/>Driver encrypts salary"]
        A --> B
    end
    subgraph Server["SQL Server"]
        C["SQL sees encrypted salary"]
        D["SQL sees 50000"]
        E["T-SQL encryption<br/>ENCRYPTBYKEY encrypts salary"]
        F["TDE<br/>Storage engine encrypts pages on write"]
        D --> E
        D --> F
    end
    B -->|"Encrypted value"| C
    A -->|"Original value via TLS"| D
    classDef encrypt fill:#d1fae5,stroke:#047857,color:#064e3b,stroke-width:2px
    class B,E,F encrypt
```

**TLS** protects the connection in both cases. With standard Always Encrypted, the salary stays encrypted even after SQL receives it.

| Method | Where does decryption happen? | Who manages the keys? |
|---|---|---|
| **TDE** | SQL reads encrypted files and decrypts them automatically | Azure SQL manages the key by default. You can choose your own key. On SQL Server, back up the TDE certificate and private key. |
| **Column encryption with T-SQL** | SQL runs `DECRYPTBYKEY` | Database team controls the SQL keys and who can use them |
| **Always Encrypted** | The client driver decrypts the result in standard mode | Your organization controls access to a key outside SQL. The app needs permission to use it. |

**Choose by risk**

- Someone steals a backup → **TDE**. A DBA running a normal query can still read the data.
- A stored procedure needs to decrypt one column → **T-SQL encryption**.
- Even the DBA shouldn't read salaries → **Always Encrypted**. Keep key access separate from DBA access.

### Always Encrypted · What goes in Key Vault?

```mermaid
flowchart TD
    V["Azure Key Vault or Windows Certificate Store<br/>Holds the column master key (CMK)"]
    S["SQL database<br/>Encrypted column key (CEK) + encrypted salaries"]
    D["Client driver"]
    P["App sees 50000"]
    S -->|"1. Returns encrypted key and data"| D
    D -->|"2. Requests use of CMK"| V
    V -->|"3. Returns unwrapped CEK"| D
    D -->|"4. Uses CEK to decrypt salary"| P
```

**The vault holds the master key. The salaries stay in SQL.** The app can use the key through its identity. Each employee doesn't need a private copy.

| Standard mode | Encrypt 50000 twice | Choose when |
|---|---|---|
| Deterministic | Same encrypted value | Exact lookup such as `TaxID = @id`. Repeated values reveal patterns. |
| Randomized | Different encrypted values | Fetch salary by employee ID. No ordinary comparison on salary. |

- `Salary > 50000` → neither standard mode supports this range search. Check secure enclave support.
- Client → use a compatible driver, `Column Encryption Setting=Enabled` and matching parameter types.
- T-SQL encryption → open symmetric key → `ENCRYPTBYKEY` → store as `varbinary` → close key. Reopen it before `DECRYPTBYKEY`.

## 3. Dynamic Data Masking · Same value, different display

[Microsoft Learn · Unit 3](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/3-design-implement-dynamic-data-masking)

```mermaid
flowchart LR
    A["Stored phone<br/>0812345678"] --> B{"Reader has UNMASK?"}
    B -->|No| C["XXX-XXX-5678"]
    B -->|Yes| D["0812345678"]
```

```sql
-- Existing phone column. Keep 0 at the start and 4 at the end.
ALTER TABLE dbo.Customers ALTER COLUMN Phone
ADD MASKED WITH (FUNCTION = 'partial(0, "XXX-XXX-", 4)');

GRANT UNMASK ON dbo.Customers(Phone) TO CallbackSupervisors;
```

| Function | Example output |
|---|---|
| `default()` | `XXXX` for a long string, `0` for a number |
| `email()` | `jXXX@XXXX.com` |
| `random(1,100)` | A number from 1 to 100 |
| `partial(0,"XXX-XXX-",4)` | `XXX-XXX-5678` |

- `UNMASK` still requires read access. Column-level grants work in Azure SQL Database and SQL Server 2022+.
- **Limit** → `WHERE Salary > 100000` can reveal who earns more than 100000 even if every displayed salary is zero.

## 4. Row-Level Security · Same query, different rows

[Microsoft Learn · Unit 4](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/4-design-implement-row-level-security)

```sql
SELECT OrderID FROM dbo.Orders;
```

```mermaid
flowchart LR
    A["101 · Company 42"] --> P{"Does this row belong<br/>to company 42?"}
    B["102 · Company 51"] --> P
    C["103 · Company 42"] --> P
    P -->|Yes| D["Return 101 and 103"]
    P -->|No| E["Hide 102"]
```

- **Predicate** = function that checks each row. A returned row means pass. No row means fail. Even `SELECT 0` returns a row.
- **Policy** = attaches that function to a table.
- **Identity** = map database users to companies. For a shared login, the trusted app must set the verified tenant on each connection. Never trust a tenant ID just because the caller supplied it.

| Company 42 tries to… | Rule | Result |
|---|---|---|
| Update order 102 | Filter | 0 rows changed. Order 102 is hidden. |
| Move order 101 to company 51 | Block after update | Error. The new owner fails the check. |
| Insert an order for company 51 | Block after insert | Error. The new row fails the check. |

**Why add a block?** With only a filter, the move could succeed and order 101 would disappear from the agent's next query.

## 5. Permissions and managed identity

[Microsoft Learn · Unit 5](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/5-design-implement-object-level-permissions)

```mermaid
flowchart LR
    A["App Service"] -->|"Managed identity"| B["Entra issues token"]
    B --> C["SQL user"]
    C --> D["SalesReaders role"]
    D -->|"SELECT"| E["Sales schema"]
```

```sql
-- Assume the app identity, role and schema already exist.
CREATE USER [OrderWebApp] FROM EXTERNAL PROVIDER;
ALTER ROLE SalesReaders ADD MEMBER [OrderWebApp];
GRANT SELECT ON SCHEMA::Sales TO SalesReaders;
```

- **Authentication** → Who are you? Managed identity lets the app sign in without storing a password.
- **Authorization** → What can you do? The schema grant covers future tables too.
- **System-assigned** → deleted with the Azure resource. **User-assigned** → can survive replacement or be shared.

| SQL | Meaning |
|---|---|
| `GRANT` | Give access |
| `REVOKE` | Remove a grant or denial. Access through a role can remain. |
| `DENY` | Usually blocks other grants. A column grant can override a table denial. |

Still able to read after `REVOKE`? Check role membership and run `SELECT * FROM sys.fn_my_permissions('Sales.Orders','OBJECT');` as that user.

## 6. Auditing · What happened, and where is the evidence?

[Microsoft Learn · Unit 6](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/6-implement-auditing)

```mermaid
flowchart LR
    A["WHAT<br/>Order updates"] --> B["SQL Server audit specification"]
    B --> C["WHERE<br/>Server audit"]
    C --> D["Audit file or Windows log"]
```

| Azure SQL destination | Use it for |
|---|---|
| Blob Storage | Keep evidence. Use immutable storage if deletion must be prevented. |
| Log Analytics | Search activity and trigger alerts |
| Event Hubs | Send events to another monitoring system |

- Who changed an order? Capture updates. Login events alone only tell you who connected.
- Shared app login? Match the SQL event to the app's user log.
- Need seven years of evidence? Set retention, separate admin permissions and test retrieval. An audit record may lack the old and new values.

## 7. AI endpoints · Which identity needs access?

[Microsoft Learn · Unit 7](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/7-secure-model-endpoints)

```mermaid
flowchart LR
    A["App"] -->|"App identity<br/>EXECUTE procedure"| B["Azure SQL"]
    B -->|"SQL server identity<br/>Azure RBAC role"| C["Azure OpenAI"]
```

**SQL login works but the model returns HTTP 403?** Check the second arrow. The SQL server identity needs access to the model, for example through `Cognitive Services OpenAI User`.

- Use a database-scoped credential for the endpoint. Send only approved fields.
- `sp_invoke_external_rest_endpoint` returns a response containing the HTTP status and model output.
- Log caller, input size, duration and actual status. Watch for cost spikes.

```sql
-- An embedding is an array of numbers. Read it with JSON_QUERY.
SELECT JSON_VALUE(@response, '$.response.status.http.code') AS HttpStatus,
       JSON_QUERY(@response, '$.result.data[0].embedding') AS Embedding;
```

## 8. Data APIs · What can the caller ask for?

[Microsoft Learn · Unit 8](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/8-secure-graphql-rest-mcp-endpoints)

| API | Example risk | Limit |
|---|---|---|
| GraphQL | Client asks for `CostPrice` | Allow only public fields |
| REST | Client changes the order ID in the URL | Check ownership on each request |
| MCP | AI agent asks for all customer data | Offer specific tools, limit rows and log calls |

**Example · Public catalog**

```mermaid
flowchart LR
    A["All products"] -->|"Row rule<br/>IsPublic = true"| B["Public products"]
    B -->|"Field rule<br/>Name and Price"| C["Chair · 900"]
    B -.->|"Excluded"| D["CostPrice"]
```

- Read-only access can still leak costs. Limit both rows and fields.
- With a shared API login, `ORIGINAL_LOGIN()` identifies the SQL connection. Use verified user claims to check ownership.
- Private endpoint + correct DNS → private network path. SQL permissions still apply.

<details>
<summary>Optional SQL lab · Test masking, RLS and permissions together</summary>

## Practice lab

**Goal.** Run one query as two people. Predict the rows and the phone values separately. Then test how SQL handles two different attempted writes.

Use a fresh disposable database on SQL Server 2022 or later, or Azure SQL Database. Run as a database owner in a client that recognizes `GO`, such as SSMS. Use one connection and run the setup once. All names and data are fictional. These are expected results, not a recorded test run.

### A. Set up the table and identities

```sql
CREATE SCHEMA Study;
GO
CREATE TABLE Study.Orders (
    OrderID int PRIMARY KEY,
    TenantID int NOT NULL,
    Amount int NOT NULL,
    Phone varchar(10) MASKED WITH (FUNCTION = 'partial(0, "XXX-XXX-", 4)') NOT NULL
);
INSERT INTO Study.Orders (OrderID, TenantID, Amount, Phone) VALUES
    (101, 42, 500, '0812345678'),
    (102, 51, 800, '0823456789'),
    (103, 42, 300, '0834567890');

CREATE USER Agent42 WITHOUT LOGIN;
CREATE USER Supervisor42 WITHOUT LOGIN;
CREATE ROLE StudyReaders;
ALTER ROLE StudyReaders ADD MEMBER Agent42;
ALTER ROLE StudyReaders ADD MEMBER Supervisor42;
GRANT SELECT ON OBJECT::Study.Orders TO StudyReaders;
GRANT UNMASK ON Study.Orders(Phone) TO Supervisor42;

-- Lab only. Give the agent enough access to test the write restrictions.
GRANT UPDATE ON OBJECT::Study.Orders TO Agent42;
GO
CREATE TABLE Study.TenantAccess (
    UserName sysname NOT NULL,
    TenantID int NOT NULL,
    PRIMARY KEY (UserName, TenantID)
);
INSERT INTO Study.TenantAccess VALUES (N'Agent42', 42), (N'Supervisor42', 42);
GO
```

### B. Attach the rule

The map associates database users with companies. Readers have no grant to edit that map. The schema-bound predicate can consult it through the security policy.

```sql
CREATE FUNCTION Study.CanAccess(@TenantID int)
RETURNS TABLE WITH SCHEMABINDING
AS
RETURN SELECT 1 AS Allowed
       FROM Study.TenantAccess AS a
       WHERE a.UserName = USER_NAME() AND a.TenantID = @TenantID;
GO
CREATE SECURITY POLICY Study.OrderPolicy
ADD FILTER PREDICATE Study.CanAccess(TenantID) ON Study.Orders,
ADD BLOCK PREDICATE Study.CanAccess(TenantID) ON Study.Orders AFTER INSERT,
ADD BLOCK PREDICATE Study.CanAccess(TenantID) ON Study.Orders AFTER UPDATE
WITH (STATE = ON);
GO
```

### C. Predict the results, then query

```sql
EXECUTE AS USER = 'Agent42';
SELECT OrderID, Amount, Phone FROM Study.Orders ORDER BY OrderID;
REVERT;

EXECUTE AS USER = 'Supervisor42';
SELECT OrderID, Amount, Phone FROM Study.Orders ORDER BY OrderID;
REVERT;
```

| Reader | Order 101 | Order 102 | Order 103 |
|---|---|---|---|
| Agent42 | XXX-XXX-5678 | Hidden | XXX-XXX-7890 |
| Supervisor42 | 0812345678 | Hidden | 0834567890 |

Both users see the same orders. Granting `UNMASK` changes the phone display only. Running as `dbo` may return **zero rows** because this policy has no matching entry for `dbo`. A privileged administrator can change the policy, which is a separate capability.

### D. Compare an invisible row with a forbidden change

```sql
EXECUTE AS USER = 'Agent42';
BEGIN TRY
    UPDATE Study.Orders SET Amount = 900 WHERE OrderID = 102;
    SELECT @@ROWCOUNT AS HiddenRowsChanged;

    UPDATE Study.Orders SET TenantID = 51 WHERE OrderID = 101;
END TRY
BEGIN CATCH
    SELECT ERROR_NUMBER() AS ErrorNumber, ERROR_MESSAGE() AS Explanation;
END CATCH;
REVERT;
SELECT USER_NAME() AS RestoredUser;
```

Expect zero rows changed for order 102. For order 101, expect an error identifying the block predicate. A generic permission error means the test did not reach the intended check. Rerun part C to confirm the original orders are still visible. Dispose of the practice database when finished.

[Continue with the Microsoft Learn exercise](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/9-exercise-implement-security-features)

</details>

## Reference links

- [Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine) · [TDE](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) · [Encrypt a column](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/encrypt-a-column-of-data)
- [Dynamic Data Masking](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking) · [Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security) · [DENY precedence](https://learn.microsoft.com/en-us/sql/t-sql/statements/deny-transact-sql)
- [Managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) · [SQL Server audit groups](https://learn.microsoft.com/en-us/sql/relational-databases/security/auditing/sql-server-audit-action-groups-and-actions) · [Azure SQL auditing](https://learn.microsoft.com/en-us/azure/azure-sql/database/auditing-overview)
- [External REST calls and response structure](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql) · [Data API builder authorization](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/security/authorization)
