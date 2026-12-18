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
| [tempo-snow-season](tempo-snow-season/SKILL.md) | Snow season: ski and snowboard days by your lift pass: where to go by sun, open pistes and drive, the season from opening to closing, every resort visited — never buys a pass or books |
| [tempo-kindle](tempo-kindle/SKILL.md) | Kindle and Kindle Scribe: tasks and ideas from your new highlights and handwritten pages to the Inbox, what is worth keeping to the Journal of an Org vault, a drawing as a picture, only what you confirm — never changes the Kindle |

## Install

Copy the folders into your agent's skills folder — for Claude Code, `~/.claude/skills/`; for other
agents, the folder their documentation names — and point the agent at your vault.

## What they send

Nothing by themselves. Whatever an agent reads from your vault becomes part of that conversation with
the agent's own model provider — read the provider's terms, and keep a vault you don't want read out of
the agent's reach.

## Writing a skill

A skill here is shared with every Tempo user and runs in their vaults. There is **no private skill and no
private folder**, and no private data in any skill: no real names, places, addresses, accounts, numbers,
paths (`/Users/…`, iCloud folders), vault names or habits of one person. Examples are made up or public.
A person's own facts stay in their agent's memory, never in a skill file.

Before every commit, push or upload of a skill, check it for private or identifying data; a match stops
it until the line is rewritten in general words.
