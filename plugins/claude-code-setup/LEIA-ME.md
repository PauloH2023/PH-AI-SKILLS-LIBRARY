# claude-code-setup — LEIA-ME

> Tradução/resumo em português do plugin original. Os arquivos originais (em inglês) estão nesta mesma pasta, sem alterações.

## O que é

Plugin oficial da Anthropic que **analisa um codebase e recomenda automações sob medida para o Claude Code**. A skill é somente leitura: analisa, mas não modifica arquivos.

## Conteúdo

- `.claude-plugin/plugin.json` — metadados do plugin (versão 1.0.1, autora Isabella He, Anthropic)
- `README.md` — documentação original (inglês)
- `automation-recommender-example.png` — imagem de exemplo da recomendação
- `skills/claude-automation-recommender/SKILL.md` — skill original, sem alterações
- `skills/claude-automation-recommender/references/` — referências sobre hooks, servidores MCP, plugins, skills e modelos de subagentes
- `LICENSE` — licença Apache 2.0

## Como usar

Peça em linguagem natural, por exemplo:

- "recommend automations for this project"
- "help me set up Claude Code"
- "what hooks should I use?"

O plugin recomenda as 1–2 melhores automações de cada categoria:

- **Servidores MCP** — integrações externas (ex.: context7 para docs, Playwright para frontend)
- **Skills** — expertise empacotada (ex.: frontend-design)
- **Hooks** — ações automáticas (ex.: auto-format, auto-lint, bloquear arquivos sensíveis)
- **Subagentes** — revisores especializados (segurança, performance, acessibilidade)
- **Slash commands** — fluxos rápidos (ex.: `/test`, `/pr-review`, `/explain`)

## Origem e licença

- **Fonte:** `anthropics/claude-plugins-official`, pasta `plugins/claude-code-setup` (commit `c089d18a459b7dbe7f9bef0b72051eff412c5f80`)
- **Autora:** Isabella He (isabella@anthropic.com), Anthropic
- **Licença:** Apache 2.0 (arquivo `LICENSE` preservado)
- **Instalação via marketplace:** `/plugin install claude-code-setup@claude-plugins-official`
