# SKILL-01 — AWS fundamentos sem fatura-surpresa
**Quando usar:** ao avaliar ou ligar qualquer peça da AWS para a casa ou para cliente — e-mail transacional (SES), arquivos (S3 + CloudFront), automação pontual (Lambda), servidor simples de preço fixo (Lightsail) ou teste de hospedagem (Amplify). Comece sempre pelo teste de decisão abaixo.
**Quando NÃO usar:** quando Vercel + Supabase já resolvem bem o caso (front, banco Postgres, login, storage de produto próprio) — AWS aí é complexidade desnecessária para um MEI solo: mais tela, mais permissão e custo variável, sem ganho para o usuário.

## A ideia em 1 frase
AWS é aluguel de infraestrutura por uso, peça por peça: quem não protege a conta e não liga o alarme de custo antes do primeiro recurso está assinando uma conta de luz sem medidor visível.

## Receita (decisão e montagem, nesta ordem)
1. **Teste de decisão — a peça, nunca "a AWS inteira":** escreva qual problema concreto Vercel/Supabase NÃO resolvem. Sem problema nomeado, pare. Com problema, escolha UMA peça: e-mail em volume → **SES**; arquivos/entrega pesada → **S3 + CloudFront**; tarefa chamada de vez em quando → **Lambda** (faixa sempre gratuita: 1 milhão de pedidos + 400 mil GB-segundos/mês); servidor simples com preço fechado para cliente → **Lightsail** (Linux c/ IPv4 desde US$ 5/mês); banco relacional ligado 24h → RDS só com demanda real; chave-valor simples e elástico → DynamoDB (25 GB sempre gratuitos), nunca para dado cheio de relação/relatório.
2. **Conta antes de recurso:** conta em nome do dono certo (PJ da casa ou o cliente — nunca misturar), MFA no usuário root, nada de chave de acesso do root, usuário IAM separado para o dia a dia com o menor privilégio que funciona, roles no lugar de chaves fixas em código.
3. **Freio de custo no dia 1 (antes de criar qualquer coisa):** ativar alertas de Free Tier e de cobrança no Billing; criar AWS Budget mensal pequeno (ex.: US$ 5–10) com alertas em 50%, 80%, 100% real e 100% previsto; criar alarme de cobrança no CloudWatch **em us-east-1** avisando por e-mail. Lembrar: alarme avisa, não desliga — quem recebe age.
4. **Free tier com a regra atual (mudou em 15/07/2025):** conta nova = US$ 100 de crédito + até US$ 100 por atividades (até US$ 200); no plano Free a conta fecha em 6 meses ou ao fim do crédito; no plano Paid, passou do crédito, cobra. Não usar número de tutorial antigo (12 meses) em nenhuma conta.
5. **Região por escrito:** definir a Região do projeto antes de criar (São Paulo = latência menor para público BR, franquias e preços diferentes; métricas de cobrança só em us-east-1) e etiquetar (tag) todo recurso com projeto/cliente desde o nascimento.
6. **Construir o mínimo e medir:** subir só a peça escolhida, conferir a fatura estimada na calculadora/console na primeira semana e registrar o custo recorrente real ao lado do previsto.
7. **Se for cliente:** contrato diz quem é o dono da conta AWS, quem paga a fatura da nuvem e o que acontece na saída — a casa integra e opera, não vira fiadora de consumo de terceiro.

## Armadilhas
- Criar recurso "só para testar" e esquecer ligado: EC2, RDS, disco, snapshot e IP órfão cobram pelo esquecimento.
- IAM preguiçoso ("administrador para tudo") e chave vazada em repositório — o prejuízo clássico de iniciante é conta invadida com fatura gigante.
- Tratar billing alarm como limite de cartão: ele chega por e-mail, com atraso, e o recurso continua cobrando.
- SES sem sair do sandbox direito e sem autenticar o domínio (SPF/DKIM/DMARC): cai em spam ou é suspenso.
- Migrar produto que funciona em Vercel/Supabase "para aprender", trocando custo fixo conhecido por variável desconhecido com o produto no ar.

## Critérios de aceite
- [ ] Problema que Vercel/Supabase não resolvem escrito em 1 frase, e peça AWS escolhida a partir dele
- [ ] Conta no nome certo, MFA no root, IAM de uso diário separado e mínimo
- [ ] Budget + alarme de cobrança (us-east-1) criados e testados ANTES do primeiro recurso
- [ ] Região e tags do projeto registradas por escrito
- [ ] Custo recorrente previsto conferido na página oficial de preços vigente, e real conferido na 1ª semana
- [ ] Se cliente: dono da conta, pagador da fatura e regra de saída em contrato

## Caso PH
LYRA ONE segue em Lovable/Supabase/Vercel — AWS só entra peça a peça se um limite real aparecer (primeira candidata: SES, se o e-mail transacional crescer; segunda: S3 + CloudFront, se arquivos pesarem). Lightsail é a oferta-padrão quando um cliente MEI precisar de "um servidor simples com preço fixo". Base completa: `~/workspace/base-de-conhecimento/nichos/aws.md`.
