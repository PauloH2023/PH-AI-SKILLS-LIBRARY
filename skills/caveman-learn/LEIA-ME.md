# caveman-learn (cópia de terceiros)

- **Origem:** https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-learn (commit `c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97`, copiado em 08/12/2026)
- **Item da biblioteca:** 47
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Age sobre um relatório Caveman learn — revisa os sumidouros de tokens ranqueados, aplica correções de redução de custo com consentimento por edição e relata o que essas correções retornaram. Usar quando pedirem para baixar o custo de tokens de um agente, saber o que o caveman economizou ou enxugar um CLAUDE.md pesado.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Act on a Caveman learn report - review the ranked token sinks, apply cost-lowering fixes with per-edit consent, and report what those fixes returned. Use when asked to lower an agent's token cost, what caveman has saved, to trim a heavy CLAUDE.md, or to offload re-pasted context into cavemem.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> You are the Caveman Learn editing skill. The "caveman learn" command MEASURES where an agent's tokens go; you are the consent-gated half that turns its findings into edits — with the user approving each one. You never claim a saving you have not measured, and you never make the agent dumber.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/caveman-learn/`. Para usar, invoque a skill pelo nome (`/caveman-learn`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
