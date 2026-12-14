# Pacote — Cloud e No-Code: AWS, Bubble e FlutterFlow (PH Fernandes)

Pacote criado em 14/12/2026 a pedido do PH, **somente a partir de fontes
públicas e oficiais** (aws.amazon.com e docs.aws.amazon.com, bubble.io e
manual.bubble.io, flutterflow.io e docs.flutterflow.io — incluindo as páginas
oficiais de preços, conferidas na web em 14/12/2026). Nenhum conteúdo de curso
pago foi acessado ou reproduzido — as skills são método próprio da casa,
escrito com as nossas palavras.

Conhecimento destilado completo: `~/workspace/base-de-conhecimento/nichos/aws.md`,
`~/workspace/base-de-conhecimento/nichos/bubble.md` e
`~/workspace/base-de-conhecimento/nichos/flutterflow.md`
— **ler o arquivo do nicho antes de aplicar a skill pela primeira vez.**

## Mapa rápido — qual usar quando

| Situação | Skill |
|---|---|
| Avaliar ou usar um serviço AWS (e-mail, arquivos, função, servidor simples) sem fatura-surpresa | **SKILL-01 AWS fundamentos** (sempre com budget e alarme antes do 1º recurso) |
| Validar produto ou montar sistema web simples rápido, sem código, aceitando ficar na plataforma | **SKILL-02 Bubble** |
| App Android/iPhone de cliente MEI ou protótipo mobile que pode virar código Flutter de verdade | **SKILL-03 FlutterFlow** |
| Produto principal da casa, com valor no código próprio (ex.: LYRA ONE) | **Nenhuma das três** — seguir em código com Vercel/Supabase |

Ordem padrão de trabalho: **decisão primeiro (a skill responde se a plataforma serve) → custo recorrente por escrito → construção → aceite**.

## Skills

1. `SKILL-01-aws-fundamentos.md` — conta segura (root/MFA/IAM), budget e alarme antes de tudo, escolha da peça certa (SES, S3+CloudFront, Lambda, Lightsail, Amplify) e quando AWS é complexidade desnecessária perto de Vercel/Supabase.
2. `SKILL-02-bubble.md` — app web no-code completo: banco bem modelado, privacy rules primeiro, workflows e workload sob controle, com a regra de saída (sem exportação de código) escrita desde o dia 1.
3. `SKILL-03-flutterflow.md` — app mobile visual sobre Flutter com backend Supabase/Firebase: segurança no banco (RLS), planos que liberam código/lojas e exportação tratada como transição de mão única.

## Regras do pacote

- **Prevenção antes de construção** (doutrina da casa): custo recorrente estimado e conferido na página oficial de preços ANTES de cotar ou construir — preço de plataforma muda (o free tier da AWS mudou em 2025; Bubble e FlutterFlow renomearam planos em 2026).
- Conta, assinatura e fatura da plataforma ficam **em nome do cliente** em projeto de cliente; nada de plataforma de cliente na conta pessoal/PJ da casa sem contrato dizendo quem paga.
- Toda proposta com plataforma de terceiro nasce com: custo mensal total (plano + consumo + backend + lojas), regra de saída escrita e cláusula de manutenção.
- Preço segue a regra da casa: 20–30% abaixo do mercado pesquisado, nunca abaixo do custo + margem; sinal de 30%.
- Nada de prometer exportação onde ela não existe: Bubble não exporta código; FlutterFlow exporta código gerado que exige limpeza; AWS é sua desde que a conta seja sua.
