# SKILL-17 — Geração fotorrealista (comida): o híbrido permitido
**Quando usar:** construir o CENÁRIO ao redor de um produto real (mesa, luz, estação, atmosfera), visualizar produto que ainda não existe, ou completar quadros de transição. 
**Quando NÃO usar:** gerar o produto-herói de comida do zero — proibido na PH Fernandes (SKILL-16): perde no teste cego, inventa ingrediente e promete o que a cozinha não entrega.

## A regra de ouro
**Divida o quadro: o que o produto É vem de captura real; onde ele VIVE pode ser construído.**

| Elemento | Fonte |
|---|---|
| Produto/embalagem/prato | Foto real (referência de tudo) |
| Mesa, luz, vapor, estação, props | Geração/edição permitida |
| Porção, ingredientes visíveis | SOMENTE os reais — nada adicionado |

## Receita
1. Comece da foto real do produto (packshot limpo) como âncora de todos os quadros.
2. Gere o cenário com a foto como referência de imagem (image-to-image), travando produto, rótulo e porção.
3. Confira quadro a quadro contra a referência: rótulo legível e correto? ingrediente que não existe? porção maior que a real? Qualquer "sim" = quadro descartado.
4. Consistência entre quadros da sequência: mesma seed/referência, mesma luz, mesma lente aparente; variação é do objeto, não do mundo.
5. Vídeo de IA para a sequência: use a foto real como primeiro E último quadro (start/end frame) para ancorar a transformação.

## Armadilhas
- Texto gerado em rótulos/embalagens vira "quase-letras" — em close, só foto real.
- Condensação e líquidos gerados têm física de videogame: em cena de bebida, filme de verdade.

## Critérios de aceite
- [ ] Teste do dono: ele reconhece o produto dele em 100% dos quadros
- [ ] Nenhum ingrediente/porção/rótulo divergente da referência real
- [ ] Sequência sem salto de luz/lente entre quadros vizinhos

## Caso PH
Cenários da CoxinhAmor ao redor dos salgados reais; ambientes das demos.
