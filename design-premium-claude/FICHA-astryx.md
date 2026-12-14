# FICHA — Astryx (Meta)

- **Repo:** https://github.com/meta/astryx
- **Docs/Storybook/Sandbox:** https://astryx.atmeta.com
- **Autor:** Meta (oficial)
- **Estrelas:** 36.186 (API do GitHub, 13/12/2026) · **Licença:** MIT · **Custo:** gratuito
- **Status:** **BETA** (v0.7.x, releases várias por semana)
- **Verificado em:** 13/12/2026

## O que é de verdade

O **design system interno da Meta tornado open source**. Cresceu dentro da
Meta por 8 anos e, nas palavras do próprio README da Meta, virou o maior e
mais usado sistema da empresa, alimentando **13.000+ apps internos**. Foi
publicado como open source em **junho/2026**. Não é uma skill do Claude: é uma
biblioteca de componentes de verdade, construída "para pessoas e para os
agentes que trabalham com elas" — a documentação e a CLI são legíveis por
agentes de código, e é nesse sentido que "o Claude desenha com os componentes
da Meta".

## O que contém

- **150+ componentes acessíveis** (React 19 + StyleX, TypeScript).
- **7 temas prontos** e personalizáveis: neutral, butter, chocolate, matcha,
  stone, gothic, y2k — com theming em nível de marca e dark mode.
- **Templates** prontos para montar telas.
- **CLI** (`@astryxdesign/cli`): documentação de componentes, scaffolding,
  temas e codemods de upgrade — é a peça que os agentes usam.
- Pacotes: `@astryxdesign/core`, `@astryxdesign/cli`, `@astryxdesign/build`,
  `@astryxdesign/theme-*`. Gráficos (`charts`/`vega`) só em canal *canary*,
  sem release estável; `@astryxdesign/lab` é interno e não é publicado.

## Como instalar (SÓ com aprovação do PH)

```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
npx @astryxdesign/cli init
```

**Exige React 19 ou superior** e Node 22.13+ para a CLI.

## Como o Claude deve usar nos projetos do PH

- **Não usar nas landings cinematográficas** (HTML/JS puro, scrollytelling):
  Astryx é React e pensado para interfaces de produto, não para página de
  venda com animação de scroll.
- **Usar em app React de produto** — ex.: uma futura versão web do LYRA ou
  painel administrativo de cliente: montar a interface a partir dos
  componentes do Astryx em vez de inventar componentes do zero, usando a CLI
  para consultar a documentação oficial de cada componente antes de codar.
- **Referência de padrão:** mesmo sem adotar, o Storybook público serve como
  régua de qualidade de componente (estados, acessibilidade, espaçamento).

## Limites honestos

- **Beta de verdade:** versão 0.7.x, APIs e props podem mudar entre versões
  menores; os codemods de upgrade existem justamente por isso. Não travar
  projeto de cliente pagante numa versão sem testar.
- O número "13 mil apps" é **uso interno da Meta** declarado por ela — não é
  adoção pública nem garantia de encaixe no nosso caso.
- Ecossistema amarrado a React 19 + StyleX: projeto fora dessa stack não usa.
