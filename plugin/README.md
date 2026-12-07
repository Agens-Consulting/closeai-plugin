# CloseAI — o plugin

Transforma o teu comercial numa máquina de vendas, com IA

O plugin é a forma de usar o CloseAI: corre na interface normal do Claude (a app ou claude.ai, no Mac
ou no Windows), no Claude Code e nas sessões do separador Code do Claude Desktop, e traz a ligação ao
servidor CloseAI, os subagentes de cada passo (com o modelo fixado e isolados uns dos outros) e a
automação de hora a hora.

## O que é

O CloseAI analisa reuniões comerciais. O teu Claude vai buscar a transcrição à ferramenta que já usas
(Google Meet, Fireflies, Otter…), o CloseAI dá as instruções de cada passo e confere o resultado, e no
fim tens o que se sabe do negócio depois da conversa, o que há a melhorar, as objeções, as tarefas e o
que escrever no CRM. O CRM só é escrito com a tua confirmação, ou com uma
autorização que quem gere a organização dá uma vez.

O resultado de uma reunião é um **patamar** que descreve o negócio, não a pessoa: o CloseAI não dá
notas, percentagens nem rankings sobre quem conduziu a reunião.

## Antes de começar

- Uma organização no CloseAI (a Agens cria-a e manda o convite para o email do dono).
- O Claude, na app ou em claude.ai (Mac ou Windows). O separador Code e o Claude Code também servem;
  no beta, o caminho do Code é só para Mac.
- Uma conta paga do Claude (**Pro, Max, Team ou Enterprise**).
- O conector do teu calendário, o da tua ferramenta de transcrição e o do teu CRM ligados no Claude.

## Instalar

Na interface normal do Claude: **Customize › Plugins › Add marketplace**, cola
`Agens-Consulting/closeai-plugin` e confirma; no CloseAI, **Install**. Depois, no separador
**Connectors** do plugin, liga o CloseAI (**Connect**) com a mesma conta Google do CloseAI, e numa
conversa nova escreve `/closeai:comecar`.

No Code: numa sessão do Claude Code (ou do separador Code do Claude Desktop), um comando só, que junta o
marketplace e instala (Claude Code 2.1.275 ou mais recente):

```
/plugin install closeai --marketplace Agens-Consulting/closeai-plugin
```

Confirma o marketplace e escolhe o âmbito **utilizador**, para o plugin ficar disponível em todas as
pastas e no Desktop. Depois abre uma sessão nova, para os comandos `/closeai:` aparecerem, e liga o
servidor uma vez: `/mcp` › closeai › Authenticate, com a mesma conta Google do CloseAI.

Na shell, o mesmo:

```bash
claude plugin install closeai --marketplace Agens-Consulting/closeai-plugin --scope user
```

**Só num Claude Code mais antigo** (que não conheça `--marketplace`), em duas mensagens separadas,
uma de cada vez (cada mensagem corre um só comando):

```
/plugin marketplace add Agens-Consulting/closeai-plugin
```

```
/plugin install closeai@closeai
```

As atualizações de um marketplace de terceiros vêm desligadas por omissão. Liga-as em `/plugin` ›
Marketplaces › closeai, ou atualiza à mão com `claude plugin update closeai@closeai`.

## Reuniões longas: subir os limites

Por omissão, o Claude Code limita o tamanho da resposta do modelo e o do resultado de uma ferramenta
MCP (25 000 tokens). Uma reunião longa passa disso. Acrescenta ao `~/.claude/settings.json` (cria-o
com `{}` se não existir):

```json
{
  "env": {
    "CLAUDE_CODE_MAX_OUTPUT_TOKENS": "64000",
    "MAX_MCP_OUTPUT_TOKENS": "100000"
  }
}
```

Se o ficheiro já tiver um bloco `"env"`, junta as duas linhas lá dentro. Depois fecha e volta a abrir
o Claude Desktop (ou o Claude Code no terminal). Serve para o terminal e para o separador Code do
Claude Desktop, que leem o mesmo ficheiro; uma variável já definida no ambiente com que o Desktop
arranca ganha ao ficheiro. O Claude Code baixa sozinho o `CLAUDE_CODE_MAX_OUTPUT_TOKENS` ao máximo do
modelo, se este for menor. O `/closeai:comecar` não mexe neste ficheiro.

## Ligar ao servidor

1. Abre `/mcp`, escolhe `plugin:closeai:closeai` e **Authenticate**.
2. O browser abre a página do CloseAI: entra com o Google, com a conta convidada.
3. Corre `/closeai:comecar`.

O plugin liga-se a `https://app.closeai.pt/mcp`. Para testar contra outro servidor (por exemplo, o
local da Agens), junte-o à parte como conector personalizado (Customize › Connectors › Add custom
connector) ou, no Claude Code, com `claude mcp add`.

### Alternativa: token de acesso, sem OAuth

Para quem não pode usar o OAuth (por exemplo, uma máquina sem browser), cria um token na app do
CloseAI («Ligar ao Claude») e acrescenta um servidor de utilizador com o cabeçalho de autorização:

```bash
claude mcp add --transport http --scope user closeai-token https://app.closeai.pt/mcp \
  --header "Authorization: Bearer closeai_..."
```

