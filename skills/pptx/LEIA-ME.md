# pptx (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/pptx (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0. O arquivo `LICENSE.txt` original está nesta pasta. Atenção: neste arquivo a linha de copyright está com o texto-modelo da licença (`Copyright [yyyy] [name of copyright owner]`), sem o nome da Anthropic — o README do repositório de origem afirma que esta skill é open source (Apache 2.0).
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `scripts/` (criação com pptxgenjs, adição de slides, aplicação de tema, limpeza, extração de texto, miniaturas, validação com esquemas Office Open XML).

## O que faz

É a skill de PowerPoint que alimenta os recursos de documento do Claude. Cria apresentações e pitch decks, lê e extrai texto de `.pptx`/`.potx`, edita slides, modelos e layouts, trabalha com notas do apresentador e comentários, mescla ou divide arquivos. Inclui orientações de design (paletas, tipografia, espaçamento, erros comuns) e um QA obrigatório em 3 etapas: conteúdo, arquivo e visual.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/pptx/`. Para usar, rode `/pptx` mencionando o deck, os slides ou a apresentação desejada.

## Cuidados antes de rodar

1. O QA visual é obrigatório: gere imagens dos slides e confira antes de entregar.
2. Ao editar um deck existente, trabalhe sobre cópia.
3. Quando servir: para apresentações de projetos e portfólio.
