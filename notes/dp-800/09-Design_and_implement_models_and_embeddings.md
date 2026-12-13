# Module 1
## intro
- scenario: retail team on Azure SQL Database (product catalog, customer reviews, support docs)
  - generate embeddings from product descriptions
  - semantic search across support articles
  - keep embeddings current as content changes
  - all in T-SQL with external models + built-in AI functions -> AI stays close to the data
- Azure SQL DB + Fabric SQL: external models, `VECTOR` data type, built-in AI functions
- semantic search + RAG need embeddings and vector search -> no data movement to another system

## what I'll learn
- [ ] evaluate AI models for SQL workloads
- [ ] create and manage external models (AI endpoints from T-SQL)
- [ ] design embeddings + chunking strategies
- [ ] generate and store embeddings with built-in AI functions
- [ ] choose a maintenance approach to keep embeddings in sync

# Module 2
## model characteristics
| characteristic | why it matters |
| --- | --- |
| modalities | text only vs images/structured data -> depends on stored data + scenario |
| language support | multilingual users/content |
| size/capacity | bigger = better reasoning but more cost + latency; small models OK for embeddings |
| structured output | JSON output easier to process in SQL |

## models + Azure SQL data
- relational storage + `VECTOR` type + vector functions in one database
- **RAG**: retrieve relevant rows -> pass to model as context -> answer grounded in your data
| concept | meaning |
| --- | --- |
| token | unit a model processes (word, part of word, punctuation) |
| embedding | data represented as a vector of numbers |
| vector search | compare embeddings -> semantic similarity |
| hybrid search | vector similarity + normal SQL (`WHERE`, `JOIN`, full-text BM25) in one query |

