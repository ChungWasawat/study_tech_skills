# Module 1
## intro
- scenario: e-commerce on Azure SQL DB, 3 devs change schema (new product category table, order procedures, customer views)
  - no source control/CI/CD/testing -> changes collide
  - production hotfix drifts from dev -> next deployment overwrites it -> outage at peak
- manual deployments (emailed scripts, maintenance windows) -> slow, error-prone, hard to roll back, schema state not tracked
- SQL Database Projects + CI/CD = app-code discipline for database code: version every object, automate build/deploy, detect drift, test before production

## what I'll learn
- [ ] create, build, validate SQL Database Projects (incl. SDK-style)
- [ ] source control + reference data with pre/post-deployment scripts
- [ ] branching, pull requests, conflict resolution
- [ ] detect schema drift (schema compare, SqlPackage)
- [ ] CI/CD pipelines with GitHub Actions + Azure DevOps (secrets, deployment controls)
- [ ] testing strategy: unit + integration tests

# Module 2
## [SQL database projects](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-database-projects)
- database as files: each table/view/procedure/function = one `.sql` file with its `CREATE` (declared once)
- declarative: project = desired end state; tooling computes the diff at deploy (vs migration scripts = chain of `ALTER`s)
- build -> `.dacpac` (compiled schema model)
  - validation: references + T-SQL syntax checked against target SQL version
  - deployable artifact: one package for every environment

## original vs [SDK-style](https://learn.microsoft.com/en-us/sql/ssdt/sql-server-data-tools-sdk-style)
| | original | SDK-style |
| --- | --- | --- |
| built on | MSBuild (.NET Framework), SSDT in Visual Studio | `Microsoft.Build.Sql` SDK, VS Code SQL Database Projects extension |
| platform | Windows | cross-platform (.NET 8+) |
| database references | project/dacpac files | NuGet packages |
| file inclusion | each file listed in `.sqlproj` | default globbing (drop `.sql` in folder = included) |
- recommended for new projects: SDK-style
- converting: back up project + archive a `.dacpac` -> convert -> compare before/after `.dacpac`

## create, build, deploy
```
dotnet new sqlproj -n MyDatabaseProject          # create  --here
dotnet build MyDatabaseProject.sqlproj           # build -> bin/Debug/MyDatabaseProject.dacpac
dotnet tool install --global microsoft.sqlpackage

# publish (create or update database)
sqlpackage /Action:Publish /SourceFile:bin/Debug/MyDatabaseProject.dacpac \
  /TargetConnectionString:"Server=myserver.database.windows.net;Database=mydb;Authentication=Active Directory Default"

# preview before deploying
sqlpackage /Action:Script /SourceFile:bin/Debug/MyDatabaseProject.dacpac /TargetConnectionString:"..." /OutputPath:deploy-script.sql
sqlpackage /Action:DeployReport /SourceFile:bin/Debug/MyDatabaseProject.dacpac /TargetConnectionString:"..." /OutputPath:report.xml
```
```
-- Tables/Customers.sql
CREATE TABLE [dbo].[Customers]
(
    [CustomerID] INT NOT NULL PRIMARY KEY,
    [FirstName] NVARCHAR(50) NOT NULL,
    [LastName] NVARCHAR(50) NOT NULL,
    [Email] NVARCHAR(100) NULL
);
```
- build errors block, warnings don't; optional code analysis rules (deprecated syntax, `SELECT *` in views)
- target platform set in `.sqlproj` (e.g. Sql140 = SQL Server 2017 -> a 2025 vector function fails the build)
- existing database -> schema compare to import objects into an empty project

## [SqlPackage](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage) deploy behavior
| case | result |
| --- | --- |
| new database | creates objects in dependency order |
| existing database | diff `.dacpac` vs live schema -> only needed `ALTER`s |
| same `.dacpac` again | nothing changes (idempotent) |
| many databases | one `.dacpac` to all (multi-tenant upgrade) |

| action | output |
| --- | --- |
| `Publish` | applies changes |
| `Script` | T-SQL that would run |
| `DeployReport` | XML list of every CREATE/ALTER/DROP |
| `Extract` | live database -> `.dacpac` or files |

