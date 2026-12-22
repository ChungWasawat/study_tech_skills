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
## lesson flow

```mermaid
flowchart LR
    A[".sqlproj + .sql files<br/>(the project)"] -->|dotnet build| B[".dacpac<br/>(desired schema)"]
    B -->|Script / DeployReport| C["preview<br/>.sql / .xml"]
    B -->|Publish| D[("database")]
    D -.->|Extract| E[".dacpac (default)<br/>.sql files or SQL project"]
    E -.->|start a project| A
    D -.->|DriftReport<br/>registered DB only| F["drift .xml"]
```

| step | you run | you get |
| --- | --- | --- |
| 1 setup | install .NET SDK, templates, SqlPackage | tools ready |
| 2 create | `dotnet new sqlproj` | project (`.sqlproj`) |
| 3 add objects | write `CREATE` files | `.sql` files = desired schema |
| 4 build | `dotnet build` | `.dacpac` (checked schema) |
| 5 preview | `Script` or `DeployReport` | `.sql` or `.xml`, database unchanged |
| 6 publish | `Publish` | schema changes applied according to publish settings |

## [SQL database projects](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-database-projects)
- problem: manual changes on each database -> dev, test, prod drift apart
- a database project = database schema stored as files, typically one `.sql` file per object with its `CREATE`
- **declarative**: files describe the END STATE. the tool compares it with the target and generates the required changes
- **migration scripts** (imperative): you write the changes step by step and track which scripts each database ran

| | declarative (database project) | migration scripts |
| --- | --- | --- |
| you write | final definition of each object | each change step |
| review a change | diff of an object file | read a new script |
| deploy to a DB in unknown state | diff is computed, but can still fail (data loss block, conflicts) | depends on migration history |
| complex data moves (split a column) | may need pre/post-deployment scripts or staged deployments | natural, you write the steps |

## original vs SDK-style projects
- why it matters: the project type decides where you can build -> CI agents are often Linux

| | original | SDK-style |
| --- | --- | --- |
| built on | MSBuild on .NET Framework, SSDT in Visual Studio | `Microsoft.Build.Sql` SDK (VS Code extension, VS 2022 preview) |
| platform | Windows only | cross-platform (.NET 8+) |
| reference other databases | project or `.dacpac` references | project, `.dacpac` and NuGet package references(database dependency follows the same pattern) |
| which files are included | files explicitly listed in `.sqlproj` | `.sql` files in the folder and subfolders by default (globbing), exclusions allowed |

- new projects -> SDK-style recommended
- VS Code supports SDK-style, VS 2022 supports it in preview, VS 2026 currently supports original projects only
- existing project -> SDK style = 1. back up project file 2. archive `.dacpac` 3. modify `.sqlproj` (converting to SDK style) 4. compare before and after `.dacpac`

