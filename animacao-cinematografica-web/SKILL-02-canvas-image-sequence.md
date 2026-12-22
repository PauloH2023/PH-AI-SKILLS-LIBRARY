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

## Variação "contain" (o protagonista inteiro na tela)
Quando o personagem não pode ser cortado (patas, cauda), desenhe com `contain`: escala = min(cw/iw, ch/ih), alinhado embaixo. Sobra uma faixa (em cima no celular em pé, do lado quando deitado). **Não pinte a sobra com cor sólida**: o fundo do quadro quase nunca é liso (vinheta, degradê) e a emenda aparece. Também não estique 1–2 px da borda: o granulado vira listras.
Receita que funcionou: reduza a borda do próprio quadro a 16 tons num canvas auxiliar e estique esse canvas pequeno sobre a sobra:
```js
const borda = document.createElement('canvas'), b = borda.getContext('2d');
function esticar(q, sx, sy, sw, sh, bw, bh, x, y, w, h) {
  borda.width = bw; borda.height = bh; b.drawImage(q, sx, sy, sw, sh, 0, 0, bw, bh);
  ctx.imageSmoothingEnabled = true; ctx.drawImage(borda, 0, 0, bw, bh, x, y, w, h);
}
// em pé, sobra em cima (dy > 0): faixa de 10 px do topo do quadro → 16×1
esticar(q, 0, 2, q.width, 10, 16, 1, dx, 0, dw, dy + 1);
// deitado, sobra do lado (dx > 0): coluna de 10 px da borda → 1×16
esticar(q, 2, 0, 10, q.height, 1, 16, 0, 0, dx + 1, tela.height);
```
Resultado: degradê liso, sem faixa nem listra; custo desprezível (canvas de 16 px).

## Armadilhas
- Desenhar dentro do handler de scroll (jank certo). Handler calcula; rAF desenha.
- RAM: largura×altura×4×quadros decodificados — 150 quadros Full HD ≈ 1 GB = Safari fecha a aba. Por isso mobile tem set próprio e menor (SKILL-28).
- Listener de scroll sem `{ passive: true }` bloqueia a rolagem.

## Critérios de aceite
- [ ] Scrub suave nos dois sentidos em iPhone real, 360–430px
- [ ] Nenhum draw quando o quadro não muda (checar via performance profiler)
- [ ] Aba sobrevive à página inteira sem reload/crash

- [ ] Sobra da tela (variação contain) sem faixa de outro tom nem listra — conferir em foto de tela ampliada

## Caso PH
Todas as cenas do site da marca; cenas-herói da CoxinhAmor. Variação contain: filme 1→2 da demo Patinhas (21/12/2026) — cor sólida do canto deu faixa; 2 px esticados deram listras; borda reduzida a 16 tons resolveu.
