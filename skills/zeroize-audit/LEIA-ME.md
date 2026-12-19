# zeroize-audit (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Detects missing zeroization of sensitive data in source code and identifies zeroization removed by compiler optimizations, with assembly-level analysis, and control-flow verification. Use for auditing C/C++/Rust code handling secrets, keys, passwords, or other sensitive data.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `configs/c.yaml`
- `configs/default.yaml`
- `configs/rust.yaml`
- `prompts/report_template.md`
- `prompts/system.md`
- `prompts/task.md`
- `references/compile-commands.md`
- `references/detection-strategy.md`
- `references/ir-analysis.md`
- `references/mcp-analysis.md`
- `references/poc-generation.md`
- `references/rust-zeroization-patterns.md`
- `schemas/input.json`
- `schemas/output.json`
- `tools/analyze_asm.sh`
- `tools/analyze_cfg.py`
- `tools/analyze_heap.sh`
- `tools/analyze_ir_semantic.py`
- `tools/diff_ir.sh`
- `tools/diff_rust_mir.sh`
- `tools/emit_asm.sh`
- `tools/emit_ir.sh`
- `tools/emit_rust_asm.sh`
- `tools/emit_rust_ir.sh`
- `tools/emit_rust_mir.sh`
- `tools/extract_compile_flags.py`
- `tools/generate_poc.py`
- `tools/track_dataflow.sh`
- `tools/validate_rust_toolchain.sh`
- `tools/mcp/apply_confidence_gates.py`
- `tools/mcp/check_mcp.sh`
- `tools/mcp/normalize_mcp_evidence.py`
- `tools/scripts/check_llvm_patterns.py`
- `tools/scripts/check_mir_patterns.py`
- `tools/scripts/check_rust_asm.py`
- `tools/scripts/check_rust_asm_aarch64.py`
- `tools/scripts/check_rust_asm_x86.py`
- `tools/scripts/find_dangerous_apis.py`
- `tools/scripts/semantic_audit.py`
- `workflows/phase-0-preflight.md`
- `workflows/phase-1-source-analysis.md`
- `workflows/phase-2-compiler-analysis.md`
- `workflows/phase-3-interim-report.md`
- `workflows/phase-4-poc-generation.md`
- `workflows/phase-5-poc-validation.md`
- `workflows/phase-6-final-report.md`
- `workflows/phase-7-test-generation.md`

## Como usar

Copie a pasta para `~/.claude/skills/zeroize-audit/` e invoque com `/zeroize-audit` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
