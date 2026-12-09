# xlsx (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/xlsx (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0. O arquivo `LICENSE.txt` original está nesta pasta. Atenção: neste arquivo a linha de copyright está com o texto-modelo da licença (`Copyright [yyyy] [name of copyright owner]`), sem o nome da Anthropic — o README do repositório de origem afirma que esta skill é open source (Apache 2.0).
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `scripts/` (recalcular fórmulas com `recalc.py`, validação com esquemas Office Open XML e helpers compartilhados com docx/pptx).

## O que faz

É a skill de planilhas que alimenta os recursos de documento do Claude. Abre, lê, edita e corrige arquivos `.xlsx`, `.xlsm`, `.xltx`, `.csv` e `.tsv`; cria planilhas do zero ou a partir de outras fontes; converte entre formatos tabulares; limpa dados bagunçados (linhas malformadas, cabeçalhos fora do lugar). Usa `openpyxl` para fórmulas e formatação e `pandas` para volume de dados. Recalcular fórmulas é obrigatório sempre que o arquivo tiver fórmulas.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/xlsx/`. Para usar, rode `/xlsx` mencionando a planilha ou pedindo uma nova.

## Cuidados antes de rodar

1. Arquivos com fórmulas precisam ser recalculados (`recalc.py`) antes da entrega — o Excel pode mostrar valores desatualizados.
2. Confira fórmulas financeiras e totais manualmente em planilhas importantes.
3. Não use quando o entregável principal for um documento Word, relatório HTML ou script — só quando o resultado for uma planilha.
4. Quando servir: para controle financeiro (LYRA) e organização de dados de concursos e vagas.
