# slack-gif-creator (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/slack-gif-creator (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0, Copyright 2026 Anthropic, PBC. O arquivo `LICENSE.txt` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `core/` (montador de GIF, compositor de frames, validadores e funções de easing em Python); `requirements.txt`.

## O que faz

Cria GIFs animados otimizados para o Slack, respeitando as restrições da plataforma (tamanho, dimensões, duração). O fluxo é: criar o builder, gerar os frames (desenhando do zero ou a partir de uma imagem enviada pelo usuário) e salvar com otimização. Inclui validadores que conferem se o GIF final cumpre os limites do Slack e funções de easing (linear, ease_in, ease_out, bounce, elastic, etc.) para animar com naturalidade.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/slack-gif-creator/`. Para usar, rode `/slack-gif-creator` descrevendo o GIF (ex.: "um GIF de um foguete decolando para o Slack").

## Cuidados antes de rodar

1. Instale as dependências de `requirements.txt` antes de gerar GIFs.
2. Valide o GIF gerado com os validadores da skill antes de enviar — o Slack rejeita arquivos fora dos limites.
3. Quando servir: para GIFs animados em canais de trabalho ou comunidades no Slack.