# Module 3
## source control
```
cd MyDatabaseProject
git init
git add .
git commit -m "Initial commit of database project"
```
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
# .gitignore -> build outputs, dacpac is rebuilt in CI
bin/
obj/
*.dacpac
*.user
```

## reference data: [pre/post-deployment scripts](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/pre-post-deployment-scripts)
- reference data (status codes, lookups, default config, regions) versioned with the schema
| script | runs | use |
| --- | --- | --- |
| pre-deployment | before deployment plan | drop constraints, migrate data before schema change |
| post-deployment | after deployment plan | seed lookup tables, reference data, app defaults |
- exactly ONE pre + ONE post script per project -> split into many files with SQLCMD `:r`
```
<ItemGroup>
    <PreDeploy Include="Scripts\PreDeployment\prep-db.sql" />
</ItemGroup>
<ItemGroup>
    <PostDeploy Include="PostDeploy.sql" />                 <!-- here -->
</ItemGroup>

<!-- included files must not compile as schema objects -->
<ItemGroup>
    <Build Remove="Scripts\PostDeployment\seed-statuses.sql" />
    <None Include="Scripts\PostDeployment\seed-statuses.sql" />
</ItemGroup>
```
```
-- PostDeploy.sql
:r .\Scripts\PostDeployment\seed-statuses.sql   --here
:r .\Scripts\PostDeployment\seed-regions.sql
:r .\Scripts\PostDeployment\seed-app-settings.sql
```
- post-deployment runs EVERY deployment -> must be idempotent -> `MERGE`, not `INSERT`
```
MERGE INTO [dbo].[OrderStatuses] AS target
USING (VALUES
    (1, N'Pending'), (2, N'Processing'), (3, N'Shipped'), (4, N'Delivered'), (5, N'Cancelled')
) AS source ([StatusID], [StatusName])
ON target.[StatusID] = source.[StatusID]
WHEN MATCHED THEN
    UPDATE SET [StatusName] = source.[StatusName]
WHEN NOT MATCHED THEN                                --here
    INSERT ([StatusID], [StatusName]) VALUES (source.[StatusID], source.[StatusName]);
```
- see combined scripts: rename `.dacpac` to `.zip` and extract

# Module 4
## feature branches
- one feature branch per change -> merge to `main` via pull request -> `main` always deployable
- one file per object -> adding a column touches only `Tables/Customers.sql`
```
git checkout -b feature/add-customer-email   --here
git add .
git commit -m "Add Email column to Customers table"
git push origin feature/add-customer-email
```

## pull requests
- diff shows exact T-SQL change (easier than a 500-line migration script)
- reviewer checklist
  - breaks existing queries/procedures?
  - naming conventions?
  - needs post-deployment script update?
  - data loss or data migration?
- PR triggers CI build -> catches broken references/syntax before merge

| platform | PR build check |
| --- | --- |
| Azure DevOps | **Build Validation** branch policy |
| GitHub | workflow on `pull_request` to `main` (+ required status check in branch protection) |

## merge conflicts
- two branches edit the same file (one adds `Phone`, one adds `Address` to `CREATE TABLE`)
```
git checkout feature/add-customer-phone
git pull origin main                        # conflict markers appear
# edit file -> keep both columns, valid syntax
git add Tables/Customers.sql
git commit -m "Resolve merge conflict: include both Phone and Address columns"
dotnet build MyDatabaseProject.sqlproj      --here always rebuild after merge
```
- clean text merge != valid schema (one branch renames column, another references old name) -> build catches it
- short-lived branches -> fewer conflicts

# Module 5
## schema drift
- live database != project definition
- causes: manual `ALTER` outside workflow, emergency hotfix never added to project, third-party tools/ORMs creating objects
- danger: deploy `.dacpac` -> SqlPackage drops objects it doesn't know (e.g. hotfix column `LoyaltyTier`)
- goal: detect drift early, before deployment

## [schema comparison](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/schema-comparison)
- compare any of: live database, project, `.dacpac`
- database -> project = find drift; project -> database = preview deployment
- options: ignore whitespace, ignore column order, block on possible data loss
- save settings as `.scmp` file -> commit for repeatable team checks
- choose which differences to import (keep hotfix index, skip monitoring tool's temp table)

## automate drift detection
```
# extract live schema as files (one per object) into the repo folder
sqlpackage /Action:Extract /SourceConnectionString:"{connection string}" \
  /TargetFile:MyDatabaseProject /p:ExtractTarget=SchemaObjectType   --here
