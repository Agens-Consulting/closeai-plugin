---
name: comecar
description: Põe o CloseAI a funcionar neste Claude, com o que o «Começar» da app já recolheu. Verifica a licença e a versão, lê a configuração do servidor e executa os passos técnicos pela ordem — ver os conectores do calendário, da transcrição e do CRM, confirmar quem é o comercial, descobrir o mapa do CRM, agendar a automação de hora a hora e propor uma primeira análise — e diz ao servidor o que ficou feito.
when_to_use: Quando o utilizador acabou de instalar o plugin CloseAI, diz «começar», «configurar o CloseAI», «instalar o CloseAI», «mudei de CRM», «mudei de ferramenta de transcrição», ou quando outra skill do CloseAI diz que falta o mapa do CRM ou a automação.
argument-hint: "[crm | agendar]"
---

# Começar com o CloseAI

As perguntas sobre o negócio e as ferramentas já se fizeram no «Começar» da app do CloseAI. Aqui
só fazes o que é técnico, pela ordem que o servidor der. Se o utilizador pediu só uma parte
(`$ARGUMENTS` = `crm` ou `agendar`), faz o passo 1 e depois só esse passo. Se esse passo não vier em
`passos`, diz numa frase porquê e para: o aviso que veio em `avisos` (por exemplo, a transcrição sem
conector).

As ferramentas do CloseAI são as do servidor `closeai` (o prefixo muda conforme venham do plugin ou de um conector); aqui escrevem-se pelo nome
curto. Se o conector tiver outro nome que não CloseAI, os subagentes da análise não o veem: diz ao utilizador para o remover ou lhe dar o nome CloseAI. **Nada se grava sem o utilizador confirmar o resumo.** Fala em português de Portugal.

## Como falar durante a configuração (manda sobre tudo o resto)

- **Mensagens curtíssimas:** no máximo duas frases por mensagem. Sem listas de passos, sem explicar o
  que vais fazer a seguir, sem repetir o que o utilizador disse. Começa logo pela primeira pergunta.
- **Uma pergunta de cada vez**, sempre com a ferramenta de perguntas com opções (AskUserQuestion),
  com 2 a 4 opções clicáveis e a recomendada em primeiro. Quando a resposta for livre (o que vendem,
  por exemplo), dá na mesma 2 ou 3 opções de exemplo: o utilizador escolhe uma ou escreve a sua em
  «Other». Só sem essa ferramenta é que usas uma lista numerada curta.
- Os resumos para confirmar são curtos: uma tabela pequena ou 3 a 5 linhas, e a pergunta «Guardo
  assim?» com as opções Guardar / Corrigir.
- O trabalho de bastidores (ler a licença, ler o CRM, procurar a pasta) faz-se sem o anunciar; mostra
  só o resultado, numa frase.

**Só perguntas o que a app não pode saber** (por exemplo, qual dos calendários ligados usar quando há
mais de um). Nunca repitas uma pergunta que a app já fez: o que vende, a quem, os domínios da empresa
e as ferramentas que usam vêm em `configuracao`.

## 1. Licença, versão e configuração

1. Chama `estado_da_licenca` com `versao_do_plugin: "0.10.0"` e a `plataforma` (como na skill `analisar`).
   - Se a ferramenta não existir ou pedir autenticação: na interface normal do Claude, diz para abrir
     o separador Connectors do plugin CloseAI e carregar em «Connect» (entra com a conta Google da
     organização); no separador Code, para abrir `/mcp`, escolher `plugin:closeai:closeai` e
     «Authenticate». Depois volta a correr `/closeai:comecar`. Para aqui. Termina com
     «Ajuda: https://app.closeai.pt/ajuda#nao-ligado».
   - Se `ativa: false`: mostra a `mensagem` do servidor tal como vem e para aqui.
   - Se `versao_minima_do_plugin` for maior do que `0.10.0`: diz para atualizar o plugin
     (na interface do Claude: Customize › Plugins › CloseAI › Update, e abre uma conversa nova; no
     separador Code: escreve /plugin, abre Installed › closeai › Update e abre uma conversa nova) e para aqui. Termina com «Ajuda: https://app.closeai.pt/ajuda#plugin-desatualizado».
2. Se vires as ferramentas do CloseAI com dois prefixos (as do plugin, `mcp__plugin_closeai_closeai__`,
   e as de um conector, `mcp__claude_ai_…__`), diz: «Tem o CloseAI ligado duas vezes. Remova o
   conector CloseAI em Customize › Connectors; fica só o plugin.» e continua, com
   «Ajuda: https://app.closeai.pt/ajuda#ligado-duas-vezes».
3. Chama `configuracao`.
   - `ativa` falso, ou `perfil_completo` falso: mostra a `mensagem` tal como vem, numa frase, e para
     aqui. O que falta acaba-se na app.
   - Diz numa frase a que organização ficou ligado (`organizacao`). Os `avisos` vão numa mensagem
     cada um (ou juntos numa só frase), sempre dentro das duas frases por mensagem.

## 2. Os passos

