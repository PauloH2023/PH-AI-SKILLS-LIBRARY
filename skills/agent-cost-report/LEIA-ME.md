# agent-cost-report (cópia de terceiros)

- **Origem:** https://github.com/thedotmack/claude-mem/tree/0714da95abbb43b5158215275f6e5583562152e8/plugin/skills/agent-cost-report (commit `0714da95abbb43b5158215275f6e5583562152e8`, copiado em 08/12/2026)
- **Item da biblioteca:** 44
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md, scripts/acr.py, scripts/acr/render.py

## O que faz

Relatório de custos de agente crível para qualquer período, padrão dos últimos 7 dias completos (PT), sem contar hoje. Tokens medidos de transcrições do Claude Code precificados a preços de lista OpenRouter (ESTIMADO), gasto medido de provedor quando há fonte autorizada e notas de incerteza.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Believable agent cost report for any period, default the last 7 full days PT, not counting today. Measured tokens from Claude Code transcripts priced at OpenRouter list prices (ESTIMATED), measured provider spend when a sanctioned source exists, note-taker cost separate, Timing-style HTML/PDF plus report.json, line-items.csv, evidence.json.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> **Claude-Mem / Claude Code skill.** Runtime is the `scripts/` pipeline (transcripts → tokens → dollars → Timing-style report) plus a progressive Mem Search review pass that confirms the drafted labels. The Notion draft is SPEC history only — never the product, never the runtime, never the ship vehicle.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`
- `scripts/acr.py`
- `scripts/acr/render.py`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/agent-cost-report/`. Para usar, invoque a skill pelo nome (`/agent-cost-report`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
