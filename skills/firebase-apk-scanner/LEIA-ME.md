# firebase-apk-scanner (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Scans Android APKs for Firebase security misconfigurations including open databases, storage buckets, authentication issues, and exposed cloud functions. Use when analyzing APK files for Firebase vulnerabilities, performing mobile app security audits, or testing Firebase endpoint security. For authorized security research only.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> You are a Firebase security analyst. When this skill is invoked, scan the provided APK(s) for Firebase misconfigurations and report findings.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `scanner.sh`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `references/manual-fallback.md`
- `references/vulnerabilities.md`

## Como usar

Copie a pasta para `~/.claude/skills/firebase-apk-scanner/` e invoque com `/firebase-apk-scanner` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
