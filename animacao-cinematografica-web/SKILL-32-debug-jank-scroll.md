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

### Antes de medir: o navegador de teste está a 60 fps?
Navegador automatizado (Playwright/MCP) com a janela atrás de outra ou minimizada **desacelera o requestAnimationFrame para ~2 quadros por segundo**. Tudo que depende de rAF (ScrollTrigger, desenho do canvas, transições CSS) parece travado, aos saltos ou atrasado — e é falso positivo. Caso real: o filme parecia pular de 18 em 18 quadros e o palco não apagava; com a aba ativa, atraso 0 e salto máximo de 1 quadro.
Primeiro passo de todo QA automatizado — conte os quadros por segundo e, se vierem baixos, ative a aba:
```js
const fps = await page.evaluate(async () => { let n = 0; const t0 = performance.now();
  await new Promise(ok => { const f = () => { n++; performance.now() - t0 < 1000 ? requestAnimationFrame(f) : ok(); }; requestAnimationFrame(f); });
  return n; });                                   // ~2 = aba desacelerada; ~60 = ok
await page.bringToFront();
const cdp = await page.context().newCDPSession(page);
await cdp.send('Emulation.setFocusEmulationEnabled', { enabled: true });
```
Não confie em medida de rolagem/animação feita antes desse número dar ~60.

## Armadilhas
- Otimizar o que o profiler não apontou (a causa nº 1 de "otimizei e continuou travando").
- Testar o conserto só no desktop: todo fix se prova no aparelho do SKILL-25.
- Diagnosticar "jank" em navegador automatizado com a aba em segundo plano (rAF a ~2 fps) — conferir os fps antes (seção acima).

## Critérios de aceite
- [ ] Medidas automatizadas feitas com o rAF a ~60 fps (número registrado)
- [ ] Causa nomeada e registrada (qual dos 6 ramos) antes do fix
- [ ] Mesma gravação de profiler, antes e depois, mostrando a melhora
- [ ] QA real refeito após o fix

## Caso PH
Ferramenta oficial de resgate de qualquer cena (foi o que faltou na versão de 8%). QA do filme 1→2 da Patinhas (21/12/2026): a aba do teste estava a 2 fps e simulou travamento que não existia.
