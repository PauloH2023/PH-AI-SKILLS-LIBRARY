# SKILL-31 — Seção horizontal dirigida por scroll vertical
**Quando usar:** galeria/carrossel de produtos ou linha do tempo que anda de lado enquanto o usuário rola para baixo (ótimo para "mais vendidos" e portfólio).
**Quando NÃO usar:** em listas que o usuário precisa escanear rápido (catálogo de compra fica vertical — SKILL-23) nem no reduced-motion (vira grade vertical).

## Receita
```js
const track = document.querySelector('.h-track');
const total = track.scrollWidth - innerWidth;
gsap.to(track, { x: -total, ease: 'none',
  scrollTrigger: { trigger: '.h-cena', start: 'top top',
    end: () => '+=' + total, pin: true, scrub: 0.5,
    invalidateOnRefresh: true }});
```
1. A pista vertical = largura excedente do trilho (end dinâmico, nunca px chumbado).
2. Painéis com largura intencional (70–85vw no mobile) e respiro: o próximo painel espiando na borda convida o gesto.
3. Progresso da seção (barra ou contador "2/6") para o usuário não se sentir preso.

## Armadilhas
- Trilho com imagens sem dimensão reservada: `invalidateOnRefresh` não salva CLS durante o load — reserve aspect-ratio.
- Pin horizontal + carrinho/drawer abertos: pare o Lenis e o trigger (SKILL-23).

## Critérios de aceite
- [ ] Fim do trilho coincide com o fim do pin (sem trecho morto)
- [ ] Rolagem reversa devolve os painéis sem pulo
- [ ] Reduced-motion: painéis empilhados e roláveis normalmente

## Caso PH
Vitrine de demos no site da marca; "mais vendidos" da CoxinhAmor (se o storyboard pedir).
