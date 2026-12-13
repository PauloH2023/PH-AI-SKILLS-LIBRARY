# SKILL-01 — Fundamentos de scrollytelling cinematográfico
**Quando usar:** ao planejar qualquer página com filme dirigido por scroll (nível CINEMATOGRÁFICO da PH Fernandes). É a skill-mãe: leia antes de todas as outras.
**Quando NÃO usar:** páginas de conteúdo/SEO puro, checkout, nível LEVE.

## A ideia em 1 frase
A rolagem vira a linha do tempo de um filme: seção alta (pista) + cena pinada + progresso 0→1 dirigindo quadros, texto e UI ao mesmo tempo.

## Receita
1. Uma transformação contínua por cena; o objeto-herói nunca sai de cena, ele se transforma (regra BEANS/MATCHA).
2. Estrutura por cena: `<section class="cena">` com altura 300–400vh + filho sticky/pin de 100vh.
3. Progresso normalizado único: `p = clamp(-rect.top / (altura - 100vh), 0, 1)` — TUDO (quadro, tipografia, parallax) lê esse mesmo `p`.
4. Escolha a técnica do filme: canvas image-sequence (padrão, SKILL-02) > vídeo scrub (SKILL-05, só cenas longas) > WebGL (SKILL-11, só 3D real).
5. UI mínima: nav transparente fixa, UM CTA pill, zero cards. A imagem é a interface.
6. Cor nasce do produto/cena, nunca de um tema genérico.
7. Antes de codar: defina por cena o pôster (fallback), o orçamento de bytes (SKILL-04) e o comportamento reduced-motion (SKILL-22).

## Armadilhas
- Dois sistemas de scroll competindo (Lenis + loop próprio) = tremida.
- Texto cobrindo o rosto/produto: texto à esquerda, zona segura definida no storyboard.
- Página inteira num HTML único gigante (a lição dos 8%): sempre arquivos separados + preload progressivo.

## Critérios de aceite
- [ ] Rolar desce E sobe o filme sem travar, em iPhone real
- [ ] Cada cena tem pôster estático funcional sem JS
- [ ] Uma transformação por cena, objeto sempre em cena

## Caso PH
Site da marca (5 cenas), demo CoxinhAmor cinematográfica.
