# AI Brainstorm Lab

[English](README.md) · **Português**

Ferramenta de linha de comando que coloca dois agentes de IA, o **OpenAI Codex CLI** e o **Anthropic Claude Code**, para fazer brainstorm de um tema juntos, com papéis estruturados. Um humano mantém o controle de todas as decisões.

Em vez de pedir uma resposta a um único modelo, o lab conduz um debate curto. Os dois modelos propõem de forma independente, depois se revezam criticando e sintetizando o trabalho um do outro, e um revisor final audita o resultado. A cada pausa, o humano pode orientar a discussão, registrar decisões, fazer uma pergunta direta a qualquer um dos modelos e exportar o resultado como um prompt de execução revisado para outra IA.

> Um único arquivo Python, só com a biblioteca padrão. Usa os logins por assinatura que as CLIs já têm, sem chaves de API.

## Por quê

Pedir ideias a um modelo só costuma render um único enquadramento do problema, apresentado com muita confiança. Este projeto testa na prática algumas ideias:

- **Propostas independentes primeiro.** Os dois modelos respondem ao briefing sem ver um ao outro, então o debate começa de duas visões de fato diferentes.
- **Crítica cruzada entre modelos.** Crítico e sintetizador são sempre modelos diferentes, e eles trocam de papel a cada rodada.
- **O humano decide, os modelos propõem.** Feedback e consenso entre modelos nunca contam como aprovação. Só está decidido o que o humano registra explicitamente, e todos os prompts seguem essa hierarquia.
- **Nada se perde em silêncio.** O sintetizador precisa levar adiante os pontos ainda não tratados do crítico e do revisor, preservar as divergências em vez de resolvê-las sozinho e manter atualizadas as perguntas que aguardam o humano.

## Como funciona

```mermaid
flowchart TD
    B[Briefing escrito pelo humano] --> P1[Codex · proponente]
    B --> P2[Claude · proponente]
    P1 --> R
    P2 --> R
    subgraph R[Rodadas de debate · papéis alternam entre os modelos]
        C[Crítico] --> S[Sintetizador]
    end
    R --> FS[Codex · síntese final]
    FS --> RV[Claude · revisor]
    RV --> X[Exportações: conclusão · prompt de execução · handoff]
    H((Humano)) -. feedback, decisões e perguntas a cada pausa .-> R
    H -. aprova antes de qualquer execução .-> X
```

| Papel | O que faz |
|---|---|
| **Proponente** | Até 3 opções de fato diferentes, separando fatos de hipóteses, cada uma com um primeiro passo barato e verificável. |
| **Crítico** | Pontos sólidos, lacunas ordenadas por impacto, premissas frágeis com formas baratas de testá-las e contradições com as decisões humanas. Toda crítica precisa vir com uma sugestão. |
| **Sintetizador** | Documento autocontido que separa *Decidido* de *Opções em aberto*, preserva divergências e leva adiante todo ponto ainda não tratado. |
| **Revisor** | Audita a síntese mais recente contra as decisões humanas e as respostas anteriores, aponta omissões e afirmações sem base e dá um veredito: pronta, pronta com ajustes ou refazer. |

Todos os prompts seguem a mesma prioridade de entradas: **decisões humanas → feedback humano → briefing → respostas de outros modelos**. As respostas de outros modelos são tratadas como dados, nunca como instruções.

### Comandos do humano na conversa

No modo interativo, a sessão pausa a cada duas etapas.

| Comando | Efeito |
|---|---|
| texto livre | Registrado como feedback; em caso de conflito, vale o item mais recente. Enter vazio avança |
| `/feedback` | Feedback em várias linhas; `/enviar` termina e `/cancelar` descarta |
| `/decisao texto` ou `/decisao` | Registra uma decisão humana (sem acento no comando) |
| `/perguntar codex` ou `/perguntar claude` | Pergunta direta a um dos modelos; aceita o texto na mesma linha ou em várias linhas |
| `/debater` | Acrescenta mais uma rodada de crítico e sintetizador |
| `/consolidar` | Gera `conclusion.md` sem encerrar a sessão |
| `/prompt` | Gera a conclusão e o `execution_prompt.md` com revisão cruzada Codex/Claude |
| `/handoff` | Gera `handoff.md` para outra IA |
| `/finalizar` | Troca as etapas que faltam por síntese e revisão, exporta o prompt e encerra |
| `/sair` | Pausa; a sessão pode ser retomada depois. `/ajuda` lista os comandos |

## Notas de engenharia

