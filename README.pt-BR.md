# AI Brainstorm Lab

[English](README.md) · **Português**

Ferramenta de linha de comando que coloca dois agentes de IA, o **OpenAI Codex CLI** e o **Anthropic Claude Code**, para fazer brainstorm de um tema juntos, com papéis estruturados. Um humano mantém o controle de todas as decisões.

Em vez de pedir uma resposta a um único modelo, o lab conduz um debate curto. Os dois modelos propõem de forma independente, depois se revezam criticando e sintetizando o trabalho um do outro, e um revisor final audita o resultado. A cada pausa, o humano pode orientar a discussão, registrar decisões, fazer uma pergunta direta a qualquer um dos modelos e exportar o resultado como um prompt de execução revisado para outra IA.

> Um único arquivo Python, só com a biblioteca padrão. Usa os logins locais das CLIs. O script remove as variáveis de chave de API da OpenAI e da Anthropic e a variável de token de autenticação da Anthropic do ambiente dos subprocessos.

## Por quê

Pedir ideias a um modelo só costuma render um único enquadramento do problema, apresentado com muita confiança. Este projeto testa na prática algumas ideias:

- **Propostas independentes primeiro.** Os dois modelos respondem ao briefing sem ver um ao outro, o que dá espaço para cada modelo abordar o problema por conta própria.
- **Crítica cruzada entre modelos.** Nas rodadas programadas, os modelos alternam quem critica e quem sintetiza.
- **O humano decide, os modelos propõem.** Use `/decisao` para registrar uma aprovação. O feedback orienta a conversa, e a síntese registra escolhas explícitas do feedback como direção humana.
- **Manter as pendências visíveis.** Os prompts pedem que o modelo preserve os pontos em aberto no material recebido, as divergências e as perguntas que ainda precisam de resposta humana.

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
    RV --> E[Codex rascunha a conclusão e o prompt de execução]
    E --> X[Claude revisa e devolve o prompt de execução]
    H((Humano)) -. feedback, decisões e perguntas a cada pausa .-> R
    X --> A[Humano revisa e decide se usa o rascunho]
