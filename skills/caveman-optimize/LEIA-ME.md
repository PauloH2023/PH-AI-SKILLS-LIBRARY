# caveman-optimize (cópia de terceiros)

- **Origem:** https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-optimize (commit `c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97`, copiado em 08/12/2026)
- **Item da biblioteca:** 47
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md

## O que faz

Transforma uma observação de otimização Caveman em um candidato escolhido pelo operador, com uma avaliação de baseline pareada. Usar quando pedirem para inspecionar ou avaliar um relatório de otimização Caveman. Precisa de aprovação explícita.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Turn a Caveman optimization observation into an operator-chosen candidate with a paired baseline evaluation. Use when asked to inspect or evaluate a Caveman optimization report. Needs explicit approval.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Use Caveman's report-only observations as diagnostic input. They describe recorded aggregate shapes; they are not Cave Plan moves, savings estimates, implementation recipes, experiment eligibility, or proof that a code change is safe. Keep the workflow operator-chosen and evidence-first.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/caveman-optimize/`. Para usar, invoque a skill pelo nome (`/caveman-optimize`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
