# Module 1
## intro
- scenario: retail team already has embeddings for product descriptions + support articles
  - some customers type exact product names, others describe what they need in natural language
  - -> hybrid search: full-text index for keywords + vector search for meaning
- SQL Server + Azure SQL DB can do both in T-SQL

## what I'll learn
- [ ] evaluate full-text, vector, hybrid search for different query types
- [ ] implement full-text search with full-text indexes + predicates
- [ ] prepare SQL for vector search (store embeddings, choose distance metric)
- [ ] write vector queries with `VECTOR_DISTANCE` and `VECTOR_SEARCH`
- [ ] combine full-text + vector results with Reciprocal Rank Fusion (RRF)

# Module 2
## 3 search approaches
- "lightweight hiking backpack" vs product named "ultralight trail bag" -> keyword search finds nothing
| approach | matches | use when |
| --- | --- | --- |
| full-text | words/phrases + language rules (inflections) | user knows the exact words (names, part numbers) |
| vector (semantic) | meaning, via embeddings | user describes a need, not a name |
| hybrid | runs both, merges results | intent is unpredictable |

| query | full-text? | vector? | reason |
| --- | --- | --- | --- |
| "Model XR-500" | yes | no | exact identifier, no meaning to infer |
| "something to keep drinks cold on a hike" | no | yes | no product word in the query -> maps to "insulated water bottle" |
| mixed users / unknown intent | yes | yes | hybrid covers both |

## trade-offs
- precision vs recall: full-text more precise, vector better for discovery
- data needed: full-text -> full-text index; vector -> embeddings in vector columns
- performance: full-text index fast for keywords; vector depends on row count + exact vs approximate; hybrid slower than either alone
- full-text misses paraphrases, vector can miss a required term -> hybrid

## Reciprocal Rank Fusion (RRF)
- problem: 2 ranked lists with different score scales -> merge by **rank**, not score
- score per list = `1 / (k + rank)`, k = 60 (from the original RRF paper) -> sum across lists
- example "comfortable bike seat"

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
- item in both lists wins -> appears in both = strong signal
- ties (3, 4) -> order depends on implementation

# Module 3
## [full-text search](https://learn.microsoft.com/en-us/sql/relational-databases/search/full-text-search)
- linguistic search -> understands words, phrases, language rules (`LIKE` only matches character patterns)
- inflections out of the box ("ride" -> "riding", "rides")
- no synonyms/abbreviations ("MTB" = "mountain bike") unless thesaurus configured
- good for product names, part numbers, error messages, technical terms
- full-text index: tokenizes text, removes stopwords ("the", "is"), builds inverted index (word -> rows)
```
-- prerequisite (not shown in lesson)
CREATE FULLTEXT CATALOG ftCatalog AS DEFAULT;
CREATE FULLTEXT INDEX ON Production.Product(Name)
    KEY INDEX PK_Product_ProductID;          --here needs a unique, single-column, non-nullable key index
```

## predicates
| predicate | returns | use |
| --- | --- | --- |
| `CONTAINS` | filter (true/false) | exact words/phrases, precise control |
| `FREETEXT` | filter | splits text into words + matches inflected forms (looser) |
| `CONTAINSTABLE` | table: `[KEY]`, `RANK` | ranked results for `CONTAINS`-style search |
| `FREETEXTTABLE` | table: `[KEY]`, `RANK` | ranked results for `FREETEXT`-style search |
```
SELECT ProductID, Name, ListPrice
FROM Production.Product
WHERE CONTAINS(Name, 'mountain')            --here
  AND ListPrice < 500;

SELECT ProductID, Name
FROM Production.Product
WHERE FREETEXT(Name, 'riding bikes');

SELECT p.ProductID, p.Name, ft.RANK
FROM Production.Product AS p
INNER JOIN CONTAINSTABLE(Production.Product, Name,
    'NEAR((mountain, bike))') AS ft
  ON p.ProductID = ft.[KEY]                 --here join on KEY = table's key column
ORDER BY ft.RANK DESC;
```
- `RANK` = match quality -> used later in hybrid search

## query patterns
| pattern | example |
| --- | --- |
| term | `CONTAINS(Description, 'aluminum')` |
| phrase | `CONTAINS(Description, '"mountain bike"')` |
| prefix | `CONTAINS(Description, '"light*"')` -> needs double quotes |
| inflectional | `CONTAINS(Description, 'FORMSOF(INFLECTIONAL, "ride")')` |
| proximity | `CONTAINS(Description, 'NEAR((light, aluminum))')` |

## evaluate results
- precision problem: "brake" returns "brake-resistant" coating -> use phrases / more specific terms
- noise: common domain words dilute results -> custom stoplist
- intent mismatch: "something for rainy commutes" -> vector or hybrid

