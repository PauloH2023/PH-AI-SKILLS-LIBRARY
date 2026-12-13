# SKILL-12 — Vida sem WebGL: fallback e degradação de cenas 3D/shader
**Quando usar:** junto com TODA cena WebGL (SKILL-11) — são uma skill só, em dois arquivos.
**Quando NÃO usar:** nunca é opcional onde há WebGL.

## Receita
1. Detecção honesta: tente criar o contexto; `if (!gl) mostrarFallback()`. Também trate contexto perdido (`webglcontextlost`) em runtime.
2. O fallback é a MESMA cena em pôster estático de alta qualidade (o frame-chave da SKILL-03) + o texto em DOM por cima — não uma mensagem de erro, não um buraco.
3. Tiers de qualidade automáticos: alto (desktop/GPU boa: DPR 2, pós-processamento), médio (mobile bom: DPR 1,5, sem pós), baixo/fallback (pôster). Detecte por `hardwareConcurrency`, memória e um micro-benchmark de fps nos primeiros 60 quadros: caiu de 45 fps, rebaixa o tier sozinho.
4. Texto essencial NUNCA dentro do canvas: sempre DOM (SEO e leitor de tela — SKILL-24).

## Armadilhas
- Fallback "desculpe, seu navegador..." — o fallback é a página sem a decoração, não um pedido de desculpas.
- Tier fixo por user-agent: aparelhos mentem; meça fps de verdade.

## Critérios de aceite
- [ ] WebGL bloqueado no navegador → página completa e bonita em pôsteres
- [ ] Aparelho fraco rebaixa o tier sem reload e sem piscar
- [ ] Contexto perdido no meio da rolagem → pôster assume, scroll não trava

## Caso PH
Globo do Nexus; qualquer shader futuro.
