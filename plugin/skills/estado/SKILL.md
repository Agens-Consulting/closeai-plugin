---
name: estado
description: Mostra o estado do CloseAI para este utilizador — licença, ligação ao servidor, fontes de transcrições, última corrida da automação, última análise, perfil e mapa do CRM — e diz o que fazer quando alguma coisa falha.
when_to_use: Quando o utilizador pergunta «o CloseAI está a funcionar?», «a automação correu?», «porque é que esta reunião não foi analisada?», «estado do CloseAI», ou quando outra skill do CloseAI falha sem razão clara.
---

# Estado do CloseAI

Junta o que se sabe, mostra-o numa lista curta e, para cada coisa que falhe, diz o que fazer. Só leitura:
esta skill não grava nada, não analisa nada e não escreve no CRM.

As ferramentas do CloseAI são as do servidor `closeai` (o prefixo muda conforme venham do plugin ou de um conector); aqui escrevem-se pelo nome
curto. Fala em português de Portugal.

## O que verificar

1. **Ligação e licença:** `estado_da_licenca` com `versao_do_plugin: "0.10.0"` e a `plataforma` (ver a skill `analisar`, «Onde estás»).
   - Ferramenta inexistente ou a pedir autenticação → «O CloseAI não está ligado. Na interface
     normal, abre o separador Connectors do plugin CloseAI e carrega em «Connect» (entra com o
     Google); no separador Code, abre `/mcp`, escolhe `plugin:closeai:closeai` e Authenticate.
     Ajuda: https://app.closeai.pt/ajuda#nao-ligado».
   - `ativa: false` → mostra a `mensagem` do servidor tal como vem. Diz que o que já existe continua
     visível na app.
   - Se vier `teste_acaba_em` e a data ainda não passou, diz numa frase até quando vai o período grátis (data e hora de Lisboa) e que
     o plano se escolhe em Plano e faturação na app.
   - `versao_minima_do_plugin` acima de `0.10.0` → «Atualiza o plugin. Na interface do
     Claude: Customize › Plugins › CloseAI › Update, e abre uma conversa nova. No separador Code: escreve
     /plugin, abre Installed › closeai › Update e abre uma conversa nova. Ajuda: https://app.closeai.pt/ajuda#plugin-desatualizado».
2. **Fontes e automação:** das `fontes` que vierem em `estado_da_licenca`, para cada uma com
   `minha: true`: a ferramenta, o calendário, a `ultima_corrida` e a `ultima_analise`. As outras numa
   linha só, «dos colegas»: quantas são e que correm no Claude de cada um.
   - Sem fontes tuas → «Falta pôr a automação a correr neste Claude: `/closeai:comecar agendar`.» Quem
     gere pode ter só as ligações ao Google da equipa (`google:`): nesse caso não lhe falta nada.
   - Uma fonte cujo `onde` começa por `google:` é do servidor (a ligação ao Google de um comercial): não
     entra nesta verificação, nem a contas como «automação antiga». Quem gere vê o `onde` de
     todas as fontes; um membro só o das suas.
   - Uma fonte tua cujo `onde` não comece por `calendario:` nem por `google:` é da automação antiga, por
     pasta → «A automação passou a partir do calendário: `/closeai:comecar agendar`.»
   - Última corrida há mais de 2 horas num dia útil (ou nenhuma) → a automação não está a correr.
     Na interface normal do Claude, diz para confirmar que a tarefa agendada de hora a hora existe e
     está ativa (se não, `/closeai:comecar agendar`). No Code, diz para confirmar: o Claude Desktop
     está aberto; o computador não está a dormir («Keep computer awake»); a tarefa
     `closeai-automacao` existe em Code › Scheduled e está Active; o
     histórico da tarefa não mostra uma corrida parada à espera de uma permissão (se mostrar, abrir
     essa sessão e aprovar com «always allow»). Para a criar: `/closeai:comecar agendar`. Termina com «Ajuda: https://app.closeai.pt/ajuda#automacao-parada».
3. **Análises a meio e a última:** das `reunioes_abertas` de `estado_da_licenca`, o total e, para
   cada uma das primeiras, o título e o que falta (partes da transcrição por enviar, ou os passos por
   fazer). Para cada uma, sugere retomá-la com `/closeai:analisar` e o identificador da reunião
   (ficam abertas 24 horas; depois é preciso analisar de novo). A seguir, `listar_analises` com
   `limite: 1`: o título, a data e o estado da última análise fechada.
4. **Perfil e mapa do CRM:** `ler_perfil`: a versão do perfil e se há `mapaDoCrm` (o CRM, o conector
   e quem o confirmou e quando).
   - Sem perfil → «Acabe o «Começar» na app do CloseAI: https://app.closeai.pt/comecar.»
   - Sem mapa → `/closeai:comecar crm`.
   - Confirma que o conector do mapa está ligado (só a lista de ferramentas, sem ler dados).

## Como mostrar

Uma linha por ponto, com «certo» ou o problema, e no fim só as ações que faltam, por ordem. Sem
números sobre pessoas: nada de contagens de reuniões ou análises por comercial.
