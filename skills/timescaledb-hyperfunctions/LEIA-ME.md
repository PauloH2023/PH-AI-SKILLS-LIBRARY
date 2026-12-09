# timescaledb-hyperfunctions (cópia de terceiros)

- **Origem:** https://github.com/timescale/pg-aiguide (commit `61942bb07adc2e2aa65ff9dc92ff54285534e1ed`, copiado em 08/12/2026)
- **Item da biblioteca:** 70
- **Licença:** Apache License 2.0 — Copyright 2025 Timescale, Inc. (Tiger Data). O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Skills de Postgres e TimescaleDB: desenho de tabelas, migração, hypertables, busca híbrida e semântica (pgvector), PostGIS e exploração de schema. O repositório também traz um servidor MCP, que não foi baixado aqui — só as skills.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use this skill when writing analytical SQL over time-series data with the TimescaleDB Toolkit (timescaledb_toolkit extension) hyperfunctions: approximate percentiles, statistical summaries, time-weighted averages, counter/gauge rates, uptime/heartbeat tracking, state durations, OHLC candlesticks, approximate distinct counts, top-N, and downsampling. **Trigger when user asks to:** - Compute percentiles/medians/p95/p99 over large or rolled-up time-series data - Compute rates or deltas from monotonic counters (Prometheus-style) or gauges - Compute time-weighted averages or integrals over irregularly sampled data - Track uptime/downtime from heartbeats, or time spent in each state - Build OHLC/candlestick or VWAP data for financial ticks - Store re-aggregatable summaries in continuous aggregates (two-step aggregation, rollup) - Approximate COUNT DISTINCT, find top-N / most frequent values, or downsample for charts **Keywords:** timescaledb_toolkit, hyperfunctions, percentile_agg, uddsketch, tdigest, approx_percentile, stats_agg, time_weight, counter_agg, gauge_agg, heartbeat_agg, state_agg, candlestick_agg, hyperloglog, approx_count_distinct, min_n, max_n, mcv_agg, lttb, asap_smooth, rollup, two-step aggregation

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Hyperfunctions are SQL aggregates and accessors from the `timescaledb_toolkit` extension for analysis that plain PostgreSQL aggregates handle badly: percentiles that can be re-aggregated, rates over resetting counters, averages over irregular samples, uptime, state durations, and more.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como usar

Copie a pasta para `~/.claude/skills/timescaledb-hyperfunctions/` e invoque com `/timescaledb-hyperfunctions` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
