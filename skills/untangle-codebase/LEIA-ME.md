# untangle-codebase (cópia de terceiros)

- **Origem:** https://github.com/caldoai/skills/tree/main/skills/untangle-codebase (commit `d5b68da`, copiado em 02/12/2026)
- **Licença:** MIT, Copyright (c) 2026 Maze. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração. Revisado em 02/12/2026: só tem instruções em texto, nenhum script.

## O que faz

Faz uma refatoração completa de um projeto de código. Ela começa listando os problemas sem mexer em nada:
- **Ligações escondidas:** lógica duplicada, variáveis globais e convenções implícitas.
- **Ligações desnecessárias:** dependências em detalhes internos de outro módulo.
- **Sobras:** wrappers que só repassam, configuração que nunca muda e código morto.
- **Casos especiais:** `if` para um valor só, `sleep`, retry, exceção engolida.

Depois ela redesenha as partes, aplica as correções e repete até não sobrar nada que valha corrigir. Antes de começar, pergunta se também deve limpar comentários e testes.

## Como instalar no Claude Code

```bash
npx skills add caldoai/skills
```
ou copie a pasta para `~/.claude/skills/untangle-codebase/`. Para usar, rode `/untangle-codebase` dentro do projeto.

## Cuidados antes de rodar

1. Rode numa **branch nova**, porque ela muda muitos arquivos.
2. Só funciona bem se o projeto tiver testes ou um jeito de conferir que nada quebrou.
3. Gasta muitos tokens (ela usa subagentes e repete as passadas). Não rode em notebook fraco nem no limite do plano.
4. Quando servir: JARVIS e LYRA, depois que o código crescer. Num projeto pequeno ou recém-criado, ela tem pouco a fazer.
