# codex-peer-review (cópia de terceiros)

- **Origem:** https://github.com/jcputney/agent-peer-review/tree/main/plugins/codex-peer-review (commit `93a36eaa`, copiado em 08/12/2026)
- **Licença:** MIT, Copyright (c) 2026 jcputney. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** plugin do Claude Code sem nenhuma alteração: `.claude-plugin/plugin.json`, skill `codex-peer-review` com `SKILL.md` e 3 arquivos de referência (`discussion-protocol.md`, `escalation-criteria.md`, `common-mistakes.md`), comando `/codex-peer-review`, agente `codex-peer-reviewer` e hooks em `hooks/`. O `README.md` do repositório original (marketplace com este plugin) também está nesta pasta.

## O que faz

Revisão por pares entre duas IAs: o Claude e o Codex (OpenAI) revisam o mesmo trabalho de forma independente e depois debatem cada ponto até convergir.

- **Blind-debate (padrão):** cada IA faz uma passada cega — sem ver a análise da outra — e depois debate ponto a ponto, com estados terminais por issue, até chegar a um acordo. Segundo o autor, a passada simétrica encontra cerca de 2x mais problemas que uma validação simples, porque evita que a segunda IA se ancore no enquadramento da primeira.
- **Classic (legado):** validação de passada única, mais barata e mais fraca; será removido.
- **Disparo automático:** a skill deve ser invocada antes de apresentar planos de implementação, recomendações de arquitetura, resultados de revisão ou respostas a perguntas técnicas amplas. É obrigatória para mudanças em vários arquivos, propostas de refatoração e recomendações sensíveis a segurança.
- Os hooks (`hooks.json` + scripts `.sh`) lembram o agente de rodar a revisão antes de apresentar conclusões.

## Como instalar no Claude Code

```bash
/plugin marketplace add jcputney/agent-peer-review
/plugin install codex-peer-review
```

ou copie a pasta para o marketplace local.

## Cuidados antes de rodar

1. Pré-requisitos: Claude Code com plano pago, Codex CLI instalado (`npm i -g @openai/codex`, testado na versão 0.136.0) e logado, e `jq` instalado.
2. Configuração única por máquina: o comando `/codex-peer-review init` cria `~/.codex/peer-review.config.toml` (o plugin nunca edita o `config.toml` base do Codex).
3. O modo blind-debate consome tokens das duas IAs e leva mais tempo — é revisão de verdade, não um atalho.
4. Quando servir: antes de apresentar planos, refatorações e revisões no Project-Nexus e no LYRA, quando houver uma segunda opinião disponível (conta Codex ativa).
