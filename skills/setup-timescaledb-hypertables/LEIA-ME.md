# setup-timescaledb-hypertables (cópia de terceiros)

- **Origem:** https://github.com/timescale/pg-aiguide (commit `61942bb07adc2e2aa65ff9dc92ff54285534e1ed`, copiado em 08/12/2026)
- **Item da biblioteca:** 70
- **Licença:** Apache License 2.0 — Copyright 2025 Timescale, Inc. (Tiger Data). O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Skills de Postgres e TimescaleDB: desenho de tabelas, migração, hypertables, busca híbrida e semântica (pgvector), PostGIS e exploração de schema. O repositório também traz um servidor MCP, que não foi baixado aqui — só as skills.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use this skill when creating database schemas or tables for Timescale, TimescaleDB, TigerData, or Tiger Cloud, especially for time-series, IoT, metrics, events, or log data. Use this to improve the performance of any insert-heavy table. **Trigger when user asks to:** - Create or design SQL schemas/tables AND Timescale/TimescaleDB/TigerData/Tiger Cloud is available - Set up hypertables, compression, retention policies, or continuous aggregates - Configure partition columns, segment_by, order_by, or chunk intervals - Optimize time-series database performance or storage - Create tables for sensors, metrics, telemetry, events, or transaction logs **Keywords:** CREATE TABLE, hypertable, Timescale, TimescaleDB, time-series, IoT, metrics, sensor data, compression policy, continuous aggregates, columnstore, retention policy, chunk interval, segment_by, order_by Step-by-step instructions for hypertable creation, column selection, compression policies, retention, continuous aggregates, and indexes.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Instructions for insert-heavy data patterns where data is inserted but rarely changed:

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como usar

Copie a pasta para `~/.claude/skills/setup-timescaledb-hypertables/` e invoque com `/setup-timescaledb-hypertables` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
