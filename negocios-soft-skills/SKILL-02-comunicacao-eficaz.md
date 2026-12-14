# SKILL-02 — Comunicação eficaz: WhatsApp comercial, escuta e feedback
**Quando usar:** ao escrever qualquer mensagem comercial ao cliente (pedido de material, aprovação, cobrança, aviso), preparar uma conversa ou reunião, dar/receber feedback de uma pessoa ou destravar uma conversa difícil (atraso, conflito, pedido fora do escopo).
**Quando NÃO usar:** para montar a passagem de tarefa a um agente/Claude — isso é a skill customizada `passagem-de-tarefa`, que já institucionaliza esta estrutura para IA; nem para atendimento automático ao cliente final — isso é a SKILL-03 do pacote `automacao-agentes-n8n`. Esta skill é a comunicação humana do PH.

## A ideia em 1 frase
Toda mensagem que funciona tem contexto → pedido concreto → prazo, nasce de escuta de verdade e fecha com o combinado confirmado — o resto é ruído que vira retrabalho.

## Receita
1. **Escute antes de responder.** Pare, não interrompa, deixe a pessoa terminar. Pergunte aberto ("o que você espera que isso resolva primeiro?") em vez de responder a partir de julgamento pronto.
2. **Resuma e devolva para confirmar:** "então, se entendi bem, você quer X até o dia Y, certo?" Essa frase sozinha elimina a maior parte dos mal-entendidos. Anote os pontos importantes na hora.
3. **Escreva a mensagem na estrutura fixa — contexto → pedido → prazo:**
   - *Contexto:* onde estamos / por que importa. ("A estrutura da sua página já está pronta e aprovada.")
   - *Pedido:* o que exatamente você precisa, concreto e positivo. ("Preciso do logo e de 6 fotos dos serviços.")
   - *Prazo e formato:* até quando e como entregar. ("Até sexta, pode ser por aqui mesmo, foto por foto.")
4. **Uma mensagem por assunto.** Frases curtas, tom educado e profissional, sem textão misturando três pedidos — o outro responde o mais fácil e o resto some.
5. **Traduza o jargão na primeira vez que usar**, em uma frase: nada de "deploy", "hospedagem" ou "domínio" soltos para cliente leigo. Apresente proposta pelo resultado para o negócio dele ("vender pelo WhatsApp sem responder tudo na mão"), não pela tecnologia — e mostre (prévia/demo) em vez de só falar.
6. **Feche toda conversa com o combinado explícito:** o que será feito, por quem e até quando. Se prometeu retorno ("te respondo hoje"), cumpra — silêncio comunica desorganização mais alto que qualquer desculpa. Se não sabe, diga que vai verificar e retorne no prazo combinado.
7. **Feedback com fato, impacto e próximo passo:** descreva o comportamento observado ("a entrega chegou dois dias depois do combinado"), diga o impacto ("isso atrasou a etapa seguinte") e combine a ação ("na próxima, me avisa no dia se travar?"). Nunca rótulo sobre a pessoa ("você é desorganizado"). Reconheça em público, corrija em particular; elogio só se for verdadeiro.
8. **Ao receber feedback:** ouça até o fim, peça exemplos, não se defenda no impulso e confirme o que vai mudar.
9. **Conversa difícil = CNV, nesta ordem:** observação sem julgamento ("nas últimas três mensagens, o prazo mudou") → sentimento ("fico inseguro com a entrega") → necessidade ("preciso de previsibilidade para organizar minha agenda") → pedido concreto e possível, não exigência ("podemos fechar hoje o prazo final?"). Cobrança e atraso se tratam assim: fato, impacto, necessidade, pedido — sem atacar a pessoa e sem responder no calor do momento, por escrito.
10. **Na dúvida entre passivo e agressivo, seja assertivo:** diga com clareza o que precisa, respeitando o outro, buscando saída que funcione para os dois lados.

## Armadilhas
- Ouvir já preparando a resposta — e resolver um problema que a pessoa não tem.
- Usar jargão para parecer especialista e perder o cliente leigo na segunda frase.
- Feedback vago ("ficou ruim", "precisa melhorar") sem fato, exemplo nem próximo passo.
- Corrigir em público, ou por mensagem seca, o que devia ser conversa particular.
- Usar CNV como roteiro terapêutico em toda mensagem: em recado operacional comum, clareza direta basta; CNV é ferramenta do momento difícil.
- Técnica do "sanduíche" com elogio de fachada — é percebido e destrói o efeito.
- Prometer retorno e não cumprir; é o erro que mais corrói confiança em cliente local e de indicação.

## Critérios de aceite
- [ ] Mensagem segue contexto → pedido → prazo, um assunto por mensagem
- [ ] Nenhum termo técnico sem tradução de uma linha para cliente leigo
- [ ] Conversa fechada com combinado explícito (o quê, quem, até quando) e entendimento confirmado pela outra parte
- [ ] Feedback dado com fato + impacto + próximo passo, em particular quando é correção
- [ ] Conversa difícil conduzida em CNV, sem resposta escrita no calor do momento
- [ ] Retornos prometidos registrados com prazo — e cumpridos
- [ ] Texto de mensagem importante aprovado pelo PH antes do envio

## Caso PH
Pedidos de material aos clientes no WhatsApp (logo, fotos, textos, acessos) com a estrutura fixa — ex.: contexto ("para montar sua página, já deixei a estrutura pronta"), pedido ("preciso do logo e de 6 fotos dos serviços"), prazo ("até sexta, para eu entregar a prévia no sábado") — cortando o vai-e-volta que consome as noites de produção; e a preparação de reunião com kit de perguntas prováveis, para escutar melhor e improvisar menos. A mesma estrutura, aplicada a IA, vive em `~/workspace/custom-skills/passagem-de-tarefa/`. Base teórica: `~/workspace/base-de-conhecimento/nichos/comunicacao-eficaz.md`.
