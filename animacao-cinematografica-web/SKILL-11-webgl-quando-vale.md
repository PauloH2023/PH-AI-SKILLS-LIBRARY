# SKILL-11 — WebGL/shaders: quando vale o custo
**Quando usar:** 3D real girável/configurável, transições de imagem com distorção/líquido/RGB-split, partículas aos milhares, pós-processamento. Ex.: globo holográfico do Nexus.
**Quando NÃO usar:** gradiente, hover, parallax simples, hero de página de conversão/checkout, público de Android intermediário sem tier reduzido. WebGL é custo, não credencial.

## O custo (saiba antes de decidir)
Three.js ≈ 180 KB gzip + 50–150 ms de TBT no mobile + loop de GPU contínuo (bateria e calor) + canvas em branco até inicializar (200–400 ms em rede boa; segundos em 3G/4G fraco).

## Receita (se valer)
1. Ferramenta mínima para o efeito: shader plane → OGL/Curtains; 3D completo → Three.js; nunca importe Three para um gradiente.
2. Lazy-init: `import()` dinâmico quando a cena está a ~100vh de distância; nunca no bundle inicial se estiver abaixo da dobra.
3. DPR: `Math.min(devicePixelRatio, 1.5)` no mobile, 2 no desktop. `powerPreference: 'low-power'` no mobile.
4. Orçamento: draw calls < 100; texturas bem abaixo de 100 MB de GPU; assets do hero ≤ 3 MB.
5. Scroll dirige uniform/câmera via ScrollTrigger scrub — nunca um segundo listener de scroll.
6. Toda cena nasce com a vida sem WebGL desenhada (SKILL-12).

## Armadilhas
- Renderizar a 3× "porque a tela é retina": é a causa nº 1 de cena 3D travando em aparelho real.
- Loop rodando fora da tela: pause com IntersectionObserver.
- Vazamento de contexto/renderer em SPA: dispose de geometria, material, textura e renderer ao sair.

## Critérios de aceite
- [ ] Cena roda ≥ 50 fps em Android intermediário real
- [ ] Telefone não esquenta perceptivelmente em 2 min de página
- [ ] Com WebGL desabilitado, a página continua completa (SKILL-12)

## Caso PH
Cena do Nexus (globo) no site da marca — e só.
