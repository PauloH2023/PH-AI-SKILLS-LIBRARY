# SKILL-28 — Memória mobile: o limite invisível das sequências
**Quando usar:** ao dimensionar qualquer sequência de quadros ou cena WebGL para celular.
**Quando NÃO usar:** nunca ignore — é a causa nº 1 de "funciona no meu PC e fecha no celular".

## A matemática
RAM decodificada de uma sequência = largura × altura × 4 bytes × nº de quadros.
- 150 quadros 1920×1080 ≈ 1,24 GB → o Safari iOS MATA a aba (limite por aba é uma fração disso).
- 80 quadros 960×540 ≈ 166 MB → zona de atenção; com o resto da página, ainda arriscado em aparelhos de 3 GB.
- Regra prática PH: set mobile ≤ 80 quadros, ≤ 960px de largura, e DESCARREGUE quadros de cenas distantes.

## Receita
1. Janela de residência: mantenha decodificados só os quadros da cena atual ± vizinhança; ao sair da cena, libere (`img.src = ''` / deixe o GC trabalhar soltando referências).
2. Prefira desenhar de `ImageBitmap` (decode fora da thread principal, memória gerenciável com `.close()`).
3. WebGL: texturas contam no mesmo orçamento — comprima (KTX2/Basis) e faça dispose.
4. Monitore: rolagem completa 3× sem reload da aba (SKILL-25) é o teste de fumaça oficial.

## Armadilhas
- "Preload de tudo" (conselho comum de tutorial desktop) = crash garantido no mobile.
- Spritesheet gigante parece economia, mas decodifica INTEIRA de uma vez: some a área total antes de adotar.

## Critérios de aceite
- [ ] Cálculo de RAM do set mobile documentado no projeto e ≤ ~150 MB por cena
- [ ] Quadros de cenas fora da viewport são liberados (verificar no memory profiler)
- [ ] 3 passagens completas sem reload

## Caso PH
Dimensionamento de todas as sequências (site e CoxinhAmor).
