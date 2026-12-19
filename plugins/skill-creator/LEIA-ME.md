# skill-creator — LEIA-ME

> Tradução/resumo em português do plugin original. Os arquivos originais (em inglês) estão nesta mesma pasta, sem alterações.

## O que é

Plugin oficial da Anthropic com uma **skill para criar novas skills, melhorar skills existentes e medir o desempenho delas**. O fluxo é: capturar a intenção → escrever um rascunho da skill → criar prompts de teste → rodar avaliações (evals) → reescrever com base no feedback → repetir até ficar bom, podendo otimizar a descrição da skill para melhorar a precisão do acionamento.

## Conteúdo

- `.claude-plugin/plugin.json` — metadados do plugin (autor Anthropic)
- `README.md` — documentação original (inglês)
- `skills/skill-creator/SKILL.md` — skill original, sem alterações
- `skills/skill-creator/agents/` — agentes avaliadores (`analyzer`, `comparator`, `grader`)
- `skills/skill-creator/scripts/` — scripts Python de avaliação e benchmark (`run_eval.py`, `aggregate_benchmark.py`, `generate_report.py`, `improve_description.py`, `package_skill.py`, `quick_validate.py`, `run_loop.py`, `utils.py`)
- `skills/skill-creator/references/schemas.md` — esquemas de referência
- `skills/skill-creator/eval-viewer/` — visualizador de resultados de eval (`generate_review.py`, `viewer.html`)
- `skills/skill-creator/assets/eval_review.html` — asset do visualizador
- `skills/skill-creator/LICENSE.txt` — licença Apache 2.0 da skill
- `LICENSE` — licença Apache 2.0 do plugin

## Como usar

Use quando quiser criar uma skill do zero, editar/otimizar uma skill existente, rodar evals para testá-la ou comparar o desempenho com análise de variância. A skill orienta a conversa (inclusive adaptando o vocabulário ao nível de familiaridade do usuário com termos técnicos) e pode rodar as avaliações em segundo plano enquanto explica as métricas.

## Origem e licença

- **Fonte:** `anthropics/claude-plugins-official`, pasta `plugins/skill-creator` (commit `c089d18a459b7dbe7f9bef0b72051eff412c5f80`)
- **Autor:** Anthropic (support@anthropic.com)
- **Licença:** Apache 2.0 (arquivos `LICENSE` e `skills/skill-creator/LICENSE.txt` preservados)
- **Instalação via marketplace:** `/plugin install skill-creator@claude-plugins-official`
