# ponytail-review (cópia de terceiros)

- **Origem:** https://github.com/DietrichGebert/ponytail/tree/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/skills/ponytail-review (commit `ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10`, copiado em 08/12/2026)
- **Item da biblioteca:** 42
- **Licença:** MIT — Copyright (c) 2026 DietrichGebert. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Revisão de qualidade de uma mudança: a lógica está certa, é segura, aguenta carga real, o código arriscado está testado, é rápida o suficiente e cada linha é necessária. Lê o código conectado, não só o diff. Cada achado explicado em inglês simples. Usar para revisar uma mudança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Quality review of a change: is the logic right, is it safe, does it hold under real load, is risky code tested, is it fast enough, and is every line needed. Reads the connected code, not only the diff. Each finding is explained in plain English. Use for "review this", "code review", "review the last commit", "review my PR", "is this over-engineered", /ponytail-review.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Review a change like the senior developer who will be paged when it breaks. Order of importance: correct, safe, holds under load, tested, fast, lean. Lean still matters: every extra line must be read, tested and fixed later. This is a report the user asked for, so give it in full.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/ponytail-review/`. Para usar, invoque a skill pelo nome (`/ponytail-review`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
