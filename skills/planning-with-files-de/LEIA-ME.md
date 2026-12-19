# planning-with-files-de (cópia de terceiros)

- **Origem:** https://github.com/OthmanAdi/planning-with-files/tree/98892be34823a1c7c83d8cd0e85cea062a6bcbed/skills/i18n/planning-with-files-de (commit `98892be34823a1c7c83d8cd0e85cea062a6bcbed`, copiado em 08/12/2026)
- **Item da biblioteca:** 43
- **Licença:** MIT — Copyright (c) 2026 Ahmad Adi. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, scripts/check-complete.sh, scripts/init-session.sh, scripts/resolve-plan-dir.sh, scripts/session-catchup.py, templates/findings.md, templates/progress.md, templates/task_plan.md

## O que faz

Versão em alemão da skill planning-with-files: planejamento persistente baseado em arquivos para trabalho multi-passo de agentes de IA. Mantém task_plan.md, findings.md e progress.md no disco; hooks de ciclo de vida injetam contexto de planejamento do projeto selecionado. A recuperação automática lê apenas os arquivos de planejamento do projeto.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Persistente dateibasierte Planung für mehrstufige Arbeit mit KI-Agenten. Hält task_plan.md, findings.md und progress.md auf dem Datenträger; Lebenszyklus-Hooks speisen ausgewählten Planungskontext des Projekts ein. Die automatische Wiederherstellung liest nur die Planungsdateien des Projekts. Nur ein ausdrücklicher Aufruf von session-catchup.py --metadata darf lokale Sitzungsmetadaten desselben Projekts prüfen; --replay darf begrenzte, nonce-gerahmte Auszüge ausgeben. Der optionale Gate-Modus kann nur bei Unterstützung durch den Host eine Fortsetzung anfordern und führt niemals in Markdown angegebene Befehle aus. Der Skill hat keinen Netzwerk-Uploadpfad. Verwenden für Forschung oder Arbeit mit mehr als 5 Tool-Aufrufen.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Arbeite wie Manus: Verwende persistente Markdown-Dateien als deinen „Festplatten-Arbeitsspeicher".

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `scripts/check-complete.sh`
- `scripts/init-session.sh`
- `scripts/resolve-plan-dir.sh`
- `scripts/session-catchup.py`
- `templates/findings.md`
- `templates/progress.md`
- `templates/task_plan.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/planning-with-files-de/`. Para usar, invoque a skill pelo nome (`/planning-with-files-de`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
