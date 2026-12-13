# SKILL-04 — Preload progressivo e orçamento de bytes
**Quando usar:** em toda página com 2+ cenas de sequência. É o que separa "impacto máximo, espera mínima" de tela de loading infinita.
**Quando NÃO usar:** página de cena única leve (< 2 MB total).

## Orçamentos (teto, não meta)
| Item | Teto |
|---|---|
| Cena 1 (hero) | preload total antes do 1º scroll |
| Cena desktop | 3–5 MB |
| Cena mobile | ≤ 2,5 MB |
| Página inteira (todas as cenas) | ≤ 15 MB, carregado progressivamente |
| JS de animação (GSAP+Lenis) | ~60 KB gzip |

## Receita
1. Preload SOMENTE da cena 1 (+ pôsteres de todas as cenas, que são leves).
2. Demais cenas: IntersectionObserver a ~150vh de distância dispara o preload em lotes de 15–20 imagens (`new Image()`), sem bloquear.
3. Prioridade gaussiana (técnica Scrollsequence): se o usuário pular, priorize os quadros próximos da posição atual do scroll, não a ordem 0→N.
4. Respeite `navigator.connection.saveData` e `effectiveType` 2g/3g: sirva a imagem única de fallback por cena (SKILL-21).
5. CDN/host com cache agressivo e HTTP/2+; quadros são imutáveis — nomeie com hash ou versão.

## Armadilhas
- Preload de tudo no `<head>`: compete com o LCP e mata a primeira pintura.
- Lotes grandes demais (> 30) estrangulam a decodificação no mobile.

## Critérios de aceite
- [ ] Cena 1 interativa sem esperar cenas 2+
- [ ] Rede em 4G simulado: nenhum pico de bloqueio > 300 ms na thread principal
- [ ] Save-Data ligado → modo imagem única confirmado

## Caso PH
Site da marca (5 cenas) e CoxinhAmor.
