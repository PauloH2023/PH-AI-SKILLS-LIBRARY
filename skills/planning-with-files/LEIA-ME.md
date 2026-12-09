# planning-with-files (cópia de terceiros)

- **Origem:** https://github.com/OthmanAdi/planning-with-files/tree/98892be34823a1c7c83d8cd0e85cea062a6bcbed/skills/planning-with-files (commit `98892be34823a1c7c83d8cd0e85cea062a6bcbed`, copiado em 08/12/2026)
- **Item da biblioteca:** 43
- **Licença:** MIT — Copyright (c) 2026 Ahmad Adi. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, scripts/attest-plan.sh, scripts/check-complete.sh, scripts/init-session.sh, scripts/ledger-append.sh, scripts/ledger-summary.sh, scripts/plan-doctor.sh, scripts/resolve-plan-dir.sh, scripts/session-catchup.py, scripts/set-active-plan.sh, scripts/skill-hook.sh, templates/findings.md, templates/loop.md, templates/progress.md, templates/task_plan.md

## O que faz

Planejamento persistente baseado em arquivos para trabalho multi-passo de agentes de IA. Mantém task_plan.md, findings.md e progress.md em disco; hooks de ciclo de vida injetam contexto selecionado de planejamento do projeto. Recuperação automática lê apenas arquivos de planejamento do projeto.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Persistent file-based planning for multi-step AI-agent work. Keeps task_plan.md, findings.md, and progress.md on disk; lifecycle hooks inject selected project planning context. Automatic recovery reads project planning files only. Explicit session-catchup.py --metadata reads same-project local agent session records and emits aggregate counts only; --replay may emit bounded nonce-framed excerpts. Optional gated mode can request continuation only when the host supports it and never runs commands declared in Markdown. The skill has no network upload path. Use for research or work needing 5+ tool calls.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Work like Manus: Use persistent markdown files as your "working memory on disk."

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `scripts/attest-plan.sh`
- `scripts/check-complete.sh`
- `scripts/init-session.sh`
- `scripts/ledger-append.sh`
- `scripts/ledger-summary.sh`
- `scripts/plan-doctor.sh`
- `scripts/resolve-plan-dir.sh`
- `scripts/session-catchup.py`
- `scripts/set-active-plan.sh`
- `scripts/skill-hook.sh`
- `templates/findings.md`
- `templates/loop.md`
- `templates/progress.md`
- `templates/task_plan.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/planning-with-files/`. Para usar, invoque a skill pelo nome (`/planning-with-files`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
