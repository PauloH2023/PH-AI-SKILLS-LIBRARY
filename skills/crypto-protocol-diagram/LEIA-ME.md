# crypto-protocol-diagram (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Extracts protocol message flow from source code, RFCs, academic papers, pseudocode, informal prose, ProVerif (.pv), or Tamarin (.spthy) models and generates Mermaid sequenceDiagrams with cryptographic annotations. Use when diagramming a crypto protocol, visualizing a handshake or key exchange flow, extracting message flow from a spec or RFC, diagramming a ProVerif or Tamarin model, or drawing sequence diagrams for TLS, Noise, Signal, X3DH, Double Ratchet, FROST, DH, or ECDH protocols.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Produces a Mermaid `sequenceDiagram` (written to file) and an ASCII sequence diagram (printed inline) from either:

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `examples/simple-handshake/expected-output.md`
- `examples/simple-handshake/protocol.py`
- `examples/simple-proverif/expected-output.md`
- `examples/simple-proverif/model.pv`
- `references/ascii-sequence-diagram.md`
- `references/mermaid-sequence-syntax.md`
- `references/protocol-patterns.md`
- `references/spec-parsing-patterns.md`

## Como usar

Copie a pasta para `~/.claude/skills/crypto-protocol-diagram/` e invoque com `/crypto-protocol-diagram` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
