# git-guardrails-claude-code (cópia de terceiros)

- **Origem:** https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/misc/git-guardrails-claude-code (commit `9169c92c5e536f285f006f878095963b4afc675e`, copiado em 08/12/2026)
- **Item da biblioteca:** 55
- **Licença:** MIT — Copyright (c) 2026 Matt Pocock. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, scripts/block-dangerous-git.sh

## O que faz

Configura hooks do Claude Code para bloquear comandos git perigosos (push, reset --hard, clean, branch -D, etc.) antes de executarem. Usar quando o usuário quer prevenir operações destrutivas de git, adicionar hooks de segurança ou bloquear git push/reset no Claude Code.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, branch -D, etc.) before they execute. Use when user wants to prevent destructive git operations, add git safety hooks, or block git push/reset in Claude Code.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Sets up a PreToolUse hook that intercepts and blocks dangerous git commands before Claude executes them.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `scripts/block-dangerous-git.sh`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/git-guardrails-claude-code/`. Para usar, invoque a skill pelo nome (`/git-guardrails-claude-code`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
