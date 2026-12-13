# SKILL-22 — Acessibilidade de movimento e prefers-reduced-motion
**Quando usar:** em todo projeto com qualquer animação. Distúrbios vestibulares afetam ~35% dos adultos acima de 40 anos — parallax e zoom podem causar tontura e náusea reais.
**Quando NÃO usar:** nunca é opcional. É também requisito WCAG (2.2.2 nível A; 2.3.3 AAA nomeia animações por interação).

## O padrão moderno: opt-in
O CSS base é PARADO. O movimento entra dentro de `@media (prefers-reduced-motion: no-preference)`. Inverter (animar tudo e tentar desligar no `reduce`) sempre deixa algo ligado.

## Receita
1. No modo reduzido, por cena cinematográfica: mostrar o quadro-chave (pôster) + crossfade de opacidade ≤ 200 ms entre estados; scroll 100% nativo (sem Lenis); sem pin longo — a pista de 400vh vira seção normal com a imagem.
2. Rede de segurança para código de terceiros:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important; transition-duration: 0.01ms !important;
    scroll-behavior: auto !important; }
}
```
(0.01ms, não 0: animações ainda terminam e disparam seus eventos.)
3. Limites seguros MESMO no modo normal: deslocamentos decorativos ≤ min(24px, 3vh); parallax com razão ≥ 0,85; escala entre 0,97–1,03 em feedback; nada de rotação contínua; nunca mover o viewport inteiro (use crossfade); ≤ 3 flashes/s (WCAG 2.3.1).
4. Movimento automático > 5 s precisa de pausa (WCAG 2.2.2) — no nosso caso o scroll é do usuário, mas loops ambientes (vapor, brilho) entram nessa regra.
5. Ouça a mudança em runtime: `matchMedia(...).addEventListener('change', ...)` — quem liga o modo reduzido com a página aberta vê a página acalmar sem reload.

## Armadilhas
- Remover TODA transição no reduzido (saltos secos também desorientam): mantenha fades curtos de opacidade.
- Aplicar reduced-motion só em "algumas" animações: a que sobrar é a que faz mal.

## Critérios de aceite
- [ ] Com Reduce Motion ligado no iOS: página completa, calma, sem pin nem sequência
- [ ] Nenhum conteúdo depende da animação para ser lido
- [ ] Teste de flashes: nenhum elemento pisca ≥ 3×/s

## Caso PH
Obrigatório em site, demos e clientes (inclusive SAPATOSA e LYRA).
