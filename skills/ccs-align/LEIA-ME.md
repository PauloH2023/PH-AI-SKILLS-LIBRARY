# ccs-align (cópia de terceiros)

- **Origem:** https://github.com/thedotmack/claude-mem/tree/0714da95abbb43b5158215275f6e5583562152e8/plugin/skills/ccs-align (commit `0714da95abbb43b5158215275f6e5583562152e8`, copiado em 08/12/2026)
- **Item da biblioteca:** 44
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Executa o ciclo de respiração horário do assento CCS Align — prova que o worker local do claude-mem está saudável, puxa observações relevantes via busca → timeline → get_observations e as deposita em um cache intermediário do assento via grab → append → filter atômico.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Run the CCS Align seat's hourly breathing cycle — prove the local claude-mem worker is healthy, pull needle observations through search → timeline → get_observations, land them in a seat-owned middle cache via atomic grab → append → filter exclude-marks → replace, manage exclude marks, and walk house → project → seat rules to detect conflicts (SHADOW_HOUSE, DENY_ALLOW, DRIFT, CLOCK_HEADER) with an append-only rules-report.md. Use when asked to run CCS Align, breathe the alignment seat, refresh the middle cache, exclude or restore an observation, walk rules, check rules conflicts, or check the Worker Watch board.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> CCS Align is a **standing seat**, not a bird's-eye planner. Its one job, once an hour: talk to the **local** claude-mem worker, pull recent needle observations through the existing three-layer disclosure ladder, and land them in a **seat-owned middle cache** using grab → append → replace.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/ccs-align/`. Para usar, invoque a skill pelo nome (`/ccs-align`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
