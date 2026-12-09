# skill-builder (cópia de terceiros)

- **Origem:** https://github.com/yusufkaraaslan/Skill_Seekers (commit `7c9da8f5baeb99c1e99f73641eb5ff51ed4b6d23`, copiado em 08/12/2026)
- **Item da biblioteca:** 56
- **Licença:** MIT — Copyright (c) 2025 Yusuf Karaaslan. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

O Skill Seekers transforma documentação, repositórios GitHub, PDFs, vídeos e outros materiais em skills prontas para agentes de IA, com um servidor MCP de 40 ferramentas e um CLI em Python.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Automatically detect source types and build AI skills using Skill Seekers. Use when the user wants to create skills from documentation, repos, PDFs, videos, or other knowledge sources.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> This skill uses the Skill Seekers MCP server, which provides 40 tools for converting knowledge sources into AI-ready skills. If the MCP tools are not available, use the CLI fallback at the bottom of this file instead — do not stop.

## Observações

O repositório traz duas variantes desta skill: a de `skills/skill-seekers/` (mais curta) e a do plugin de distribuição (esta cópia, mais completa, com fallback por CLI caso o servidor MCP não esteja conectado). A skill depende do Skill Seekers: instale com `pip install "skill-seekers[mcp]"` e conecte o servidor MCP `skill-seekers` (o plugin faz isso sozinho). Também exporta skills para bancos vetoriais (Weaviate, Chroma, FAISS, Qdrant).

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como usar

Copie a pasta para `~/.claude/skills/skill-builder/` e invoque com `/skill-builder` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
