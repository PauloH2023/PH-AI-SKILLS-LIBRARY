# executing-plans (cópia de terceiros)

- **Origem:** https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills/executing-plans (commit `22f0b463e7a5e579904dd6211a520321035526f7`, copiado em 08/12/2026)
- **Item da biblioteca:** 40
- **Licença:** MIT — Copyright (c) 2025 Jesse Vincent. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Executa um plano de implementação na sessão atual como implementador, quando o parceiro humano escolheu execução inline ou não há ferramenta de subagente disponível.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use when executing an implementation plan in the current session as the implementer yourself — your human partner chose inline execution, or no subagent tool is available

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Execute the plan yourself, task by task, in this session: no implementer subagent per task, no reviewer per task. One fresh-context review of the whole branch at the end.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/executing-plans/`. Para usar, invoque a skill pelo nome (`/executing-plans`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
