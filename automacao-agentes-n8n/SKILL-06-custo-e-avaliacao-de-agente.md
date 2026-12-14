# SKILL-06 — Custo, avaliação e observabilidade de agente
**Quando usar:** antes de fechar qualquer proposta com agente (a conta em 3 camadas entra no preço) e em toda mudança de prompt, modelo ou ferramentas de um agente já em produção (a bateria roda antes de publicar).
**Quando NÃO usar:** automação simples sem IA (SKILL-01) — aí o custo é só execução do n8n/VPS e a avaliação é teste de fluxo comum, sem bateria de agente.

## A ideia em 1 frase
Agente vendável tem custo estimado em 3 camadas antes da proposta, bateria de avaliação que barra regressão silenciosa e log estruturado que mostra o que ele fez — sem um dos três, a margem e a confiança somem no escuro.

## Receita (passos numerados)
1. **Estime a Camada 1 — execuções do n8n:** no Cloud, cada mensagem que dispara o fluxo = 1 execução (conversa de 10 mensagens = 10 execuções; conferir plano e preço vigentes em n8n.io/pricing). Self-host: custo fixo da VPS, e a manutenção é nossa — some isso, não trate como grátis.
2. **Estime a Camada 2 — tokens do modelo:** meça UMA conversa real no ambiente de teste (tokens de entrada/saída por mensagem, no painel do provedor) e multiplique: `mensagens/mês × custo médio por mensagem`. Lembre que system prompt + memória + pedaços do RAG + resultado das ferramentas são reenviados a **cada iteração** do laço — um atendimento bem desenhado fica em centavos de real por conversa; janela enorme + modelo topo para tudo + loop passa de R$ 1 fácil.
3. **Estime a Camada 3 — WhatsApp oficial (Meta):** cobrança por conversa conforme a categoria (marketing/utilidade/autenticação/serviço). Confira a tabela vigente no site oficial da Meta antes de cada proposta — nunca chute número em contrato.
4. **Feche a estimativa mensal:** estime conversas/mês e mensagens por conversa com o cliente (sem dado, use cenário pessimista), some as 3 camadas, aplique a margem da casa e inclua **teto com cláusula de repasse** na proposta. A planilha dessa conta vira anexo padrão da proposta.
5. **Reduza custo nesta ordem de impacto:** (1) modelo certo por etapa — barato classifica/extrai, forte só responde o difícil; (2) memória enxuta e RAG com top 3–4; (3) prompt caching no contexto fixo, quando o provedor oferece; (4) tirar do agente o que é automação simples (lembrete, confirmação padrão = zero token); (5) Max Iterations baixo (5–10) para cortar o pior caso.
6. **Monte a bateria de avaliação:** planilha de casos de teste (pergunta → resposta esperada ou critério), começando pela bateria da SKILL-02 (reais + fora do tema + sem resposta no material) e crescendo com casos reais do log. Rode a bateria **antes de cada mudança** de prompt/modelo e compare o placar — mudou sem rodar = regressão silenciosa garantida um dia. Use também as avaliações nativas do n8n quando disponíveis.
7. **Instale a observabilidade em níveis:** nível 1 = histórico de execuções do próprio n8n (primeira linha, mas a retenção some — não é arquivo); nível 2 = **log próprio estruturado** numa tabela (Supabase/Postgres): data, cliente (session id), pergunta, resposta, ferramentas chamadas, iterações, tokens, custo estimado, houve transbordo? — para MEI, esse nível resolve 90%; nível 3 = tracing completo com Langfuse (código aberto, self-host ou nuvem) quando o projeto crescer; LangSmith só para quem já vive no ecossistema LangChain e paga por isso.
8. **Revise os 4 sinais na rotina:** taxa de transbordo para humano (subiu = agente piorou), custo médio por conversa (deriva = vazamento), perguntas sem resposta no RAG (viram documento novo na base) e ferramentas que mais falham. Relatório semanal ao cliente sai desse log.

## Armadilhas
- Proposta que esquece uma das 3 camadas — a esquecida come a margem (a da Meta é a mais ignorada).
- Estimar token "no chute", sem medir uma conversa real de teste.
- Publicar prompt/modelo novo sem rodar a bateria: o cliente final é quem descobre a regressão.
- Confiar só no histórico do n8n como registro: a retenção apaga e, sem log, "o robô falou um absurdo" não tem como provar, corrigir nem aprender.
- Log sem custo/tokens por conversa: a deriva de custo só aparece quando a fatura chega.

## Critérios de aceite
- [ ] Estimativa nas 3 camadas (execuções + tokens medidos em teste + Meta conferida na fonte) somada e anexada à proposta
- [ ] Margem aplicada e teto com cláusula de repasse escritos na proposta
- [ ] Alavancas de redução aplicadas (modelo por etapa, memória/RAG enxutos, Max Iterations 5–10)
- [ ] Bateria de casos montada e rodada antes de cada mudança de prompt/modelo, com placar comparado
- [ ] Log estruturado gravando conversa, ferramentas, iterações, tokens, custo e transbordo
- [ ] Rotina de revisão dos 4 sinais definida (transbordo, custo médio, sem-resposta, falhas de ferramenta)

## Caso PH
Proposta do produto "atendente WhatsApp" para clientes MEI: a planilha de estimativa em 3 camadas vira anexo padrão — é o que diferencia a PH Fernandes de quem vende "robô de WhatsApp" sem conta; o log estruturado alimenta o relatório semanal ao cliente e a pauta de melhoria (ex.: perguntas sem resposta do suporte do LYRA ONE). Aprofundamento: `~/workspace/base-de-conhecimento/nichos/agentes-ia-n8n.md`, seções 5 (custos) e 6 (observabilidade) e seção 1 (avaliação).
