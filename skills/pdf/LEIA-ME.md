# pdf (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/pdf (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0. O arquivo `LICENSE.txt` original está nesta pasta. Atenção: neste arquivo a linha de copyright está com o texto-modelo da licença (`Copyright [yyyy] [name of copyright owner]`), sem o nome da Anthropic — o README do repositório de origem afirma que esta skill é open source (Apache 2.0).
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `REFERENCE.md` (recursos avançados e bibliotecas JavaScript); `FORMS.md` (preenchimento de formulários); `scripts/` (extrair texto/tabelas, mesclar, preencher formulários, converter para imagens, validar).

## O que faz

É a skill de PDF que alimenta os recursos de documento do Claude. Cobre: ler e extrair texto e tabelas de PDFs, mesclar vários PDFs, dividir, girar páginas, adicionar marca d'água, criar PDFs novos, preencher formulários, criptografar/descriptografar, extrair imagens e fazer OCR em PDFs escaneados para deixá-los pesquisáveis. Usa bibliotecas Python (pypdf, pdfplumber, reportlab) e ferramentas de linha de comando (pdftotext, qpdf).

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/pdf/`. Para usar, rode `/pdf` mencionando o arquivo `.pdf` ou pedindo para produzir um.

## Cuidados antes de rodar

1. Para preencher formulários, leia `FORMS.md` antes de começar.
2. OCR e extração de tabelas podem errar em PDFs escaneados de baixa qualidade — confira o resultado.
3. Quando servir: para lidar com PDFs de concursos, boletos e documentos do MEI.
