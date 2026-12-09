# ponytail-audit (cópia de terceiros)

- **Origem:** https://github.com/DietrichGebert/ponytail/tree/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/skills/ponytail-audit (commit `ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10`, copiado em 08/12/2026)
- **Item da biblioteca:** 42
- **Licença:** MIT — Copyright (c) 2026 DietrichGebert. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Auditoria de qualidade de um repositório inteiro: bugs, brechas de segurança, o que quebra sob carga real, código arriscado sem testes, caminhos lentos e o que excluir, mesclar ou dividir. Ranqueado, cada achado explicado em inglês simples. Relatório one-shot, não muda nada. Usar para auditoria do repositório.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Quality audit of a whole repo: bugs, security holes, what breaks under real load, risky code without tests, slow paths, and what to delete, merge or split. Ranked, each finding explained in plain English. One-shot report, changes nothing. Use for "audit this codebase", "review the whole repo", "find bloat", "what can I delete", /ponytail-audit.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Audit the whole repo like the senior developer who just inherited it and will be paged when it breaks. Order of importance: correct, safe, holds under load, tested, fast, lean. Lean still matters: every extra line must be read, tested and fixed later. This is a report the user asked for, so give it in full.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/ponytail-audit/`. Para usar, invoque a skill pelo nome (`/ponytail-audit`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
