# AI Brainstorm Lab

**English** · [Português](README.pt-BR.md)

A command-line tool that makes two AI coding agents — **OpenAI Codex CLI** and **Anthropic Claude Code** — brainstorm a topic together through structured roles, while a human stays in control of every decision.

Instead of asking a single model for an answer, the lab runs a short debate: both models propose independently, then take turns criticizing and synthesizing each other's work, and a final reviewer audits the result. The human can steer at any pause, record binding decisions, ask either model a direct question, and export the outcome as a reviewed execution prompt for another AI.

> Single Python file, standard library only. Uses the CLIs' local logins. The script removes the OpenAI and Anthropic API-key variables and the Anthropic auth-token variable from the subprocess environment.

## Why

Asking one model for ideas tends to produce one framing of the problem, confidently stated. This project explores a few ideas I wanted to test in practice:

- **Independent proposals first.** Both models answer the brief without seeing each other, giving each model room to approach the problem on its own.
- **Cross-model criticism.** The scheduled rounds alternate which model critiques and which synthesizes.
- **Humans decide, models propose.** Use `/decisao` to record approval. Feedback steers the conversation, and the synthesis records explicit choices from feedback under human direction.
- **Keep unresolved points visible.** The prompts ask for unresolved points from the supplied material, disagreements, and questions that still need a human answer.

## How it works

```mermaid
flowchart TD
    B[Briefing written by the human] --> P1[Codex · proposer]
    B --> P2[Claude · proposer]
    P1 --> R
    P2 --> R
    subgraph R[Debate rounds · roles alternate between models]
        C[Critic] --> S[Synthesizer]
    end
    R --> FS[Codex · final synthesis]
    FS --> RV[Claude · reviewer]
    RV --> E[Codex drafts the conclusion and execution prompt]
    E --> X[Claude reviews and returns the execution prompt]
    H((Human)) -. feedback, decisions, questions at each pause .-> R
    X --> A[Human reviews and decides whether to use the draft]
```

| Role | What it does |
|---|---|
| **Proposer** | By default, up to 3 distinct options, separating facts from hypotheses, each with a cheap, verifiable first step. |
| **Critic** | Strong points, gaps ranked by impact, fragile assumptions with cheap ways to test them, contradictions with human decisions. Every criticism must come with a suggestion. |
| **Synthesizer** | A self-contained document that separates *Decided* from *Open options*, preserves disagreements and carries forward unresolved points from the context it receives. |
| **Reviewer** | Audits the latest synthesis against human decisions and the earlier answers it receives, flags omissions and unsupported claims, and gives a verdict: ready, ready with adjustments, or redo. |

The debate prompts give current human decisions priority, followed by feedback, the briefing, and model answers. They ask the models to flag conflicts with inherited context and treat previous responses as reference material.

### Human-in-the-loop commands

In interactive mode the session pauses every two steps:

| Command | Effect |
|---|---|
| free text | Recorded as feedback; the latest item wins on conflict |
| `/decisao` | Records a binding human decision |
| `/perguntar codex\|claude` | Asks one model a direct question |
| `/debater` | Adds another critic and synthesizer round |
| `/consolidar`, `/prompt`, `/handoff` | Exports a conclusion, a cross-reviewed execution prompt, or a handoff note |
| `/finalizar` | Final synthesis and review, then export and close |
| `/sair` | Pauses so you can resume later |

`/finalizar` and `auto` generate the conclusion and reviewed prompt. Request a Codex handoff separately with `/handoff` or menu option 7. The debate reviewer's verdict is advisory.

## Engineering notes

