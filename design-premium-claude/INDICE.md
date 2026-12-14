# Pacote — Design Premium com Claude (PH Fernandes)

Ferramentas de design para Claude Code trazidas pelo PH em 13/12/2026 (print de
reel/post) e **verificadas uma a uma** na web/GitHub em 13/12/2026 antes de
entrarem na biblioteca. Nada aqui foi copiado da alegação original sem checar:
estrelas e licenças foram lidas da API do GitHub na data da verificação.

## Mapa rápido — qual usar quando

| Situação | Ferramenta |
|---|---|
| Começar uma landing nova sem "cara de IA" | **Hallmark** (50 temas + gates anti-slop) |
| Landing pronta que ficou com cara de vibe-code | **Unslop** (auditoria + 9 passes de correção) |
| Precisar de uma seção pronta (hero, preços, depoimentos) em React | **21st.dev MCP** (busca grátis; código limitado no free) |
| App React com sistema de componentes sério (ex.: evolução do LYRA) | **Astryx** (design system da Meta, beta) |
| Figura de linha interativa decorativa (desktop) | **Hairline** (nicho; não é mobile-first) |

Combinação sugerida pro fluxo do PH: **Hallmark na construção → Unslop na
revisão final**. As duas se sobrepõem na auditoria; Hallmark constrói certo
desde o início, Unslop corrige o que já existe.

## Fichas verificadas

### 1. Hallmark — ✅ REAL (alegação até conservadora)
- **Link:** https://github.com/Nutlope/hallmark · site: usehallmark.com
- **O que é:** skill de design anti-"AI slop" para Claude Code, Cursor, Codex e
  OpenCode, feita por Nutlope (Together AI). Na v2 traz **50 temas** (cada um é
  um "material": papel, tipografia, cor, superfícies, componentes, textura),
  sorteia 3 temas que combinam com o pedido, constrói a página e faz lint no
  navegador real contra os sinais de design gerado por IA. Também audita e
  redesenha páginas existentes, e inclui 755 fotos de licença aberta.
- **Verificação:** alegação da imagem dizia "65 mil estrelas" — a API do GitHub
  mostrou **70.024 estrelas** em 13/12/2026. Os 50 temas conferem no README.
  Licença **MIT**. Gratuito.
- **Instalação (quando o PH aprovar):** `npx skills add nutlope/hallmark -g`
  ou, no Claude Code, `/plugin marketplace add nutlope/hallmark` e
  `/plugin install hallmark@hallmark`. Invocar com `/hallmark <pedido>`.
- **Veredito pro PH:** ⭐ utilidade ALTA. É a ferramenta mais alinhada ao
  posicionamento "nunca entregar site genérico": temas por cliente + gates que
  barram a cara de template. Candidata nº 1 deste pacote.
- Ficha completa: `FICHA-hallmark.md`

### 2. Astryx — ✅ REAL, com ressalvas (beta, React, foco em apps)
- **Link:** https://github.com/meta/astryx · docs: astryx.atmeta.com
- **O que é:** design system open source **oficial da Meta**. Nasceu dentro da
  Meta ao longo de 8 anos e, segundo o próprio README da Meta, alimenta
  **13.000+ apps internos**. Foi aberto ao público em junho/2026. São 150+
  componentes acessíveis em React 19 + StyleX, 7 temas prontos, dark mode,
  templates e uma CLI pensada também para agentes de código.
- **Verificação:** repo oficial `meta/astryx`, **36.186 estrelas** (API do
  GitHub, 13/12/2026), licença **MIT**, gratuito. O número "13 mil apps" é o
  número interno declarado pela Meta — confere com a fonte, mas é uso interno
  deles, não adoção pública. **Status: BETA (v0.7.x)** — APIs ainda mudam.
- **Instalação (quando o PH aprovar):** `npm install @astryxdesign/core
  @astryxdesign/theme-neutral @stylexjs/stylex` + CLI `@astryxdesign/cli`.
  Exige **React 19+**.
- **Veredito pro PH:** utilidade MÉDIA hoje. Não é ferramenta de landing
  cinematográfica (é sistema de componentes para apps/dashboards React).
  Vale para projetos React de produto — ex.: uma futura interface web do LYRA
  — e como referência de padrão de qualidade. Não priorizar para as landings.
- Ficha completa: `FICHA-astryx.md`

### 3. Hairline — ✅ REAL (nicho; desktop, não mobile)
- **Link:** https://github.com/lucasmarkes/hairline · site: hairline.lucasmarkes.com
- **O que é:** pacote de **33 figuras isométricas de linha** que reagem ao
  ponteiro do mouse + 2 skills para agentes (`hairline-create` cria figura nova
  a partir de uma frase; `hairline-adopt` converte um SVG/logo existente). As
  skills seguem **10 regras de design** escritas (só o traço destaca, sem
  preenchimento/brilho/sombra, cantos arredondados, nenhum texto dentro da
  figura, movimento que se espalha pela distância etc.).
