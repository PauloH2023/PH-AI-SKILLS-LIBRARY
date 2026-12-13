# SKILL-24 — SEO em página animada: o Google não lê pixels
**Quando usar:** qualquer página animada que precise ser encontrada (clientes locais vivem de Google).
**Quando NÃO usar:** prévia interna/demonstração com `noindex` deliberado.

## A regra única
O significado mora no HTML; a animação é uma camada por cima. Canvas/WebGL são bitmap: título, preço e link dentro deles NÃO EXISTEM para o crawler (nem para leitor de tela).

## Receita
1. Documento semântico completo renderizado no servidor/estático: 1 `<h1>`, hierarquia de `<h2>`, parágrafos e links reais `<a href>` — tudo no HTML inicial, nunca injetado no scroll (o Google não rola a página).
2. Canvas com `aria-hidden="true"` e papel decorativo; textos das cenas vivem em DOM sobre/ao lado do canvas.
3. `<title>`, description, canonical e Open Graph no `<head>` estático — nunca setados por JS depois.
4. Dados estruturados JSON-LD no HTML inicial: `LocalBusiness`/`Product`/`FAQPage` conforme o caso (para CoxinhAmor: negócio local + produtos com preço).
5. Imagens que importam como `<img alt>` fora do canvas (o pôster da cena serve: SKILL-20).
6. Fallback sem WebGL/sem JS = a página completa sem a decoração, não uma página de desculpas (é ELA que o Google pode estar lendo).

## Armadilhas
- Conteúdo que "aparece" via fetch ao rolar: invisível para indexação.
- Links por fragmento (#cena3) como única navegação: cada serviço/produto importante merece URL ou âncora com conteúdo real no documento.

## Critérios de aceite
- [ ] "Ver código-fonte" mostra toda a história da página sem executar JS
- [ ] Teste de rich results valida o JSON-LD
- [ ] PageSpeed SEO ≥ 95 com a animação ligada

## Caso PH
CoxinhAmor e clientes locais (a venda é "ser achado no Google" — SKILL de argumento comercial também).
