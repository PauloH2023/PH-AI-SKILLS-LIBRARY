# SKILL-03 — Delegação: briefing fechado, níveis e check-in (IA e humanos)
**Quando usar:** ao entregar qualquer tarefa recorrente ou delimitada a um agente de IA, ao Claude Code ou a um ajudante humano — e ao decidir o que tirar da mão do PH, com qual autonomia e qual acompanhamento.
**Quando NÃO usar:** para a mecânica da passagem entre agentes da casa (papéis PH/PHFernandes/Claude/GPT, brief fixo e nota de passagem) — isso já é a skill customizada `passagem-de-tarefa`, que esta skill complementa com o método de decisão (o que delegar, em que nível, com que check-in), sem repetir o formato dela. Decisão final sobre dinheiro, envio importante, exclusão, publicação e palavra final com cliente **nunca** se delega: é a fronteira do PH.

## A ideia em 1 frase
Delegar é entregar resultado com objetivo claro, autonomia combinada e verificação por marco — quem não sabe explicar o que quer não delega, só transfere confusão.

## Receita
1. **Classifique antes de delegar (matriz de Eisenhower):** urgente + importante → fazer agora (não delegar no escuro); importante, não urgente → agendar e proteger (Quadrante 2: estudo, portfólio, prevenção — não delegar a decisão, só a execução de apoio); urgente, não importante → **delegar** (território natural: pesquisa, rascunho, organização, levantamento); nem urgente nem importante → eliminar, não delegar.
2. **Teste dos 70%:** se o executor faz a tarefa a ~70% da sua qualidade e você revisa o restante, ela é candidata. Esperar 100% para delegar é a desculpa clássica de quem vira gargalo.
3. **Confira o que NUNCA entra:** decisão final sobre dinheiro e compromisso com cliente, responsabilidade perante o cliente e qualquer item da fronteira da casa (pagamento, envio importante, exclusão, publicação) — esses ficam com o PH em qualquer nível.
4. **Feche o briefing antes da tarefa começar** — sem briefing, não há delegação. Ele responde: **o quê** (entrega exata + critério de pronto: como você reconhece que está bom); **por quê** (contexto — quem entende o motivo decide melhor no imprevisto); **limites** (o que não pode, teto de prazo/orçamento/escopo, o que exige aprovação prévia); **recursos** (arquivos, acessos, referências, exemplo do padrão); **prazo e marcos** (data final + pontos de verificação); **canal de dúvida** (como perguntar em vez de travar ou chutar). Para agentes da casa, monte esse briefing no formato da `passagem-de-tarefa`.
5. **Para IA, acrescente duas cláusulas obrigatórias:** (a) explicitar lacunas e incertezas no relatório — agente não sinaliza dúvida como gente, pode entregar plausível e errado com total convicção; (b) fatos críticos (preço, prazo, nome, número) serão verificados na fonte antes de valer — fluência não é precisão, e a verificação de item crítico **não diminui com o tempo**, diferente da confiança em humano experiente.
6. **Defina o nível de delegação, por escrito:**
   1. Execute exatamente como eu disser (tarefa fechada — crítico ou executor começando);
   2. Pesquise e me traga opções (a decisão é minha);
   3. Decida e me avise antes de executar;
   4. Decida, execute e me reporte o resultado;
   5. Decida e execute; só me envolva se sair do limite combinado.
   Subir de nível é consequência de entregas boas repetidas; descer temporariamente após um erro é gestão, não punição.
7. **Faça check-in por marco, não por minuto:** pontos combinados no briefing, proporcionais ao risco (pesquisa = conferência leve; contrato/preço antes do cliente = rigorosa). Pergunte por resultado e obstáculo ("o que está pronto? o que está travando?"), corrija cedo e sobre o trabalho, com exemplo do padrão.
8. **Registre o combinado e o retorno:** tarefa delegada sem registro gera duas versões do pedido. Ao receber a entrega, verifique contra o briefing (e, quando houver fonte viva, contra ela — não contra o relato do executor) antes de dar por concluída.
9. **Com ajudante humano, empodere de verdade:** autonomia dentro de limite claro (o que decide sozinho, até quanto, quando escalar), começando em nível baixo com tarefas de critério claro. Erro dentro do limite combinado é custo de aprendizado; esconder erro é o problema — quem pune todo erro ensina a esconder.

## Armadilhas
- Delegar só o "chato", sem contexto nem critério de pronto — e concluir que delegar não funciona quando volta ruim.
- Microgerenciar: revisar cada micro-passo e refazer escondido paga duas vezes (tempo e confiança); se vai refazer tudo, era mais barato não delegar.
- Abdicar em vez de delegar: passar a tarefa e sumir, sem check-in nem canal de dúvida — abandono não é confiança.
- Delegar sem poder de decisão: qualquer desvio mínimo volta para aprovação e a "delegação" vira fila.
- Tratar IA como gente: "empoderar" IA não desenvolve ninguém (o ganho é tempo e escala), IA não aprende a cultura entre tarefas e não tem responsabilidade pelo resultado — ela continua 100% do PH perante o cliente.
- Aceitar entrega de IA sem conferir fatos críticos porque "veio bem escrito".
- Delegar o briefing de tarefa que nem o PH definiu ainda — só transfere a confusão mais rápido.

## Critérios de aceite
- [ ] Tarefa classificada na matriz (quadrante registrado) e aprovada no teste dos 70%
- [ ] Nenhum item da fronteira (dinheiro, envio, exclusão, publicação, palavra final) dentro do delegado
- [ ] Briefing fechado: o quê + critério de pronto, por quê, limites, recursos, prazo/marcos, canal de dúvida
- [ ] Para IA: cláusulas de explicitar incertezas e de verificação de fatos críticos incluídas
- [ ] Nível de delegação (1–5) definido e registrado
- [ ] Check-ins combinados por marco, proporcionais ao risco
- [ ] Entrega verificada contra o briefing/fonte antes de ser dada como concluída
- [ ] Se a tarefa exigir ferramenta, plano pago ou terceiro com custo, isso entrou no briefing como **orçamento para decisão do PH** (valor, data e fonte) — o executor não paga, assina nem contrata nada por conta própria

## Caso PH
A rotina real da casa: pesquisas, rascunhos e organização (Quadrante 3) delegados a agentes com missão escrita — contexto, entrega exata, critério de pronto e limites explícitos ("não edite o índice", "só fontes públicas") — nos níveis 2 (pesquisa com relatório, decisão do PH), 3 (rascunho para revisão) e 4 (organização rotineira já validada); e a regra de preparar e verificar pré-requisitos antes de passar o próximo passo ao Claude Code, que é briefing + check-in em sequência. Mecânica da passagem: `~/workspace/custom-skills/passagem-de-tarefa/`. Base teórica: `~/workspace/base-de-conhecimento/nichos/empoderamento-delegacao.md`.
