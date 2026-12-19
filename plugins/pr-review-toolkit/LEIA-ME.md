# pr-review-toolkit — LEIA-ME

> Tradução/resumo em português do plugin original. Os arquivos originais (em inglês) estão nesta mesma pasta, sem alterações.

## O que é

Plugin oficial da Anthropic com **6 agentes especializados em revisão de pull requests**, cada um focado em um aspecto da qualidade do código. Podem ser usados individualmente ou em conjunto para uma revisão completa.

## Conteúdo

- `.claude-plugin/plugin.json` — metadados do plugin (versão 1.0.1, autor Anthropic)
- `README.md` — documentação original completa (inglês)
- `agents/code-reviewer.md` — revisão geral (conformidade com `CLAUDE.md`, estilo, bugs)
- `agents/comment-analyzer.md` — precisão e manutenção de comentários e documentação
- `agents/pr-test-analyzer.md` — qualidade e cobertura de testes
- `agents/silent-failure-hunter.md` — tratamento de erros e falhas silenciosas
- `agents/type-design-analyzer.md` — qualidade do design de tipos (4 dimensões avaliadas de 1 a 10)
- `agents/code-simplifier.md` — simplificação e refatoração preservando o comportamento
- `commands/review-pr.md` — comando `/review-pr`
- `LICENSE` — licença Apache 2.0

## Como usar

Basta pedir a revisão em linguagem natural — o Claude aciona o agente adequado. Exemplos do README original:

- "Check if the tests are thorough" → `pr-test-analyzer`
- "Review the error handling" → `silent-failure-hunter`
- "Simplify this code" → `code-simplifier`

Fluxo recomendado: escrever o código → `code-reviewer` → corrigir → `silent-failure-hunter` (se mexeu em erros) → `pr-test-analyzer` → `comment-analyzer` → `code-simplifier` para polir → criar o PR.

## Observação sobre a licença

O arquivo `LICENSE` desta pasta é a **Apache 2.0** (idêntico ao da raiz do repositório de origem). O `README.md` original traz, ao final, uma linha "License: MIT" — essa menção diverge do arquivo de licença efetivamente presente e foi preservada como está, sem alteração; vale o arquivo `LICENSE`.

## Origem e licença

- **Fonte:** `anthropics/claude-plugins-official`, pasta `plugins/pr-review-toolkit` (commit `c089d18a459b7dbe7f9bef0b72051eff412c5f80`)
- **Autora:** Daisy (daisy@anthropic.com), Anthropic
- **Licença:** Apache 2.0 (arquivo `LICENSE` preservado; ver observação acima)
- **Instalação via marketplace:** `/plugin install pr-review-toolkit@claude-plugins-official`
