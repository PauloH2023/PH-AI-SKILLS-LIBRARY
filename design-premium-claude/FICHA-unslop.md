# FICHA — Unslop

- **Repo:** https://github.com/heydamir/unslop
- **Site:** https://heydamir.design/unslop
- **Autor:** Damir Sokolovsky (@heydamir), designer
- **Estrelas:** 29.867 (API do GitHub, 13/12/2026) · **Licença:** CC BY 4.0 · **Custo:** gratuito
- **Verificado em:** 13/12/2026

## O que é de verdade

Uma **skill para Claude Code, Codex e Google Antigravity** que transforma
interface com cara de "feita por IA" em interface com cara de projetada. Não é
um app: é uma pasta de instruções (`SKILL.md` + referências + 2 scripts
opcionais) que faz o agente trabalhar como um designer fazendo *redline*
(revisão marcada) de uma tela.

## O método (resumo)

1. **Olhar:** roda a tela e captura screenshot (com só um link, usa script
   com Playwright; com só um print, reconstrói a tela em HTML).
2. **Auditar:** percorre a lista de referência com **78 sinais de slop em 11
   grupos** (superfícies e cor, tipografia, ícones, espaçamento, texto,
   componentes, landing pages, visuais, movimento etc.) e anota **um achado
   por linha, com o lugar no código**. Sinais típicos: gradiente roxo, brilhos
   e sombras coloridas, emoji como ícone, texto "gritado", valores de
   espaçamento únicos e aleatórios.
3. **Medir o estrago:** slop pesado → processo completo; slop leve → modo
   *polish* (mantém paleta, tipo e layout); **sem slop → a skill diz isso e
   dá no máximo 2–3 sugestões pequenas** (não redesenha à toa).
4. **Direção em 5 linhas — e para:** produto, caráter, mundo, momentos e
   assinatura, derivados **do que o produto faz** (nunca da moda). Palavras
   como "clean, moderno, premium, minimalista" são proibidas nessa etapa
   porque descrevem qualquer template. **Espera a aprovação antes de editar.**
5. **Corrigir em 9 passes, nesta ordem:** 1) espaçamento (grade de 4px, nada
   de valores únicos tipo `mt-[13px]`), 2) cor (uma rampa neutra tingida, 3
   papéis de texto, 1 destaque usado raramente, sem gradiente cor→cor, sem
   brilho), 3) ícones, 4) texto/copy, 5) tipografia, 6) layout, 7) detalhes,
   8) visuais, 9) movimento.
6. **Conferir e relatar:** checklist final, nova renderização (no máximo 3 por
   rodada), comparação contra a auditoria e relatório curto por passe.
   Opcional: vídeo "story" de ~10 s mostrando a tela se transformando com as
   marcações.

**O que a skill se recusa a fazer:** renomear o produto, mudar funções,
conteúdo ou ordem das seções, inventar dados ou alegações, redesenhar tela
que a auditoria achou limpa.

## Como instalar (SÓ com aprovação do PH)

```bash
git clone https://github.com/heydamir/unslop
cp -r unslop/skills/unslop ~/.claude/skills/
# ou como plugin:
claude plugin install unslop --marketplace heydamir/unslop
# ou via skills:
npx skills add heydamir/unslop --skill unslop
```

Funciona em React, Next.js, Vue, Svelte, Tailwind e HTML/CSS puro.

## Como o Claude deve usar nos projetos do PH

- **Portão final de qualidade das landings:** depois da construção (e das
  skills do pacote de animação), rodar o Unslop na página do cliente antes de
  gerar a prévia para aprovação do PH. A auditoria linha a linha vira parte
  do relatório de entrega.
- **Respeitar a parada da direção:** as 5 linhas de direção voltam para
  validação (do PH ou do brief do cliente) antes dos 9 passes — não pular.
- **HTML puro incluído:** diferente do 21st.dev e do Astryx, o Unslop serve
  nos sites cinematográficos em HTML/JS do PH sem adaptação de stack.

## Limites honestos

- Licença **CC BY 4.0**: usar é grátis, mas qualquer cópia/adaptação da
  própria skill precisa **manter o crédito** a Damir Sokolovsky.
- Há sobreposição com o modo auditoria do Hallmark: por entrega, usar um dos
  dois como revisor — Hallmark quando a página nasce com ele, Unslop quando a
  página já existe.
- A skill foi verificada contra README e SKILL.md públicos; o primeiro uso
  real num projeto do PH é o teste de verdade do encaixe.
