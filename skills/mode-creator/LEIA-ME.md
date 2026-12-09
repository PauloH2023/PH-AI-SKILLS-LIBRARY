# mode-creator (cópia de terceiros)

- **Origem:** https://github.com/thedotmack/claude-mem/tree/0714da95abbb43b5158215275f6e5583562152e8/plugin/skills/mode-creator (commit `0714da95abbb43b5158215275f6e5583562152e8`, copiado em 08/12/2026)
- **Item da biblioteca:** 44
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md, references/mode-authoring.md, references/telegram.md

## O que faz

Cria, instala, ativa e verifica interativamente modos customizados do claude-mem, incluindo tipos de observação específicos de domínio, tags de conceito, alertas opcionais no Telegram, setup de bot, reinício de worker e verificação de contexto de inicialização. Usar sempre que alguém pede um modo customizado.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Interactively create, install, activate, and verify custom claude-mem modes, including domain-specific observation types, concept tags, optional Telegram alerts, bot setup, worker restart, and startup-context verification. Use this whenever someone asks to customize what claude-mem remembers, create or change a mode, track domain-specific notes, add observation types or tags, or send Telegram notifications for particular memories—even if they do not use the word "mode.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Create a useful note-taking system, not merely a valid JSON file. Interview the user, propose a small taxonomy, obtain approval, install it durably, configure optional alerts, restart the worker, and prove the active mode appears in startup context.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`
- `references/mode-authoring.md`
- `references/telegram.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/mode-creator/`. Para usar, invoque a skill pelo nome (`/mode-creator`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
