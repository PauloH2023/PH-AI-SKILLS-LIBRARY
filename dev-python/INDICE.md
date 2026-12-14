# Pacote — Desenvolvimento Python (PH Fernandes)

Pacote criado em 14/12/2026 a pedido do PH, **somente a partir de fontes
públicas e oficiais** (documentação oficial em docs.python.org,
flask.palletsprojects.com, docs.djangoproject.com, kivy.org,
docs.streamlit.io, dash.plotly.com, learn.microsoft.com/power-bi e roadmaps
públicos). Nenhum conteúdo de curso pago foi acessado ou reproduzido — as
skills são método próprio da casa, escrito com as nossas palavras.

Conhecimento destilado completo: `~/workspace/base-de-conhecimento/nichos/`
(um arquivo por nicho) — **ler o arquivo do nicho antes de aplicar a skill
pela primeira vez.**

## Mapa rápido — qual usar quando

| Situação | Skill |
|---|---|
| Construir o servidor de um produto (site com login, API para app, painel administrativo) | **SKILL-01 Flask/Django** |
| Protótipo ou ferramenta interna em Python que precisa virar app de celular/PC | **SKILL-02 Kivy** (depois do teste de decisão dela) |
| Mostrar números para decidir (painel financeiro, relatório de cliente, estoque/logística) | **SKILL-03 Dashboards Python** |
| Qualquer problema novo de código, estudo de Python ou suspeita de lentidão | **SKILL-04 Algoritmos e lógica** (a base de todas as outras) |

Ordem padrão de trabalho: **04 (base) sempre por baixo → 01, 02 ou 03
conforme o tipo de entrega**.

## Skills

1. `SKILL-01-flask-django.md` — backend web em Python: decidir Flask × Django, construir com rota/modelo/migração/admin/teste e publicar com segurança.
2. `SKILL-02-kivy.md` — apps Python com Kivy/KV/KivyMD e empacotamento Android com Buildozer, com o teste honesto de quando NÃO usar Kivy.
3. `SKILL-03-dashboards-python.md` — dashboards com Streamlit, Dash e Power BI: pergunta, dado limpo, ferramenta certa, número que confere.
4. `SKILL-04-algoritmos-logica.md` — o método de resolver qualquer problema em código: decompor, escolher estrutura, evitar o laço quadrático e testar os casos de borda.

## Regras do pacote

- **Base antes de framework** (doutrina da casa): conceito que a SKILL-04 não sustenta não se esconde atrás de biblioteca — volta-se à base.
- Segurança não é etapa final: senha com hash, CSRF ligado, segredo fora do código e debug desligado em produção valem desde o primeiro deploy.
- Nada de produto pago do PH nasce em Kivy sem passar pelo teste de decisão da SKILL-02 (o padrão da casa para produto público é web/PWA).
- Painel só é entregue com o número conferido contra a fonte e com fonte/atualização do dado combinadas por escrito.
- Preço segue a regra da casa: 20–30% abaixo do mercado pesquisado, nunca abaixo do custo + margem; sinal de 30%.
