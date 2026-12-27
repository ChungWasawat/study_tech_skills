# Module 1
## intro
- users search in 2 ways -> one method can't handle both

| user types | best method |
| --- | --- |
| "Model XR-500" (exact name) | full-text search (words) |
| "something to keep drinks cold on a hike" | vector search (meaning) |
| either, unpredictable | hybrid = both, merged with RRF |

```mermaid
flowchart LR
    Q[search text] --> F[full-text ranked list]
    Q --> V[vector ranked list]
    F --> R[RRF merge]
    V --> R
    R --> O[final results]
```

## what I'll learn
- [ ] evaluate full-text, vector, hybrid search for different query types
- [ ] implement full-text search with full-text indexes + predicates
- [ ] prepare SQL for vector search (store embeddings, choose distance metric)
- [ ] write vector queries with `VECTOR_DISTANCE` and `VECTOR_SEARCH`
- [ ] combine full-text + vector results with Reciprocal Rank Fusion (RRF)

# Module 2
## 3 search approaches
- the core problem: a user searches "lightweight hiking backpack", the product is named "ultralight trail bag" -> no shared words, so keyword search finds nothing, although it's exactly what they want

| approach | matches on | good at | weak at |
| --- | --- | --- | --- |
| full-text | words and phrases, with language rules (word forms) | exact names, codes, error messages, technical terms | synonyms and paraphrases ("bag" vs "backpack") |
| vector (semantic) | meaning, by comparing embeddings | descriptions of a need, different wording | exact identifiers; can rank a "similar" product above the exact one asked for |
| hybrid | runs both, merges the ranked lists | unpredictable users, mixed queries | slower, more setup |

| query | full-text? | vector? | reason |
| --- | --- | --- | --- |
| "Model XR-500" | yes | no | an exact identifier, nothing to interpret |
| "something to keep drinks cold on a hike" | no | yes | no product word in the query -> meaning maps to "insulated water bottle" |
| "waterproof XR-500 jacket" | yes | yes | needs the exact model AND the concept -> hybrid |
| unknown / mixed users | yes | yes | hybrid covers both |

## trade-offs
- precision vs recall:
  - precision = how many returned results are relevant -> full-text is more precise
  - recall = how many of the relevant items were found -> vector finds more (discovery)
- data needed:
  - full-text needs a full-text index
  - vector needs embeddings stored in `VECTOR` columns (+ an embedding model to embed the query)
- performance:
  - full-text index lookups are fast
  - vector cost grows with the number of vectors, and depends on exact vs approximate search
  - hybrid does both, so it's slower than either
- hybrid exists because each method's weakness is the other's strength

## Reciprocal Rank Fusion (RRF)
- problem with merging: full-text gives a RANK score (e.g. 0-1000), vector gives a DISTANCE (e.g. 0.12). different scales, different directions -> you can't just add them
- RRF ignores the scores and uses only each item's POSITION in each list
  - per list: `1 / (k + rank)`; k = 60 is the standard value (from the original RRF paper)
  - sum over all lists where the item appears; missing from a list = adds 0
- example "comfortable bike seat":

| rank | full-text | vector |
| --- | --- | --- |
| 1 | Bike Seat Comfort Pro | Ergonomic Touring Saddle |
| 2 | Comfortable Handlebar Grips | Gel Cushion Saddle |
| 3 | Racing Bike Seat | Bike Seat Comfort Pro |

| rank | combined | RRF score |
| --- | --- | --- |
| 1 | Bike Seat Comfort Pro | 1/61 + 1/63 = 0.0323 |
| 2 | Ergonomic Touring Saddle | 1/61 = 0.0164 |
| 3 | Comfortable Handlebar Grips | 1/62 = 0.0161 |
| 4 | Gel Cushion Saddle | 1/62 = 0.0161 |
| 5 | Racing Bike Seat | 1/63 = 0.0159 |

