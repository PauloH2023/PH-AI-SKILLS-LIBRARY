# claude-handoff (cópia de terceiros)

- **Origem:** https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/in-progress/claude-handoff (commit `9169c92c5e536f285f006f878095963b4afc675e`, copiado em 08/12/2026)
- **Item da biblioteca:** 55
- **Licença:** MIT — Copyright (c) 2026 Matt Pocock. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Passa a conversa atual para um agente novo em background que retoma o trabalho imediatamente.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Hand the current conversation off to a fresh background agent that picks up the work immediately.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Write a handoff summary of the current conversation so a fresh agent can continue the work. Save it to the temporary directory of the user's OS, then launch a background agent seeded with it as its prompt: `claude --bg --name "<descriptive name>" -- "$(cat <summary file>)"`. Passing the file keeps the shell from running backticks or expanding `$` in the summary. It starts in the current working directory and returns immediately; the user manages it with `claude agents`.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/claude-handoff/`. Para usar, invoque a skill pelo nome (`/claude-handoff`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
