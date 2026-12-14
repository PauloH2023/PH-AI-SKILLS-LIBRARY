# SKILL-01 — Backend web com Flask e Django (e quando usar cada um)
**Quando usar:** ao construir o lado servidor de qualquer produto da casa — site com login e banco, API que um app vai consumir, painel administrativo interno.
**Quando NÃO usar:** painel só de leitura de números (é SKILL-03), tela de celular em Python (é SKILL-02) ou página estática sem servidor (não precisa de backend).

## A ideia em 1 frase
Flask é a caixa de ferramentas vazia e Django é a oficina montada: se o produto precisa de login + banco + painel interno, comece de Django; se é um serviço pequeno e isolado, comece de Flask.

## Receita (do zero ao ar, com segurança desde o início)
1. **Teste de decisão, por escrito:** "vou precisar de login, banco e painel interno nas próximas semanas?" Sim → Django. Serviço de uma função só, bem isolado → Flask. Registre o porquê no projeto.
2. **Esqueleto na estrutura oficial:** Django = um projeto com apps por área (contas, produtos, pagamentos); Flask = pacote com blueprints por área. Nada de projeto grande num arquivo só.
3. **Modelo e migração primeiro:** desenhe as tabelas como classes, gere a migração, aplique. Mudou o modelo depois? Migração nova — nunca edite migração já aplicada.
4. **Rotas finas, regra no lugar certo:** a rota recebe, valida e responde; a regra de negócio fica fora da rota, em função/serviço nomeado (base: SKILL-04).
5. **Autenticação da casa, nunca inventada:** use o sistema do framework; senha só com o hash dele; autorização por permissão/grupo testada com uma segunda conta (quem não pode, não vê — provado, não presumido).
6. **Segurança ligada antes do primeiro deploy:** token CSRF em tudo que muda dado, escape de template ligado, segredos (`SECRET_KEY`, senhas, chaves) só por variável de ambiente e fora do Git, validação no servidor de tudo que veio do navegador.
7. **API, se houver:** no Django, DRF com serializer (valida a entrada), viewset e router, paginação e permissão por objeto; no Flask, rotas JSON enxutas com a mesma disciplina de validação.
8. **Testes do caminho que importa:** login, permissão negada, criar/editar/apagar o registro central e a regra de dinheiro do produto — rodando com o cliente de teste do framework.
9. **Deploy como produção, não como teste:** servidor de aplicação (Gunicorn) ou PaaS, nunca o servidor de desenvolvimento; `DEBUG = False`, HTTPS no site inteiro, domínios permitidos explícitos, arquivos estáticos coletados, backup do banco feito **antes** de publicar.

## Armadilhas
- Debug ligado ou servidor de desenvolvimento em produção — vaza código e configuração.
- Remontar o Django peça por peça dentro do Flask (ou usar Django inteiro para uma rota só).
- Consulta dentro de laço (N+1): passa no teste com 10 registros e trava com 10 mil.
- Desligar o CSRF "porque atrapalhou" em vez de incluir o token.
- Admin do Django tratado como painel do cliente final — ele é ferramenta da equipe.

## Critérios de aceite
- [ ] Decisão Flask × Django registrada com o motivo
- [ ] Migrações aplicadas do zero numa base limpa, sem erro
- [ ] Login, permissão negada e CRUD central testados (inclusive com segunda conta)
- [ ] Segredos fora do código/Git; debug desligado; HTTPS ativo no endereço real
- [ ] Backup do banco anterior ao deploy, guardado e identificado

## Caso PH
Backend dos produtos LYRA ONE (API + regra de planos) e MEI na Mão (cadastro, admin de suporte), e painéis internos de clientes MEI. Base teórica: `~/workspace/base-de-conhecimento/nichos/python-web-flask-django.md`.
