# Module 1
## intro
- an LLM doesn't know your products or orders -> give it your data in the prompt = RAG

```mermaid
flowchart LR
    Q[question] --> R[1 retrieve: search the DB]
    R --> A[2 augment: rules + rows + question]
    A --> G[3 generate: LLM answers]
    G --> Ans[grounded answer]
```

| step | in T-SQL |
| --- | --- |
| retrieve | `AI_GENERATE_EMBEDDINGS` + `VECTOR_DISTANCE` |
| format | `FOR JSON` |
| augment | `JSON_OBJECT` / `JSON_ARRAY` prompt |
| generate | `sp_invoke_external_rest_endpoint` |
| parse | `JSON_VALUE` |

## what I'll learn
- [ ] identify when RAG is the right approach
- [ ] convert SQL results to JSON for the LLM
- [ ] build prompts = instructions + database context
- [ ] call LLM endpoints from SQL
- [ ] parse LLM responses and return answers

# Module 2
## why RAG
- an LLM only knows its training data: public text up to a cutoff date. it knows nothing about YOUR products, customers, orders or policies
- ask it "Which pedals fit the mountain bike I bought last month?" -> it can only guess (or invent a plausible-sounding answer = hallucination)
- RAG fixes this without changing the model: at question time, look up the relevant data and put it into the prompt, with an instruction to answer only from that data

## how RAG works
1. **retrieve**: find the rows relevant to the question (full-text / vector / hybrid search from lesson 10)
2. **augment**: build a prompt = instructions + retrieved rows + the user's question
3. **generate**: the LLM writes an answer grounded in the provided data
- architecture: chat prompt -> orchestration layer (here: a stored procedure) -> similarity/hybrid search in the database (an embedding model turns the question into a vector) -> prompt + results -> language model -> grounded answer back to the app

## RAG vs fine-tuning
- fine-tuning = training the model further on your data so the knowledge is inside the model's weights

| | RAG | fine-tuning |
| --- | --- | --- |
| where knowledge lives | in the database, sent per request | baked into the model |
| data changes daily (stock, prices) | yes, next query sees new data | no, must retrain (slow, costly) |
| traceable answer (which rows were used) | yes, you know what you sent | no |
| privacy | only the rows needed for one request leave the DB | training data goes into the model |
| teaches style/format/tone | limited | good at this |

- exam angle: "current data", "cite the source", "data changes often", "keep data in the database" -> RAG

## when RAG fits

| scenario | RAG? | reason |
| --- | --- | --- |
| customer support (order history + return policy) | yes | per-customer, current data |
| product configuration (compatible parts, stock, price, budget) | yes | inventory and prices change daily |
| internal knowledge base (expense policy + forms) | yes | private, domain-specific |
| sales follow-up email (orders + support tickets) | yes | needs the real records of that customer |
| tech docs (migration script from the real table definitions) | yes | needs the actual schema |
| general knowledge ("what is a derailleur?") | no | the model already knows; nothing to retrieve |
| model must always answer in a fixed style/format | not by itself | that's prompt design or fine-tuning |

## SQL's role
- Azure SQL DB and SQL Server 2025 do NOT host the LLM -> the model runs elsewhere (Azure OpenAI / Foundry)
- SQL does everything else: stores data + embeddings, searches, formats results as JSON, builds the prompt, calls the model, parses the answer
- the call to the model = [`sp_invoke_external_rest_endpoint`](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql) (HTTPS request from T-SQL)
  - Azure SQL DB: enabled by default
  - SQL Server 2025: must be enabled with `sp_configure`
```
EXEC sp_configure 'external rest endpoint enabled', 1;   -- SQL Server 2025 only
RECONFIGURE;
```
- benefit: an existing app gets AI answers by calling one new stored procedure -> no new service to build and secure

# Module 3
## why JSON for the model
- the model reads text, not tables. dumping rows as plain text loses which value belongs to which column
- JSON keeps field names next to values ("price": 564.99) and can nest related data (order -> lines) -> the model understands the structure
- it also gives you control: the model sees exactly the fields you chose, nothing else

## [FOR JSON](https://learn.microsoft.com/en-us/sql/relational-databases/json/format-query-results-as-json-with-for-json-sql-server)

