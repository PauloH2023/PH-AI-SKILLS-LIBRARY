# codebase-design (cópia de terceiros)

- **Origem:** https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/engineering/codebase-design (commit `9169c92c5e536f285f006f878095963b4afc675e`, copiado em 08/12/2026)
- **Item da biblioteca:** 55
- **Licença:** MIT — Copyright (c) 2026 Matt Pocock. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Vocabulário compartilhado para projetar módulos profundos. Usar quando o usuário quer projetar ou melhorar a interface de um módulo, encontrar oportunidades de aprofundamento, decidir onde vai uma costura, tornar o código mais testável ou navegável por IA, ou quando outra skill precisa do vocabulário de módulos profundos.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module's interface, find deepening opportunities, decide where a seam goes, make code more testable or AI-navigable, or when another skill needs the deep-module vocabulary.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Design **deep modules**: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface. Use this language and these principles wherever code is being designed or restructured. The aim is leverage for callers, locality for maintainers, and testability for everyone.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/codebase-design/`. Para usar, invoque a skill pelo nome (`/codebase-design`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