```

| Papel | O que faz |
|---|---|
| **Proponente** | Por padrão, até 3 opções distintas, separando fatos de hipóteses, cada uma com um primeiro passo barato e verificável. |
| **Crítico** | Pontos sólidos, lacunas ordenadas por impacto, premissas frágeis com formas baratas de testá-las e contradições com as decisões humanas. Toda crítica precisa vir com uma sugestão. |
| **Sintetizador** | Documento autocontido que separa *Decidido* de *Opções em aberto*, preserva divergências e leva adiante os pontos em aberto do contexto recebido. |
| **Revisor** | Audita a síntese mais recente contra as decisões humanas e as respostas anteriores que recebe, aponta omissões e afirmações sem base e dá um veredito: pronta, pronta com ajustes ou refazer. |

Os prompts do debate dão prioridade às decisões humanas atuais, seguidas do feedback, do briefing e das respostas dos modelos. Eles pedem que o modelo aponte conflitos com o contexto herdado e trate respostas anteriores como material de referência.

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
| `/sair` | Pausa. A sessão pode ser retomada depois. `/ajuda` lista os comandos |

`/finalizar` e o modo `auto` geram a conclusão e o prompt revisado. O handoff é feito pelo Codex separadamente, com `/handoff` ou pela opção 7 do menu. O veredito do revisor do debate serve de orientação.

## Notas de engenharia

- **Retomável por construção.** O `session.json` guarda plano, posição atual, respostas, feedback e métricas. Cada etapa concluída do debate é salva por meio de um arquivo temporário seguido de renomeação. Na retomada, o programa também lê o briefing, as decisões e o contexto herdado dos arquivos Markdown.
- **Respostas recentes.** As duas primeiras propostas programadas recebem o briefing sem as respostas anteriores. As chamadas seguintes do debate recebem as últimas quatro respostas, mais a síntese e a revisão mais recentes quando alguma delas fica fora da janela. O briefing, o feedback, as decisões e o contexto herdado também entram no prompt. As exportações usam o histórico inteiro.
- **Agentes com o mínimo de poder.** Cada chamada roda numa pasta temporária nova. O Codex usa sandbox somente leitura e um perfil dedicado. O Claude roda sem ferramentas, com configuração MCP restrita e sem persistir a sessão. O script remove do ambiente dos subprocessos as variáveis de chave de API e de token mencionadas acima.
- **Passagem de argumentos às CLIs.** No Windows, o caminho da CLI e os argumentos chegam a um script fixo do PowerShell por variáveis de ambiente. Os argumentos são codificados em JSON, e o prompt vai pela entrada padrão.
- **Validação de entradas.** Os nomes das pastas de sessão passam por normalização (nomes reservados do Windows são recusados), o caminho da sessão precisa ficar dentro da pasta de notas e toda chamada tem tempo limite.
- **Falhas claras.** Uma verificação inicial confirma que as duas CLIs estão logadas. Os erros das CLIs são classificados (limite de uso, autenticação, argumentos incompatíveis) em mensagens que dizem o que fazer.
- **Código e notas separados.** As sessões ficam numa pasta escolhida pelo usuário (por exemplo, um cofre Obsidian sincronizado), configurada em cada máquina. O repositório publicado contém o script, os prompts, a documentação e a licença. Guarde as notas privadas fora do checkout. Para uma pasta interna, confira se o caminho escolhido está no `.gitignore` antes de adicionar arquivos ao Git.
- **Modo simulação** (`--dry-run`): usa uma cópia temporária da sessão e respostas simuladas. Use uma sessão nova com `--mode auto` para simular o debate inteiro e a exportação do prompt.

A duração de cada chamada fica registrada em `session.json`. Para o Codex, também o modelo e os tokens, quando ele informa. No modo texto, a CLI do Claude não fornece modelo nem tokens.

## Como usar

### Requisitos
- Python 3.10+
- [Codex CLI](https://github.com/openai/codex) e [Claude Code](https://docs.anthropic.com/en/docs/claude-code) instalados e logados
- Perfil dedicado do Codex em `~/.ai-brainstorm/codex/`, com `config.toml` e login autenticado nesse perfil. O script aponta o Codex para essa pasta por meio de `CODEX_HOME`. Configure e confira o login usando esse mesmo perfil. O Claude usa o login local já existente do Claude Code.

Desenvolvido no Windows. Os fluxos de sessão e exportação da v2.2 foram verificados localmente com respostas simuladas. Uma execução completa da v2.2 com as duas CLIs reais ainda está pendente. O caminho para Linux e macOS ainda aguarda testes.

### Executar
```powershell
py brainstorm.py
```
Ao abrir o menu sem uma configuração existente, o programa pergunta onde guardar as notas e salva a resposta em `~/.ai-brainstorm/config.json`. A configuração vale para aquele computador, porque a letra do Drive pode mudar entre máquinas. A pasta de notas é procurada nesta ordem:

1. argumento `--notas <pasta>`
2. variável de ambiente `AI_BRAINSTORM_NOTAS`
3. `~/.ai-brainstorm/config.json`
4. pergunta no menu

Se a pasta configurada estiver indisponível, verifique se o Drive está montado. Para escolher outra pasta, ajuste `AI_BRAINSTORM_NOTAS` ou corrija ou remova `~/.ai-brainstorm/config.json`. Para retomar sessões antigas, aponte a pasta de notas para a própria pasta `sessions/` que já as contém.

Pelo menu você pode:
- iniciar ou retomar um brainstorm;
- abrir um novo tema de um projeto existente, com a opção de recuperar o contexto dos temas anteriores;
- consultar históricos e decisões;
- gerar ou ler exportações (opção 7);
- trocar a pasta de notas (opção 8).

Com `AI_BRAINSTORM_NOTAS` definida, a opção 8 troca a pasta do menu atual e grava o novo padrão. Na próxima execução, a variável de ambiente volta a prevalecer.

Para colar o briefing, termine com `/enviar` numa linha própria.

### Linha de comando
```powershell
py brainstorm.py --session meu-projeto/meu-tema --resume --mode interactive
py brainstorm.py --notas "D:\notas" --session meu-projeto/meu-tema --resume --dry-run --mode auto
```
Os modos são `auto`, `interactive` e `step`. `--session` é obrigatório no modo por argumentos e deve ser um caminho relativo à pasta de notas. Use `--resume` para uma sessão já iniciada. Para retomar uma sessão iniciada, use o mesmo número de rodadas. Se você omitir, ele é lido do JSON.

### Estrutura de uma sessão
```
<notas>/<projeto>/<tema>/
├── briefing.md          # briefing do humano
├── context.md           # fotografia de decisões e propostas anteriores
├── decisions.md         # decisões humanas
├── state.md             # propostas atuais — não são decisões
├── transcript.md        # histórico completo
├── session.json         # fonte de verdade para retomar
├── conclusion.md        # exportação: rascunho consolidado
├── execution_prompt.md  # exportação: prompt de execução do Codex revisado pelo Claude
└── handoff.md           # exportação: resumo para outra IA
```
As notas e exportações são Markdown, e a pasta pode ser aberta como cofre do Obsidian. O `session.json` guarda o progresso do programa.

O contexto herdado guarda uma fotografia das decisões e dos últimos 6.000 caracteres de `state.md` de cada tema anterior, com a origem de cada parte. Ele fica em `context.md` para consulta. Registre aprovações do tema atual em `decisions.md`.

## Limitações

- Os prompts e a interface estão em português, e os modelos respondem em português.
- As restrições de ferramentas nas CLIs reduzem o risco, mas não são um isolamento de segurança. Não coloque credenciais nem dados confidenciais de clientes no briefing.
- Não há garantia de execução exatamente uma vez, e a mesma sessão não pode rodar em dois computadores ao mesmo tempo. Sincronize antes e depois.
- As exportações são rascunhos para aprovação humana antes do uso. O Lab gera os textos e encerra a sessão com `/finalizar`. Se uma chamada a um agente falhar durante a regeneração, a conclusão e o prompt anteriores continuam disponíveis. Uma regeneração bem-sucedida substitui os rascunhos e preserva o histórico.

## Licença

[MIT](LICENSE)