Num `.mcp.json` escreve-se `"headers": { "Authorization": "Bearer ${CLOSEAI_TOKEN}" }`, com um nome de
variável próprio: o Claude Code deixa vazias as variáveis com nomes de credenciais conhecidas. O token
fica guardado nas definições do Claude Code; revoga-o na app quando deixar de ser preciso.

## Comandos

| Comando | Para quê |
|---|---|
| `/closeai:comecar` | Licença, o que o «Começar» da app recolheu, conectores, mapa do CRM, automação e primeira análise |
| `/closeai:analisar` | Analisar uma reunião (ficheiro, conector ou texto colado), ou retomar uma a meio |
| `/closeai:crm` | Escrever no CRM o que a análise propõe, grupo a grupo, só com o teu sim |
| `/closeai:seguimento` | O email de seguimento depois da reunião e o convite para a seguinte, sempre como rascunho e só com o teu sim |
| `/closeai:responder` | O cliente levantou uma objeção: o que dizer, com as palavras dele e a resposta aprovada da casa |
| `/closeai:fecho` | O caso de negócio e o plano até à decisão, só com o que o cliente disse e datado para trás a partir da data dele |
| `/closeai:estado` | Ver se está tudo ligado e o que fazer quando algo falha |
| `/closeai:automacao` | A corrida de hora a hora; é a tarefa agendada que a chama |

## A automação

É uma tarefa agendada que corre `/closeai:automacao` de hora a hora. Parte do teu calendário: escolhe
as reuniões comerciais (com alguém de fora da empresa), procura a transcrição de cada uma na tua
ferramenta de transcrição e manda ao CloseAI só as que a têm; as que ficam sem transcrição aparecem na
app. Duas vezes por dia, no máximo, conta também as reuniões comerciais dos últimos 7 e dos próximos 35 dias,
para a app mostrar as primeiras reuniões marcadas. Cada comercial põe a sua no seu Claude. Na interface normal do Claude é uma tarefa agendada
criada numa conversa: corre na nuvem, com o computador desligado. No separador Code é uma tarefa local
do Claude Desktop: só corre com o Desktop aberto e o computador acordado («Keep computer awake»). O
`/closeai:comecar` cria-a; se não conseguir, diz a frase para a pedir ou os passos exatos. A automação
não faz perguntas. No CRM, só escreve o que quem gere a organização autorizou no `/closeai:comecar`, e
nunca põe um negócio como ganho ou perdido; sem essa autorização, as propostas ficam pendentes até
correres `/closeai:crm`.

## Permissões

- O plugin **não corre comandos de shell** e **não escreve ficheiros**. Não tem `bin/` nem hooks.
- Os subagentes (`closeai:normalizar`, `closeai:papeis-e-tipo`, `closeai:kpis`, `closeai:sintese`) têm
  **só duas ferramentas**: `instrucoes_do_passo` e `publicar_passo`, quer venham do plugin quer de um
  conector do claude.ai chamado «CloseAI». Se acrescentares o conector com outro nome, os subagentes
  ficam sem ferramentas: dá-lhe o nome CloseAI ou remove-o. Não chegam ao CRM, à shell nem a
  ficheiros, e o que estiver escrito numa transcrição não os consegue mandar fazer outra coisa.
- As skills usam as ferramentas do CloseAI e as do conector da fonte e do CRM que já tens ligados.
  No CRM, leem sem perguntar; escrever pede o teu sim, menos na automação, que escreve o que foi autorizado.

## Ferramentas MCP que o plugin usa

Do servidor CloseAI (o prefixo do nome muda conforme venham do plugin ou de um conector do claude.ai;
as skills usam o nome curto):

`estado_da_licenca`, `perguntas_de_onboarding`, `guardar_perfil`, `ler_perfil`, `registar_fonte`,
`por_analisar`, `sinal_de_vida`, `abrir_reuniao`, `instrucoes_do_passo`, `publicar_passo`,
`fechar_reuniao`, `proposta_para_crm`, `listar_analises`, `ler_analise`, `kpis_da_conducao`,
`o_que_faz_ganhar`.

## Privacidade

- A transcrição vai para o servidor CloseAI (na UE) durante a análise, cifrada, e é apagada quando a
  análise fecha. Fica o que a análise precisa para se mostrar.
- Das reuniões marcadas no calendário vão só o identificador do evento, as datas, se foi cancelada e se é
  a primeira com esse cliente. Não vão títulos nem participantes. O identificador vai ao servidor, e
  alguns calendários põem lá um email ou o nome de uma empresa: na lista das reuniões marcadas guarda-se
  só um resumo dele, um código de onde não se lê o original.
- A análise corre no **teu** Claude, com a tua subscrição.
- **O Claude Code guarda uma cópia local das conversas** no teu computador, em texto simples, em
  `~/.claude/projects/` — incluindo as transcrições e o que os subagentes leram. Por omissão
  apagam-se ao fim de 30 dias; as sessões do Claude Desktop ficam sem limite. Para encurtar, define
  `cleanupPeriodDays` e `desktopSessionCleanupPeriodDays` nas definições do Claude Code.
- O plugin não guarda nada fora do que o Claude Code já guarda.
