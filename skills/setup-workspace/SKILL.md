---
name: setup-workspace
description: Creates a shared AI workspace, a folder of Markdown notes that Claude, Gemini, ChatGPT (Codex), Grok and other AI tools read and write together. Use when the user says "set up a shared AI workspace", "make my AIs share memory", "share context between Claude and Gemini" or "add another AI to my workspace".
---

# Set up a shared AI workspace

Create the folder from the files in `assets/templates/` next to this skill, then help the user connect each AI tool.

The templates have neutral names so that no tool loads them from inside the plugin. Give each one its real name when you copy it:

| Template in `assets/templates/` | Save in the workspace as |
| --- | --- |
| `rules.template.md` | `AGENTS.md` |
| `claude-pointer.template.md` | `CLAUDE.md` |
| `gemini-pointer.template.md` | `GEMINI.md` |
| `memory.template.md` | `MEMORY.md` |
| `handoff.template.md` | `HANDOFF.md` |
| `project.template.md` | `projects/_template.md` |

## 1. Choose the folder

Ask where the workspace should live, unless the user already said. Suggest `AI-Shared-Workspace` in their home folder. It must be on the user's own computer: in a cloud session, ask for access to that folder and never create it only in the cloud session.

If the user's folder can't be reached, say so. Offer the template files as a download for them to put in place, and don't report the workspace as set up.

## 2. Check what is there

List the folder before writing.

- **Empty or new:** copy every template under its real name.
- **Has workspace files already:** never overwrite them. Show which files are missing and which differ, and add only what the user agrees to.
- **Has an older `GEMINI.md` or `CLAUDE.md` holding the full rules:** offer to move the rules to `AGENTS.md` and turn those files into pointers.

Change only the names, not the contents. `AGENTS.md` needs no editing.

## 3. Fill in MEMORY.md

Ask the user for a few lines: their name, what they do, how they like answers, and active projects. Write only what they tell you. Leave a section blank if they skip it. Don't copy facts from your own memory or past chats unless the user asks, because every AI tool they connect can read this file.

Create one file in `projects/` for each project they want tracked, using `projects/_template.md`.

## 4. Connect the AI tools

Ask which tools they use, and give only those steps.

| Tool | Step |
| --- | --- |
| Claude app | Paste the text below into the saved instructions in Settings |
| Claude Code | Start it in the folder. It loads `CLAUDE.md` |
| Gemini CLI | Start it in the folder. It loads `GEMINI.md` |
| Antigravity CLI | Start it in the folder. It loads `AGENTS.md` and `GEMINI.md` |
| Codex (ChatGPT) | Open the folder as the project and trust it. It loads `AGENTS.md` |
| Grok Build | Open the folder. It loads `AGENTS.md` |
| Copilot CLI | Start it in the folder. It loads `AGENTS.md` |
| Chat websites without folder access | They can't read or save here. Use the handoff block described in `AGENTS.md` |

Text for the Claude app, with the real folder path filled in:

```
Shared Workspace Protocol:

At the start of every chat, read AGENTS.md, MEMORY.md and HANDOFF.md in <FOLDER PATH>, and follow the rules in AGENTS.md for the whole chat. This includes checking for changed files before each reply and saving automatically after each reply, without me asking. Sign your saves as Claude.
```

You can't change these settings yourself, so don't claim you did.

## 5. Finish

List the folder to confirm the files exist. Then give the user this test:

1. Tell one AI: "I've decided to call our test project Bluebird."
2. Ask another: "What's our test project called?"

Mention two limits: saving depends on each AI following written rules, so a save can be missed, and every connected tool can read everything in the folder.
