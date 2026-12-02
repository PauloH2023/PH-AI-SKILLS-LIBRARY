# PH-AI-SKILLS-LIBRARY

Biblioteca de competências, ferramentas, instruções e recursos de IA do ecossistema PH, para uso com ChatGPT, Claude e Codex.

## Mapa de pastas

```
referencias/   Listas de repositórios, plugins/skills, MCPs e dicas de prints
skills/        Cópias revisadas de skills de terceiros (uma pasta por skill)
README.md      Este índice
```

Onde mexer: nova referência → arquivo em `referencias/`; nova skill → pasta nova em `skills/<nome>/` com `SKILL.md`, `LICENSE` e `LEIA-ME.md`, e uma linha na tabela "Skills guardadas" abaixo.

## Conteúdo

- `referencias/100-repositorios-github.md` — 100 repositórios selecionados (web, apps, vídeo, animação, design, hospedagem, conteúdo).
- `referencias/100-plugins-e-skills.md` — 100 plugins e skills para agentes de IA.
- `referencias/mcps-recomendados.md` — 64 servidores MCP úteis.
- `referencias/capturas-2026-12-01.md` — dicas tiradas de prints de redes sociais (ainda não verificadas).

## Skills guardadas (cópias revisadas)

| Skill | Origem | Licença | Para que serve |
|---|---|---|---|
| [`skills/untangle-codebase`](skills/untangle-codebase/LEIA-ME.md) | caldoai/skills | MIT | Refatora um projeto inteiro: acha lógica duplicada, wrappers desnecessários, código morto e contornos temporários |

Cada pasta em `skills/` tem o `SKILL.md` original sem alterações, a licença do autor e um `LEIA-ME.md` em português com a origem, o uso e os cuidados.

## Mapa dos projetos PH

| Área | Projeto | Repositório |
|---|---|---|
| Tecnologia | JARVIS (assistente com acesso ao PC, sempre pede permissão; skills pessoais em `agent/skills/`) | `PauloH2023/jarvis-assistente-pessoal` |
| Tecnologia | LYRA ONE Finance (app de finanças PWA) | `PauloH2023/lyra-finance-compass` (Lovable). O antigo `LYRA-FINANCE` já foi copiado para `legado/` e apagado |
| Estudos | Concursos (PPRN, Guarda Municipal de Nísia Floresta) | `PauloH2023/estudos-concursos` (a criar) |
| Conteúdo | Bíblia em Minutos | `PauloH2023/biblia-em-minutos` (a criar) |
| Conteúdo | Atlas Lyra | `PauloH2023/atlas-lyra` (a criar) |
| Conteúdo | Dark Echo | `PauloH2023/dark-echo` (a criar) |
| Biblioteca | Skills, plugins, MCPs e referências | este repositório |

## Como usar nos outros projetos

Este repositório é uma biblioteca: nada aqui se aplica sozinho aos outros projetos. Cada projeto (JARVIS, LYRA, LYRA Finance) precisa referenciá-la, por exemplo apontando o arquivo no `AGENTS.md`/`CLAUDE.md` do projeto, ou subindo cada skill no Claude.