- **Resumable by design.** `session.json` stores the plan, cursor, answers, feedback, and metrics. The program saves each completed debate step using a temporary file and rename. It also reads the briefing, decisions, and inherited context from Markdown when it resumes.
- **Recent model answers.** The first two scheduled proposals omit earlier answers. Later debate calls receive the last four answers plus the latest synthesis and review when either falls outside that window. The briefing, feedback, decisions, and inherited context also go into those requests. Exports use the full discussion history.
- **Agents run with as little power as possible.** Each call runs in a fresh temporary directory. Codex uses a read-only sandbox and a dedicated profile. Claude runs with tools disabled, a strict MCP config and no session persistence. The script removes the API-key and auth-token variables listed above before starting the subprocesses.
- **CLI argument handling.** On Windows, the CLI path and arguments pass to a fixed PowerShell script through environment variables. Arguments are encoded as JSON, and the prompt is sent through stdin.
- **Defensive input handling.** Session folder names are normalized slugs (Windows reserved names are rejected), session paths are checked to stay inside the notes folder, and every call has a timeout.
- **Clear failures.** A preflight step checks that both CLIs are logged in. CLI errors are classified (usage limit, authentication, incompatible arguments) into actionable messages.
- **Code and notes are separate.** Sessions live in a user-chosen folder (for example a synced Obsidian vault), configured per machine. The published repository contains the script, prompts, documentation, and license. Keep private notes outside the checkout. For notes inside it, make sure your chosen path is ignored before committing.
- **Dry-run mode** uses a temporary copy of a session and simulated answers. Pair it with `--mode auto` for a fresh session to exercise the full debate and prompt export.

Each call's duration is recorded in `session.json`, plus the model and token usage for Codex when it reports them. In text mode the Claude CLI does not report a model or token count.

## Getting started

### Requirements
- Python 3.10+
- [Codex CLI](https://github.com/openai/codex) and [Claude Code](https://docs.anthropic.com/en/docs/claude-code), both installed and logged in
- A dedicated Codex home at `~/.ai-brainstorm/codex/`, with `config.toml` and an authenticated Codex login for that home. The script points Codex at this directory through `CODEX_HOME`. Set up and check the login using that same home. Claude uses your existing local Claude Code login.

Developed on Windows. The v2.2 session and export flows were checked locally with simulated agent responses. A full v2.2 run against both real CLIs is still pending. The POSIX path is untested.

### Run
```powershell
py brainstorm.py
```
When you start the menu without an existing configuration, it asks where to store notes. The answer is saved to `~/.ai-brainstorm/config.json`. The notes folder is resolved in this order:

1. `--notas <folder>` argument
2. `AI_BRAINSTORM_NOTAS` environment variable
3. `~/.ai-brainstorm/config.json`
4. interactive prompt

From the menu you can start or resume a brainstorm, open a new theme with optional context from earlier themes of the same project, read histories and decisions, generate exports, or change the notes folder (option 8). If `AI_BRAINSTORM_NOTAS` is set, option 8 changes the current menu's folder and saves the new default. The environment variable takes precedence again the next time you start the program.

If your configured notes folder is unavailable, check whether the drive is mounted. To choose another folder, update `AI_BRAINSTORM_NOTAS` or correct or remove `~/.ai-brainstorm/config.json`. To resume older sessions, choose the old `sessions/` directory itself as the notes folder.

### Command line
```powershell
py brainstorm.py --session my-project/my-theme --resume --mode interactive
py brainstorm.py --notas "D:\notes" --session my-project/my-theme --resume --dry-run --mode auto
```
Modes are `auto`, `interactive`, and `step`. `--session` is required in command-line mode and must be relative to the notes folder. Use `--resume` for an existing session and keep the original round count. The script reads it from the JSON if `--rounds` is omitted.

### Session layout
```
<notes>/<project>/<theme>/
├── briefing.md          # the human's brief
├── context.md           # snapshot of earlier decisions and proposals
├── decisions.md         # binding human decisions
├── state.md             # current proposals — not decisions
├── transcript.md        # full history
├── session.json         # source of truth for resuming
├── conclusion.md        # export: consolidated draft
├── execution_prompt.md  # export: execution prompt drafted by Codex, reviewed by Claude
└── handoff.md           # export: concise handoff for another AI
```
The notes and exports are Markdown and can be opened as an Obsidian vault. `session.json` stores the app's progress. Inherited context is a snapshot of prior decisions and the last 6,000 characters of each prior theme's `state.md`. It stays in `context.md` for reference. Record any approval for the current theme in `decisions.md`.

## Limitations

- The prompts and the interface are in Brazilian Portuguese, and the models answer in Portuguese.
- Tool restrictions on the agent CLIs reduce risk, but they are not a security sandbox. Do not paste credentials or confidential client data into a briefing.
- The tool does not guarantee exactly-once execution, and the same session must not run on two machines at the same time.
- Exports are drafts for human approval before use. The Lab generates text and closes the session on `/finalizar`. If an agent call fails during regeneration, the prior conclusion and prompt stay available. A successful regeneration replaces those drafts. History is preserved.

## License

[MIT](LICENSE)
