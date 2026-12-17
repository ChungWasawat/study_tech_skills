# Module 1
## intro
- goal: search by meaning, not exact words -> needs embeddings (text turned into numbers)
- SQL does it in T-SQL: the model runs outside, SQL calls it and stores the vectors

```mermaid
flowchart LR
    A[choose model] --> B[CREATE EXTERNAL MODEL]
    B --> C[pick text + chunk it]
    C --> D[AI_GENERATE_EMBEDDINGS]
    D --> E[(VECTOR column)]
    E --> F[keep in sync on changes]
```

| term | meaning |
| --- | --- |
| embedding | vector that represents the meaning of a text |
| external model | database object pointing to an AI endpoint |
| chunk | a smaller piece of a long text, embedded separately |

- foundation for lesson 10 (search) and lesson 11 (RAG)

## what I'll learn
- [ ] evaluate AI models for SQL workloads
- [ ] create and manage external models (AI endpoints from T-SQL)
- [ ] design embeddings + chunking strategies
- [ ] generate and store embeddings with built-in AI functions
- [ ] choose a maintenance approach to keep embeddings in sync

# Module 2
## model characteristics
- different tasks need different models: an embedding model turns text into vectors; a chat model writes answers. picking the wrong size or type wastes money or gives bad results

| characteristic | why it matters |
| --- | --- |
| modalities | text only, or also images / structured data -> must match what you store and the scenario |
| language support | multilingual users or content need a multilingual model, or similarity across languages fails |
| size / capacity | bigger = better reasoning, but more cost per token and more latency; small models are usually enough for embeddings |
| structured output | a model that can return JSON is much easier to process in SQL (`JSON_VALUE`) |

## models + Azure SQL data
- one database holds relational data + `VECTOR` columns + vector functions -> no separate vector database to sync
- **RAG** (retrieval augmented generation): retrieve relevant rows -> give them to the model as context -> the model answers from YOUR data instead of guessing

| concept | meaning |
| --- | --- |
| token | the unit a model reads and bills: a word, part of a word, or punctuation |
| embedding | a piece of data represented as a vector (list of numbers) that captures its meaning |
| vector search | compare embeddings -> find items with similar meaning |
| hybrid search | vector similarity + normal SQL (`WHERE`, `JOIN`, full-text) in one query |

## tokens -> cost and design
- models don't read characters or words, they read tokens. "hamburger" may be 3 tokens ("ham", "bur", "ger"), "the" is 1 -> depends on the model's tokenizer
- each model has a max input per request (e.g. 8K tokens for many embedding models, 128K for large chat models) -> limits how much text one embedding can cover and how much context fits in a RAG prompt
- cost: providers charge per token, input and output priced separately
- so tokens drive 2 design decisions: chunk size (module 4) and how many retrieved rows you send to the model (lesson 11)

## [Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/foundry-models-overview)
- Azure's model catalog: text, embedding, reasoning, multimodal models from Microsoft, OpenAI and others
- shows capabilities, benchmarks, versions, lifecycle status (preview, GA, retirement date) -> evaluate before you connect SQL to a model
- choose by: data type/format, performance + scale, language/modality, deployment options + lifecycle (a model retiring next year = migration work)

# Module 3
## [external models](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-model-transact-sql)
- problem: if every query had to contain the endpoint URL, API version and key, changing the model would mean editing every query, and keys would be everywhere
- an external model = a database object that stores the endpoint metadata: URL, model type, credential, parameters. queries just say `USE MODEL my_model`
- the model does NOT run inside SQL -> SQL calls the external AI service over HTTPS when an AI function runs

```mermaid
flowchart LR
    Q[SELECT AI_GENERATE_EMBEDDINGS ... USE MODEL m] --> M[external model m: URL, format, type]
    M --> C[database scoped credential]
    C -->|HTTPS| O[Azure OpenAI endpoint]
    O -->|vector| Q
```

- because it's a schema object: managed centrally, permissions, naming conventions, scripted and deployed like tables (database projects, lesson 7)

