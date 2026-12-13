# SKILL-03 — Pipeline de assets: vídeo → quadros WebP/AVIF (FFmpeg)
**Quando usar:** ao transformar filmagem/render/vídeo de IA na sequência que a SKILL-02 consome.
**Quando NÃO usar:** assets já entregues como sequência pronta e otimizada.

## Receita
1. Extraia com fps calculado pelo orçamento: filme de 4 s a 30 fps = 120 quadros. Alvo: ~30 quadros por 100vh de pista.
   `ffmpeg -i filme.mp4 -vf "fps=30,scale=1440:-2" quadros/f%04d.png`
2. Gere DOIS sets: desktop (1440–1920px) e mobile (960px, metade dos quadros: `-vf "fps=15,..."` ou selecione 1 a cada 2).
3. Converta: `cwebp -q 70` (alvo 30–60 KB/quadro) ou AVIF `avifenc -q 55 -s 6` onde o ganho compensar o tempo de encode.
4. Nomeie com zero-padding (`f0001.webp`) e gere um `manifest.json` por cena: total, dimensões, peso total.
5. Extraia também o PÔSTER (quadro 1 e o quadro-chave do meio) em AVIF/WebP para a SKILL-20.

## Armadilhas
- Qualidade 90+ "para não perder nada": dobra o peso sem ganho visível em tela de celular.
- Set único desktop servido ao mobile = 3–5× bytes e RAM estourada.
- Esquecer o áudio: sequência não tem áudio; remova na origem (`-an`).

## Critérios de aceite
- [ ] Peso total por cena: 3–5 MB desktop, ≤ 2,5 MB mobile
- [ ] Manifest confere com os arquivos em disco
- [ ] Pôsteres gerados para todas as cenas

## Caso PH
Pipeline padrão de todas as cenas (site, CoxinhAmor, demos futuras).
