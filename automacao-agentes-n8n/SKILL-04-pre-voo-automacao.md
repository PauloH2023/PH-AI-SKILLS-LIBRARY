# SKILL-04 — Pré-voo de automação (checklist de prevenção)
**Quando usar:** ANTES de construir ou publicar qualquer automação/agente — do PH ou de cliente. É a skill de prevenção do pacote: roda primeiro, sempre (doutrina da casa: prevenir em vez de consertar).
**Quando NÃO usar:** nunca pular. Se o item não se aplica, marque "não se aplica" com o motivo — não apague o item.

## A ideia em 1 frase
Automação sem pré-voo quebra em silêncio, estoura custo ou expõe dado — o checklist abaixo é o que separa serviço vendável de dor de cabeça.

## Checklist

### 1. Custo (antes da primeira linha de fluxo)
- [ ] Execuções estimadas/mês (lembrar: no Cloud, cada mensagem de conversa = 1 execução) → plano n8n cabe? Cloud ou self-host?
- [ ] Custo de tokens do modelo estimado por conversa e por mês (modelo escolhido anotado)
- [ ] Custo de terceiros: conversas WhatsApp/Meta, API paga, servidor (VPS)
- [ ] Preço final = custo recorrente + horas de manutenção + margem da casa; cláusula de repasse se o volume estourar a estimativa

### 2. Erro e queda
- [ ] Error Workflow definido: quem recebe o aviso, por onde, em quanto tempo age
- [ ] Retry ligado nos nós de API externa
- [ ] Plano B manual escrito: se a automação cair, como o cliente opera no braço até voltar
- [ ] Teste de falha forçada feito (quebrar de propósito e ver o aviso chegar)

### 3. LGPD e dados
- [ ] Quais dados pessoais passam pelo fluxo (nome, telefone, conversa, valor)? Cada um tem finalidade?
- [ ] Onde ficam guardados e por quanto tempo (retenção mínima necessária)
- [ ] Contrato do cliente diz quem é controlador e quem é operador dos dados
- [ ] Nada de dado de cliente em conta pessoal do PH; credenciais no cofre, uma por cliente

### 4. Fallback humano
- [ ] Toda conversa/atendimento tem saída para humano identificável (quem é, em que horário)
- [ ] Assuntos proibidos para a IA listados (reclamação, pagamento, desconto, tema sensível do negócio)
- [ ] Frase de escape testada: a IA admite que não sabe e chama o humano — nunca inventa

### 5. Venda e manutenção
- [ ] Mensalidade de manutenção definida com escopo (inclui monitoramento e ajustes pequenos; projeto novo é outro contrato)
- [ ] Ativos na mão do cliente: número, contas e credenciais mestras são dele (a PH Fernandes opera, não sequestra)
- [ ] Sinal de 30% antes de construir; entrega inclui manual em PDF da marca, como todo produto da casa

## Armadilhas
- Fazer o checklist DEPOIS de pronto ("só conferir") — aí ele vira enfeite, não prevenção.
- Estimar custo só do n8n e esquecer token + Meta (a fatura real tem 3 linhas).
- Publicar sem teste de falha: o primeiro erro real acontece com o cliente olhando.

## Critérios de aceite
- [ ] Os 5 blocos marcados (ou "não se aplica" justificado) e arquivados na pasta do cliente
- [ ] Estimativa de custo recorrente aprovada pelo cliente antes da construção
- [ ] Data do pré-voo registrada — automação sem pré-voo datado não vai ao ar

## Caso PH
Pré-voo inaugural: atendente WhatsApp da CoxinhAmor e lembrete de DAS do próprio MEI do PH (laboratório interno antes de vender).
