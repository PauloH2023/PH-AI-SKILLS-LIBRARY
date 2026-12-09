# planning-with-files-zht (cópia de terceiros)

- **Origem:** https://github.com/OthmanAdi/planning-with-files/tree/98892be34823a1c7c83d8cd0e85cea062a6bcbed/skills/i18n/planning-with-files-zht (commit `98892be34823a1c7c83d8cd0e85cea062a6bcbed`, copiado em 08/12/2026)
- **Item da biblioteca:** 43
- **Licença:** MIT — Copyright (c) 2026 Ahmad Adi. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, scripts/check-complete.sh, scripts/init-session.sh, scripts/resolve-plan-dir.sh, scripts/session-catchup.py, templates/findings.md, templates/progress.md, templates/task_plan.md

## O que faz

Versão em chinês tradicional da skill planning-with-files: planejamento persistente baseado em arquivos para trabalho multi-passo de agentes de IA. Mantém task_plan.md, findings.md e progress.md no disco; hooks de ciclo de vida injetam contexto de planejamento do projeto selecionado. A recuperação automática lê apenas os arquivos de planejamento do projeto.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> 用於多步驟 AI 代理工作的持久化檔案規劃。將 task_plan.md、findings.md 與 progress.md 保存在磁碟上，生命週期鉤子會注入選定的專案規劃內容。自動恢復只讀取專案規劃檔案；只有明確執行 session-catchup.py --metadata 才會檢查本機同一專案的代理工作階段中繼資料，--replay 則會輸出有界且以 nonce 框定的摘錄。選用的閘門模式只會在主機支援時要求繼續，而且絕不執行 Markdown 中宣告的命令。此技能沒有網路上傳路徑。適用於研究或需要超過 5 次工具呼叫的工作。觸發詞：任務規劃、專案計畫、制定計畫、分解任務、多步驟規劃、進度追蹤、檔案規劃、幫我規劃、拆解專案

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> 像 Manus 一樣工作：用持久化的 Markdown 檔案作為你的「磁碟工作記憶」。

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

Copie a pasta para `~/.claude/skills/planning-with-files-zht/`. Para usar, invoque a skill pelo nome (`/planning-with-files-zht`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
