# humanizer (cópia de terceiros)

- **Origem:** https://github.com/blader/humanizer (commit `a32f24407364c74c812b43c15926d638bee1e072`, copiado em 08/12/2026)
- **Item da biblioteca:** 61
- **Licença:** MIT — Copyright (c) 2025 Siqi Chen. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Reescreve texto com 'cara de IA' para soar como foi escrito por uma pessoa, sem mudar o que o texto diz: remove contrastes do tipo 'não-X-mas-Y', fechos de uma linha, tríades forçadas, excesso de travessões, exageros e outros sinais típicos de texto gerado por modelo.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Rewrite AI-sounding text so it reads like the writer without changing what it says. Use when editing or reviewing prose for AI tells: not-X-but-Y contrasts, one-line closers, staged openers, forced triads, dashes everywhere, inflated claims, sales language, stock AI words, bold labels, or filler.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Rewrite AI-sounding text so it reads like the writer, not a chatbot. Keep what it says.

## Observações

O SKILL.md traz 19 padrões numerados de escrita típica de IA, do mais forte ao mais fraco, e um fluxo em 4 passos (marcar os sinais, reescrever, conferir, versão final). A pasta inclui `agents/openai.yaml` e `scripts/validate-package.py` do pacote original.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `scripts/validate-package.py`

## Como usar

Copie a pasta para `~/.claude/skills/humanizer/` e invoque com `/humanizer` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
