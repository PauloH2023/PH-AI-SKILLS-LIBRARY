# setup-ts-deep-modules (cópia de terceiros)

- **Origem:** https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/in-progress/setup-ts-deep-modules (commit `9169c92c5e536f285f006f878095963b4afc675e`, copiado em 08/12/2026)
- **Item da biblioteca:** 55
- **Licença:** MIT — Copyright (c) 2026 Matt Pocock. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Conecta o dependency-cruiser a um repositório TypeScript para que cada pacote seja um módulo profundo, com a implementação escondida em subpastas e alcançável apenas pelos arquivos de entry-point. Invocação pelo usuário.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Wire dependency-cruiser into a TypeScript repo so each package is a deep module, with implementation hidden in subfolders and reachable only through its entry-point files. User-invoked.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Make every package in this repo a **deep module**: a lot of behaviour behind a small interface. A package's public surface is its **entry points** (the files at the package root), and everything in its subfolders is hidden. This skill installs [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) and the rules that make the entry points the only way in, then proves the rules bite.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/setup-ts-deep-modules/`. Para usar, invoque a skill pelo nome (`/setup-ts-deep-modules`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
