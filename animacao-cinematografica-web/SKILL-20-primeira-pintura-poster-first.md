# SKILL-20 — Primeira pintura < 1s: estratégia poster-first
**Quando usar:** hero de qualquer página animada. É a implementação do "espera mínima".
**Quando NÃO usar:** nunca pule: hero sem pôster = tela vazia = visitante perdido.

## Receita
1. O pôster (quadro 1 da cena, AVIF/WebP) entra no HTML como `<img fetchpriority="high">` ou fundo com `<link rel="preload" as="image" fetchpriority="high">` — NUNCA `loading="lazy"` no LCP, nunca descoberto só via JS.
2. O canvas nasce POR CIMA do pôster já pintado: quando o quadro 1 da sequência decodifica, ele assume sem piscar (mesma imagem, mesma posição).
3. Casca leve inline: CSS crítico no `<head>` (layout do hero, tipografia, cor de fundo da cena) — a página "parece pronta" antes de qualquer JS.
4. Cor de fundo do body = cor dominante da cena 1 (nada de flash branco).
5. Ordem de rede: HTML → CSS crítico → pôster → fonte do título → JS de animação → quadros da cena 1 → resto progressivo (SKILL-04).

## Armadilhas
- Preload de quadros competindo com o pôster: o pôster ganha sempre (ele É o quadro 1 em peso menor).
- Esconder o hero com `opacity: 0` até "tudo carregar": transforma espera em invisibilidade — proibido.

## Critérios de aceite
- [ ] Em 4G simulado, hero reconhecível (pôster + título) em < 1 s
- [ ] Transição pôster → canvas sem salto nem flash
- [ ] Com JS desabilitado, o hero continua completo (pôster + texto)

## Caso PH
Hero do site da marca e de todas as demos.
