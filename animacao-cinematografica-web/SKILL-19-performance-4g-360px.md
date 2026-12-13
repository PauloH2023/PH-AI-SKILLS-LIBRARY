# SKILL-19 — Performance em 4G e telas de 360–430px (o orçamento da casa)
**Quando usar:** em TODO projeto animado da PH Fernandes — o público do cliente é celular brasileiro em 4G.
**Quando NÃO usar:** nunca é opcional.

## Orçamentos oficiais
- LCP ≤ 2,5 s (alvo interno: primeira cena visível < 1–2 s); INP ≤ 200 ms; CLS ≈ 0.
- Cena mobile: 60–80 quadros a ~960px, ≤ 2,5 MB. Cena desktop: 100–150 quadros, 3–5 MB.
- JS total da página de animação: GSAP+Lenis ≈ 60 KB gzip; qualquer biblioteca além disso precisa se justificar.

## Receita
1. Animar SOMENTE `transform` e `opacity` em loops de scroll. `width/height/top/margin/filter` em loop = layout thrash.
2. Nunca `getBoundingClientRect()` dentro do loop: meça uma vez, guarde, recalcule no resize/refresh.
3. Sets de quadros por breakpoint (SKILL-03) + `srcset/sizes` honestos em imagens comuns.
4. Formatos: AVIF com fallback WebP (JPEG por último). Quadros de sequência: WebP q70.
5. Fontes: no máximo 2 famílias, `font-display: swap`, preload só do peso do título.
6. Teste com throttling "Fast 4G" E num aparelho Android intermediário real — o simulador mente para cima.

## Armadilhas
- Otimizar para o iPhone do PH e esquecer o Android de R$ 900 do cliente do cliente.
- CLS por canvas sem dimensão reservada: declare aspect-ratio/altura desde o CSS.

## Critérios de aceite
- [ ] PageSpeed mobile: LCP ≤ 2,5 s, CLS ≤ 0,1
- [ ] Rolagem sem quedas perceptíveis de fps no aparelho-alvo
- [ ] Peso da primeira tela (HTML+CSS+hero) ≤ 500 KB

## Caso PH
Regra permanente de todos os projetos.