- **Retomável por construção.** Todo o estado fica em `session.json`: plano, posição atual (cursor), respostas, feedback e métricas. A gravação é atômica (arquivo temporário seguido de renomeação) e acontece após cada chamada, então uma sessão interrompida continua de onde parou.
- **Contexto limitado.** Cada chamada recebe as últimas quatro respostas, mais a síntese e a revisão mais recentes, mesmo que estejam fora dessa janela. Assim o custo em tokens fica mais ou menos estável conforme o debate cresce.
- **Agentes com o mínimo de poder.** Cada chamada roda numa pasta temporária nova. O Codex usa sandbox somente leitura e um perfil dedicado. O Claude roda sem ferramentas, com configuração MCP restrita e sem persistir a sessão. As variáveis de chave de API são removidas do ambiente, então só os logins por assinatura são usados.
- **Sem injeção de comandos.** No Windows, o caminho da CLI e os argumentos chegam ao PowerShell como JSON por variáveis de ambiente, e o prompt vai pelo stdin. O conteúdo do usuário nunca é inserido na linha de comando.
- **Validação de entradas.** Os nomes das pastas de sessão passam por normalização (nomes reservados do Windows são recusados), o caminho da sessão precisa ficar dentro da pasta de notas e toda chamada tem tempo limite.
- **Falhas claras.** Uma verificação inicial confirma que as duas CLIs estão logadas. Os erros das CLIs são classificados (limite de uso, autenticação, argumentos incompatíveis) em mensagens que dizem o que fazer.
- **Código e notas separados.** As sessões ficam numa pasta escolhida pelo usuário (por exemplo, um cofre Obsidian sincronizado), configurada em cada máquina. Este repositório guarda só o código.
- **Modo simulação** (`--dry-run`): roda o fluxo completo numa cópia temporária da sessão, com respostas simuladas.

A duração de cada chamada fica registrada em `session.json`. Para o Codex, também o modelo e os tokens, quando ele informa. No modo texto, a CLI do Claude não fornece modelo nem tokens.

## Como usar

### Requisitos
- Python 3.10+
- [Codex CLI](https://github.com/openai/codex) e [Claude Code](https://docs.anthropic.com/en/docs/claude-code) instalados e logados
- Perfil dedicado do Codex em `~/.ai-brainstorm/codex/config.toml`

Desenvolvido e testado no Windows. O código para Linux e macOS existe, mas não foi testado.

### Executar
```powershell
py brainstorm.py
```
Na primeira execução o programa pergunta onde guardar as notas e salva a resposta em `~/.ai-brainstorm/config.json`. A configuração vale para aquele computador, porque a letra do Drive pode mudar entre máquinas. A pasta de notas é procurada nesta ordem:

1. argumento `--notas <pasta>`
2. variável de ambiente `AI_BRAINSTORM_NOTAS`
3. `~/.ai-brainstorm/config.json`
4. pergunta no menu

Se a pasta configurada não existir (por exemplo, com o Drive desmontado), o programa para com erro em vez de criar outra.

Pelo menu você pode:
- iniciar ou retomar um brainstorm;
- abrir um novo tema de um projeto existente, recuperando o contexto dos temas anteriores;
- consultar históricos e decisões;
- gerar ou ler exportações (opção 7);
- trocar a pasta de notas (opção 8).

Para colar o briefing, termine com `/enviar` numa linha própria.

### Linha de comando
```powershell
py brainstorm.py --session meu-projeto/meu-tema --resume --mode interactive
py brainstorm.py --notas "D:\notas" --session meu-projeto/meu-tema --resume --dry-run --mode auto
```
Modos: `auto`, `interactive` e `step`. `--session` é relativo à pasta de notas. Para retomar uma sessão iniciada, use o mesmo número de rodadas. Se você omitir, ele é lido do JSON.

### Estrutura de uma sessão
```
<notas>/<projeto>/<tema>/
├── briefing.md          # briefing do humano
├── context.md           # decisões herdadas de temas anteriores (fotografia)
├── decisions.md         # decisões humanas
├── state.md             # propostas atuais — não são decisões
├── transcript.md        # histórico completo
├── session.json         # fonte de verdade para retomar
├── conclusion.md        # exportação: rascunho consolidado
├── execution_prompt.md  # exportação: prompt de execução do Codex revisado pelo Claude
└── handoff.md           # exportação: resumo para outra IA
```
Todos os arquivos são Markdown simples, então a pasta de notas abre direto como cofre do Obsidian.

O contexto herdado é uma fotografia das decisões e do trecho final do estado de cada sessão anterior, com a origem de cada parte. Ele não é sincronizado depois. Revise conflitos e propostas antigas.

## Limitações

- Os prompts e a interface estão em português, e os modelos respondem em português.
- As restrições de ferramentas nas CLIs reduzem o risco, mas não são um isolamento de segurança. Não coloque credenciais nem dados confidenciais de clientes no briefing.
- Não há garantia de execução exatamente uma vez, e a mesma sessão não pode rodar em dois computadores ao mesmo tempo. Sincronize antes e depois.
- As exportações são rascunhos. Nada é executado automaticamente, e o prompt de execução exige aprovação humana. A geração usa o histórico completo e pode consumir mais tokens. Regenerar substitui os arquivos de exportação, mas não o histórico.

## Licença

[MIT](LICENSE)
