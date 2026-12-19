# seo-shopify (cópia de terceiros)

- **Origem:** https://github.com/AgriciDaniel/claude-seo (commit `b209a0976b2bf5b1363c537c2505a53c2680316f`, copiado em 08/12/2026)
- **Item da biblioteca:** 65
- **Licença:** MIT — Copyright (c) 2026 agricidaniel. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de SEO: auditoria técnica, conteúdo, palavras-chave, dados estruturados, SEO local, e-commerce, Shopify, mapas, imagens, backlinks, hreflang, sitemaps, Core Web Vitals e análise de concorrentes.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Uncapped, sitemap-complete crawl of a Shopify storefront using the merchant's Crawler Access signature from a project-local .shopify-env, feeding the standard seo-audit pipeline. Use when the user says 'Shopify audit', 'crawl the whole store', 'Crawler access', 'signature-agent', 'web-bot-auth', 'rate limited while crawling', or audits a host listed in .shopify-env.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Shopify rate-limits storefront crawling, and `seo-audit` caps its link-following crawl at 500 pages. A merchant can mint a **Crawler Access** signature in their admin (Online Store > Preferences > Crawler access). A crawler that replays the three resulting headers is treated as a crawler the merchant authorized; Shopify's help page says rate-limit errors on a signed crawl mean the signature is invalid. Shopify also publishes a complete nested sitemap for every store. Together that makes an uncapped, sitemap-complete crawl possible without guessing at a cap.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`

## Como usar

Copie a pasta para `~/.claude/skills/seo-shopify/` e invoque com `/seo-shopify` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
