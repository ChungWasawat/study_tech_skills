# Module 1
## intro
- scenario: 3 developers change the same database, a hotfix is made straight in prod -> next deploy overwrites it
- fix: treat database code like app code

| without CI/CD | with CI/CD |
| --- | --- |
| scripts by email, run by hand | every object as a file in Git |
| errors found in production | build catches broken references |
| nobody knows prod's schema | drift detection |
| hard to roll back | same tested package to every environment |

```mermaid
flowchart LR
    A[.sql files in Git] -->|dotnet build| B[.dacpac]
    B -->|PR checks + tests| C{approved?}
    C -->|yes| D[dev] --> E[staging] --> F[production]
```

## what I'll learn
- [ ] create, build, validate SQL Database Projects (incl. SDK-style)
- [ ] source control + reference data with pre/post-deployment scripts
- [ ] branching, pull requests, conflict resolution
- [ ] detect schema drift (schema compare, SqlPackage)
- [ ] CI/CD pipelines with GitHub Actions + Azure DevOps (secrets, deployment controls)
- [ ] testing strategy: unit + integration tests

# Module 2
## [SQL database projects](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-database-projects)
- the database stored as files: each table, view, procedure, function = one `.sql` file containing its `CREATE` statement
- **declarative**: the files describe the desired END STATE ("Customers has these 5 columns"). at deploy time the tool compares that with the real database and generates the `ALTER`s itself
- vs **migration scripts** (imperative): you write each change step (`ALTER TABLE ADD ...`) and run them in order -> you must track which scripts each database already got

| | declarative (database project) | migration scripts |
| --- | --- | --- |
| you write | final `CREATE` of each object | each `ALTER` step |
| review a change | diff of one object file | read a new script |
| deploy to a DB in unknown state | works, diff is computed | risky, depends on which scripts already ran |
| complex data moves (split a column) | need pre/post-deployment scripts | natural, you write the steps |