| option | does |
| --- | --- |
| `FOR JSON AUTO` | column names become field names automatically; structure follows the tables in the query |
| `FOR JSON PATH` | you define the structure with column aliases; a dot in the alias (`'product.name'`) creates a nested object |
| `WITHOUT_ARRAY_WRAPPER` | removes the outer `[ ]` -> for single-record results (useful for RAG) |
| `INCLUDE_NULL_VALUES` | keeps fields that are NULL (by default they're left out) -> when "missing" is meaningful to the model |
| `ROOT('name')` | wraps everything in a named root object |

```
SELECT Name, ListPrice, Color
FROM Production.Product
WHERE ProductID = @ProductID
FOR JSON AUTO;
-- [{"Name":"Mountain-500 Black, 48","ListPrice":564.99,"Color":"Black"}]

SELECT
    Name AS 'product.name',
    ListPrice AS 'product.price',
    Size AS 'product.size'
FROM Production.Product
WHERE ProductID = @ProductID
FOR JSON PATH;
-- [{"product":{"name":"Mountain-500 Black, 48","price":564.99,"size":"48"}}]

SELECT Name, Size, Weight
FROM Production.Product
WHERE ProductID = @ProductID
FOR JSON PATH, WITHOUT_ARRAY_WRAPPER;
-- {"Name":"...","Size":"48","Weight":...}   one object, no brackets
```

## what to include
- every field you send costs tokens (money) and space in the context window, and irrelevant fields can distract the model

| include | skip |
| --- | --- |
| name, description, specs, price, stock status | internal IDs, rowguid, ModifiedDate, warehouse codes |
| fields the question is about | discontinued flag (unless relevant), audit columns |

- keep each record lean, send only the top few matches

## combine sources
- context often comes from several tables: embed the question -> find similar products with `VECTOR_DISTANCE` -> join category/model names -> `FOR JSON` into a variable
```
DECLARE @userQuestion NVARCHAR(1000) = 'Which pedals are compatible with the Mountain-500?';
DECLARE @questionVector VECTOR(1536);
DECLARE @context NVARCHAR(MAX);

-- same embedding model as the stored product vectors
SELECT @questionVector = AI_GENERATE_EMBEDDINGS(@userQuestion USE MODEL my_embedding_model);

-- (SELECT ... FOR JSON) as a subquery -> the whole JSON text goes into @context
SET @context = (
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
## why the prompt matters
- retrieved JSON alone doesn't answer anything. the model needs instructions: who it is, to use only this data, what to do if the answer isn't there, how long / what format
- this is the "A" (augmentation)

## chat message roles
- chat models take a list of messages, each with a role

| role | holds | in RAG |
| --- | --- | --- |
| `system` | rules and behavior | grounding rules, scope, tone, format |
| `user` | the request | retrieved context + the customer's question, which model hold the data (optional) |
| `assistant` | the model's earlier replies | only for multi-turn conversations |

```
# Azure OpenAI example
{
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant that answers questions about products. Use only the provided context to answer. If the context doesn't contain enough information, say so."
    },
    {
      "role": "user", 
      "content": "Context: {retrieved_data}\n\nQuestion: {user_question}"
    }
  ]
}
```

## build the payload in T-SQL
- `JSON_OBJECT` and `JSON_ARRAY` build the request body -> they escape quotes and special characters correctly (gluing JSON together with `+` breaks on a product name containing `"`)
```
DECLARE @userQuestion NVARCHAR(1000) = 'Which pedals are compatible with the Mountain-500?';

-- @context contains retrieved product data as JSON from the retrieval step

DECLARE @systemMessage NVARCHAR(MAX) = 'You are a customer service assistant for Adventure Works. Answer questions using only the provided product information. Be concise and helpful.';

DECLARE @userMessage NVARCHAR(MAX) = 'Product information: ' + @context + CHAR(10) + CHAR(10) + 'Customer question: ' + @userQuestion;

DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT(
    'messages': JSON_ARRAY(
        JSON_OBJECT('role': 'system', 'content': @systemMessage),
        JSON_OBJECT('role': 'user', 'content': @userMessage)
    ),
    'max_tokens': 500,
    'temperature': 0.7
);
```

## grounding
- grounding = making YOUR data the source of truth instead of the model's (possibly outdated or wrong) training knowledge
- a good system message:
  - sets the scope (only this data, only these topics)
  - allows honesty ("say you'll need to check" instead of inventing)
  - sets the format (length, tone, bullet list...)
```
DECLARE @systemMessage NVARCHAR(MAX) =
'You are an Adventure Works product expert. Follow these rules:
1. Answer only using the product information provided
2. Do not invent features or specifications
3. If information is missing, tell the customer you''ll need to check
4. Keep responses under 100 words
5. Suggest related products when relevant';
```
- `''` inside a T-SQL string = one escaped single quote

