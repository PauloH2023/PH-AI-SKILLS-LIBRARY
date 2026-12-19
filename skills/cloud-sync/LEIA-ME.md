# cloud-sync (cópia de terceiros)

- **Origem:** https://github.com/thedotmack/claude-mem/tree/0714da95abbb43b5158215275f6e5583562152e8/plugin/skills/cloud-sync (commit `0714da95abbb43b5158215275f6e5583562152e8`, copiado em 08/12/2026)
- **Item da biblioteca:** 44
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Configura ou verifica a sincronização em nuvem do claude-mem com cmem.ai Pro. Usar quando o usuário diz 'configurar sync em nuvem', 'sincronize minhas memórias', 'cmem pro', 'backup em nuvem', 'status do sync' ou quer o banco de memória com backup ou sincronizado na conta cmem.ai.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Set up or check claude-mem cloud sync with cmem.ai Pro. Use when the user says "set up cloud sync", "sync my memories", "cmem pro", "cloud backup", "sync status", or wants their memory database backed up or synced to their cmem.ai account.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> The installed worker syncs through SyncHub. There is one client, one durable operation log, and no separate sync daemon. This skill checks status and points the user to the installer's cmem.ai sign-in, which writes the connection.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/cloud-sync/`. Para usar, invoque a skill pelo nome (`/cloud-sync`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