## tokens -> cost and design
- "hamburger" -> "ham", "bur", "ger"; "the" -> 1 token (depends on the model's tokenizer)
- input limit per request (e.g. 8K or 128K tokens) -> limits how much context fits in RAG
- cost: providers charge per token (input + output priced separately)
- token limits drive chunk size + how much context you send

## [Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/foundry-models-overview)
- model catalog: text, embeddings, reasoning, multimodal
- shows capabilities, benchmarks, versions, lifecycle status -> evaluate before connecting
- choose by: data type/format, performance + scale, language/modality, deployment + lifecycle

# Module 3
## [external models](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-model-transact-sql)
- database object storing AI endpoint metadata: URL, authentication, model config
- model does NOT run inside SQL -> SQL calls the external AI service when an AI function runs
- reusable across queries, managed centrally (permissions, naming, scripted deployment like other schema objects)
| statement | does |
| --- | --- |
| `CREATE EXTERNAL MODEL` | define model + endpoint (doesn't call the model) |
| `ALTER EXTERNAL MODEL` | change endpoint/credential/config -> dependent queries unchanged |
| `DROP EXTERNAL MODEL` | remove |

## step 1: database scoped credential
| auth | how | where |
| --- | --- | --- |
| Managed Identity (recommended) | database identity + **Cognitive Services OpenAI User** role on the Azure OpenAI resource | Azure SQL DB |
| API key | key sent in HTTP headers | Azure SQL DB + SQL Server 2025 |
- don't hardcode API keys in T-SQL -> managed identity = no key rotation
```
-- Managed Identity (credential name = endpoint URL)
CREATE DATABASE SCOPED CREDENTIAL [https://<resource-name>.cognitiveservices.azure.com/]
    WITH IDENTITY = 'Managed Identity',                                  --here
    SECRET = '{"resourceid":"https://cognitiveservices.azure.com"}';

-- API key
CREATE DATABASE SCOPED CREDENTIAL [https://<resource-name>.cognitiveservices.azure.com/]
    WITH IDENTITY = 'HTTPEndpointHeaders',                               --here
    SECRET = '{"api-key":"<your-api-key>"}';

-- callers need this permission
GRANT EXECUTE ANY EXTERNAL ENDPOINT TO [user_or_role];
```

## step 2: create the external model
```
CREATE EXTERNAL MODEL my_external_model
WITH (
    LOCATION   = 'https://<resource-name>.cognitiveservices.azure.com/openai/deployments/<deployment-name>/embeddings?api-version=<api-version>',
    API_FORMAT = 'Azure OpenAI',
    MODEL_TYPE = EMBEDDINGS,                                   --here
    MODEL      = 'text-embedding-3-small',
    CREDENTIAL = [https://<resource-name>.cognitiveservices.azure.com/],
    PARAMETERS = '{"dimensions":1536}'
);

-- change later without touching queries
ALTER EXTERNAL MODEL my_external_model
SET (LOCATION = 'https://<new-resource>.cognitiveservices.azure.com/openai/deployments/<deployment-name>/embeddings?api-version=<api-version>');
```

## step 3: use it in AI functions
- no endpoint/auth details in the query
```
SELECT id,
       AI_GENERATE_EMBEDDINGS(description USE MODEL my_external_model) AS embedding --here
FROM dbo.documents;
```

# Module 4
## how vectors are created
- the AI MODEL creates the vector, SQL only stores + compares it
- "lightweight hiking backpack" -> `[0.12, -0.87, 0.45, 0.31, ...]`
- "compact backpack for day hikes" -> `[0.10, -0.85, 0.47, 0.29, ...]` -> close vectors = related meaning

## what to embed
| embed? | data | reason |
| --- | --- | --- |
| yes | descriptions, titles, free text | carries semantic meaning |
| no | IDs, numbers, operational metadata | no meaning, wastes tokens, worse similarity -> filter with `WHERE` instead |

## input size + chunking
- models have token limits per request -> long text must be split
- one embedding = one focused idea; mixing topics hurts similarity
| chunk size | problem |
| --- | --- |
| too large | exceeds token limit, meaning diluted |
| too small | loses context |
- chunking rules in SQL near the source -> change chunk size by editing the query, not app code
```
SELECT d.id, c.chunk, c.chunk_order
FROM dbo.documents AS d
CROSS APPLY AI_GENERATE_CHUNKS(SOURCE = d.description, CHUNK_TYPE = FIXED, CHUNK_SIZE = 500) AS c; --here one row per chunk
```
- tip: store vectors in a SEPARATE table from source text -> easy to track storage + rebuild embeddings

# Module 5
## generate embeddings
- `AI_GENERATE_EMBEDDINGS` sends text to the external model -> returns vector
- usually initial load / batch -> store with source row or in related table
- `VECTOR(n)` must match the model's output dimensions
```
CREATE TABLE dbo.documents
(
    id INT PRIMARY KEY,
    description NVARCHAR(MAX),
    embedding VECTOR(1536)                  --here = model dimensions
);

UPDATE dbo.documents
SET embedding = AI_GENERATE_EMBEDDINGS(description USE MODEL my_embedding_model)
WHERE embedding IS NULL;                    -- only rows without embeddings

-- chunk + embed into a separate table
INSERT INTO dbo.document_chunks (document_id, chunk_order, chunk_text, embedding)
SELECT d.id, c.chunk_order, c.chunk,
       AI_GENERATE_EMBEDDINGS(c.chunk USE MODEL my_embedding_model)
FROM dbo.documents AS d
CROSS APPLY AI_GENERATE_CHUNKS(SOURCE = d.description, CHUNK_TYPE = FIXED, CHUNK_SIZE = 500) AS c;
```
- generation = HOW vectors are made; maintenance = WHEN they are refreshed

## maintenance methods
- insert/update/delete -> embeddings become stale
| method | how | trade-off |
| --- | --- | --- |
| table triggers | mark rows for regeneration (or regenerate) on insert/update | fast but adds work to every write (don't call model inside the trigger) |
| Change Tracking | records which rows changed -> background job re-embeds in batches | balanced latency + performance |
| CDC | before/after values -> async regeneration from change tables | high-volume workloads |
| Azure Functions SQL trigger | function reacts to changes, embeds outside the engine | scales independently |
| Azure Logic Apps | low-code workflow checks changed rows, calls embedding service | easy, periodic |
| Change Event Streaming (CES) | DML changes -> Event Hubs near real time, many consumers | keeps work out of transactions |
| Microsoft Foundry | manage/evaluate/host embedding models | another process detects changes |
- choose by data volume, update frequency, latency needed, where generation runs
- tightly coupled (triggers, Change Tracking) vs decoupled/async (CDC, CES, Functions)
```
-- simple pattern: trigger marks rows, batch job re-embeds
CREATE TRIGGER trg_documents_reembed ON dbo.documents
AFTER INSERT, UPDATE
AS
BEGIN
    IF UPDATE(description)
        UPDATE d SET embedding = NULL               --here mark stale
        FROM dbo.documents d
        INNER JOIN inserted i ON d.id = i.id;
END;
-- scheduled job: UPDATE ... SET embedding = AI_GENERATE_EMBEDDINGS(...) WHERE embedding IS NULL
```

## note
- `AI_GENERATE_CHUNKS` returns `chunk`, `chunk_order`, `chunk_offset`, `chunk_length`; `CHUNK_SIZE` is in characters (lesson's sample output of 2 short chunks doesn't match size 500)
- lesson's `UPDATE` had no `WHERE` -> re-embeds every row every time (cost) -> added `WHERE embedding IS NULL`
- calling the model synchronously inside a trigger slows every write -> mark rows and embed later
- `ALTER EXTERNAL MODEL` example is mine (lesson had no syntax) -> check docs
- `PARAMETERS '{"dimensions":<n>}'` -> must be a number matching `VECTOR(n)`
- larger models don't use more tokens for the same text, they cost more per token

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/design-implement-models-embeddings-with-sql/06-exercise-generate-update-embeddings-sql)

# Summary
- evaluate models: modality, language, size, structured output
- external models = endpoint metadata as database objects, used by AI functions
- embed meaningful text, chunk with `AI_GENERATE_CHUNKS`
- generate with `AI_GENERATE_EMBEDDINGS`, keep in sync with a maintenance method
- links
  - [generative AI with Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/ai-artificial-intelligence-intelligent-applications)
  - [vector data type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type)
  - [Foundry model catalog](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/foundry-models-overview)
  - [CREATE EXTERNAL MODEL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-model-transact-sql)