git status --porcelain | wc -l     # number of changed files = drift
```

## review before deploying
```
dotnet build MyProject.sqlproj
sqlpackage /Action:Script /SourceFile:bin/Debug/MyProject.dacpac /TargetConnectionString:"{cs}" /DeployScriptPath:Deployment.sql
sqlpackage /Action:DeployReport /SourceFile:bin/Debug/MyProject.dacpac /TargetConnectionString:"{cs}" /OutputPath:report.xml
```
- `Deployment.sql` -> pipeline artifact for approval
- DeployReport operations: `Create`, `Alter`, `Drop`, `TableDataMotion` -> pipeline can alert on drops / data motion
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
- compare 2 `.dacpac` files: pre/post scripts, SQLCMD variables, references, properties, objects
- use: SSDT -> SDK-style conversion, validating pipeline output
```
dotnet tool install -g microsoft.dacpacverify
dacpacverify before.dacpac after.dacpac
```

# Module 6
## pipeline structure
| stage | does |
| --- | --- |
| build | compile project -> `.dacpac` artifact |
| deploy | publish SAME `.dacpac` to dev -> staging -> production |
- build once, deploy everywhere -> no "works in dev, breaks in prod"

## GitHub Actions ([`azure/sql-action`](https://github.com/azure/sql-action))
- supports `.dacpac`, `.sqlproj`, `.sql`; SQL auth, Entra ID, service principal
```
# .github/workflows/sql-deploy.yml
name: Build and Deploy SQL Project
on:
  push:
    branches: [main]

permissions:
  id-token: write        # needed for OIDC azure/login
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
    environment: production                 # here protection rules apply
    steps:
    - uses: actions/download-artifact@v4
      with:
        name: dacpac
    - uses: azure/login@v2                  # OIDC, no client secret
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
    - uses: azure/sql-action@v2.3           # here
      with:
        connection-string: ${{ secrets.AZURE_SQL_CONNECTION_STRING }}
        path: './Database.dacpac'
        action: 'publish'
```

## Azure DevOps ([`SqlAzureDacpacDeployment`](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/sql-azure-dacpac-deployment-v1))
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
- task: SqlAzureDacpacDeployment@1           # here
  inputs:
    azureSubscription: 'your-service-connection'
    AuthenticationType: 'server'
    ServerName: 'your-server.database.windows.net'
    DatabaseName: 'your-database'
    SqlUsername: '$(SqlUser)'                 # secret variables
    SqlPassword: '$(SqlPassword)'
    deployType: 'DacpacTask'
    DeploymentAction: 'Publish'
    DacpacFile: '$(Build.ArtifactStagingDirectory)/Database.dacpac'

# alternative on Linux agents: script step -> sqlpackage /Action:Publish ... /TargetConnectionString:"$(ConnectionString)"
```

## secrets management
- never hardcode connection strings in YAML
| option | how |
| --- | --- |
| GitHub repository secrets | Settings -> Secrets and variables -> Actions -> `${{ secrets.NAME }}` |
| GitHub environment secrets | only jobs targeting that environment (production) can read |
| OIDC (federated credentials) | `azure/login` with `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` -> no stored client secret |
| Azure Key Vault | Azure DevOps Key Vault task loads variables; GitHub -> `azure/login` + Azure CLI |
- rotate credentials regularly (Key Vault + Azure Functions can automate)

## deployment controls
| control | platform | does |
| --- | --- | --- |
| environment protection rules | GitHub (Settings -> Environments) | required reviewers, wait timer, deployment branches (only `main` -> prod) |
| [branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies-overview) | Azure DevOps | min reviewers, build validation, comment resolution, auto-included reviewers |
| branch protection / rulesets | GitHub | same idea as branch policies |
| `CODEOWNERS` | GitHub (auto reviewers in Azure DevOps) | assigns owners as reviewers (enforce with "Require review from Code Owners") |
| branch control checks | Azure DevOps service connections | prod credentials only for pipelines from `main` |
| approvals and checks | Azure DevOps environments | manual approval before stage runs |
```
# .github/CODEOWNERS
/Database/ @db-team
*.sql @db-team @dba-lead
```

