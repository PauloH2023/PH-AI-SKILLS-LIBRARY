# SKILL-02 — Arquitetura de agente de IA (e quando NÃO usar agente)
**Quando usar:** ao desenhar qualquer solução em que uma IA precise **decidir** passos — atendimento aberto, triagem, assistente que consulta dados. Comece sempre pelo teste de decisão abaixo.
**Quando NÃO usar:** caminho fixo e previsível (lembrete, relatório, mover dados) — isso é SKILL-01, mais barato e mais seguro.

## A ideia em 1 frase
Agente = modelo que decide + ferramentas limitadas + memória dosada + cercas (guardrails). Se qualquer dessas 4 peças estiver fraca, o agente vira custo e risco.

## Teste de decisão (antes de desenhar qualquer coisa)
1. O caminho muda conforme a conversa/dados? **Não** → automação simples (SKILL-01). **Sim** → continue.
2. A IA precisa agir em mais de 1 sistema (consultar + responder + registrar)? **Não** → cadeia de IA (1 passo) basta. **Sim** → agente.
3. O erro de uma resposta errada é tolerável/corrigível com transbordo humano? **Não** → não automatize essa parte.

## Receita (desenho no papel antes do n8n)
1. **Escreva o papel em 3 linhas:** quem o agente é, para quem trabalha, o que ele resolve. Isso vira a System Message.
2. **Liste as proibições por escrito:** não prometer desconto, não falar de assunto fora do negócio, não executar pagamento/exclusão. Proibição não escrita não existe.
3. **Ferramentas mínimas e descritas:** cada ferramenta com nome claro e descrição de QUANDO usar ("consultar_cardapio: use quando perguntarem preço ou item"). Comece com 2–4 ferramentas; ferramenta demais confunde o modelo.
4. **Memória dosada:** memória da conversa atual (sessão por cliente); memória longa só se houver motivo e base legal (LGPD). Defina a chave de sessão (nº do WhatsApp, por exemplo).
5. **RAG quando a resposta mora em documento:** cardápio, FAQ, tabela de preços → banco vetorial (no n8n: nós de vector store, ex. Supabase/PGVector) + instrução dura: "se não estiver no material, diga que vai chamar o atendente". Sem RAG, agente de atendimento inventa preço.
6. **Cercas técnicas:** Max Iterations baixo (5–10), saída estruturada validada quando outro sistema vai consumir a resposta, aprovação humana antes de ação irreversível.
7. **Monte no n8n:** nó AI Agent + sub-nós: modelo de chat, ferramentas, memória, (parser de saída se precisar de formato fixo). System Message = papel + proibições dos passos 1–2.
8. **Teste adversarial:** 10 perguntas reais do negócio + 5 maliciosas/fora do tema + 3 sem resposta no material. O agente tem que escapar para o humano nas 3 últimas.

## Armadilhas
- Dar ferramenta de escrita/exclusão "só por precaução" — o agente um dia usa.
- Memória infinita: conversa longa = contexto gigante = token caro e resposta pior.
- System Message vaga ("seja prestativo") sem papel, limites e frase de escape.
- Pular o teste adversarial e descobrir o erro com o cliente real assistindo.

## Critérios de aceite
- [ ] Teste de decisão registrado (por que agente, e não automação/cadeia)
- [ ] Papel + proibições escritos e dentro da System Message
- [ ] Ferramentas ≤ o necessário, cada uma com descrição de uso
- [ ] Limite de iterações definido; frase de escape para o humano testada
- [ ] Bateria de testes (10 reais + 5 fora do tema + 3 sem resposta) aprovada

## Caso PH
Atendente WhatsApp de loja de comida (Caso 1 da base) e evolução do atendimento do LYRA ONE/MEI na Mão. Base teórica: `~/workspace/base-de-conhecimento/agentes-ia-e-n8n.md`, Parte A.
