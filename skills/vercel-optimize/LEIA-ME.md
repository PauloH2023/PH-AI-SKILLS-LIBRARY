# vercel-optimize (cópia de terceiros)

- **Origem:** https://github.com/vercel-labs/agent-skills/tree/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/vercel-optimize (commit `5a37a6329fbad3666c3207392a6a7c0110e92efb`, copiado em 08/12/2026)
- **Item da biblioteca:** 48
- **Licença:** MIT, conforme declarado na seção "License" do README.md do repositório de origem (não há arquivo LICENSE no repositório; ver `LICENCA-ORIGEM.md` nesta pasta).
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENCA-ORIGEM.md, SKILL.md, references/candidates.md, references/data-collection.md, references/doctrine.md, references/observability-plus.md, references/recommendations.md, references/scanner-patterns.md, references/scoring.md, references/verification.md, references/voice.md

## O que faz

Usar para otimização de custo e desempenho na Vercel em projetos implantados, especialmente Next.js, SvelteKit, Nuxt e apps Astro limitados. Coleta métricas, uso, config de projeto e resultados de scan de código primeiro; investiga apenas candidatos respaldados por métricas.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use for Vercel cost and performance optimization on deployed projects, especially Next.js, SvelteKit, Nuxt, and limited Astro apps. Collect Vercel metrics, usage, project config, and code scan results first; investigate only metric-backed candidates; produce ranked recommendations grounded in verified files and version-aware Vercel/framework docs. Trigger for Vercel bill reduction, slow or expensive routes, caching opportunities, Function Invocations, Build Minutes, Fast Data Transfer, Core Web Vitals, Bot Management, Fluid compute, or cost breakdown requests.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Run an observability-first Vercel optimization audit. Do not inspect source files until `signals.json` exists and a deterministic gate points to a route, file, or project setting.

## Conteúdo desta pasta

- `LICENCA-ORIGEM.md`
- `SKILL.md`
- `references/candidates.md`
- `references/data-collection.md`
- `references/doctrine.md`
- `references/observability-plus.md`
- `references/recommendations.md`
- `references/scanner-patterns.md`
- `references/scoring.md`
- `references/verification.md`
- `references/voice.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/vercel-optimize/`. Para usar, invoque a skill pelo nome (`/vercel-optimize`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
