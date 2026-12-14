# FICHA — Hairline

- **Repo:** https://github.com/lucasmarkes/hairline
- **Site:** https://hairline.lucasmarkes.com
- **Autor:** Lucas Markes
- **Estrelas:** 4.889 (API do GitHub, 13/12/2026) · **Licença:** MIT · **Custo:** gratuito
- **Verificado em:** 13/12/2026

## O que é de verdade

Duas coisas num repo só:

1. **Uma biblioteca de 33 figuras isométricas de linha** (traço fino, sem
   preenchimento) que **reagem ao ponteiro do mouse** — bandeja de cartas que
   se levanta sob o cursor, campo de pilares que sobe ao redor dele etc.
   Serve para React ou página web comum.
2. **Duas skills para agentes** (Claude Code, Cursor, Codex):
   - `hairline-create` — cria uma figura nova a partir de **uma frase**
     (ex.: `/hairline-create um funil de vendas`); propõe 2–3 conceitos,
     constrói a escolhida e entrega **um único HTML autocontido**.
   - `hairline-adopt` — pega um SVG existente (ícone, logo) e o reconstrói
     como figura Hairline que responde ao mouse.

## As 10 regras (o coração do método)

1. Áreas de toque (hit areas) que **não se movem**.
2. Movimento que **se espalha pela distância** ao cursor (perto reage mais).
3. Alcance da reação **limitado** (clamp) — nada de exagero.
4. **Um único traço claro** como único destaque: sem preenchimento, gradiente,
   brilho ou sombra.
5. **Pose de repouso desenhada** — a figura parada também é bonita.
6. Ordem de pintura honesta (o que está atrás, pinta atrás).
7. **Nada de loops fora da tela** (performance).
8. Dois relógios: o da reação ao ponteiro e o da animação própria não se
   atropelam.
9. **Cantos arredondados** em tudo.
10. **Nenhuma palavra, número ou logo dentro da figura** (exceção: figura
    criada de um logo via `hairline-adopt`).

Toda figura aceita as mesmas 5 opções: `intensity` (0–1), `theme`
(auto/light/dark), `label`, `onRead` e `play` (a figura percorre o próprio
movimento sozinha — importante para telas sem mouse).

Easing de referência do sistema: `cubic-bezier(0.32, 0.72, 0, 1)` em ~700 ms.

## Como instalar (SÓ com aprovação do PH)

```bash
npx skills add lucasmarkes/hairline
# figuras prontas, no projeto:
npm i @lucasmarkes/hairline
# ou via shadcn:
npx shadcn@latest add https://hairline.lucasmarkes.com/r/<figura>.json
```

## Como o Claude deve usar nos projetos do PH

- Usar como **detalhe decorativo pontual** (uma seção, um rodapé criativo) em
  páginas de público majoritariamente **desktop**.
- Ao criar figura nova, seguir o fluxo da skill: conceitos → escolha → build
  → checagem das 10 regras → teste visual no navegador.
- Sempre configurar `play` para a figura ter vida própria onde não há cursor.

## Limites honestos

- ⚠️ **A interação é por cursor.** O público dos clientes do PH é
  mobile-first: no celular não há ponteiro, e a graça principal se perde.
  Nunca usar como peça central de landing de cliente.
- É **um estilo só** (linha isométrica fina): não faz ilustração completa,
  foto nem vídeo — e não combina com a linguagem fotográfica/cinematográfica
  da marca PH Fernandes. Uso eventual e decorativo, fora das cenas principais.
