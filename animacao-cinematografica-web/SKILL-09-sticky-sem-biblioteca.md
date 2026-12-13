# SKILL-09 — Pin com position: sticky puro (sem biblioteca)
**Quando usar:** cena simples (1 canvas ou 1 imagem que se transforma) em página que não pode carregar GSAP, ou como fallback robusto do pin.
**Quando NÃO usar:** timelines com vários elementos coreografados (vá de SKILL-06).

## Receita
```css
.cena { height: 400vh; }
.pin { position: sticky; top: 0; height: 100vh; overflow: hidden; }
```
```js
const p = Math.min(1, Math.max(0, -rect.top / (rect.height - innerHeight)));
```
1. O listener de scroll só guarda `p` (com `{ passive: true }`); um rAF consome e desenha/atualiza.
2. 400vh = 3 telas de pista; ajuste o ritmo: pista maior = filme mais lento.
3. Teste o ancestral: qualquer `overflow: hidden/auto` ou `transform` entre a cena e o body quebra o sticky.

## Armadilhas
- Ancestral com `overflow-x: hidden` no body/html (truque comum anti-scroll-horizontal) quebra sticky em alguns navegadores — prefira `overflow-x: clip`.
- Altura 100vh no mobile: use `100dvh` para não brigar com a barra de URL do Safari.

## Critérios de aceite
- [ ] Cena prende e solta sem salto em Chrome e Safari iOS
- [ ] Funciona com JS mínimo (só o cálculo de p)
- [ ] Sem scroll horizontal fantasma

## Caso PH
Cenas simples de demos; protótipos rápidos para o PH aprovar no iPhone.
