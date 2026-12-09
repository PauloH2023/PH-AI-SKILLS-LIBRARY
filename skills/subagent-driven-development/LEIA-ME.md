# subagent-driven-development (cópia de terceiros)

- **Origem:** https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills/subagent-driven-development (commit `22f0b463e7a5e579904dd6211a520321035526f7`, copiado em 08/12/2026)
- **Item da biblioteca:** 40
- **Licença:** MIT — Copyright (c) 2025 Jesse Vincent. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, implementer-prompt.md, task-reviewer-prompt.md, references/batching.md, references/cannot-verify.md, references/final-review.md, references/fix-loop.md, references/handling-reports.md, references/preflight.md, references/resuming.md

## O que faz

Executa planos de implementação com tarefas independentes usando subagentes na sessão atual.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use when executing implementation plans with independent tasks in the current session

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Execute plan by dispatching a fresh implementer subagent per task, a task review (spec compliance + code quality) after each, and a broad whole-branch review at the end.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `implementer-prompt.md`
- `task-reviewer-prompt.md`
- `references/batching.md`
- `references/cannot-verify.md`
- `references/final-review.md`
- `references/fix-loop.md`
- `references/handling-reports.md`
- `references/preflight.md`
- `references/resuming.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/subagent-driven-development/`. Para usar, invoque a skill pelo nome (`/subagent-driven-development`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
