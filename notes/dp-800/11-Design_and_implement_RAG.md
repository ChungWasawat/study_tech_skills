# Module 1
## intro
- scenario: retail team builds a customer support app on the product database
  - "Which gloves work best for cold weather cycling?" -> search catalog -> find accessories -> LLM writes the answer
  - = RAG: retrieve data -> augment prompt -> generate grounded response
- do it in SQL -> retrieval stays close to the data, no separate retrieval service

## what I'll learn
- [ ] identify when RAG is the right approach
- [ ] convert SQL results to JSON for the LLM
- [ ] build prompts = instructions + database context
- [ ] call LLM endpoints from SQL
- [ ] parse LLM responses and return answers

# Module 2
## how RAG works
- LLM doesn't know your products/customers/policies -> "Which pedals fit the bike I bought last month?" = guess
- 3 steps
  1. **retrieve** relevant data (full-text / vector / hybrid search from lesson 10)
  2. **augment** the prompt with that data
  3. **generate** a response grounded in the data
- flow: chat prompt -> orchestration layer -> similarity/hybrid search in DB (embedding model makes vectors) -> prompt + results -> LLM -> grounded answer

| | RAG | fine-tuning |
| --- | --- | --- |
| knowledge | stays in DB, sent per request | baked into model weights |
| data changes often | yes | no -> retrain needed |
| traceable (which rows answered) | yes | no |
| privacy | only per-request context leaves the DB | training data goes into the model |

## when RAG fits
| scenario | RAG? | reason |
| --- | --- | --- |
| customer support (order history + return policy) | yes | per-customer, current data |
| product configuration (compatible parts, stock, price) | yes | inventory changes daily |
| internal knowledge base (expense policy) | yes | domain-specific, general model can't know |
| sales follow-up email (orders + tickets) | yes | needs real records |
| tech docs (migration script from real table definitions) | yes | needs actual schema |
| general knowledge question | no | model already knows, nothing to retrieve |

## SQL's role
- Azure SQL DB / SQL Server 2025 don't host the LLM -> model runs elsewhere (Azure OpenAI)
- SQL stores data + embeddings and orchestrates: search -> format JSON -> build prompt -> call LLM -> parse
- LLM call = [`sp_invoke_external_rest_endpoint`](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql)
  - Azure SQL DB: enabled by default
  - SQL Server 2025: enable with `sp_configure`
```
EXEC sp_configure 'external rest endpoint enabled', 1;   --here SQL Server 2025 only
RECONFIGURE;
```

# Module 3
## [FOR JSON](https://learn.microsoft.com/en-us/sql/relational-databases/json/format-query-results-as-json-with-for-json-sql-server)
- LLM reads text, not tables -> JSON keeps field names next to values + nesting for relationships
- you choose exactly which fields the model sees
| option | does |
| --- | --- |
| `FOR JSON AUTO` | column names -> field names automatically |
| `FOR JSON PATH` | structure from aliases (`'product.name'` -> nested) |
| `WITHOUT_ARRAY_WRAPPER` | no `[ ]` -> single record |
| `INCLUDE_NULL_VALUES` | keep nulls when "missing" means something |
| `ROOT('name')` | wrap in a named root |
```
SELECT Name, ListPrice, Color
FROM Production.Product
WHERE ProductID = @ProductID
FOR JSON AUTO;
-- [{"Name":"Mountain-500 Black, 48","ListPrice":564.99,"Color":"Black"}]

SELECT
    Name AS 'product.name',          --here dot = nested object
    ListPrice AS 'product.price',
    Size AS 'product.size'
FROM Production.Product
WHERE ProductID = @ProductID
FOR JSON PATH;
-- [{"product":{"name":"Mountain-500 Black, 48","price":564.99,"size":"48"}}]

SELECT Name, Size, Weight
FROM Production.Product
WHERE ProductID = @ProductID
FOR JSON PATH, WITHOUT_ARRAY_WRAPPER;   --here
```

## what to include
- include: name, description, specs, price
- skip: internal IDs, rowguid, ModifiedDate, warehouse codes, discontinued flag (unless relevant)
- every field = tokens = cost + context window -> keep records lean