## step 1: setup
- install once per development environment / CI agent
- commands below use Bash (`\` for line continuation)

```bash
# prerequisite: install a compatible .NET SDK (8 or 10)
dotnet --version

dotnet new install Microsoft.Build.Sql.Templates     # adds the "sqlproj" template
dotnet tool install --global Microsoft.SqlPackage    # adds the sqlpackage command
```

## step 2: create the project + [target platform](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/target-platform)

```bash
dotnet new sqlproj -n MyDatabaseProject -o MyDatabaseProject        # get .sqlproj
# -n = project name, -o = output folder
cd MyDatabaseProject
```

- target platform (DSP) = which SQL engine the project targets. set in `.sqlproj`:

```xml
<PropertyGroup>
  <!-- SqlAzureV12 = Azure SQL Database, Sql160 = SQL Server 2022 -->
  <DSP>Microsoft.Data.Tools.Schema.Sql.SqlAzureV12DatabaseSchemaProvider</DSP>
</PropertyGroup>
```

- build: checks T-SQL syntax and supported features against this engine -> catches many compatibility problems early
- deploy: checks platform compatibility with the target DB -> incompatible platforms block deployment by default
- `/p:AllowIncompatiblePlatform=True` overrides this check, but doesn't make unsupported features work
- a clean build does NOT guarantee deployment success (permissions, existing data, target state)

| target | SQL engine |
| --- | --- |
| `Sql150` | SQL Server 2019 |
| `Sql160` | SQL Server 2022 |
| `Sql170` | SQL Server 2025 |
| `SqlAzureV12` | Azure SQL Database |

## step 3: add objects
- normally one `.sql` file per object, written as the desired `CREATE`
- default globbing pattern picks `.sql` files up automatically

```sql
-- Tables/Customers.sql
-- to add a column later: edit this CREATE, deploy generates the ALTER
CREATE TABLE [dbo].[Customers]
(
    [CustomerID] INT NOT NULL PRIMARY KEY,
    [FirstName] NVARCHAR(50) NOT NULL,
    [LastName] NVARCHAR(50) NOT NULL,
    [Email] NVARCHAR(100) NULL
);
```

- data changes / complex moves -> [pre/post-deployment scripts](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/pre-post-deployment-scripts)
  - pre-deployment -> runs before schema changes, after the deployment plan is calculated
  - post-deployment -> runs after schema changes
  - included in the `.dacpac`, but not validated as part of the schema model
  - run on every deployment by default -> make them safe to rerun (idempotent, e.g. `IF NOT EXISTS`)

## step 4: build -> `.dacpac`

```bash
dotnet build    # checks schema, creates bin/Debug/MyDatabaseProject.dacpac
```

- `.dacpac` = database schema package -> same file can go to dev, test, prod
- build checks:
  - syntax and supported features against the target platform (step 2)
  - object and column references -> unresolved references give warnings or errors
- errors stop the build, warnings don't by default
- optional SQL code analysis flags bad practices (e.g. `SELECT *` in views, deprecated join syntax)

## step 5: preview (database unchanged)
- why: review planned changes before deployment -> approval gate in a pipeline
- for existing database: process to build project via `.dacpac` is idempotent, so it generates `ALTER` statements to close 
- for new database, use `sqlpackage` to navigate object dependency and create each object in the correct order

```bash
# Active Directory Default requires an available Microsoft Entra credential
# e.g. sign in through Azure CLI using az login
CONNECTION_STRING="Server=myserver.database.windows.net;Database=mydb;Authentication=Active Directory Default;Encrypt=True"

# output folder OUTSIDE the project -> globbing won't include generated .sql files
mkdir -p ../deploy
```

### [Script](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-script) -> `.sql`

```bash
# generates the deployment T-SQL based on the current target -> human review
sqlpackage /Action:Script \
  /SourceFile:bin/Debug/MyDatabaseProject.dacpac \
  /TargetConnectionString:"$CONNECTION_STRING" \
  /OutputPath:../deploy/deploy-script.sql
```

### [DeployReport](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-deploy-drift-report) -> `.xml`

```bash
# structured report of planned changes and warnings
# pipeline can check it automatically (e.g. fail on drops)
sqlpackage /Action:DeployReport \
  /SourceFile:bin/Debug/MyDatabaseProject.dacpac \
  /TargetConnectionString:"$CONNECTION_STRING" \
  /OutputPath:../deploy/report.xml
```

- use the same deployment settings for Script, DeployReport and Publish
- preview doesn't lock the deployment plan -> changes to the target can affect the actual deployment

**end of lesson2**

## step 6: [publish](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-publish) -> apply changes

```bash
# compares desired (.dacpac) vs actual (target) again and applies the difference
# if the target changed after preview, the new plan may differ
sqlpackage /Action:Publish \
  /SourceFile:bin/Debug/MyDatabaseProject.dacpac \
  /TargetConnectionString:"$CONNECTION_STRING"
```

| case | result |
| --- | --- |
| database doesn't exist | creates the database and objects if permissions allow |
| existing database | applies required schema changes according to publish settings |
| same `.dacpac`, target unchanged | normally no schema changes, but pre/post scripts still run by default |
| many databases (one per tenant) | each compared and deployed independently |

### important publish properties

| property | default | meaning |
| --- | --- | --- |
| `BlockOnPossibleDataLoss` | `True` | blocks changes detected as possible data loss |
| `DropObjectsNotInSource` | `False` | generally keeps extra objects that exist only in the target |
| `AllowIncompatiblePlatform` | `False` | blocks incompatible target platforms |

```bash
# override defaults using /p:PropertyName=Value
# example: remove eligible target-only objects
# /p:DropObjectsNotInSource=True
```

- `BlockOnPossibleDataLoss=True` doesn't guarantee complete protection -> review the preview
- `DropObjectsNotInSource=False` means the target can still contain extra objects after publishing

## start from an existing database: [Extract](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-extract)
- problem: the database already exists, but there's no project yet
- Extract reads the live database schema -> `.dacpac`, `.sql` files or a SQL project
- schema only by default

```bash
# default -> one .dacpac
sqlpackage /Action:Extract \
  /SourceConnectionString:"$CONNECTION_STRING" \
  /TargetFile:../MyDatabase.dacpac

# individual .sql files organized by schema and object type
sqlpackage /Action:Extract \
  /SourceConnectionString:"$CONNECTION_STRING" \
  /TargetFile:../MyDatabaseFiles \
  /p:ExtractTarget=SchemaObjectType

# complete SQL project -> .sqlproj + individual .sql files
sqlpackage /Action:Extract \
  /SourceConnectionString:"$CONNECTION_STRING" \
  /TargetFile:../ExtractedProject \
  /p:ExtractTarget=SqlProject

# keep extracted files outside the existing project to avoid duplicate objects
```

## section note
### which action does what

| action | input | output | changes the database? |
| --- | --- | --- | --- |
| `dotnet build` | `.sqlproj` + `.sql` files | `.dacpac` | no |
| `Script` | `.dacpac` + target | `.sql` (deployment script) | no |
| `DeployReport` | `.dacpac` + target | `.xml` (planned changes) | no |
| `Publish` | `.dacpac` + target | applies changes | yes, if needed |
| `Extract` | live database | `.dacpac` (default), `.sql` files or SQL project | no |
| `DriftReport` | registered database | `.xml` (changes since DAC registration) | no |

### DeployReport vs DriftReport vs Extract

- **DeployReport** -> what changes are planned if I publish?
- **DriftReport** -> what changed in the database since DAC registration? requires a registered DAC baseline
- **Extract** -> what does the database schema look like now?

### terminology

| term | meaning |
| --- | --- |
| DSP | Database Schema Provider, defines the target platform |
| DAC | Data-tier Application |
| DacFx | Data-tier Application Framework, underlying technology for schema build and deployment |
| `.sqlproj` | SQL project configuration |
| `.dacpac` | compiled database schema package |
| globbing | automatically include files matching a pattern |
| idempotent | safe to repeat with the same intended result |
| schema drift | difference between the expected and actual database schema |

# Module 3
## source control
- once the database is files (`.sql`, `.sqlproj`), Git gives you history (who changed what, when, why), branches, reviews and rollback to any version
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
# .gitignore -> build output is not source, CI rebuilds the dacpac every CI/CD build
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

- only ONE pre and ONE post script per project (`.sqlproj`) -> to keep files small, the main script includes others with SQLCMD `:r`
```XML
<ItemGroup>
    <PreDeploy Include="Scripts\PreDeployment\prep-db.sql" />
</ItemGroup>
<ItemGroup>
    <PostDeploy Include="PostDeploy.sql" />
</ItemGroup>

<!-- SDK-style globbing would compile every .sql as a schema object -> exclude the included files (build remove=prevent compilation, none include=keep the file visible in the project -->
<ItemGroup>
    <Build Remove="Scripts\PostDeployment\seed-statuses.sql" />
    <None Include="Scripts\PostDeployment\seed-statuses.sql" />
</ItemGroup>
```
```
-- PostDeploy.sql : just copy files into the project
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
  - monitoring tools / ORMs (Object-relational mapping) creating their own objects
  - manual changes outside the normal workflow
- why it's dangerous: the next deployment (`.dacpac`) makes the database match the project -> it can remove the hotfix (e.g. a `LoyaltyTier` column added in prod) or fail on data-loss protection in the middle of a release
- goal: find drift BEFORE deploying, then decide per difference: bring it into the project, or let the deployment remove it

## [schema comparison](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/schema-comparison)
- compare any two of: live database, project, `.dacpac`
  - database -> project = what changed in the database outside the workflow (drift)
  - project -> database = what the next deployment will do
- schema comparison options: ignore whitespace, ignore column order, block on possible data loss...
- save the comparison settings (source, target, comparison options, excluded object type) as a `.scmp` file and commit it -> the whole team runs the same check
- you choose which differences to apply 
  - graphical interface in visual studio and visual studio code lets you cherry-pick: (import the hotfix index into the project, ignore the monitoring tool's temp table)

## automate drift detection
- idea: extract the live schema into the project folder as files -> if Git shows changed files, the database has drifted
```
# one file per object, same layout as the project (pull live schema into files)
sqlpackage /Action:Extract /SourceConnectionString:"{connection string}" \
  /TargetFile:MyDatabaseProject /p:ExtractTarget=SchemaObjectType
git status --porcelain | wc -l     # changed files = drift (0 = in sync)
```
- run it in a clean checkout / temp folder: `Extract` overwrites files

## review before deploying
```Bash
# deployment script
dotnet build MyProject.sqlproj
sqlpackage /Action:Script /SourceFile:bin/Debug/MyProject.dacpac /TargetConnectionString:"{cs}" /DeployScriptPath:Deployment.sql
# deployment report
sqlpackage /Action:DeployReport /SourceFile:bin/Debug/MyProject.dacpac /TargetConnectionString:"{cs}" /OutputPath:report.xml
```
- `Deployment.sql` = saved as a pipeline artifact -> an approver reads exactly what will run in production
  - see every `ALTER`, `CREATE`, `DROP` that deployment would execute
- DeployReport lists operations `Create`, `Alter`, `Drop`, `TableDataMotion` (table rebuilt with data copied, slow on big tables) -> a pipeline step (after parsing XML in) can fail or ask for approval when it sees `Drop` or data motion (high impact events)
```XML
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
- compares two `.dacpac` files and reports differences (not a database): database objects, pre/post scripts, SQLCMD variables, database references, properties
- use: prove an SSDT -SQL Server Data Tools -> SDK-style conversion produced the same package; check that a pipeline built expected artifact
```Bash
dotnet tool install -g microsoft.dacpacverify
dacpacverify before.dacpac after.dacpac
```

| tool | compares | question it answers |
| --- | --- | --- |
| schema compare | project / dacpac / database, any pair | what's different, and apply selectively |
| SqlPackage Extract (pull) + git status | database vs project files | has prod drifted? (automatable) |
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
- githubs actions workflows -> `github/workflows/` as YAML
- `azure/sql-action` in Azure SQL DB
  - action that deploys `.dacpac`, `.sqlproj` (builds first) or plain `.sql` scripts; auth with SQL login, Entra ID, or service principal
- 2 jobs: `build` uploads the artifact, `deploy` downloads it -> build-once pattern
```
# .github/workflows/sql-deploy.yml
name: Build and Deploy SQL Project
on:
  push:
    branches: [main]

permissions:
  id-token: write        # lets the job request an OIDC token for azure/login?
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
    - name: Download dacpac artifact
      uses: actions/download-artifact@v4
      with:
        name: dacpac
    - name: Install SqlPackage
      run: dotnet tool install --global Microsoft.SqlPackage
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

# Linux alternative: script step - install and use SqlPackage directly
steps:
- script: dotnet tool install --global microsoft.sqlpackage
  displayName: 'Install SqlPackage'

- script: |
    sqlpackage /Action:Publish \
      /SourceFile:$(Build.ArtifactStagingDirectory)/Database.dacpac \
      /TargetConnectionString:"$(ConnectionString)"
  displayName: 'Deploy database'
```

## secrets management
- Both GitHub Actions and Azure DevOps, needs a connection credentials in YAML. using a password in Git -> its history exist forever so never hardcode

| option | how | note |
| --- | --- | --- |
| GitHub repository secrets | Settings -> Secrets and variables -> Actions -> New repository secret, used as `${{ secrets.NAME }}` | any workflow in the repo can read |
| GitHub environment secrets | defined on an environment (production) | only jobs targeting that environment can read -> prod secret protected by its approval rules |
| OpenID Connect -OIDC / workload identity federation | `azure/login` with client/tenant/subscription IDs, Azure trusts GitHub's token | no client secret to store or rotate |
| Azure Key Vault | Azure DevOps: Key Vault task / variable group linked to Key Vault; GitHub: `azure/login` then Azure CLI | central storage, rotation, audit |
| Azure DevOps secret variables / variable groups | marked secret -> masked in logs | |

- rotate credentials regularly (Key Vault + automation)

## deployment controls
- the goal: nothing reaches production without review, from the right branch, by the right pipeline

| control | platform | does |
| --- | --- | --- |
| environment protection rules | GitHub (Settings -> Environments), Azure DevOps | need these before production: required reviewers, wait timer (delay between approval and execution), only allowed branches (only `main` can deploy to prod) |
| [branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies-overview) | Azure DevOps | need these before production: min reviewers, build validation, all comments resolved, automatically included reviewers |
| branch protection / rulesets | GitHub | same idea: required reviews + status checks before merge |
| `CODEOWNERS` | GitHub (Azure DevOps: automatically included reviewers policy) | need these: requests review from members of `db-team` of changed paths; enforced only with "Require review from Code Owners" |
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

## [SQL Server unit tests](https://learn.microsoft.com/en-us/sql/ssdt/verifying-database-code-by-using-sql-server-unit-tests) (SQL Server Data Tools -SSDT in Visual Studio)
- each test has 3 parts:
  - **pre-test**: set up the data the test needs, clear leftover data from previous run
  - **test**: run the procedure, then a query whose result is checked
  - **post-test**: delete the test data -> next test starts clean

### Unit testing
- create with SQL server in visual studio:
  -> SQL Server Object Explorer
  -> right-click procedure
  -> **Create Unit Tests**
  -> creates a C# test project
  -> set test connection
  -> tick **Automatically deploy the database project before unit tests are run** (tests always run against the current schema)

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
- open `.cs` in Solution Explorer 
- test that the procedure FAILS when it should, e.g. cancelling an order that's already shipped must raise an error
- add an attribute to the generated `.cs` test method -> the test passes only if that error is raised; if the procedure silently succeeds, the test fails
```
[TestMethod()]
[ExpectedSqlException(Severity = 16, MatchFirstError = false, State = 1)]
public void Sales_uspCancelOrder_FilledOrder_Test()
```

## integration tests
- run against a dedicated test database, never production
  - questions:
    - Does a sequence of stored procedure calls leave the database in the expected state?
    - Do triggers fire correctly when data arrives through the application layer?
    - Do views return accurate results after a series of related table changes?
- reset it to a known state before each run (redeploy + seed scripts) -> results are repeatable
- connection strings in config, not in tests -> same tests run on a laptop and in CI
  - test database needs to be in test environment
    - isolate test from production
    - reset to a known state
    - externalize connection string: CI pipeline can find the configuration files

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
