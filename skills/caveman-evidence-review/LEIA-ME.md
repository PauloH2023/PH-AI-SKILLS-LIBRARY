# caveman-evidence-review (cópia de terceiros)

- **Origem:** https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-evidence-review (commit `c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97`, copiado em 08/12/2026)
- **Item da biblioteca:** 47
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Revisão somente leitura de evidências do Caveman Cloud: custo, Cave Score, fluxos, traces, latência, erros, roteamento e economia. Usar quando perguntarem o que o Caveman encontrou ou para onde vai o gasto com LLM.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Read-only review of Caveman Cloud evidence: cost, Cave Score, workflows, traces, latency, errors, routing, savings. Use when asked what Caveman found or where LLM spend goes.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Act as a read-only operator. Build conclusions from current Caveman data, not from repository guesses. Never start, approve, cancel, or roll back an experiment from this skill.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/caveman-evidence-review/`. Para usar, invoque a skill pelo nome (`/caveman-evidence-review`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
