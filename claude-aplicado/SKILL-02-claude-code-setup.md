# SKILL-02 — Claude Code setup (CLAUDE.md, comandos, subagentes, hooks e MCP)
**Quando usar:** ao montar o ambiente do Claude Code num repositório novo (ou numa máquina nova, como o Dell quando chegar), ao criar comando/subagente/hook da casa, ou quando as sessões começarem a errar por falta de contexto fixo.
**Quando NÃO usar:** tarefa única e pequena num repo já configurado — aí é só disparar o prompt-mestre (SKILL-01); e nunca para conectar servidor MCP desconhecido "para testar".

## A ideia em 1 frase
Claude Code previsível é ambiente configurado, não sorte: CLAUDE.md curto como contrato em cada nível, rotina virando comando próprio, papel fixo virando subagente, regra crítica virando hook — e MCP só com curadoria.

## Receita (passos numerados)
1. **Trabalhe no fluxo certo:** explorar e planejar antes de codar (pedir o plano e revisar), executar em passos pequenos com teste como contrato, revisar o diff a cada etapa e fechar com commit/PR descritivo. Pular o plano é como o agente edita o arquivo errado com muita confiança.
2. **Instale o CLAUDE.md em níveis:** global (`~/.claude/CLAUDE.md`, preferências pessoais), do projeto (na raiz do repo, **versionado no git**: stack, comandos exatos de build/teste, convenções, decisões de arquitetura, armadilhas conhecidas) e local (pessoal, fora do git). O comando `/init` gera o rascunho a partir do repositório — revise antes de aceitar.
3. **Escreva o CLAUDE.md como contrato curto:** termos de sempre/nunca e comandos exatos ("rode X para testar"), não texto inspiracional. Arquivo inchado vira ruído que o modelo ignora; enxuto, ele elimina o custo de reorientação de toda sessão (é o prompt caching "humano").
4. **Transforme rotina em comando próprio:** qualquer Markdown em `.claude/commands/` vira comando de barra reutilizável. É onde mora o "jeito da casa": gerar prompt no formato PH Fernandes, revisão de PR, checklist de pré-voo. Rotina que se repete não se cola de novo — dispara-se por nome.
5. **Nomeie subagentes para os papéis fixos:** arquivos em `.claude/agents/*.md` (nome, descrição, instruções, ferramentas permitidas, modelo), cada um com contexto próprio: revisor que só revisa, pesquisador que só lê, escritor de testes. O principal delega e sintetiza. Subagente para tarefa de 2 minutos é desperdício — cada um consome a própria janela.
6. **Vire regra crítica em hook:** hooks são comandos de shell que o Claude Code executa sozinho em eventos do ciclo (ao editar arquivo, antes/depois de ferramenta, ao encerrar): formatar ao salvar, rodar o teste após a edição, bloquear comando perigoso. Hook é a cerca que **não depende de o modelo lembrar**.
7. **Conecte MCP com curadoria:** configurar com `claude mcp add` ou pelo `.mcp.json` do projeto (versionado, a equipe inteira usa o mesmo); escopo de projeto por padrão, escopo de usuário só com motivo. Antes de conectar: confirmar que o servidor é mantido e conhecido e revisar o que ele pode fazer — servidor MCP é código de terceiro rodando com acesso real. Na casa, os primeiros candidatos são os oficiais de GitHub e Supabase, que já fazem parte da operação.
8. **Configure permissões e respeite o limite semanal:** autonomia se concede por repositório e por tipo de ação, não no escuro (merge, delete e pagamento seguem com aprovação separada). O plano tem limite semanal com reset às sextas: planeje as sessões pesadas (maratonas, bloco de segurança) com folga do reset, avise ao bater 17% de uso e não empilhe frentes pesadas no mesmo horário.

## Armadilhas
- CLAUDE.md inchado ou inspiracional — e o sintoma é o agente "ignorar" o arquivo.
- Reexplicar o projeto a cada prompt em vez de manter o CLAUDE.md: custo e erro repetidos.
- Subagente para tudo: paralelizar tarefa sequencial pequena só multiplica consumo de janela.
- MCP sem curadoria: conectar servidor desconhecido é dar ferramenta real a código de terceiro.
- Autonomia ampla demais (permissão geral) ou estreita demais (aprovação a cada passo trivial) — o equilíbrio é por repo e por tipo de ação.
- Sessão pesada colada no reset semanal: o trabalho para no meio e o contexto se perde.

## Critérios de aceite
- [ ] CLAUDE.md do projeto criado/revisado: curto, imperativo, comandos exatos, versionado no git
- [ ] Rotinas repetidas da casa convertidas em comandos em `.claude/commands/`
- [ ] Papéis fixos definidos como subagentes, com ferramentas limitadas ao papel
- [ ] Regras que não podem falhar convertidas em hooks (formatar, testar, bloquear perigo)
- [ ] Cada servidor MCP com origem e permissões revisadas antes de conectar, escopo de projeto
- [ ] Permissões por repo/ação configuradas e sessões pesadas planejadas com folga do reset de sexta

## Caso PH
Montagem do ambiente no Dell quando ele chegar vira receita, não improviso: CLAUDE.md por repo ativo (LYRA ONE, site da marca, landings de cliente), subagente revisor de segurança executando a auditoria do LYRA ONE e MCP oficial de GitHub/Supabase encurtando o ciclo "Claude escreve → PH confere". Base teórica: `~/workspace/base-de-conhecimento/nichos/claude-aplicado.md`, seção 3 (Claude Code).
