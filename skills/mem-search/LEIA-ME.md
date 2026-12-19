# mem-search (cópia de terceiros)

- **Origem:** https://github.com/thedotmack/claude-mem/tree/0714da95abbb43b5158215275f6e5583562152e8/plugin/skills/mem-search (commit `0714da95abbb43b5158215275f6e5583562152e8`, copiado em 08/12/2026)
- **Item da biblioteca:** 44
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Busca inteligente (padrão). Pesquisa o banco de memória persistente entre sessões do claude-mem em três passos — busca, timeline e get_observations selecionadas. Usar quando o usuário pergunta 'já resolvemos isso?', 'como fizemos X da última vez?' ou precisa de trabalho anterior.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Smart search (default). Search claude-mem's persistent cross-session memory database in three steps — search, timeline, then selected get_observations. Use when user asks "did we already solve this?", "how did we do X last time?", or needs work from previous sessions.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Search past work across all sessions. Use the original three-step mem-search workflow by default: search → timeline → selected get_observations. Reason about the index and context before choosing details. Do not use auto or guided modes.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/mem-search/`. Para usar, invoque a skill pelo nome (`/mem-search`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
