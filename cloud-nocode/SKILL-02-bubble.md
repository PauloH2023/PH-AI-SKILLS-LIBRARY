# SKILL-02 — Bubble: validar e entregar sem código, sabendo o preço da prisão
**Quando usar:** para validar um produto próprio com usuários reais em semanas, ou entregar sistema web simples de cliente MEI (agenda, pedidos, cadastro, área de membros) em que velocidade vale mais que propriedade de código — e o cliente aceita, por escrito, viver dentro da plataforma.
**Quando NÃO usar:** site que vive de busca no Google (SEO fraco por desenho), produto cujo valor é o código próprio (LYRA ONE fica em código/Vercel/Supabase), lógica pesada/complexa, ou cliente que exige "o código é meu e levo embora" — no Bubble não existe código para levar; prometer isso é vender um problema futuro.

## A ideia em 1 frase
Bubble entrega editor, banco, servidor e publicação num balcão só — em troca, o app só existe lá dentro: dados saem (CSV/API), telas e lógica não, então a decisão de entrar já é a decisão de ficar ou de reconstruir.

## Receita (da decisão à entrega)
1. **Teste de decisão:** o caso é validação rápida ou sistema interno simples? O cliente dispensa SEO forte e exportação de código — por escrito? Alguma resposta errada → código próprio (Vercel/Supabase) ou FlutterFlow (SKILL-03), não Bubble.
2. **Custo total antes do preço:** some plano por projeto (web Starter US$ 32/mês no anual; Growth US$ 119; conferir a página oficial no dia) + workload estimado + plugins pagos + serviços externos. Assinatura na conta/cartão do cliente ou repasse transparente em contrato; nunca cotar só o plano.
3. **Banco primeiro, tela depois:** desenhe os tipos de dados e campos no papel (o que é tabela, o que é lista fixa/option set, o que se relaciona com o quê) antes de arrastar o primeiro elemento. Banco mal modelado é a dívida que o workload cobra todo mês.
4. **Privacy rules antes de qualquer tela funcionar:** por tipo de dado e campo, quem vê/cria/altera/apaga o quê. Regra frouxa "para funcionar logo" é o vazamento clássico do Bubble — nenhuma entrega passa sem revisar regra por regra, inclusive no ambiente live (bancos de teste e live são separados).
5. **Construir com economia de workload:** busca sempre filtrada e limitada (nunca listar tudo para mostrar 5), tarefa pesada e agendada em workflow de backend (não na tela do usuário), chamada de API só quando precisa. Medir o consumo no período de teste antes de prometer custo mensal.
6. **APIs e plugins com critério:** API Connector para o serviço externo (pagamento, mapa, IA); plugin só sem alternativa nativa, conferindo última atualização e avaliações — plugin abandonado é dependência morta dentro do seu app.
7. **Responsivo desde o rascunho:** desenhar pensando no celular, testar nas larguras reais do público e usar condições por tamanho de tela; publicar = passar desenvolvimento para live no domínio do cliente (plano pago), conferindo dados e regras no live.

## Armadilhas
- Workload surpresa: busca pesada a cada abertura e workflow em laço fazem a fatura crescer junto com o sucesso — excedente cobra por 1.000 WU; alerta em 75%/100% não é enfeite.
- Confundir os dois bancos (desenvolvimento x live) e editar/testar no lugar errado.
- SEO: página montada no navegador rende pouco em busca — vitrine/conteúdo fica fora (código/Vercel) e o Bubble, se houver, no subdomínio do app.
- Grupo repetidor com centenas de itens e imagem sem tratamento: lentidão que o usuário atribui ao produto, não à plataforma.
- Vender mensalidade fixa sem medir workload com uso real primeiro: a margem some no primeiro mês.

## Critérios de aceite
- [ ] Decisão Bubble x código registrada, com aceite escrito do cliente sobre não exportar código
- [ ] Custo mensal total (plano + workload medido + plugins + externos) em contrato, assinatura em nome do cliente
- [ ] Modelo de dados revisado antes da construção; nenhum tipo criado "no improviso" depois
- [ ] Privacy rules revisadas tipo a tipo nos ambientes de teste E live
- [ ] Consumo de workload medido em teste e dentro da franquia do plano escolhido (ou tier contratado)
- [ ] App provado no celular real do público-alvo (largura, velocidade, fluxo principal)

## Caso PH
Validação do MEI na Mão é a candidata natural: protótipo funcional em Bubble para testar com MEIs reais antes de investir em código; se validar e crescer, a reconstrução em código já nasce prevista no plano. Para cliente MEI, Bubble é a oferta de "sistema simples no ar rápido" (ex.: pedidos/agendamento), nunca a oferta de site de vitrine. Base completa: `~/workspace/base-de-conhecimento/nichos/bubble.md`.
