---
title: Use a Hybrid-Safe Text Scorer
impact: HIGH
impactDescription: Improves text and vector score comparability in hybrid ranking
tags: redisvl, hybrid, bm25, scorer, ranking
description: Use a Hybrid-Safe Text Scorer
alwaysApply: true
---

## Use a Hybrid-Safe Text Scorer

Hybrid search mixes lexical and vector signals, so the text scorer should be chosen deliberately. For ranking-sensitive hybrid flows, a normalized text scorer is safer than leaving the text side fully implicit.

**Correct:** Use a normalized text scorer when hybrid rank quality matters.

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

**Incorrect:** Leave the text scorer implicit in a hybrid query where score balance matters.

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
