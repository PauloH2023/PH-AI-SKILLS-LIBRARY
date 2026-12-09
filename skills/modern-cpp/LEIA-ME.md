# modern-cpp (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Guides C++ code toward modern idioms (C++20/23/26). Use when writing new C++ code, modernizing legacy patterns, or working on security-critical C++. Replaces raw pointers with smart pointers, SFINAE with concepts, printf with std::print, error codes with std::expected.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Guide for writing modern C++ using C++20, C++23, and C++26 idioms. Focuses on patterns that eliminate vulnerability classes and reduce boilerplate, with a security emphasis from Trail of Bits.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/anti-patterns.md`
- `references/compiler-hardening.md`
- `references/cpp20-features.md`
- `references/cpp23-features.md`
- `references/cpp26-features.md`
- `references/safe-idioms.md`

## Como usar

Copie a pasta para `~/.claude/skills/modern-cpp/` e invoque com `/modern-cpp` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
