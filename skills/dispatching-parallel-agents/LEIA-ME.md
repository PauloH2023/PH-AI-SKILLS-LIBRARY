# dispatching-parallel-agents (cópia de terceiros)

- **Origem:** https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills/dispatching-parallel-agents (commit `22f0b463e7a5e579904dd6211a520321035526f7`, copiado em 08/12/2026)
- **Item da biblioteca:** 40
- **Licença:** MIT — Copyright (c) 2025 Jesse Vincent. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Despacha duas ou mais tarefas independentes para agentes em paralelo, quando não há estado compartilhado nem dependências sequenciais entre elas.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/dispatching-parallel-agents/`. Para usar, invoque a skill pelo nome (`/dispatching-parallel-agents`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
