# childhood (cópia de terceiros)

- **Origem:** https://github.com/thedotmack/claude-mem/tree/0714da95abbb43b5158215275f6e5583562152e8/plugin/skills/childhood (commit `0714da95abbb43b5158215275f6e5583562152e8`, copiado em 08/12/2026)
- **Item da biblioteca:** 44
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Vigia uma release enviada após merge, publicação ou deploy. Verifica pacotes publicados, comportamento de produção, plugins instalados e CI tardio ou relatos de usuários até que a janela de observação fique limpa; usar babysit para prontidão de PR antes da release.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Babysit a shipped release after merge, publication, or deployment. Verify published packages, production behavior, installed plugins, and late CI or user reports until the observation window is clean; use babysit for PR readiness before release.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Stay with a release after it ships. Verify what users receive and what production serves, then fix verified regressions within the user's authorized scope. A successful merge or publish command is the start of this work.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/childhood/`. Para usar, invoque a skill pelo nome (`/childhood`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
