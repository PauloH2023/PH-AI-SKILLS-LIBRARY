# SKILL-14 — Reveal por linhas com máscara (SplitText)
**Quando usar:** entrada de títulos editoriais — é o reveal padrão-ouro: barato na GPU, sem artefato.
**Quando NÃO usar:** textos longos (use fade simples por bloco) nem em reduced-motion (estado final direto).

## Receita
```js
const split = SplitText.create('.titulo', { type: 'lines', mask: 'lines' });
gsap.from(split.lines, { yPercent: 110, duration: 0.6, stagger: 0.08,
  ease: 'expo.out' }); // cubic-bezier(0.16, 1, 0.3, 1)
```
1. Granularidade: LINHAS = calmo/premium (padrão PH); palavras = energia; caracteres = só títulos curtos.
2. Manual sem biblioteca: cada linha em wrapper `overflow:hidden` + span `translateY(110%)→0`.
3. Timing: fragmento 400–600 ms; stagger linhas 60–100 ms, palavras 40–70 ms, caracteres 20–40 ms; reveal total ≤ ~800 ms.
4. Acessibilidade OBRIGATÓRIA: contêiner com `aria-label` = frase inteira; fragmentos com `aria-hidden="true"` (split destrói leitura e copiar/colar).

## Armadilhas
- `back.out`/elástico no reveal de linha: vira palhaçada em marca premium.
- Split antes das fontes carregarem: linhas calculadas erradas. Split depois de `document.fonts.ready` (e re-split no resize muda-largura).

## Critérios de aceite
- [ ] Reveal suave, sem blur e sem salto de layout
- [ ] Leitor de tela lê a frase uma vez, inteira
- [ ] Copiar o título copia o texto certo

## Caso PH
Títulos de todas as cenas e heroes das demos.
