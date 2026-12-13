# SKILL-08 — CSS scroll-driven animations (animation-timeline, sem JS)
**Quando usar:** reveals, parallax leve, barras de progresso e microcenas do nível ASSINATURA — zero biblioteca, roda no compositor. Baseline desde out/2026 (Chrome/Edge 115+, Safari 26+, Firefox 159+).
**Quando NÃO usar:** como único motor de cena pinada complexa (use GSAP); nem sem fallback para iOS < 26.

## Receita
```css
.reveal { /* estado FINAL é o padrão: sem suporte, o conteúdo aparece */ }
@supports (animation-timeline: view()) {
  .reveal {
    animation: subir linear both;
    animation-timeline: view();          /* DEPOIS do shorthand! */
    animation-range: entry 0% entry 100%;
  }
}
@keyframes subir { from { opacity: 0; transform: translateY(24px); } }
```
1. Progresso da página: `animation-timeline: scroll(root block)` (barra de leitura, header que encolhe).
2. Fallback para quem não suporta: IntersectionObserver adiciona classe com a MESMA animação em transição.
3. A sintaxe antiga `@scroll-timeline` foi removida da spec — não ressuscite código de 2021.

## Armadilhas
- Declarar `animation-timeline` ANTES do shorthand `animation`: o shorthand reseta para `auto` e nada anda (bug nº 1 do tema).
- Estado inicial invisível fora do `@supports`: quem não suporta vê página vazia.

## Critérios de aceite
- [ ] Funciona com JS desligado nos navegadores com suporte
- [ ] Sem suporte (Firefox antigo/iOS < 26): conteúdo visível e digno via fallback
- [ ] Nenhuma animação fora de `transform`/`opacity`

## Caso PH
Padrão das demos nível ASSINATURA (Barbearia, Pet Shop) e microcenas do site.
