# SKILL-07 — Lenis: scroll suave sincronizado (um loop só)
**Quando usar:** sempre que houver ScrollTrigger e a página pedir o deslize "de manteiga" dos sites premiados.
**Quando NÃO usar:** nível LEVE sem pin/scrub; e nunca junto com outro smooth-scroll (dois sistemas = guerra).

## Receita
```js
import Lenis from 'lenis';
const lenis = new Lenis({ lerp: 0.1, wheelMultiplier: 1, touchMultiplier: 2 });
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => lenis.raf(time * 1000)); // ticker dá SEGUNDOS; Lenis quer ms
gsap.ticker.lagSmoothing(0);
```
1. UM loop só: o ticker do GSAP dirige o Lenis. Loop rAF próprio do Lenis competindo = pinned tremendo 1 quadro.
2. Toque: avalie `smoothTouch: false` em cenas de canvas pesadas (o scroll nativo do dedo costuma scrub melhor no iOS).
3. Âncoras e modais: use `lenis.scrollTo()` e `lenis.stop()/start()` (ex.: carrinho aberto — SKILL-23).
4. Destrua ao desmontar: `lenis.destroy()` + remover o callback do ticker.

## Armadilhas
- `scrollerProxy` com Lenis: NÃO (Lenis rola o documento de verdade; proxy é receita do Locomotive).
- Esquecer o `× 1000` — Lenis anda 1000× devagar e o bug parece "lerdo sem motivo".

## Critérios de aceite
- [ ] Roda do mouse e trackpad: deslize contínuo, sem tremida em pins
- [ ] Âncora do menu chega ao destino certo com o pin ativo
- [ ] Modal aberto trava o scroll do fundo

## Caso PH
Site da marca, CoxinhAmor e qualquer demo CINEMATOGRÁFICA.
