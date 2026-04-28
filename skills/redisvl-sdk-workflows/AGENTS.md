# RedisVL SDK Workflows

**Version 1.0.0**  
Redis, Inc.  
April 2026

> **Note:**  
> This document is mainly for agents and LLMs to follow when maintaining,  
> generating, or refactoring RedisVL search and indexing workflows. Humans  
> may also find it useful, but guidance here is optimized for automation  
> and consistency by AI-assisted workflows.

---

## Abstract

Workflow-first RedisVL guidance for schema design, index lifecycle, ingestion, vectorizer alignment, hybrid queries, and end-to-end verification of Redis-backed search workloads. RedisVL is the official Python library for Redis vector search and AI retrieval workflows, built on top of redis-py and Redis search capabilities. Optimized for AI agents and LLMs.

---

## Table of Contents

1. [RedisVL Workflow](#1-redisvl-workflow) — **HIGH**
   - 1.1 [Keep Storage Type, Schema, and Vector Representation Aligned](#11-keep-storage-type-schema-and-vector-representation-aligned)
   - 1.2 [Stay Inside RedisVL Abstractions for Normal Workflows](#12-stay-inside-redisvl-abstractions-for-normal-workflows)
2. [Hybrid Search](#2-hybrid-search) — **HIGH**
   - 2.1 [Make Hybrid Combination Method Explicit](#21-make-hybrid-combination-method-explicit)
   - 2.2 [Translate Linear Weights Explicitly Between Hybrid Query Classes](#22-translate-linear-weights-explicitly-between-hybrid-query-classes)
   - 2.3 [Use a Hybrid-Safe Text Scorer](#23-use-a-hybrid-safe-text-scorer)

---

## 1. RedisVL Workflow

**Impact: HIGH**

RedisVL-first guidance for schema design, index lifecycle, ingestion, and verification.

### 1.1 Keep Storage Type, Schema, and Vector Representation Aligned

**Impact: HIGH (Prevents load failures and incorrect query behavior)**

A common source of RedisVL workflow failures is misalignment: the schema says one thing, the vectorizer returns another, and the stored representation uses a third format. Fix alignment before changing retrieval logic.

**Correct: Match `storage_type`, `dims`, `datatype`, and stored vector format.**

```python
from redisvl.index import SearchIndex
from redisvl.redis.utils import array_to_buffer
from redisvl.schema import IndexSchema
from redisvl.utils.vectorize import OpenAITextVectorizer

schema = IndexSchema.from_dict({
    "index": {"name": "docs", "prefix": "doc", "storage_type": "hash"},
    "fields": [
        {"name": "content", "type": "text"},
        {
            "name": "embedding",
            "type": "vector",
            "attrs": {
                "algorithm": "flat",
                "datatype": "float32",
                "dims": 1536,
                "distance_metric": "cosine"
            }
        }
    ]
})

vectorizer = OpenAITextVectorizer(model="text-embedding-3-small")
index = SearchIndex(schema, redis_url="redis://localhost:6379", validate_on_load=True)

doc = {
    "id": "doc-1",
    "content": "flat HASH document",
    "embedding": array_to_buffer(
        # Full embedding omitted for readability; preserve the real dimension and dtype.
        vectorizer.embed("flat HASH document"),
        dtype="float32",
    ),
}

index.create(overwrite=True)
index.load([doc], id_field="id")
```

**Incorrect: Load JSON-style float arrays into a HASH workflow or mismatch the dimensions.**

```python
from redisvl.index import SearchIndex

index = SearchIndex.from_dict({
    "index": {"name": "docs", "prefix": "doc", "storage_type": "hash"},
    "fields": [
        {
            "name": "embedding",
            "type": "vector",
            "attrs": {
                "algorithm": "flat",
                "datatype": "float32",
                "dims": 1536,
                "distance_metric": "cosine"
            }
        }
    ]
}, redis_url="redis://localhost:6379", validate_on_load=True)

# Bad: wrong dimensions and wrong representation for a HASH-backed vector field.
index.load([{"embedding": [0.1, 0.2, 0.3]}])
```

Reference: [https://docs.redisvl.com/en/latest/user_guide/05_hash_vs_json.html](https://docs.redisvl.com/en/latest/user_guide/05_hash_vs_json.html), [https://docs.redisvl.com/en/latest/api/vectorizer.html](https://docs.redisvl.com/en/latest/api/vectorizer.html)

### 1.2 Stay Inside RedisVL Abstractions for Normal Workflows

**Impact: HIGH (Reduces workflow drift and schema/query mismatches)**

RedisVL is the official Python library for Redis vector search and AI retrieval workflows. It already captures the normal schema, indexing, ingestion, and query path. Dropping into raw `FT.*` commands too early usually makes agents mix storage assumptions, query syntax, and score semantics that RedisVL would otherwise keep consistent.

**Correct: Use RedisVL objects as the primary interface.**

```python
from redisvl.index import SearchIndex
from redisvl.query import VectorQuery
from redisvl.schema import IndexSchema
from redisvl.utils.vectorize import OpenAITextVectorizer

schema = IndexSchema.from_dict({
    "index": {"name": "docs", "prefix": "doc", "storage_type": "hash"},
    "fields": [
        {"name": "content", "type": "text"},
        {
            "name": "embedding",
            "type": "vector",
            "attrs": {
                "algorithm": "flat",
                "datatype": "float32",
                "dims": 1536,
                "distance_metric": "cosine"
            }
        }
    ]
})

vectorizer = OpenAITextVectorizer(model="text-embedding-3-small")
index = SearchIndex(schema, redis_url="redis://localhost:6379")
index.create(overwrite=True)

query = VectorQuery(
    vector=vectorizer.embed(
        "redis search abstractions",
        as_buffer=True,
    ),
    vector_field_name="embedding",
    dtype="float32",
    return_fields=["content"],
    num_results=3
)

results = index.query(query)
```

**Incorrect: Switch to raw Redis search commands for a standard RedisVL workflow.**

```python
from redis import Redis

r = Redis.from_url("redis://localhost:6379")

# Bad: the agent now has to manually keep Redis search syntax,
# vector serialization, and score interpretation aligned with app code.
results = r.execute_command(
    "FT.SEARCH",
    "docs",
    "*=>[KNN 3 @embedding $vector AS score]",
    "PARAMS",
    2,
    "vector",
    b"...",
    "SORTBY",
    "score",
    "DIALECT",
    2,
)
```

Reference: [https://docs.redisvl.com/en/latest/user_guide/01_getting_started.html](https://docs.redisvl.com/en/latest/user_guide/01_getting_started.html), [https://docs.redisvl.com/en/latest/api/searchindex.html](https://docs.redisvl.com/en/latest/api/searchindex.html)

---

## 2. Hybrid Search

**Impact: HIGH**

Hybrid query scorer selection, stopwords handling, and score interpretation.

### 2.1 Make Hybrid Combination Method Explicit

**Impact: HIGH (Prevents unintended rank-fusion behavior)**

When hybrid ranking quality matters, declare the combination method instead of assuming readers or future maintainers will infer it from defaults or adjacent parameters.

**Correct: Set the combination method explicitly.**

```python
from redisvl.query import HybridQuery
from redisvl.utils.vectorize import OpenAITextVectorizer

vectorizer = OpenAITextVectorizer(model="text-embedding-3-small")

query = HybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=vectorizer.embed("authentication middleware", as_buffer=True),
    vector_field_name="embedding",
    combination_method="RRF",
    dtype="float32",
    return_fields=["title", "content"],
    num_results=10,
)
```

**Incorrect: Tune a hybrid query without declaring the intended fusion behavior.**

```python
from redisvl.query import HybridQuery

query = HybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=b"...",
    vector_field_name="embedding",
    yield_combined_score_as="hybrid_score",
)

# Bad: the reader now has to infer whether the query intended RRF or LINEAR behavior.
```

Reference: [https://docs.redisvl.com/en/latest/api/query.html](https://docs.redisvl.com/en/latest/api/query.html), [https://redis.io/docs/latest/commands/ft.hybrid/](https://redis.io/docs/latest/commands/ft.hybrid/)

### 2.2 Translate Linear Weights Explicitly Between Hybrid Query Classes

**Impact: HIGH (Prevents inverted weighting when porting between query classes)**

`HybridQuery` and `AggregateHybridQuery` do not define alpha the same way. `HybridQuery.linear_alpha` weights the text score, while `AggregateHybridQuery.alpha` weights the vector similarity. When porting a linear hybrid query between the two classes, translate the weights deliberately.

**Correct: Flip the alpha definition when expressing the same text/vector balance.**

```python
from redisvl.query import AggregateHybridQuery, HybridQuery

# 30% text, 70% vector
hybrid_query = HybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=b"...",
    vector_field_name="embedding",
    combination_method="LINEAR",
    linear_alpha=0.3,
)

# Same 30% text, 70% vector balance expressed for AggregateHybridQuery
aggregate_query = AggregateHybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=b"...",
    vector_field_name="embedding",
    alpha=0.7,
)
```

**Incorrect: Copy the same alpha value between the two classes.**

```python
from redisvl.query import AggregateHybridQuery, HybridQuery

hybrid_query = HybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=b"...",
    vector_field_name="embedding",
    combination_method="LINEAR",
    linear_alpha=0.3,
)

aggregate_query = AggregateHybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=b"...",
    vector_field_name="embedding",
    alpha=0.3,
)

# Bad: the AggregateHybridQuery now means 70% text, 30% vector instead of the
# original 30% text, 70% vector intent.
```

Reference: [https://docs.redisvl.com/en/latest/api/query.html](https://docs.redisvl.com/en/latest/api/query.html), [https://docs.redisvl.com/en/latest/user_guide/11_advanced_queries.html](https://docs.redisvl.com/en/latest/user_guide/11_advanced_queries.html)

### 2.3 Use a Hybrid-Safe Text Scorer

**Impact: HIGH (Improves text and vector score comparability in hybrid ranking)**

Hybrid search mixes lexical and vector signals, so the text scorer should be chosen deliberately. For ranking-sensitive hybrid flows, a normalized text scorer is safer than leaving the text side fully implicit.

**Correct: Use a normalized text scorer when hybrid rank quality matters.**

```python
from redisvl.query import HybridQuery
from redisvl.utils.vectorize import OpenAITextVectorizer

vectorizer = OpenAITextVectorizer(model="text-embedding-3-small")

query = HybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=vectorizer.embed("authentication middleware", as_buffer=True),
    vector_field_name="embedding",
    text_scorer="BM25STD.NORM",
    combination_method="RRF",
    dtype="float32",
    return_fields=["title", "content"],
    num_results=10,
)
```

**Incorrect: Leave the text scorer implicit in a hybrid query where score balance matters.**

```python
from redisvl.query import HybridQuery

query = HybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=b"...",
    vector_field_name="embedding",
    combination_method="RRF",
)

# Bad: default text scoring may be acceptable, but it is not explicit enough for
# a ranking-sensitive hybrid workflow.
```

Reference: [https://docs.redisvl.com/en/latest/user_guide/11_advanced_queries.html](https://docs.redisvl.com/en/latest/user_guide/11_advanced_queries.html), [https://docs.redisvl.com/en/latest/api/query.html](https://docs.redisvl.com/en/latest/api/query.html)

---

## References

1. [https://docs.redisvl.com/en/latest/user_guide/01_getting_started.html](https://docs.redisvl.com/en/latest/user_guide/01_getting_started.html)
2. [https://docs.redisvl.com/en/latest/concepts/search-and-indexing.html](https://docs.redisvl.com/en/latest/concepts/search-and-indexing.html)
3. [https://docs.redisvl.com/en/latest/user_guide/04_vectorizers.html](https://docs.redisvl.com/en/latest/user_guide/04_vectorizers.html)
4. [https://docs.redisvl.com/en/latest/user_guide/05_hash_vs_json.html](https://docs.redisvl.com/en/latest/user_guide/05_hash_vs_json.html)
5. [https://docs.redisvl.com/en/latest/api/query.html](https://docs.redisvl.com/en/latest/api/query.html)
6. [https://github.com/redis-developer/redis-ai-resources/blob/main/python-recipes/vector-search/01_redisvl.ipynb](https://github.com/redis-developer/redis-ai-resources/blob/main/python-recipes/vector-search/01_redisvl.ipynb)
7. [https://github.com/redis-developer/redis-ai-resources/blob/main/python-recipes/RAG/01_redisvl.ipynb](https://github.com/redis-developer/redis-ai-resources/blob/main/python-recipes/RAG/01_redisvl.ipynb)
