# webapp-testing (cópia de terceiros)

- **Origem:** https://github.com/anthropics/skills/tree/main/skills/webapp-testing (commit `c82f95bc9d46711013adb11f692bcd915f559ce0`, copiado em 08/12/2026)
- **Licença:** Apache License 2.0, Copyright 2026 Anthropic, PBC. O arquivo `LICENSE.txt` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; `scripts/with_server.py` (gerencia o ciclo de vida do servidor local, inclusive vários servidores); `examples/` (exemplos de Playwright em Python: logs do console, descoberta de elementos, automação de HTML estático).

## O que faz

Kit para testar aplicações web locais com Playwright em Python: verificar funcionalidades do frontend, depurar comportamento da interface, capturar screenshots do navegador e ver logs do navegador. O padrão recomendado é reconhecer antes de agir (primeiro explorar a página, depois interagir) e usar `with_server.py` para subir e derrubar o servidor de testes.

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/webapp-testing/`. Para usar, rode `/webapp-testing` com a aplicação local rodando (ou peça para subir o servidor).

## Cuidados antes de rodar

1. Testa aplicações **locais**; não use contra sites de terceiros sem autorização.
2. Precisa do Playwright instalado com os navegadores (`playwright install`).
3. Quando servir: para testar o frontend dos projetos (LYRA ONE, JARVIS) antes de publicar.
