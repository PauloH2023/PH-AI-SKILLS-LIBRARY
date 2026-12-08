# mcp-builder (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/mcp-builder (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0, Copyright 2026 Anthropic, PBC. O arquivo `LICENSE.txt` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `reference/` (guias de boas práticas de MCP e de implementação em Node e Python); `scripts/` (`connections.py`, `evaluation.py`, `requirements.txt`, exemplo de avaliação em XML).

## O que faz

Guia a criação de servidores MCP (Model Context Protocol) de alta qualidade, para o LLM interagir com serviços externos por meio de ferramentas bem projetadas. Funciona em Python (FastMCP) ou Node/TypeScript (MCP SDK). O fluxo tem 4 fases:

1. **Pesquisa e planejamento** — estudar a API/serviço e desenhar as ferramentas.
2. **Implementação** — escrever o servidor seguindo as referências de cada linguagem.
3. **Revisão e teste** — revisar e testar o servidor.
4. **Avaliação** — criar avaliações que medem se o servidor permite ao LLM concluir tarefas reais.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/mcp-builder/`. Para usar, rode `/mcp-builder` e descreva o serviço/API que o servidor deve expor.

## Cuidados antes de rodar

1. O servidor MCP dá ao LLM acesso real a um serviço externo — revise as ferramentas e as credenciais antes de conectar.
2. A qualidade do servidor é medida por tarefas reais concluídas, não por quantidade de ferramentas: prefira poucas ferramentas bem desenhadas.
3. Quando servir: para integrar APIs aos projetos (LYRA, Project-Nexus) sem escrever o servidor do zero.
