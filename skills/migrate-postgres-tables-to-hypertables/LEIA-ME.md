# migrate-postgres-tables-to-hypertables (cópia de terceiros)

- **Origem:** https://github.com/timescale/pg-aiguide (commit `61942bb07adc2e2aa65ff9dc92ff54285534e1ed`, copiado em 08/12/2026)
- **Item da biblioteca:** 70
- **Licença:** Apache License 2.0 — Copyright 2025 Timescale, Inc. (Tiger Data). O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Skills de Postgres e TimescaleDB: desenho de tabelas, migração, hypertables, busca híbrida e semântica (pgvector), PostGIS e exploração de schema. O repositório também traz um servidor MCP, que não foi baixado aqui — só as skills.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use this skill to migrate identified PostgreSQL tables to Timescale/TimescaleDB hypertables with optimal configuration and validation. **Trigger when user asks to:** - Migrate or convert PostgreSQL tables to hypertables - Execute hypertable migration with minimal downtime - Plan blue-green migration for large tables - Validate hypertable migration success - Configure compression after migration **Prerequisites:** Tables already identified as candidates (use find-hypertable-candidates first if needed) **Keywords:** migrate to hypertable, convert table, Timescale, TimescaleDB, blue-green migration, in-place conversion, create_hypertable, migration validation, compression setup Step-by-step migration planning including: partition column selection, chunk interval calculation, PK/constraint handling, migration execution (in-place vs blue-green), and performance validation queries.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Migrate identified PostgreSQL tables to TimescaleDB hypertables with optimal configuration, migration planning and validation.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como usar

Copie a pasta para `~/.claude/skills/migrate-postgres-tables-to-hypertables/` e invoque com `/migrate-postgres-tables-to-hypertables` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