- **build** compiles the project into a `.dacpac` (data-tier application package = a zip with the schema model):
  - validation: every reference must exist (a view selecting a column that doesn't exist = build error), T-SQL syntax checked against the TARGET SQL version
  - deployable artifact: one file that can be deployed to dev, test, prod

## original vs [SDK-style](https://learn.microsoft.com/en-us/sql/ssdt/sql-server-data-tools-sdk-style) projects

| | original | SDK-style |
| --- | --- | --- |
| built on | MSBuild on .NET Framework, SSDT in Visual Studio | `Microsoft.Build.Sql` SDK, VS Code SQL Database Projects extension (also VS) |
| platform | Windows only | cross-platform (.NET 8+) -> builds on Linux CI agents |
| referencing other databases | project or `.dacpac` files | NuGet packages |
| which files are in the project | every file listed in `.sqlproj` | all `.sql` files in the folder (globbing) -> drop a file in, it's included |

- new projects -> SDK-style
- converting old -> SDK-style: back up the project, keep a `.dacpac` from before, convert, build, compare the two `.dacpac`s (DacpacVerify, module 5) to prove nothing changed

## create, build, deploy
```
dotnet new sqlproj -n MyDatabaseProject          # new SDK-style project
dotnet build MyDatabaseProject.sqlproj           # -> bin/Debug/MyDatabaseProject.dacpac
dotnet tool install --global microsoft.sqlpackage

# publish: create the database, or update it to match the dacpac
sqlpackage /Action:Publish /SourceFile:bin/Debug/MyDatabaseProject.dacpac \
  /TargetConnectionString:"Server=myserver.database.windows.net;Database=mydb;Authentication=Active Directory Default"

# preview without changing anything
sqlpackage /Action:Script /SourceFile:bin/Debug/MyDatabaseProject.dacpac /TargetConnectionString:"..." /OutputPath:deploy-script.sql
sqlpackage /Action:DeployReport /SourceFile:bin/Debug/MyDatabaseProject.dacpac /TargetConnectionString:"..." /OutputPath:report.xml
```
```
-- Tables/Customers.sql : only the CREATE, never an ALTER
CREATE TABLE [dbo].[Customers]
(
    [CustomerID] INT NOT NULL PRIMARY KEY,
    [FirstName] NVARCHAR(50) NOT NULL,
    [LastName] NVARCHAR(50) NOT NULL,
    [Email] NVARCHAR(100) NULL
);
-- to add a column later: edit this CREATE, don't write ALTER TABLE
```
- build errors stop the build; warnings don't. optional code analysis rules flag bad practice (deprecated syntax, `SELECT *` in views)
- target platform is set in `.sqlproj` (e.g. `Sql140` = SQL Server 2017) -> using a feature that platform doesn't have (a 2025 vector function) fails the build -> catches "works on my Azure DB, fails on the customer's 2017 server"
- start from an existing database: schema compare (or `Extract`) imports all objects into an empty project

## [SqlPackage](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage) deploy behavior
- SqlPackage compares the `.dacpac` (desired) with the target (actual) and generates a script for the difference

| case | result |
| --- | --- |
| database doesn't exist | creates all objects in dependency order |
| existing database | only the `ALTER`/`CREATE`/`DROP` needed to match |
| same `.dacpac` deployed again | nothing to do (idempotent) -> safe to re-run a pipeline |
| many databases (one per tenant) | same `.dacpac` brings each one to the same schema, whatever version it was on |

- safety defaults: `BlockOnPossibleDataLoss=true` (stops if a change would lose data, e.g. dropping a column with data); objects in the database but not in the project are NOT dropped unless `DropObjectsNotInSource=true`

| action | output | use |
| --- | --- | --- |
| `Publish` | applies the changes | deploy |
| `Script` | the T-SQL it would run | review / approval |
| `DeployReport` | XML list of every create/alter/drop | automated checks in a pipeline |
| `Extract` | live database -> `.dacpac` or `.sql` files | start a project, detect drift |

# Module 3
## source control
- once the database is files, Git gives you history (who changed what, when, why), branches, reviews and rollback to any version
```
cd MyDatabaseProject
git init
git add .
git commit -m "Initial commit of database project"
```
- typical layout: folders by object type, scripts separated from schema objects
```
MyDatabaseProject/
├── MyDatabaseProject.sqlproj
├── Tables/
│   ├── Customers.sql
│   └── Orders.sql
├── Views/
│   └── vw_ActiveCustomers.sql
├── StoredProcedures/
│   └── usp_GetCustomerOrders.sql
├── Scripts/
│   ├── PostDeployment/
│   │   └── seed-data.sql
│   └── PreDeployment/
│       └── prep-db.sql
└── PostDeploy.sql
```
```
# .gitignore -> build output is not source, CI rebuilds the dacpac
bin/
obj/
*.dacpac
*.user
```

## reference data: [pre/post-deployment scripts](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/pre-post-deployment-scripts)
- the project describes schema, not data. but some data belongs with the schema: order status codes, lookup tables, country/region lists, default settings -> the app breaks without them
- pre/post-deployment scripts are plain T-SQL that SqlPackage runs around the generated deployment

```mermaid
flowchart LR
    P[pre-deployment script] --> D[generated schema changes from the dacpac diff] --> Q[post-deployment script]
```

| script | runs | typical use |
| --- | --- | --- |
| pre-deployment | before the schema changes | prepare data for a change the diff can't handle (copy data out of a column that will be dropped, fix rows that would break a new constraint) |
| post-deployment | after the schema changes | seed/refresh reference data, app defaults, move data into new columns |

- only ONE pre and ONE post script per project -> to keep files small, the main script includes others with SQLCMD `:r`
```
<ItemGroup>
    <PreDeploy Include="Scripts\PreDeployment\prep-db.sql" />
</ItemGroup>
<ItemGroup>
    <PostDeploy Include="PostDeploy.sql" />
</ItemGroup>

<!-- SDK-style globbing would compile every .sql as a schema object -> exclude the included files -->
<ItemGroup>
    <Build Remove="Scripts\PostDeployment\seed-statuses.sql" />
    <None Include="Scripts\PostDeployment\seed-statuses.sql" />
</ItemGroup>
```
```
-- PostDeploy.sql : just includes
:r .\Scripts\PostDeployment\seed-statuses.sql
:r .\Scripts\PostDeployment\seed-regions.sql
:r .\Scripts\PostDeployment\seed-app-settings.sql
```
- the post-deployment script runs on EVERY deployment, also the 50th -> it must be **idempotent** (same result however many times it runs). plain `INSERT` would fail on the 2nd run (duplicate key) -> use `MERGE` or `IF NOT EXISTS`
```
MERGE INTO [dbo].[OrderStatuses] AS target
USING (VALUES
    (1, N'Pending'), (2, N'Processing'), (3, N'Shipped'), (4, N'Delivered'), (5, N'Cancelled')
) AS source ([StatusID], [StatusName])
ON target.[StatusID] = source.[StatusID]
WHEN MATCHED THEN                                   -- exists -> keep it up to date
    UPDATE SET [StatusName] = source.[StatusName]
WHEN NOT MATCHED THEN                               -- new value -> add it
    INSERT ([StatusID], [StatusName]) VALUES (source.[StatusID], source.[StatusName]);
-- optional: WHEN NOT MATCHED BY SOURCE THEN DELETE -> remove values no longer in the list
```
- to see what's really packaged: rename `.dacpac` to `.zip` and open it (`predeploy.sql`, `postdeploy.sql` with `:r` already merged)

# Module 4
## feature branches
- each change is developed on its own branch -> merged into `main` through a pull request -> `main` always contains a deployable, reviewed schema
- because there's one file per object, a change is small and isolated: adding a column touches only `Tables/Customers.sql`
```
git checkout -b feature/add-customer-email
git add .
git commit -m "Add Email column to Customers table"
git push origin feature/add-customer-email
```

## pull requests
- the diff shows exactly which lines of which `CREATE` changed -> easier to review than a 500-line migration script
- what a reviewer checks for database changes:
  - does it break existing queries, views, procedures, or the app?
  - naming conventions
  - does reference data (post-deployment script) need updating?
  - can it lose data (dropping/narrowing a column) or need a data migration?
- the PR automatically triggers a CI build -> broken references and syntax errors are caught BEFORE merge, not after deploy

| platform | how to require a passing build on PRs |
| --- | --- |
| Azure DevOps | **Build Validation** branch policy on `main` |
| GitHub | workflow `on: pull_request` to `main` + required status check in branch protection |

## merge conflicts
- happen when two branches change the same lines of the same file, e.g. one adds `Phone` and the other adds `Address` to the same `CREATE TABLE`
```
git checkout feature/add-customer-phone
git pull origin main                        # conflict markers <<<<<<< ======= >>>>>>> appear
# edit the file: keep both columns, check commas/syntax
git add Tables/Customers.sql
git commit -m "Resolve merge conflict: include both Phone and Address columns"
dotnet build MyDatabaseProject.sqlproj      # always rebuild after a merge
```
- a clean text merge doesn't mean a valid schema: branch A renames a column, branch B adds a view using the old name -> Git sees no conflict, but the build fails -> that's why every merge is built
- keep branches short-lived -> less time to diverge -> fewer conflicts

# Module 5
## schema drift
- **drift** = the live database no longer matches the project in Git
- causes:
  - someone ran `ALTER` directly (emergency hotfix) and never added it to the project
  - monitoring tools / ORMs creating their own objects
  - a deployment that partly failed
- why it's dangerous: the next deployment makes the database match the project -> it can remove the hotfix (e.g. a `LoyaltyTier` column added in prod) or fail on data-loss protection in the middle of a release
- goal: find drift BEFORE deploying, then decide per difference: bring it into the project, or let the deployment remove it

## [schema comparison](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/schema-comparison)
- compare any two of: live database, project, `.dacpac`
  - database -> project = what changed in the database outside the workflow (drift)
  - project -> database = what the next deployment will do
- options: ignore whitespace, ignore column order, block on possible data loss...
- save the comparison settings as a `.scmp` file and commit it -> the whole team runs the same check
- you choose which differences to apply (import the hotfix index into the project, ignore the monitoring tool's temp table)

## automate drift detection
- idea: extract the live schema into the project folder as files -> if Git shows changed files, the database has drifted
```
# one file per object, same layout as the project
sqlpackage /Action:Extract /SourceConnectionString:"{connection string}" \
  /TargetFile:MyDatabaseProject /p:ExtractTarget=SchemaObjectType
git status --porcelain | wc -l     # changed files = drift (0 = in sync)
```
- run it in a clean checkout / temp folder: `Extract` overwrites files

## review before deploying
```
dotnet build MyProject.sqlproj
sqlpackage /Action:Script /SourceFile:bin/Debug/MyProject.dacpac /TargetConnectionString:"{cs}" /DeployScriptPath:Deployment.sql
sqlpackage /Action:DeployReport /SourceFile:bin/Debug/MyProject.dacpac /TargetConnectionString:"{cs}" /OutputPath:report.xml
```
- `Deployment.sql` = saved as a pipeline artifact -> an approver reads exactly what will run in production
- DeployReport lists operations `Create`, `Alter`, `Drop`, `TableDataMotion` (table rebuilt with data copied, slow on big tables) -> a pipeline step can fail or ask for approval when it sees `Drop` or data motion
```
<DeploymentReport xmlns="http://schemas.microsoft.com/sqlserver/dac/DeployReport/2012/02">
    <Alerts />
    <Operations>
        <Operation Name="Create">
            <Item Value="[dbo].[Products].[IX_Products_CategorySlug]" Type="SqlIndex" />
        </Operation>
        <Operation Name="Alter">
            <Item Value="[dbo].[Customers]" Type="SqlTable" />
        </Operation>
    </Operations>
</DeploymentReport>
```

## DacpacVerify
- compares two `.dacpac` files (not a database): objects, pre/post scripts, SQLCMD variables, references, properties
- use: prove an SSDT -> SDK-style conversion produced the same package; check that a pipeline built what you expected
```
dotnet tool install -g microsoft.dacpacverify
dacpacverify before.dacpac after.dacpac
```

| tool | compares | question it answers |
| --- | --- | --- |
| schema compare | project / dacpac / database, any pair | what's different, and apply selectively |
| SqlPackage Extract + git status | database vs project files | has prod drifted? (automatable) |
| SqlPackage Script / DeployReport | dacpac vs database | what will this deployment do? |
| DacpacVerify | dacpac vs dacpac | are two builds equivalent? |

# Module 6
## pipeline structure

| stage | does |
| --- | --- |
| build (CI) | on every push/PR: compile project -> `.dacpac`, run tests, publish as artifact |
| deploy (CD) | publish the SAME `.dacpac` to dev -> staging -> production, with approvals between |

- **build once, deploy everywhere**: production gets the exact file that was tested in staging -> no "rebuilt it and something changed"

```mermaid
flowchart LR
    G[push / PR] --> B[build: dotnet build + tests]
    B --> A[(artifact: .dacpac)]
    A --> D1[deploy dev]
    D1 --> D2[deploy staging]
    D2 --> AP{approval}
    AP --> D3[deploy production]
```

## GitHub Actions ([`azure/sql-action`](https://github.com/azure/sql-action))
- action that deploys `.dacpac`, `.sqlproj` (builds first) or plain `.sql` scripts; auth with SQL login, Entra ID, or service principal
- 2 jobs: `build` uploads the artifact, `deploy` downloads it -> build-once pattern
```
# .github/workflows/sql-deploy.yml
name: Build and Deploy SQL Project
on:
  push:
    branches: [main]

permissions:
  id-token: write        # lets the job request an OIDC token for azure/login
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Build SQL project
      run: dotnet build ./Database.sqlproj -o ./output
    - name: Upload dacpac artifact
      uses: actions/upload-artifact@v4
      with:
        name: dacpac
        path: ./output/Database.dacpac

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production                 # environment protection rules (reviewers) apply here
    steps:
    - uses: actions/download-artifact@v4
      with:
        name: dacpac
    - uses: azure/login@v2                  # OIDC: no client secret stored
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
    - uses: azure/sql-action@v2.3
      with:
        connection-string: ${{ secrets.AZURE_SQL_CONNECTION_STRING }}
        path: './Database.dacpac'
        action: 'publish'
```

## Azure DevOps ([`SqlAzureDacpacDeployment`](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/sql-azure-dacpac-deployment-v1))
- built-in task "Azure SQL Database deployment"; uses a **service connection** to the Azure subscription
- runs on Windows agents -> on Linux agents run `sqlpackage` in a script step instead
```
# azure-pipelines.yml
trigger:
  - main
pool:
  vmImage: 'windows-latest'
steps:
- task: DotNetCoreCLI@2
  inputs:
    command: 'build'
    projects: './Database.sqlproj'
    arguments: '-o $(Build.ArtifactStagingDirectory)'
- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: '$(Build.ArtifactStagingDirectory)/Database.dacpac'
    ArtifactName: 'dacpac'
- task: SqlAzureDacpacDeployment@1
  inputs:
    azureSubscription: 'your-service-connection'
    AuthenticationType: 'server'               # SQL login; also aadAuthenticationPassword / servicePrincipal / connectionString
    ServerName: 'your-server.database.windows.net'
    DatabaseName: 'your-database'
    SqlUsername: '$(SqlUser)'                  # secret pipeline variables
    SqlPassword: '$(SqlPassword)'
    deployType: 'DacpacTask'
    DeploymentAction: 'Publish'
    DacpacFile: '$(Build.ArtifactStagingDirectory)/Database.dacpac'

# Linux alternative: script step -> sqlpackage /Action:Publish ... /TargetConnectionString:"$(ConnectionString)"
```

## secrets management
- a connection string in YAML = a password in Git history forever -> never hardcode

| option | how | note |
| --- | --- | --- |
| GitHub repository secrets | Settings -> Secrets and variables -> Actions, used as `${{ secrets.NAME }}` | any workflow in the repo can read |
| GitHub environment secrets | defined on an environment (production) | only jobs targeting that environment can read -> prod secret protected by its approval rules |
| OIDC / workload identity federation | `azure/login` with client/tenant/subscription IDs, Azure trusts GitHub's token | no client secret to store or rotate |
| Azure Key Vault | Azure DevOps: Key Vault task / variable group linked to Key Vault; GitHub: `azure/login` then Azure CLI | central storage, rotation, audit |
| Azure DevOps secret variables / variable groups | marked secret -> masked in logs | |

- rotate credentials regularly (Key Vault + automation)

## deployment controls
- the goal: nothing reaches production without review, from the right branch, by the right pipeline

| control | platform | does |
| --- | --- | --- |
| environment protection rules | GitHub (Settings -> Environments) | required reviewers, wait timer, only allowed branches (only `main` can deploy to prod) |
| [branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies-overview) | Azure DevOps | min reviewers, build validation, all comments resolved, automatically included reviewers |
| branch protection / rulesets | GitHub | same idea: required reviews + status checks before merge |
| `CODEOWNERS` | GitHub (Azure DevOps: automatically included reviewers) | requests review from owners of changed paths; enforced only with "Require review from Code Owners" |
| branch control check | Azure DevOps service connections | the prod service connection can only be used by pipelines running from `main` |
| approvals and checks | Azure DevOps environments | a person must approve before the stage runs |

```
# .github/CODEOWNERS : DB team must review database changes
/Database/ @db-team
*.sql @db-team @dba-lead
```

# Module 7
## testing levels
- the build only proves the schema is consistent, not that the logic is right (a procedure can compile and still compute the wrong total)

| level | catches | speed / needs |
| --- | --- | --- |
| build validation (`dotnet build`) | syntax, broken references, wrong target platform | seconds, no database |
| unit tests | wrong logic in one procedure/function | fast, test database |
| integration tests | full scenarios across objects (procedure -> trigger -> view, sequences) | slowest, deployed database |

## [SQL Server unit tests](https://learn.microsoft.com/en-us/sql/ssdt/verifying-database-code-by-using-sql-server-unit-tests) (SSDT, Visual Studio)
- each test has 3 parts:
  - **pre-test**: insert the data the test needs
  - **test**: run the procedure, then a query whose result is checked
  - **post-test**: delete the test data -> next test starts clean
- create: SQL Server Object Explorer -> right-click procedure -> **Create Unit Tests** -> creates a C# test project -> set test connection -> tick **Automatically deploy the database project before unit tests are run** (tests always run against the current schema)

| test condition | passes when |
| --- | --- |
| Row Count | result has N rows |
| Scalar Value | a given cell equals a value |
| Expected Schema | columns and types match |
| Data Checksum | whole result matches a saved checksum |
| Empty / Not Empty ResultSet | no rows / some rows |
| Execution Time | finishes within a time limit |

```
-- pre-test: create a customer to order for
DECLARE @CustomerID INT;
INSERT INTO [Sales].[Customer] (CustomerName) VALUES (N'Test Customer');
SET @CustomerID = SCOPE_IDENTITY();

-- test: place an order of 100, then read the customer's year-to-date total
DECLARE @RC INT;
EXECUTE @RC = [Sales].[uspPlaceNewOrder] @CustomerID, 100, GETDATE(), 'O';
SELECT [YTDOrders] FROM [Sales].[Customer] WHERE [CustomerID] = @CustomerID;
-- condition: Scalar Value, row 1 col 1 = 100

-- post-test: remove test data
DELETE FROM [Sales].[Orders] WHERE [CustomerID] = @CustomerID;
DELETE FROM [Sales].[Customer] WHERE [CustomerID] = @CustomerID;
```

## negative tests
- test that the procedure FAILS when it should, e.g. cancelling an order that's already shipped must raise an error
- add an attribute to the generated `.cs` test method -> the test passes only if that error is raised; if the procedure silently succeeds, the test fails
```
[TestMethod()]
[ExpectedSqlException(Severity = 16, MatchFirstError = false, State = 1)]
public void Sales_uspCancelOrder_FilledOrder_Test()
```

## integration tests
- run against a dedicated test database, never production
- reset it to a known state before each run (redeploy + seed scripts) -> results are repeatable
- connection strings in config, not in tests -> same tests run on a laptop and in CI

## tests in CI/CD
```
# Azure DevOps
- task: VSTest@2
  inputs:
    testAssembly: '**\*Tests.dll'
    searchFolder: '$(System.DefaultWorkingDirectory)'

# GitHub Actions
- name: Run database unit tests
  run: dotnet test ./DatabaseTests/DatabaseTests.csproj
```
- a failing test fails the pipeline -> the change never reaches staging or production

## note
- `dotnet new sqlproj` / `dotnet build` work for SDK-style projects only
- lesson's `<PreDeploy Include="prep-db.sql" />` didn't match its folder layout -> `Scripts\PreDeployment\prep-db.sql`
- lesson's `MERGE` seed doesn't remove values deleted from the list -> add `WHEN NOT MATCHED BY SOURCE THEN DELETE` if needed (careful with foreign keys)
- schema compare UI shows Add / Change / Delete; DeployReport uses Create / Alter / Drop
- lesson implies SqlPackage always drops unknown objects -> by default it doesn't drop objects missing from the project (`DropObjectsNotInSource=false`) and blocks on data loss; a column missing from a table definition is still a drop that data-loss protection can block. either way drift must be handled before deploying
- GitHub OIDC needs `permissions: id-token: write`; lesson's workflow still uses a connection string secret -> OIDC only replaces the Azure login secret unless the connection string uses Entra auth
- `CODEOWNERS` only requests reviewers -> branch protection enforces it
- lesson's unit test had no post-test section -> added cleanup

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/implement-cicd-sql-database-projects/08-exercise-implement-cicd-sql-database-projects)

# Summary
- declarative project (`CREATE` per object) -> build -> `.dacpac` validated against the target platform; SDK-style (`Microsoft.Build.Sql`) for new work
- SqlPackage: Publish / Script / DeployReport / Extract; idempotent, safe defaults on data loss
- reference data in ONE post-deployment script, split with `:r`, idempotent with `MERGE`
- feature branch -> PR with build validation -> rebuild after every merge
- drift: schema compare (`.scmp`), Extract + git status, DeployReport before deploy, DacpacVerify for two dacpacs
- pipelines: build once deploy everywhere; `azure/sql-action`, `SqlAzureDacpacDeployment`; secrets in environments / Key Vault / OIDC; approvals, branch policies, code owners
- tests: unit tests with pre/test/post + conditions, negative tests, integration tests on a test DB, all in CI
- links
  - [SQL database projects](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-database-projects)
  - [get started](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/get-started)
  - [SDK-style SSDT](https://learn.microsoft.com/en-us/sql/ssdt/sql-server-data-tools-sdk-style)
  - [pre/post-deployment scripts](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/pre-post-deployment-scripts)
  - [schema comparison](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/schema-comparison)
  - [compare database and project](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/howto/compare-database-project)
  - [SQL projects automation](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-projects-automation)
  - [branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies-overview)
  - [SQL Server unit tests](https://learn.microsoft.com/en-us/sql/ssdt/verifying-database-code-by-using-sql-server-unit-tests)
  - [azure/sql-action](https://github.com/azure/sql-action)
  - [SqlAzureDacpacDeployment task](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/sql-azure-dacpac-deployment-v1)
