# handoff-mattpocock (cópia de terceiros)

- **Origem:** https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/productivity/handoff (commit `9169c92c5e536f285f006f878095963b4afc675e`, copiado em 08/12/2026)
- **Item da biblioteca:** 55
- **Licença:** MIT — Copyright (c) 2026 Matt Pocock. O arquivo `LICENSE` original está nesta pasta.
- **Nome original no repositório:** `handoff` (renomeado nesta cópia porque o nome já estava em uso por outra origem)
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Compacta a conversa atual em um documento de handoff para outro agente retomar.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Compact the current conversation into a handoff document for another agent to pick up.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) - not the current workspace.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/handoff-mattpocock/`. Para usar, invoque a skill pelo nome (`/handoff-mattpocock`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