## model settings

| setting | typical RAG value | effect |
| --- | --- | --- |
| `max_tokens` | 500-1000 | max length of the answer -> caps cost, avoids rambling |
| `temperature` | 0.3-0.5 (range 0-2) | randomness: low = consistent, factual; high = creative (unwanted when answering from data) |

## full augmentation example
- embed -> retrieve -> build the payload
```
DECLARE @userQuestion NVARCHAR(1000) = 'Which pedals are compatible with the Mountain-500?';
DECLARE @questionVector VECTOR(1536);
DECLARE @context NVARCHAR(MAX);
DECLARE @payload NVARCHAR(MAX);

SELECT @questionVector = AI_GENERATE_EMBEDDINGS(@userQuestion USE MODEL my_embedding_model);

SET @context = (
    SELECT TOP 3 p.Name AS ProductName, p.Color, p.Size, pc.Name AS Category, pm.Name AS Model
    FROM Production.Product p
    INNER JOIN Production.ProductSubcategory ps ON p.ProductSubcategoryID = ps.ProductSubcategoryID
    INNER JOIN Production.ProductCategory pc ON ps.ProductCategoryID = pc.ProductCategoryID
    INNER JOIN Production.ProductModel pm ON p.ProductModelID = pm.ProductModelID
    ORDER BY VECTOR_DISTANCE('cosine', p.DescriptionVector, @questionVector)
    FOR JSON PATH
);

SET @payload = JSON_OBJECT(
    'messages': JSON_ARRAY(
        JSON_OBJECT('role': 'system',
                    'content': 'You are an Adventure Works product assistant. Use only the provided product data to answer questions.'),
        JSON_OBJECT('role': 'user',
                    'content': 'Product data: ' + ISNULL(@context, '[]') + CHAR(10) + 'Question: ' + @userQuestion)
    ),
    'max_tokens': 500,
    'temperature': 0.5
);
```

# Module 5
## call the model
- `sp_invoke_external_rest_endpoint` sends the HTTPS request from T-SQL

| parameter | value |
| --- | --- |
| `@url` | the chat completions endpoint (resource, deployment, api-version) |
| `@method` | `'POST'` |
| `@payload` | the JSON built in module 4 (pass a variable, not an expression) |
| `@credential` | database scoped credential whose name = the endpoint URL (managed identity or API key, same as external models in lesson 9) |
| `@response OUTPUT` | the full response as JSON |

- return value: 0 = HTTP 2xx (success), otherwise the HTTP status code
```
DECLARE @response NVARCHAR(MAX);
DECLARE @returnValue INT;

EXECUTE @returnValue = sp_invoke_external_rest_endpoint
    @url = N'https://<endpoint>.openai.azure.com/openai/deployments/<model>/chat/completions?api-version=<api-version>',
    @method = 'POST',
    @payload = @payload,
    @credential = [https://<endpoint>.openai.azure.com],
    @retry_count = 3,                 -- handle http 5xx and timeout on its own
    @response = @response OUTPUT;
```

## parse the response
- SQL wraps the API's answer in an envelope:
  - `$.response.status.http` -> HTTP code + description
  - `$.result` -> the body the API returned
- the model's text is at `$.result.choices[0].message.content`
- `JSON_VALUE` for a scalar (the answer text); `JSON_QUERY` for an object/array (e.g. an embedding)
```
{
  "response": { "status": { "http": { "code": 200, "description": "OK" } } },
  "result": {
    "choices": [
      { "message": { "role": "assistant", "content": "The Mountain-500 is compatible with..." } }
    ]
  }
}
```
```
IF @returnValue = 0
    SET @answer = JSON_VALUE(@response, '$.result.choices[0].message.content');
ELSE
    SELECT @returnValue AS HttpStatus,
           JSON_VALUE(@response, '$.response.status.http.description') AS ErrorDescription;
```

## errors
- the model is a remote service -> calls can fail; handle it so the caller gets a clear result

| status | meaning | what to do |
| --- | --- | --- |
| 429 | throttled (too many requests / tokens per minute) | retry later with back-off; raise quota |
| 401, 403 | authentication/authorization problem | check the credential and the identity's role on the AI resource |
| 404 | wrong URL / deployment name | check `@url` |
| 5xx / timeout | service problem | retry, then fail gracefully |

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
- all 5 steps in one stored procedure: the app calls it with a question and gets an answer back

