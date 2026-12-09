# planning-with-files-ar (cópia de terceiros)

- **Origem:** https://github.com/OthmanAdi/planning-with-files/tree/98892be34823a1c7c83d8cd0e85cea062a6bcbed/skills/i18n/planning-with-files-ar (commit `98892be34823a1c7c83d8cd0e85cea062a6bcbed`, copiado em 08/12/2026)
- **Item da biblioteca:** 43
- **Licença:** MIT — Copyright (c) 2026 Ahmad Adi. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, SKILL.md, scripts/check-complete.sh, scripts/init-session.sh, scripts/resolve-plan-dir.sh, scripts/session-catchup.py, templates/findings.md, templates/progress.md, templates/task_plan.md

## O que faz

Versão em árabe da skill planning-with-files: planejamento persistente baseado em arquivos para trabalho multi-passo de agentes de IA. Mantém task_plan.md, findings.md e progress.md no disco; hooks de ciclo de vida injetam contexto de planejamento do projeto selecionado. A recuperação automática lê apenas os arquivos de planejamento do projeto.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> تخطيط مستمر قائم على الملفات لعمل وكلاء الذكاء الاصطناعي متعدد الخطوات. يحتفظ بملفات task_plan.md و findings.md و progress.md على القرص، وتحقن خطافات دورة الحياة سياق التخطيط المحدد للمشروع. تقرأ الاستعادة التلقائية ملفات تخطيط المشروع فقط. يمكن للأمر الصريح session-catchup.py --metadata فحص بيانات وصفية لجلسات الوكيل المحلية التابعة للمشروع نفسه، بينما قد يصدر --replay مقتطفات محدودة مؤطرة بقيمة nonce. يمكن للوضع المحكوم الاختياري طلب المتابعة فقط عندما يدعمه المضيف، ولا ينفذ أبدًا أوامر معلنة في Markdown. لا تتضمن المهارة مسارًا لرفع البيانات عبر الشبكة. تُستخدم للبحث أو العمل الذي يحتاج إلى 5 استدعاءات أدوات أو أكثر.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> العمل بنمط Manus: استخدام ملفات Markdown المستمرة كـ «ذاكرة عمل على القرص».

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

Copie a pasta para `~/.claude/skills/planning-with-files-ar/`. Para usar, invoque a skill pelo nome (`/planning-with-files-ar`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
