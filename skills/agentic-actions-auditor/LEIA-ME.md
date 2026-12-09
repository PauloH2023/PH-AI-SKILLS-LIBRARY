# agentic-actions-auditor (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Audits GitHub Actions workflows for security vulnerabilities in AI agent integrations including Claude Code Action, Gemini CLI, OpenAI Codex, and GitHub AI Inference. Detects attack vectors where attacker-controlled input reaches AI agents running in CI/CD pipelines, including env var intermediary patterns, direct expression injection, dangerous sandbox configurations, and wildcard user allowlists. Use when reviewing workflow files that invoke AI coding agents, auditing CI/CD pipeline security for prompt injection risks, or evaluating agentic action configurations.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Static security analysis guidance for GitHub Actions workflows that invoke AI coding agents. This skill teaches you how to discover workflow files locally or from remote GitHub repositories, identify AI action steps, follow cross-file references to composite actions and reusable workflows that may contain hidden AI agents, capture security-relevant configuration, and detect attack vectors where attacker-controlled input reaches an AI agent running in a CI/CD pipeline.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `references/action-profiles.md`
- `references/cross-file-resolution.md`
- `references/foundations.md`
- `references/vector-a-env-var-intermediary.md`
- `references/vector-b-direct-expression-injection.md`
- `references/vector-c-cli-data-fetch.md`
- `references/vector-d-pr-target-checkout.md`
- `references/vector-e-error-log-injection.md`
- `references/vector-f-subshell-expansion.md`
- `references/vector-g-eval-of-ai-output.md`
- `references/vector-h-dangerous-sandbox-configs.md`
- `references/vector-i-wildcard-allowlists.md`

## Como usar

Copie a pasta para `~/.claude/skills/agentic-actions-auditor/` e invoque com `/agentic-actions-auditor` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
