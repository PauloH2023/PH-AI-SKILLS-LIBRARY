# algorithmic-art (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/algorithmic-art (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0, Copyright 2026 Anthropic, PBC. O arquivo `LICENSE.txt` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `templates/` (`generator_template.js` e `viewer.html` para o visualizador interativo).

## O que faz

Cria arte algorítmica com p5.js, usando aleatoriedade com seed e exploração interativa de parâmetros — campos de fluxo (flow fields), sistemas de partículas, arte generativa. O processo tem 2 passos: primeiro cria a filosofia algorítmica (um movimento estético computacional, em `.md`), depois expressa em código p5.js (`.html` + `.js`), com visualizador interativo para variar parâmetros. Cria arte original — nunca copia o trabalho de outros artistas.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/algorithmic-art/`. Para usar, rode `/algorithmic-art` descrevendo a arte generativa desejada.

## Cuidados antes de rodar

1. Leia o template (`templates/generator_template.js`) antes de gerar o código — a skill exige isso.
2. O resultado precisa de um navegador para visualizar o `.html` gerado.
3. Quando servir: para arte generativa e experimentos visuais com código.
