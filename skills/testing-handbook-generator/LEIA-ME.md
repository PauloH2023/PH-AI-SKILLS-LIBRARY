# testing-handbook-generator (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Generates Claude Code skills from the Trail of Bits Testing Handbook (appsec.guide), analyzing handbook pages and emitting SKILL.md files with the structure each skill type requires. Use when creating or refreshing a skill from handbook content, or when the user names the testing handbook or appsec.guide. Not for answering security testing questions — the generated skills cover those.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Generate and maintain Claude Code skills from the Trail of Bits Testing Handbook.

## Observações

O SKILL.md referencia `../testing-handbook`, que não existe no repositório original (referência quebrada na origem).

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agent-prompt.md`
- `discovery.md`
- `testing.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `templates/domain-skill.md`
- `templates/fuzzer-skill.md`
- `templates/technique-skill.md`
- `templates/tool-skill.md`

## Como usar

Copie a pasta para `~/.claude/skills/testing-handbook-generator/` e invoque com `/testing-handbook-generator` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