# Module 7
## testing levels
| level | catches | cost |
| --- | --- | --- |
| build validation (`dotnet build`) | syntax, broken references | fast |
| unit tests | logic errors in single procedure/function | medium |
| integration tests | end-to-end scenarios on deployed database (sequences, triggers, views) | slowest, needs running DB |

## [SQL Server unit tests](https://learn.microsoft.com/en-us/sql/ssdt/verifying-database-code-by-using-sql-server-unit-tests) (SSDT, Visual Studio)
- structure: **pre-test** (setup data) -> **test** (run + query) -> **post-test** (cleanup)
- create: SQL Server Object Explorer -> right-click procedure -> **Create Unit Tests** -> C# test project -> test connection -> tick **Automatically deploy the database project before unit tests are run**

| test condition | checks |
| --- | --- |
| Row Count | number of rows |
| Scalar Value | one cell value |
| Expected Schema | column names + types |
| Data Checksum | whole result set checksum |
| Empty / Not Empty ResultSet | rows or no rows |
| Execution Time | runs within time limit |
```
-- pre-test
DECLARE @CustomerID INT;
INSERT INTO [Sales].[Customer] (CustomerName) VALUES (N'Test Customer');
SET @CustomerID = SCOPE_IDENTITY();

-- test
DECLARE @RC INT;
EXECUTE @RC = [Sales].[uspPlaceNewOrder] @CustomerID, 100, GETDATE(), 'O';
SELECT [YTDOrders] FROM [Sales].[Customer] WHERE [CustomerID] = @CustomerID; --here Scalar Value = 100

-- post-test
DELETE FROM [Sales].[Orders] WHERE [CustomerID] = @CustomerID;
DELETE FROM [Sales].[Customer] WHERE [CustomerID] = @CustomerID;
```

## negative tests
- procedure must FAIL on invalid input (cancel a shipped order) -> add attribute in generated `.cs`
```
[TestMethod()]
[ExpectedSqlException(Severity = 16, MatchFirstError = false, State = 1)]   // here
public void Sales_uspCancelOrder_FilledOrder_Test()
```
- passes only if the expected error is raised; silent success = fail

## integration tests
- dedicated test database, never production
- reset to known state before each run (post-deployment/cleanup scripts)
- connection strings in config -> same tests locally and in CI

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
- failing test stops the pipeline -> change never reaches staging/production

## note
- `dotnet build` / `dotnet new sqlproj` = SDK-style projects only
- lesson's `<PreDeploy Include="prep-db.sql" />` didn't match the folder path -> fixed to `Scripts\PreDeployment\prep-db.sql`
- `MERGE` in the post-deploy script doesn't delete rows removed from the list -> add `WHEN NOT MATCHED BY SOURCE THEN DELETE` if needed
- schema compare UI groups results as Add / Change / Delete; DeployReport uses Create / Alter / Drop
- run the extract drift check in a clean folder -> `Extract` overwrites files
- GitHub OIDC needs `permissions: id-token: write` (added above); lesson's workflow still uses a connection string secret -> OIDC only replaces the Azure login secret unless you use Entra auth in the connection string
- `CODEOWNERS` only assigns reviewers -> enforcement comes from branch protection
- lesson's unit test example had no post-test section -> added cleanup

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/implement-cicd-sql-database-projects/08-exercise-implement-cicd-sql-database-projects)

# Summary
- declarative `.sql` files -> `.dacpac` -> validated against target platform (SDK-style `Microsoft.Build.Sql`)
- Git + pre/post-deployment scripts with `:r` for reference data
- feature branches, PR diffs, resolve conflicts per object, rebuild after merge
- drift: schema compare, SqlPackage Extract, DeployReport/Script before deploying
- pipelines: `azure/sql-action`, `SqlAzureDacpacDeployment`, secrets/Key Vault, approvals, branch policies, code owners
- testing: unit tests with conditions, negative tests, run in CI/CD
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
