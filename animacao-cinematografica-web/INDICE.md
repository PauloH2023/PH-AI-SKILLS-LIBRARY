# Pacote — Animação Cinematográfica para Web (PH Fernandes)

O diferencial da marca em forma de playbooks executáveis. Pesquisa que embasa
o pacote: `~/workspace/marca-ph/pesquisa-animacao/RELATORIO-MUNDIAL.md`.
Régua comercial dos níveis: SKILL-29. Análise dos vídeos de referência:
`~/workspace/marca-ph/referencias-site/ANALISE-TECNICA-VIDEOS.md`.

## Mapa por caso de uso

### Site da marca PH Fernandes (CINEMATOGRÁFICO)
01 fundamentos · 02 canvas · 03 pipeline · 04 preload · 06 GSAP · 07 Lenis ·
11+12 WebGL (só o globo Nexus) · 13 tipografia · 14 SplitText · 15 transições ·
20 poster-first · 21 degradação · 22 acessibilidade · 24 SEO · 25 QA · 26 checklist · 30 UI mínima · 31 horizontal (vitrine)

### CoxinhAmor (CINEMATOGRÁFICO — exceção deliberada do PH)
01 · 02 · 03 · 04 · 06 · 07 · 13 · 15 · 16 foto real · 17 geração híbrida ·
18 direção gastronômica · 19 performance · 20 · 21 · 22 · 23 e-commerce/WhatsApp ·
24 SEO local · 25 · 26 · 30

### Demos ASSINATURA (Barbearia, Pet Shop, Gêmeas)
08 CSS scroll-driven · 09 sticky puro · 10 parallax · 13 · 14 · 19 · 20 · 21 ·
22 · 24 · 25 · 26 · 27 microinterações · 29 régua de níveis

### Demos LEVE (clientes de público/celular fraco)
08 · 13 · 19 · 20 · 22 · 24 · 25 · 26 · 27 · 29

### Resgate e dimensionamento (qualquer projeto)
05 vídeo scrub · 28 memória mobile · 32 debug de jank

## Lista completa
- SKILL-01 — Fundamentos de scrollytelling cinematográfico
- SKILL-02 — Canvas image-sequence (a técnica campeã)
- SKILL-03 — Pipeline de assets: vídeo → quadros WebP/AVIF (FFmpeg)
- SKILL-04 — Preload progressivo e orçamento de bytes
- SKILL-05 — Scrub de vídeo: quando usar e como não travar
- SKILL-06 — GSAP ScrollTrigger: pin, scrub e timelines de cena
- SKILL-07 — Lenis: scroll suave sincronizado (um loop só)
- SKILL-08 — CSS scroll-driven animations (animation-timeline, sem JS)
- SKILL-09 — Pin com position: sticky puro (sem biblioteca)
- SKILL-10 — Parallax com física (camadas que parecem ter peso)
- SKILL-11 — WebGL/shaders: quando vale o custo
- SKILL-12 — Vida sem WebGL: fallback e degradação de cenas 3D/shader
- SKILL-13 — Tipografia editorial em cena (o padrão BEANS/MATCHA)
- SKILL-14 — Reveal por linhas com máscara (SplitText)
- SKILL-15 — Transições entre cenas
- SKILL-16 — Fotografia real de produto (a base do fotorrealismo)
- SKILL-17 — Geração fotorrealista (comida): o híbrido permitido
- SKILL-18 — Direção de cena gastronômica (storyboard de comida)
- SKILL-19 — Performance em 4G e telas de 360–430px (o orçamento da casa)
- SKILL-20 — Primeira pintura < 1s: estratégia poster-first
- SKILL-21 — Degradação graciosa em camadas
- SKILL-22 — Acessibilidade de movimento e prefers-reduced-motion
- SKILL-23 — E-commerce/carrinho convivendo com a animação
- SKILL-24 — SEO em página animada: o Google não lê pixels
- SKILL-25 — QA em aparelho real (o iPhone do PH é o juiz)
- SKILL-26 — Checklist pré-publicação de página cinematográfica
- SKILL-27 — Microinterações e física de movimento realista
- SKILL-28 — Memória mobile: o limite invisível das sequências
- SKILL-29 — Níveis de movimento: a régua comercial da PH Fernandes
- SKILL-30 — UI mínima sobre o filme: nav transparente e CTA pill
- SKILL-31 — Seção horizontal dirigida por scroll vertical
- SKILL-32 — Diagnóstico de travamento (jank) em páginas de scroll

## Regras que atravessam o pacote inteiro
1. Impacto máximo, espera mínima (poster-first + preload progressivo).
2. Foto real vence geração; geração só constrói cenário (comida).
3. Conteúdo mora no HTML; canvas é camada (SEO e acessibilidade).
4. Reduced-motion é requisito, não polimento.
5. O juiz é o iPhone real do PH, no link ao vivo.
6. Nada publica sem o "pode publicar" do PH.

## MODO DE USO — PREVENÇÃO (doutrina do PH, 13/12/2026)
Este pacote se usa ANTES de construir, não só pra consertar:
1. PRÉ-VOO: aplicar os checklists preventivos das skills (04 orçamento de
   bytes, 19 performance 4G/360px, 20 poster-first, 28 janela de RAM,
   21 degradação graciosa) ao PLANEJAR cada cena.
2. CONSTRUÇÃO: receitas das skills técnicas do tema da cena.
3. QA: conferir com 25 (iPhone real), 26 (checklist pré-publicação) e
   32 (diagnóstico de jank) — o QA verifica o que a prevenção prometeu.
