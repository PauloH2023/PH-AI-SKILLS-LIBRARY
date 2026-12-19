# sharp-edges (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Identifies error-prone APIs, dangerous configurations, and footgun designs that enable security mistakes. Use when reviewing API designs, configuration schemas, cryptographic library ergonomics, or evaluating whether code follows 'secure by default' and 'pit of success' principles. Triggers: footgun, misuse-resistant, secure defaults, API usability, dangerous configuration.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Evaluates whether APIs, configurations, and interfaces are resistant to developer misuse. Identifies designs where the "easy path" leads to insecurity.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `references/auth-patterns.md`
- `references/case-studies.md`
- `references/config-patterns.md`
- `references/crypto-apis.md`
- `references/lang-c.md`
- `references/lang-csharp.md`
- `references/lang-go.md`
- `references/lang-java.md`
- `references/lang-javascript.md`
- `references/lang-kotlin.md`
- `references/lang-php.md`
- `references/lang-python.md`
- `references/lang-ruby.md`
- `references/lang-rust.md`
- `references/lang-swift.md`
- `references/language-specific.md`

## Como usar

Copie a pasta para `~/.claude/skills/sharp-edges/` e invoque com `/sharp-edges` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
