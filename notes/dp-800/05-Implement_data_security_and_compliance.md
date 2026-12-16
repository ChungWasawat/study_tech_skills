# DP-800 · 05 · Implement data security and compliance with SQL

[Microsoft Learn module](https://learn.microsoft.com/en-us/training/modules/implement-data-security-compliance/) · [Practice lab](#practice-lab) · [Quick review](#quick-review)

## 1. Start with the person and the data

A distributor stores orders for many companies in one database. A support agent at company 42 needs to confirm the last four digits of a customer's phone number. The agent should never see company 51's orders. A supervisor can call customers back, but only within company 42. An auditor later asks who changed an order.

One query raises four different questions. **Who connected? Which operation may they perform? Which rows qualify? Which values should they see?** Auditing gives us evidence about what happened.

| Requirement | Control | What remains to solve |
|---|---|---|
| Identify the caller | Microsoft Entra authentication | Decide what that identity may do |
| Allow reading orders | SQL permissions and roles | Restrict each reader to their company |
| Isolate companies | Row-Level Security (RLS) | Hide sensitive fields in visible rows |
| Show a phone suffix | Dynamic Data Masking (DDM) | Protect against deliberate inference |
| Protect stolen database files | Transparent Data Encryption (TDE) | Control access through a running database |
| Keep specific values secret even from a DBA | Always Encrypted with separate key access | Protect the authorized application and keys |
| Investigate changes | Auditing | Keep evidence available and tamper-resistant |

This is **defense in depth**. If someone copies a backup, the phone mask does nothing for that copy. If a user signs in and runs a permitted query, TDE does nothing to hide its results. The threat determines which layer matters.

**How to study this note.** Read sections 2–5, then run the practice lab to see three controls interact. Sections 6–8 follow the same data into logs, AI calls and APIs. Examples outside the lab are independent fragments. They assume the named objects and permissions exist. Platform support varies across SQL Server, Azure SQL Database and SQL database in Microsoft Fabric.

## 2. Encryption · Who can recover the plaintext?

Suppose the distributor adds a payroll system. A stolen backup and an administrator reading salaries through SQL are different problems. Ask where decryption happens and who controls the key.

| Approach | Where decryption happens | What the developer changes |
|---|---|---|
| TDE | Database engine, as it reads encrypted files | Usually nothing in application queries |
| Column-level encryption with T-SQL | Database engine, when code opens a key and decrypts a value | Storage, queries and key permissions |
| Always Encrypted, standard mode | Client driver with access to the key store | Driver settings, parameter binding and sometimes query design |

### TDE protects files

TDE encrypts data and log files on disk. Backups of a TDE-protected database are also encrypted. With certificate-based TDE on SQL Server, the certificate in `master` protects the database encryption key. Back up the certificate and private key securely. Restoring on another instance requires that protection material.

Azure SQL Database enables TDE by default for newly created databases. The service can manage the protector, or you can use a customer-managed key in Azure Key Vault. Fabric SQL database provides automatic encryption at rest. In all three cases, separately consider what a connected user can read.

### Always Encrypted separates key access from database access

A payroll application may read a tax ID while the database administrator maintains indexes. Give the application identity access to the key store and keep that access separate from database administration.

1. The **column master key (CMK)** lives in an external key store such as Azure Key Vault. SQL stores metadata that tells the driver where to find it.
2. The **column encryption key (CEK)** encrypts the values. SQL stores a copy of this key wrapped by the CMK.
3. An authorized driver uses the key store to unwrap the CEK. It encrypts input parameters before sending them to SQL and decrypts returned values on the client.

This explains why a DBA who can read the database but lacks key access sees ciphertext. It also explains why a compromised authorized client is still a concern.

| Standard mode | Two equal inputs produce | Useful for | Trade-off |
|---|---|---|---|
| Deterministic | Equal ciphertext under the same key and settings | Exact lookups, compatible equality joins and grouping | Repeated values reveal patterns |
| Randomized | Different ciphertext with overwhelming probability | Values retrieved using another identifier | Ordinary server-side comparisons on the encrypted value are unavailable |

**Predict the design.** Payroll looks up an employee by tax ID and displays salary. Use deterministic encryption for the exact tax ID lookup and randomized encryption for salary. If payroll later asks for `Salary > 50000`, revisit the design. Standard deterministic encryption preserves equality, not ordering. [Secure enclaves](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-enclaves) support additional operations on compatible deployments.

```sql
-- Illustrative table definition. Provision PayrollCEK and its CMK first.
CREATE TABLE dbo.Payroll (
    EmployeeID int PRIMARY KEY,
    TaxID char(11) COLLATE Latin1_General_BIN2
        ENCRYPTED WITH (
            COLUMN_ENCRYPTION_KEY = PayrollCEK,
            ENCRYPTION_TYPE = DETERMINISTIC,
            ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256'),
    Salary money
        ENCRYPTED WITH (
            COLUMN_ENCRYPTION_KEY = PayrollCEK,
            ENCRYPTION_TYPE = RANDOMIZED,
            ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256')
);
```

For a supporting .NET SQL driver, enable `Column Encryption Setting=Enabled`. Bind the lookup as a parameter matching the column type and length. A plaintext literal typed into an ordinary query window does not automatically become an encrypted parameter.

### Column-level encryption with T-SQL

Choose this approach when database code must control decryption and the engine is trusted. A common hierarchy uses the database master key to protect a certificate's private key. The certificate protects a symmetric key, which encrypts the data.

```sql
-- Assumes a database master key already exists.
CREATE CERTIFICATE ContactCert WITH SUBJECT = 'Protect contact key';
CREATE SYMMETRIC KEY ContactKey WITH ALGORITHM = AES_256
    ENCRYPTION BY CERTIFICATE ContactCert;

OPEN SYMMETRIC KEY ContactKey DECRYPTION BY CERTIFICATE ContactCert;
DECLARE @cipher varbinary(8000) =
    ENCRYPTBYKEY(KEY_GUID('ContactKey'), N'0123456789');
SELECT CONVERT(nvarchar(20), DECRYPTBYKEY(@cipher)) AS WhileOpen;
CLOSE SYMMETRIC KEY ContactKey;
SELECT CONVERT(nvarchar(20), DECRYPTBYKEY(@cipher)) AS AfterClose;
```

Expect `0123456789` and then `NULL` in this session. The second result means the key is closed. The ciphertext still exists. Store ciphertext in a suitably sized `varbinary` column and convert decrypted bytes back to the original type.

**Recall.** Would combining TDE and T-SQL encryption alone guarantee that a fully privileged database administrator cannot recover a salary? Consider who controls both layers.

## 3. Dynamic Data Masking · What appears in the result?

Support should confirm the last four digits of a phone number. Billing still needs the whole number. DDM changes what SQL returns to a reader without unmasking rights. The stored value stays intact.

| Mask | Example use | Result |
|---|---|---|
| `default()` | Hide a number or string | Numeric zero or up to four X characters for a typical string |
| `email()` | Show the first email character | `jXXX@XXXX.com` |
| `random(1, 100)` | Obscure a numeric value | A number in the requested range, which may repeat |
| `partial(0, "XXX-XXX-", 4)` | Confirm a phone suffix | `0812345678` becomes `XXX-XXX-5678` |

Read `partial` from left to right. Keep zero initial characters, insert the displayed padding, then keep four final characters. The padding determines the appearance of the output.

```sql
ALTER TABLE dbo.Customers ALTER COLUMN Phone
    ADD MASKED WITH (FUNCTION = 'partial(0, "XXX-XXX-", 4)');

GRANT SELECT ON dbo.Customers TO SupportReaders;
GRANT UNMASK ON dbo.Customers(Phone) TO CallbackSupervisors;
```

A supervisor needs read access as well. `UNMASK` alone grants no rows. On SQL Server 2022 and later and Azure SQL Database, you can scope it to a column, table, schema or database. Principals with database `CONTROL`, including `db_owner` members, can see unmasked values. Test as the intended reader.

**Where masking fails.** On an ordinary masked salary column, a query with `WHERE Salary > 100000` can reveal that a person exceeds the threshold even when the displayed salary is zero. If support needs only the suffix and has broad query freedom, consider a view exposing only the suffix and remove direct table access. Use sanitized data for untrusted test environments.

## 4. Row-Level Security · Which rows qualify?

The same support query runs for both companies. Assume these three orders exist.

| OrderID | TenantID | Amount |
|---:|---:|---:|
| 101 | 42 | 500 |
| 102 | 51 | 800 |
| 103 | 42 | 300 |

Company 42 runs `SELECT SUM(Amount) FROM dbo.Orders`. Predict the answer before continuing.

A **security policy** attaches a rule to a table. An inline table-valued function evaluates the rule against a candidate row. Returning a row means the condition passes. Returning no rows means it fails. Even `SELECT 0` returns a row, so the `WHERE` condition matters.

The filter admits orders 101 and 103. The aggregate receives only those rows and returns **800**. A missing filter in application code no longer exposes the entire table.

| Predicate | Question it answers | What the caller observes |
|---|---|---|
| Filter | Which existing rows can I read, update or delete? | Hidden rows silently disappear. An update targeting one may affect zero rows. |
| Block, `AFTER INSERT` or `AFTER UPDATE` | Is the proposed new row allowed? | A violating write fails with an error. |
| Block, `BEFORE UPDATE` or `BEFORE DELETE` | May I change or remove a row in its current state? | A violating operation fails even if I can read the row. |

**Why both filter and block?** A company 42 user can see order 101. With only a filter, changing its tenant to 51 may succeed and make it disappear from the user's next query. An `AFTER UPDATE` check prevents that reassignment. The existing filter already excludes order 102 from updates and deletes.

### Choose a trustworthy source of identity

- **Individual SQL users.** A mapping table can associate `USER_NAME()` with one or more tenants. The lab uses this approach. A database principal ID and an employee ID belong to separate numbering systems unless you deliberately map them.
- **Shared application identity.** A trusted application can establish a verified tenant for each checked-out connection using `sp_set_session_context`. The predicate can compare the row's tenant to `TRY_CONVERT(int, SESSION_CONTEXT(N'TenantID'))`. Test missing context and connection reuse. Anyone who can set arbitrary tenant values on their own connection can undermine this design.
- **Managers.** `IS_MEMBER('SalesManagers') = 1` alone admits every manager to every row if used as an unrestricted `OR`. For team-only access, match manager to subordinate through a maintained relationship table. For deep hierarchies, consider precomputing the allowed pairs and indexing them.

Check the policy before debugging application filters.

```sql
SELECT p.name, p.is_enabled, OBJECT_NAME(r.target_object_id) AS TargetTable,
       r.predicate_type_desc, r.operation_desc, r.predicate_definition
FROM sys.security_policies AS p
JOIN sys.security_predicates AS r ON r.object_id = p.object_id;
```

**Recall.** Why can a user receive zero affected rows in one update and an error in another? Identify whether SQL rejected an existing row or a proposed new value.

## 5. Permissions and identity · What can the caller do?

Authentication establishes identity. Authorization determines which actions SQL permits. A valid Entra token can get an application through authentication while a missing `SELECT` grant still stops its query.

### Choose a permission scope

In SQL Server, permissions can apply at server, database, schema, object and sometimes column level. A schema grant covers relevant future objects too. That saves work when a new sales table appears, but it can expose a payroll table accidentally created in the same schema.

```sql
CREATE ROLE SalesReaders;
GRANT SELECT ON SCHEMA::Sales TO SalesReaders;
ALTER ROLE SalesReaders ADD MEMBER Alice;
GRANT SELECT ON Sales.Orders TO Alice;
REVOKE SELECT ON Sales.Orders FROM Alice;
```

**Can Alice still read orders?** Yes, assuming no other restrictions. The final statement removed her direct grant. Her role still supplies the permission.

| Statement | Effect |
|---|---|
| `GRANT` | Adds a permission through the specified path |
| `REVOKE` | Removes an explicit grant or denial at that scope. Other paths can remain. |
| `DENY` | Explicitly blocks access and generally takes precedence over grants |

One compatibility exception is a column grant overriding a table denial. Owners and SQL Server system administrators also require special consideration. Verify effective access under the intended identity.

```sql
-- Run under the identity you are investigating.
SELECT USER_NAME() AS DatabaseUser;
SELECT * FROM sys.fn_my_permissions(N'Sales.Orders', N'OBJECT');
```

`sys.database_permissions` shows explicit permission entries. A search for Alice alone can miss role grants. Effective object permission also tells you little about which rows an RLS policy admits.

### Connect an Azure application without storing a password

Enable a managed identity on the application, configure Microsoft Entra access for Azure SQL, create a corresponding database user and grant its job-specific permissions. The driver obtains an access token using the identity.

```sql
-- Azure SQL Database, assuming the managed identity and SalesReaders exist.
CREATE USER [OrderWebApp] FROM EXTERNAL PROVIDER;
ALTER ROLE SalesReaders ADD MEMBER [OrderWebApp];
```

```text
Server=tcp:example.database.windows.net,1433;Database=Orders;Authentication=Active Directory Managed Identity;Encrypt=True;TrustServerCertificate=False;
```

This .NET example uses a system-assigned identity. A **system-assigned** identity follows the application's lifecycle. A **user-assigned** identity survives replacement of the host and can be attached to several resources. Sharing one also shares its permissions and makes the applications harder to distinguish in logs.

If a legacy integration still needs a secret, keep it out of source control, restrict access and rotate it. Transport encryption protects the connection. It does not decide what the application may query.

## 6. Auditing · What evidence will we have?

An auditor asks who changed order 101 last Tuesday. A log of successful sign-ins can tell you who connected. It cannot establish which statement changed the order. Start with the question, then select the events, destination and retention policy.

| Platform | Where to start | Evidence destination |
|---|---|---|
| SQL Server | Server audit plus audit specifications | Audit files or supported Windows event logs |
| Azure SQL Database | Logical server or database auditing policy | Azure Storage, Log Analytics or Event Hubs |
| Fabric SQL database | Check supported SQL auditing and Fabric activity events for the workload | Verify event coverage in the available audit and Microsoft Purview tools |

### SQL Server separates where from what

The **server audit** selects where events go. An **audit specification** selects what to record. Enable both. The following SQL Server example assumes a configured, enabled server audit named `OrderAudit` and runs in the target database.

```sql
CREATE DATABASE AUDIT SPECIFICATION OrderChanges
FOR SERVER AUDIT OrderAudit
ADD (INSERT, UPDATE, DELETE ON OBJECT::dbo.Orders BY public),
ADD (DATABASE_ROLE_MEMBER_CHANGE_GROUP)
WITH (STATE = ON);
```

Use a server audit specification for instance-wide coverage such as `FAILED_LOGIN_GROUP`. Some groups, including `DATABASE_PERMISSION_CHANGE_GROUP`, can be selected at either scope. The scope changes which databases are covered.

```sql
-- SQL Server file target. Adjust the path to the actual audit destination.
SELECT event_time, succeeded, session_server_principal_name,
       database_name, object_name, statement
FROM sys.fn_get_audit_file(N'C:\AuditLogs\*.sqlaudit', DEFAULT, DEFAULT)
WHERE event_time >= DATEADD(day, -7, SYSUTCDATETIME())
  AND object_name = N'Orders'
ORDER BY event_time DESC;
```

A statement record may omit the exact row values or reflect a transaction later rolled back. For a history of committed row versions, consider temporal tables alongside auditing. For a shared application login, correlate SQL events with a trusted application record of the end user.

### Design for investigations and retention

- **Volume.** A broad group such as `BATCH_COMPLETED_GROUP` can generate substantial traffic. Check what the target platform supports and measure volume before extending retention.
- **Failure.** On SQL Server, `CONTINUE` favors availability when the audit cannot write. `FAIL_OPERATION` can reject audited operations. `SHUTDOWN` can stop the instance. Choose deliberately and test outside production.
- **Protection.** If the requirement is seven years, configure an appropriate immutable storage policy for that period. Separate storage administration from database administration and verify the retention settings. A separate container alone offers no guarantee against deletion.
- **Detection.** Use Log Analytics for investigation and alerts, or Event Hubs to stream events to another system. For Azure SQL, a logical server policy covers its databases. Overlapping database policies can produce duplicate records.

```kusto
// Log Analytics when events are routed to AzureDiagnostics
AzureDiagnostics
| where TimeGenerated > ago(7d)
| where Category == "SQLSecurityAuditEvents"
| summarize Events=count() by server_principal_name_s, client_ip_s
| order by Events desc
```

**Check your design.** Perform one permitted change on synthetic data. Find its time, principal and statement in the destination. Then ask whether the logged principal identifies a human or a shared service.

## 7. Secure AI calls · Which identity crosses each boundary?

The distributor wants to create embeddings for product descriptions. An embedding is an array of numbers representing the text. The model receives the input text, so deciding which columns leave the database is a security decision.

```mermaid
flowchart LR
    A[Order application] -->|App identity| B[Azure SQL Database]
    B -->|SQL server identity| C[Azure OpenAI]
```

| Connection | Who requests access? | Where is access granted? |
|---|---|---|
| Application to database | App managed identity | SQL user, role and procedure permissions |
| Database to model | Azure SQL logical server managed identity in this design | Azure RBAC on the AI resource |

Giving the app permission to execute a procedure does not automatically authorize the SQL server to call the model. A successful SQL login followed by an HTTP 403 is a reason to inspect the second relationship and network restrictions.

### Build a narrow operation

1. Enable the logical server's managed identity. Grant an appropriate role such as **Cognitive Services OpenAI User** on the intended Azure OpenAI resource.
2. Configure a database-scoped credential for the endpoint. The resource ID below identifies the token audience. It contains no API key.
3. Put the approved URL and deployment inside a controlled procedure. Accept a product ID and retrieve only approved text. Restrict execution and configure the underlying credential and external endpoint permissions for the procedure's execution context.
4. Limit input size and call frequency. Record the caller, duration, endpoint, real outcome and request size without logging sensitive text by default.

```sql
-- Azure SQL example. Replace the hostname with the actual resource.
CREATE DATABASE SCOPED CREDENTIAL [https://example.openai.azure.com]
WITH IDENTITY = 'Managed Identity',
     SECRET = '{"resourceid":"https://cognitiveservices.azure.com"}';
```

The following fragment illustrates the call after the procedure has selected `@ApprovedText` and set `@FixedDeploymentUrl` to a supported embeddings URL for the same host. Verify the deployment and API version for your resource.

```sql
DECLARE @payload nvarchar(max) = JSON_OBJECT('input': @ApprovedText);
DECLARE @response nvarchar(max), @rc int;

EXEC @rc = sys.sp_invoke_external_rest_endpoint
    @url = @FixedDeploymentUrl,
    @method = 'POST',
    @credential = [https://example.openai.azure.com],
    @payload = @payload,
    @response = @response OUTPUT;

SELECT @rc AS ProcedureReturnCode,
       JSON_VALUE(@response, '$.response.status.http.code') AS HttpStatus,
       JSON_QUERY(@response, '$.result.data[0].embedding') AS Embedding;
```

**Read the response carefully.** The procedure returns zero for HTTP 2xx, an HTTP error code for other HTTP responses, and can throw when the call cannot be completed. Handle exceptions separately. `JSON_VALUE` extracts the scalar status. `JSON_QUERY` preserves the embedding array. Check for a missing array even after HTTP success.

For Azure Machine Learning, verify that endpoint's token audience and permissions independently. Batch jobs may also need storage access. In Fabric, check tenant settings, workspace permissions and capacity for the specific AI feature.

**Recall.** An app can read product text but its model call fails. Which identity should have the model role? Follow the outgoing request.

## 8. Secure data APIs · What can a client ask for?

A public catalog may expose product names and prices. Internal cost, unpublished products and supplier notes must remain private. Start with the permitted result, then test every route that can produce it.

| Interface | Main risk | Controls to check |
|---|---|---|
| GraphQL | Flexible field selection and costly nested relationships | Entity and field permissions, relationship review, supported cost or depth limits |
| REST | Requesting another customer's resource by changing an ID | Validate inputs and authorize each action and row |
| Model Context Protocol (MCP) | An agent requests unexpected data or follows instructions embedded in content | Narrow tools, allowed operations, bounded output and logging |

### GraphQL and REST with Data API builder

A read-only role can still disclose every column. Define the allowed fields and rows separately. This illustrative fragment belongs under `entities` in a Data API builder configuration.

```json
{
  "Product": {
    "source": "dbo.Products",
    "permissions": [
      {
        "role": "anonymous",
        "actions": [
          {
            "action": "read",
            "fields": { "include": ["ProductID", "Name", "Price"] },
            "policy": { "database": "@item.IsPublic eq true" }
          }
        ]
      }
    ]
  }
}
```

The field list limits what is returned. The policy limits which products qualify. Test a private product ID, a request for `CostPrice` and an attempted update separately. Disabling GraphQL introspection reduces discoverability, but a caller who knows the field name must still be denied.

Configure the authentication provider under `runtime.host.authentication` for authenticated routes. If Data API builder connects through one service identity, `ORIGINAL_LOGIN()` identifies that SQL login. To authorize individual customers, use verified identity claims in a supported policy or explicitly configure trusted identity propagation. A customer ID supplied in the URL proves nothing about ownership.

### MCP and network access

Offer a tool such as `GetPublicProduct(productId)` backed by a restricted view or procedure. Give the database identity only the access that operation needs. A keyword check for `UPDATE` can reject a harmless field named `LastUpdated` while failing to define which data a query may read. An allow-list of operations and objects is easier to verify. Cap rows, paginate results and log tool use. A row limit alone cannot prevent many small reads.

For an Azure SQL private path, connect the API host to the appropriate virtual network, configure a private endpoint and verify DNS resolution from the host. Disable public access when the private route is ready and required. Public IP firewall rules serve a different purpose. A private web server address in a public IP rule does not establish private connectivity.

**Recall.** A user knows the private product's ID and the API schema. Which controls still prevent disclosure?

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

## Quick review

Cover the answers and explain each decision aloud. For each answer, name one alternative and explain where it falls short.

| Scenario | Decision and reason |
|---|---|
| A backup leaves the building. | TDE protects the files. Secure and test recovery of the key material separately. |
| A DBA must maintain a database without reading tax IDs. Exact lookup is required. | Standard deterministic Always Encrypted supports equality. Separate key-store rights from database administration. |
| A user needs one phone suffix. | DDM limits ordinary display. For stronger isolation expose only the suffix through a restricted interface. |
| A tenant can change a visible row so that it belongs to another tenant. | Add an after-update block predicate to check the new tenant. A filter alone checks visibility of the old row. |
| A direct grant was removed but reads still work. | Inspect role membership and schema grants. Check effective permissions as the reader. |
| An app deployment must survive host replacement with the same Azure identity. | A user-assigned managed identity has a lifecycle separate from its host. |
| Audit logs must survive deletion attempts for seven years. | Combine relevant events, immutable retention and separate administration. Test retrieval. |
| An embedding arrives as an array but the SQL expression returns NULL. | Inspect the response wrapper and status. Use `JSON_QUERY` for an array and `JSON_VALUE` for a scalar. |
| A product API leaks costs despite being read-only. | Restrict the fields. Read-only permissions still allow reading every exposed field. |

**Final self-test.** A supervisor from company 51 joins the distributor. Sketch the smallest change to the lab that lets them call their own customers. Predict which order they see.

<details>
<summary>Check your answer</summary>

Create a user for the supervisor, add them to `StudyReaders`, grant column-level `UNMASK` on `Phone` and insert a mapping for tenant 51 only. The existing policy admits order 102, with phone `0823456789`. No new predicate or table is required.

</details>

## Reference links

- [Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine) · [TDE](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) · [Encrypt a column](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/encrypt-a-column-of-data)
- [Dynamic Data Masking](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking) · [Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security) · [DENY precedence](https://learn.microsoft.com/en-us/sql/t-sql/statements/deny-transact-sql)
- [Managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) · [SQL Server audit groups](https://learn.microsoft.com/en-us/sql/relational-databases/security/auditing/sql-server-audit-action-groups-and-actions) · [Azure SQL auditing](https://learn.microsoft.com/en-us/azure/azure-sql/database/auditing-overview)
- [External REST calls and response structure](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql) · [Data API builder authorization](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/security/authorization)
