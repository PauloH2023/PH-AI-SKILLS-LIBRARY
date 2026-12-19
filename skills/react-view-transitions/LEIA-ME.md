# react-view-transitions (cópia de terceiros)

- **Origem:** https://github.com/vercel-labs/agent-skills/tree/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/react-view-transitions (commit `5a37a6329fbad3666c3207392a6a7c0110e92efb`, copiado em 08/12/2026)
- **Item da biblioteca:** 48
- **Licença:** MIT, conforme declarado na seção "License" do README.md do repositório de origem (não há arquivo LICENSE no repositório; ver `LICENCA-ORIGEM.md` nesta pasta).
- **Conteúdo:** `SKILL.md` sem nenhuma alteração; arquivos de apoio: LICENCA-ORIGEM.md, SKILL.md, references/css-recipes.md, references/implementation.md, references/nextjs.md, references/patterns.md, references/troubleshooting.md

## O que faz

Guia para implementar animações suaves com sensação nativa usando a API View Transition do React (componente `<ViewTransition>`, `addTransitionType` e pseudo-elementos CSS de view transition). Usar sempre que o usuário quer adicionar transições de página ou animações.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Guide for implementing smooth, native-feeling animations using React's View Transition API (`<ViewTransition>` component, `addTransitionType`, and CSS view transition pseudo-elements). Use this skill whenever the user wants to add page transitions, animate route changes, create shared element animations, animate enter/exit of components, animate list reorder, implement directional (forward/back) navigation animations, or integrate view transitions in Next.js. Also use when the user mentions view transitions, `startViewTransition`, `ViewTransition`, transition types, or asks about animating between UI states in React without third-party animation libraries.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Animate between UI states using the browser's native `document.startViewTransition`. Declare *what* with `<ViewTransition>`, trigger *when* with `startTransition` / `useDeferredValue` / `Suspense`, control *how* with CSS classes. Unsupported browsers skip animations gracefully.

## Conteúdo desta pasta

- `LICENCA-ORIGEM.md`
- `SKILL.md`
- `references/css-recipes.md`
- `references/implementation.md`
- `references/nextjs.md`
- `references/patterns.md`
- `references/troubleshooting.md`

## Como instalar no Claude Code

Copie a pasta para `~/.claude/skills/react-view-transitions/`. Para usar, invoque a skill pelo nome (`/react-view-transitions`) ou descreva a tarefa para o agente.

## Cuidados antes de rodar

1. Leia o `SKILL.md` antes de usar — ele pode exigir ferramentas, CLIs ou acessos citados no próprio arquivo.
2. Arquivos de apoio (quando houver) devem ser mantidos junto com o `SKILL.md`, pois ele pode referenciá-los.
3. Quando servir: para a tarefa descrita na skill, conforme o `SKILL.md` original.
