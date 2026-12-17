---
name: tempo-shelf
description: Work with the Shelf in a Tempo vault — the user's own notes under shelf/, usually PARA folders (Projects, Areas, Resources, Archive) with Denote file names and heads, in Org mode or Markdown. Use when the user asks about their notes, projects, areas or resources, wants a note found, summed up or changed, or links between notes fixed. Requires the tempo-vault skill.
---

# The Shelf

> **Scope:** only the vault and perspective the user named — see **tempo-vault › Scope**. Never another
> vault, and never another perspective's files, unless the user asks.

Read **tempo-vault** first. `shelf/` holds the user's own notes — Tempo's journal and outcomes live
elsewhere. A note may be Org or Markdown whatever the vault's format; a note keeps its own.

## Where things are

Usually PARA: `shelf/1-Projects/`, `shelf/2-Areas/`, `shelf/3-Resources/`, `shelf/4-Archive/`. A project
or an area is a note tagged `project` or `area`, often in a folder of its own with notes beside it.

## Denote names and heads

Most notes are named the Denote way: `IDENTIFIER--title-words__tag1_tag2.org`, e.g.
`20260217T191001--carrying-water__resource.org`. The identifier is when it was made, to the second.

The head on top:

**Org mode**

```org
#+title:      Carrying Water
#+date:       [2026-02-17 Tue 19:10]
#+filetags:   :resource:health:
#+identifier: 20260217T191001
```

**Markdown**

```markdown
---
title:      "Carrying Water"
date:       2026-02-17T19:10:01+01:00
tags:       ["resource", "health"]
identifier: "20260217T191001"
---
```

Other keys may follow (`#+ARCHIVE:`, `medium:` …): keep them exactly as they are.

## Links between notes

| | Org | Markdown |
|---|---|---|
| Another note by identifier | `[[denote:20260101T090000][Wells]]` | `[Wells](denote:20260101T090000)` |
| A note by its file | `[[file:../1-Projects/…--garmin__project.org][Garmin]]` | `[[file:../1-Projects/…--garmin__project.org\|Garmin]]` |
| A picture | `[[file:../media/2026/well.jpg]]` | `![](../media/2026/well.jpg)` |

Prefer `denote:` links: they survive a note's file changing its name or its format.

## Reading

Search the Shelf (file names carry titles and tags) before opening notes. Open only the notes the
question needs; quote the lines you rely on and name the files.

## A to-do's day

A to-do in a note can have a day: Tempo then shows it in the Agenda, and in Today on that day. It stays in
its note.

**Org mode** — only a heading with a keyword has a day, on the line right under it; a `- [ ]` is a step and
has none:

```org
** TODO Call the bank
SCHEDULED: <2026-12-17 Thu 09:30>
```

**Markdown** — a `- [ ]` line keeps its day in a comment at the very end of the line; the time is optional:

```markdown
- [ ] Call the bank <!-- due: 2026-12-17 09:30 -->
- [ ] Water the plants <!-- due: 2026-12-17 · repeat: every week · done: 2026-12-10 -->
```

- Set, move or take off a day only when the user asks. No day: remove the `due` and `repeat` parts, and the
  whole comment when nothing is left in it.
- Parts are split by ` · `. Change only the one you mean and keep the others.
- Ticking a Markdown line: `[x]`, the comment stays. One with `repeat:` is **not** ticked: leave it `[ ]`, move
  `due` to its next date, and add today to `done:` (dates split by `, `).
- An Org heading whose date repeats (`+1w`) is best ticked in Tempo or Emacs, which move the date and write
  its log.

## Changing a note

Only when the user asks, and only that note:

- Change what was asked; keep the head, headings, other lines and the file name exactly as they are.
- Read the file again right before writing; never write it back from an older copy.
- Never make, rename, move or delete a note — the user does that in Tempo, which keeps Denote's name,
  the head and every link to the note in step. To turn a note from Org into Markdown or back, tell the
  user to use the format chip by the note's name in Tempo: it converts the head, the words and the
  links, and points every link to the note at its new name.
