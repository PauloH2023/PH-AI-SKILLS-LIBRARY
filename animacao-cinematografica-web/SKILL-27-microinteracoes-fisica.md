# SKILL-27 — Microinterações e física de movimento realista
**Quando usar:** botões, drawers, toggles, feedback de carrinho, hovers — o acabamento que separa "site de sobrinho" de produto.
**Quando NÃO usar:** para disfarçar lentidão real (animar um loading de 3 s não o torna rápido).

## Física, não curvas prontas
Bézier fixo ignora a velocidade do gesto (robótico). Springs carregam massa e momento:
- Parâmetros de bolso: stiffness 170–300, damping 20–30, mass ~1. ζ<1 = overshoot sutil; ζ=1 = pouso mais rápido sem passar do ponto.
- CSS puro: a função `linear()` amostra qualquer curva, inclusive bounce de spring (amplo desde Safari 17.4).
- Entrar = ease-out (`cubic-bezier(0,0,0.2,1)` / expo `0.16,1,0.3,1`); sair = ease-in; linear só para loops contínuos (spinner, progresso).

## Receita
1. Press de botão: `scale 0.97` em < 100 ms no toque; volta com spring ao soltar.
2. Feedback de sistema em 50–150 ms; ação do usuário respondida em 150–300 ms no máximo.
3. Stagger de listas: 30–50 ms entre itens, teto no 6º — o resto entra junto.
4. Antecipação: recuo de 1–2 px antes do movimento principal vende peso (drawer, card que "respira" antes de abrir).
5. Follow-through: elementos filhos chegam um instante depois do pai (o preço depois do card, o ícone depois do botão).

## Armadilhas
- Elástico/back em tudo: uma marca premium usa overshoot raro e pequeno (1–4%).
- Animação em `height` para abrir/fechar: use transform/FLIP ou grid-template-rows com consciência do custo.

## Critérios de aceite
- [ ] Todo toque tem resposta visual em < 100 ms
- [ ] Nenhuma microinteração usa easing linear nem dura > 400 ms
- [ ] No reduced-motion, microinterações viram fades ≤ 150 ms

## Caso PH
Botões pill, carrinho da CoxinhAmor, menus e cards de todas as demos.
