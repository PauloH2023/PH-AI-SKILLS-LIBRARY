# schema-exploration (cópia de terceiros)

- **Origem:** https://github.com/timescale/pg-aiguide (commit `61942bb07adc2e2aa65ff9dc92ff54285534e1ed`, copiado em 08/12/2026)
- **Item da biblioteca:** 70
- **Licença:** Apache License 2.0 — Copyright 2025 Timescale, Inc. (Tiger Data). O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Skills de Postgres e TimescaleDB: desenho de tabelas, migração, hypertables, busca híbrida e semântica (pgvector), PostGIS e exploração de schema. O repositório também traz um servidor MCP, que não foi baixado aqui — só as skills.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Explore an existing PostgreSQL database before answering questions about its data or writing SQL. Use this skill whenever a user asks for a query or a data-backed answer against an unfamiliar schema (counts, missing or failed records, recent changes), asks where a business concept lives, or asks how tables, joins, views, routines, triggers, RLS, or extensions work. Find the relevant objects with read-only pg_catalog queries, then request approval before inspecting data-derived statistics or rows. Not a schema-design or migration guide.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Start with the user's question, not a full-database audit unless that is the explicit ask. Use the database connection already available to you; if none is available, ask for access or work from provided schema files. Stay within the database and schemas the user has authorized. Catalog metadata can reveal sensitive names or source code: do not export it unnecessarily.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/data-values.md`
- `references/extensions.md`
- `references/foreign-tables.md`
- `references/overview.md`
- `references/partitioning-and-inheritance.md`
- `references/psql.md`
- `references/query-authoring.md`
- `references/routines.md`
- `references/security.md`
- `references/tables.md`
- `references/triggers.md`
- `references/views.md`

## Como usar

Copie a pasta para `~/.claude/skills/schema-exploration/` e invoque com `/schema-exploration` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
