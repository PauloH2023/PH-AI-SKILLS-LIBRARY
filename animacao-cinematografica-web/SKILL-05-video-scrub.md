# SKILL-05 — Scrub de vídeo: quando usar e como não travar
**Quando usar:** cena longa (> 10 s), filme que já existe só em vídeo, ou protótipo rápido. Fora isso, prefira SKILL-02.
**Quando NÃO usar:** hero principal em mobile (o iOS é o pior caso), cenas curtas, quando há set de quadros disponível.

## Por que trava (entenda antes de codar)
`currentTime` é um pedido, não uma ordem: o decoder volta ao keyframe anterior e decodifica o caminho. Medição real: seek mediano 32 ms (GOP padrão) × 3 ms (keyframe por quadro). Scroll para cima é o pior caso.

## Receita
1. Re-encode para scrub: `ffmpeg -i in.mp4 -an -c:v libx264 -g 1 -keyint_min 1 -sc_threshold 0 -crf 24 -pix_fmt yuv420p out.mp4` (aceite o arquivo maior; teto ~2 MB por trecho).
2. `<video muted playsinline preload="auto" poster="...">` — sem esses atributos o iOS nem tenta.
3. NUNCA anime `currentTime` direto: GSAP anima um objeto-proxy; um rAF faz NO MÁXIMO 1 seek por vez, com flag de pendência no evento `seeked` e tolerância de ~33–40 ms.
4. iOS: no primeiro `touchstart`/`scroll`, chame `video.play()` e `pause()` em seguida para destravar o pipeline; só scrub após `readyState >= 2`.
5. Sirva de host com byte-range; se não houver, fetch → Blob → `URL.createObjectURL` (elimina a dependência).

## Armadilhas
- Seek a cada evento de scroll: fila de seeks = congelamento em flick rápido (só reproduz em aparelho real!).
- Vídeo "não sai do quadro 1": quase sempre é falta de byte-range no servidor (seekable [0,0]).

## Critérios de aceite
- [ ] Flick rápido para baixo e para cima em iPhone real sem congelar > 200 ms
- [ ] Primeiro quadro pinta a partir do pôster, sem retângulo preto
- [ ] Sem áudio, sem controles visíveis

## Caso PH
Reservado a cenas longas futuras; não é o padrão da marca.
