# SKILL-03 — Dashboards com Streamlit, Dash e Power BI
**Quando usar:** quando alguém precisa decidir olhando números resumidos — painel financeiro da casa, relatório para cliente, acompanhamento de estoque/logística.
**Quando NÃO usar:** quando a tela precisa criar/editar dados como um sistema (isso é produto — SKILL-01), ou quando um relatório simples em PDF/planilha resolve a pergunta.

## A ideia em 1 frase
Dashboard bom é pergunta de negócio respondida com número conferido: a ferramenta (Streamlit, Dash ou Power BI) se escolhe por quem usa e mantém, nunca pelo gráfico mais bonito.

## Receita (da pergunta ao painel confiável)
1. **Escreva as perguntas antes de abrir a ferramenta:** 3–5 decisões que o painel responde ("o que vai faltar no estoque?", "sobrou quanto no mês?") e o KPI de cada uma. Sem pergunta, não há painel — há enfeite.
2. **Escolha da ferramenta, registrada:** painel rápido/interno em Python → Streamlit; painel em Python que virou produto, com muita interação → Dash; cliente vive no mundo Microsoft, quem mantém não programa, ou o relatório circula oficial na empresa → Power BI (com o custo de licença de compartilhamento dito antes de começar).
3. **Limpe e junte o dado primeiro (a metade invisível):** duplicados fora, datas num formato só, categorias com um nome só; em Python, pandas; no Power BI, Power Query. Painel sobre dado sujo é mentira bonita.
4. **Modele do jeito certo:** no Power BI, esquema estrela (fatos no centro, dimensões ao redor, tabela de datas marcada) e DAX com medida em vez de coluna calculada, `DIVIDE` para divisão segura e `CALCULATE` para mudar o filtro; em Python, uma função única que prepara a tabela que todos os gráficos consomem.
5. **Monte na ordem de leitura:** KPI principal em cartão grande, evolução no tempo em linha, comparação em barra, detalhe em tabela — e filtros (período, categoria) que cruzam o painel inteiro.
6. **Performance sem desculpa:** no Streamlit, `@st.cache_data` para os dados e `@st.cache_resource` só para recurso compartilhado (nunca dado de um usuário), estado em `st.session_state`; no Dash, callbacks cirúrgicos (uma saída, um dono) e dado pesado preparado fora do callback.
7. **Confira o número antes de mostrar:** cada KPI batido contra a fonte (soma da tabela, extrato, planilha original). Número que não confere entre gráfico e tabela volta para o passo 3.
8. **Publique com acesso e atualização combinados:** quem pode ver (dado financeiro sem controle de acesso não se publica), de onde o dado vem e como/com que frequência atualiza — por escrito, junto da entrega.

## Armadilhas
- Começar pelo visual com o dado sujo — total errado com aparência profissional.
- Streamlit sem cache: cada clique recarrega a base inteira e o painel vira tartaruga.
- Power BI numa tabelona só, relação muitos-para-muitos "porque funcionou", medida de tempo sem tabela de datas.
- Descobrir o custo de licença do Power BI só na hora de compartilhar.
- Painel que depende de alguém colar a planilha na mão toda semana: morre em um mês.

## Critérios de aceite
- [ ] Perguntas e KPIs escritos e aprovados por quem vai usar o painel
- [ ] Ferramenta escolhida com motivo registrado (inclusive custo de licença, se Power BI)
- [ ] Cada KPI conferido contra a fonte, com a conferência registrada
- [ ] Filtros cruzam o painel inteiro; nenhum gráfico "esquecido" fora do filtro
- [ ] Acesso (quem vê) e atualização (fonte e frequência) definidos por escrito

## Caso PH
Painel PH financeiro (saldos, dívidas em ordem de ataque, vencimentos), painel interno de assinantes do LYRA ONE e dashboards de estoque/logística — o serviço de dashboard para clientes MEI apoiado na experiência CLT do PH. Base teórica: `~/workspace/base-de-conhecimento/nichos/dashboards-python.md`.
