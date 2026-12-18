---
name: tempo-capture
description: Add things to Tempo and open its pages through the app itself, with tempo:// links — capture a to-do to the Inbox or straight into today, open today, a day, a week, the Friday Reflection, start or stop a focus session. Use when the user asks to add a task, remind them, capture an idea, plan something for today, open a Tempo page, or start a focus timer. Safer than editing files — Tempo writes the line itself. Requires the tempo-vault skill.
---

# Capturing and opening through Tempo

> **Scope:** only the vault and perspective the user named — see **tempo-vault › Scope**. Never another
> vault, and never another perspective's files, unless the user asks.

Tempo answers `tempo://` links (and `triada-tempo://`, the same, for scripts). A link goes through the
app, so the line it adds is written with the right stamp, format and place — **prefer a link to editing
a file** whenever one fits.

How to open one:

- **macOS:** run `open "tempo://capture?text=call%20the%20bank"` — only when the user asked you to act.
- **iPhone / iPad, or no shell:** give the user the link to tap.

Encode the words as URL text: space `%20`, `#` `%23`, `&` `%26`, `?` `%3F`, line break `%0A`.

## Capture

| Link | What it does |
|---|---|
| `tempo://capture?text=<words>` | Adds a to-do to the Inbox |
| `tempo://capture?text=<words>&pull=1` | Puts it straight into today's agenda |
| `tempo://capture?text=<words>&pull=1&slot=0` | …serving today's first outcome (`0`, `1` or `2`) |

A `slot` without `pull=1` is refused, and so is a link with no `text`.

Write the to-do the way the user writes theirs: short, a verb first, their language, their `#tags`.
One link per to-do. Several at once: open them one after another, then say in one line what you added.

## Open a page

`tempo://open?page=<key>`:

| Key | Page |
|---|---|
| `today`, `yesterday`, `tomorrow` | That day |
| `inbox` | The Inbox |
| `day:2026-11-27` | One day |
| `week:2026-W48`, `wo` | One week, or this week's outcomes |
| `friday:2026-W48` | That week's Friday Reflection |
| `month:2026-11`, `mo` | One month, or this month's outcomes |
| `monthly:2026-11` | That month's reflection |
| `quarter:2026-Q4`, `yo` | One quarter, or this period's yearly outcomes |
| `year:2026` | The year |
| `focus` | The focus timer |
| `find` | Find in the vault |
| `files&file=<path under shelf/>` | One note on the Shelf |

Add `&persp=<name>` to any link to switch to a perspective first (`tempo://open?page=today&persp=work`)
— only the perspective the user named. A link acts on the vault open in Tempo: if the user named another
vault, tell them to open that one in Tempo first rather than sending the link.
An unknown key is refused — never guess one.

## Focus

| Link | What it does |
|---|---|
| `tempo://focus/start?minutes=25` | Starts a 25-minute session |
| `tempo://focus/start?slot=1` | …on today's second outcome |
| `tempo://focus/start?minutes=45&subject=write%20the%20spec` | …on words of its own |
| `tempo://focus/stop` | Stops the running session |

A session already running refuses a new start — Tempo never throws away time already counted.
Start or stop one only when the user asks.

## When there is no link for it

Editing outcomes, ticking a to-do done, moving a line between lists: those are done in Tempo. Open the
page with a link and say what to click — never edit the file by hand for them.
