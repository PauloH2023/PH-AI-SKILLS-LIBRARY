# SKILL-05 — RAG operacional (ingestão, chunking e consulta)
**Quando usar:** quando o agente precisa responder a partir de documento do cliente — cardápio, FAQ, tabela de preços, manual, ajuda do produto — e a SKILL-02 já decidiu que RAG entra no desenho.
**Quando NÃO usar:** dado que mora em sistema estruturado e muda toda hora (estoque, pedido, saldo) — isso é ferramenta/sub-workflow, não documento vetorizado; e nunca com Simple Vector Store em produção (só teste).

## A ideia em 1 frase
RAG bom são DOIS fluxos separados — um ingere e vetoriza o documento, outro consulta — com o mesmo modelo de embedding dos dois lados e qualidade medida por bateria de perguntas, nunca por achismo.

## Receita (passos numerados)
1. **Separe os dois fluxos desde o desenho:** (1) ingestão, que roda só quando o documento muda; (2) consulta, que roda a cada pergunta. Misturar os dois num fluxo só é erro de iniciante.
2. **Escolha o banco pela regra da casa:** Supabase (pgvector) é o padrão — já usamos no LYRA ONE, plano grátis serve para começar e dá para inspecionar com SQL comum. PGVector self-host quando os dados precisam ficar sob nosso controle; Pinecone/Qdrant só com motivo concreto. Simple Vector Store = proibido em produção (perde tudo no restart).
3. **Fixe o modelo de embedding e anote:** registre modelo + dimensão do índice no fluxo e no documento do projeto (ex.: modelo de 1.536 dimensões). Ingestão e consulta usam **o mesmo** modelo, sem exceção.
4. **Monte a ingestão:** carregar o arquivo (Default Data Loader) → cortar (Recursive Character Text Splitter) → gerar embeddings → gravar no banco vetorial. Deixe o fluxo pronto para rodar de novo sozinho quando a fonte mudar.
5. **Corte com critério:** texto corrido = pedaços de ~600–1.000 tokens com sobreposição (overlap) de 10–20%, respeitando títulos → parágrafos → frases. Cardápio e tabela de preço são exceção: um item por registro (nome + preço + descrição juntos), nunca fatia de texto.
6. **Ligue a consulta como "retrieve as tool":** o nó de vector store entra no agente em modo *retrieve as tool* — o agente decide quando precisa consultar e formula a busca. Evite o modo que busca sempre: pergunta que não precisa de documento não deve gastar token com busca.
7. **Dosagem da busca:** recupere poucos pedaços (top 3–4). Top 10+ infla o contexto, piora a resposta e aumenta a conta.
8. **Instrução dura no agente:** "responda só a partir do material recuperado; se não estiver nele, diga que vai chamar o atendente" — sem essa frase, o modelo completa a lacuna inventando.
9. **Meça antes de ajustar:** monte 20 perguntas reais com a resposta certa esperada e rode a bateria antes/depois de cada mudança de chunking ou de modelo. Anote o placar; sem régua, "melhorou" é opinião.
10. **Troca de embedding = reingestão total:** se o modelo de embedding mudar, reingira TODOS os documentos. Trocar só o da consulta deixa a base em dois "idiomas" e a busca devolve lixo com cara de resultado.

## Armadilhas
- Ingestão e consulta com modelos de embedding diferentes (ou dimensão de índice que não casa com o modelo).
- Um fluxo só fazendo ingestão + consulta: reindexa à toa e mistura erro de carga com erro de resposta.
- Fatiar cardápio/tabela como texto corrido — o preço se separa do item e o agente mistura os dois.
- Simple Vector Store em produção: some no restart e expõe a base a toda a instância.
- Ajustar chunking "no olho" sem rodar a bateria de 20 perguntas antes e depois.

## Critérios de aceite
- [ ] Dois fluxos separados (ingestão × consulta), ingestão reexecutável
- [ ] Banco definido (padrão: Supabase pgvector) — nada de Simple Vector Store em produção
- [ ] Modelo de embedding + dimensão registrados e idênticos nos dois fluxos
- [ ] Chunking conforme o tipo de documento (texto corrido com overlap × item por registro)
- [ ] Vector store ligado como *retrieve as tool*, com top 3–4 pedaços
- [ ] Bateria de 20 perguntas reais rodada, com placar registrado antes de qualquer ajuste

## Caso PH
Atendente WhatsApp de cliente MEI (perfil CoxinhAmor/Impacto Uniformes): RAG de cardápio/FAQ no Supabase pgvector, um item por registro; e suporte do LYRA ONE com RAG sobre a ajuda/FAQ do app — as perguntas sem resposta no log viram documento novo na base. Aprofundamento: `~/workspace/base-de-conhecimento/nichos/agentes-ia-n8n.md`, seção 3 (RAG avançado).
