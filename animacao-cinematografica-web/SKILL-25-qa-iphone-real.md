# SKILL-25 — QA em aparelho real (o iPhone do PH é o juiz)
**Quando usar:** antes de mostrar qualquer cena ao PH ou ao cliente, e antes de publicar.
**Quando NÃO usar:** durante o desenvolvimento (devtools bastam) — mas NADA é "pronto" sem passar aqui.

## Receita
1. Teste no LINK AO VIVO (Vercel), nunca em arquivo exportado/HTML único — foi assim que a versão pesada "passou" e morreu no celular dele.
2. Roteiro de rolagem completa, nos DOIS sentidos, com flicks rápidos e rolagem lenta: scrub reverso é onde vídeo e preload ruim aparecem.
3. Aparelhos: iPhone real (o do PH) + 1 Android intermediário; larguras 360, 390 e 430px.
4. Redes: Wi-Fi, 4G real na rua (ou throttling Fast 4G como piso) e modo avião no meio do load (a página degrada ou quebra?).
5. Estados especiais: Reduce Motion ligado; economia de dados; bateria fraca (iOS reduz fps); aba em segundo plano e volta.
6. Memória: rolar a página inteira 3× — reload espontâneo da aba = RAM de quadros estourada (SKILL-28).

## Armadilhas
- Testar só no desktop com janela estreita: o Safari iOS tem comportamentos próprios (100vh, pipeline de vídeo, memória) que não existem no simulador.
- Aprovar pela prévia de desktop do VS Code: a prévia que vale é a do aparelho.

## Critérios de aceite
- [ ] PH rolou a página inteira no iPhone dele, ao vivo, sem travar
- [ ] Nenhum reload de aba em 3 passagens completas
- [ ] Reduced-motion e Save-Data testados e registrados com print

## Caso PH
Etapa obrigatória de toda entrega (regra permanente dele: "o link ao vivo no meu celular é o teste").