- the item found by BOTH methods wins clearly -> agreement between methods is a strong relevance signal
- "Comfortable Handlebar Grips" ranks high from words only although it's not a seat -> the vector list pushes real saddles up
- why k = 60: a big k makes the difference between rank 1 and rank 2 small, so one list can't dominate; small k = top ranks count much more
- ties (3 and 4) -> order depends on the implementation

# Module 3
## [full-text search](https://learn.microsoft.com/en-us/sql/relational-databases/search/full-text-search)
- why not `LIKE '%mountain%'`? LIKE matches characters: it can't use a normal index for a leading `%` (scans the table), doesn't know word boundaries ("mountaineer" matches), no ranking, no word forms
- full-text = linguistic search: understands words, phrases, proximity, word forms ("ride" -> "riding", "rides"), and ranks results
- doesn't know synonyms/abbreviations ("MTB" = "mountain bike") unless you configure a thesaurus -> that gap is what vector search fills
- good for: product names, part numbers, error messages, exact technical terms

## full-text index
- a separate index type: the text is split into words (word breaker for the language), stopwords ("the", "is") removed, and an **inverted index** built: word -> list of rows containing it
- needs a full-text catalog (container) and a unique, single-column, non-nullable key index on the table
- populated asynchronously -> new rows become searchable shortly after insert, not instantly
```
-- prerequisite (lesson doesn't show it)
CREATE FULLTEXT CATALOG ftCatalog AS DEFAULT;
CREATE FULLTEXT INDEX ON Production.Product(Name)
    KEY INDEX PK_Product_ProductID;      -- the table's unique key index
```

## predicates
- 2 filters (use in `WHERE`) and 2 table-valued functions (return ranked rows to join)

| predicate | returns | behavior |
| --- | --- | --- |
| `CONTAINS` | true/false in WHERE | precise: exact words, phrases, prefixes, proximity, word forms you ask for |
| `FREETEXT` | true/false in WHERE | loose: splits your text into words and matches their forms (closer to "search box" behavior) |
| `CONTAINSTABLE` | table of `[KEY]`, `RANK` | ranked version of CONTAINS |
| `FREETEXTTABLE` | table of `[KEY]`, `RANK` | ranked version of FREETEXT |

- `[KEY]` = the value of the table's key column -> join it back to the table; `RANK` = relevance (higher = better), used later in hybrid search
```
-- filter: products with the word "mountain" under 500
SELECT ProductID, Name, ListPrice
FROM Production.Product
WHERE CONTAINS(Name, 'mountain')
  AND ListPrice < 500;

-- loose search: matches forms of "riding" and "bikes"
SELECT ProductID, Name
FROM Production.Product
WHERE FREETEXT(Name, 'riding bikes');

-- ranked: "mountain" near "bike", best first
SELECT p.ProductID, p.Name, ft.RANK
FROM Production.Product AS p
INNER JOIN CONTAINSTABLE(Production.Product, Name,
    'NEAR((mountain, bike))') AS ft
  ON p.ProductID = ft.[KEY]
ORDER BY ft.RANK DESC;
```

## CONTAINS query patterns

| pattern | example | matches |
| --- | --- | --- |
| term | `CONTAINS(Description, 'aluminum')` | the word aluminum |
| phrase | `CONTAINS(Description, '"mountain bike"')` | the exact phrase (double quotes inside the string) |
| prefix | `CONTAINS(Description, '"light*"')` | light, lightweight, lighter (prefix needs double quotes) |
| inflectional | `CONTAINS(Description, 'FORMSOF(INFLECTIONAL, "ride")')` | ride, rides, riding... |
| proximity | `CONTAINS(Description, 'NEAR((light, aluminum))')` | both words close to each other |

- combine with `AND`, `OR`, `AND NOT`

## evaluate results

| problem | example | fix |
| --- | --- | --- |
| precision | "brake" returns "brake-resistant coating" products | phrase search, more specific terms |
| noise | a word in every row of your domain ("bike" in a bike shop) dilutes results | custom stoplist |
| intent mismatch | "something for rainy commutes" | not a keyword problem -> vector or hybrid |

