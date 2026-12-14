# SKILL-02 — Apps Python com Kivy (protótipo e ferramenta interna)
**Quando usar:** ferramenta interna e offline em aparelho conhecido, ou protótipo rápido de tela usando só Python — depois de passar no teste de decisão abaixo.
**Quando NÃO usar:** produto público/pago da casa, com login, pagamento ou pretensão de loja — o padrão é web/PWA (ou FlutterFlow quando o caso pede app); Kivy não é fundação de produto do PH.

## A ideia em 1 frase
Kivy desenha a própria tela e roda o mesmo código em PC e Android: perfeito para ferramenta interna e laboratório de estudo, com teto conhecido de visual nativo, desempenho e ecossistema.

## Teste de decisão (antes de escrever qualquer tela)
1. Vai para o público, com conta ou pagamento? **Sim** → pare: web/PWA ou FlutterFlow. **Não** → continue.
2. É interno/offline, num aparelho conhecido, e a equipe só tem Python? **Sim** → Kivy é candidato legítimo. **Não** → reavalie a alternativa web.
3. Precisa parecer app nativo de loja ou usar recurso muito específico do aparelho? **Sim** → Kivy é a ferramenta errada, diga isso antes de vender.

## Receita (da tela ao APK de teste na primeira semana)
1. **Esqueleto:** classe `App`, `build()` devolvendo o widget raiz, `ScreenManager` se houver mais de uma tela.
2. **Tela em KV, lógica em Python:** o arquivo `.kv` descreve a árvore de widgets (indentação = quem está dentro de quem; `root`, `self`, `app`); regra de negócio nunca mora no `.kv`.
3. **Tamanho relativo desde o primeiro widget:** `size_hint`/`pos_hint` e unidades `dp`/`sp` — pixel fixo quebra em qualquer outro aparelho.
4. **Visual de app com KivyMD** quando a tela for para Android: conferir a compatibilidade de versão Kivy × KivyMD antes de montar a tela inteira.
5. **Empacote cedo, não no fim:** na primeira semana, `buildozer init`, preencher o `buildozer.spec` (nome, pacote, versão, `requirements` com TODAS as bibliotecas, permissões do Android, ícone) e gerar um APK de teste — mesmo com a tela vazia. Buildozer é Linux/macOS (Windows, só via WSL).
6. **Teste no aparelho real:** instalar o APK no celular de destino e usar com o dedo — rolagem, teclado, voltar — não só no emulador/PC.
7. **Se um dia for publicar:** build de release, AAB assinado, e a chave de assinatura guardada com backup identificado (sem ela, não existe atualização do app).

## Armadilhas
- Deixar o Buildozer para a véspera: biblioteca que funciona no PC e não compila para Android é o erro clássico do nicho.
- Esquecer biblioteca no `requirements` ou permissão no `.spec`: no PC roda, no celular quebra.
- Trabalho pesado (rede, cálculo longo) na hora do toque, travando a tela inteira.
- Prometer ao cliente "app igual ao dos grandes" — o limite do visual não nativo se declara antes da venda, nunca na entrega.

## Critérios de aceite
- [ ] Teste de decisão registrado (por que Kivy, e não PWA/FlutterFlow)
- [ ] APK de teste gerado na primeira semana e instalado no aparelho real de destino
- [ ] `buildozer.spec` conferido: requirements completos, permissões e ícone corretos
- [ ] Telas testadas em pelo menos 2 tamanhos de aparelho, sem quebra de layout
- [ ] (Se publicar) chave de assinatura guardada com backup identificado

## Caso PH
Laboratório dos estudos de Python do PH e ferramentas internas offline (ex.: conferência de estoque em aparelho da empresa) — nunca a base do LYRA ONE ou do MEI na Mão. Base teórica: `~/workspace/base-de-conhecimento/nichos/apps-python-kivy.md`.
