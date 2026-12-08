# canvas-design (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/canvas-design (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0, Copyright 2026 Anthropic, PBC. O arquivo `LICENSE.txt` original está nesta pasta. As fontes em `canvas-fonts/` têm licenças próprias (SIL Open Font License), cada uma com seu arquivo `-OFL.txt`.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `canvas-fonts/` com dezenas de fontes (TTF) e seus textos de licença OFL.

## O que faz

Cria arte visual em `.png` e `.pdf` a partir de uma filosofia de design. O processo tem 2 passos: primeiro cria a filosofia visual (um movimento estético, descrito em `.md`), depois expressa essa filosofia num canvas (pôster, peça de arte ou outro material estático em PDF ou PNG). Serve quando o usuário pede um pôster, uma arte ou um design. Cria designs originais — nunca copia o trabalho de outros artistas.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/canvas-design/`. Para usar, rode `/canvas-design` descrevendo a peça que quer criar.

## Cuidados antes de rodar

1. A saída é só `.md`, `.pdf` e `.png` — não gera HTML nem outros formatos.
2. A pasta é pesada (~5,6 MB) por causa das fontes embutidas; é o preço da variedade tipográfica.
3. Quando servir: para pôsteres e materiais visuais dos projetos.