# Module 4
## [vector data type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type)
- native `VECTOR(n)` type: stored in an optimized binary format, shown/inserted as a JSON array string `'[0.1, 0.2, ...]'`
- n (dimensions) must equal the embedding model's output (text-embedding-3-small = 1536); max 1998
- each element = 4-byte float -> 1536 dims ≈ 6 KB per row -> 1M rows ≈ 6 GB just for vectors
```
CREATE TABLE dbo.Products
(
    ProductID INT PRIMARY KEY,
    Name NVARCHAR(100),
    Description NVARCHAR(MAX),
    DescriptionVector VECTOR(1536) NOT NULL
);
```

## distance metrics
- "how similar" is measured as a distance between two vectors: smaller = more similar

| metric | measures | range | note |
| --- | --- | --- | --- |
| cosine | angle between vectors, ignores length | 0 (same direction) to 2 (opposite) | COMMON choice for text embeddings |
| euclidean | straight-line distance, includes length | 0 to ∞ | when magnitude carries meaning |
| dot | sum of element products | SQL returns the NEGATIVE dot product | so smaller still = more similar |

- use the metric the embedding model was designed for (its docs say); for normalized vectors (length 1) cosine and dot give the same ranking

## exact vs approximate search
- **exact (ENN, exact nearest neighbors)**: compare the query vector with EVERY row and sort -> always the true top results, but cost grows with row count
- **approximate (ANN)**: a vector index (DiskANN, a graph of vectors) jumps quickly to the neighborhood of the query -> much faster on big tables, but may miss a few true neighbors

```mermaid
flowchart LR
    Q[query vector] --> X{how many vectors?}
    X -->|small or filtered| E[VECTOR_DISTANCE: compare every row, exact]
    X -->|large| A[VECTOR_SEARCH: DiskANN index, approximate]
```

| | exact | approximate |
| --- | --- | --- |
| function | `VECTOR_DISTANCE` | `VECTOR_SEARCH` + vector index |
| accuracy | guaranteed | high recall, not 100% |
| use when | < ~50K vectors, or a `WHERE` reduces candidates to few rows | 100Ks to millions of vectors, speed matters |

- **recall** = share of the true nearest neighbors that ANN returned (0.95 = found 95% of the real top results)
```
-- exact: distance to every row, smallest first
DECLARE @query VECTOR(1536) = '[0.1, 0.2, ...]';   -- placeholder, normally from AI_GENERATE_EMBEDDINGS

SELECT TOP 10 ProductID, Name,
    VECTOR_DISTANCE('cosine', @query, DescriptionVector) AS Distance
FROM dbo.Products
ORDER BY Distance;

-- approximate: build the index once
-- create index
CREATE VECTOR INDEX idx_Products_DescriptionVector
ON dbo.Products(DescriptionVector)
WITH (METRIC = 'cosine', TYPE = 'DiskANN');

DECLARE @query VECTOR(1536) = '[0.1, 0.2, ...]';   -- placeholder, normally from AI_GENERATE_EMBEDDINGS

SELECT t.ProductID, t.Name, s.distance
FROM VECTOR_SEARCH(
    TABLE = dbo.Products AS t,
    COLUMN = DescriptionVector,
    SIMILAR_TO = @query,
    METRIC = 'cosine',
    TOP_N = 10
) AS s
ORDER BY s.distance;
```

## vector index limitations (preview)
specific requirements of SQL server for vector indexes
- table needs a single-column integer primary key (with clustered index)
- the table becomes **read-only** while the index exists -> to change data: drop index, modify, recreate
- no partitioning for vector indexes
- Azure SQL DB / Fabric SQL: `ALLOW_STALE_VECTOR_INDEX = ON` allows writes, but new/changed rows aren't in the index until it's rebuilt (not available in SQL Server 2025)
- so: frequently changing table -> use exact search (maybe with filters) until data is stable, then add the index

