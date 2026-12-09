# web-artifacts-builder (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0, Copyright 2026 Anthropic, PBC. O arquivo `LICENSE.txt` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `scripts/init-artifact.sh` (inicializa o projeto frontend), `scripts/bundle-artifact.sh` (empacota tudo num único HTML) e `scripts/shadcn-components.tar.gz` (componentes shadcn/ui).

## O que faz

Cria artefatos HTML elaborados para o claude.ai, com várias partes, usando tecnologias frontend modernas (React, Tailwind CSS, shadcn/ui). É para artefatos complexos que precisam de gerenciamento de estado, roteamento ou componentes shadcn/ui — não para HTML simples de um arquivo só. O fluxo é: inicializar o projeto com `init-artifact.sh`, desenvolver editando o código gerado e empacotar tudo num único arquivo HTML com `bundle-artifact.sh`.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/web-artifacts-builder/`. Para usar, rode `/web-artifacts-builder` descrevendo o artefato complexo desejado.

## Cuidados antes de rodar

1. Precisa de Node.js e das dependências do projeto gerado para empacotar.
2. Não use para artefatos simples de um arquivo só — há jeitos mais diretos.
3. Teste/visualize o artefato antes de compartilhar.
4. Quando servir: para dashboards e ferramentas interativas em HTML.
