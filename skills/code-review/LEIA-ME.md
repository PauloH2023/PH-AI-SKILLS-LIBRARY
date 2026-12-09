# code-review (cópia de terceiros)

- **Origem:** https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/engineering/code-review (commit `9169c92c5e536f285f006f878095963b4afc675e`, copiado em 08/12/2026)
- **Item da biblioteca:** 55
- **Licença:** MIT — Copyright (c) 2026 Matt Pocock. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Revisa as mudanças desde um ponto fixo (commit, branch, tag ou merge-base) em dois eixos: Padrões (o código segue os padrões de codificação documentados do repositório?) e Especificação (o código corresponde ao que a issue/especificação de origem pediu?). Roda ambas as análises.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?). Runs both reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\".

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Two-axis review of the changes since a fixed point the user supplies:

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/code-review/`. Para usar, invoque a skill pelo nome (`/code-review`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