# Module 4
## [vector data type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type)
- native `VECTOR(n)` -> stored as optimized binary, shown as JSON array
- dimensions must match the embedding model (text-embedding-3-small = 1536)
- each element = 4-byte float -> 1536 dims ≈ 6 KB per row
```
CREATE TABLE dbo.Products
(
    ProductID INT PRIMARY KEY,
    Name NVARCHAR(100),
    Description NVARCHAR(MAX),
    DescriptionVector VECTOR(1536) NOT NULL     --here
);
```

## distance metrics
| metric | measures | range | note |
| --- | --- | --- | --- |
| cosine | angle, ignores magnitude | 0 (same) to 2 (opposite) | common default for embeddings |
| euclidean | straight-line distance, uses magnitude | 0 to ∞ | |
| dot | sum of element products | returned as **negative** | smaller = more similar |
- pick the metric the embedding model was trained for

## exact vs approximate
| | exact (ENN) | approximate (ANN) |
| --- | --- | --- |
| function | `VECTOR_DISTANCE` | `VECTOR_SEARCH` + vector index |
| how | compares query with every row | DiskANN graph index |
| accuracy | guaranteed | high recall, not perfect |
| use when | < ~50K vectors, or `WHERE` cuts candidates a lot | 100Ks to millions, speed matters |
- recall = share of true nearest neighbors the ANN query returns
```
DECLARE @query VECTOR(1536) = '[0.1, 0.2, ...]';   -- placeholder

SELECT TOP 10 ProductID, Name,
    VECTOR_DISTANCE('cosine', @query, DescriptionVector) AS Distance
FROM dbo.Products
ORDER BY Distance;                                  --here smallest distance first

CREATE VECTOR INDEX idx_Products_DescriptionVector
ON dbo.Products(DescriptionVector)
WITH (METRIC = 'cosine', TYPE = 'DiskANN');          --here
```

## vector index limitations (preview)
- table needs a single-column integer PK with clustered index
- table is **read-only** while the index exists -> drop index, change data, recreate
- no partitioning
- Azure SQL DB / Fabric SQL: `ALLOW_STALE_VECTOR_INDEX = ON` allows writes, but index misses new rows until rebuilt (not in SQL Server 2025)
- data changes often -> exact search until data is stable, then add index

# Module 5
## [VECTOR_DISTANCE](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-distance-transact-sql)
- pattern: get query vector -> compute distance -> return closest
- `VECTOR_DISTANCE(metric, vector1, vector2)`, metric = `'cosine'` / `'euclidean'` / `'dot'`, same dimensions
```
DECLARE @searchVector VECTOR(1536);
SELECT @searchVector = AI_GENERATE_EMBEDDINGS('lightweight hiking boots' USE MODEL MyEmbeddingModel);  --here same model as stored vectors

SELECT TOP 10 ProductID, Name,
    VECTOR_DISTANCE('cosine', @searchVector, DescriptionVector) AS Distance
FROM dbo.Products
ORDER BY Distance;

-- threshold instead of TOP
SELECT ProductID, Name
FROM dbo.Products
WHERE VECTOR_DISTANCE('cosine', @searchVector, DescriptionVector) < 0.3   --here test the threshold on your data
ORDER BY VECTOR_DISTANCE('cosine', @searchVector, DescriptionVector);
```

## [VECTOR_SEARCH](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql)
- ANN using the vector index -> large tables
- returns source columns (via alias) + `distance`
```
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
- **post-filtering**: `WHERE` runs after the top N neighbors are found -> filter can leave few/no rows
```
SELECT TOP 10 t.ProductID, t.Name, s.distance
FROM VECTOR_SEARCH(
    TABLE = dbo.Products AS t,
    COLUMN = DescriptionVector,
    SIMILAR_TO = @searchVector,
    METRIC = 'cosine',
    TOP_N = 50                       --here ask for more candidates
) AS s
WHERE t.CategoryID = 5               --here then filter
ORDER BY s.distance;
```

## VECTOR_NORMALIZE / VECTOR_NORM / VECTORPROPERTY
```
DECLARE @v VECTOR(3) = '[3, 4, 0]';
SELECT VECTOR_NORMALIZE(@v, 'norm2');      -- [0.6, 0.8, 0.0]   norm_type: norm2 / norm1 / norminf
SELECT VECTOR_NORM(@v, 'norm2');           -- 5.0 (magnitude)
SELECT VECTORPROPERTY(@v, 'Dimensions');   -- 3   ('BaseType' -> float)
```
- many embedding models already output normalized vectors

| scenario | function | when |
| --- | --- | --- |
| small / filtered | `VECTOR_DISTANCE` | < 50K vectors or `WHERE` reduces candidates |
| large with index | `VECTOR_SEARCH` | 100Ks+ vectors, speed matters |
| unnormalized vectors | `VECTOR_NORMALIZE` | model doesn't normalize output |
| validate data | `VECTORPROPERTY` | check dimensions when debugging |

# Module 6
## hybrid search pattern
- full-text (`FREETEXTTABLE` / `CONTAINSTABLE`, ranked) + vector (`VECTOR_DISTANCE` / `VECTOR_SEARCH`, by distance) -> run both -> merge with RRF
- `RRF_score = 1/(k + rank_1) + 1/(k + rank_2)` -> no score normalization, neither source dominates
```
DECLARE @searchText NVARCHAR(1000) = 'lightweight hiking boots';
DECLARE @searchVector VECTOR(1536);
DECLARE @topN INT = 50;
DECLARE @rrfK INT = 60;

