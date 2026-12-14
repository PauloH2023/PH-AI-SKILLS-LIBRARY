# SKILL-03 — Automação de WhatsApp para cliente MEI
**Quando usar:** ao vender/montar atendimento ou avisos automáticos no WhatsApp de um cliente MEI (loja, salão, comida, serviços).
**Quando NÃO usar:** número pessoal do cliente sem conta comercial, disparo em massa para quem não é cliente (spam = banimento + problema de LGPD), qualquer meio "não oficial" de automação.

## A ideia em 1 frase
WhatsApp profissional de cliente roda na **API oficial da Meta (WhatsApp Business Platform/Cloud API)** ligada ao n8n — e toda conversa que a IA não resolve **cai para um humano com o resumo pronto**.

## Receita
1. **Pré-voo primeiro (SKILL-04):** custo de conversas da Meta + tokens + manutenção estimados e aprovados pelo cliente antes de construir.
2. **Estrutura da conta:** número dedicado (ou migrado com o cliente ciente), conta WhatsApp Business verificada, credencial da Meta no cofre do n8n. O ativo (número e conta) é **do cliente** — registrado no contrato.
3. **Entrada única:** Webhook do n8n recebe as mensagens da Cloud API. Um IF separa: horário comercial x fora de horário (fora de horário, a IA atende e avisa que o retorno humano vem na abertura).
4. **Cérebro conforme o caso (SKILL-02):** perguntas repetidas com resposta fixa → menu/fluxo simples; conversa aberta sobre cardápio/serviços → AI Agent com **RAG** sobre o material do cliente (cardápio, preços, FAQ, endereço, horários).
5. **Transbordo humano (peça obrigatória):** gatilhos claros — cliente pediu humano, IA não achou no material, assunto sensível (reclamação, pagamento, saúde). Ao transbordar: mensagem ao cliente ("vou te passar para o atendente") + aviso ao dono com **resumo da conversa e o que o cliente quer**.
6. **Registro:** toda conversa atendida gera linha numa planilha/banco do cliente (data, tema, resolveu ou transbordou). É a prova de valor na renovação da manutenção.
7. **Textos que prometem algo** (prazo, desconto, follow-up de orçamento) são **fixos e aprovados pelo cliente** — a IA nunca inventa condição comercial.
8. **Piloto fechado:** 7 dias atendendo só em horário reduzido ou com o dono revisando as respostas antes de abrir geral.

## Armadilhas
- Automatizar pelo WhatsApp Web/robô de celular: quebra a cada atualização e pode **banir o número** que o cliente usa para vender.
- Esquecer que a Meta **cobra por conversa** em várias categorias — sem estimativa, a fatura surpresa vira briga.
- IA respondendo reclamação ou negociando preço sozinha.
- Não registrar conversas: sem log, não há como provar resultado nem corrigir erro.

## Critérios de aceite
- [ ] Conta/número oficial configurados e credencial no cofre
- [ ] RAG (ou menu) testado com as 20 perguntas mais comuns do negócio
- [ ] Transbordo humano testado nos 3 gatilhos (pedido, não-sabe, assunto sensível)
- [ ] Log de conversas gravando (planilha/banco do cliente)
- [ ] Piloto de 7 dias combinado e escrito na ficha do cliente

## Caso PH
CoxinhAmor (cardápio + pedidos) como cliente-modelo; salões e lojas da vitrine de landings como próximos alvos. Fluxo completo: Caso 1 de `~/workspace/base-de-conhecimento/agentes-ia-e-n8n.md`.
