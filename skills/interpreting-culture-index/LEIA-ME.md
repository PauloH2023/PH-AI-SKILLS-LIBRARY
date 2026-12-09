# interpreting-culture-index (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Interprets Culture Index (CI) surveys, behavioral profiles, and personality assessment data. Supports individual profile interpretation, team composition analysis (gas/brake/glue), burnout detection, profile comparison, hiring profiles, manager coaching, interview transcript analysis for trait prediction, candidate debrief, onboarding planning, and conflict mediation. Accepts extracted JSON or PDF input via OpenCV extraction script. Use when the user shares a Culture Index PDF or JSON profile, asks what someone's CI traits mean, compares Culture Index profiles across a team or against a hiring profile, or asks about burnout risk from Survey-versus-Job gaps.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `references/anti-patterns.md`
- `references/archetype-administrator.md`
- `references/archetype-coordinator.md`
- `references/archetype-craftsman.md`
- `references/archetype-daredevil.md`
- `references/archetype-debater.md`
- `references/archetype-facilitator.md`
- `references/archetype-influencer.md`
- `references/archetype-operator.md`
- `references/archetype-persuader.md`
- `references/archetype-philosopher.md`
- `references/archetype-rainmaker.md`
- `references/archetype-scholar.md`
- `references/archetype-socializer.md`
- `references/archetype-specialist.md`
- `references/archetype-technical-expert.md`
- `references/archetype-traditionalist.md`
- `references/archetype-trailblazer.md`
- `references/conversation-starters.md`
- `references/interview-trait-signals.md`
- `references/motivators.md`
- `references/patterns-archetypes.md`
- `references/primary-traits.md`
- `references/secondary-traits.md`
- `references/team-composition.md`
- `scripts/check_deps.py`
- `scripts/extract_pdf.py`
- `scripts/pyproject.toml`
- `scripts/uv.lock`
- `scripts/culture_index/__init__.py`
- `scripts/culture_index/constants.py`
- `scripts/culture_index/extract.py`
- `scripts/culture_index/models.py`
- `scripts/culture_index/opencv_extractor.py`
- `templates/burnout-report.md`
- `templates/comparison-report.md`
- `templates/hiring-profile.md`
- `templates/individual-report.md`
- `templates/predicted-profile.md`
- `templates/team-report.md`
- `workflows/analyze-team.md`
- `workflows/coach-manager.md`
- `workflows/compare-profiles.md`
- `workflows/define-hiring-profile.md`
- `workflows/detect-burnout.md`
- `workflows/extract-from-pdf.md`
- `workflows/interpret-individual.md`
- `workflows/interview-debrief.md`
- `workflows/mediate-conflict.md`
- `workflows/plan-onboarding.md`
- `workflows/predict-from-interview.md`

## Como usar

Copie a pasta para `~/.claude/skills/interpreting-culture-index/` e invoque com `/interpreting-culture-index` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
