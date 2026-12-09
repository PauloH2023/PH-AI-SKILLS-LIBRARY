# context7-cli (cópia de terceiros)

- **Origem:** https://github.com/upstash/context7/tree/11041b131ad665fd6b81445421c67a67d57a2b26/skills/context7-cli (commit `11041b131ad665fd6b81445421c67a67d57a2b26`, copiado em 08/12/2026)
- **Item da biblioteca:** 45
- **Licença:** MIT — Copyright (c) 2021 Upstash, Inc.. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, references/docs.md, references/setup.md

## O que faz

Usa o CLI ctx7 para buscar documentação de bibliotecas e configurar o Context7 MCP. Ativa quando o usuário menciona 'ctx7' ou 'context7', precisa de docs atuais de qualquer biblioteca ou precisa configurar o Context7 para seu agente de codificação com IA.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use the ctx7 CLI to fetch library documentation and configure Context7 MCP. Activate when the user mentions "ctx7" or "context7", needs current docs for any library, or needs to set up Context7 for their AI coding agent.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> The Context7 CLI does two things: fetches up-to-date library documentation and sets up Context7 MCP for your editor.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/docs.md`
- `references/setup.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/context7-cli/`. Para usar, invoque a skill pelo nome (`/context7-cli`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
