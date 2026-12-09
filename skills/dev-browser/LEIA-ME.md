# dev-browser (cópia de terceiros)

- **Origem:** https://github.com/SawyerHood/dev-browser/tree/main/skills/dev-browser (commit `520ba5cb`, copiado em 08/12/2026)
- **Licença:** MIT, Copyright (c) 2026 Sawyer Hood. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração. Não foram copiados o código-fonte do CLI (`src/`, `bin/`), os testes nem a documentação do repositório — só a skill.

## O que faz

Automação de navegador com o CLI `dev-browser`: controla um Chrome real com scripts curtos, mantendo páginas nomeadas que persistem entre execuções.

- Navegar para URLs, clicar, preencher formulários, tirar screenshots e extrair dados de páginas.
- Testar aplicações web e fazer login em sites.
- As páginas têm nome (`browser.getPage("main")`) e continuam abertas entre um comando e outro; o daemon fica aquecido.

Exemplos da própria skill:

```bash
dev-browser <<'EOF'
const page = await browser.getPage("main");
await page.goto("https://example.com");
await page.snapshot({ interactive: true })
EOF
```

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/dev-browser/`. Para usar, rode `/dev-browser` ou peça para navegar, clicar, preencher ou testar um site.

## Cuidados antes de rodar

1. **A skill sozinha não basta:** ela depende do CLI `dev-browser` instalado na máquina (`npm install -g dev-browser` ou `bun add -g dev-browser`) e de um Chrome — na primeira execução, rode `dev-browser install` se ele disser que não achou o Chrome.
2. Detalhes que a skill alerta: termine as linhas com ponto e vírgula; `page.click` não espera (use `waitForSelector` antes); as referências (`ref/e6`) mudam a cada navegação — faça um novo snapshot; páginas com o mesmo nome em modo headless e com janela são Chromes separados.
3. Não rode chamadas paralelas contra a mesma página nomeada.
4. Quando servir: testar o LYRA ONE (PWA) e o Project-Nexus no navegador, e automatizar conferências em sites. Não use para acessar contas sem necessidade — o navegador guarda sessão e cookies.