Faz os `passos` pela ordem em que vierem, cada um como diz o `o_que_fazer`. Guarda, para o fim, os
que ficaram feitos e os que ficaram em falta, com a razão.

- **`verificar_conector:<id>`:** vê, entre as ferramentas desta sessão, se tens as desse conector, e
  faz uma leitura pequena (só nomes e datas). Se não tiveres, diz numa frase o `comoLigar` da
  ferramenta (os conectores ligam-se em Customize › Connectors) e pergunta «Já liguei / Fazer depois»,
  com «Ajuda: https://app.closeai.pt/ajuda#conector-em-falta». Com «Já liguei», volta a ver; com «Fazer
  depois», o passo vai para `em_falta` com a razão «Fazer depois». No CRM, se o perfil ainda não
  tiver o `mapaDoCrm` confirmado, descobre-o a seguir (secção 3).
- **`agendar`:** regista a fonte com `registar_fonte` como diz o `o_que_fazer` (a fonte é desta
  pessoa, com o calendário dela; cada comercial agenda no seu Claude) e cria a tarefa de hora a hora
  (secção 4).
- **`primeira_analise`:** propõe analisar já uma reunião; se aceitar, segue `/closeai:analisar` com
  essa reunião. No fim, oferece `/closeai:crm`.

No fim, chama `configuracao_feita` com `passos_feitos` e `em_falta` (`{ passo, razao }`), também
quando ficou alguma coisa em falta. Se parou a meio por um erro, termina com
«Ajuda: https://app.closeai.pt/ajuda#parou-a-meio».

## 3. O mapa do CRM

O CloseAI não escreve em CRM nenhum: diz o que escrever, e tu escreves pelo conector do CRM do
utilizador. Para isso precisas de saber **onde vive cada coisa** nesse CRM. Isso é o `mapaDoCrm`.

1. **Descobre a estrutura lendo o CRM pelo conector, só com ferramentas de leitura.** Nesta fase
   não crias, não alteras e não apagas nada no CRM.
   - Exemplo no ClickUp: lê a hierarquia do espaço de trabalho (espaços, pastas, listas); encontra
     a lista onde vivem os negócios (muitas vezes uma pasta «Pipeline» ou «CRM» com listas como
     Oportunidades, Empresas, Pessoas); lê os **campos personalizados** dessa lista (nome, id, tipo,
     opções) e os **estados** (que costumam ser as etapas da pipeline); vê onde ficam as tarefas de
     seguimento e se as notas da reunião vão como comentário da tarefa do negócio ou como documento.
   - Noutro CRM, o mesmo: onde estão os negócios, as empresas, as pessoas, as tarefas e as notas; que
     campos há; que etapas tem a pipeline.
2. Propõe o mapa, em linguagem simples e numa tabela curta:
   - **entidades**: para `negocio`, `empresa`, `pessoa`, `tarefa` e `nota`, `onde` vivem (em palavras,
     por exemplo «lista Oportunidades, na pasta Pipeline»), os `identificadores` opacos que o conector
     usa (por exemplo o id da lista) e a `ligacao` às outras (por exemplo «comentário na tarefa do
     negócio», «tarefa ligada ao negócio pelo campo Empresa»);
   - **campos**: que campo do CRM recebe cada coisa da proposta do CloseAI — `etapa`, `proximoPasso`,
     `data`, `valor`, `notas`, `tarefas` —, cada um com `nome`, `id` e `tipo`;
   - **etapas**: para cada etapa do perfil, `etapaDoPerfil`, `etapaNoCrm` (o estado ou etapa no CRM) e o
     `id`.
   Usa só nomes de estrutura e identificadores. Nada de nomes de clientes, emails ou valores de negócios.
3. Pergunta: «Este mapa está certo?» (Guardar / Corrigir uma parte / Não guardar).
4. Com «Guardar», chama `guardar_perfil` com `perfil: { mapaDoCrm: { crm, conector, entidades, campos,
   etapas } }` e `confirmadoPeloUtilizador: true`. Quem confirmou e quando põe-no o servidor. Só o dono
   ou um administrador pode gravar; se o servidor recusar, diz isso numa frase e segue.

### Deixar a automação escrever no CRM sozinha

Só depois de o mapa ficar guardado, e só se quem fala é dono ou administrador (`utilizador.gere_a_organizacao`
em `configuracao`); se não for, salta este bloco numa frase: «Quem gere a organização é que autoriza isto.»

1. É uma autorização: **nada vem marcado**, nem como recomendado. São duas perguntas, cada uma com várias
   escolhas, uma a seguir à outra:
   - «De hora a hora, o que posso escrever sozinho no CRM?»: **Escrever a nota da reunião**, **Criar as
     tarefas combinadas**, **Atualizar os campos do negócio**, **Nada disto**;
   - «E posso também…?»: **Criar o negócio quando há uma primeira reunião**, **Subir o negócio de etapa**
     (nunca para ganho nem perdido), **Nenhuma**.
   Só conta o que ele escolher. Se escolher «Nada disto» ou «Nenhuma» com outra opção, pergunta outra vez.
