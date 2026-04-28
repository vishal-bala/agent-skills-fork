# Storage and Vectors

Use this file when the user needs help choosing RedisVL `storage_type` or aligning stored vector formats with the schema.

## Choose HASH vs JSON in RedisVL

- Prefer `hash` when documents are flat and speed or compactness matters.
- Prefer `json` when documents are naturally nested or when indexed fields need JSONPath access.
- If the task becomes generic Redis data modeling rather than RedisVL workflow alignment, defer to the official Redis data-type guidance: <https://redis.io/docs/latest/develop/data-types/compare-data-types/>

## HASH specifics

- HASH is the RedisVL default recommendation for flat data.
- Vector values should be stored as byte buffers for HASH-backed vector fields in normal RedisVL workflows.
- Field names map directly to top-level hash fields.

```python
from redisvl.redis.utils import array_to_buffer

doc = {
    "id": "doc-1",
    "content": "RedisVL with HASH storage",
    # Example only: dimensions are truncated for readability.
    # In real use, pass the full embedding with the same dtype and dims as the schema.
    "embedding": array_to_buffer([0.1, 0.2, 0.3, ...], dtype="float32"),
}
```

- Prefer `array_to_buffer(...)` or `vectorizer.embed(..., as_buffer=True)` over handwritten NumPy conversions so dtype handling stays explicit, including non-default floating point types.

## JSON specifics

- JSON works best when the source documents are already nested.
- Vector values should be stored as float arrays, not byte buffers.
- For nested fields, set explicit JSONPath values in the schema.

```python
schema = {
    "index": {
        "name": "json-docs",
        "prefix": "doc",
        "storage_type": "json",
    },
    "fields": [
        {"name": "title", "type": "text", "path": "$.metadata.title"},
        {
            "name": "embedding",
            "type": "vector",
            "path": "$.embedding",
            "attrs": {
                "algorithm": "flat",
                "datatype": "float32",
                "dims": 1536,
                "distance_metric": "cosine"
            }
        }
    ]
}

doc = {
    "metadata": {"title": "RedisVL with JSON storage"},
    # Example only: dimensions are truncated for readability.
    "embedding": [0.1, 0.2, 0.3, ...]
}
```

## Alignment checks

- Keep vectorizer output dimension equal to schema `dims`.
- Keep schema `datatype` aligned with how vectors are serialized.
- Keep storage representation aligned with `storage_type`:
  - HASH -> bytes
  - JSON -> float arrays
- Keep field or JSONPath names aligned with the documents actually being loaded.

## Useful escalation rule

When errors look like load-time or query-time type mismatches, inspect:

- schema field definitions first:
  - wrong `dims` usually fails on load or returns server-side vector length errors
  - wrong `datatype` usually shows up as unreadable bytes, bad distances, or deserialization issues
  - wrong `path` or field name usually looks like missing-vector or missing-text-field failures
- vectorizer output next:
  - confirm the provider emits the dimension the schema expects
  - confirm the buffer dtype matches the schema dtype
- stored representation after that:
  - HASH vectors should be bytes
  - JSON vectors should be numeric arrays
- `validate_on_load` and Redis error messages before changing query code:
  - fix ingestion/schema alignment first, then revisit retrieval logic
