# ios-simulator-skill (cópia de terceiros)

- **Origem:** https://github.com/conorluddy/ios-simulator-skill/tree/86fb9ba90a438bd2ee7ab640165bd77da396d941/ios-simulator-skill/skills/ios-simulator-skill (commit `86fb9ba90a438bd2ee7ab640165bd77da396d941`, copiado em 08/12/2026)
- **Item da biblioteca:** 51
- **Licença:** MIT — Copyright (c) 2025 Conor Luddy. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, scripts/accessibility_audit.py, scripts/app_launcher.py, scripts/app_state_capture.py, scripts/duo.py, scripts/hang_watcher.py, scripts/navigator.py, scripts/screen_mapper.py, scripts/sim_health_check.sh, scripts/simctl_boot.py, scripts/test_recorder.py

## O que faz

Compila, testa e conduz apps iOS no Simulator com 31 scripts eficientes em tokens. Usar quando pedirem para compilar ou testar um projeto Xcode, lançar um app em um simulador, tocar/digitar/deslizar na UI por rótulo de acessibilidade, tirar screenshots ou fazer diffs visuais.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Build, test, and drive iOS apps in the Simulator with 31 token-efficient scripts. Use when asked to build or test an Xcode project, launch an app on a simulator, tap/type/swipe through its UI by accessibility label, take screenshots or visual diffs, audit accessibility, read logs or diagnose hangs, or manage simulators (boot, erase, permissions, location, push, appearance). macOS only; needs Xcode, Python 3.12+ and idb.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Build, test, and automate iOS applications using accessibility-driven navigation and structured data instead of pixel coordinates.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `scripts/accessibility_audit.py`
- `scripts/app_launcher.py`
- `scripts/app_state_capture.py`
- `scripts/duo.py`
- `scripts/hang_watcher.py`
- `scripts/navigator.py`
- `scripts/screen_mapper.py`
- `scripts/sim_health_check.sh`
- `scripts/simctl_boot.py`
- `scripts/test_recorder.py`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/ios-simulator-skill/`. Para usar, invoque a skill pelo nome (`/ios-simulator-skill`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
