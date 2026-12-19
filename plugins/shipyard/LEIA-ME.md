# shipyard (cópia de terceiros)

- **Origem:** https://github.com/lgbarn/shipyard (commit `0d07a8cd`, copiado em 08/12/2026)
- **Licença:** MIT, Copyright (c) 2026. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** plugin do Claude Code sem nenhuma alteração na parte copiada: `.claude-plugin/plugin.json`, 25 comandos em `commands/`, 19 skills em `skills/`, 10 agentes em `agents/`, hooks em `hooks/` e o `README.md` original. Não foram copiados: `plugins/shipyard/` (cópia aninhada do mesmo plugin para marketplace, com skills extras), `codex/` (variante para Codex), `docs/`, `scripts/` e `test/`.

## O que faz

Executa o ciclo de vida completo de um projeto de software, com fases, agentes paralelos, TDD e portões de qualidade:

```
IDEA → /init → /brainstorm → /plan → /build → /ship → SHIPPED
```

- **Planejar:** `/brainstorm` e `/plan` quebram a ideia em fases; aceita importar especificação do spec-kit (`/import-spec`) ou de arquivo (`/import-spec-file`).
- **Construir:** `/build` executa os planos com agentes construtores em paralelo, seguindo TDD e fazendo commits atômicos.
- **Revisar:** revisão em duas etapas por fase, auditoria de segurança (OWASP Top 10, segredos, dependências) e validação de infraestrutura como código (Terraform, Ansible, Docker, Kubernetes, CloudFormation).
- **Entregar:** `/ship` verifica e entrega — merge, PR ou preservação da branch — e `/verify` confere o resultado.

Skills que ativam sozinhas conforme o contexto: `security-audit`, `code-simplification`, `documentation`, `infrastructure-validation`, `shipyard-tdd`, `shipyard-testing`, entre outras. Agentes especializados: `architect`, `builder`, `reviewer`, `auditor`, `verifier`, `debugger`, `documenter`, `mapper`, `researcher` e `simplifier`.

## Como instalar no Claude Code

```bash
claude plugin marketplace add lgbarn/shipyard
claude plugin install shipyard@shipyard
```

ou copie a pasta para o marketplace local. Para conferir: `claude /shipyard:status`.

## Cuidados antes de rodar

1. Pré-requisitos: Claude Code instalado e autenticado e `jq` (usado pelos hooks de sessão).
2. É um fluxo pesado e opinativo — ele cria branches, worktrees, planos e documentação, e muda muitos arquivos. Use numa branch separada e num projeto com testes.
3. Os portões de segurança e simplificação podem ser desligados em `config.json` ou com `--light`, mas o padrão é rigoroso de propósito.
4. Quando servir: Project-Nexus e LYRA, quando o trabalho for por fases com entrega em produção e IaC. Para uma correção pequena, é exagero — use um fluxo simples.
