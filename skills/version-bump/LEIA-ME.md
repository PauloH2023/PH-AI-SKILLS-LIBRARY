# version-bump (cópia de terceiros)

- **Origem:** https://github.com/thedotmack/claude-mem/tree/0714da95abbb43b5158215275f6e5583562152e8/plugin/skills/version-bump (commit `0714da95abbb43b5158215275f6e5583562152e8`, copiado em 08/12/2026)
- **Item da biblioteca:** 44
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Fluxo de release do mantenedor apenas para o repositório thedotmack/claude-mem. Lida com incrementos de versão em manifests package.json, marketplace.json e plugin.json, verificação de build, tags git, releases no GitHub e geração de changelog. Publicação npm.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Maintainer release workflow for the thedotmack/claude-mem repository only. Handles version increments across package.json, marketplace.json, plugin.json manifests, build verification, git tagging, GitHub releases, and changelog generation. npm publishing is done by the tag-triggered GitHub Actions workflow through npm trusted publishing. Does not apply to any other repository or npm package.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> **IMPORTANT:** Plan and write detailed release notes before starting.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/version-bump/`. Para usar, invoque a skill pelo nome (`/version-bump`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
