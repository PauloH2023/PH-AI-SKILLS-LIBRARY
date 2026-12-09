# taint-trace (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Improves taint-analysis coverage and precision by using Trailmark graphs to repair native source, sink, sanitizer, propagation, and type models, then runs an existing taint analyzer. Use when analysis misses flows, cannot resolve framework bindings, or produces false positives from imprecise models.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Make an existing static taint analyzer understand the codebase's missing contracts. Trailmark supplies structural evidence; the chosen analyzer computes taint flows. Every reported flow must identify the analyzer run and the models it depended on.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `references/artifacts.md`
- `references/catalog.md`
- `references/checker-framework.md`
- `references/clang.md`
- `references/codeql.md`
- `references/graph-evidence.md`
- `references/infer.md`
- `references/joern.md`
- `references/model-quality.md`
- `references/opengrep.md`
- `references/psalm.md`
- `references/pysa.md`
- `references/semgrep.md`
- `scripts/activation.py`
- `scripts/catalog.py`
- `scripts/contracts.py`
- `scripts/finding_comparison.py`
- `scripts/graph_context.py`
- `scripts/joern_fixture.py`
- `scripts/manifest_validation.py`
- `scripts/native.py`
- `scripts/psalm_feature_probes.py`
- `scripts/psalm_features.py`
- `scripts/psalm_version.py`
- `scripts/pyproject.toml`
- `scripts/requirements-test.txt`
- `scripts/runner.py`
- `scripts/runner_artifacts.py`
- `scripts/runner_config.py`
- `scripts/runner_contracts.py`
- `scripts/runner_probe.py`
- `scripts/runner_startup.py`
- `scripts/taint_trace.py`
- `scripts/taint_trace.sh`
- `scripts/test_activation.py`
- `scripts/test_graph.py`
- `scripts/test_joern.py`
- `scripts/test_native.py`
- `scripts/test_precision.py`
- `scripts/test_psalm_compat.py`
- `scripts/test_psalm_features.py`
- `scripts/test_report.py`
- `scripts/test_runner.py`
- `scripts/test_style.py`
- `scripts/test_taint_trace.py`
- `scripts/trace_artifacts.py`
- `scripts/trace_report.py`

## Como usar

Copie a pasta para `~/.claude/skills/taint-trace/` e invoque com `/taint-trace` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
