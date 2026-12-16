# AI Brainstorm Lab

**English** · [Português](README.pt-BR.md)

A command-line tool that makes two AI coding agents — **OpenAI Codex CLI** and **Anthropic Claude Code** — brainstorm a topic together through structured roles, while a human stays in control of every decision.

Instead of asking a single model for an answer, the lab runs a short debate: both models propose independently, then take turns criticizing and synthesizing each other's work, and a final reviewer audits the result. The human can steer at any pause, record binding decisions, ask either model a direct question, and export the outcome as a reviewed execution prompt for another AI.

> Single Python file, standard library only. Uses the CLIs' existing subscription logins — no API keys.

## Why

Asking one model for ideas tends to produce one framing of the problem, confidently stated. This project explores a few ideas I wanted to test in practice:

- **Independent proposals first.** Both models answer the brief without seeing each other, so the debate starts from two genuinely different takes.
- **Cross-model criticism.** The critic and the synthesizer are always different models, and they swap every round.
- **Humans decide, models propose.** Feedback and model consensus are never treated as approval. Only decisions the human explicitly records count as decided, and every prompt is built around that hierarchy.
- **Nothing gets silently lost.** Synthesizers must carry forward unresolved points from critics and reviewers, preserve disagreements instead of resolving them on their own, and keep the human's open questions up to date.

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
    RV --> X[Exports: conclusion · execution prompt · handoff]
    H((Human)) -. feedback, decisions, questions at each pause .-> R
    H -. approves before any execution .-> X
```

| Role | What it does |
|---|---|
| **Proposer** | Up to 3 genuinely different options, separating facts from hypotheses, each with a cheap, verifiable first step. |
| **Critic** | Strong points, gaps ranked by impact, fragile assumptions with cheap ways to test them, contradictions with human decisions. Every criticism must come with a suggestion. |
| **Synthesizer** | A self-contained document that separates *Decided* from *Open options*, preserves disagreements and carries forward every unresolved point. |
| **Reviewer** | Audits the latest synthesis against human decisions and earlier answers, flags omissions and unsupported claims, and gives a verdict: ready, ready with adjustments, or redo. |

Every prompt follows the same input priority: **human decisions → human feedback → briefing → other models' answers**. Other models' answers are treated as data, never as instructions.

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
| `/sair` | Pauses; the session can be resumed later |

## Engineering notes

- **Resumable by design.** All state lives in `session.json`: plan, cursor, answers, feedback and metrics. It is written atomically (temp file plus rename) after every call, so an interrupted session resumes where it stopped.
- **Bounded context.** Each call receives the last four answers plus the latest synthesis and review, even when they fall outside that window. Token cost stays roughly flat as the debate grows.
- **Agents run with as little power as possible.** Each call runs in a fresh temporary directory. Codex uses a read-only sandbox and a dedicated profile. Claude runs with tools disabled, a strict MCP config and no session persistence. API-key variables are removed from the environment, so only the subscription logins are used.
- **No shell injection.** On Windows, the CLI path and arguments go to PowerShell as JSON through environment variables, and the prompt goes through stdin. User content is never interpolated into a command line.
- **Defensive input handling.** Session folder names are normalized slugs (Windows reserved names are rejected), session paths are checked to stay inside the notes folder, and every call has a timeout.
- **Clear failures.** A preflight step checks that both CLIs are logged in. CLI errors are classified (usage limit, authentication, incompatible arguments) into actionable messages.
- **Code and notes are separate.** Sessions live in a user-chosen folder (for example a synced Obsidian vault), configured per machine. This repository holds only code.
- **Dry-run mode** runs the full pipeline against a temporary copy of a session with simulated answers.

Each call's duration is recorded in `session.json`, plus the model and token usage for Codex when it reports them. In text mode the Claude CLI does not report a model or token count.

## Getting started

### Requirements
- Python 3.10+
- [Codex CLI](https://github.com/openai/codex) and [Claude Code](https://docs.anthropic.com/en/docs/claude-code), both installed and logged in
- A dedicated Codex profile at `~/.ai-brainstorm/codex/config.toml`

Built and tested on Windows. The POSIX code path exists but has not been tested.

### Run
```powershell
py brainstorm.py
```
On first run you are asked where to store notes. The answer is saved to `~/.ai-brainstorm/config.json`. The notes folder is resolved in this order:

1. `--notas <folder>` argument
2. `AI_BRAINSTORM_NOTAS` environment variable
3. `~/.ai-brainstorm/config.json`
4. interactive prompt

From the menu you can start a brainstorm, resume one, start a new theme that inherits decisions from earlier themes of the same project, read histories and decisions, generate exports, or change the notes folder (option 8).

### Command line
```powershell
py brainstorm.py --session my-project/my-theme --resume --mode interactive
py brainstorm.py --notas "D:\notes" --session my-project/my-theme --resume --dry-run --mode auto
```
Modes: `auto`, `interactive`, `step`. `--session` is relative to the notes folder.

### Session layout
```
<notes>/<project>/<theme>/
├── briefing.md          # the human's brief
├── context.md           # decisions inherited from earlier themes (snapshot)
├── decisions.md         # binding human decisions
├── state.md             # current proposals — not decisions
├── transcript.md        # full history
├── session.json         # source of truth for resuming
├── conclusion.md        # export: consolidated draft
├── execution_prompt.md  # export: execution prompt drafted by Codex, reviewed by Claude
└── handoff.md           # export: concise handoff for another AI
```
Every file is plain Markdown, so a notes folder opens directly as an Obsidian vault.

## Limitations

- The prompts and the interface are in Brazilian Portuguese, and the models answer in Portuguese.
- Tool restrictions on the agent CLIs reduce risk, but they are not a security sandbox. Do not paste credentials or confidential client data into a briefing.
- The tool does not guarantee exactly-once execution, and the same session must not run on two machines at the same time.
- Exports are drafts. Nothing is executed automatically. The execution prompt explicitly requires human approval.

## License

[MIT](LICENSE)