SELECT @searchVector = AI_GENERATE_EMBEDDINGS(@searchText USE MODEL MyEmbeddingModel);

WITH keyword_search AS (
    SELECT TOP(@topN)
        p.ProductID,
        RANK() OVER (ORDER BY ftt.[RANK] DESC) AS keyword_rank
    FROM dbo.Products p
    INNER JOIN FREETEXTTABLE(dbo.Products, Description, @searchText) AS ftt
        ON p.ProductID = ftt.[KEY]
    ORDER BY ftt.[RANK] DESC                 --here added, see note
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
    ORDER BY distance                        --here added, see note
),
combined AS (
    SELECT
        COALESCE(ks.ProductID, vs.ProductID) AS ProductID,
        ks.keyword_rank,
        vs.vector_rank,
        COALESCE(1.0 / (@rrfK + ks.keyword_rank), 0.0) +
        COALESCE(1.0 / (@rrfK + vs.vector_rank), 0.0) AS rrf_score   --here missing in one list -> 0
    FROM keyword_search ks
    FULL OUTER JOIN vector_search vs ON ks.ProductID = vs.ProductID  --here keep items from either list
)
SELECT p.ProductID, p.Name, p.Description, c.keyword_rank, c.vector_rank, c.rrf_score
FROM combined c
INNER JOIN dbo.Products p ON c.ProductID = p.ProductID
ORDER BY c.rrf_score DESC;
```
- large table -> swap the vector CTE for `VECTOR_SEARCH`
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
| parameter | default | effect |
| --- | --- | --- |
| `@topN` | 50 | candidates per source -> more = better recall, slower |
| `@rrfK` | 60 | lower k -> top ranks count more |
| weight | 1.0 each | e.g. `2.0 / (@rrfK + vs.vector_rank)` -> vector counts 2x |
| filters | | apply before the hybrid step (category, price) |

## evaluate
- precision (relevant share of results), recall (share of relevant items found), MRR (how high the first relevant result is)
- compare full-text only vs vector only vs hybrid on a labeled test set

## note
- lesson's hybrid query used `TOP(@topN)` in each CTE with no `ORDER BY` -> `RANK() OVER (ORDER BY ...)` doesn't decide which rows TOP keeps -> random 50 candidates. added `ORDER BY` to each CTE and removed `TOP` from `combined` (it cut fused rows before the final sort)
- every full-text query needs a full-text index on that column first (lesson never creates one); `CREATE FULLTEXT INDEX` example is mine
- `'[0.1, 0.2, ...]'` is a placeholder, not a valid 1536-element vector -> won't run
- `FREETEXT` doesn't search "meaning" (lesson says so) -> it matches words + inflected forms; meaning = vector search
- "ride" -> "rode": irregular forms depend on the language's word breaker/stemmer, not guaranteed
- lesson calls full-text rank "BM25" -> SQL Server docs don't state the `RANK` formula; Azure SQL has a newer BM25 option, so don't rely on this
- `VECTOR_NORMALIZE` doesn't make vectors from different models comparable (lesson's table implies it) -> different models = different vector spaces
- `TOP_N = 50` then filter is a workaround, still can return < 10 rows
- 50K / "hundreds of thousands" thresholds are guidelines with no source
- `VECTOR_SEARCH` + `CREATE VECTOR INDEX` are preview -> syntax may change

# Exercise
[exercise](https://learn.microsoft.com/en-us/training/modules/design-implement-intelligent-search-with-sql/07-exercise-implement-intelligent-search)

# Summary
- full-text = keywords, vector = meaning, hybrid = both merged with RRF
- full-text: index + `CONTAINS` / `FREETEXT` / `CONTAINSTABLE` / `FREETEXTTABLE`
- vector: `VECTOR(n)` matching model, metric matching model, exact (`VECTOR_DISTANCE`) vs approximate (`VECTOR_SEARCH` + DiskANN)
- hybrid: rank each source, `1/(k + rank)`, sum, sort
- links
  - [full-text search](https://learn.microsoft.com/en-us/sql/relational-databases/search/full-text-search)
  - [vector data type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type)
  - [VECTOR_DISTANCE](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-distance-transact-sql)
  - [VECTOR_SEARCH](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql)
  - [RRF in hybrid search](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking)
