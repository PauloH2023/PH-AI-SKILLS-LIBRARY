# SKILL-21 — Degradação graciosa em camadas (ninguém fica de fora)
**Quando usar:** ao arquitetar qualquer página animada: defina as camadas ANTES de codar a camada rica.
**Quando NÃO usar:** nunca — página cinematográfica sem degradação é página que quebra em público.

## As 4 camadas (da mais pobre à mais rica)
1. **Sem JS / crawler / leitor de tela:** documento HTML completo, pôsteres, textos e links reais (SKILL-24).
2. **Reduced-motion ou Save-Data ou 2G/3G:** pôster por cena + reveals por crossfade; scroll nativo. (Truque histórico da Apple: imagem única no lugar da sequência em conexão lenta.)
3. **Celular capaz:** sequência mobile (60–80 quadros), Lenis opcional, sem WebGL pesado.
4. **Desktop/GPU boa:** sequência completa, WebGL onde couber, pós-processamento.

## Receita
1. Detecte capacidades, não aparelhos: `matchMedia('(prefers-reduced-motion: reduce)')`, `navigator.connection`, tentativa real de contexto WebGL, fps medido (SKILL-12).
2. A camada é escolhida no load e pode REBAIXAR em runtime (fps caiu, contexto perdeu) — nunca travar tentando sustentar a camada rica.
3. Cada camada usa os MESMOS textos e CTAs: muda a coreografia, nunca o conteúdo nem a conversão.

## Armadilhas
- Camada pobre = página feia e quebrada: degradação é DESIGN, não abandono — pôsteres são quadros-chave escolhidos a dedo.
- Detectar iPhone pelo user-agent e servir menos: iPhone novo aguenta a camada 4 de canvas; quem decide é capacidade medida.

## Critérios de aceite
- [ ] Testadas as 4 camadas, uma a uma, com prints
- [ ] CTA clicável e legível em todas
- [ ] Nenhuma camada mostra erro, buraco ou texto faltando

## Caso PH
Arquitetura padrão: site, CoxinhAmor, demos.
