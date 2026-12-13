# SKILL-15 — Transições entre cenas (o filme não pode ter "cortes secos")
**Quando usar:** costurar cena N → N+1 no scrollytelling cinematográfico.
**Quando NÃO usar:** entre seções comuns de uma landing ASSINATURA (reveal simples basta).

## O princípio (dos vídeos de referência)
O objeto se transforma; o mundo não "pula". Cada transição nasce do último estado da cena anterior: a xícara que enche vira o fundo da próxima; a folha explode em pó e o pó vira a tigela.

## Receita
1. Planeje no storyboard o QUADRO-PONTE: último quadro da cena N e primeiro da N+1 compartilham cor dominante, posição do objeto ou direção de movimento.
2. Técnicas, da mais barata à mais rica:
   - Crossfade de canvas sobreposto nos 10% finais/iniciais das pistas.
   - Continuidade de cor: fundo CSS da página interpola entre as paletas das cenas (scrub na timeline-mestra).
   - Objeto contínuo: mesma sequência renderizada atravessando a fronteira (1 filme só, 2 textos).
   - Máscara/wipe com clip-path seguindo a direção do movimento.
3. Timeline-mestra: uma timeline GSAP acima das cenas coordena fundo global, nav e progresso; as timelines de cena cuidam do interno.
4. Se a transição perfeita custar caro demais, corte no MOVIMENTO (match-on-action): o gesto continua, o plano muda — cinema faz isso há 100 anos.

## Armadilhas
- Fade para preto entre toda cena (cara de slideshow de casamento).
- Duas cenas pinadas disputando o mesmo trecho de scroll: fronteiras se calculam na timeline-mestra, não por tentativa.

## Critérios de aceite
- [ ] Rolagem contínua sem nenhum "solavanco de página" entre cenas
- [ ] Cor de fundo nunca pisca para o fundo padrão do body
- [ ] Transição funciona igual rolando para cima

## Caso PH
Site da marca (monograma → LYRA → globo) e CoxinhAmor (produto → preparo → mesa).
