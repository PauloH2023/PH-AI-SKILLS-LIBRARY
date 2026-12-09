# pict-test-designer (cópia de terceiros)

- **Origem:** https://github.com/omkamal/pypict-claude-skill (commit `fbda212bca79dfa7611be12527b102c89cc8faeb`, copiado em 08/12/2026)
- **Item da biblioteca:** 58
- **Licença:** MIT — Copyright (c) 2025 pypict-claude-skill contributors. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Skill de desenho de casos de teste com PICT (Pairwise Independent Combinatorial Testing): analisa requisitos ou código, gera o modelo PICT com parâmetros, valores e restrições, executa o modelo e formata os casos de teste com os resultados esperados.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Design comprehensive test cases using PICT (Pairwise Independent Combinatorial Testing) for any piece of requirements or code. Analyzes inputs, generates PICT models with parameters, values, and constraints for valid scenarios using pairwise testing. Outputs the PICT model, markdown table of test cases, and expected results.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> This skill enables systematic test case design using PICT (Pairwise Independent Combinatorial Testing). Given requirements or code, it analyzes the system to identify test parameters, generates a PICT model with appropriate constraints, executes the model to generate pairwise test cases, and formats the results with expected outputs.

## Observações

O nome interno da skill no SKILL.md é `pict-test-designer`. A pasta inclui `scripts/pict_helper.py` (executa o modelo PICT), `references/` (sintaxe do PICT e exemplos) e `examples/` (especificações e planos de teste de exemplo, como o do caixa eletrônico). Requer o PICT instalado para gerar os casos.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `examples/README.md`
- `examples/atm-specification.md`
- `examples/atm-test-plan.md`
- `examples/gearbox-specification.md`
- `examples/gearbox-test-plan.md`
- `references/examples.md`
- `references/pict_syntax.md`
- `scripts/README.md`
- `scripts/pict_helper.py`

## Como usar

Copie a pasta para `~/.claude/skills/pypict-claude-skill/` e invoque com `/pict-test-designer` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
