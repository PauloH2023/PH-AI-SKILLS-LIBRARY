# postgres (cópia de terceiros)

- **Origem:** https://github.com/timescale/pg-aiguide (commit `61942bb07adc2e2aa65ff9dc92ff54285534e1ed`, copiado em 08/12/2026)
- **Item da biblioteca:** 70
- **Licença:** Apache License 2.0 — Copyright 2025 Timescale, Inc. (Tiger Data). O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Skills de Postgres e TimescaleDB: desenho de tabelas, migração, hypertables, busca híbrida e semântica (pgvector), PostGIS e exploração de schema. O repositório também traz um servidor MCP, que não foi baixado aqui — só as skills.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use this skill for any PostgreSQL database work — table design, indexing, data types, constraints, extensions (pgvector, PostGIS, TimescaleDB), search, and migrations. **Trigger when user asks to:** - Explore an existing PostgreSQL database to understand its objects and relationships - Design or modify PostgreSQL tables, schemas, or data models - Choose data types, constraints, indexes, or partitioning strategies - Work with pgvector embeddings, semantic search, or RAG - Set up full-text search, hybrid search, or BM25 ranking - Use PostGIS for spatial/geographic data - Set up TimescaleDB hypertables for time-series data - Migrate tables to hypertables or evaluate migration candidates - Plan or execute safe schema migrations with zero downtime **Keywords:** PostgreSQL, Postgres, SQL, schema, table design, indexes, constraints, pgvector, PostGIS, TimescaleDB, hypertable, semantic search, hybrid search, BM25, time-series, migration

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> This skill provides comprehensive PostgreSQL expertise through specialized references. Load the appropriate reference based on the task.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/backfill-strategies.md`
- `references/complete-example.md`
- `references/design-postgis-tables.md`
- `references/design-postgres-tables.md`
- `references/find-hypertable-candidates.md`
- `references/migrate-postgres-tables-to-hypertables.md`
- `references/pgvector-semantic-search.md`
- `references/postgres-database-migration.md`
- `references/postgres-hybrid-text-search.md`
- `references/setup-timescaledb-hypertables.md`
- `references/validation-queries.md`
- `references/schema-exploration/guide.md`

## Como usar

Copie a pasta para `~/.claude/skills/postgres/` e invoque com `/postgres` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
