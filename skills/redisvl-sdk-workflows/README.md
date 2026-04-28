# RedisVL SDK Workflows

Workflow-first RedisVL guidance for agents working on Redis-backed search applications with the Python RedisVL client.

## Structure

- `SKILL.md` - Lean trigger and workflow entry point
- `references/` - Detailed RedisVL workflow guidance loaded on demand
- `rules/` - Three focused rule files used to build `AGENTS.md`
- `metadata.json` - Build metadata for the generated guide
- `AGENTS.md` - Compiled output (generated)

## Scope

This skill covers:

- `IndexSchema` design
- `SearchIndex` and `AsyncSearchIndex`
- ingestion and upsert workflows
- vectorizer alignment
- vector, filter, and hybrid queries
- end-to-end runtime verification

This skill intentionally does not re-teach generic Redis guidance already covered by `redis-development`.

## Build

Run from the repo root:

```bash
npm run validate
npm run build
```

## Rule Prefixes

- `workflow-` for core RedisVL SDK workflow rules
- `hybrid-` for hybrid-search-specific rules