## combine sources
- embed question -> `VECTOR_DISTANCE` -> join related tables -> `FOR JSON` into a variable
```
DECLARE @userQuestion NVARCHAR(1000) = 'Which pedals are compatible with the Mountain-500?';
DECLARE @questionVector VECTOR(1536);
DECLARE @context NVARCHAR(MAX);

SELECT @questionVector = AI_GENERATE_EMBEDDINGS(@userQuestion USE MODEL my_embedding_model);

SET @context = (                                --here subquery result -> variable
    SELECT TOP 3
        p.Name AS ProductName, p.Color, p.Size,
        pc.Name AS Category, pm.Name AS Model
    FROM Production.Product p
    INNER JOIN Production.ProductSubcategory ps ON p.ProductSubcategoryID = ps.ProductSubcategoryID
    INNER JOIN Production.ProductCategory pc ON ps.ProductCategoryID = pc.ProductCategoryID
    INNER JOIN Production.ProductModel pm ON p.ProductModelID = pm.ProductModelID
    ORDER BY VECTOR_DISTANCE('cosine', p.DescriptionVector, @questionVector)
    FOR JSON PATH
);
```

# Module 4
## chat message roles
| role | holds |
| --- | --- |
| `system` | rules/behavior (scope, tone, format) |
| `user` | retrieved context + question |
| `assistant` | earlier answers (multi-turn, optional) |
```
{
  "messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "Product information: {retrieved_data}\n\nCustomer question: {user_question}"}
  ]
}
```

## build the payload in T-SQL
- `JSON_OBJECT` + `JSON_ARRAY` -> valid JSON, escaping handled
```
DECLARE @systemMessage NVARCHAR(MAX) = 'You are a customer service assistant for Adventure Works. Answer questions using only the provided product information. Be concise and helpful.';
DECLARE @userMessage NVARCHAR(MAX) = 'Product information: ' + @context + CHAR(10) + CHAR(10) + 'Customer question: ' + @userQuestion;

DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT(
    'messages': JSON_ARRAY(                                         --here
        JSON_OBJECT('role': 'system', 'content': @systemMessage),
        JSON_OBJECT('role': 'user', 'content': @userMessage)
    ),
    'max_tokens': 500,
    'temperature': 0.5
);
```

## grounding
- your data = source of truth, not old training data
- good system message: set scope, allow "I don't know", set format
- `''` inside a string = escaped single quote
```
DECLARE @systemMessage NVARCHAR(MAX) =
'You are an Adventure Works product expert. Follow these rules:
1. Answer only using the product information provided
2. Do not invent features or specifications
3. If information is missing, tell the customer you''ll need to check
4. Keep responses under 100 words
5. Suggest related products when relevant';
```

## model settings
| setting | value | why |
| --- | --- | --- |
| `max_tokens` | 500–1000 | enough for a detailed product answer, caps cost |
| `temperature` | 0.3–0.5 (range 0–2) | low = consistent, factual -> what RAG wants |

# Module 5
## call the model
- `sp_invoke_external_rest_endpoint` -> `@url`, `@method`, `@payload`, `@credential`, `@response OUTPUT`
- return value 0 = HTTP 2xx, otherwise the HTTP status code
- `@credential` = same database scoped credential as external models (managed identity or API key) -> credential name = endpoint URL
```
DECLARE @response NVARCHAR(MAX);
DECLARE @returnValue INT;

EXECUTE @returnValue = sp_invoke_external_rest_endpoint     --here
    @url = N'https://<endpoint>.openai.azure.com/openai/deployments/<model>/chat/completions?api-version=<api-version>',
    @method = 'POST',
    @payload = @payload,
    @credential = [https://<endpoint>.openai.azure.com],
    @response = @response OUTPUT;
```

## parse the response
- response envelope: `$.response.status.http` (code, description) + API body under `$.result`
- answer at `$.result.choices[0].message.content` -> `JSON_VALUE` (scalar), `JSON_QUERY` for object/array
```
IF @returnValue = 0
    SET @answer = JSON_VALUE(@response, '$.result.choices[0].message.content');   --here
ELSE
    SELECT @returnValue AS HttpStatus,
           JSON_VALUE(@response, '$.response.status.http.description') AS ErrorDescription;
```

## errors
| status | meaning | do |
| --- | --- | --- |
| 429 | throttled | retry later / back off |
| 401, 403 | credential problem | check credential + role on the endpoint |
| other | endpoint down, bad request | log status, return friendly message |
```
IF @returnValue = 0
    SET @answer = JSON_VALUE(@response, '$.result.choices[0].message.content');
ELSE IF @returnValue = 429
    RAISERROR('Service is busy. Try again later.', 16, 1);
ELSE IF @returnValue IN (401, 403)
    RAISERROR('Authentication failed. Check your credential configuration.', 16, 1);
ELSE
BEGIN
    DECLARE @errorMsg NVARCHAR(500) = 'API call failed with status ' + CAST(@returnValue AS NVARCHAR(10));
    RAISERROR(@errorMsg, 16, 1);
END
```

