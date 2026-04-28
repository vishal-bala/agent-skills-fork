# Hybrid Search

Use this file when the task involves `HybridQuery`, text plus vector retrieval, or tuning hybrid-search quality.

## Choose the query type first

- Prefer `HybridQuery` whenever it is available.
- Use `HybridQuery` for Redis 8.4+ `FT.HYBRID` workflows, RRF support, and runtime vector-search parameters such as `knn_ef_runtime`.
- Use `AggregateHybridQuery` only when `HybridQuery` is unavailable for the target deployment or when the workflow specifically needs `FT.AGGREGATE`-style processing.
- Prefer RedisVL query objects over manually composing raw `FT.HYBRID` or `FT.AGGREGATE` strings.

## Recommended `HybridQuery` starting point

```python
from redisvl.query import HybridQuery
from redisvl.utils.vectorize import OpenAITextVectorizer

vectorizer = OpenAITextVectorizer(model="text-embedding-3-small")
query_vector = vectorizer.embed("authentication middleware", as_buffer=True)

query = HybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=query_vector,
    vector_field_name="embedding",
    text_scorer="BM25STD.NORM",
    combination_method="RRF",
    yield_text_score_as="text_score",
    yield_vsim_score_as="vector_score",
    yield_combined_score_as="hybrid_score",
    dtype="float32",
    return_fields=["title", "content"],
    num_results=10,
)
```

## Recommended `AggregateHybridQuery` starting point

```python
from redisvl.query import AggregateHybridQuery
from redisvl.utils.vectorize import OpenAITextVectorizer

vectorizer = OpenAITextVectorizer(model="text-embedding-3-small")
query_vector = vectorizer.embed("authentication middleware", as_buffer=True)

query = AggregateHybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=query_vector,
    vector_field_name="embedding",
    text_scorer="BM25STD.NORM",
    alpha=0.7,
    dtype="float32",
    return_fields=["title", "content"],
    num_results=10,
)
```

## Porting a LINEAR query between classes

If you need the same linear weighting semantics in both classes, flip the alpha definition explicitly.

```python
from redisvl.query import AggregateHybridQuery, HybridQuery

# HybridQuery.linear_alpha weights the text score.
hybrid_query = HybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=query_vector,
    vector_field_name="embedding",
    combination_method="LINEAR",
    linear_alpha=0.3,  # 30% text, 70% vector
)

# AggregateHybridQuery.alpha weights the vector score.
aggregate_query = AggregateHybridQuery(
    text="authentication middleware",
    text_field_name="content",
    vector=query_vector,
    vector_field_name="embedding",
    alpha=0.7,  # same 30% text, 70% vector split
)
```

## Scorer and fusion guidance

- Redis defaults the text scorer to `BM25STD`.
- For hybrid search, prefer a normalized scorer so text scores combine more predictably with vector-side ranking.
- Start with `BM25STD.NORM` when ranking precision matters more than throughput.
- Consider `BM25STD.TANH` when you want normalized behavior with less dependence on collection-wide min/max statistics.

## Combination guidance

- Current official RedisVL query docs and the Redis `FT.HYBRID` command docs both say that when `HybridQuery.combination_method` is omitted, the server defaults to `RRF`.
- Use `RRF` when you want strong out-of-the-box rank fusion without weight tuning.
- Use `LINEAR` only when you are prepared to tune weights intentionally.
- `AggregateHybridQuery` does not support RRF; it only supports linear score construction.
- Beware the alpha mismatch:
  - `HybridQuery.linear_alpha` weights the text score
  - `AggregateHybridQuery.alpha` weights the vector similarity
- When porting between the two classes, do not copy alpha values blindly.
- `AggregateHybridQuery` uses `FT.AGGREGATE`, so runtime vector-search parameters are not available there. If you need `ef_runtime`, `search_window_size`, or related runtime tuning, prefer `HybridQuery`.

## When to debug hybrid results

If hybrid results look wrong, inspect these in order:

1. text field selection
2. vector field selection and dimensions
3. scorer choice
4. fusion method (`RRF` vs `LINEAR`)
5. alpha semantics if switching between `HybridQuery` and `AggregateHybridQuery`
6. returned score aliases and how the application interprets them
