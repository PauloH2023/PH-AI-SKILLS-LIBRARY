# FICHA — 21st.dev MCP

- **Site:** https://21st.dev · **Preços:** https://21st.dev/pricing
- **Docs do MCP:** https://help.21st.dev/ai/mcp
- **Plugin Claude Code:** https://github.com/21st-dev/claude-code-plugin (Apache-2.0)
- **Endpoint MCP:** `https://21st.dev/api/mcp` (HTTP, JSON-RPC 2.0)
- **Verificado em:** 13/12/2026

## O que é de verdade

Um **marketplace de componentes de interface** (React + Tailwind, estilo
shadcn) com um **servidor MCP hospedado** que conecta o catálogo direto ao
editor/agente. O catálogo oficial anuncia **12.000+ componentes, temas e
templates** (a alegação de "10 mil+" confere), além de busca de logos SVG e
17.500+ ícones. Não é open source: é um SaaS — o repo antigo `21st-dev/magic-mcp`
(7.008 estrelas, ISC) virou apenas uma ponte para este servidor.

## As ferramentas do MCP

- `find` — busca componentes, temas, templates e seções de site; com um id,
  devolve o código daquele item.
- `show` — mostra algumas opções para a pessoa escolher (galeria/formulário/
  lista numerada, conforme o cliente).
- `create` — gera UI nova com a IA da 21st quando a busca não acha nada perto
  (consome créditos de IA; exige plano com IA).
- `check` — revisa código de UI contra as regras de design da 21st.
- `more` — acesso a todas as demais ferramentas (bibliotecas de time,
  publicação, uso etc.).

Autenticação: OAuth (Claude Code/Desktop, Codex) ou header `x-api-key` com
chave de https://21st.dev/settings/api-keys.

## Custo real (página oficial de preços, dez/2026)

| Plano | Preço | O que libera |
|---|---|---|
| Free | US$ 0 | Navegar e buscar tudo; **só 2 cópias/instalações de componente por dia** (web + MCP + CLI somados); sem IA; 5 revisões do Design Bug Bot |
| Builder | **US$ 6/mês no anual** (US$ 72/ano) ou US$ 8/mês no trimestral | Cópias e instalações **ilimitadas**, ícones, shaders/gradientes; sem créditos de IA |
| Builder + AI | US$ 15 / 30 / 60 por mês no anual | Builder + 500 / 1.000 / 2.000 créditos de IA por mês (extra: US$ 5 por 100) |
| Team | US$ 7,50 por assento/mês no anual | Coleções compartilhadas, componentes privados, admin |

⚠️ **Não existe plano mensal:** só trimestral ou anual. Todo preço "por mês"
é média dentro do compromisso.

## Como instalar (SÓ com aprovação do PH)

```bash
# via plugin, dentro do Claude Code:
/plugin marketplace add 21st-dev/claude-code-plugin
/plugin install 21st@21st
# depois: /mcp → servidor 21st → Authenticate (login no navegador)

# ou via CLI:
npx @21st-dev/cli@latest init --client claude
```

## Como o Claude deve usar nos projetos do PH

- **Projetos React:** ao montar uma landing/app React, primeiro `find` por
  seções prontas (hero, preços, depoimentos, FAQ, rodapé) antes de desenhar do
  zero; adaptar o código ao tema do cliente em vez de colar cru.
- **Free como vitrine:** usar a busca (grátis e ilimitada) para inspiração e
  referência visual, sabendo que só 2 códigos/dia saem sem pagar.
- Antes de qualquer assinatura, **reconfirmar a necessidade**: o plano que
  destrava produção é o Builder anual (US$ 72 de uma vez).

## Limites honestos

- Componentes são **React/Tailwind**: os sites cinematográficos do PH
  (HTML/JS puro + scrollytelling em canvas) quase não aproveitam — o encaixe
  bom é em projeto React.
- Colar componente de marketplace sem adaptação recria justamente a "cara de
  template" que o posicionamento da marca proíbe: sempre passar pelo crivo
  do Hallmark/Unslop depois.
- Serviço de terceiro com preço em dólar e sem mensal: decisão de custo é do
  PH, com a conta feita antes (regra da casa).