## full RAG procedure
- embed -> retrieve -> build prompt -> call -> extract
```
CREATE PROCEDURE dbo.AskProductQuestion
    @Question NVARCHAR(1000),
    @Answer NVARCHAR(MAX) OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @questionVector VECTOR(1536), @context NVARCHAR(MAX),
            @payload NVARCHAR(MAX), @response NVARCHAR(MAX), @returnValue INT;

    -- 1 embed
    SELECT @questionVector = AI_GENERATE_EMBEDDINGS(@Question USE MODEL my_embedding_model);

    -- 2 retrieve
    SET @context = (
        SELECT TOP 3 p.Name AS ProductName, p.Color, p.Size, pm.Name AS Model
        FROM Production.Product p
        INNER JOIN Production.ProductModel pm ON p.ProductModelID = pm.ProductModelID
        ORDER BY VECTOR_DISTANCE('cosine', p.DescriptionVector, @questionVector)
        FOR JSON PATH
    );

    -- 3 augment
    SET @payload = JSON_OBJECT(
        'messages': JSON_ARRAY(
            JSON_OBJECT('role': 'system', 'content': 'You are an Adventure Works product assistant. Answer questions using only the provided product data.'),
            JSON_OBJECT('role': 'user', 'content': 'Products: ' + ISNULL(@context, '[]') + ' Question: ' + @Question)   --here ISNULL added
        ),
        'max_tokens': 500,
        'temperature': 0.5
    );

    -- 4 generate
    EXECUTE @returnValue = sp_invoke_external_rest_endpoint
        @url = N'https://adventureworks-openai.openai.azure.com/openai/deployments/gpt-5.2/chat/completions?api-version=2024-10-21',
        @method = 'POST',
        @payload = @payload,
        @credential = [https://adventureworks-openai.openai.azure.com],
        @response = @response OUTPUT;

    -- 5 extract
    IF @returnValue = 0
        SET @Answer = JSON_VALUE(@response, '$.result.choices[0].message.content');
    ELSE
        SET @Answer = 'Unable to process your question. Please try again.';
END;
```
```
DECLARE @a NVARCHAR(MAX);
EXEC dbo.AskProductQuestion @Question = N'Which pedals work with the Mountain-500?', @Answer = @a OUTPUT;
SELECT @a;
```
- add AI to an app by changing a stored procedure -> no new service

## note
- `NULL + 'text' = NULL` -> if retrieval finds nothing, `@context` is NULL and the whole user message becomes NULL -> added `ISNULL(@context, '[]')`
- lesson's first payload used `temperature 0.7` but recommends 0.3–0.5 -> changed to 0.5
- AdventureWorks `Production.Product` has no `Description` or `DescriptionVector` column -> descriptions live in `Production.ProductDescription`; vector column must be added + filled first (lesson 9). removed `Description` from the `WITHOUT_ARRAY_WRAPPER` example
- the "pedals for Mountain-500" query has no pedal filter or compatibility table -> just top 3 similar products; the model can't really know what fits
- no distance threshold -> unrelated rows still sent; consider `WHERE VECTOR_DISTANCE(...) < x`
- lesson shows `@retry_count = 3` on `sp_invoke_external_rest_endpoint` -> couldn't confirm this parameter in the docs, check before using
- question + retrieved text go straight into the prompt -> prompt injection risk, lesson doesn't mention it
- newer reasoning models use `max_completion_tokens` and may reject `temperature` -> check the model + `api-version`
- final procedure swallows all errors into one message -> log `@returnValue` in real use
- `sp_configure 'external rest endpoint enabled'` example is mine

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/design-implement-rag-with-sql/6-exercise-implement-rag-solution)

# Summary
- RAG = retrieve + augment + generate, all orchestrated in T-SQL; model runs outside SQL
- fits: changing data, traceable answers, privacy
- `FOR JSON` -> context; `JSON_OBJECT`/`JSON_ARRAY` -> payload; system message grounds the model; low temperature
- `sp_invoke_external_rest_endpoint` + database scoped credential -> `JSON_VALUE` on `$.result.choices[0].message.content`
- links
  - [sp_invoke_external_rest_endpoint](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql)
  - [intelligent applications and AI](https://learn.microsoft.com/en-us/azure/azure-sql/database/ai-artificial-intelligence-intelligent-applications)
  - [FOR JSON](https://learn.microsoft.com/en-us/sql/relational-databases/json/format-query-results-as-json-with-for-json-sql-server)
  - [AI FAQ](https://learn.microsoft.com/en-us/sql/sql-server/ai/artificial-intelligence-intelligent-applications-faq)
