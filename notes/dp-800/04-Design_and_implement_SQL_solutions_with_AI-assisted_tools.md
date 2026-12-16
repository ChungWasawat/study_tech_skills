# Module 1
## intro
- scenario: database developer on an enterprise app using SQL Server, Azure SQL, Fabric
  - dozens of stored procedures, query tuning, follow team standards
  - normally -> hours of boilerplate, searching docs, reading query plans
- GitHub Copilot + Fabric Copilot -> AI assistants that understand database context
  - suggest complete queries from natural language
  - explain existing code
  - help diagnose performance issues
  - follow team coding standards via instruction files
- prerequisites: T-SQL experience, SSMS or VS Code, basic database concepts, GitHub account (Copilot subscription recommended)

## what I'll learn
- [ ] describe AI-assisted tools for Microsoft SQL platforms
- [ ] interpret security impact of AI-assisted tools
- [ ] enable GitHub Copilot and Fabric Copilot
- [ ] configure model and MCP tool options in chat
- [ ] create and configure GitHub Copilot instruction files
- [ ] connect to MCP server endpoints (SQL Server, Fabric lakehouse)

# Module 2
## AI-assisted development tools
- use LLMs -> read code context + database schema + natural language prompt -> suggestions

| tool | where | good for |
| --- | --- | --- |
| [GitHub Copilot](https://learn.microsoft.com/en-us/ssms/github-copilot/overview) | VS Code, Visual Studio, SSMS | code completion, T-SQL from schema, database questions |
| Fabric Copilot | Fabric workspace (portal) | explore data, generate queries, understand lakehouse structure |

- workflow: write prompt/code -> context sent to AI -> AI suggests -> review and accept

### key capabilities
- code completion: statements, column names, tables from the connected database
- natural language -> SQL
- explain code: unfamiliar procedures, complex queries
- query optimization suggestions based on best practices + schema
- error assistance: diagnose failed query, suggest fix

## tools per platform
| platform | AI assistant |
| --- | --- |
| SQL Server / Azure SQL Database | GitHub Copilot in SSMS and VS Code |
| Azure SQL Managed Instance | GitHub Copilot, same tools -> consistent with on-premises |
| SQL database in Fabric | Fabric Copilot in portal (quick exploration) + GitHub Copilot in IDE (heavy development) |

## [MCP](https://learn.microsoft.com/en-us/sql/mcp/) role
- Model Context Protocol -> AI assistant connects directly to data sources
- MCP server configured -> assistant can query real schema, sample data, metadata -> more accurate suggestions

## [responsible AI](https://learn.microsoft.com/en-us/azure/machine-learning/concept-responsible-ai)
- both tools have safeguards against harmful content
- ALWAYS review AI-generated code before running it, especially data changes or security -> you are responsible

# Module 3
## security impact of AI-assisted tools
- prompts + code context are sent to cloud AI models
- GitHub Copilot sends
  - code being written/edited
  - content of open editor files (context)
  - database schema when connected
  - natural language prompts
- Fabric Copilot -> similar data inside the workspace (metadata of lakehouses, warehouses, semantic models)
- lesson says: prompts/responses not used to train models, encrypted in transit and at rest

## organizational policy questions
| question | why it matters |
| --- | --- |
| data classification | PII, financial, healthcare -> some orgs restrict AI on sensitive data |
| compliance | does cloud AI fit regulations? |
| intellectual property | code/schema as trade secret -> shouldn't go to external AI |
| access controls | who gets AI tools -> align licenses with database permissions |

## GitHub Copilot security features
- content filtering -> avoids harmful patterns like SQL injection
- organization policies -> admins control which repos can use Copilot, block suggestions matching public code
- audit logging -> GitHub Enterprise Cloud tracks usage

## protect credentials and connection strings
- never paste credentials into prompts (no real passwords/keys in connection strings)
- connection info in environment variables, not hardcoded in files AI can read
- review AI code for secrets before committing
```
-- AVOID: hardcoded credentials in AI-visible files
-- CREATE LOGIN username WITH PASSWORD = 'actual_password';

-- RECOMMENDED: value injected at run time (sqlcmd variable)
-- CREATE LOGIN username WITH PASSWORD = $(password); --here
```

## review AI suggestions critically
- same security review as human code -> AI code = first draft
- permissions: `GRANT`/`REVOKE` follow least privilege
- dynamic SQL: parameterized with `sp_executesql` + parameters
- data exposure: `SELECT` in views/procedures doesn't return more than needed

## MCP server security
| area | practice |
| --- | --- |
| authentication | least privilege -> dedicated read-only account if AI only needs schema |
| network | private endpoints / VPN for sensitive environments |
| data sampling | some MCP configs send sample data -> check against data handling policy |

# Module 4
## prerequisites
| tool | needs |
| --- | --- |
| GitHub Copilot | GitHub account with Copilot (Individual, Business, Enterprise), VS Code / Visual Studio / SSMS 22+, internet |
| Fabric Copilot | Fabric capacity F2+ or Power BI Premium P1+, workspace permissions, Copilot enabled at tenant level by admin |

## [enable GitHub Copilot in SSMS](https://learn.microsoft.com/en-us/ssms/github-copilot/installation-state)
- SSMS 22+ has native support
- install: Visual Studio Installer -> SSMS -> Modify -> Workloads tab -> **AI Assistance** -> Modify
- status icon top-right: active / inactive / unavailable / not installed
- sign in: Copilot badge -> "Open Chat Window to Sign In" -> GitHub account with Copilot (or "Sign up for Copilot Free")
- many GitHub accounts -> use the one with an active subscription

## [enable GitHub Copilot in VS Code](https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/github-copilot/overview)
- extensions: GitHub Copilot + GitHub Copilot Chat -> sign in
- SQL work: SQL Server (`mssql`) extension -> connect in Connections view
- right-click connected database -> **Chat with this database** -> context-aware chat

## enable Fabric Copilot
- tenant level (Fabric administrator): Admin portal -> Tenant settings -> "Copilot and Azure OpenAI Service" -> enable **"Users can use Copilot and other features powered by Azure OpenAI"** -> choose security groups
- workspace experiences: Data Engineering (notebooks, pipelines), Data Warehouse (SQL queries, semantic models), Data Science (notebooks, experiments)
- Fabric SQL database: open in portal -> query editor -> Copilot button -> natural language or chat

## team setup
- same subscription level for everyone
- document approved uses (especially production changes)
- shared instruction files for coding standards

## verify setup
| tool | test |
| --- | --- |
| SSMS | connect -> Copilot Chat -> "What tables are in this database?" |
| VS Code | connect with MSSQL -> new `.sql` file -> Copilot Chat (`Ctrl+Alt+I`) -> `-- Get all customers from Seattle` |
| Fabric | SQL database -> Copilot -> "Describe the tables in this database" -> matches real schema? |
- no contextual suggestions -> check connection is active + account can read schema

# Module 5
## model selection
| model | strength |
| --- | --- |
| GPT | advanced reasoning -> complex T-SQL, database design |
| Claude | explaining code, detailed documentation |
| Gemini | available in some configurations |
- SSMS: Copilot Chat -> model dropdown at top
- VS Code: Copilot Chat (`Ctrl+Alt+I`) -> model picker
- complex optimization/design -> advanced model; quick completions -> faster model (lower latency)

## Model Context Protocol (MCP)
- open standard -> AI assistant connects to external data sources and tools
- not only editor code -> queries real schema, sample data, metadata in real time
- flow: GitHub Copilot <-> MCP Client <-> MCP server -> SQL database

| role | what |
| --- | --- |
| MCP host | AI app/environment (GitHub Copilot, Claude app) |
| MCP client | protocol client inside the host, connects to servers |
| MCP server | service exposing specific data sources or tools |

## [configure MCP in GitHub Copilot (VS Code)](https://learn.microsoft.com/en-us/azure/data-api-builder/mcp/quickstart-visual-studio-code)
- needs **Agent mode** -> Copilot can use external tools
  - Copilot Chat -> mode selector (Ask / Edit / Agent) -> Agent
- add server: `Ctrl+Shift+P` -> **MCP: Add Server** -> type HTTP or Stdio -> URL/config
- manage tools: Agent mode -> tools icon -> enable/disable tools per session

## MCP servers for SQL
| server | connects to |
| --- | --- |
| [SQL MCP Server](https://learn.microsoft.com/en-us/sql/mcp/) | connecting to SQL Server + Azure SQL, open source, built on Data API builder, exposes metadata securely |
| [Fabric MCP Server (data agents)](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-mcp-server) | enabling AI assistants to query lakehouses, warehouses, SQL databases in Fabric |
| Azure MCP Server | providinf broader Azure resources incl. databases |

to configure SQL MCP server in VS Code
1. create `.vscode` folder
2. create a file `mcp.json` in the folder
3. add this server configuration
```
// .vscode/mcp.json
{
  "servers": {
    "sql-server": {
      "type": "http",                          
      "url": "https://your-mcp-endpoint/mcp"
    }
  }
}
```
4. VS Code detects the file -> prompts to start server -> authenticate

## Configure MCP in Fabric Copilot

Fabric Copilot can already use your workspace resources. To use a data agent in external tools, publish it as an MCP server:

1. Create and configure a data agent in Fabric
2. Publish it
3. Open the agent's **Settings**, then the **Model Context Protocol** tab
4. Copy the MCP server URL
5. Add the URL to your MCP client (VS Code or another tool)

You can then use the same agent in Fabric and in your external tools.

## best practices
- start with defaults, then adjust based on experience, not all scenario needs advanced configuration
- match model to task
- limit MCP scope: schema only -> no all data read permission (least privilege)
- test after changing model/MCP settings
- MCP connects directly to databases -> check network policy + authentication

# Module 6
## [custom instruction files](https://learn.microsoft.com/en-us/visualstudio/ide/copilot-chat-context)
- markdown files Copilot reads automatically -> standards without repeating them in every prompt

| type | file | location | scope |
| --- | --- | --- | --- |
| repository instructions | `copilot-instructions.md` | `.github/` at repo root | everyone in the repo, auto-included |
| prompt files | `*.prompt.md` | `.github/prompts/` | reusable task prompts, run from chat |

```
.github/
├── copilot-instructions.md
└── prompts/
    └── create-procedure.prompt.md
```

## repository instruction file
- repo root -> create `.github` -> create `copilot-instructions.md` -> write markdown
```
# Project Guidelines for Copilot

## Database Development Standards

This project uses SQL Server 2022 with the following conventions:

### Naming Conventions
- Tables: PascalCase, singular (Customer, OrderDetail)
- Columns: PascalCase (FirstName, OrderDate)
- Stored procedures: usp_ActionEntity (usp_GetCustomerOrders)
- Views: vw_EntityName (vw_ActiveCustomers)
- Indexes: IX_TableName_ColumnName

### T-SQL Style
- Use explicit column lists in SELECT statements (avoid SELECT *)
- Always include schema prefix (dbo.TableName)
- Use ANSI JOIN syntax, not comma-separated tables
- Include error handling in all stored procedures
- Use TRY...CATCH blocks for data modification operations

### Security Requirements
- Never generate GRANT statements to public
- Use parameterized queries, never concatenate user input
- Avoid dynamic SQL when possible

### Performance Guidelines
- Suggest appropriate indexes when creating tables
- Prefer SET NOCOUNT ON in stored procedures
- Use EXISTS instead of COUNT for existence checks
```

## configure instruction settings
- VS Code: Settings (`Ctrl+,`) -> search "GitHub Copilot: Instructions" -> choose files to auto-include
- Visual Studio: Tools -> Options -> GitHub -> Copilot
- reference explicitly: `Ctrl+Shift+P` -> **Chat: Configure Instructions**

## reusable prompt files
- for: procedure templates, migration scripts, performance reviews, documentation
- `.github/prompts/` + file ending `.prompt.md`
```
# Create Stored Procedure

Generate a stored procedure with the following specifications:
- Procedure name: {{procedureName}}
- Purpose: {{description}}
- Parameters: {{parameters}}

Follow these requirements:
- Include TRY...CATCH error handling
- Add SET NOCOUNT ON at the beginning
- Include appropriate comments
- Follow our naming conventions (usp_ prefix)
- Use explicit transactions for data modifications
```

## team strategies
- centralized: master instruction file in a shared repo -> copy/link to project repos
- layered: organization-level general rules + repo-specific additions
- version control: track instruction changes in git
- review instruction files periodically

## best practices
| practice | example |
| --- | --- |
| be specific | exact naming pattern, not "use good naming" |
| provide examples | code snippet of preferred pattern (e.g. error handling template) |
| prioritize | most important rules first |
| test iteratively | try prompts, adjust wording |
| keep current | update when standards change |

Example of a specific, example-driven instruction:
```
## Error handling pattern

Always use this error handling pattern in stored procedures:

```sql
CREATE PROCEDURE dbo.usp_ExampleProcedure
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        BEGIN TRANSACTION;

        -- Procedure logic here

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        -- Log error details
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorSeverity INT = ERROR_SEVERITY();
        DECLARE @ErrorState INT = ERROR_STATE();

        RAISERROR(@ErrorMessage, @ErrorSeverity, @ErrorState);
    END CATCH;
END;
```

# Module 7
## connect to SQL Server MCP endpoints
- [SQL MCP Server](https://learn.microsoft.com/en-us/sql/mcp/) (open source, Data API builder)
  1. install + configure SQL MCP Server for the database
  2. enable MCP endpoint in its config
  3. note endpoint URL (usually ends with `/mcp`)
  4. [VS Code](https://learn.microsoft.com/en-us/azure/data-api-builder/mcp/quickstart-visual-studio-code) -> **MCP: Add Server**
- direct: MSSQL extension -> right-click database -> **Chat with this database** -> no separate MCP server needed

## connect to Azure SQL MCP endpoints
- same options as SQL Server, or **Azure MCP Server** extension: install -> sign in with Azure -> configure Azure SQL access -> Agent mode
- network: client IP in Azure SQL firewall, private endpoint must allow MCP traffic, service principal for automated/shared access
```
{
  "servers": {
    "azure-sql-mcp": {
      "type": "http",
      "url": "https://your-api-endpoint.azurewebsites.net/mcp",
      "headers": {
        "Authorization": "Bearer ${input:azure_token}"   //token from input, not hardcoded
      }
    }
  },
  "inputs": [
    {
      "id": "azure_token",
      "type": "promptString",
      "description": "Azure access token",
      "password": true                                   //hidden input
    }
  ]
}
```

## connect to Fabric lakehouse MCP endpoints
- Fabric MCP = **data agents** -> query lakehouses, warehouses, semantic models
  1. create data agent in workspace
  2. give the agent access to lakehouse/warehouse
  3. publish it
  4. Settings -> **Model Context Protocol** tab
  5. copy **MCP server URL** + tool description
 
Configuring VS Code to connect:
```
// .vscode/mcp.json
{
  "servers": {
    "fabric-lakehouse": {
      "type": "http",
      "url": "https://your-fabric-mcp-endpoint-url"
    }
  }
}
```
- VS Code -> Add Server -> sign in with Microsoft account -> server appears in tools
- alternative: [Microsoft Fabric MCP Server extension](https://marketplace.visualstudio.com/items?itemName=ms-fabric.vscode-fabric-mcp-server)
  - this simplifies configuration and provides better integration with Fabric workspaces (connected via VS code extension)

## authentication options
| method | best for |
| --- | --- |
| interactive (browser sign-in) | development |
| service principal (Entra ID app) | automation, shared environments |
| API keys | some servers -> store in env variables or VS Code input prompts |
- never put credentials in config files that get committed

## test MCP connections
- Agent mode -> tools icon -> servers show green status -> ask "What tables are available?" -> compare with real schema

| issue | likely cause | fix |
| --- | --- | --- |
| server not listed | JSON syntax error | validate `mcp.json` |
| authentication failed | expired credentials | re-authenticate / refresh token |
| connection timeout | network/firewall blocking | check firewall rules and network access |
| empty schema results | not enough permissions | check user's database permissions |

## best practices
- least privilege -> dedicated account, usually read-only schema access
- separate endpoints for dev/test/prod -> no AI on production during routine development
- monitor with logging for MCP server usage
- share MCP config via version control to control consistency
- learn on a dev/test database first

## note
- `$(password)` is a sqlcmd variable (text swapped in before the batch is sent), not a real parameter -> keeps the secret out of the file only if passed via `-v` or an env var (not `:setvar`); `CREATE LOGIN ... PASSWORD` needs a literal, so a `@variable` won't work without dynamic SQL
- prompt files in VS Code run with `/name` in chat (or the prompt picker); the lesson's `#` is the Visual Studio syntax. VS Code input variables are `${input:name}`; the lesson's `{{...}}` is just a placeholder
- MCP host = the app the user works in (VS Code with Copilot, SSMS, Claude Desktop), not the model
- `Ctrl+Alt+I` (Copilot Chat) is Windows/Linux; macOS is `Ctrl+Cmd+I`
- Fabric Copilot works on F2+ since 2025 (was F64+), so older material may say F64; Fabric Copilot *capacity* (shared billing) still needs F64
- instruction files guide Copilot but don't enforce rules -> still review generated code

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/design-implement-sql-solutions-ai-assisted-tools/8-exercise-design-implement-sql-solutions-ai-assisted-tools)

# Summary
- AI tools speed up T-SQL with suggestions, explanations, optimization ideas
- security: never expose credentials, always review generated code
- MCP gives AI the real schema -> more accurate than generic AI
- instruction files -> consistent AI behavior across the team
- links
  - [install GitHub Copilot in SSMS](https://learn.microsoft.com/en-us/ssms/github-copilot/installation-state)
  - [GitHub Copilot in VS Code (mssql)](https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/github-copilot/overview)
  - [SQL MCP servers in VS Code](https://learn.microsoft.com/en-us/azure/data-api-builder/mcp/quickstart-visual-studio-code)
  - [Fabric data agent as MCP server](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-mcp-server)
  - [responsible AI](https://learn.microsoft.com/en-us/azure/machine-learning/concept-responsible-ai)
