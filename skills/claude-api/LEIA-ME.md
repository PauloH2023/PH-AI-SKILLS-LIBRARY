# claude-api (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/claude-api (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0, Copyright 2026 Anthropic, PBC. O arquivo `LICENSE.txt` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração (o maior do lote, ~640 linhas); referências por linguagem (`python/`, `typescript/`, `csharp/`, `go/`, `java/`, `php/`, `ruby/`, `curl/`) e `shared/` (modelos, preços, streaming, tool use, MCP, agentes, cache de prompt, contagem de tokens, migração de modelos, avaliações, telemetria e muito mais). É a maior skill do lote: 117 arquivos.

## O que faz

Referência completa para construir aplicações com a API do Claude / SDKs da Anthropic: IDs de modelos, preços, parâmetros, streaming, tool use, MCP, agentes, cache, contagem de tokens e migração de modelos. A skill detecta a linguagem do projeto e indica o arquivo de referência certo. Cobre as quatro formas de construir um agente, avaliação de prompts (evals), otimização de custo e latência, e avisa sobre deriva de API — o conhecimento do modelo pode estar desatualizado, então ela manda conferir as fontes vivas (`shared/live-sources.md`).

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/claude-api/`. Para usar, rode `/claude-api` ao trabalhar com a API do Claude ou ao tirar dúvidas sobre modelos, preços e limites.

## Cuidados antes de rodar

1. **Nunca responda de memória** sobre modelos, preços ou limites da API — a skill manda consultar as referências e as fontes vivas primeiro.
2. Os modelos e preços em cache no `SKILL.md` são de 03/11/2026 — confira a documentação atual antes de decidir.
3. Não use para outros provedores (OpenAI, Gemini, Llama, etc.) — a skill é só para Claude/Anthropic.
4. Quando servir: é a referência central para os projetos com Claude (Project-Nexus, LYRA, JARVIS).
