# linear — LEIA-ME

> Tradução/resumo em português do plugin original. Os arquivos originais (em inglês) estão nesta mesma pasta, sem alterações.

## O que é

Plugin de integração com o **Linear** listado no marketplace oficial da Anthropic. Assim como o plugin do GitHub, é um **wrapper fino**: não traz skills, comandos nem agentes próprios — apenas conecta o Claude Code ao servidor MCP do Linear, permitindo criar issues, gerenciar projetos, atualizar status, buscar em workspaces e agilizar o fluxo de desenvolvimento com o Linear.

## Conteúdo

- `.claude-plugin/plugin.json` — metadados do plugin (autor: Linear)
- `.mcp.json` — configuração do servidor MCP: endpoint `https://mcp.linear.app/mcp` (HTTP)
- `LICENSE` — licença Apache 2.0 da raiz do repositório de origem (esta pasta não traz arquivo de licença próprio; a licença da raiz do repositório cobre o conteúdo)

## Como usar

Instale o plugin no Claude Code (a autenticação com a conta Linear é feita pelo fluxo do servidor MCP):

```bash
/plugin install linear@claude-plugins-official
```

## Origem e licença

- **Fonte:** `anthropics/claude-plugins-official`, pasta `external_plugins/linear` (commit `c089d18a459b7dbe7f9bef0b72051eff412c5f80`)
- **Autor:** Linear
- **Licença:** Apache 2.0 (licença da raiz do repositório de origem, copiada para esta pasta; não há arquivo de licença próprio no plugin)
