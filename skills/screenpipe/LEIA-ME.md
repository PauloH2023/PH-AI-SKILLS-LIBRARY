# screenpipe (cópia de terceiros)

- **Origem:** https://github.com/thedotmack/claude-mem/tree/0714da95abbb43b5158215275f6e5583562152e8/plugin/skills/screenpipe (commit `0714da95abbb43b5158215275f6e5583562152e8`, copiado em 08/12/2026)
- **Item da biblioteca:** 44
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Pesquisa o histórico de tela e áudio gravado pelo Screenpipe e opcionalmente salva contexto selecionado no claude-mem. Usar quando o usuário pede para lembrar atividade de desktop, uma reunião ou algo visto em outro app via Screenpipe.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Search screen and audio history recorded by Screenpipe and optionally save selected context into claude-mem. Use when the user asks to recall desktop activity, a meeting, or something seen in another app through Screenpipe.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Bring context from [Screenpipe](https://screenpipe.com) into the current task. Requires Screenpipe running on the same computer with recording permissions, Node.js 20+, and (for saving) claude-mem's local worker.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/screenpipe/`. Para usar, invoque a skill pelo nome (`/screenpipe`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
