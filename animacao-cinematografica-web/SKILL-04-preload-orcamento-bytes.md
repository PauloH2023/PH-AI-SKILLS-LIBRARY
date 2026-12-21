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

### Download dos quadros: em paralelo, do grosso pro fino
Baixar um quadro por vez (`for … await`) paga a latência da rede em CADA pedido: no 4G simulado (150 ms de latência), 72 quadros de 1,9 MB levaram **17,9 s**. Com **6 pedidos ao mesmo tempo** e a fila na ordem grosso → fino, o mesmo filme chegou em **5,3 s** (esboço útil em 2,2 s):
```js
const fila = [n - 1], visto = new Set([0, n - 1]);      // o 1º já veio (pôster); o último cedo
for (const passo of [8, 4, 2, 1])
  for (let i = 0; i < n; i += passo) if (!visto.has(i)) { visto.add(i); fila.push(i); }
const operario = async () => { while (fila.length) await baixar(fila.shift()); };
for (let k = 0; k < 6; k++) operario();
```
Do grosso pro fino garante que, em qualquer ponto da rolagem, já exista um quadro perto (o desenho usa o quadro aberto mais próximo do alvo). Guarde os arquivos comprimidos (Blob) e decodifique só a janela da SKILL-28.

## Armadilhas
- Preload de tudo no `<head>`: compete com o LCP e mata a primeira pintura.
- Lotes grandes demais (> 30) estrangulam a decodificação no mobile.
- Fila sequencial (um quadro por vez): no 4G a latência soma — 72 × 150 ms ≈ 11 s só de espera, antes de contar a banda.

## Critérios de aceite
- [ ] Cena 1 interativa sem esperar cenas 2+
- [ ] Rede em 4G simulado: nenhum pico de bloqueio > 300 ms na thread principal
- [ ] Save-Data ligado → modo imagem única confirmado
- [ ] Sequência inteira chega no 4G simulado em poucos segundos (medir: tempo até o último quadro) e sem pedido repetido

## Caso PH
Site da marca (5 cenas) e CoxinhAmor. Filme 1→2 da demo Patinhas (21/12/2026): 17,9 s → 5,3 s no 4G com 6 em paralelo, grosso pro fino; primeira tela 265 KB, nenhum quadro antes do load.
