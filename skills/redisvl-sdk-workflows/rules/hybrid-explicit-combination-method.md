---
title: Make Hybrid Combination Method Explicit
impact: HIGH
impactDescription: Prevents unintended rank-fusion behavior
tags: redisvl, hybrid, rrf, linear, fusion
description: Make Hybrid Combination Method Explicit
alwaysApply: true
---

## Make Hybrid Combination Method Explicit

When hybrid ranking quality matters, declare the combination method instead of assuming readers or future maintainers will infer it from defaults or adjacent parameters.

**Correct:** Set the combination method explicitly.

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

**Incorrect:** Tune a hybrid query without declaring the intended fusion behavior.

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
