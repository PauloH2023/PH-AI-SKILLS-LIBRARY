# Pacote — Automação e Agentes de IA com n8n (PH Fernandes)

Pacote criado em 14/12/2026 a pedido do PH, **somente a partir de fontes
públicas e oficiais** (documentação do n8n em docs.n8n.io, página oficial de
preços e conceitos públicos de agentes de IA). Nenhum conteúdo de curso pago
foi acessado ou reproduzido — as skills são método próprio da casa, escrito
com as nossas palavras.

Conhecimento destilado completo: `~/workspace/base-de-conhecimento/agentes-ia-e-n8n.md`
— **ler esse arquivo antes de aplicar as skills pela primeira vez.**
Aprofundamento (RAG avançado, multi-agentes, custos, avaliação, observabilidade):
`~/workspace/base-de-conhecimento/nichos/agentes-ia-n8n.md` — base das SKILL-05 e 06.

## Mapa rápido — qual usar quando

| Situação | Skill |
|---|---|
| Antes de ligar qualquer automação de cliente (custo, erro, LGPD, fallback) | **SKILL-04 pré-voo** (obrigatória, sempre primeiro) |
| Montar um fluxo n8n comum (lembrete, integração, relatório) | **SKILL-01 fluxo básico** |
| Decidir se o problema pede agente de IA ou automação simples | **SKILL-02 arquitetura de agente** |
| Atendimento automático no WhatsApp de um cliente MEI | **SKILL-03 WhatsApp MEI** (sempre depois da 04 e da 02) |
| Agente que responde a partir de documento (cardápio, FAQ, manual) | **SKILL-05 RAG operacional** (depois da 02) |
| Fechar custo de agente em proposta, testar mudança de prompt/modelo ou enxergar o agente em produção | **SKILL-06 custo e avaliação** (antes da proposta; e antes de publicar qualquer mudança) |

Ordem padrão de trabalho: **04 (pré-voo) → 02 (decisão) → 01 ou 03 (construção; 05 entra quando há RAG) → 06 (custo na proposta + bateria antes de publicar)**.

## Skills

1. `SKILL-01-n8n-fluxo-basico.md` — estrutura mínima profissional de qualquer fluxo n8n (gatilho, dados, erro, aviso).
2. `SKILL-02-agente-ia-arquitetura.md` — como desenhar um agente (modelo, instruções, ferramentas, memória, RAG, guardrails) e quando NÃO usar agente.
3. `SKILL-03-automacao-whatsapp-mei.md` — receita do atendimento WhatsApp para MEI: API oficial, RAG de cardápio/FAQ, transbordo humano.
4. `SKILL-04-pre-voo-automacao.md` — checklist de prevenção obrigatório antes de construir/publicar: custo, erro, LGPD, fallback humano, manutenção.
5. `SKILL-05-rag-operacional.md` — RAG de produção: dois fluxos (ingestão × consulta), chunking, mesmo modelo de embedding, retrieve as tool e quando o pgvector basta.
6. `SKILL-06-custo-e-avaliacao-de-agente.md` — conta do agente em 3 camadas (execuções + tokens + Meta), bateria de avaliação contra regressão e observabilidade com log estruturado.

## Regras do pacote

- **Prevenção antes de construção** (doutrina da casa): a SKILL-04 roda ANTES, não depois.
- Nada de automação de WhatsApp por meios não oficiais (risco de banir o número do cliente).
- Toda automação de cliente nasce com: estimativa de custo recorrente, fluxo de erro com aviso e cláusula de manutenção.
- Preço segue a regra da casa: 20–30% abaixo do mercado pesquisado, nunca abaixo do custo + margem; sinal de 30%.
