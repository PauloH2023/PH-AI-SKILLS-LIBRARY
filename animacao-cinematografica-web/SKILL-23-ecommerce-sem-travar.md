# SKILL-23 — E-commerce/carrinho convivendo com a animação
**Quando usar:** landing com catálogo e carrinho sobre a experiência animada (caso CoxinhAmor: carrinho → pedido no WhatsApp).
**Quando NÃO usar:** checkout com pagamento real dentro da página cinematográfica — pagamento mora numa página rápida e sem pin (confiança e conversão).

## Regras de convivência
1. A animação é o PALCO; a compra é DOM comum, rápido e sempre alcançável: botão de carrinho fixo (com contador), catálogo em HTML real (preço em texto — SKILL-24), zero preço "desenhado" em canvas.
2. Abrir o carrinho = `lenis.stop()` + travar o scroll do fundo; fechar = `lenis.start()`. ScrollTrigger não se move enquanto o drawer está aberto.
3. Cenas pausam fora da viewport (IntersectionObserver pausa rAF/canvas): a CPU fica livre para a interação de compra.
4. Adicionar ao carrinho: microfeedback com spring (SKILL-27) no botão e no ícone — nunca uma cena nova.
5. Fechar pedido (WhatsApp): monte a mensagem com itens, quantidades e total a partir do estado do carrinho; link `wa.me` com texto codificado. Sem backend, sem promessa de pagamento online.

## Armadilhas
- Catálogo dentro da sequência de quadros: preço ilegível, não indexável, impossível de atualizar sem re-renderizar o filme.
- Pin prendendo a tela quando o usuário quer comprar: toda cena cinematográfica fica ANTES da seção de catálogo/compra, nunca depois nem por cima.

## Critérios de aceite
- [ ] Do primeiro scroll ao pedido enviado: nenhum passo exige esperar animação
- [ ] Carrinho abre/fecha sem pulo de scroll e sem fundo rolando
- [ ] Total do carrinho confere com a soma dos itens (teste manual com 3 produtos)

## Caso PH
CoxinhAmor (catálogo real + WhatsApp), futuras lojas demo.
