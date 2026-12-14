# SKILL-01 — Git/GitHub: fluxo operacional do PH (branch → PR → review → merge)
**Quando usar:** em todo trabalho de código da operação — LYRA ONE, site da marca, sites/demos de cliente e a própria biblioteca — sempre que houver branch, commit, PR, merge, segredo ou erro de repo. E obrigatoriamente ANTES de colar qualquer prompt pro Claude Code.
**Quando NÃO usar:** para decidir ou desenhar tela (isso é SKILL-02 Figma) nem para o conteúdo do código em si (arquitetura, segurança de app e refatoração têm skills próprias); esta skill cuida do fluxo e da proteção do repo, não do que o código faz.

## A ideia em 1 frase
O PH não programa direto na `main`: ele prepara, manda o executor trabalhar em branch, confere no PR e só ele aprova o merge — o fluxo é a proteção desse jeito de trabalhar.

## Receita
1. **Pré-requisitos ANTES do prompt (conferir um por um):** o arquivo que o prompt manda ler existe onde o Claude Code vai procurar (PC do PH ou repo certo, na branch certa)? O repo alvo está nomeado sem ambiguidade? A branch de trabalho está definida? Se qualquer resposta for "não", corrigir a preparação primeiro — o prompt é a última etapa.
2. **Atualizar a base:** `git switch main` + `git pull` antes de abrir branch nova. Branch nasce da `main` atualizada, nunca de uma `main` velha.
3. **Criar a branch com nome que diga o assunto** (ex.: `correcao-login`, `landing-aguia-cell`). Nunca trabalhar direto na `main`.
4. **Trabalhar em commits pequenos:** um assunto por commit, mensagem que explica o motivo (não "alteração"). Antes de commitar, escolher arquivo por arquivo com `git add` e revisar com `git diff --cached` — proibido `git add .` automático.
5. **Enviar e abrir o PR:** `git push -u origin <branch>` e abrir o PR no GitHub com título claro e descrição com: o que mudou, por que mudou e como testar. Não terminou? Abrir como **draft** — draft não mescla.
6. **Review de verdade:** ler o diff linha a linha, conferir se as checagens automáticas (Actions/testes) estão verdes e testar o que a descrição promete. Correção pedida vira commit novo na mesma branch — o PR se atualiza sozinho. Teste vermelho = PR não mescla.
7. **Merge é decisão do PH:** só com review aprovado e checagens verdes. Escolher o modo consciente: merge commit (guarda o histórico da branch), squash (um commit só, histórico limpo) ou rebase and merge (linha reta, sem commit de merge). Executor nunca mescla, apaga ou dá force push por conta própria.
8. **Fechar o ciclo:** merge confirmado → apagar a branch no GitHub e no computador, nessa ordem. Se o PR resolve uma issue, citar "fecha a #N" na descrição para ela fechar sozinha no merge.
9. **`.gitignore` e segredos desde o primeiro commit:** todo repo novo nasce com `.gitignore` commitado contendo `.env`, dependências e arquivos gerados, mais um `.env.example` sem valores reais mostrando as variáveis esperadas. Acesso ao GitHub com autenticação forte; no terminal, chave SSH ou token de escopo mínimo — nunca senha ou token dentro do código ou de script.
10. **Actions mínimo viável:** um workflow em `.github/workflows/` rodando os testes a cada PR. Segredo que o workflow precisa entra nas configurações do repo como secret, nunca escrito no YAML.

## Armadilhas
- **Prompt sem pré-requisito:** mandar o executor ler brief que só existe em outro lugar (ou sem dizer repo/branch) trava a fila — é erro de preparação, não de Git.
- **Segredo commitado "resolvido" apagando o arquivo:** o segredo continua visível nos commits antigos e em qualquer clone. Apagar o arquivo não resolve nada.
- **Achar que `.gitignore` limpa o passado:** ele só bloqueia arquivo ainda não acompanhado; arquivo já commitado sai do acompanhamento com `git rm --cached` antes.
- **Vazamento tratado na ordem errada:** limpar histórico antes de revogar é inútil — a ordem oficial é revogar/trocar o segredo primeiro e só depois avaliar a limpeza.
- **Branch velha demais:** branch de semanas diverge da `main`, acumula conflito e vira PR irrevisável. Branch curta, PR pequeno, merge frequente.
- **Force push sem coordenação:** reescreve o histórico que outras sessões têm como base; trabalho some e clone antigo recontamina o repo no próximo push.
- **Confundir Git com GitHub:** branch/commit/merge são do Git; PR, issue e Actions são do GitHub. Procurar o recurso no lugar errado faz parecer que "não existe review".
- **Apagar a branch antes de confirmar o merge:** a ordem segura é merge confirmado → apagar.

## Critérios de aceite
- [ ] Pré-requisitos conferidos antes do prompt (arquivo acessível, repo e branch nomeados)
- [ ] Trabalho feito em branch nomeada, nunca direto na `main`
- [ ] Commits pequenos, um assunto cada, com mensagem que explica o motivo
- [ ] PR com título claro e descrição (o que mudou, por que, como testar); draft enquanto não terminou
- [ ] Checagens/Actions verdes e review feito antes do merge
- [ ] Merge, delete e force push aprovados explicitamente pelo PH
- [ ] Branch apagada (GitHub e local) somente após o merge confirmado
- [ ] `.gitignore` commitado e nenhum segredo no diff (`.env` fora, `.env.example` sem valores)

## Caso PH
É o fluxo real da operação: PH aprova e cola prompts pro Claude Code, que executa em branch e devolve PR para conferência — aplicado no LYRA ONE, no site da marca, nos repos de cliente/demo e na biblioteca de skills. Inclui a lição registrada na casa (prompts das landings, 13–14/12/2026): prompt que mandava ler brief inexistente no PC do PH travou a fila; daí o passo 1. E a regra de segredos nasceu do caso real de chaves antigas em histórico nos repos dele: revogar primeiro, tratar limpeza de histórico como cirurgia planejada. Base teórica: `~/workspace/base-de-conhecimento/nichos/git-github.md`.
