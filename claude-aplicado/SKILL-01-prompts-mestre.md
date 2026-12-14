# SKILL-01 — Prompts-mestre (system prompt como contrato)
**Quando usar:** ao escrever ou revisar qualquer prompt que precise se comportar de forma previsível — prompt-mestre para o Claude Code, system prompt de agente/produto, classificação, extração ou saída que outro sistema vai consumir.
**Quando NÃO usar:** pergunta única e descartável no chat, sem formato nem consequência — aí o custo de montar o contrato é maior que o ganho.

## A ideia em 1 frase
Prompt bom é especificação, não conversa: o fixo (papel, limites, formato) vai para o system prompt como contrato, o variável vai na mensagem — e exemplo certo fixa o comportamento melhor que parágrafo de explicação.

## Receita (passos numerados)
1. **Separe fixo de variável:** system prompt = papel, objetivo, limites ("nunca faça X"), formato de saída e o que fazer quando não souber. Mensagem do usuário = só o pedido da vez e os dados da vez. Misturar os dois é a causa nº 1 de comportamento instável.
2. **Seja direto e específico:** diga o que quer (não só o que não quer), dê o porquê e fixe formato, tamanho e tom em termos verificáveis. "Responda bem" não é instrução; "responda em até 5 tópicos, pt-BR, sem juridiquês" é.
3. **Estruture com tags XML:** separe as partes com tags nomeadas (`<contexto>`, `<documento>`, `<instrucoes>`, `<exemplos>`) para o modelo não misturar instrução com conteúdo. Em documento longo: **documento primeiro, pergunta depois**, e peça citação do trecho antes da resposta para reduzir invenção.
4. **Fixe com few-shot:** mostre 2–5 pares de entrada → saída desejada para travar formato, tom e critério. Revise cada exemplo como se fosse regra: exemplo ruim ensina o erro com a mesma fidelidade que o bom ensina o acerto.
5. **Peça pensamento antes da resposta onde há raciocínio:** em tarefa com etapas (cálculo, classificação com critério, revisão), instrua pensar passo a passo antes da resposta final (ou use o pensamento estendido do modelo). Em tarefa trivial, pule — é token de saída gasto à toa.
6. **Feche a saída para quem vai consumir:** se outro sistema lê a resposta, use **saída estruturada validada por schema** — nunca "responda só em JSON, por favor" em texto livre. Pré-preencher o início da resposta com o formato desejado ajuda a forçar a continuação nele.
7. **Cacheie o contexto fixo (prompt caching):** em uso via API, marque o trecho fixo e grande (system prompt, documento de referência) com `cache_control`: a escrita custa 1,25× a entrada (cache de 5 min) ou 2× (1h), e cada leitura sai por 0,1× — 0,05× nos modelos Sonnet 5.5 e Opus 5.5. O cache de 5 min se paga a partir de **uma** releitura. Regra: fixo e grande = trecho cacheado (mínimo cacheável: 512 tokens nos modelos atuais); só o variável fica fora.
8. **Teste e versione:** rode o prompt contra casos reais (incluindo caso sem resposta e caso malicioso), ajuste e guarde a versão que funcionou na biblioteca de prompts-mestre, com o porquê de cada trecho — prompt que funciona é ativo da casa, não texto perdido em conversa.

## Armadilhas
- Instrução vaga com expectativa específica ("faça um site bonito") — o resultado genérico é culpa do prompt, não do modelo.
- Few-shot com exemplo errado ou desatualizado: o modelo copia o erro com mais fidelidade que a instrução escrita.
- Pedir JSON em texto livre para alimentar automação: um dia vem uma vírgula errada e quebra o sistema.
- System prompt gigante reenviado sem cache em toda chamada de API: pagar 10–20× pelo mesmo contexto.
- Recomeçar do zero a cada sessão (colar a conversa inteira) em vez de manter o contrato no system prompt/CLAUDE.md/Project.

## Critérios de aceite
- [ ] Fixo no system prompt (papel, limites, formato, comportamento quando não sabe) e variável só na mensagem
- [ ] Instruções específicas e verificáveis (formato, tamanho, tom), sem adjetivo solto
- [ ] Partes separadas em tags XML; documento longo antes da pergunta, com pedido de citação
- [ ] Few-shot com 2–5 exemplos conferidos um a um
- [ ] Saída para sistema = schema validado, não JSON "na confiança"
- [ ] Contexto fixo e grande marcado para cache (quando via API) e versão boa guardada na biblioteca

## Caso PH
Os prompts-mestre que o PHFernandes escreve para o PH colar no Claude Code (maratonas de landing, bloco de segurança do LYRA ONE) nascem deste padrão — e a versão que funciona volta para a biblioteca, para o método sobreviver à troca de executor (Plano B). Base teórica: `~/workspace/base-de-conhecimento/nichos/claude-aplicado.md`, seção 1 (engenharia de prompt).