- **Verificação:** **4.889 estrelas** (API do GitHub, 13/12/2026), licença
  **MIT**, gratuito. A alegação das "10 regras" confere.
- **Instalação (quando o PH aprovar):** `npx skills add lucasmarkes/hairline`;
  figuras prontas via `npm i @lucasmarkes/hairline`.
- **Veredito pro PH:** utilidade de NICHO. ⚠️ A interação é por **cursor** —
  no celular do cliente (público principal do PH) não há cursor; as figuras têm
  modo "play" que anima sozinhas, mas o charme se perde. Usar só como detalhe
  decorativo pontual em página com público desktop, nunca como peça central.
- Ficha completa: `FICHA-hairline.md`

### 4. 21st.dev MCP — ✅ REAL (pago pra uso sério; encaixe parcial)
- **Link:** https://21st.dev · docs do MCP: https://help.21st.dev/ai/mcp ·
  plugin: https://github.com/21st-dev/claude-code-plugin
- **O que é:** marketplace de componentes React/Tailwind (estilo shadcn) com
  servidor MCP hospedado (`https://21st.dev/api/mcp`) que o Claude Code chama
  direto do editor: buscar componentes/temas/templates/seções de site, puxar o
  código, gerar UI com a IA deles e revisar código contra regras de design.
- **Verificação:** o catálogo oficial anuncia **12.000+ componentes** — a
  alegação de "10 mil+" da imagem confere (é até conservadora). **Custo real:**
  busca é grátis, mas o plano free permite só **2 cópias/instalações de
  componente por dia**; uso ilimitado = plano Builder, **US$ 6/mês cobrado no
  anual (US$ 72/ano)** ou US$ 8/mês no trimestral — **não há plano mensal**;
  geração por IA é plano separado, a partir de US$ 15/mês no anual.
- **Instalação (quando o PH aprovar):** plugin do Claude Code
  (`/plugin marketplace add 21st-dev/claude-code-plugin`,
  `/plugin install 21st@21st`) ou `npx @21st-dev/cli@latest init --client claude`.
- **Veredito pro PH:** utilidade MÉDIA. Bom para montar seções de landing
  (hero, preços, depoimentos) **em projetos React**. Os sites cinematográficos
  do PH são HTML/JS puro com scrollytelling — lá o encaixe é fraco. E o free
  (2 componentes/dia) é vitrine, não ferramenta de produção.
- Ficha completa: `FICHA-21stdev-mcp.md`

### 5. Unslop — ✅ REAL (par perfeito do Hallmark)
- **Link:** https://github.com/heydamir/unslop · site: heydamir.design/unslop
- **O que é:** skill gratuita do designer Damir Sokolovsky que faz "redline"
  de designer em tela pronta: audita a interface contra uma lista de **78
  sinais de "design de IA" em 11 grupos** (gradiente roxo, brilhos, emoji em
  rótulo, espaçamento aleatório…), propõe uma direção de 5 linhas derivada do
  produto (produto, caráter, mundo, momentos, assinatura), espera aprovação e
  corrige a tela em **9 passes ordenados**: espaçamento, cor, ícones, texto,
  tipografia, layout, detalhes, visuais, movimento. No fim, confere e relata.
- **Verificação:** **29.867 estrelas** (API do GitHub, 13/12/2026), licença
  **CC BY 4.0** (gratuito, mas cópias/adaptações precisam manter o crédito ao
  autor). A alegação dos "9 passos" confere — são os 9 passes.
- **Instalação (quando o PH aprovar):** copiar `skills/unslop` para
  `~/.claude/skills/` ou `claude plugin install unslop --marketplace heydamir/unslop`.
- **Veredito pro PH:** ⭐ utilidade ALTA. É o controle de qualidade final das
  landings: roda depois da construção e tira a cara de vibe-code antes da
  entrega. Complementa o Hallmark (um constrói, o outro revisa).
- Ficha completa: `FICHA-unslop.md`

## Status geral da verificação (13/12/2026)

- 5 de 5 ferramentas **existem e são reais**; nenhuma era golpe ou invenção.
- Alegações de números: Hallmark (estrelas até acima do alegado), Astryx
  (13 mil apps = número interno da Meta, declarado por ela), 21st.dev
  (catálogo acima do alegado) — todas sustentadas nas fontes.
- Nenhuma foi instalada e nada foi enviado ao GitHub: este pacote é
  **registro verificado**, aguardando decisão do PH sobre o que instalar.
