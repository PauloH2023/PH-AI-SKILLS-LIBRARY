# find-docs (cópia de terceiros)

- **Origem:** https://github.com/upstash/context7/tree/11041b131ad665fd6b81445421c67a67d57a2b26/skills/find-docs (commit `11041b131ad665fd6b81445421c67a67d57a2b26`, copiado em 08/12/2026)
- **Item da biblioteca:** 45
- **Licença:** MIT — Copyright (c) 2021 Upstash, Inc.. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Recupera documentação atualizada, referências de API e exemplos de código para qualquer tecnologia de desenvolvimento. Usar sempre que o usuário pergunta sobre uma biblioteca, framework, SDK, ferramenta CLI ou serviço de nuvem específico — mesmo para os bem conhecidos como React, Next.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Retrieves up-to-date documentation, API references, and code examples for any developer technology. Use this skill whenever the user asks about a specific library, framework, SDK, CLI tool, or cloud service — even for well-known ones like React, Next.js, Prisma, Express, Tailwind, Django, or Spring Boot. Your training data may not reflect recent API changes or version updates. Always use for: API syntax questions, configuration options, version migration issues, "how do I" questions mentioning a library name, debugging that involves library-specific behavior, setup instructions, and CLI tool usage. Use even when you think you know the answer — do not rely on training data for API details, signatures, or configuration options as they are frequently outdated. Always verify against current do

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Retrieve current documentation and code examples for any library using the Context7 CLI.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/find-docs/`. Para usar, invoque a skill pelo nome (`/find-docs`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