2. Com as duas respostas, chama `autorizar_crm_automatico` com `nota`, `tarefas`, `campos`, `criarNegocioNaR1` e
   `subirEtapa`, verdadeiro só no que ele escolheu, e `confirmadoPeloUtilizador: true` (só porque ele acabou
   de responder). Se não escolheu nenhuma, grava-o na mesma: fica
   dito que nada se escreve sozinho.
3. Explica numa frase como evitar que a volta pare à espera: no Claude, nas ferramentas de **escrita** do
   conector do CRM (criar e atualizar), escolher «always allow»; as de leitura já deviam
   estar assim.
4. Faz uma **escrita de teste a que o utilizador assiste**: pelo conector, uma nota ou tarefa de teste
   claramente marcada como teste num negócio que ele escolha (sem a linha «CloseAI: reunião de …», que é a das reuniões
   a sério), e pede-lhe que confirme que a viu no CRM. A seguir, **lê de volta as notas desse negócio** pelo
   conector, até veres a de teste: a volta lê-as antes de escrever, e a permissão de as ler tem de ficar dada. Se
   o Claude pedir permissão, para escrever ou para ler, é aqui que ele carrega em «always allow». Se não o conseguires, diz porquê numa
   frase e segue.

## 4. A automação de hora a hora

A automação é uma **tarefa agendada** que corre `/closeai:automacao` (uma skill deste plugin) de hora
a hora. O caminho vê-se pelo que tens nesta sessão:

- **Não tens ferramenta para lançar subagentes** → estás na interface normal do Claude (na web ou na
  app): é uma tarefa agendada da interface normal. Corre na nuvem, com o computador desligado, e usa
  os conectores, as skills e os plugins instalados.
- **Tens essa ferramenta** → estás no separador Code ou no Claude Code: é uma tarefa local do Claude
  Desktop, que só corre com a app aberta e o computador acordado.

Com `google_da_equipa: false` em `configuracao`, salta o parágrafo seguinte: cada pessoa cria a sua tarefa, no
seu Claude, e não se fala em ligar o Google ao CloseAI.

Com a ligação ao Google de pelo menos um comercial (ver as `ligacoes` do `reunioes_da_equipa`, ou o que o
«Começar» da app disser), a tarefa agendada só se cria no Claude de quem gere a organização: ela analisa
as reuniões de todos. Os outros membros não precisam de Claude nem de tarefa. Se quem fala não gere,
diz-lho numa frase e não a crias.

Pergunta só: «Quer que as reuniões novas se analisem sozinhas, de hora a hora?» (Sim / Agora não).

### Na interface normal

Com Sim, **cria-a tu**, a partir desta conversa: uma tarefa agendada, de hora a hora (frequência
«hourly»), que corre `/closeai:automacao`. Diz numa frase que ficou criada e que corre na nuvem, sem
precisar do computador ligado. Se não a conseguires criar, diz ao utilizador que escreva numa
conversa, exatamente:

«Cria uma tarefa agendada, de hora a hora, que corra /closeai:automacao.»

### No Code

Com Sim e com a ferramenta de tarefas agendadas do Desktop, **cria-a tu** («corre
`/closeai:automacao` de hora a hora, só neste computador») e diz numa frase que ficou criada e que
convém ligar «Keep computer awake». Só se não tiveres essa ferramenta é que mostras os passos à mão,
exatamente:

1. Abre o **Claude Desktop** e vai ao separador **Code**.
2. Na barra lateral, clica em **Scheduled** (ou em **More** › **Scheduled**; em versões antigas chama-se
   **Routines**).
3. Clica em **New task**. Se aparecer um menu, escolhe **Set up manually** (e, se perguntar, **Local**).
4. Em **Name**, escreve `closeai-automacao`. Se pedir **Description**: «Vê as reuniões comerciais do
   calendário e analisa no CloseAI as que têm transcrição».
5. Na caixa das instruções escreve só: `/closeai:automacao`
6. Em **Advanced settings** › **General**, liga **Only on this computer** e escolhe uma pasta em
   **Local folder** (uma pasta vazia, por exemplo `~/CloseAI`; a automação não escreve lá nada).
7. Em **Trigger**, escolhe **Hourly**.
8. Na barra da caixa das instruções, escolhe o modo de permissões por omissão e o modelo
   **Sonnet** (os passos da análise têm o modelo fixado à parte).
9. Clica em **Create** e, na página da tarefa, em **Run now**. Na sessão que abre, aprova as
   ferramentas do CloseAI e dos conectores com **always allow**, para as corridas seguintes não
   pararem à espera.
10. Em **Settings** › **Desktop app** (ou **This computer** › **System**), liga **Keep computer awake**.
    Fechar a tampa do portátil adormece-o na mesma.

Com «Agora não», o passo vai para `em_falta` com a razão «Agora não». A app do CloseAI mostra
«ligado» quando receber o primeiro sinal de vida.

## Para fechar

Diz numa frase o que ficou feito e o que falta. Lembra que `/closeai:estado` mostra isto a qualquer
momento e que a app mostra o mesmo no passo «Pronto» do «Começar».
