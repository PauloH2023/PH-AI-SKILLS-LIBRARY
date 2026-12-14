# SKILL-02 — Figma: telas, design system marinho + dourado e handoff
**Quando usar:** ao decidir, desenhar, revisar ou aprovar qualquer tela que vai virar código (site, landing, app), ao montar/manter o padrão visual da marca e ao preparar o handoff para o prompt de construção com Claude Code.
**Quando NÃO usar:** para arte avulsa e rápida de rede social (post/story em modelo pronto é Canva — ver passo 8), para construir o site em si (Figma entrega desenho, protótipo e medidas; código é outra etapa) nem para rabiscar ideias soltas sem estrutura (isso é FigJam, a etapa antes do Figma).

## A ideia em 1 frase
Tela no Figma não é imagem bonita: é frame com auto layout, peças reutilizáveis e cores/fontes por estilo nomeado — montada assim, ela aprova com o cliente clicando e vira código quase termo a termo.

## Receita
1. **Organizar o arquivo antes de desenhar:** páginas por função ("Telas", "Componentes", "Rascunho" e uma página-lixeira nomeada), nunca um arquivo gigante sem separação. Ideia e fluxo do usuário se pensam antes no FigJam; o desenho para valer é no Figma Design.
2. **Toda tela é frame, nunca grupo solto:** frame define o tamanho real da tela (ex.: 390 px de largura no celular), corta o que passa da borda e recebe auto layout e protótipo. Grupo só junta objetos; frame estrutura.
3. **Auto layout desde o primeiro frame (`Shift+A`):** direção (linha, coluna ou grade), gap e padding definidos. Dominar os três comportamentos — **hug contents** (abraça o conteúdo), **fill container** (estica no espaço do pai) e **fixed** (tamanho travado), com mínimo/máximo quando preciso. Aninhar: botão dentro de cartão, cartões dentro de coluna, coluna dentro da página.
4. **Componentes em vez de cópias:** desenhar a peça uma vez como componente-mãe (botão, cartão, cabeçalho, rodapé); cada uso é instância que herda a mãe. Ajuste pontual se faz pelas propriedades da instância (texto, ligar/desligar ícone, trocar ícone) — **detach é último recurso**, porque instância desmontada nunca mais recebe atualização da mãe.
5. **Variantes só para diferença estrutural ou de estado:** primário × secundário, grande × pequeno, normal × hover × desativado, agrupadas num component set com propriedades nomeadas com clareza (tipo, tamanho, estado — nunca "Property 2"). Nomes com barra (`Botao/Primario/Grande`) criam a hierarquia nos assets. Texto diferente ou ícone opcional NÃO é variante: é propriedade simples.
6. **Estilos nomeados pela função — nada "na mão":** cor e texto entram sempre pelo estilo. Design system da marca (arquivo "Marca PH Fernandes", fonte visual única): cores — fundo marinho principal, marinho escuro (rodapé/contraste), dourado principal (botões/destaques), dourado claro (detalhes), texto claro sobre marinho, texto escuro sobre fundo claro e cor de apoio para erro/alerta; textos — título grande, título de seção, corpo, legenda e botão, com as fontes da marca definidas uma vez. Componentes-base com auto layout: botão primário dourado e secundário de contorno (com variantes), cartão, cabeçalho de seção, selo/etiqueta, campo de formulário e rodapé. Página de capa do arquivo com monograma, regra de uso das cores e exemplos.
7. **Protótipo para aprovar clicando:** na aba Prototype, ligar hotspots (botão, ícone, link) aos frames de destino; cada fluxo com ponto de partida definido (ex.: "entrar", "comprar"). Testar o fluxo inteiro no modo de apresentação antes de mandar o link — é esse link que o cliente abre no próprio celular, sem instalar nada.
8. **Figma × Canva — decidir antes de começar:** Canva para post/story rápido, arte com foto e texto em modelo pronto e material simples e urgente. Figma quando a peça é tela, quando vai virar código, quando o cliente precisa clicar para aprovar ou quando o padrão precisa se repetir em várias telas sem derivar. Fluxo combinado: FigJam (ideia) → Figma (tela + protótipo) → aprovação → construção → Canva (divulgação do projeto pronto, nas cores da marca).
9. **Handoff é combinação, não botão:** entregar telas finais marcadas, componentes nomeados, estilos aplicados (nada solto) e anotações onde o desenho não explica o comportamento. Medidas, distâncias, padding/gap, cores e tipografia saem da inspeção (Dev Mode, `Shift+D`, é plano pago; no gratuito, a inspeção básica do modo de desenho cobre a conferência). O código que o Figma gera é referência de valores para o prompt de construção — nunca a página pronta.
10. **Respeitar o teto do plano Starter:** no máximo 3 arquivos de equipe (Design/Sites somados), histórico de 30 dias, sem biblioteca publicada e sem Dev Mode. Rascunho é ilimitado: rascunho fica em draft; arquivo de equipe é só para projeto ativo (o design system da marca conta como um deles). Virar biblioteca reutilizável entre projetos ou precisar de Dev Mode é o gatilho objetivo para avaliar o plano pago — conferindo o preço vigente na página oficial no dia da decisão.

## Armadilhas
- **Desenhar sem auto layout:** a tela fica bonita na foto e quebra no primeiro texto maior do cliente real.
- **Cor e fonte "na mão":** cada tela com um tom ligeiramente diferente de marinho — sem estilos nomeados, a marca deriva em silêncio.
- **Variante para tudo:** variante para o que era só texto ou ícone opcional multiplica as combinações e explode o component set.
- **Protótipo sem ponto de partida ou com hotspot esquecido:** o erro só aparece na apresentação, já com o cliente olhando.
- **Achar que o Figma entrega o site:** ele entrega desenho, protótipo e medidas. Página pronta, responsiva e testada no celular é a etapa de código (SKILL-01).
- **Estourar o gratuito sem perceber:** criar arquivo de equipe para cada rascunho bate no teto de 3 e trava projeto no meio.
- **Site cinematográfico direto no código sem passar pelo Figma:** repetir o ciclo "construiu, reprovou, reconstruiu" que o PH já viveu — estrutura, textos e comportamento no celular se decidem e aprovam no desenho antes do prompt.

## Critérios de aceite
- [ ] Telas em frames com tamanho real e auto layout (gap/padding definidos, hug/fill/fixed resolvidos)
- [ ] Nenhuma cor ou fonte aplicada "na mão": tudo por estilo nomeado da marca
- [ ] Peças repetidas são componentes/instâncias (sem detach sem motivo); variantes só para estrutura/estado
- [ ] Protótipo com ponto de partida por fluxo, testado de ponta a ponta no modo de apresentação
- [ ] Link do protótipo é o que vai para aprovação do cliente
- [ ] Handoff completo: telas finais marcadas, componentes nomeados, anotações de comportamento e medidas conferidas na inspeção
- [ ] Contagem de arquivos de equipe dentro do limite do Starter (ou decisão de plano pago registrada)

## Caso PH
O design system marinho + dourado vive num arquivo "Marca PH Fernandes" no Figma e alimenta tudo: o site cinematográfico da marca (estrutura de cada seção, textos e comportamento no celular decididos e aprovados no desenho antes de virar prompt pro Claude Code, para não repetir a reprovação da versão pesada de 13/12/2026), as landings de cliente e as telas do LYRA ONE. No plano gratuito, esse arquivo ocupa um dos 3 arquivos de equipe; virar biblioteca publicada é o gatilho para avaliar o pago. Base teórica: `~/workspace/base-de-conhecimento/nichos/figma.md`.
