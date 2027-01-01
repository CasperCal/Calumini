# Calumini

Calumini is a shared AI workspace: one folder of plain Markdown notes that several AI tools read and write together. Decide something with Claude, and Gemini knows about it at your next message.

No server, no account and no database. The notes stay in a folder you choose, and you can open and edit them yourself.

## What you get

- **Ongoing syncing.** Each AI is told to check the shared notes before it replies and save new decisions afterwards. You don't have to ask.
- **A one-time setup.** The `setup-workspace` skill creates the folder, the shared rules and the steps for each AI tool.
- **Manual control.** The `sync-workspace` skill catches Claude up or saves everything when you ask.

The syncing comes from rules that each AI follows, not from a program running in the background.

## The problem

Each AI assistant keeps its own memory. If you use more than one, you end up explaining the same project twice and copying answers between them.

## How it works

| File | Job |
| --- | --- |
| `AGENTS.md` | The only full copy of the rules, written for any AI |
| `GEMINI.md`, `CLAUDE.md` | Short pointers to `AGENTS.md` |
| `MEMORY.md` | Lasting facts and preferences |
| `HANDOFF.md` | Current decisions, status and next steps |
| `projects/` | One file per big project |

Each AI reads the notes at the start of a session, checks for changed files before it replies, and saves when something worth keeping changed. It edits only the lines that changed and signs them with its name.

### Commands

Say **"save state"** or **"hand off"** to explicitly make an AI check the conversation against the shared workspace and save anything it missed.

You shouldn't normally need them. The rules already tell each AI to check the workspace before every reply, re-read the files that changed, and save anything new afterwards. Use the commands as a safety net, for example before you switch to another AI.

## Install

### Claude Code

```
claude plugin marketplace add CasperCal/Calumini
claude plugin install calumini@caspercal-plugins
```

Then ask: "Set up a shared AI workspace."

### Without the plugin

Copy the files from [`skills/setup-workspace/assets/templates`](skills/setup-workspace/assets/templates) into a new folder under these names:

| Template | Save as |
| --- | --- |
| `rules.template.md` | `AGENTS.md` |
| `claude-pointer.template.md` | `CLAUDE.md` |
| `gemini-pointer.template.md` | `GEMINI.md` |
| `memory.template.md` | `MEMORY.md` |
| `handoff.template.md` | `HANDOFF.md` |
| `project.template.md` | `projects/_template.md` |

Then fill in `MEMORY.md` and open that folder in your AI tools.

### Claude app

The app needs to be told where the folder is. Paste this once into your saved instructions in Settings, with your own path:

```
Shared Workspace Protocol:

At the start of every chat, read AGENTS.md, MEMORY.md and HANDOFF.md in <FOLDER PATH>, and follow the rules in AGENTS.md for the whole chat. This includes checking for changed files before each reply and saving automatically after each reply, without me asking. Sign your saves as Claude.
```

## Which tools work

| Tool | Reads | Status |
| --- | --- | --- |
| Claude desktop app | Saved instructions | Tested with the first version, where the rules were in `GEMINI.md` |
| Gemini CLI | `GEMINI.md` | Tested with the first version, where the rules were in `GEMINI.md` |
| Claude Code | `CLAUDE.md` | Should work, not tested yet |
| Codex (ChatGPT) | `AGENTS.md` | Should work, not tested yet |
| Grok Build | `AGENTS.md` | Should work, not tested yet |
| Antigravity CLI | `AGENTS.md`, `GEMINI.md` | Should work, not tested yet |
| Copilot CLI | `AGENTS.md` | Should work, not tested yet |

Chat websites can't open a folder on your computer. The rules tell an AI that can't save to say so, and to give you a block to paste into one that can.

## Design choices

- **Plain files instead of a server.** Nothing to host, and you can read every note.
- **One rules file.** The first version kept the rules in `GEMINI.md`. Adding more AIs would have meant several copies drifting apart, so the rules moved to `AGENTS.md`.
- **Save on change, not on every message.** Saving everything would bury the useful notes.
- **Re-read before writing.** Another AI may have edited the file a minute ago.
- **Suggestions are labelled.** An AI's idea should not turn into your decision because another AI read it later.

## Limits

- These are written instructions, not a background sync. An AI can miss a save. Say "save state" for a full check.
- There is no file locking. Avoid having two AIs edit the same project file at the same moment.
- Every connected tool can read everything in the folder, and sends what it reads to its provider. Keep private details out.
- Nothing here blocks a tool from ignoring the rules.

## Privacy

Calumini sends nothing to its developer. Your notes stay in your folder, and the AI tools you connect can read them. See the [privacy policy](PRIVACY.md).

## Credits

Designed by [CasperCal](https://github.com/CasperCal) and built with Claude.

The name combines Claude and Gemini, the first two AIs it connected, with my last name, Caluwe.

Independent project, not affiliated with Anthropic, Google, OpenAI, xAI or GitHub.

## License

[MIT](LICENSE)
