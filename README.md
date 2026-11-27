# Tempo skills for AI agents

Your Tempo vault is plain-text files you own. These skills teach any agent that reads the open
[Agent Skills](https://agentskills.io) format — Claude, ChatGPT, Codex, Cursor, Copilot and others —
how Tempo writes those files, so it can read your outcomes and journal and add to them without
breaking anything. Tempo sells no AI: you bring your own agent, your files stay yours.

| Skill | What it teaches |
|---|---|
| [tempo-vault](tempo-vault/SKILL.md) | The folder, both formats, the rules — load it first |
| [tempo-day](tempo-day/SKILL.md) | A day's outcomes, writing a journal entry, measures, pictures |
| [tempo-capture](tempo-capture/SKILL.md) | `tempo://` links: capture to the Inbox or today, open pages, focus |
| [tempo-review](tempo-review/SKILL.md) | The week and the Friday Reflection, months and quarters (read-only) |
| [tempo-shelf](tempo-shelf/SKILL.md) | Your notes: PARA, Denote names and heads, links |
| [tempo-delegate](tempo-delegate/SKILL.md) | Work your Delegate to AI, Buy and Sell lists: the best price for what you want to buy (and watching it), a listing for what you sell — never buys or pays |

## Install

Copy the folders into your agent's skills folder — for Claude Code, `~/.claude/skills/`; for other
agents, the folder their documentation names — and point the agent at your vault.

## What they send

Nothing by themselves. Whatever an agent reads from your vault becomes part of that conversation with
the agent's own model provider — read the provider's terms, and keep a vault you don't want read out of
the agent's reach.
