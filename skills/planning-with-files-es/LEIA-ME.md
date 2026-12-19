# planning-with-files-es (cópia de terceiros)

- **Origem:** https://github.com/OthmanAdi/planning-with-files/tree/98892be34823a1c7c83d8cd0e85cea062a6bcbed/skills/i18n/planning-with-files-es (commit `98892be34823a1c7c83d8cd0e85cea062a6bcbed`, copiado em 08/12/2026)
- **Item da biblioteca:** 43
- **Licença:** MIT — Copyright (c) 2026 Ahmad Adi. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, scripts/check-complete.sh, scripts/init-session.sh, scripts/resolve-plan-dir.sh, scripts/session-catchup.py, templates/findings.md, templates/progress.md, templates/task_plan.md

## O que faz

Versão em espanhol da skill planning-with-files: planejamento persistente baseado em arquivos para trabalho multi-passo de agentes de IA. Mantém task_plan.md, findings.md e progress.md no disco; hooks de ciclo de vida injetam contexto de planejamento do projeto selecionado. A recuperação automática lê apenas os arquivos de planejamento do projeto.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Planificación persistente basada en archivos para tareas multipaso de agentes de IA. Mantiene task_plan.md, findings.md y progress.md en disco; los hooks del ciclo de vida inyectan contexto seleccionado de planificación del proyecto. La recuperación automática solo lee los archivos de planificación del proyecto. session-catchup.py --metadata, solicitado de forma explícita, puede inspeccionar metadatos locales de sesiones del mismo proyecto; --replay puede emitir extractos limitados y enmarcados con nonce. El modo con gate opcional solo puede solicitar que el host continúe si este lo admite y nunca ejecuta comandos declarados en Markdown. El skill no tiene ninguna ruta de carga por red. Úsalo para investigación o trabajo que requiera 5 o más llamadas a herramientas.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Trabaja como Manus: usa archivos Markdown persistentes como tu «memoria de trabajo en disco».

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

Copie a pasta para `~/.claude/skills/planning-with-files-es/`. Para usar, invoque a skill pelo nome (`/planning-with-files-es`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
