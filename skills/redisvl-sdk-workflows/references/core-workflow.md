# Core Workflow

Use this file when the task is to get from schema definition to verified Redis-backed search results with RedisVL.

## Canonical path

1. Define the schema with `IndexSchema.from_dict()` or `IndexSchema.from_yaml()`.
2. Instantiate `SearchIndex` or `AsyncSearchIndex`.
3. Create the index with explicit overwrite/drop intent.
4. Load documents using representations that match the schema.
5. Query with RedisVL query objects.
6. Verify records, index metadata, and returned results.

## Recommended sync path

```python
from redisvl.index import SearchIndex
from redisvl.query import VectorQuery
from redisvl.schema import IndexSchema
from redisvl.utils.vectorize import OpenAITextVectorizer

schema = IndexSchema.from_dict({
    "index": {
        "name": "docs-index",
        "prefix": "doc",
        "storage_type": "hash",
    },
    "fields": [
        {"name": "content", "type": "text"},
        {"name": "category", "type": "tag"},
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
index.create(overwrite=True, drop=False)

index.load(
    [
        {
            "id": "doc-1",
            "content": "RedisVL wraps Redis search workflows in Python abstractions.",
            "category": "docs",
            # HASH-backed vectors are typically stored as bytes. as_buffer=True keeps
            # the representation aligned with a FLOAT32 HASH vector field.
            "embedding": vectorizer.embed(
                "RedisVL wraps Redis search workflows in Python abstractions.",
                as_buffer=True,
            )
        }
    ],
    id_field="id"
)

query = VectorQuery(
    vector=vectorizer.embed("python abstractions for Redis search", as_buffer=True),
    vector_field_name="embedding",
    return_fields=["content", "category"],
    dtype="float32",
    num_results=3
)

results = index.query(query)
```

## Recommended async path

```python
from redisvl.index import AsyncSearchIndex
from redisvl.query import VectorQuery
from redisvl.schema import IndexSchema
from redisvl.utils.vectorize import OpenAITextVectorizer

schema = IndexSchema.from_dict({
    "index": {
        "name": "docs-index",
        "prefix": "doc",
        "storage_type": "hash",
    },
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
index = AsyncSearchIndex(schema, redis_url="redis://localhost:6379", validate_on_load=True)
await index.create(overwrite=True, drop=False)
await index.load(
    [{
        "id": "doc-1",
        "content": "hello",
        # Use async embedding when the vectorizer supports it; otherwise compute
        # embeddings before entering the async indexing path.
        "embedding": await vectorizer.aembed("hello", as_buffer=True),
    }],
    id_field="id"
)

query = VectorQuery(
    vector=await vectorizer.aembed("greeting", as_buffer=True),
    vector_field_name="embedding",
    return_fields=["content"],
    dtype="float32",
    num_results=3
)

results = await index.query(query)
```

## Verification checklist

- Use `validate_on_load=True` when data shape errors are likely.
- Check `index.exists()` before debugging query logic.
- Inspect `index.info()` or `rvl index info -i <index-name>` when schema shape is in doubt.
- Fetch known records with `index.fetch("<id>")`.
- Inspect query return fields and score/distance columns, not just result count.
- Use `index.paginate(...)` when verifying broader dataset coverage.

## General query hints

- Query-time `stopwords` apply to more than hybrid search. Set the language explicitly for any text-bearing query type when the indexed text is not English.
- Vector distance normalization is also broader than hybrid search. Redis cosine distance is a distance value in the `0..2` range; `normalize_vector_distance=True` on supported vector query types converts supported distances into a `0..1` similarity-style value.
- When comparing scores across systems, check whether you are looking at raw Redis distances or normalized RedisVL scores before drawing conclusions.

## Index lifecycle notes

- Use `create(overwrite=True, drop=False)` when replacing index metadata while preserving documents.
- Use `create(overwrite=True, drop=True)` only when a clean slate is intended.
- Use `from_existing()` when the user wants to connect to an already-created Redis index instead of redefining it in application code.
- Use `from_existing()` only after checking that the live index schema, `storage_type`, and vector dtype actually match the application assumptions.
