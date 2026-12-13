# SKILL-06 — GSAP ScrollTrigger: pin, scrub e timelines de cena
**Quando usar:** motor de qualquer cena cinematográfica (pin + scrub + tipografia na mesma timeline). GSAP 3.13+ é 100% gratuito, inclusive comercial.
**Quando NÃO usar:** reveals simples bastam CSS nativo (SKILL-08) ou IntersectionObserver.

## Receita
1. `gsap.registerPlugin(ScrollTrigger)` uma única vez.
2. Uma timeline por cena:
```js
gsap.timeline({ scrollTrigger: {
  trigger: '.cena', start: 'top top', end: '+=3000',
  pin: true, scrub: 1, anticipatePin: 1, invalidateOnRefresh: true }});
```
3. Com scrub, tweens com `ease: 'none'` — o amaciamento vem do número do scrub (0,5 absorve a roda do mouse; 1 dá mais "peso de filme").
4. Na mesma timeline: quadros do canvas (via onUpdate/proxy), texto entrando (0–20%) e saindo (80–100%), parallax interno.
5. `ScrollTrigger.refresh()` depois de `document.fonts.ready` e do carregamento das imagens.
6. SPA/navegação: `ScrollTrigger.getAll().forEach(t => t.kill())` ao desmontar — trigger vazado = site mais lento a cada página.

## Armadilhas
- `markers: true` esquecido em produção.
- Pin dentro de contêiner com `transform` no ancestral (quebra o fixed do pin).
- Medir start/end em px fixos sem `invalidateOnRefresh` em telas que mudam (mobile portrait/landscape).

## Critérios de aceite
- [ ] Pin sem flash de 1 quadro (anticipatePin) e sem salto ao liberar
- [ ] Texto e filme sincronizados na mesma timeline
- [ ] Zero triggers vivos após sair da página (SPA)

## Caso PH
Motor oficial do site da marca e da CoxinhAmor.
