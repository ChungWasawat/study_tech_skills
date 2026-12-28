# Module 1
## intro
- apps call HTTP APIs, not SQL -> Data API builder (DAB) makes REST + GraphQL APIs from one config file, no code

```mermaid
flowchart LR
    C[web / mobile app] -->|REST or GraphQL| D[Data API builder]
    D --> S[(Azure SQL)]
    D -.telemetry.-> M[Application Insights]
    S -.data changes.-> E[CDC / Functions / Event Hubs]
```

| part | module |
| --- | --- |
| config file, entities, REST, GraphQL | 2, 3, 4 |
| host it in Azure | 5 |
| monitor it | 6 |
| react to data changes | 7 |

## what I'll learn
- [ ] create DAB configuration files
- [ ] define entities: field mappings, caching, pagination, filtering
- [ ] configure REST and GraphQL endpoints
- [ ] expose views + stored procedures, GraphQL relationships
- [ ] deploy DAB to Container Apps, App Service, Static Web Apps
- [ ] Azure Monitor + Application Insights for API observability
- [ ] handle data changes with CDC, Azure Functions, Change Event Streaming

# Module 2
## DAB configuration file
- [DAB](https://learn.microsoft.com/en-us/azure/data-api-builder/overview) = open-source, cross-platform engine (runs as a container or a .NET tool); works with SQL Server, Azure SQL, Fabric SQL (and other databases)
- everything is in `dab-config.json`. 4 top-level sections:

| section | what it controls |
| --- | --- |
| `$schema` | JSON schema URL -> editor validation + IntelliSense (use the version matching your DAB) |
| `data-source` | which database type, connection string, options |
| `runtime` | global API settings: REST / GraphQL on/off and paths, host (CORS, authentication, mode), cache |
| `entities` | the database objects exposed and who can do what with them |

```
{
  "$schema": "https://github.com/Azure/data-api-builder/releases/download/v1.1.7/dab.draft.schema.json",
  "data-source": {
    "database-type": "mssql",                                       // SQL Server, Azure SQL, Fabric SQL
    "connection-string": "@env('DATABASE_CONNECTION_STRING')",    // read from env variable, no secret in the file
    "options": { "set-session-context": true }                      // sends the caller's token claims to SESSION_CONTEXT() -> RLS / audit can use them
  },
  "runtime": {
    "rest": { "enabled": true, "path": "/api", "request-body-strict": true },   // strict = reject unknown fields in the body
    "graphql": { "enabled": true, "path": "/graphql", "allow-introspection": true },
    "host": {
      "cors": { "origins": ["https://myapp.azurewebsites.net"], "allow-credentials": true },
      "authentication": { "provider": "StaticWebApps" },
      "mode": "production"              //production or development(detailed errors + Swagger/GraphQL UI)
    },
    "cache": { "enabled": true, "ttl-seconds": 5 }
  },
  "entities": {}
}
```
- URLs: REST `/api/<EntityName>`, GraphQL single endpoint `/graphql`
- `allow-introspection` = clients can download the GraphQL schema (all types and fields). useful in dev tools, turn off in production
- CORS = which browser origins (websites) can call the API from JavaScript
- `set-session-context` is how DAB passes the real end user to SQL(for stored procedures and functions): DAB connects with ONE identity, so without it the database can't tell users apart

## [DAB CLI](https://learn.microsoft.com/en-us/azure/data-api-builder/reference-command-line-interface)
- you can write the JSON by hand, but the CLI generates valid config
```
dab init --database-type mssql --connection-string "@env('DATABASE_CONNECTION_STRING')" --host-mode development  # creates dab-config.json
dab add Product --source dbo.Products --permissions "anonymous:read"   # adds an entity
dab start --config dab-config.production.json                          # runs the API locally
```
- the config goes into source control, connection strings never do -> `@env()` + secrets from Key Vault / pipeline
- multiple environments: base `dab-config.json` + `dab-config.development.json` / `.staging.json` / `.production.json`; the environment file overrides values of the base (chosen by `DAB_ENVIRONMENT`)

# Module 3
## entities
- an entity = one exposed database object. its name becomes the API name: REST `/api/Product`, GraphQL `product` (one) / `products` (list)

| source type | what the API can do | note |
| --- | --- | --- |
| `table` | full CRUD (read, create, update, delete) | key detected from the primary key |
| `view` | usually read only | must declare `key-fields` |
| `stored-procedure` | execute | for custom logic and complex queries |

- `mappings` rename columns in the API only (database unchanged) -> hide ugly or internal names, give the API a stable contract even if columns are renamed later
```
"entities": {
  "Product": {
    "source": { "object": "dbo.Products", "type": "table" },
    "mappings": {
      "ProductID": "id",
      "ProductName": "name",
      "UnitPrice": "price",
      "UnitsInStock": "stockQuantity"
    },
    "permissions": [ { "role": "anonymous", "actions": ["read"] } ]
  }
}
```
- once mapped, clients must use the API names (`price`, not `UnitPrice`) in filters, sorting and mutations

## [caching](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/cache/level-1)
- DAB can keep query results in memory for a time-to-live (TTL) -> repeated identical requests don't hit the database
- configure caching at both the global level (in the runtime section) and per-entity for fine-grained control
  - global level: set globally (`runtime.cache`) and turned on
  - per-entity: tuned per entity(REST, GRAPHQL)
- TTL choice = how stale may the data be?

| data | TTL | reason |
| --- | --- | --- |
| product catalog | longer (minutes) | changes rarely, read a lot |
| inventory / prices during a sale | short or off | stale stock = overselling |
| per-user data | careful | cache key is the request, make sure users can't get each other's results |

- REST cache key = the full URL incl. query parameters -> `?$first=10` and `?$first=20` are cached separately
```
"Product": {
  "source": { "object": "dbo.Products", "type": "table" },
  "cache": { "enabled": true, "ttl-seconds": 60 },
  "permissions": [...]
}
```

## pagination
- DAB never returns a whole big table at once: results come in pages (default page size 100)
- cursor-based: the response gives a token for "after the last row I returned" (based on the primary key) -> stable even when rows are added, faster than OFFSET

| API | request | response tells you |
| --- | --- | --- |
| REST | `$first` (page size), `$after` (cursor) | `value` + `nextLink` (URL for the next page) |
| GraphQL | `first`, `after` | `items`, `hasNextPage`, `endCursor` |

```
GET /api/products?$first=10
GET /api/products?$first=10&$after=eyJQcm9kdWN0SUQiOjEwfQ==
```
```
query {
  products(first: 10, after: "eyJQcm9kdWN0SUQiOjEwfQ==") {
    items { id name price }
    hasNextPage
    endCursor
  }
}
```

## filtering
- every exposed field can be filtered automatically; DAB turns it into a parameterized SQL `WHERE`
- REST: OData-style `$filter` (also `$orderby`, `$select`); GraphQL: typed `filter` argument
- operators: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `and`, `or`; strings also `contains`, `startsWith`, `endsWith`
- filters that the API syntax can't express (joins, calculations) -> make a view or stored procedure entity
```
GET /api/products?$filter=price gt 100 and stockQuantity gt 0
```
```
query {
  products(filter: { price: { gt: 100 }, stockQuantity: { gt: 0 } }) {
    items { id name price }
  }
}
```

## REST endpoints

| method | URL | operation |
| --- | --- | --- |
| GET | `/api/Product` | list (paged) |
| GET | `/api/Product/id/123` | one row by key (`/<key name>/<value>`) |
| POST | `/api/Product` | insert |
| PUT | `/api/Product/id/123` | replace the whole row (insert if missing) |
| PATCH | `/api/Product/id/123` | update only the sent fields (insert if missing) |
| DELETE | `/api/Product/id/123` | delete |

- composite key: every key part in the URL `/api/OrderDetail/orderId/100/productId/50`
- per entity: `path` changes the URL; `methods` switches HTTP verbs on/off -> a disabled verb is rejected even if the role's permissions would allow it (2 layers)
```
"rest": {
  "enabled": true,
  "path": "/products",
  "methods": { "get": true, "post": true, "put": false, "patch": true, "delete": true }
}
```

## GraphQL endpoint
- one endpoint `/graphql`; the client says exactly which fields (and related entities) it wants -> no over-fetching, fewer round trips
- `allow-introspection`: on for dev tools (Banana Cake Pop, Apollo, GraphiQL), off in production
- `depth-limit`: max nesting depth -> stops abusive queries like orders -> customer -> orders -> customer ... that explode into huge joins
- `multiple-mutations`: create several related rows in one mutation
- entity `graphql.type` sets the singular/plural names
```
{
  "runtime": {
    "graphql": {
      "enabled": true,
      "path": "/graphql",
      "allow-introspection": true,
      "depth-limit": 8,
      "multiple-mutations": { "create": { "enabled": true } }
    }
  },
  "entities": {
    "Product": {
      "source": { "object": "dbo.Products", "type": "table" },
      "graphql": {
        "enabled": true,
        "type": { "singular": "product", "plural": "products" },
        "operation": "query"  // lesson: makes the entity read only. reference docs: only works for stored procedures, ignored on a table
      },
      "rest": { "enabled": true },
      "relationships": {
        "category": {
          "cardinality": "one",
          "target.entity": "Category",
          "source.fields": ["CategoryID"],
          "target.fields": ["CategoryID"]
        }
      },
      "permissions": [
        { "role": "anonymous", "actions": ["read"] }  // this is what makes it read only
      ]
    },
    "Category": {
      "source": { "object": "dbo.Categories", "type": "table" },
      "relationships": {
        "products": {
          "cardinality": "many",
          "target.entity": "Product",
          "source.fields": ["CategoryID"],
          "target.fields": ["CategoryID"]
        }
      },
      "permissions": [
        { "role": "anonymous", "actions": ["read"] }
      ]
    }
  }
}
```

| need | REST | GraphQL |
| --- | --- | --- |
| simple CRUD, caching by URL, easy for any client | yes | possible |
| client picks fields, nested related data in one call | no (one entity per call) | yes |
| protect against expensive queries | fewer risks | needs depth limit, introspection off |

# Module 4
## views as entities
- why expose a view: the API needs joined or calculated data (product + category name + stock status) without the client doing several calls, and without storing a copy of the data
- DAB can't find a primary key on a view -> you MUST give `key-fields` (used for get-by-key and pagination)
- usually read-only (updatable views are possible but rarely worth it)
```
CREATE VIEW dbo.ProductInventory AS
SELECT p.ProductID, p.ProductName, p.UnitPrice, p.UnitsInStock, c.CategoryName,
       CASE WHEN p.UnitsInStock = 0 THEN 'Out of Stock'
            WHEN p.UnitsInStock < 10 THEN 'Low Stock'
            ELSE 'Available' END AS StockStatus
FROM dbo.Products p
INNER JOIN dbo.Categories c ON p.CategoryID = c.CategoryID;
```
```
"ProductInventory": {
  "source": {
    "object": "dbo.ProductInventory",
    "type": "view",
    "key-fields": ["ProductID"]
  },
  "rest": { "enabled": true, "path": "/inventory" },
  "permissions": [ { "role": "anonymous", "actions": ["read"] } ]
}
```

## [stored procedures](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/rest/stored-procedures)
- why: business logic that isn't plain CRUD (place an order = check stock + insert order + update stock), complex searches, parameters
- the permission action is `execute` (not read/create)
- `parameters` maps SQL parameter names to API parameter names
- GraphQL `operation`:
  - `query` -> the procedure only reads -> appears as a GraphQL query
  - `mutation` -> it changes data -> appears as a mutation (GraphQL clients treat these differently: never cached, run in order)
- IMPORTANT: the procedure runs with DAB's database identity, not the end user's -> do authorization inside the procedure (e.g. read the user id from `SESSION_CONTEXT`)
```
CREATE PROCEDURE dbo.GetProductsByPriceRange
    @MinPrice DECIMAL(10,2),
    @MaxPrice DECIMAL(10,2)
AS
BEGIN
    SELECT ProductID, ProductName, UnitPrice, UnitsInStock
    FROM dbo.Products
    WHERE UnitPrice BETWEEN @MinPrice AND @MaxPrice
    ORDER BY UnitPrice;
END;
```
```
"GetProductsByPriceRange": {
  "source": {
    "object": "dbo.GetProductsByPriceRange",
    "type": "stored-procedure",
    // lesson: maps SQL parameter names to API names
    // DAB docs: the values are defaults, not new names, and this { } format is deprecated. use a list:
    // "parameters": [ { "name": "MinPrice", "required": true }, { "name": "MaxPrice", "required": true } ]
    "parameters": { "MinPrice": "minPrice", "MaxPrice": "maxPrice" }
  },
  // DAB docs: methods is a list -> "methods": ["GET", "POST"]   (default: POST only)
  "rest": { "enabled": true, "path": "/products/by-price-range", "methods": { "get": true, "post": true } },
  // same in both: query = the procedure only reads
  "graphql": { "enabled": true, "operation": "query" },
  "permissions": [ { "role": "authenticated", "actions": ["execute"] } ]
},
"CreateOrder": {
  // DAB docs: "parameters": [ { "name": "CustomerID", "required": true }, { "name": "ProductID", "required": true }, { "name": "Quantity", "required": true } ]
  "source": { "object": "dbo.CreateOrder", "type": "stored-procedure",
              "parameters": { "CustomerID": "customerId", "ProductID": "productId", "Quantity": "quantity" } },
  // DAB docs: "methods": ["POST"]
  "rest": { "enabled": true, "methods": { "post": true } },
  // same in both: mutation = the procedure changes data
  "graphql": { "enabled": true, "operation": "mutation" },
  "permissions": [ { "role": "authenticated", "actions": ["execute"] } ]
}
```
REST usage
```
GET  /api/products/by-price-range?minPrice=10&maxPrice=50       -- parameters in query string
POST /api/products/by-price-range   {"minPrice": 10, "maxPrice": 50}   -- parameters in body
```
GraphQL usage
```
query {
  executeGetProductsByPriceRange(minPrice: 10, maxPrice: 50) {   # GraphQL name = execute + entity name
    ProductID
    ProductName
    UnitPrice
  }
}
```

| Action | Works on | What it allows | REST | GraphQL |
|---|---|---|---|---|
| `create` | table, view | insert rows | POST | mutation |
| `read` | table, view | select rows | GET | query |
| `update` | table, view | change rows | PUT, PATCH | mutation |
| `delete` | table, view | delete rows | DELETE | mutation |
| `execute` | stored procedure only | run the procedure | POST by default | mutation by default |
| `*` | all | table/view: create, read, update, delete. stored procedure: only execute | depends on the object | depends on the object |

## GraphQL relationships
- DAB doesn't guess joins from foreign keys by itself for GraphQL navigation -> you declare relationships between entities, then clients can walk them in ONE query (order -> customer -> details -> product) instead of 4 REST calls

| cardinality | meaning | example |
| --- | --- | --- |
| `one` | each source row has one target (many-to-one / one-to-one) | order -> customer, product -> category |
| `many` | each source row has many targets (one-to-many) | order -> order details, category -> products |
| many-to-many | through a junction entity (or `linking.object`) | product -> productSuppliers -> supplier |

- `source.fields` / `target.fields` = the columns to join on

```mermaid
flowchart LR
    O[Order] -->|customer: one| C[Customer]
    O -->|orderDetails: many| OD[OrderDetail]
    OD -->|product: one| P[Product]
```

```
"Order": {
  "source": { "object": "dbo.Orders", "type": "table" },
  "relationships": {
    "customer": {
      "cardinality": "one",
      "target.entity": "Customer",
      "source.fields": ["CustomerID"],
      "target.fields": ["CustomerID"]
    },
    "orderDetails": {
      "cardinality": "many",
      "target.entity": "OrderDetail",
      "source.fields": ["OrderID"],
      "target.fields": ["OrderID"]
    }
  }
}
```
```
query {
  orders(first: 10) {
    items {
      orderDate
      customer { companyName }          # one -> object
      orderDetails {                    # many -> paged list with items
        items {
          quantity
          product { productName unitPrice }
        }
      }
    }
  }
}
```

# Module 5
## deployment options
- DAB is a container image (`mcr.microsoft.com/azure-databases/data-api-builder`) + your config -> runs anywhere containers run

| platform | good for | notes |
| --- | --- | --- |
| [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview) | production APIs, serverless containers | scale to zero when idle, autoscale on HTTP load, secrets, Key Vault, managed identity |
| [Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/overview) | teams already using App Service | deployment slots (swap staging/prod), custom domains, Key Vault references in app settings |
| [Azure Static Web Apps](https://learn.microsoft.com/en-us/azure/static-web-apps/overview) | static frontend + simple data API | built-in "database connections" (DAB managed for you), config in `staticwebapps.database.config.json`, served under `/data-api/`; fewer features (limited stored procedure support) |

- connect DAB to Azure SQL with a managed identity + Entra auth -> no password in any setting

## Container Apps
```
# Dockerfile: official image + your config
FROM mcr.microsoft.com/azure-databases/data-api-builder:latest
COPY dab-config.json /App/dab-config.json
ENV DATABASE_CONNECTION_STRING=""
ENV ASPNETCORE_URLS="http://+:5000"
EXPOSE 5000
```
```
az containerapp create \
  --name dab-api --resource-group myResourceGroup --environment myContainerAppEnv \
  --image myregistry.azurecr.io/dab-api:v1 \
  --target-port 5000 --ingress external \
  --secrets database-conn="<connection-string>" \
  --env-vars DATABASE_CONNECTION_STRING=secretref:database-conn
# secret stored in the container app, injected as env var -> matches @env('DATABASE_CONNECTION_STRING'); never baked into the image
```

## App Service
```
az webapp create --name dab-api --resource-group myResourceGroup --plan myAppServicePlan \
  --deployment-container-image-name mcr.microsoft.com/azure-databases/data-api-builder:latest

# app setting that points to Key Vault -> App Service resolves the secret at runtime
az webapp config appsettings set --name dab-api --resource-group myResourceGroup \
  --settings DATABASE_CONNECTION_STRING="@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/db-connection)"
```

## Static Web Apps
```
az staticwebapp dbconnection create \
  --name myStaticWebApp --resource-group myResourceGroup \
  --db-type mssql --db-resource-id /subscriptions/.../servers/myserver/databases/mydb
```

## CI/CD (GitHub Actions)
- the API is just config -> deploy it like code: a change to `dab-config*.json` or `Dockerfile` -> build image tagged with the commit SHA (traceable, easy rollback) -> push to Azure Container Registry -> update Container Apps
```
name: Deploy Data API Builder

on:
  push:
    branches: [main]
    paths: ['dab-config*.json', 'Dockerfile']          # only run when the API definition changes
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Login to Azure Container Registry
        uses: azure/docker-login@v1
        with:
          login-server: ${{ secrets.ACR_LOGIN_SERVER }}
          username: ${{ secrets.ACR_USERNAME }}
          password: ${{ secrets.ACR_PASSWORD }}
      - name: Build and push container
        run: |
          docker build -t ${{ secrets.ACR_LOGIN_SERVER }}/dab-api:${{ github.sha }} .
          docker push ${{ secrets.ACR_LOGIN_SERVER }}/dab-api:${{ github.sha }}
      - uses: azure/login@v2                          # deploy action needs an Azure login
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Deploy to Container Apps
        uses: azure/container-apps-deploy-action@v1
        with:
          resourceGroup: myResourceGroup
          containerAppName: dab-api
          imageToDeploy: ${{ secrets.ACR_LOGIN_SERVER }}/dab-api:${{ github.sha }}
```
- different environments: per-environment config files, chosen with a Docker build argument
  ```
    FROM mcr.microsoft.com/azure-databases/data-api-builder:latest

    ARG ENVIRONMENT=production
    COPY dab-config.json /App/dab-config.json
    COPY dab-config.${ENVIRONMENT}.json /App/dab-config.${ENVIRONMENT}.json
    
    ENV DAB_ENVIRONMENT=${ENVIRONMENT}
  ```
  ```
  docker build --build-arg ENVIRONMENT=production -t dab-api:production .
  ```

## health probes
- the platform needs to know if the container is alive and ready

| probe | checks | if it fails |
| --- | --- | --- |
| liveness | DAB process answers (`/health`) | container is restarted |
| readiness | a real API call works, so the database is reachable (`/api/Product?$first=1`) | no traffic sent to it until ready |

- why both: a container can be alive but unable to reach the database (firewall, credential) -> readiness stops users getting errors

```
# in app.yaml
properties:
  template:
    containers:
      - name: dab-api
        image: myregistry.azurecr.io/dab-api:v1
        probes:                       # <- here
          - type: Liveness
            httpGet:
              path: /
              port: 5000
            periodSeconds: 30
          - type: Readiness
            httpGet:
              path: /api/Product?$first=1
              port: 5000
            periodSeconds: 10
```

# Module 6
## [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/overview) for DAB
- "is it up?" isn't enough. you need: how fast (latency, p95), how often it fails, which database queries are slow, CPU/memory -> find problems before users report them
- Azure Monitor = the platform; Application Insights = app telemetry; Log Analytics = log storage + KQL (Kusto) queries; alerts = notifications

```
DAB --telemetry--> Application Insights --stored in--> Log Analytics --KQL--> you
                                                             |
                                                             +--> alert --> email
```

## [Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- enable by setting `APPLICATIONINSIGHTS_CONNECTION_STRING` (env variable / app setting for Azure Container Apps or App Service) -> DAB sends telemetry automatically

| telemetry | captures | answers |
| --- | --- | --- |
| requests | every REST/GraphQL call: duration, status, size | which endpoints are slow or failing? |
| dependencies | each SQL query DAB ran: duration, success | is the API slow because of the database? |
| exceptions | unhandled errors + stack traces | why did it fail? |
| custom metrics | cache hit rate, connection pool | is caching working? |

- high traffic -> telemetry costs money -> sampling (adaptive) keeps a representative share
- use p95 (95% of requests are faster than this) not just average -> averages hide the slow tail users feel
```
// overview, last 24 h
requests
| where timestamp > ago(24h)
| summarize RequestCount = count(),
            AvgDuration = avg(duration),
            P95Duration = percentile(duration, 95),
            FailureRate = countif(success == false) * 100.0 / count()

// slowest endpoints, last hour
requests
| where timestamp > ago(1h)
| summarize 
    AvgDuration = avg(duration), 
    RequestCount = count() 
    by name
| top 10 by AvgDuration desc
| project name, AvgDuration, RequestCount

// slow SQL from DAB -> then tune with Query Store (lesson 6)
dependencies
| where timestamp > ago(1h) and type == "SQL"
| summarize CallCount = count(), AvgDuration = avg(duration), FailureCount = countif(success == false) by data
| top 20 by AvgDuration desc
```

## [Log Analytics](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview)
- one workspace for container console logs (Azure Container Apps) + App Insights data -> correlate by operation ID
```
az containerapp env update --name myContainerAppEnv --resource-group myResourceGroup \
  --logs-workspace-id <workspace-id>
```
- Query DAB container logs to investigate issues (KQL)
```
ContainerAppConsoleLogs_CL
| where ContainerName_s == "dab-api"
| where Log_s contains "error" or Log_s contains "exception"
| project TimeGenerated, Log_s
| order by TimeGenerated desc
```

## alerts
- alert rule (condition on a metric or a log query) -> action group (email, SMS, webhook, Logic App)
- start with a few high-severity conditions and tune thresholds -> too many alerts = people ignore them (alert fatigue)
```
# metric alert: more than 5 failed requests (average over 5 min window)
az monitor metrics alert create --name "DAB-HighErrorRate" --resource-group myResourceGroup \
  --scopes "/subscriptions/.../components/myAppInsights" \
  --condition "avg requests/failed > 5" \
  --window-size 5m --evaluation-frequency 1m --action-group myActionGroup
```
- Response time degradation alert
```
// log alert: p95 latency over 2 s in any minute
requests
| where timestamp > ago(5m)
| summarize P95 = percentile(duration, 95) by bin(timestamp, 1m)
| where P95 > 2000
```

## distributed tracing + resources
- the client sends a `traceparent` header -> App Insights links client call -> DAB request -> SQL queries into one transaction (Transaction Search) -> see exactly which hop was slow
  ```
    GET /api/Product HTTP/1.1
    traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
  ```
- a slow GraphQL query shows time per database call -> find the slow entity/relationship
- resource metrics (in Azure Monitor via Container Apps, App Service provide resource metrics):
  - CPU %
  - memory %
  - network in/out (very large results or a DoS)
  - replica count -> set autoscale rules

# Module 7
## why react to data changes
- many systems need to know when data changes: update a search index, send an order email, sync to another database, refresh a cache, keep embeddings current (lesson 9)
- polling the table ("SELECT changed rows every minute") is slow and wasteful -> SQL has built-in change capture features

| feature | [CDC](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-data-capture-sql-server) | [Change Tracking](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-tracking-sql-server) | [Change Event Streaming](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/change-event-streaming/overview) (CES) |
| --- | --- | --- | --- |
| what you get | full changed rows (insert, update, delete): before + after values | only WHICH rows changed (keys) + operation; read current values from the table after so it's lightweight | changed row data as events |
| how consumers get it | poll change functions | poll / Azure Functions SQL trigger | pushed to Azure Event Hubs for high-throughput scenarios |
| history | yes, every intermediate change | no, only net "this row changed" | only the stream (Event Hubs retention) |
| overhead / setup | reads the transaction log, more storage, moderate setup | light, low setup | moderate setup, needs Event Hubs |
| typical use | audit, ETL/sync to warehouse | app reacts to changes, cache invalidation | real-time, high-volume, many consumers |

## CDC (audit / sync)
- reads the transaction log and writes every change into change tables (`cdc.<capture_instance>_CT`) with before/after images
- enable on the database first, then per table
```
EXEC sys.sp_cdc_enable_db;
EXEC sys.sp_cdc_enable_table
    @source_schema = 'dbo',
    @source_name = 'Orders',
    @role_name = NULL,                  -- no gating role (anyone with SELECT on change tables)
    @capture_instance = 'dbo_Orders',
    @supports_net_changes = 1;          -- also offer "net" changes per row; needs PK or unique index

-- read changes between two log positions (LSNs)
-- DECLARE @from_lsn binary(10), @to_lsn binary(10);
-- SET @from_lsn = sys.fn_cdc_get_min_lsn('dbo_Orders');
DECLARE @from_lsn binary(10) = sys.fn_cdc_get_min_lsn('dbo_Orders'),
        @to_lsn binary(10) = sys.fn_cdc_get_max_lsn();
SELECT * FROM cdc.fn_cdc_get_all_changes_dbo_Orders(@from_lsn, @to_lsn, 'all');
-- __$operation: 1 delete, 2 insert, 3 update (before), 4 update (after)
```
- SQL Server: capture + cleanup run as SQL Server Agent jobs (Agent must run); Azure SQL DB has its own scheduler

## [Azure Functions SQL trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger)
- an Azure Function that runs automatically when rows in a table change -> event-driven code without writing a poller
- built on **Change Tracking** (not CDC) -> enable it on the database and the table

```mermaid
flowchart LR
    T[(dbo.Orders)] -->|insert/update/delete| CT[Change Tracking]
    CT -->|polled by| F[Azure Function SQL trigger]
    F --> X[email / cache / search index]
```

- the function receives batches of changes: operation (insert/update/delete) + the row's current values
```
-- Enable Change Tracking at database level
ALTER DATABASE [YourDatabase]
SET CHANGE_TRACKING = ON (CHANGE_RETENTION = 2 DAYS, AUTO_CLEANUP = ON);   -- function must keep up within 2 days
-- Enable Change Tracking on the table
ALTER TABLE dbo.Orders 
ENABLE CHANGE_TRACKING;
```
- Create an Azure Function with the SQL trigger
```
[FunctionName("OrderChangedTrigger")]
public static void Run(
    [SqlTrigger("[dbo].[Orders]", "SqlConnectionString")]     // table + name of the connection string setting
    IReadOnlyList<SqlChange<Order>> changes,
    ILogger log)
{
    foreach (var change in changes)
    {
        log.LogInformation($"Change operation: {change.Operation}");
        if (change.Operation == SqlChangeOperation.Update)
            ProcessOrderUpdate(change.Item);
    }
}
```
- the connection string app setting -> Key Vault reference `@Microsoft.KeyVault(SecretUri=...)` or managed identity

## Change Event Streaming
- newest option (SQL Server 2025 / Azure SQL): the engine pushes committed changes straight to Azure Event Hubs -> no polling, low latency, high throughput, many independent consumers
- consumers: Functions with Event Hubs trigger, Stream Analytics, Fabric eventstreams, custom apps
- each event:
  - operation type
  - timestamp
  - row data (insert/update)
  - key values (delete)
- because the work happens after commit and outside your transaction, it doesn't slow down writes like a trigger would
```
-- lesson's syntax (see note: real syntax is probably system procedures)
CREATE EVENT STREAMING GROUP MyOrderStream
WITH (
    TARGET_TYPE = 'eventhub', 
    TARGET_NAME = 'orders-eventhub', 
    TARGET_CONNECTION = '<event-hub-connection-string>');
ALTER EVENT STREAMING GROUP MyOrderStream ADD TABLE dbo.Orders;
```

## choose a change pattern

| need | choose | why |
| --- | --- | --- |
| before/after values, compliance history, batch sync is fine | CDC | keeps every change with old and new values |
| run code when a row changes (real time response), current values are enough | Change Tracking + Functions SQL trigger | light, serverless, little setup |
| sub-second, high volume, many consumers, real-time analytics | Change Event Streaming | push to Event Hubs, no polling |
| audit AND real-time notifications | CDC + Functions trigger together | each solves one part |
| low-code/no-code, orchestrate a complex workflow, connect to external services email, Teams, CRM etc| Logic Apps SQL connector | no code |

## note
- DAB `graphql.operation` (query/mutation) only applies to stored procedures; tables get queries + mutations from their permissions
- lesson put the entity cache under `graphql` -> it belongs at entity level `"cache": {...}`
- DAB authentication belongs under `runtime.host.authentication`
- lesson's deploy workflow had no `azure/login` before the Container Apps deploy action -> added
- liveness probe: use DAB's `/health` endpoint rather than `/`
- alert `avg requests/failed > 5` = more than 5 failed requests, not 5% (lesson says 5%)
- CES: as far as I know it's configured with system procedures (`sys.sp_enable_event_stream`, `sys.sp_create_event_stream_group`, `sys.sp_add_object_to_event_stream_group`) -> the lesson's `CREATE EVENT STREAMING GROUP` may be wrong, check docs
- CDC `@supports_net_changes = 1` needs a primary key or unique index
- lesson's `CreateOrder` procedure has no transaction or stock check -> stock can go negative (see lesson 6 oversell)

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/integrate-sql-solutions-azure-services/8-exercise-data-api-builder)

# Summary
- DAB: REST + GraphQL from one JSON config, no API code; `@env()` for secrets; introspection off in prod
- entities: tables (CRUD), views (need `key-fields`), stored procedures (`execute`, query vs mutation); mappings, cache TTL, cursor pagination, filters
- GraphQL relationships (`one` / `many`) -> one query across tables; depth limit
- hosting: Container Apps (serverless, autoscale), App Service (slots, Key Vault refs), Static Web Apps (database connections); managed identity to SQL; health probes
- observability: App Insights requests + SQL dependencies, p95, Log Analytics KQL, alerts, tracing
- change capture: CDC (history), Change Tracking + Functions trigger (react), CES (push to Event Hubs)
- links
  - [Data API builder docs](https://learn.microsoft.com/en-us/azure/data-api-builder/)
  - [DAB configuration reference](https://learn.microsoft.com/en-us/azure/data-api-builder/reference-configuration)
  - [deploy DAB to Container Apps](https://learn.microsoft.com/en-us/azure/data-api-builder/deployment/azure-container-apps)
  - [Azure Functions SQL trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger)
  - [Change Data Capture](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-data-capture-sql-server)
  - [Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
