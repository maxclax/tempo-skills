---
name: tempo-review
description: Help with Tempo's reviews — the week's three outcomes and its Friday Reflection (3 things going well, 3 to improve, what mattered most), the monthly and yearly reflections, and how a day's outcomes serve the week, month and quarter. Use when the user asks how their week went, wants to prepare or reflect on Friday, plan next week, or see whether their days served their goals. Read-only. Requires the tempo-vault skill.
---

# Reviews in Tempo

> **Scope:** only the vault and perspective the user named — see **tempo-vault › Scope**. Never another
> vault, and never another perspective's files, unless the user asks.

Read **tempo-vault** first. Reviews are **read-only** for you: you read, sum up and suggest; the user
writes their reflection in Tempo (`tempo://open?page=friday:2026-W48`).

## The week

`weeks/YYYY-Www.org` (or `.md`) — e.g. week 48 of 2026 is `2026-W48`, Monday to Sunday (ISO weeks).

**Org mode**

```org
#+title: Week 48 · 2026
#+week: 2026-W48
#+target_friday: 2026-11-27
#+type: week

* Three Weekly Outcomes

** TODO Ship 2026.11.6
DEADLINE: <2026-11-27 Fri>
** DONE Two posts out
DEADLINE: <2026-11-27 Fri>

* Friday Reflection
SCHEDULED: <2026-11-27 Fri>
** 3 Things Going Well
1.
** 3 Things to Improve
1.
** What Mattered Most
```

**Markdown** — the same, with `## Three Weekly Outcomes`, `- [ ]` / `- [x]` lines, and the reflection's
parts as `### 3 Things Going Well` and so on. Headings are in the user's language.

## Helping with the Friday Reflection

1. Read the week's page, then its days (Monday to Friday) — the outcomes and the journal, not every line.
2. For each weekly outcome: done or not, and which days served it — a day's outcome ending `→ #2`
   serves the week's second one. Count the focus sessions spent on it if the user asks.
3. Offer **three things going well** and **three to improve**, each one line, in the user's words and
   language, drawn from what the pages say — quote the line you rely on.
4. **What mattered most**: one sentence, theirs to change.
5. Never judge a missed day or an empty page. Blank is a choice Tempo respects.

## Planning next week

Suggest three outcomes for next week that serve the month's (`→ #n` names which), written
"I have … — now I can …". The user sets them in Tempo (`tempo://open?page=week:2026-W49`).

## Months, quarters, years

- `months/YYYY-MM` — the month's three outcomes and its reflection.
- `quarters/YYYY-Qn` — the quarter's outcomes (in Triada's default the quarter *is* the "year"),
  its reflection with prompts, a Mind Sweep and a roles audit.
- `years/YYYY` — the year's outcomes and gratitude.

Walk the chain top-down when asked "am I on track": the period's outcomes, then the outcomes one level
down that serve each, then a few days. Read each period's own page before any of its days.
