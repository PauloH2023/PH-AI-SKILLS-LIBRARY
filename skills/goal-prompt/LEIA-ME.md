# goal-prompt (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Drafts copy-paste-ready /goal commands for goal mode in Claude Code and Codex. Use when the user asks to create, write, rewrite, improve, compress, clean up, or prepare a goal prompt, goal condition, /goal command, goal-mode objective, or copy-ready long-running task objective.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> `/goal` keeps the agent working until a completion condition is met. Both Claude Code and Codex take it as one line, max 4,000 characters. In Claude Code a small model re-judges the condition after each turn from the transcript alone — it cannot run commands.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `scripts/format_goal_prompt.py`
- `scripts/test_format_goal_prompt.py`

## Como usar

Copie a pasta para `~/.claude/skills/goal-prompt/` e invoque com `/goal-prompt` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
