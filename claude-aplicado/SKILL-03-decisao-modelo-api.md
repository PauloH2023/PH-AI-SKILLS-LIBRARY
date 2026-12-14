# SKILL-03 — Decisão de modelo e custo de API
**Quando usar:** ao escolher modelo para uma funcionalidade (de produto, agente ou automação), estimar o custo de IA de um orçamento, ou desenhar chamada de API (Messages API, tool use, visão) para LYRA ONE, MEI na Mão ou cliente.
**Quando NÃO usar:** uso por assinatura (Claude Code/chat no plano) — aí não há custo por token; a disciplina é a do limite semanal, na SKILL-02. Assinatura e API são medidores diferentes e nunca se misturam na conta.

## A ideia em 1 frase
Modelo certo por etapa, cache no contexto fixo, Batch no que não é urgente e preço sempre reconferido na página oficial: é assim que a conta de API fecha em centavos por funcionalidade em vez de virar surpresa na fatura.

## Receita (passos numerados)
1. **Confira o preço na fonte, sempre:** antes de qualquer número sair daqui, abra a página oficial de preços da Anthropic (platform.claude.com/docs/en/about-claude/pricing) e use a tabela vigente. A foto de 14/12/2026 (US$ por milhão de tokens — entrada/saída): Fable 5.2 = $8/$40; Opus 5.5 = $4/$20; Sonnet 5.5 = $2/$10; Haiku 5.5 = $0,10–0,50/$0,50–2,50 (faixa conforme o prompt passar de 100 mil tokens). Foto velha não vai para orçamento.
2. **Escolha o modelo pela tarefa, em uma frase cada:** Haiku = classificar, extrair e rotear em volume, com baixa latência; Sonnet = 90% do trabalho sério (código, texto, análise) — é o cavalo de trabalho; Opus = problema duro e longo (código agêntico de longa duração); Fable = só o excepcional que justifica custar 4× o Sonnet. Numa mesma funcionalidade, misture: barato na triagem, forte só no passo difícil.
3. **Monte a estimativa por funcionalidade:** `custo ≈ (tokens de entrada × preço de entrada) + (tokens de saída × preço de saída)`, medindo os tokens numa chamada real de teste (não no chute). Some o volume esperado/mês, registre a estimativa no orçamento e lembre: tokenizer dos modelos 4.7+ gera ~30% mais tokens para o mesmo texto — comparar gerações sem isso distorce a conta.
4. **Aplique as alavancas de custo, nesta ordem:** (1) prompt caching no contexto fixo e grande (leitura por 0,1× do preço de entrada; 0,05× em Sonnet 5.5/Opus 5.5 — método na SKILL-01); (2) Batch API no que não precisa de resposta em tempo real (relatórios, classificação em massa, ingestão) = **50% de desconto** em entrada e saída; (3) `max_tokens` dimensionado — resposta cortada no meio é pior que resposta curta planejada; (4) log de uso por funcionalidade, para saber quem gasta.
5. **Desenhe a chamada na Messages API:** lista de mensagens (user/assistant) + system prompt (contrato da SKILL-01) + modelo e parâmetros; streaming quando a interface precisa responder aos poucos. Janela de contexto de 1 milhão de tokens nos modelos atuais, sem sobretaxa por contexto longo (exceto o Haiku acima de 100 mil tokens de prompt).
6. **Use tool use com schema, não com pedido:** declare cada ferramenta com nome, descrição e **schema JSON** dos parâmetros; o modelo decide chamar, o seu código executa e devolve o resultado. A qualidade da **descrição** da ferramenta decide a qualidade da chamada — mesmo princípio das ferramentas de agente no n8n.
7. **Use visão onde ela substitui digitação:** os modelos atuais leem imagem na mensagem (print, foto de documento, gráfico) — conferir print de cliente, ler nota fiscal fotografada, revisar layout. A imagem consome tokens conforme o tamanho: redimensione antes de enviar em volume.
8. **Prepare a produção para o limite:** a API limita requisições e tokens por minuto por faixa da conta. Erro 429 é "espere", não "insista": implemente retry com espera crescente (backoff) e fila. Sem isso, o primeiro pico de uso vira cascata de erro no produto do cliente.

## Armadilhas
- Modelo topo de linha para tudo: Opus/Fable classificando lead custa 20–40× o Haiku sem ganho nenhum.
- Orçamento feito com tabela de preço antiga (ou de memória) — preço e modelo mudam com frequência.
- Confundir assinatura com API no orçamento do produto: a proposta nasce furada.
- Ignorar o cache: system prompt grande reenviado sem `cache_control` é pagar 10–20× pelo mesmo contexto.
- Sem backoff: loop de retry em cima do 429 transforma limite temporário em cascata de falhas.
- Estimar custo sem medir tokens numa chamada real — a entrada (contexto + ferramentas + histórico) costuma ser muito maior que a saída.

## Critérios de aceite
- [ ] Preços reconferidos na página oficial da Anthropic na data do orçamento (tabela datada no documento)
- [ ] Modelo escolhido por etapa, com justificativa de uma frase por etapa
- [ ] Estimativa por funcionalidade calculada com tokens medidos em chamada de teste × volume/mês
- [ ] Alavancas aplicadas: cache no fixo, Batch no assíncrono, `max_tokens` dimensionado, log por funcionalidade
- [ ] Ferramentas declaradas com descrição e schema JSON (tool use); visão com imagem dimensionada, quando usada
- [ ] Retry com backoff e fila previstos para erro 429

## Caso PH
Quando LYRA ONE e MEI na Mão embutirem IA (ex.: extração de lançamento por foto/áudio), a decisão já nasce desta skill: Messages API + tool use com schema, Haiku na triagem e Sonnet no passo sério, cache no contexto fixo do produto e Batch para relatórios — orçamento de IA do produto sai da tabela, não de chute. Base teórica: `~/workspace/base-de-conhecimento/nichos/claude-aplicado.md`, seções 2 (modelos e preços) e 5 (API).
