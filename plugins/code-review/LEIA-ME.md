# code-review — LEIA-ME

> Tradução/resumo em português do plugin original. Os arquivos originais (em inglês) estão nesta mesma pasta, sem alterações.

## O que é

Plugin oficial da Anthropic que faz **revisão automatizada de pull requests**. Ele lança 4 agentes em paralelo para auditar as mudanças de ângulos diferentes (conformidade com os arquivos `CLAUDE.md` do repositório, busca por bugs óbvios e análise do histórico via `git blame`) e pontua cada problema de 0 a 100 por confiança, descartando tudo abaixo de 80 para reduzir falsos positivos.

## Conteúdo

- `.claude-plugin/plugin.json` — metadados do plugin (nome, descrição, versão 1.0.1, autor Anthropic)
- `README.md` — documentação original completa (inglês)
- `commands/code-review.md` — comando `/code-review`
- `LICENSE` — licença Apache 2.0

## Como usar

No Claude Code, em um branch de PR:

```bash
/code-review            # mostra a revisão no terminal
/code-review --comment  # publica a revisão como comentário no PR
```

O plugin pula automaticamente PRs fechados, em rascunho, triviais/automatizados ou já revisados.

## Requisitos

- Repositório Git com integração ao GitHub
- GitHub CLI (`gh`) instalado e autenticado
- Arquivos `CLAUDE.md` (opcionais, mas recomendados para checar conformidade com as diretrizes)

## Origem e licença

- **Fonte:** `anthropics/claude-plugins-official`, pasta `plugins/code-review` (commit `c089d18a459b7dbe7f9bef0b72051eff412c5f80`)
- **Autor:** Anthropic (o README original credita Boris Cherny, boris@anthropic.com)
- **Licença:** Apache 2.0 (arquivo `LICENSE` preservado)
- **Instalação via marketplace:** `/plugin install code-review@claude-plugins-official`
