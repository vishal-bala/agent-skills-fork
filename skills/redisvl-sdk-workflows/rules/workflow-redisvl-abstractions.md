---
title: Stay Inside RedisVL Abstractions for Normal Workflows
impact: HIGH
impactDescription: Reduces workflow drift and schema/query mismatches
tags: redisvl, schema, searchindex, query, workflow
description: Stay Inside RedisVL Abstractions for Normal Workflows
alwaysApply: true
---

## Stay Inside RedisVL Abstractions for Normal Workflows

RedisVL is the official Python library for Redis vector search and AI retrieval workflows. It already captures the normal schema, indexing, ingestion, and query path. Dropping into raw `FT.*` commands too early usually makes agents mix storage assumptions, query syntax, and score semantics that RedisVL would otherwise keep consistent.

**Correct:** Use RedisVL objects as the primary interface.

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

**Incorrect:** Switch to raw Redis search commands for a standard RedisVL workflow.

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
