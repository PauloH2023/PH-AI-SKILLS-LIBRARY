# caveman-compress (cópia de terceiros)

- **Origem:** https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-compress (commit `c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97`, copiado em 08/12/2026)
- **Item da biblioteca:** 47
- **Licença:** Apache-2.0 — "Licensor" shall mean the copyright owner or entity authorized by. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENSE, NOTICE, SKILL.md, scripts/__main__.py, scripts/compress.py

## O que faz

Comprime um arquivo de memória como CLAUDE.md ou uma lista de tarefas no formato caveman para economizar tokens de entrada, mantendo um backup legível. Envia o texto do arquivo para o provedor de modelo configurado. Gatilho: /caveman-compress.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Compress a memory file such as CLAUDE.md or a todo list into caveman format to save input tokens, keeping a readable backup. Sends the file's text to the configured model provider. Trigger: /caveman-compress.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> > **Data leaves the machine.** Compression sends the file's full text to the model provider that `scripts/compress.py` is configured for: the `claude` CLI, the Anthropic API, the `codex` CLI, `opencode`, or an OpenAI-compatible endpoint. Files whose names look like secrets (`.env`, `credentials`, `secrets`, `.netrc`, …) are refused before they are read, and a file whose text holds a credential (a private key block, or a cloud, Git host or model API token) is refused before anything is sent. Don't compress a file the provider shouldn't see.

## Conteúdo desta pasta

- `LICENSE`
- `NOTICE`
- `SKILL.md`
- `scripts/__main__.py`
- `scripts/compress.py`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/caveman-compress/`. Para usar, invoque a skill pelo nome (`/caveman-compress`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
