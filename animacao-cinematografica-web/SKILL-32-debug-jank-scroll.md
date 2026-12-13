# SKILL-32 — Diagnóstico de travamento (jank) em páginas de scroll
**Quando usar:** quando "está travando" — antes de chutar soluções. Sintoma sem diagnóstico vira retrabalho.
**Quando NÃO usar:** como substituto dos orçamentos (SKILL-19): debug apaga incêndio, orçamento evita.

## Árvore de diagnóstico (nesta ordem)
1. **É rede?** Quadros chegando durante o scrub (aba Network: requests de WebP no meio da rolagem) → preload/janela errados (SKILL-04).
2. **É memória?** Aba recarrega ou fps degrada ao longo da página → RAM de quadros (SKILL-28) ou contexto WebGL vazando (SKILL-12).
3. **É thread principal?** Performance profiler durante o scrub: long tasks > 50 ms; `getBoundingClientRect` em loop; handlers sem passive; dois loops de scroll (SKILL-07).
4. **É paint?** Animação de propriedade cara (filter, box-shadow grande, background-position) em elemento de tela cheia → troque por transform/opacity.
5. **É o vídeo?** Sintomas da SKILL-05: GOP largo, seeks empilhados, falta de byte-range.
6. **É fonte/layout?** Cena "pula" ao carregar: fontes tardias sem refresh do ScrollTrigger, imagens sem dimensão (CLS).

## Receita de medição
- Chrome DevTools Performance com CPU 4–6× throttling + Fast 4G; grave 5 s de scrub e leia os long tasks.
- No aparelho real: rolagem cronometrada por cena + contagem de "engasgos" percebidos (o fps meter mente menos que a memória do testador).
- Um suspeito por vez: desative metade dos sistemas (Lenis, WebGL, sequência) e meça — bisseção, não palpite.

## Armadilhas
- Otimizar o que o profiler não apontou (a causa nº 1 de "otimizei e continuou travando").
- Testar o conserto só no desktop: todo fix se prova no aparelho do SKILL-25.

## Critérios de aceite
- [ ] Causa nomeada e registrada (qual dos 6 ramos) antes do fix
- [ ] Mesma gravação de profiler, antes e depois, mostrando a melhora
- [ ] QA real refeito após o fix

## Caso PH
Ferramenta oficial de resgate de qualquer cena (foi o que faltou na versão de 8%).
