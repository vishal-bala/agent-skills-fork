---
title: Keep Storage Type, Schema, and Vector Representation Aligned
impact: HIGH
impactDescription: Prevents load failures and incorrect query behavior
tags: redisvl, hash, json, vectorizer, schema, dtype
description: Keep Storage Type, Schema, and Vector Representation Aligned
alwaysApply: true
---

## Keep Storage Type, Schema, and Vector Representation Aligned

A common source of RedisVL workflow failures is misalignment: the schema says one thing, the vectorizer returns another, and the stored representation uses a third format. Fix alignment before changing retrieval logic.

**Correct:** Match `storage_type`, `dims`, `datatype`, and stored vector format.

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

**Incorrect:** Load JSON-style float arrays into a HASH workflow or mismatch the dimensions.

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
