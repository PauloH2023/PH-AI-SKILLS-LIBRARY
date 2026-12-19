# prove-patch (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use when a local security patch commit needs independent scoped and three-arm proof.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Use the original baseline, final patch commit, declared `repair_scope`, and unchanged reproduction package. Read the [record contract](../../references/records.md). Do not edit the patch or validate an uncommitted tree. Return failures for a new attempt. Before target commands, follow its [project guidance](../../references/records.md#project-guidance).

## Observações

O SKILL.md referencia `../../references/records.md` do plugin; o arquivo foi copiado para `plugin-files/references/records.md` nesta pasta.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `plugin-files/references/records.md`

## Como usar

Copie a pasta para `~/.claude/skills/prove-patch/` e invoque com `/prove-patch` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
