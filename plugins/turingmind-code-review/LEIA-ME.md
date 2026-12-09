# turingmind-code-review (cópia de terceiros)

- **Origem:** https://github.com/turingmindai/turingmind-code-review/tree/main/plugins/turingmind (commit `e939ab6f`, copiado em 08/12/2026)
- **Licença:** MIT, Copyright (c) 2026 TuringMind. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** plugin do Claude Code sem nenhuma alteração: `.claude-plugin/plugin.json`, comandos `/review` e `/deep-review`, 6 agentes (`bugs`, `security`, `architecture`, `compliance`, `language-typescript`, `language-python`), 2 templates de saída e o `README.md` original. Também foram copiados os hooks git do repositório (`hooks/` com `pre-commit` e `pre-push`) e o `scripts/install-hooks.sh` que os instala. O nome interno do plugin é `turingmind-code-review`.

## O que faz

Revisão de código das mudanças ainda não commitadas, focada no diff — não em dívida técnica antiga. Segundo o autor, pega o que linters deixam passar:

- **Bugs de lógica** que compilam mas falham em execução.
- **Vulnerabilidades de segurança** (OWASP Top 10, como SQL injection).
- **Violações de arquitetura** combinadas no projeto e **regras do CLAUDE.md** (quando existe).
- **Problemas só no diff**, ignorando o que já existia antes.

Como funciona: o comando levanta o contexto (`git status`, `git diff`), carrega só os agentes relevantes para o que mudou (sempre `bugs` e `security`; `language-typescript` para `.ts/.tsx/.js/.jsx`; `language-python` para `.py`; `compliance` quando há `CLAUDE.md`) e roda os agentes em paralelo, cada um com o contexto completo dos arquivos alterados.

Comandos: `/review` (rápida, pré-commit) e `/deep-review` (completa, antes de PRs).

## Como instalar no Claude Code

```bash
/plugin marketplace add turingmindai/turingmind-code-review
/plugin install turingmind@turingmind
```

ou copie a pasta para o marketplace local. Para rodar a revisão automaticamente a cada commit, use `scripts/install-hooks.sh`.

## Cuidados antes de rodar

1. Pré-requisitos: Claude Code instalado e um repositório git com mudanças não commitadas. Sem mudanças, a revisão para e avisa.
2. A revisão é opinativa e pode apontar falsos positivos — o template `false-positive-rules.md` existe justamente para filtrar os mais comuns. Confira cada achado antes de mudar código por causa dele.
3. Quando servir: antes de cada commit no Project-Nexus, no LYRA e nos demais repositórios, como segunda opinião rápida.
