# SKILL-30 — UI mínima sobre o filme: nav transparente e CTA pill
**Quando usar:** interface de qualquer página cinematográfica (o padrão visual dos vídeos de referência).
**Quando NÃO usar:** áreas utilitárias (catálogo, carrinho, formulários) — lá a UI é densa e funcional (SKILL-23).

## O padrão
- Nav fixa transparente: logo/monograma à esquerda ou centro, links mínimos, ícones de linha fina. Sem fundo, sem caixa, sem sombra — a imagem é a interface.
- UM CTA pill por cena (botão arredondado, cor da marca), sempre o mesmo destino (WhatsApp/ação principal).
- Texto e UI em DOM sobre o canvas (SKILL-24), com véu de contraste localizado quando a foto pede.

## Receita
1. Nav com `mix-blend-mode: difference` ou troca de tema por cena (claro/escuro conforme o fundo) — nunca uma barra sólida "para garantir".
2. CTA pill: altura ≥ 44px (alvo de toque), label curto de ação ("Pedir no WhatsApp", "Falar comigo"), posição consistente entre cenas.
3. Indicador de progresso de scroll discreto (linha fina ou monograma que se preenche) — orienta sem poluir.
4. Ao abrir menu/carrinho: a UI utilitária assume (fundo sólido, foco preso, ESC fecha) e o filme pausa.

## Armadilhas
- Ícones e links pequenos demais "pela elegância": alvo de toque < 44px no mobile é erro, não estilo.
- Dois CTAs competindo na mesma cena: um manda, o outro some.

## Critérios de aceite
- [ ] Nav legível em TODAS as cenas (clara e escura) sem barra sólida
- [ ] Um único CTA primário por cena, ≥ 44px
- [ ] Menu abre/fecha sem quebrar pin nem scroll

## Caso PH
Site da marca (monograma + pill "Falar comigo"), CoxinhAmor (pill de pedido).