| statement | does |
| --- | --- |
| `CREATE EXTERNAL MODEL` | registers the model + endpoint (doesn't call it yet) |
| `ALTER EXTERNAL MODEL` | change endpoint / credential / config -> every query using it keeps working unchanged |
| `DROP EXTERNAL MODEL` | remove |

## step 1: database scoped credential
- how SQL authenticates to the AI endpoint

| auth | how | where |
| --- | --- | --- |
| Managed Identity (recommended) | the SQL server's own Entra identity, given the **Cognitive Services OpenAI User** role on the Azure OpenAI resource | Azure SQL DB |
| API key | key stored in the credential and sent as an HTTP header | Azure SQL DB + SQL Server 2025 |

- managed identity: no key in the database, nothing to rotate or leak (same idea as lesson 5 module 7)
- the credential name is the endpoint URL -> SQL picks the credential whose name matches the URL it's calling
```
-- Managed Identity
CREATE DATABASE SCOPED CREDENTIAL [https://<resource-name>.cognitiveservices.azure.com/]
    WITH IDENTITY = 'Managed Identity',
    SECRET = '{"resourceid":"https://cognitiveservices.azure.com"}';   -- which resource to get a token for

-- API key
CREATE DATABASE SCOPED CREDENTIAL [https://<resource-name>.cognitiveservices.azure.com/]
    WITH IDENTITY = 'HTTPEndpointHeaders',
    SECRET = '{"api-key":"<your-api-key>"}';                           -- sent as the api-key header

-- users/roles that run AI functions need this
GRANT EXECUTE ANY EXTERNAL ENDPOINT TO [user_or_role];
```
- a database master key must exist before creating a database scoped credential

## step 2: create the external model
- `LOCATION` = full endpoint URL incl. deployment and API version
- `API_FORMAT` = the request/response format (`'Azure OpenAI'`, `'OpenAI'`, `'Ollama'`...)
- `MODEL_TYPE = EMBEDDINGS` = what it's used for
- `PARAMETERS` = extra request settings, e.g. dimensions (text-embedding-3 models can return shorter vectors)
```
CREATE EXTERNAL MODEL my_external_model
WITH (
    LOCATION   = 'https://<resource-name>.cognitiveservices.azure.com/openai/deployments/<deployment-name>/embeddings?api-version=<api-version>',
    API_FORMAT = 'Azure OpenAI',
    MODEL_TYPE = EMBEDDINGS,
    MODEL      = 'text-embedding-3-small',
    CREDENTIAL = [https://<resource-name>.cognitiveservices.azure.com/],
    PARAMETERS = '{"dimensions":1536}'
);

-- move to another resource later, queries don't change
ALTER EXTERNAL MODEL my_external_model
SET (LOCATION = 'https://<new-resource>.cognitiveservices.azure.com/openai/deployments/<deployment-name>/embeddings?api-version=<api-version>');
```
- careful: changing to a DIFFERENT embedding model (not just a new endpoint) makes old and new vectors incomparable -> all stored embeddings must be regenerated

## step 3: use it in AI functions
- the query only names the model; endpoint, auth and API details are hidden
```
SELECT id,
       AI_GENERATE_EMBEDDINGS(description USE MODEL my_external_model) AS embedding
FROM dbo.documents;
```

# Module 4
## how vectors are created
- the AI MODEL creates the vector; SQL only stores and compares it
- texts with similar meaning get vectors that point in a similar direction, even with no words in common:
  - "lightweight hiking backpack" -> `[0.12, -0.87, 0.45, 0.31, ...]`
  - "compact backpack for day hikes" -> `[0.10, -0.85, 0.47, 0.29, ...]` -> close vectors = related meaning
- vectors are only comparable if made by the SAME model (same vector space, same dimensions) -> the query text must be embedded with the same model as the stored rows

## what to embed

| embed? | data | reason |
| --- | --- | --- |
| yes | descriptions, titles, reviews, articles (free text) | carries meaning a user might search for |
| no | IDs, prices, quantities, dates, status codes | no semantic meaning, wastes tokens, makes similarity worse -> filter these with a normal `WHERE` instead |

- often useful: combine a few text fields into one string before embedding (name + category + description) so the vector has enough context

## input size + chunking
- models have a token limit per request, and one vector can only represent so much -> long documents must be split into chunks, each embedded separately
- goal: one chunk = one focused idea. a vector of a 20-page manual is an average of everything, so it matches nothing well

```mermaid
flowchart LR
    D[long document] --> C1[chunk 1] --> E1[vector 1]
    D --> C2[chunk 2] --> E2[vector 2]
    D --> C3[chunk 3] --> E3[vector 3]
```

| chunk size | problem |
| --- | --- |
| too large | may exceed the token limit; meaning gets diluted -> poor matches |
| too small | loses context ("it" without knowing what "it" is) -> poor matches |

- common practice: a few hundred tokens per chunk, sometimes with overlap so sentences cut at the boundary aren't lost
- doing chunking in SQL, next to the data -> to change the chunk size you edit a query, not app code
```
SELECT d.id, c.chunk, c.chunk_order
FROM dbo.documents AS d
CROSS APPLY AI_GENERATE_CHUNKS(SOURCE = d.description, CHUNK_TYPE = FIXED, CHUNK_SIZE = 500) AS c;
-- one output row per chunk; chunk_order keeps the original sequence
```
- store chunk vectors in a SEPARATE table from the source text (document_id, chunk_order, chunk_text, embedding) -> one document can have many chunks, and you can drop and rebuild all embeddings without touching the source

# Module 5
## generate embeddings
- `AI_GENERATE_EMBEDDINGS(text USE MODEL m)` sends the text to the external model and returns a vector
- usually done as an initial bulk load, then incrementally for new/changed rows
- the `VECTOR(n)` column size must equal the model's output dimensions, or the insert fails
- every call costs tokens -> never re-embed rows that haven't changed
```
CREATE TABLE dbo.documents
(
    id INT PRIMARY KEY,
    description NVARCHAR(MAX),
    embedding VECTOR(1536)                  -- = model dimensions
);

-- only rows that don't have an embedding yet
UPDATE dbo.documents
SET embedding = AI_GENERATE_EMBEDDINGS(description USE MODEL my_embedding_model)
WHERE embedding IS NULL;

-- long text: chunk + embed into a separate table
INSERT INTO dbo.document_chunks (document_id, chunk_order, chunk_text, embedding)
SELECT d.id, c.chunk_order, c.chunk,
       AI_GENERATE_EMBEDDINGS(c.chunk USE MODEL my_embedding_model)
FROM dbo.documents AS d
CROSS APPLY AI_GENERATE_CHUNKS(SOURCE = d.description, CHUNK_TYPE = FIXED, CHUNK_SIZE = 500) AS c;
```
- large tables: process in batches (`TOP (1000) ... WHERE embedding IS NULL` in a loop) -> avoids long transactions and endpoint throttling (HTTP 429)
- generation = HOW vectors are made; maintenance = WHEN they are refreshed

## maintenance methods
- after an insert/update/delete of the source text, the stored embedding no longer matches -> search returns outdated results
- options, from tightly coupled to fully async:

| method | how it works | trade-off |
| --- | --- | --- |
| table triggers | on insert/update, mark the row as stale (or regenerate) | simple; but anything heavy in a trigger slows every write, so don't call the model inside it |
| Change Tracking | SQL records which rows changed; a background job re-embeds them in batches | light, balanced latency vs load |
| CDC | change tables with before/after values; async job regenerates | fits high-volume workloads, also gives history |
| Azure Functions SQL trigger | a function runs on changes (uses Change Tracking) and embeds outside the engine | scales independently of the database |
| Azure Logic Apps | low-code workflow periodically finds changed rows and calls the embedding service | easy, not real-time |
| Change Event Streaming (CES) | changes pushed to Event Hubs in near real time; consumers re-embed | work stays out of the transaction, many consumers |
| Microsoft Foundry | manage, evaluate, host the embedding models | another process still has to detect changes |

- choose by: data volume, how often rows change, how fresh search must be, and where you want the embedding work to run

| situation | pick | reason |
| --- | --- | --- |
| small table, few updates | trigger marks stale + scheduled job | simplest |
| frequent updates, minutes of delay OK | Change Tracking + batch job / Functions trigger | no extra write cost, batched calls |
| high volume, many systems react to changes | CES or CDC | async, decoupled |

```
-- simple pattern: trigger only marks rows, a scheduled job re-embeds
CREATE TRIGGER trg_documents_reembed ON dbo.documents
AFTER INSERT, UPDATE
AS
BEGIN
    IF UPDATE(description)                          -- only when the embedded text changed
        UPDATE d SET embedding = NULL               -- mark stale, no model call here
        FROM dbo.documents d
        INNER JOIN inserted i ON d.id = i.id;
END;
-- scheduled job: UPDATE ... SET embedding = AI_GENERATE_EMBEDDINGS(...) WHERE embedding IS NULL
```

## note
- `AI_GENERATE_CHUNKS` returns `chunk`, `chunk_order`, `chunk_offset`, `chunk_length`; `CHUNK_SIZE` is in characters (lesson's sample output of 2 short chunks doesn't match size 500)
- lesson's `UPDATE` had no `WHERE` -> re-embeds every row every run (cost) -> added `WHERE embedding IS NULL`
- calling the model synchronously in a trigger slows every write -> mark rows and embed later
- `ALTER EXTERNAL MODEL` example is mine (lesson had no syntax) -> check docs
- `PARAMETERS '{"dimensions":<n>}'` must be a number matching `VECTOR(n)`
- larger models don't use more tokens for the same text; they cost more per token
- batching + throttling advice is mine, not in the lesson

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/design-implement-models-embeddings-with-sql/06-exercise-generate-update-embeddings-sql)

# Summary
- evaluate models by modality, language, size, structured output; tokens drive cost and chunk size
- external model = endpoint metadata as a database object (credential with managed identity or API key, `GRANT EXECUTE ANY EXTERNAL ENDPOINT`)
- embed meaningful text, not IDs/numbers; chunk long text with `AI_GENERATE_CHUNKS`, store chunks separately
- generate with `AI_GENERATE_EMBEDDINGS`, `VECTOR(n)` = model dimensions, same model for query and data
- keep vectors in sync: trigger-mark, Change Tracking, CDC, Functions, Logic Apps, CES
- links
  - [generative AI with Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/ai-artificial-intelligence-intelligent-applications)
  - [vector data type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type)
  - [Foundry model catalog](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/foundry-models-overview)
  - [CREATE EXTERNAL MODEL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-model-transact-sql)
