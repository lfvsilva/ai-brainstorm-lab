# AI Brainstorm Lab — v2.2

Windows nativo, Python 3.10+, Codex e Claude Code autenticados por assinatura. Sem dependências Python externas. O código e as notas ficam em pastas separadas: as notas podem ficar numa pasta sincronizada (Google Drive, cofre Obsidian etc.) e o código num repositório git.

## Pasta de notas
Na primeira execução sem argumentos o programa pergunta onde guardar as notas e salva a resposta em `~/.ai-brainstorm/config.json` (uma configuração por computador, pois a letra do Drive pode mudar). A pasta é procurada nesta ordem:

1. argumento `--notas <pasta>`;
2. variável de ambiente `AI_BRAINSTORM_NOTAS`;
3. `~/.ai-brainstorm/config.json` (`{"notes_dir": "<pasta>"}`);
4. se nada estiver configurado, o menu pergunta.

Para mudar depois, use a opção 8 do menu. Se a pasta configurada não existir (por exemplo, Drive desmontado), o programa para com erro em vez de criar outra.

## Iniciar
```powershell
Set-Location "<pasta do código>"
py brainstorm.py
```
Menu: novo brainstorm, retomar, consultar históricos, novo tema de projeto, consultar decisões, sair. Para novo tema, escolha uma sessão do projeto e confirme se deseja recuperar contexto. Cole o briefing e finalize com `/enviar` em linha própria. Não é preciso editar arquivos manualmente.

## Conversa
- Texto livre: registra feedback e mantém o prompt aberto; Enter vazio avança.
- `/feedback`: texto multilinha; `/enviar` termina, `/cancelar` descarta.
- `/decisao texto` ou `/decisao`: registra aprovação humana (sem acento no comando).
- `/perguntar codex` ou `/perguntar claude`: pergunta multilinha; também aceita texto na mesma linha.
- `/debater`: insere mais duas chamadas na sequência.
- `/finalizar`: substitui etapas ainda não executadas por síntese e revisão, depois gera conclusão e prompt revisado e encerra.
- `/sair`: pausa; `/ajuda`: lista comandos.

## Arquivos e continuidade
Novos temas ficam em `<pasta de notas>/<projeto>/<tema>/`. Para continuar usando sessões existentes, aponte a pasta de notas para a pasta `sessions` que já as contém. O contexto herdado é uma fotografia das decisões e do trecho final do estado de cada sessão anterior, identificados por origem; não é sincronizado continuamente. Revise conflitos e propostas antigas. O JSON é a fonte de retomada; não há garantia de execução exatamente uma vez. Não execute em dois computadores simultaneamente; sincronize antes e depois.

## CLI alternativa
```powershell
py brainstorm.py --session meu-projeto/meu-tema --resume --mode interactive
py brainstorm.py --notas "D:\notas" --session meu-projeto/meu-tema --resume --dry-run --mode auto
```
`--session` é relativo à pasta de notas. Modos auto, interactive e step. Dry-run trabalha em cópia temporária. Use o mesmo número de rodadas de uma sessão iniciada (inferido do JSON quando omitido). Sessões encerradas ficam disponíveis para consulta.

## Ambiente e segurança
Perfil Codex dedicado `~/.ai-brainstorm/codex/config.toml`; Claude usa OAuth existente, sem `--bare`. Preflight verifica login sem persistir detalhes da conta. Duração e, quando disponíveis, modelo e tokens Codex ficam no JSON. Claude não fornece essas métricas no modo texto. Teste individual Codex anterior: 10.512 → 1.695 tokens (83,9% naquele teste). Restrições de ferramentas não são isolamento absoluto. Não envie credenciais ou dados confidenciais de clientes. A integração real desta versão no Windows requer validação local.

## Exportações v2.1
- `/consolidar`: gera `conclusion.md` sem encerrar.
- `/prompt`: gera conclusão e `execution_prompt.md` com revisão cruzada Codex/Claude.
- `/handoff`: gera `handoff.md` para outra IA.
- `/finalizar`: síntese, revisão e exportação do prompt antes de encerrar.
- Menu 7: consultar ou gerar exportações inclusive de sessões encerradas.

Exportações são rascunhos, não autorização de execução. Revise decisões, escopo e pendências antes de copiar o prompt para outra IA. A geração usa o histórico completo e pode consumir mais tokens; em caso de falha, retome ou regenere pelo menu. Regenerar substitui os arquivos de exportação, não o histórico. O modo auto também gera conclusão e prompt; dry-run usa cópia temporária.
