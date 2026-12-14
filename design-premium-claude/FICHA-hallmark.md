# FICHA — Hallmark

- **Repo:** https://github.com/Nutlope/hallmark
- **Site:** https://www.usehallmark.com
- **Autor:** Nutlope / Together AI
- **Estrelas:** 70.024 (API do GitHub, 13/12/2026) · **Licença:** MIT · **Custo:** gratuito
- **Verificado em:** 13/12/2026

## O que é de verdade

Uma **skill de design anti-"AI slop"** para Claude Code, Cursor, Codex e
OpenCode. Ela não é um gerador de temas solto: é um processo com portões
(gates) que impede a página de sair com cara de template gerado por IA.

## O método (resumo)

1. **Sorteio de temas:** de um catálogo de **50 temas** (cada tema é um
   "material" completo — papel/fundo, tipografia, cor, superfícies,
   componentes próprios e textura, com foto de uma página pronta), a skill
   oferece 3 que combinam com o pedido. Tema é material, **não layout**: o
   mesmo tema gera páginas diferentes, porque quem manda é a tarefa do
   visitante.
2. **Modo custom:** dizendo "custom", ela abandona os temas e projeta só a
   partir do pedido, guiada por uma direção curta (`direction.md`): achar a
   **uma ideia que só aquele cliente tem** e deixar essa ideia comandar a
   página inteira.
3. **Gates em 3 níveis:**
   - **Floor (nunca passa):** contraste, foco visível, `prefers-reduced-motion`,
     fatos inventados, layout quebrado no celular.
   - **Reflex (padrão que o modelo repete sem pensar):** pode ser quebrado,
     mas só com motivo registrado.
   - **Finish:** detalhes de acabamento que nunca bloqueiam a entrega.
4. **Lint no navegador real:** ao final, a página é testada contra os "tells"
   de design de máquina: eyebrow (rotulozinho em caixa alta) acima de todo
   título, uma palavra colorida no meio do headline, página só de molduras
   vazias ou só de fotos, hero que não cabe na tela, formulário que agradece
   sem enviar nada, captura de e-mail no fim de toda página etc. Um revisor em
   contexto novo dá a palavra final.
5. **Fotos reais:** inclui 755 fotografias de licença aberta, escolhidas por
   assunto e creditadas na página.

## Como instalar (SÓ com aprovação do PH)

```bash
npx skills add nutlope/hallmark -g
# ou só para o Claude Code:
npx skills add nutlope/hallmark -g --agent claude-code
# ou como plugin, dentro do Claude Code:
/plugin marketplace add nutlope/hallmark
/plugin install hallmark@hallmark
```

Cai em `~/.claude/skills/hallmark`. Invocar: `/hallmark <pedido>` ou descrever
uma construção nova; redesign e auditoria são chamados pelo nome.

## Como o Claude deve usar nos projetos do PH

- **Início de landing de cliente:** rodar o Hallmark antes de escrever código;
  deixar o sorteio propor 3 temas e escolher com base no ramo do cliente
  (barbearia ≠ salão ≠ loja de salgados). Registrar o tema escolhido no brief.
- **Site da marca / peças cinematográficas:** usar o modo **custom** — a
  identidade marinho+dourado e o scrollytelling já são a "ideia só nossa";
  os gates Floor/Reflex continuam valendo (acessibilidade, mobile, nada de
  fato inventado).
- **Combinar com o pacote de animação:** Hallmark decide material e
  composição; o pacote `animacao-cinematografica-web` decide movimento,
  orçamento de bytes e performance. Um não substitui o outro.
- **Revisão:** o modo auditoria do Hallmark e o Unslop se sobrepõem; usar um
  dos dois por entrega, não os dois em sequência.

## Limites honestos

- Os temas são arquivos de até 8 KB de referência visual — não são templates
  prontos de código; o Claude continua construindo a página.
- Projeto jovem (repo criado em abr/2026) e em evolução rápida (v2 recente):
  revisar o README a cada poucos meses.
