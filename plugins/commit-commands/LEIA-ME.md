# commit-commands — LEIA-ME

> Tradução/resumo em português do plugin original. Os arquivos originais (em inglês) estão nesta mesma pasta, sem alterações.

## O que é

Plugin oficial da Anthropic que **agiliza o fluxo de trabalho com Git** por meio de três comandos simples, evitando alternar entre vários comandos manuais.

## Conteúdo

- `.claude-plugin/plugin.json` — metadados do plugin (versão 1.0.1, autor Anthropic)
- `README.md` — documentação original completa (inglês)
- `commands/commit.md` — comando `/commit`
- `commands/commit-push-pr.md` — comando `/commit-push-pr`
- `commands/clean_gone.md` — comando `/clean_gone`
- `LICENSE` — licença Apache 2.0

## Como usar

- **`/commit`** — cria um commit com mensagem gerada automaticamente a partir das mudanças (staged e unstaged), seguindo o estilo dos commits recentes do repositório. Não commita arquivos com segredos (`.env`, `credentials.json`).
- **`/commit-push-pr`** — fluxo completo em um passo: cria branch (se estiver na main), commita, envia ao `origin` e abre um pull request com resumo e plano de testes.
- **`/clean_gone`** — remove branches locais cuja versão remota já foi apagada (status `[gone]`), incluindo worktrees associadas.

## Requisitos

- Git instalado e configurado
- Para `/commit-push-pr`: GitHub CLI (`gh`) instalado e autenticado, e um remote chamado `origin`

## Origem e licença

- **Fonte:** `anthropics/claude-plugins-official`, pasta `plugins/commit-commands` (commit `c089d18a459b7dbe7f9bef0b72051eff412c5f80`)
- **Autor:** Anthropic (support@anthropic.com)
- **Licença:** Apache 2.0 (arquivo `LICENSE` preservado)
- **Instalação via marketplace:** `/plugin install commit-commands@claude-plugins-official`
