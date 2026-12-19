# planning-with-files-zh (cópia de terceiros)

- **Origem:** https://github.com/OthmanAdi/planning-with-files/tree/98892be34823a1c7c83d8cd0e85cea062a6bcbed/skills/i18n/planning-with-files-zh (commit `98892be34823a1c7c83d8cd0e85cea062a6bcbed`, copiado em 08/12/2026)
- **Item da biblioteca:** 43
- **Licença:** MIT — Copyright (c) 2026 Ahmad Adi. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, scripts/check-complete.sh, scripts/init-session.sh, scripts/resolve-plan-dir.sh, scripts/session-catchup.py, templates/findings.md, templates/progress.md, templates/task_plan.md

## O que faz

Versão em chinês simplificado da skill planning-with-files: planejamento persistente baseado em arquivos para trabalho multi-passo de agentes de IA. Mantém task_plan.md, findings.md e progress.md no disco; hooks de ciclo de vida injetam contexto de planejamento do projeto selecionado. A recuperação automática lê apenas os arquivos de planejamento do projeto.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> 用于多步骤 AI 代理工作的持久化文件规划系统。将 task_plan.md、findings.md 和 progress.md 保存在磁盘上，生命周期钩子会注入选定的项目规划上下文。自动恢复只读取项目规划文件。只有显式运行 session-catchup.py --metadata 才会检查本机同项目的会话元数据；--replay 可输出有长度限制且由 nonce 框定的同项目摘录。可选门禁仅在宿主支持时请求继续，绝不执行 Markdown 中声明的命令。本技能没有网络上传路径。适用于研究或需要 5 次以上工具调用的工作。触发词：任务规划、项目计划、制定计划、分解任务、多步骤规划、进度跟踪、文件规划、帮我规划、拆解项目

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> 像 Manus 一样工作：用持久化的 Markdown 文件作为你的「磁盘工作记忆」。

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

Copie a pasta para `~/.claude/skills/planning-with-files-zh/`. Para usar, invoque a skill pelo nome (`/planning-with-files-zh`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