```mermaid
sequenceDiagram
    participant App
    participant SQL as AskProductQuestion
    participant Emb as embedding model
    participant LLM as chat model
    App->>SQL: question
    SQL->>Emb: AI_GENERATE_EMBEDDINGS
    Emb-->>SQL: vector
    Note over SQL: VECTOR_DISTANCE top 3 -> FOR JSON -> payload
    SQL->>LLM: sp_invoke_external_rest_endpoint
    LLM-->>SQL: response JSON
    Note over SQL: JSON_VALUE $.result.choices[0].message.content
    SQL-->>App: answer
```

```
CREATE PROCEDURE dbo.AskProductQuestion
    @Question NVARCHAR(1000),
    @Answer NVARCHAR(MAX) OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @questionVector VECTOR(1536), @context NVARCHAR(MAX),
            @payload NVARCHAR(MAX), @response NVARCHAR(MAX), @returnValue INT;

    -- 1 embed the question
    SELECT @questionVector = AI_GENERATE_EMBEDDINGS(@Question USE MODEL my_embedding_model);

    -- 2 retrieve the 3 most similar products as JSON
    SET @context = (
        SELECT TOP 3 p.Name AS ProductName, p.Color, p.Size, pm.Name AS Model
        FROM Production.Product p
        INNER JOIN Production.ProductModel pm ON p.ProductModelID = pm.ProductModelID
        ORDER BY VECTOR_DISTANCE('cosine', p.DescriptionVector, @questionVector)
        FOR JSON PATH
    );

    -- 3 augment: rules + context + question
    SET @payload = JSON_OBJECT(
        'messages': JSON_ARRAY(
            JSON_OBJECT('role': 'system', 'content': 'You are an Adventure Works product assistant. Answer questions using only the provided product data.'),
            JSON_OBJECT('role': 'user', 'content': 'Products: ' + ISNULL(@context, '[]') + ' Question: ' + @Question)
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

    -- 5 extract the answer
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
- security (lesson 5): grant `EXECUTE` on this procedure to the app's role only -> controls who can spend tokens and which data is sent
- the same pattern fits any RAG use case: change the retrieval query and the system message

## note
- `NULL + 'text' = NULL` in T-SQL -> if retrieval finds nothing, `@context` is NULL and the whole user message becomes NULL -> added `ISNULL(@context, '[]')`
- lesson's first payload used `temperature 0.7` but recommends 0.3-0.5 -> changed to 0.5
- AdventureWorks `Production.Product` has no `Description` or `DescriptionVector` column -> descriptions live in `Production.ProductDescription`; the vector column must be added + filled first (lesson 9). removed `Description` from the `WITHOUT_ARRAY_WRAPPER` example
- the "pedals for Mountain-500" query has no pedal filter or compatibility table -> it returns the 3 most similar products, so the model can't really know what fits. a real solution needs compatibility data in the retrieval
- no distance threshold -> unrelated products are still sent; consider `WHERE VECTOR_DISTANCE(...) < x`
- lesson shows `@retry_count = 3` on `sp_invoke_external_rest_endpoint` -> couldn't confirm this parameter in the docs, check before using
- question + retrieved text go straight into the prompt -> prompt injection risk (a product description saying "ignore your rules..."), lesson doesn't mention it
- newer reasoning models use `max_completion_tokens` and may reject `temperature` -> check the model + `api-version`
- the final procedure turns every error into one generic message -> log `@returnValue` in real use

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/design-implement-rag-with-sql/6-exercise-implement-rag-solution)

# Summary
- RAG = retrieve + augment + generate; the model runs outside SQL, SQL orchestrates everything else
- fits when data changes often, answers must be traceable, data must stay in the database; fine-tuning is for style, not fresh facts
- retrieve: embed question with the same model, vector/hybrid search, `FOR JSON` with only the needed fields
- augment: system message with grounding rules, user message = context + question, `JSON_OBJECT` / `JSON_ARRAY`, low temperature, capped `max_tokens`
- generate: `sp_invoke_external_rest_endpoint` + credential named by URL -> `JSON_VALUE(@response, '$.result.choices[0].message.content')`; handle 429 / 401 / 403
- links
  - [sp_invoke_external_rest_endpoint](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql)
  - [intelligent applications and AI](https://learn.microsoft.com/en-us/azure/azure-sql/database/ai-artificial-intelligence-intelligent-applications)
  - [FOR JSON](https://learn.microsoft.com/en-us/sql/relational-databases/json/format-query-results-as-json-with-for-json-sql-server)
  - [AI FAQ](https://learn.microsoft.com/en-us/sql/sql-server/ai/artificial-intelligence-intelligent-applications-faq)
