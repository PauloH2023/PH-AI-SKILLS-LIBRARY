# diagnosing-superpowers (cópia de terceiros)

- **Origem:** https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills/diagnosing-superpowers (commit `22f0b463e7a5e579904dd6211a520321035526f7`, copiado em 08/12/2026)
- **Item da biblioteca:** 40
- **Licença:** MIT — Copyright (c) 2025 Jesse Vincent. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, references/context-safety.md, references/github-issues.md, references/session-discovery.md, templates/bundle-README.md, templates/case.md, templates/issue.md, templates/report.md

## O que faz

Diagnostica quando uma sessão com superpowers deu errado — trabalho repetido, planos ignorados, tropeços, resultados ruins, skill que não disparou, demora ou custo alto — e ajuda a montar um relatório de bug para os mantenedores.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use when a superpowers session went wrong and your human partner wants to know why — repeated work, ignored plans, stumbles, poor results, a skill that didn't fire, "it took too long", "why is it so expensive", "what is it doing" — or wants to build a bug report for the superpowers maintainers, for the current session or a past one identified by id or path, on any harness.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Pin down with your human partner what went wrong in a session, read the transcripts on disk, and report what happened with evidence. You report; you do not diagnose superpowers. Whoever triages the bundle or the issue decides whether superpowers changes.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/context-safety.md`
- `references/github-issues.md`
- `references/session-discovery.md`
- `templates/bundle-README.md`
- `templates/case.md`
- `templates/issue.md`
- `templates/report.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/diagnosing-superpowers/`. Para usar, invoque a skill pelo nome (`/diagnosing-superpowers`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
