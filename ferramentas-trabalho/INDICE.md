# Pacote — Ferramentas de Trabalho (PH Fernandes)

Pacote criado em 14/12/2026 a pedido do PH, **somente a partir de fontes
públicas e oficiais** (documentação oficial do Git em git-scm.com e do GitHub
em docs.github.com; central de ajuda oficial do Figma em help.figma.com e
página oficial do FigJam). Nenhum conteúdo de curso pago foi acessado ou
reproduzido — as skills são método próprio da casa, escrito com as nossas
palavras.

Conhecimento destilado completo:
`~/workspace/base-de-conhecimento/nichos/git-github.md` e
`~/workspace/base-de-conhecimento/nichos/figma.md`
— **ler esses arquivos antes de aplicar as skills pela primeira vez.**

## Mapa rápido — qual usar quando

| Situação | Skill |
|---|---|
| Qualquer trabalho de código com Claude Code: abrir branch, abrir PR, revisar, mesclar, proteger segredos ou recuperar de um erro no repo | **SKILL-01 Git/GitHub** |
| Antes de colar qualquer prompt pro Claude Code que mande ler arquivo, mexer em repo ou mesclar | **SKILL-01 Git/GitHub** (pré-requisitos, passo obrigatório) |
| Decidir, desenhar ou aprovar uma tela (site, landing, app) antes de virar código | **SKILL-02 Figma** |
| Manter o padrão visual marinho + dourado igual em todas as telas e projetos | **SKILL-02 Figma** (design system da marca) |
| Arte avulsa e rápida de Instagram (post/story em modelo pronto), sem tela nem código depois | Canva — fora deste pacote; ver a regra Figma × Canva na SKILL-02 |

Ordem padrão de trabalho num projeto de tela: **02 (desenhar e aprovar) → 01 (construir em branch, PR e merge)**.

## Skills

1. `SKILL-01-git-github.md` — fluxo operacional do PH no Git/GitHub: branch → PR → review → merge, pré-requisitos antes do prompt pro Claude Code, `.gitignore` e segredos, recuperação de erros comuns.
2. `SKILL-02-figma.md` — Figma operacional: auto layout, componentes e variantes, estilos, design system marinho + dourado da marca, protótipo e handoff, e quando usar Figma × Canva.

## Regras do pacote

- **Prevenção antes de construção** (doutrina da casa): pré-requisito conferido ANTES do prompt e tela aprovada ANTES do código — o prompt é a última etapa, nunca a primeira.
- Nada entra na `main` sem PR revisado; merge, delete e force push são decisão do PH, nunca do executor.
- Segredo nunca entra em commit — nem em repo privado, nem "só rapidinho". Vazou: revogar/trocar primeiro, limpar histórico depois.
- Tela que vai virar site/app nasce com auto layout e estilos nomeados; cor e fonte "na mão" são defeito, não atalho.
- Plano gratuito primeiro: Figma Starter e GitHub sem custo cobrem a operação atual; plano pago só com gatilho objetivo registrado (limite de arquivos/biblioteca no Figma, necessidade real no GitHub).
- Preço segue a regra da casa: 20–30% abaixo do mercado pesquisado, nunca abaixo do custo + margem; sinal de 30%.
