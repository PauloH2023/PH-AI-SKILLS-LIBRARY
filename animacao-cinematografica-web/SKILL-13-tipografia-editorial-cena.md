# SKILL-13 — Tipografia editorial em cena (o padrão BEANS/MATCHA)
**Quando usar:** títulos e textos das cenas cinematográficas e dos heroes ASSINATURA.
**Quando NÃO usar:** corpo de texto longo, formulários, catálogo (leitura manda parar de se mexer).

## O sistema
- Display: serifa editorial (PH: Fraunces), caixa-alta, gigante (clamp 3–6rem), à esquerda, tracking -0,02em, line-height 1,05–1,15.
- Apoio: sans fina (PH: Manrope), 1 parágrafo curto, 1 CTA pill. Só isso por cena.
- Texto PINADO: quem se move é o fundo; o texto entra, segura e sai em janelas do progresso da cena (entra p 0,0–0,2; sai p 0,8–1,0) na MESMA timeline do filme.
- Zona segura: mapa de onde está o rosto/produto em cada quadro-chave — o texto nunca cobre o herói da cena.

## Receita
1. Acerte a tipografia PARADA primeiro (tamanho, quebra de linha manual, contraste sobre a foto). Movimento não salva tipografia ruim.
2. Quebre o título em linhas intencionais no HTML (não deixe o navegador decidir a quebra no mobile).
3. Reveal por linhas com máscara (SKILL-14).
4. Contraste: véu/gradiente localizado atrás do texto ou sombra suave — nunca caixa sólida (mata o cinema).

## Armadilhas
- Título embutido DENTRO dos quadros do filme: some do SEO, do leitor de tela e da tradução (SKILL-24). Título é DOM.
- Fonte display carregando tarde e trocando a quebra de linha no meio da cena: preload da fonte + `document.fonts.ready` antes do refresh do ScrollTrigger.

## Critérios de aceite
- [ ] Título legível em todos os quadros-chave da cena (revisar 5 frames)
- [ ] Nenhum quadro com texto sobre rosto/produto-herói
- [ ] Sem troca de quebra de linha após o load das fontes

## Caso PH
Todas as cenas do site (Fraunces + Manrope, marinho/dourado) e CoxinhAmor (paleta da marca).
