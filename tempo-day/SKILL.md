---
name: tempo-day
description: Work with one day in a Tempo vault — read its three outcomes, write a journal entry (a log, a dictated note, a measure like glucose or weight, a picture), exactly the way the Tempo app writes them, in Org mode or Markdown. Use when the user asks to log, journal, note something for today, record a measurement, or asks what they did or planned on a day. Requires the tempo-vault skill.
---

# A day in Tempo

> **Scope:** only the vault and perspective the user named — see **tempo-vault › Scope**. Never another
> vault, and never another perspective's files, unless the user asks.

A day lives in `days/YYYY-MM-DD.org` (or `.md`). Read **tempo-vault** first for the rules.

## What a day file looks like

Exactly as Tempo writes it — headings come in the user's language; these are the English ones.

**Org mode**

```org
#+title: Friday · 27 Nov 2026
#+date: 2026-11-27
#+type: day
#+TODO: TODO NEXT INPROCESS WAITING | DONE CANCELLED

* Three Outcomes

** DONE I have sent the build to review — now I can plan the ads → #1
SCHEDULED: <2026-11-27 Fri>
** TODO Call the bank
SCHEDULED: <2026-11-27 Fri>
** TODO Walk 5 km → #2
SCHEDULED: <2026-11-27 Fri>

* Pulled from Inbox

* Journal
- [2026-11-27 Fri 08:12] Morning glucose before breakfast #glp1
  glucose:: 5.4
  [[file:../media/2026/2026-11-27-0812.jpg]]
```

**Markdown**

```markdown
---
date: 2026-11-27
type: day
---

# Friday · 27 Nov 2026

## Three Outcomes
- [x] I have sent the build to review — now I can plan the ads → #1
- [ ] Call the bank
- [ ] Walk 5 km → #2

## Pulled from Inbox

## Journal
- 08:12 — Morning glucose before breakfast #glp1
  glucose:: 5.4
  ![](../media/2026/2026-11-27-0812.jpg)
```

## Reading a day

- The **three outcomes** are the first section. Report them in plain words: open, done or cancelled,
  and what they serve one level up (`→ #n` is that outcome of the week).
- The **journal** is the record of what happened, in time order. Lines indented under an entry belong to it.
- **Measures** are `name:: value` lines under an entry. To answer "how is my glucose", search `glucose::`
  across `days/` — newest first, a few weeks at most unless asked.

## Writing a journal entry

Only when the user asks you to log something. Then:

1. **Follow how they logged it before.** Search `days/` for the same words or tags, read the newest
   few entries, and write the new one the same way — same lines, same order, same tags, same measure
   names. Ask when there is nothing to follow.
2. **Read today's file again right before writing.** Add your lines at the **end of the journal
   section** and change nothing else.
3. **The stamp is the real time now:**
   - Org: `- [2026-11-27 Fri 08:12] words` — the date, the weekday's three English letters, the time.
   - Markdown: `- 08:12 — words` (an em dash between).
4. **More lines** go under it, indented **two spaces**: more words, measures, picture links.
5. **A measure** is one line each, `name:: value`, the number first (`glucose:: 5.4`, `slept:: 7.5 h`).
   Use the very name used before — Tempo charts them by name. Never put a measure in the words or as a tag.
6. **No journal section yet:** add its heading in its place — after the outcomes, the checklist and
   "Pulled from Inbox", in the user's language as the other day files have it.
7. **No file for the day yet:** don't make one by hand. Ask the user to open the day in Tempo
   (`tempo://open?page=today`), which writes it with its headings, then add the entry.
8. Tell the user in one line what you added and where.

## A picture with an entry

Only a picture, video, sound or PDF the user gave you, for the entry they asked for.

- Save it as `media/YYYY/YYYY-MM-DD-HHMM.<ext>` — the entry's own date and time; lower-case ending;
  `-2`, `-3` after the time if the name is taken. Never overwrite, rename or delete anything in `media/`.
- Link it on its own line under the entry, two spaces in, the path from the day file:
  Org `[[file:../media/2026/2026-11-27-0812.jpg]]`, Markdown `![](../media/2026/2026-11-27-0812.jpg)`
  (a name with a space: `![](<../media/2026/my photo.jpg>)`).
- If your tool can only write text, add the entry without the picture and tell the user to drop the
  picture onto the entry in Tempo.

## Outcomes are the user's

Don't write or tick outcomes in the file. Suggest the words — "I have … — now I can …" — and let the
user set them in Tempo (`tempo://open?page=today`). Tempo keeps their states, their focus time and their
links to the week; a hand edit can break all three.