| situation | choose | reason |
| --- | --- | --- |
| 20K products | `VECTOR_DISTANCE` | exact is fast enough, no index limits |
| 5M support chunks, rarely updated | `VECTOR_SEARCH` + DiskANN | exact would scan 5M vectors per search |
| 2M rows but query filters to one customer's 500 rows | `VECTOR_DISTANCE` with `WHERE` | filter first, then exact on few rows |
| table updated every minute | `VECTOR_DISTANCE` (or stale index option in Azure) | index makes the table read-only |

# Module 5
## query pattern
- every vector query does 3 steps: get the query vector (embed the user's text with the SAME model as the data) -> compute distances -> return the closest
- 4 functions: `VECTOR_DISTANCE`, `VECTOR_SEARCH`, `VECTOR_NORMALIZE`, `VECTORPROPERTY`

## [VECTOR_DISTANCE](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-distance-transact-sql)
- `VECTOR_DISTANCE(metric, vector1, vector2)`, metric = `'cosine'` / `'euclidean'` / `'dot'`; both vectors must have the same dimensions
- exact search: TOP N + ORDER BY distance, or a distance threshold
```
DECLARE @searchVector VECTOR(1536);
SELECT @searchVector = AI_GENERATE_EMBEDDINGS('lightweight hiking boots' USE MODEL MyEmbeddingModel);

-- 10 most similar
SELECT TOP 10 ProductID, Name,
    VECTOR_DISTANCE('cosine', @searchVector, DescriptionVector) AS Distance
FROM dbo.Products
ORDER BY Distance;

-- everything "close enough" instead of a fixed count
SELECT ProductID, Name
FROM dbo.Products
WHERE VECTOR_DISTANCE('cosine', @searchVector, DescriptionVector) < 0.3
ORDER BY VECTOR_DISTANCE('cosine', @searchVector, DescriptionVector);
```
- the threshold (0.3) depends on the model and the data -> test it with real queries; too low = nothing returned, too high = junk

## [VECTOR_SEARCH](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql)
- approximate search using the vector index -> for large tables
- table-valued: returns the table's columns (through the alias) + a `distance` column
```
DECLARE @searchVector VECTOR(1536);
SELECT @searchVector = AI_GENERATE_EMBEDDINGS('lightweight hiking boots' USE MODEL MyEmbeddingModel);

SELECT t.ProductID, t.Name, s.distance
FROM VECTOR_SEARCH(
    TABLE = dbo.Products AS t,
    COLUMN = DescriptionVector,
    SIMILAR_TO = @searchVector,
    METRIC = 'cosine',
    TOP_N = 10
) AS s
ORDER BY s.distance;
```
- **post-filtering trap**: the index first finds the TOP_N nearest neighbors, THEN your `WHERE` is applied
  - if only 1 of the first 10 neighbors is in category 5, you get 1 row (or 0), even though category 5 has many good matches further down (not in first group of neighbors)
- workaround: ask for more candidates from top_n = 5 to top_n = 50, filter, then keep 10 -> better, still not guaranteed
```
SELECT TOP 10 t.ProductID, t.Name, s.distance
FROM VECTOR_SEARCH(
    TABLE = dbo.Products AS t,
    COLUMN = DescriptionVector,
    SIMILAR_TO = @searchVector,
    METRIC = 'cosine',
    TOP_N = 50                       -- 5x more candidates
) AS s
WHERE t.CategoryID = 5               -- filter after the index
ORDER BY s.distance;
```

## VECTOR_NORMALIZE / VECTOR_NORM / VECTORPROPERTY
- normalize = scale a vector to length 1 (direction unchanged). many embedding models already output normalized vectors; normalize yourself if a model doesn't, so cosine/dot behave consistently
  - norm types
    - norm2: Euclidean norm (most common)
    - norm1: Sum of absolute values
    - norminf: Maximum absolute value
```
DECLARE @v VECTOR(3) = '[3, 4, 0, 0, 0, 0]';
SELECT VECTOR_NORMALIZE(@v, 'norm2');      -- [0.6, 0.8, 0.0, 0.0, 0.0, 0.0]   
SELECT VECTOR_NORM(@v, 'norm2');           -- 5.0 = length of the vector (magnitude)
SELECT VECTORPROPERTY(@v, 'Dimensions');   -- 6   ('BaseType' -> float)
```
- `VECTORPROPERTY` is mainly for debugging: "dimension mismatch" errors usually mean the query was embedded with a different model than the stored data

| scenario | function | when |
| --- | --- | --- |
| small / filtered set | `VECTOR_DISTANCE` | < 50K vectors or `WHERE` cuts candidates a lot |
| large set with index | `VECTOR_SEARCH` | 100Ks+ vectors, speed matters |
| model output not normalized | `VECTOR_NORMALIZE` | make lengths consistent |
| validate data | `VECTORPROPERTY` | check dimensions when troubleshooting |

# Module 6
## hybrid search pattern
- run full-text and vector search on the same query text in parallel, rank each result list, merge with RRF
  - full-text side: use whether `FREETEXTTABLE` or `CONTAINSTABLE` -> rank by `RANK` -BM25 relevance (higher = better)
  - vector side: use whether `VECTOR_DISTANCE` or `VECTOR_SEARCH` -> rank by distance (lower = better)
- `RRF_score = 1/(k + rank_fulltext) + 1/(k + rank_vector)` -> no score normalization needed, both are equally treated
  - common `k` value is 60
- structure of the query: 3 CTEs
  1. `keyword_search`: top N by full-text rank, with a rank number
  2. `vector_search`: top N by distance, with a rank number
  3. `combined`: `FULL OUTER JOIN` both lists (keep items found by only one method), compute RRF, items missing from a list add 0

```mermaid
flowchart LR
    Q[search text] --> K[keyword_search: FREETEXTTABLE, rank by RANK]
    Q --> E[embed with same model] --> V[vector_search: VECTOR_DISTANCE, rank by distance]
    K --> C[combined: FULL OUTER JOIN + RRF score]
    V --> C
    C --> R[ORDER BY rrf_score DESC]
```

```
DECLARE @searchText NVARCHAR(1000) = 'lightweight hiking boots';
DECLARE @searchVector VECTOR(1536);
DECLARE @topN INT = 50;      -- candidates per method
DECLARE @rrfK INT = 60;

SELECT @searchVector = AI_GENERATE_EMBEDDINGS(@searchText USE MODEL MyEmbeddingModel);

WITH keyword_search AS (
    SELECT TOP(@topN)
        p.ProductID,
        RANK() OVER (ORDER BY ftt.[RANK] DESC) AS keyword_rank
    FROM dbo.Products p
    INNER JOIN FREETEXTTABLE(dbo.Products, Description, @searchText) AS ftt
        ON p.ProductID = ftt.[KEY]
    ORDER BY ftt.[RANK] DESC                 -- added: decides WHICH 50 rows TOP keeps
),
vector_search AS (
    SELECT TOP(@topN)
        ProductID,
        RANK() OVER (ORDER BY distance) AS vector_rank
    FROM (
        SELECT ProductID,
            VECTOR_DISTANCE('cosine', @searchVector, DescriptionVector) AS distance
        FROM dbo.Products
    ) AS similar_products
    ORDER BY distance                        -- added
),
combined AS (
    SELECT
        COALESCE(ks.ProductID, vs.ProductID) AS ProductID,
        ks.keyword_rank,
        vs.vector_rank,
        COALESCE(1.0 / (@rrfK + ks.keyword_rank), 0.0) +
        COALESCE(1.0 / (@rrfK + vs.vector_rank), 0.0) AS rrf_score   -- NULL rank (not in that list) -> 0
    FROM keyword_search ks
    FULL OUTER JOIN vector_search vs ON ks.ProductID = vs.ProductID
)
SELECT p.ProductID, p.Name, p.Description, c.keyword_rank, c.vector_rank, c.rrf_score
FROM combined c
INNER JOIN dbo.Products p ON c.ProductID = p.ProductID
ORDER BY c.rrf_score DESC;
```
- large table -> replace the vector CTE with `VECTOR_SEARCH` (approximate, needs the vector index)
```
vector_search AS (
    SELECT TOP(@topN)
        t.ProductID,
        RANK() OVER (ORDER BY s.distance) AS vector_rank
    FROM VECTOR_SEARCH(
        TABLE = dbo.Products AS t,
        COLUMN = DescriptionVector,
        SIMILAR_TO = @searchVector,
        METRIC = 'cosine',
        TOP_N = @topN
    ) AS s
    ORDER BY s.distance
)
```

## tune

| parameter | start | effect |
| --- | --- | --- |
| `@topN` | 50 | candidates per method -> more = better recall, slower |
| `@rrfK` | 60 | lower k -> top ranks matter much more |
| weights | 1.0 each | e.g. `2.0 / (@rrfK + vs.vector_rank)` -> vector list counts double (users mostly describe needs) |
| filters | | apply category/price/stock filters inside both CTEs, before ranking |

## evaluate search quality
- you can't tune without measuring. build a labeled test set: real queries + which products are correct for each

| metric | meaning |
| --- | --- |
| precision | of the results returned, how many are relevant |
| recall | of all relevant items, how many were returned |
| MRR (mean reciprocal rank) | how high the FIRST correct result is, on average (1st place = 1, 2nd = 0.5...) |

- compare full-text only vs vector only vs hybrid on the same test set before choosing

## note
- lesson's hybrid query used `TOP(@topN)` in each CTE without `ORDER BY` -> the `ORDER BY` inside `RANK() OVER` doesn't decide which rows TOP keeps -> arbitrary 50 candidates. added `ORDER BY` to each CTE and removed `TOP` from `combined` (it cut fused rows before the final sort)
- every full-text query needs a full-text index on that column; lesson never creates one -> `CREATE FULLTEXT INDEX` example is mine
- `'[0.1, 0.2, ...]'` is a placeholder, not a valid 1536-element vector -> won't run
- lesson says `FREETEXT` searches "meaning" -> it matches words + their forms; meaning = vector search
- "ride" -> "rode": irregular forms depend on the language's word breaker/stemmer, not guaranteed
- lesson calls full-text rank "BM25" -> SQL Server docs don't state the `RANK` formula, don't rely on it
- lesson's table suggests `VECTOR_NORMALIZE` for comparing vectors from different models -> normalizing doesn't make different models comparable (different vector spaces)
- `TOP_N = 50` then filter is a workaround, can still return < 10 rows
- 50K / "hundreds of thousands" thresholds are guidelines without a source
- `VECTOR_SEARCH` + `CREATE VECTOR INDEX` are preview -> syntax may change
- LIKE vs full-text comparison and the evaluation metric explanations are mine

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/design-implement-intelligent-search-with-sql/07-exercise-implement-intelligent-search)

# Summary
- full-text = words (precise), vector = meaning (discovery), hybrid = both merged with RRF
- full-text: catalog + index with a unique key; `CONTAINS` (precise), `FREETEXT` (loose), `CONTAINSTABLE` / `FREETEXTTABLE` (ranked, join on `[KEY]`)
- vector: `VECTOR(n)` = model dimensions; cosine by default; exact `VECTOR_DISTANCE` vs approximate `VECTOR_SEARCH` + DiskANN (read-only table, post-filtering trap)
- hybrid: rank each list, `1/(k + rank)`, k = 60, `FULL OUTER JOIN`, sum, sort; tune topN/k/weights with a labeled test set
- links
  - [full-text search](https://learn.microsoft.com/en-us/sql/relational-databases/search/full-text-search)
  - [vector data type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type)
  - [VECTOR_DISTANCE](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-distance-transact-sql)
  - [VECTOR_SEARCH](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql)
  - [RRF in hybrid search](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking)
