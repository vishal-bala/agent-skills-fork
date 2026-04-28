---
name: redisvl-sdk-workflows
description: Workflow-first RedisVL Python guidance for Redis-backed search workloads. Use this skill when working with RedisVL schema design, `IndexSchema`, `SearchIndex`, `AsyncSearchIndex`, ingestion, vectorizer setup, vector or hybrid queries, result verification, or end-to-end Redis-backed search workflows.
---

# RedisVL SDK Workflows

Use RedisVL abstractions as the default path for normal search workloads. Prefer `IndexSchema`, `SearchIndex` or `AsyncSearchIndex`, RedisVL query classes, and RedisVL vectorizers over raw `FT.*` commands unless the user explicitly needs low-level Redis syntax.

## Workflow

Follow this order:

1. Choose `storage_type` based on document shape.
2. Define an `IndexSchema` that matches the data and vectorizer output.
3. Choose and configure the vectorizer before loading data.
4. Create a new index or connect to an existing one.
5. Load or upsert documents with representations that match the schema.
6. Query with `VectorQuery`, filters, or `HybridQuery`.
7. Verify index state and search results before claiming the workflow works.

## Sync vs Async

- Use `SearchIndex` for ordinary scripts, notebooks, and low-concurrency paths.
- Use `AsyncSearchIndex` when the surrounding application is already async or when async batching is materially useful.
- Do not mix sync and async snippets in the same recommended path unless the user explicitly asks for both.

## Verification

Verify the workflow with RedisVL-native checks:

- Enable `validate_on_load` when schema/data mismatches are plausible.
- Check `exists()` before assuming an index is queryable.
- Inspect `info()` or `rvl index info` when field layout or storage type matters.
- Fetch representative records with `fetch()`.
- Use `paginate()` for sanity checks over larger datasets.
- Inspect query outputs, especially returned scores or distances, before concluding retrieval quality is correct.

## Overlap Boundary

- Keep generic Redis data-structure, memory, connection, and security advice out of this skill.
- If the task becomes general Redis modeling rather than RedisVL workflow design, fall back to the official Redis data-type guidance instead of assuming RedisVL-specific advice is enough.
- Keep this skill focused on idiomatic RedisVL SDK workflows for search and indexing.

## References

Open these only as needed:

- `references/core-workflow.md` for the canonical schema -> index -> load -> query -> verify path.
- `references/storage-and-vectors.md` for HASH vs JSON, vector formats, `array_to_buffer`, JSONPath details, and mismatch debugging.
- `references/hybrid-search.md` for `HybridQuery` vs `AggregateHybridQuery`, scorer selection, fusion defaults, and tuning notes.
- `references/official-links.md` for current official docs and notebook links.
