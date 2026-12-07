# CloseAI para o Claude

Transforma o teu comercial numa máquina de vendas, com IA

A análise das suas reuniões comerciais, dentro do seu Claude. O CloseAI lê a transcrição, mostra o
que já se sabe do negócio e o que falta saber, e prepara o que escrever no seu CRM — que só é escrito
com a sua confirmação, ou com uma autorização que quem gere a organização dá uma vez.

## Instalar

O CloseAI corre na interface normal do Claude (a app ou claude.ai, no Mac ou no Windows) e também no
Claude Code. Precisa de uma conta paga do Claude (Pro, Max, Team ou Enterprise; com dados de clientes,
recomendamos o Team ou o Enterprise).

1. **Plugin:** na interface normal do Claude, em **Customize › Plugins › Add marketplace**, cole
   `Agens-Consulting/closeai-plugin` e confirme; no CloseAI, **Install**.
2. **Ligar a conta:** no separador **Connectors** do plugin, ligue o CloseAI (**Connect**) com a
   mesma conta Google do CloseAI (`app.closeai.pt`).
3. **Primeiro uso:** numa conversa nova, escreva `/closeai:comecar` e siga os passos.

No Code, em alternativa: numa sessão do Claude Code (ou do separador Code do Claude Desktop), um
comando só:

```
/plugin install closeai --marketplace Agens-Consulting/closeai-plugin
```

Escolha o âmbito **utilizador**, abra uma sessão nova e ligue o servidor uma vez:
`/mcp › plugin:closeai:closeai › Authenticate`, com a mesma conta Google do CloseAI.

Conta grátis e mais informação em [app.closeai.pt](https://app.closeai.pt).

## O que está aqui

Só as instruções do plugin (skills e subagentes) e o endereço do servidor CloseAI. A análise corre
com as instruções servidas pelo CloseAI; nada neste repositório guarda dados seus.

Feito pela [Agens](https://agens.pt).
