# SKILL-04 — Algoritmos e lógica (a base de todo o código da casa)
**Quando usar:** diante de qualquer problema novo de código — regra de negócio, automação para cliente, estudo de Python — e sempre que algo "funcionava no teste e ficou lento/errado com dados de verdade".
**Quando NÃO usar:** para decorar sintaxe de um framework (isso é a documentação dele) ou para otimizar trecho que ninguém mediu — primeiro prove que o trecho é o problema.

## A ideia em 1 frase
Todo programa é uma receita: guardar (variáveis/estruturas), decidir (condicionais), repetir (laços) e medir o crescimento (Big O) — quem domina a receita lê qualquer framework como variação dela.

## Receita (o método, nesta ordem, para qualquer problema)
1. **Decomponha antes de codar:** escreva em português os passos ("pegar os lançamentos → filtrar os do mês → somar por categoria"). Se o passo não cabe numa frase, quebre de novo.
2. **Escolha onde guardar, pela operação principal:** sequência ordenada → lista; fixo → tupla; buscar pela chave → dicionário; "já vi este?"/sem repetição → conjunto; ordem de chegada → fila (`collections.deque`); desfazer/último-primeiro → pilha (lista com `append`/`pop`).
3. **Uma função por tarefa:** nome que diz o que faz, entradas por parâmetro, saída por `return`, nada de depender de variável global escondida.
4. **Decida e repita com a ferramenta certa:** voltas conhecidas → `for`; depende do caminho → `while` (com a condição mudando a cada volta, ou é laço infinito); condição composta se quebra em variável nomeada antes do `if`.
5. **Pergunte o Big O antes de fechar:** "quantos itens isso pode ter de verdade?" e "tem laço dentro de laço sobre os mesmos dados?" Se a busca é por código/chave dentro de um laço, monte um dicionário **uma vez** e transforme O(n²) em O(n).
6. **Use o pronto onde ele existe:** ordenar é `sorted`/`sort` com `key=`; buscar em lista ordenada é busca binária (só com a lista **ordenada** — sem ordem, ela mente); recursão só quando o problema é em árvore e sempre com caso base que diminui o problema.
7. **Teste os casos de borda, não só o feliz:** lista vazia, valor zero, item que não existe, texto onde se esperava número, divisor zero. É nesses casos que o programa profissional se separa do de estudo.
8. **Depure com evidência:** leia o erro de baixo para cima e imprima os valores intermediários do passo suspeito — nunca "chute e rode" três vezes seguidas.

## Armadilhas
- Laço dentro de laço invisível (buscar numa lista a cada item) — o vilão nº 1: passa com 10 itens, morre com 10 mil.
- Modificar a lista enquanto percorre essa mesma lista: item pulado sem nenhum erro.
- Busca binária em lista não ordenada — "às vezes acerta" e por isso demora a ser descoberta.
- Recursão sem caso base (ou sem diminuir o problema): estouro de pilha.
- Erro de um: índice começa em 0 e o último é tamanho − 1.
- Pular esta base e ir direto ao framework: o conceito volta como "magia" na rota, no ORM e no callback.

## Critérios de aceite
- [ ] Problema decomposto em passos escritos antes do código
- [ ] Estrutura de dados escolhida pela operação principal, com o motivo claro
- [ ] Big O do caminho principal declarado (e sem laço quadrático escondido)
- [ ] Casos de borda testados: vazio, zero, ausente e tipo errado
- [ ] Funções com uma tarefa só, parâmetro e `return` — sem global escondida

## Caso PH
É o roteiro dos estudos de Python do PH e a base invisível dos produtos: somar lançamentos por categoria e o "posso comprar?" do LYRA ONE, alertas de vencimento e termômetro do teto no MEI na Mão, e as automações pequenas de clientes MEI (estoque mínimo, lista de cobrança, limpar duplicados). Base teórica: `~/workspace/base-de-conhecimento/nichos/algoritmos-logica.md`.
