# SKILL-02 — Canvas image-sequence (a técnica campeã)
**Quando usar:** filme de produto/cena com controle quadro a quadro e suavidade máxima no celular. Padrão Apple/Awwwards e padrão PH Fernandes.
**Quando NÃO usar:** cena > 10 s de filme (vídeo fica mais barato — SKILL-05) ou conteúdo dinâmico/personalizado.

## Receita
1. Exporte o filme em quadros (SKILL-03): desktop 100–150 quadros ~1400–1920px; mobile 60–80 quadros ~960px (ou 1 a cada 2 do desktop).
2. HTML: `<canvas>` dentro do pin; contexto `getContext('2d', { alpha:false })`.
3. Desenho com matemática `cover`: escala = max(cw/iw, ch/ih), centraliza, fundo sólido antes do draw (sem ghosting).
4. DPR: `Math.min(devicePixelRatio, 2)`; aparelhos fracos 1,5. Redesenhe no resize.
5. Loop único de rAF: o scroll só atualiza o índice-alvo; o rAF desenha SOMENTE se o índice mudou.
6. Mapeie: `frame = floor(p * (total-1))` com o `p` da SKILL-01.

## Armadilhas
- Desenhar dentro do handler de scroll (jank certo). Handler calcula; rAF desenha.
- RAM: largura×altura×4×quadros decodificados — 150 quadros Full HD ≈ 1 GB = Safari fecha a aba. Por isso mobile tem set próprio e menor (SKILL-28).
- Listener de scroll sem `{ passive: true }` bloqueia a rolagem.

## Critérios de aceite
- [ ] Scrub suave nos dois sentidos em iPhone real, 360–430px
- [ ] Nenhum draw quando o quadro não muda (checar via performance profiler)
- [ ] Aba sobrevive à página inteira sem reload/crash

## Caso PH
Todas as cenas do site da marca; cenas-herói da CoxinhAmor.
