---
title: Translate Linear Weights Explicitly Between Hybrid Query Classes
impact: HIGH
impactDescription: Prevents inverted weighting when porting between query classes
tags: redisvl, hybrid, linear, alpha, aggregatehybridquery
description: Translate Linear Weights Explicitly Between Hybrid Query Classes
alwaysApply: true
---

## Translate Linear Weights Explicitly Between Hybrid Query Classes

`HybridQuery` and `AggregateHybridQuery` do not define alpha the same way. `HybridQuery.linear_alpha` weights the text score, while `AggregateHybridQuery.alpha` weights the vector similarity. When porting a linear hybrid query between the two classes, translate the weights deliberately.

**Correct:** Flip the alpha definition when expressing the same text/vector balance.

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

**Incorrect:** Copy the same alpha value between the two classes.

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
