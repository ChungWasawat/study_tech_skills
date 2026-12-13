# Module 1
## intro
- modern apps reach databases through REST/GraphQL APIs, not direct SQL connections
- hand-built API layer = controllers, model mapping, authentication, deployment -> lots of backend work
- [Data API builder (DAB)](https://learn.microsoft.com/en-us/azure/data-api-builder/overview) -> REST + GraphQL endpoints from the schema with ONE config file, no backend code
  - exposes tables, views, stored procedures securely
- also: deploy to Azure (Container Apps, App Service, Static Web Apps), monitor with Azure Monitor/Application Insights, react to data changes (CDC, Change Tracking + Azure Functions, Change Event Streaming)
- prerequisites: SQL Server/Azure SQL/Fabric SQL, T-SQL, REST + JSON basics, Azure subscription, Docker (optional)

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
- open-source, cross-platform engine; works with Azure SQL + Fabric SQL
| section | what |
| --- | --- |
| `$schema` | JSON schema -> validation + IntelliSense (match installed DAB version) |
| `data-source` | database type + connection string |
| `runtime` | REST/GraphQL settings, host (CORS, auth, mode), cache |
| `entities` | database objects to expose |
```
{
  "$schema": "https://github.com/Azure/data-api-builder/releases/download/v1.1.7/dab.draft.schema.json",
  "data-source": {
    "database-type": "mssql",                                          //here SQL Server, Azure SQL, Fabric SQL
    "connection-string": "@env('DATABASE_CONNECTION_STRING')",       //here no secrets in file
    "options": { "set-session-context": true }                         // user claims -> SESSION_CONTEXT() for RLS/audit
  },
  "runtime": {
    "rest": { "enabled": true, "path": "/api", "request-body-strict": true },
    "graphql": { "enabled": true, "path": "/graphql", "allow-introspection": true },
    "host": {
      "cors": { "origins": ["https://myapp.azurewebsites.net"], "allow-credentials": true },
      "authentication": { "provider": "StaticWebApps" },
      "mode": "production"                                               // development = detailed errors
    },
    "cache": { "enabled": true, "ttl-seconds": 5 }
  },
  "entities": {}
}
```
- REST entities -> `/api/EntityName`, GraphQL -> `/graphql`
- `allow-introspection`: schema discovery -> on in dev, off in production
- CORS: which browser origins can call the API

## [DAB CLI](https://learn.microsoft.com/en-us/azure/data-api-builder/reference-command-line-interface)
```
dab init --database-type mssql --connection-string "@env('DATABASE_CONNECTION_STRING')" --host-mode development  # -> dab-config.json
dab add Product --source dbo.Products --permissions "anonymous:read"   # here add entity
dab start --config dab-config.production.json
```
- config in source control, but never real connection strings -> `@env()` + Key Vault/pipeline secrets
- multi-environment: base `dab-config.json` + `dab-config.development.json` / `.staging.json` / `.production.json` (environment values override base)

# Module 3
## entities
- entity name -> REST `/api/Product`, GraphQL `product` / `products`
| source type | API |
| --- | --- |
| `table` | full CRUD |
| `view` | usually read (needs `key-fields`) |
| `stored-procedure` | execute custom logic |
```
"entities": {
  "Product": {
    "source": { "object": "dbo.Products", "type": "table" },     //here
    "mappings": {                                                 // rename columns in the API only
      "ProductID": "id",
      "ProductName": "name",
      "UnitPrice": "price",
      "UnitsInStock": "stockQuantity"
    },
    "permissions": [ { "role": "anonymous", "actions": ["read"] } ]
  }
}
```
- clients must use mapped names in queries/mutations

## [caching](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/cache/level-1)
- stores results temporarily -> less database load; global (`runtime.cache`) + per entity
- longer TTL for slow-changing data (catalog), short/none for fast-changing (inventory)
- REST cache key = full URL incl. query parameters
```
"Product": {
  "source": { "object": "dbo.Products", "type": "table" },
  "cache": { "enabled": true, "ttl-seconds": 60 },     //here entity-level
  "permissions": [...]
}
```

## pagination
- built in; cursor (`$after`) based on primary key
| API | parameters | response |
| --- | --- | --- |
| REST | `$first`, `$after` | items + `nextLink` |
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
- automatic for exposed fields
- REST: OData-style `$filter`; GraphQL: typed `filter` input
- numbers: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`; strings also `contains`, `startsWith`, `endsWith`
- complex filters -> view/stored procedure as its own entity
```
GET /api/products?$filter=price gt 100 and stockQuantity gt 0
```
```
query {
  products(filter: { price: { gt: 100 }, stockQuantity: { gt: 0 } }) {   # here
    items { id name price }
  }
}
```

## REST endpoints
| method | URL | operation |
| --- | --- | --- |
| GET | `/api/Product` | list (paginated) |
| GET | `/api/Product/id/123` | one by key |
| POST | `/api/Product` | create |
| PUT | `/api/Product/id/123` | replace (or create) |
| PATCH | `/api/Product/id/123` | partial update |
| DELETE | `/api/Product/id/123` | delete |
- composite key: `/api/OrderDetail/orderId/100/productId/50`
- `path` changes URL, `methods` enables/disables verbs -> disabled verb blocked even if permissions allow
```
"rest": {
  "enabled": true,
  "path": "/products",
  "methods": { "get": true, "post": true, "put": false, "patch": true, "delete": true }  //here
}
```

## GraphQL endpoint
- single endpoint `/graphql`
- `allow-introspection` on for dev tools (GraphiQL, Apollo), off in production
- `depth-limit` -> blocks deeply nested abusive queries
- entity `graphql.type` -> singular/plural names
```
"runtime": {
  "graphql": {
    "enabled": true,
    "path": "/graphql",
    "allow-introspection": true,
    "depth-limit": 8,                                  //here
    "multiple-mutations": { "create": { "enabled": true } }
  }
}
```

# Module 4
## views as entities
- aggregated/joined data, read-only, no storage duplication
- `key-fields` REQUIRED for views (DAB can't detect a PK)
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
    "key-fields": ["ProductID"]                        //here
  },
  "rest": { "enabled": true, "path": "/inventory" },
  "permissions": [ { "role": "anonymous", "actions": ["read"] } ]
}
```

## [stored procedures](https://learn.microsoft.com/en-us/azure/data-api-builder/concept/rest/stored-procedures)
- parameters + complex logic; permission action = `execute`
- `parameters` maps SQL parameter -> API parameter
- GraphQL `operation`: `query` (read) or `mutation` (changes data) -> only for stored procedures
- runs with the DAB connection's permissions, NOT the caller's -> validate/authorize inside the procedure (or session context)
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
    "type": "stored-procedure",                       //here
    "parameters": { "MinPrice": "minPrice", "MaxPrice": "maxPrice" }
  },
  "rest": { "enabled": true, "path": "/products/by-price-range", "methods": { "get": true, "post": true } },
  "graphql": { "enabled": true, "operation": "query" },
  "permissions": [ { "role": "authenticated", "actions": ["execute"] } ]
},
"CreateOrder": {
  "source": { "object": "dbo.CreateOrder", "type": "stored-procedure",
              "parameters": { "CustomerID": "customerId", "ProductID": "productId", "Quantity": "quantity" } },
  "rest": { "enabled": true, "methods": { "post": true } },
  "graphql": { "enabled": true, "operation": "mutation" },       //here changes data
  "permissions": [ { "role": "authenticated", "actions": ["execute"] } ]
}
```
```
GET /api/products/by-price-range?minPrice=10&maxPrice=50
POST /api/products/by-price-range   {"minPrice": 10, "maxPrice": 50}
```
```
query {
  executeGetProductsByPriceRange(minPrice: 10, maxPrice: 50) {   # here execute prefix
    ProductID
    ProductName
    UnitPrice
  }
}
```

## GraphQL relationships
- map foreign keys -> traverse entities in ONE query (fewer round trips)
| cardinality | meaning | example |
| --- | --- | --- |
| `one` | many-to-one / one-to-one | product -> category, order -> customer |
| `many` | one-to-many | category -> products, order -> order details |
| many-to-many | chain through junction entity | product -> productSuppliers -> supplier |
```
"Order": {
  "source": { "object": "dbo.Orders", "type": "table" },
  "relationships": {
    "customer": {
      "cardinality": "one",                          //here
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
      customer { companyName }
      orderDetails {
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
| platform | good for | notes |
| --- | --- | --- |
| [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview) | production, serverless containers | scale to zero, autoscale, Key Vault, managed identity |
| [Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/overview) | teams already on App Service | deployment slots, custom domains, Key Vault references |
| [Azure Static Web Apps](https://learn.microsoft.com/en-us/azure/static-web-apps/overview) | static frontend + simple API | built-in "database connections", `staticwebapps.database.config.json`, `/data-api/` route, limited stored procedure support |
- use managed identity + Entra auth to Azure SQL -> no stored credentials

## Container Apps
```
# Dockerfile
FROM mcr.microsoft.com/azure-databases/data-api-builder:latest
COPY dab-config.json /App/dab-config.json
ENV ASPNETCORE_URLS="http://+:5000"
EXPOSE 5000
```
```
az containerapp create \
  --name dab-api --resource-group myResourceGroup --environment myContainerAppEnv \
  --image myregistry.azurecr.io/dab-api:v1 \
  --target-port 5000 --ingress external \
  --secrets database-conn="<connection-string>" \
  --env-vars DATABASE_CONNECTION_STRING=secretref:database-conn   # here secret, not in image
```

## App Service
```
az webapp create --name dab-api --resource-group myResourceGroup --plan myAppServicePlan \
  --deployment-container-image-name mcr.microsoft.com/azure-databases/data-api-builder:latest

az webapp config appsettings set --name dab-api --resource-group myResourceGroup \
  --settings DATABASE_CONNECTION_STRING="@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/db-connection)"  # here
```

## Static Web Apps
```
az staticwebapp dbconnection create \
  --name myStaticWebApp --resource-group myResourceGroup \
  --db-type mssql --db-resource-id /subscriptions/.../servers/myserver/databases/mydb
```

## CI/CD (GitHub Actions)
- trigger on changes to `dab-config*.json` or `Dockerfile` -> build image tagged with commit SHA -> push to ACR -> deploy to Container Apps
```
on:
  push:
    branches: [main]
    paths: ['dab-config*.json', 'Dockerfile']          # here
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: azure/docker-login@v1
        with:
          login-server: ${{ secrets.ACR_LOGIN_SERVER }}
          username: ${{ secrets.ACR_USERNAME }}
          password: ${{ secrets.ACR_PASSWORD }}
      - run: |
          docker build -t ${{ secrets.ACR_LOGIN_SERVER }}/dab-api:${{ github.sha }} .
          docker push ${{ secrets.ACR_LOGIN_SERVER }}/dab-api:${{ github.sha }}
      - uses: azure/login@v2                          # needed before deploy action
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - uses: azure/container-apps-deploy-action@v1
        with:
          resourceGroup: myResourceGroup
          containerAppName: dab-api
          imageToDeploy: ${{ secrets.ACR_LOGIN_SERVER }}/dab-api:${{ github.sha }}
```
- per-environment config files + Docker build argument `--build-arg ENVIRONMENT=production`

## health probes
| probe | checks | result |
| --- | --- | --- |
| liveness | DAB process responds (e.g. `/health`) | restart if failing |
| readiness | real API call works -> database reachable (`/api/Product?$first=1`) | no traffic until ready |

# Module 6
## [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/overview) for DAB
- beyond uptime: latency, error rates, database query performance, resource use

## [Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- enable: `APPLICATIONINSIGHTS_CONNECTION_STRING` env variable / app setting -> DAB detects it
| telemetry | captures |
| --- | --- |
| requests | every REST/GraphQL call: time, status, size |
| dependencies | SQL queries: duration, success/failure |
| exceptions | unhandled errors + stack traces |
| custom metrics | cache hit rate, connection pool |
- high volume -> sampling (adaptive sampling) to control cost
```
// request overview, last 24h
requests
| where timestamp > ago(24h)
| summarize RequestCount = count(),
            AvgDuration = avg(duration),
            P95Duration = percentile(duration, 95),                     // here
            FailureRate = countif(success == false) * 100.0 / count()

// slowest endpoints
requests
| where timestamp > ago(1h)
| summarize AvgDuration = avg(duration), RequestCount = count() by name
| top 10 by AvgDuration desc

// slow SQL queries from DAB
dependencies
| where timestamp > ago(1h) and type == "SQL"
| summarize CallCount = count(), AvgDuration = avg(duration), FailureCount = countif(success == false) by data
| top 20 by AvgDuration desc
```

## [Log Analytics](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview)
- central log repository -> container logs + App Insights correlated by operation ID
```
az containerapp env update --name myContainerAppEnv --resource-group myResourceGroup \
  --logs-workspace-id <workspace-id>
```
```
ContainerAppConsoleLogs_CL
| where ContainerName_s == "dab-api"
| where Log_s contains "error" or Log_s contains "exception"
| project TimeGenerated, Log_s
| order by TimeGenerated desc
```

## alerts
- action groups -> email, SMS, webhook
- start with high-severity conditions, tune thresholds -> avoid alert fatigue
```
az monitor metrics alert create --name "DAB-HighErrorRate" --resource-group myResourceGroup \
  --scopes "/subscriptions/.../components/myAppInsights" \
  --condition "avg requests/failed > 5" \
  --window-size 5m --evaluation-frequency 1m --action-group myActionGroup
```
```
// log alert: p95 latency > 2 s
requests
| where timestamp > ago(5m)
| summarize P95 = percentile(duration, 95) by bin(timestamp, 1m)
| where P95 > 2000
```

## distributed tracing + resources
- `traceparent` header from client -> App Insights correlates client -> API -> database (Transaction Search)
- GraphQL traces show time per database call -> slow entity/relationship
- resource metrics: CPU %, memory %, network in/out (big results or DoS), replica count -> autoscale rules

# Module 7
## change capture mechanisms
| feature | [CDC](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-data-capture-sql-server) | [Change Tracking](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-tracking-sql-server) | [Change Event Streaming](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/change-event-streaming/overview) (CES) |
| --- | --- | --- | --- |
| changed values | yes (before + after) | no (only which rows) | yes |
| polling | yes | yes | no (push) |
| history | yes | limited | stream only |
| setup | moderate | low | moderate |
| target | change tables | tracking tables | Azure Event Hubs |

## CDC (audit / sync)
```
EXEC sys.sp_cdc_enable_db;                          --here database first
EXEC sys.sp_cdc_enable_table
    @source_schema = 'dbo',
    @source_name = 'Orders',
    @role_name = NULL,
    @capture_instance = 'dbo_Orders',
    @supports_net_changes = 1;                      -- needs PK or unique index

DECLARE @from_lsn binary(10) = sys.fn_cdc_get_min_lsn('dbo_Orders'),
        @to_lsn binary(10) = sys.fn_cdc_get_max_lsn();
SELECT * FROM cdc.fn_cdc_get_all_changes_dbo_Orders(@from_lsn, @to_lsn, 'all'); --here __$operation column
```
- SQL Server: needs SQL Server Agent (capture + cleanup jobs); Azure SQL DB runs its own scheduler

## [Azure Functions SQL trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger)
- uses **Change Tracking** (not CDC) -> function runs when rows change, receives batches
```
ALTER DATABASE [YourDatabase]
SET CHANGE_TRACKING = ON (CHANGE_RETENTION = 2 DAYS, AUTO_CLEANUP = ON);  --here
ALTER TABLE dbo.Orders ENABLE CHANGE_TRACKING;
```
```
[FunctionName("OrderChangedTrigger")]
public static void Run(
    [SqlTrigger("[dbo].[Orders]", "SqlConnectionString")]        // here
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
- connection string app setting -> Key Vault reference `@Microsoft.KeyVault(SecretUri=...)`

## Change Event Streaming
- pushes committed changes directly to Azure Event Hubs -> no polling, low latency, high throughput
- consumers: Functions Event Hubs trigger, Stream Analytics, custom apps
- message: operation type, timestamp, row data (inserts/updates), key values (deletes)
```
-- lesson's syntax (verify with docs, see note)
CREATE EVENT STREAMING GROUP MyOrderStream
WITH (TARGET_TYPE = 'eventhub', TARGET_NAME = 'orders-eventhub', TARGET_CONNECTION = '<event-hub-connection-string>');
ALTER EVENT STREAMING GROUP MyOrderStream ADD TABLE dbo.Orders;
```

## choose a change pattern
| need | choose |
| --- | --- |
| before/after values, compliance history, batch sync OK | CDC |
| real-time reaction, current values only, event-driven microservices | Change Tracking + Azure Functions SQL trigger |
| sub-second latency, high volume, real-time analytics | Change Event Streaming |
| audit + real-time notifications | CDC + Functions trigger together |
- Azure Logic Apps can also react to SQL changes (low-code workflows)

## note
- DAB `graphql.operation` (query/mutation) only applies to stored procedures; tables get queries + mutations from permissions
- DAB entity cache sits at entity level (`"cache": {...}`), lesson nested it under `graphql` -> moved
- DAB authentication belongs under `runtime.host.authentication`
- lesson's DAB deploy workflow had no `azure/login` before the Container Apps deploy action -> added
- liveness probe: DAB has a `/health` endpoint, better than `/`
- alert `avg requests/failed > 5` = more than 5 failed requests, not 5% (lesson says 5%)
- CES in SQL Server 2025 / Azure SQL is configured with system stored procedures (`sys.sp_enable_event_stream`, `sys.sp_create_event_stream_group`, `sys.sp_add_object_to_event_stream_group`) as far as I know -> check docs, the lesson's `CREATE EVENT STREAMING GROUP` syntax may be wrong
- CDC `@supports_net_changes = 1` needs a primary key or unique index
- `CreateOrder` procedure in the lesson has no transaction or stock check -> stock can go negative

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/integrate-sql-solutions-azure-services/8-exercise-data-api-builder)

# Summary
- DAB: REST + GraphQL from one JSON config, no API code
- relationships -> one GraphQL query across tables
- Container Apps: serverless hosting, autoscale, managed identity
- Application Insights: request performance, database queries, errors
- change capture (CDC, Change Tracking + Functions, CES) -> event-driven architectures
- links
  - [Data API builder docs](https://learn.microsoft.com/en-us/azure/data-api-builder/)
  - [DAB configuration reference](https://learn.microsoft.com/en-us/azure/data-api-builder/reference-configuration)
  - [deploy DAB to Container Apps](https://learn.microsoft.com/en-us/azure/data-api-builder/deployment/azure-container-apps)
  - [Azure Functions SQL trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger)
  - [Change Data Capture](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-data-capture-sql-server)
  - [Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
