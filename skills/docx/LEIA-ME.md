# docx (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/docx (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0. O arquivo `LICENSE.txt` original está nesta pasta. Atenção: neste arquivo a linha de copyright está com o texto-modelo da licença (`Copyright [yyyy] [name of copyright owner]`), sem o nome da Anthropic — o README do repositório de origem afirma que esta skill é open source (Apache 2.0).
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `scripts/` (criação com docx-js, edição de documentos, controle de alterações/redlining, comentários, validação com esquemas Office Open XML e templates).

## O que faz

É a skill de Word que alimenta os recursos de documento do Claude. Cria, lê, edita e manipula documentos `.docx` e modelos `.dotx`: sumário, títulos, numeração de páginas, timbre, imagens, busca e substituição, controle de alterações (tracked changes) e comentários. Um `.docx` é um ZIP de arquivos XML — a skill edita o XML diretamente quando precisa de precisão.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/docx/`. Para usar, rode `/docx` mencionando o documento Word ou pedindo um relatório, ofício ou carta em `.docx`.

## Cuidados antes de rodar

1. Sempre valide o arquivo gerado antes de entregar (a skill tem etapa de verificação).
2. Ao editar um documento existente, trabalhe sobre cópia: edições no XML podem corromper o arquivo se algo sair errado.
3. Não use para PDF, planilha ou Google Docs — cada formato tem sua skill própria.
4. Quando servir: para currículos, cartas e documentos formais da busca de emprego.
