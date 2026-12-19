# find-hypertable-candidates (cópia de terceiros)

- **Origem:** https://github.com/timescale/pg-aiguide (commit `61942bb07adc2e2aa65ff9dc92ff54285534e1ed`, copiado em 08/12/2026)
- **Item da biblioteca:** 70
- **Licença:** Apache License 2.0 — Copyright 2025 Timescale, Inc. (Tiger Data). O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Skills de Postgres e TimescaleDB: desenho de tabelas, migração, hypertables, busca híbrida e semântica (pgvector), PostGIS e exploração de schema. O repositório também traz um servidor MCP, que não foi baixado aqui — só as skills.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use this skill to analyze an existing PostgreSQL database and identify which tables should be converted to Timescale/TimescaleDB hypertables. **Trigger when user asks to:** - Analyze database tables for hypertable conversion potential - Identify time-series or event tables in an existing schema - Evaluate if a table would benefit from Timescale/TimescaleDB - Audit PostgreSQL tables for migration to Timescale/TimescaleDB/TigerData - Score or rank tables for hypertable candidacy **Keywords:** hypertable candidate, table analysis, migration assessment, Timescale, TimescaleDB, time-series detection, insert-heavy tables, event logs, audit tables Provides SQL queries to analyze table statistics, index patterns, and query patterns. Includes scoring criteria (8+ points = good candidate) and pattern recognition for IoT, events, transactions, and sequential data.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Identify tables that would benefit from TimescaleDB hypertable conversion. After identification, use the companion "migrate-postgres-tables-to-hypertables" skill for configuration and migration.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como usar

Copie a pasta para `~/.claude/skills/find-hypertable-candidates/` e invoque com `/find-hypertable-candidates` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
