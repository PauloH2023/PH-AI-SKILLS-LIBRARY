# full-page-screenshot (cópia de terceiros)

- **Origem:** https://github.com/LewisLiu007/full-page-screenshot/tree/268dac71f1bc847e9926f434e6548aa6a1f71b19 (commit `268dac71f1bc847e9926f434e6548aa6a1f71b19`, copiado em 08/12/2026)
- **Item da biblioteca:** 52
- **Licença:** MIT, conforme declarado na seção "License" do README.md do repositório de origem (não há arquivo LICENSE no repositório; ver `LICENCA-ORIGEM.md` nesta pasta).
- **Conteúdo:** `SKILL.md` sem nenhuma alteração

## O que faz

Faz captura longa completa (full-page screenshot) de uma página web no navegador, gerando um PNG longo com todo o conteúdo da página. Dispara quando o usuário pede captura longa, captura de página inteira, long screenshot ou full page capture, ou quer transformar uma página/artigo/relatório em uma única imagem. Suporta a aba já aberta ou uma URL indicada. Lida automaticamente com containers de rolagem internos de SPA, lazy loading de imagens e páginas superlongas com junção por fragmentos. Sem dependências externas, conecta direto ao protocolo Chrome DevTools.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> 在浏览器中对网页做完整长截图（full-page screenshot），生成一张包含页面所有内容的 PNG 长图。 触发场景：用户要求对网页截长图、全页截图、完整截图、long screenshot、full page capture， 或要求把网页/文章/报告截成一张完整的图片。支持用户已打开的 tab 或指定 URL。 自动处理 SPA 内部滚动容器、懒加载图片、超长页面分片拼接。 无外部依赖，直连 Chrome DevTools 协议完成所有操作。

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> 对浏览器中的网页生成一张完整的长截图 PNG，覆盖页面全部内容（包括需要滚动才能看到的部分）。直连 Chrome DevTools WebSocket，无需 CDP Proxy 或其他中间层。

## Conteúdo desta pasta

- `LICENCA-ORIGEM.md`
- `SKILL.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/full-page-screenshot/`. Para usar, invoque a skill pelo nome (`/full-page-screenshot`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
