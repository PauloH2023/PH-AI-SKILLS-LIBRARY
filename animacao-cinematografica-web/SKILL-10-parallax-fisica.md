# SKILL-10 — Parallax com física (camadas que parecem ter peso)
**Quando usar:** dar profundidade a uma cena (fundo, meio, frente) sem WebGL.
**Quando NÃO usar:** modo reduced-motion (SKILL-22 manda desligar), nem com razões de velocidade agressivas (risco vestibular).

## Receita
1. Máximo 3 planos. Razões de velocidade próximas do scroll: fundo 0,85–0,95, frente 1,0–1,1. Razão < 0,8 já lê como "mundo se mexendo" e enjoa.
2. Implemente com transform apenas: `y = (p - 0,5) * amplitude`, amplitude em px pequena (fundo 30–60px numa cena de 100vh).
3. Com GSAP: um tween scrub por camada na timeline da cena (ease 'none'). Com CSS: `animation-timeline: view()` por camada (SKILL-08).
4. Bordas: cada camada 5–10% maior que o viewport para o deslocamento nunca revelar vazio.

## Armadilhas
- Parallax em `background-position` ou `top` = repaint/layout a cada quadro (jank).
- Camada de TEXTO com parallax sobre foto em movimento: ilegível e cobre o produto — texto fica no plano 1,0 (parado).

## Critérios de aceite
- [ ] Profundidade perceptível sem enjoo em rolagem rápida (testar flick)
- [ ] Nenhuma borda vazia aparece nos extremos da cena
- [ ] Desligado por completo no reduced-motion

## Caso PH
Fundos das cenas do site; profundidade sutil nas demos ASSINATURA.
