# frontend-design — LEIA-ME

> Tradução/resumo em português do plugin original. Os arquivos originais (em inglês) estão nesta mesma pasta, sem alterações.

## O que é

Plugin oficial da Anthropic com uma **skill de design de frontend**: gera interfaces distintas, de qualidade de produção, evitando a estética genérica típica de IA. O Claude usa a skill automaticamente no trabalho de frontend, escolhendo uma direção estética clara e implementando código de produção com tipografia e paletas de cores marcantes, animações de impacto e detalhes visuais.

## Conteúdo

- `.claude-plugin/plugin.json` — metadados do plugin (versão 1.1.1, autores Anthropic)
- `README.md` — documentação original (inglês)
- `skills/frontend-design/SKILL.md` — skill original, sem alterações
- `skills/frontend-design/LICENSE.txt` — licença Apache 2.0 da skill
- `LICENSE` — licença Apache 2.0 do plugin

## Como usar

Peça em linguagem natural, por exemplo:

- "Create a dashboard for a music streaming app"
- "Build a landing page for an AI security startup"
- "Design a settings panel with dark mode"

O README original indica ainda o "Frontend Aesthetics Cookbook" (anthropics/claude-cookbooks) como referência de prompting para design frontend.

## Origem e licença

- **Fonte:** `anthropics/claude-plugins-official`, pasta `plugins/frontend-design` (commit `c089d18a459b7dbe7f9bef0b72051eff412c5f80`)
- **Autores:** Prithvi Rajasekaran (prithvi@anthropic.com) e Alexander Bricken (alexander@anthropic.com), Anthropic
- **Licença:** Apache 2.0 (arquivos `LICENSE` e `skills/frontend-design/LICENSE.txt` preservados)
- **Instalação via marketplace:** `/plugin install frontend-design@claude-plugins-official`
