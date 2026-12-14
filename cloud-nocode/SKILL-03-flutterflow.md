# SKILL-03 — FlutterFlow: app mobile visual que pode virar código de verdade
**Quando usar:** para app Android/iPhone de cliente MEI com prazo/orçamento curtos (catálogo com pedido, agendamento, fidelidade simples) e para protótipo mobile dos produtos da casa — quando faz diferença o app gerar código Flutter exportável em vez de ficar preso na plataforma.
**Quando NÃO usar:** quando a lógica complexa É o diferencial do produto (regra financeira delicada, offline complicado, animação muito específica) — aí o visual vira remendo e Flutter/código próprio é mais honesto; nem quando ninguém da operação vai aprender o mínimo de Dart, porque o primeiro pedido fora do padrão vira bloqueio total. Produto em código com Vercel/Supabase que já funciona não se migra para cá "para experimentar".

## A ideia em 1 frase
FlutterFlow é uma rampa, não uma sala fechada: constrói-se visual sobre Flutter com o banco fora da plataforma (Supabase/Firebase) e, nos planos pagos, o código sai junto — mas sai gerado por máquina, e continuar fora é transição de mão única, não botão de ida e volta.

## Receita (da decisão à loja)
1. **Teste de decisão:** o app é mobile-first e de lógica simples/média? Precisa de loja (Android/iPhone) de verdade? Exportar código um dia é requisito ou só conforto? Se a resposta pedir lógica pesada no aparelho, vá de código; se pedir só web rápida sem código, avalie a SKILL-02 (Bubble) antes.
2. **Custo total antes do preço:** FlutterFlow (Basic US$ 29/mês no anual já libera código, APK e lojas; Pro US$ 60 libera GitHub/VS Code; conferir a página oficial no dia) + backend (Supabase/Firebase tem plano próprio) + contas das lojas. Projeto de cliente nunca é cotado no Free: sem plano pago não há código, APK nem loja. Assinatura e contas (loja e backend) em nome do cliente.
3. **Backend primeiro, com segurança no banco:** criar o projeto Supabase (padrão da casa — mesmo banco do LYRA ONE) ou Firebase, desenhar tabelas/coleções e ligar **RLS/regras no banco desde o primeiro dia**. Esconder botão na tela não protege nada: a chave pública viaja dentro do app e qualquer um pode chamar a API direto. Segredo e regra de dinheiro moram no servidor (função no backend), nunca no app.
4. **Construir com disciplina de estado:** temas e componentes reutilizáveis para consistência; cada dado no seu lugar (estado de página, de componente ou do app) — tudo no estado global vira o mesmo nó que depois aparece no código exportado. Lógica visual curta; o que passar do visual vira função/ação/widget em Dart, nomeado e testado.
5. **GitHub do jeito certo (plano Pro+):** o envio escreve na branch `flutterflow` e a sobrescreve no envio seguinte — edição manual vive em branch separada e entra por junção revisada. Nunca editar a branch gerada esperando que ela sobreviva.
6. **Publicar contando o que o construtor não faz:** conta de desenvolvedor do cliente ativa, política de privacidade, exclusão de conta/dados e tempo de revisão das lojas entram no prazo prometido. Testar em aparelho real (Android e iPhone do público), não só no preview do navegador.
7. **Exportação como decisão, não acidente:** se o projeto for sair da plataforma, exportar tudo (todas as branches e arquivos), confirmar que backend e contas das lojas são do dono do app, compilar e publicar uma versão fora do FlutterFlow ANTES de cancelar a assinatura — e orçar a limpeza do código gerado (arquivos longos, pasta de ajudantes `flutter_flow/`, estado global) como trabalho de programador, não como "grátis".

## Armadilhas
- Achar que código exportado é código limpo: ele roda, mas é verboso e acoplado aos ajudantes do FlutterFlow; manter sem refatorar encarece cada tela nova.
- Duas fontes da verdade: editar no visual e no código ao mesmo tempo sem disciplina de branch quebra o app.
- Segurança só na tela e cálculo de preço/desconto dentro do app — fraudável por quem inspecionar o aplicativo.
- Cotar só a assinatura do construtor e esquecer backend + lojas + serviços: é o erro do "plano barato" com outro nome.
- Prometer prazo de loja sem contar revisão, política de privacidade e exclusão de dados, que o construtor não resolve.

## Critérios de aceite
- [ ] Decisão FlutterFlow x Bubble x código registrada, com o motivo em 1 frase
- [ ] Custo mensal total (construtor + backend + lojas) em contrato, contas em nome do cliente
- [ ] RLS/regras do backend ligadas e provadas com segunda conta antes de qualquer usuário real
- [ ] Nenhum segredo nem regra de dinheiro dentro do app; regra sensível roda no servidor
- [ ] App provado em aparelho Android real (e iPhone, se for o público) com o fluxo principal completo
- [ ] Se houve exportação: build fora da plataforma compilado e publicado antes de encerrar a assinatura

## Caso PH
Oferta de app para cliente MEI (ex.: catálogo com pedidos de uma loja de bairro) nasce aqui: tela em FlutterFlow sobre Supabase em nome do cliente, com a frase de venda que o Bubble não permite — "o código é exportável" — sempre acompanhada da verdade sobre a limpeza. Para os produtos da casa, FlutterFlow é a bancada de protótipo mobile (ex.: fluxo de uma variação do MEI na Mão) que não joga o aprendizado fora se a ideia validar. Base completa: `~/workspace/base-de-conhecimento/nichos/flutterflow.md`.
