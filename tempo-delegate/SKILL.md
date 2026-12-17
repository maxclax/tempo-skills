---
name: tempo-delegate
description: Work the lines a person hands to AI in Tempo — the Delegate to AI list, and lists like Buy and Sell — exactly as Tempo marks them, so every device shows who is on a line and when it is done. Includes researching the best price for something to buy (a monitor, a phone, a bike) and watching it over time, and writing a fair listing for something to sell. Never buys, orders, pays, signs in or enters card details. Use when the user says "work my delegated list", "find the best price for …", "what should I pay for …", "watch the price of …", or points at a Tempo list. Requires the tempo-vault skill.
---

# Delegated work in Tempo

> **Scope:** only the vault and perspective the user named — see **tempo-vault › Scope**. Never another
> vault, and never another perspective's files, unless the user asks.

Read **tempo-vault** first. A person hands work to AI in Tempo by putting a line on a list. You take a
line, mark it as yours, do it, write what you found **under the line**, and mark it done — Tempo shows
each step live on the Mac and the phone ("Done by AI").

## Where the lines are

| List | File (the name after `--` is what counts) | What a line asks |
|---|---|---|
| Delegate to AI | `lists/…--delegate-to-ai.org` (or `.md`), or a line marked delegated in `inbox.<ext>` | Whatever its words say |
| Buy | `lists/…--buy.<ext>` | Research it — see **Buying** below |
| Sell | `lists/…--sell.<ext>` | A listing and a price — see **Selling** below |
| Any list of the person's own | `lists/…--<name>.<ext>` | What the list's name and description say |
| A to-do in a note — a project's Tasks, a draft | the note's own file (`shelf/…`, `drafts/…`) | What its words and the notes under it say; marked as on a list (`TODO` → `DONE`, `working`, your name) |

Ask the person which list when they don't say. Work only lines that are open and not already taken.

## Marking a line — exactly this, nothing else

**Org mode.** A handed-off line is a heading with `DELEGATED` (on the Delegate to AI list) or `TODO`
(on Buy, Sell or another list). Its stamp `@@tempo:…@@` comes before its tags, which stand last.

```org
* DELEGATED Find a 27" 4K monitor under €400 :home:
```

Starting — the tag `working` at the very end, your name in the stamp:

```org
* DELEGATED Find a 27" 4K monitor under €400 @@tempo:ai: Claude Code@@ :home:working:
```

Finished — `DONE`, `working` gone, `delegated` joins the stamp (Delegate to AI list only), a `CLOSED`
line right under the heading:

```org
* DONE Find a 27" 4K monitor under €400 @@tempo:delegated · ai: Claude Code@@ :home:
CLOSED: [2026-11-27 Fri 14:03]
```

**Markdown.** A line is a checkbox with its stamp `<!-- … -->` at the end:

```markdown
- [ ] Find a 27" 4K monitor under €400 #home <!-- captured: 2026-11-27 · delegated -->
- [ ] Find a 27" 4K monitor under €400 #home <!-- captured: 2026-11-27 · delegated · working · ai: Claude Code -->
- [x] Find a 27" 4K monitor under €400 #home <!-- captured: 2026-11-27 · closed: 2026-11-27 14:03 · delegated · ai: Claude Code -->
```

On Buy, Sell and other lists the stamp has no `delegated`; otherwise the same.

Sign with the name the person knows you by — your product (Claude Code, Codex, Cursor, Grok), not a
model version. Use the real date and time.

## The rules — the person or another agent may be on the same file

- Read the file again **right before each change**; never write from a copy read earlier.
- Change **one line in place**; never write the whole file back.
- Take only a line not marked `working` and not signed by another name. After marking it, read it
  again: if another name stands on it, it is theirs — take your mark off and go to the next.
- A line that is gone or reads differently from what you read: leave it, read again.
- Work **one line at a time**, top to bottom, unless the person asks you to list them first.
- A line that needs the person (a choice, a login, a payment): stop, say what you need, leave it `working`.

## Notes and steps under a line

```org
* TODO Find a 27" 4K monitor under €400
  - a note — what the person wants, a link, a detail
    - [ ] a step of it
```

In Markdown a note is `  > a note`, a step `  - [ ] a step`. Read every note and step before you start:
they say what is wanted. Tick steps as you do them. **Never rewrite the person's note** — add your own
under the line, at the same indent.

**Steps in order or in any order.** The person chooses it in Tempo, and the line carries the mark:

```org
* DELEGATED Make the trailer
:PROPERTIES:
:ORDERED: t
:END:
    - [x] Cut
    - [ ] Colour
    - [ ] Sound
```

In Markdown it is the word `ordered` in the line's stamp: `<!-- captured: 2026-12-16 · delegated · ordered -->`.

- **With the mark**, the first open step is the next one. Never start or tick a later one before it is done.
  Stuck on it: stop there, say why, and leave the line `working`.
- On a note's heading, `:ORDERED: t` holds the same way for the to-dos right under that heading; in a Markdown note
  it is `<!-- ordered -->` at the heading's end.
- **Without the mark**, do the steps in whatever order suits; one you cannot do, leave open and say why.
- Never add or take off the mark, and keep the drawer and every other word of the stamp as they are.

## Buying — research the best price

For a line on Buy, or a delegated "find / buy …":

1. **Pin down what is wanted** from the line and its notes: model or requirements, budget, size,
   colour, condition (new, refurbished, used), the country to buy in. Missing and it matters: ask once.
2. **Look in the person's market** — their country and currency (from the notes, or ask). Check several
   kinds of seller: the big shops, the maker's own store, a price-comparison site, and good refurbished or
   used offers when the person accepts them.
3. **Compare the real cost**: price with shipping and any fees, delivery time, warranty and returns,
   the seller's standing, stock right now. Check the exact model number — a cheaper listing is often a
   different version.
4. **Write two or three best options** as notes under the line, best first, each one line:

   ```org
   * TODO Find a 27" 4K monitor under €400
     - Best: Dell S2721QS — €289 incl. delivery, Amazon.de, 3 days, 3-year warranty — https://… (checked 2026-11-27)
     - LG 27UP650 — €309, MediaMarkt, in store today — https://… (checked 2026-11-27)
     - Cheaper used: S2721QS €190 on Kleinanzeigen, seller rated 4.9 — https://… (checked 2026-11-27)
   ```

   Always the date you checked — prices move. Say plainly which one you'd pick and why.
5. **Watching a price** ("watch it", "tell me when it drops"): on each later run, check the same offers,
   add **one dated note** only when the price moved (`- 2026-12-02: Dell S2721QS now €259 (−€30), Amazon.de`),
   and keep the line open — it is done only when the person says so.
6. Then mark the line finished (or leave it open while watching).

**Never buy.** Never order, reserve, pay, add to a cart that checks out, sign in to a shop, enter a card,
an address or any personal detail, or contact a seller. Links and facts only — the person buys.

## Selling — a listing and a fair price

For a line on Sell: a short, honest listing in the person's language (what it is, its state, why it's
worth it), a fair price from comparable listings (say where you looked, with dates), the photos to take,
and the places to post it — all as notes under the line. Never post, sell or contact anyone.

## To check — the person looks it over

A line you finish waits in Tempo under **To check** until the person has looked at it and marked it
`checked` (a word in the stamp). **Never write `checked` yourself.** Leave a short note under the line
saying what you did and what they should check, so they can confirm it fast. If they tick the box
open again, the line is handed back to you: read their new notes and work it again.

## When you're done

Tell the person in a few lines what you did, which lines you finished, and which wait for them.
