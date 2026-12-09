# github — LEIA-ME

> Tradução/resumo em português do plugin original. Os arquivos originais (em inglês) estão nesta mesma pasta, sem alterações.

## O que é

Plugin de integração com o **GitHub** listado no marketplace oficial da Anthropic. Diferente dos plugins internos, este é um **wrapper fino**: não traz skills, comandos nem agentes próprios — apenas conecta o Claude Code ao servidor MCP oficial do GitHub, permitindo criar issues, gerenciar pull requests, revisar código, buscar repositórios e interagir com a API do GitHub diretamente do Claude Code.

## Conteúdo

- `.claude-plugin/plugin.json` — metadados do plugin (autor: GitHub)
- `.mcp.json` — configuração do servidor MCP: endpoint `https://api.githubcopilot.com/mcp/` (HTTP), autenticado com `GITHUB_PERSONAL_ACCESS_TOKEN`
- `LICENSE` — licença Apache 2.0 da raiz do repositório de origem (esta pasta não traz arquivo de licença próprio; a licença da raiz do repositório cobre o conteúdo)

## Como usar

Configure a variável de ambiente `GITHUB_PERSONAL_ACCESS_TOKEN` com um token pessoal do GitHub e instale o plugin no Claude Code:

```bash
/plugin install github@claude-plugins-official
```

## Origem e licença

- **Fonte:** `anthropics/claude-plugins-official`, pasta `external_plugins/github` (commit `c089d18a459b7dbe7f9bef0b72051eff412c5f80`)
- **Autor:** GitHub
- **Licença:** Apache 2.0 (licença da raiz do repositório de origem, copiada para esta pasta; não há arquivo de licença próprio no plugin)
