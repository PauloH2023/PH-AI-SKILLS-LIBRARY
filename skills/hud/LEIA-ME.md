# hud (cópia de terceiros)

- **Origem:** https://github.com/jarrodwatts/claude-hud (commit `34bdd0bcc6190ca31fd3c65b5bde1806893468c4`, copiado em 08/12/2026)
- **Item da biblioteca:** 60
- **Licença:** MIT — Copyright (c) 2026 Jarrod Watts. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

O claude-hud é uma linha de status (HUD) para o Claude Code que mostra uso de contexto, tarefas em andamento e outros sinais abaixo da entrada. Esta skill instala, verifica, personaliza e diagnostica o HUD.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Set up, check, change, preview, or report a problem with the claude-hud status line. Use when the user mentions the HUD or status line, wants something shown or hidden below the input, says it is blank, broken or wrong, or sees "Type /hud to fix it".

## Observações

Skill específica do Claude Code: usa `${CLAUDE_PLUGIN_ROOT}/hud.mjs` (incluído nesta pasta) e comandos `hud install`, `hud doctor`, `hud preview` e `hud report`. Requer Node 24. O SKILL.md cita um `settings.js` que não existe no repositório — o HUD grava as configurações em `settings.json` via `hud install`.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como usar

Copie a pasta para `~/.claude/skills/hud/` e invoque com `/hud` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
