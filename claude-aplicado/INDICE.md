# Pacote — Claude Aplicado (PH Fernandes)

Pacote criado em 14/12/2026 a pedido do PH, **somente a partir de fontes
públicas e oficiais** (documentação e página oficial de preços da Anthropic
em platform.claude.com / claude.com, documentação do Claude Code e
especificação pública do MCP). Nenhum conteúdo de curso pago foi acessado
ou reproduzido — as skills são método próprio da casa, escrito com as
nossas palavras.

Conhecimento destilado completo: `~/workspace/base-de-conhecimento/nichos/claude-aplicado.md`
— **ler esse arquivo antes de aplicar as skills pela primeira vez.**

## Mapa rápido — qual usar quando

| Situação | Skill |
|---|---|
| Escrever ou revisar um prompt que precisa se comportar (prompt-mestre, system prompt, saída para sistema) | **SKILL-01 prompts-mestre** |
| Configurar ou operar o Claude Code num repositório (CLAUDE.md, comandos, subagentes, hooks, MCP) | **SKILL-02 Claude Code setup** |
| Escolher modelo, estimar custo de API ou desenhar funcionalidade de IA em produto (LYRA ONE, MEI na Mão) | **SKILL-03 decisão de modelo e API** (conferir preços na página oficial a cada uso) |

Ordem padrão de trabalho: **01 (o prompt como contrato) → 02 (o executor configurado) → 03 (modelo e custo, quando houver API/produto)**.

## Skills

1. `SKILL-01-prompts-mestre.md` — prompt que se comporta como especificação: system prompt como contrato, tags XML, few-shot, saída estruturada validada e prompt caching.
2. `SKILL-02-claude-code-setup.md` — Claude Code como executor previsível: CLAUDE.md em níveis, comandos próprios, subagentes nomeados, hooks como cerca mecânica, MCP com curadoria e disciplina do limite semanal.
3. `SKILL-03-decisao-modelo-api.md` — escolha de modelo por tarefa (Haiku/Sonnet/Opus/Fable), custo por MTok, Batch, tool use e visão, com estimativa por funcionalidade.

## Regras do pacote

- **Prevenção antes de construção** (doutrina da casa): prompt nasce de padrão testado (SKILL-01), não do zero a cada tarefa.
- Preço de API é foto, não promessa: **reconfirmar na página oficial da Anthropic antes de qualquer orçamento** — assinatura e API são medidores diferentes e nunca se misturam na conta.
- MCP só com curadoria: servidor desconhecido não se conecta; revisar origem e permissões antes, com escopo de projeto.
- Nada vai ao Claude Code sem o pré-requisito conferido (regra da casa): arquivo no lugar, acesso confirmado, referência lida — o prompt é a última etapa.
- Preço segue a regra da casa: 20–30% abaixo do mercado pesquisado, nunca abaixo do custo + margem; sinal de 30%.
