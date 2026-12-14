# SKILL-01 — Fluxo básico profissional no n8n
**Quando usar:** ao montar qualquer fluxo n8n novo (integração, lembrete, relatório, captura de lead) para o PH ou para cliente.
**Quando NÃO usar:** fluxo que conversa com o público decidindo respostas — isso é agente (SKILL-02/03). E nunca antes da SKILL-04 (pré-voo).

## A ideia em 1 frase
Todo fluxo profissional tem 4 partes: **gatilho → tratamento dos dados → ação → rede de segurança (erro avisado)**. Sem a 4ª parte, não é profissional.

## Receita
1. **Um gatilho só, bem escolhido:** Schedule (relógio) para tarefas de horário; Webhook para chamadas de fora (site, formulário, WhatsApp); gatilho de app quando a fonte já tem um.
2. **Trate os dados logo na entrada:** nó Set/Edit Fields para renomear e limpar campos; IF/Switch para separar caminhos. Dado sujo no início = erro misterioso no fim.
3. **Ação em nós pequenos:** um nó por ação (ler planilha, enviar mensagem, gravar linha). Evite o nó Code gigante que faz tudo — quando quebra, ninguém sabe onde.
4. **Code só para o que nenhum nó resolve**, e curto: uma transformação por vez.
5. **Credenciais sempre no cofre do n8n**, uma por cliente/serviço. Nunca chave escrita em nó, comentário ou print.
6. **Rede de segurança (obrigatória):** nas configurações do fluxo, defina um **Error Workflow** que avisa o responsável (e-mail/WhatsApp) com nome do fluxo + erro. Nós que chamam API externa: ligar **Retry on Fail** (2–3 tentativas).
7. **Teste com dado real de mentira:** execute manualmente com um caso típico, um caso vazio e um caso errado antes de publicar.
8. **Publique e observe:** fluxo ativo + conferência do histórico de execuções nos 3 primeiros dias.

## Armadilhas
- Confundir webhook de **teste** com o de **produção** (URLs diferentes; produção só responde com o fluxo publicado).
- Esquecer que no n8n Cloud **cada execução conta no plano** — conversa de 10 mensagens = 10 execuções.
- Deixar fluxo de cliente sem aviso de erro: ele quebra em silêncio e o cliente descobre antes de você.
- Webhook aberto sem autenticação recebendo dado pessoal.

## Critérios de aceite
- [ ] Gatilho único e nome do fluxo diz o que ele faz (ex.: `cliente-x_lembrete-das`)
- [ ] Error Workflow ligado e testado (forçar um erro e receber o aviso)
- [ ] Credenciais no cofre, nenhuma chave dentro de nó
- [ ] 3 testes feitos: típico, vazio, errado
- [ ] Custo estimado de execuções/mês anotado na ficha do cliente

## Caso PH
Lembrete de DAS (Caso 2 da base de conhecimento), follow-up de orçamentos (Caso 5) e resumo semanal do fluxo de caixa (Caso 4).
