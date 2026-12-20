---
name: tempo-kindle
description: Picks out what matters in Kindle and Kindle Scribe reading and handwritten notes — highlights, typed notes, pen marks, and Scribe notebook pages, read directly over USB (recommended) or from a folder of exported files, only the items new since the last sync. Recognises tasks, ideas and important things to record, and routes each one after the user confirms it in a dry-run list — tasks and ideas to the Inbox through tempo:// capture links, things to record to the journal on their own date, and drawn material pages as a picture. It does not copy notebook content over. Use when someone says "sync my Kindle", "import my Kindle highlights", "read my Scribe notes", "catch tasks from my Kindle", or "log my reading". Requires the tempo-vault skill.
---

# Kindle and Scribe in Tempo

Read **tempo-vault** first, then **tempo-day** and **tempo-capture**. This skill reads what the
person highlighted or hand-wrote on a Kindle or Kindle Scribe, merges duplicates, and recognises
what on each page matters: a **task**, an **idea**, or an **important thing to record**. It shows
these items in a dry-run list and, once the person confirms them, routes each one to the Inbox or
the journal, or keeps a drawn page as a picture. It never moves a notebook's content over as a
whole.

## Where it goes in the vault
- **Journal:** an important thing to record becomes a short journal entry at the end of the
  `* Journal` section of `days/YYYY-MM-DD.org`, on the item's own date. Book highlights keep one
  entry per book per day (Step 4).
- **Inbox:** a task or an idea goes to the Inbox through a `tempo://` capture link, never by
  editing `inbox.org`.
- **Picture:** a drawn page kept as material goes into `media/YYYY/` and is linked under a short
  journal entry.
- Never create Shelf notes or book pages. Only for a vault in Org: look at `"fileFormat"` in
  `.tempo/config.json` first. When it is not `org`, write nothing: say that this skill works with Org
  vaults only, and stop.
- The vault's headings are in the person's language: wherever this skill says `* Journal`, use the
  heading the day files have (`* Щоденник`, `* Diario`, `* Дневник`).
- The sync state stays **outside** the vault, in `~/.config/tempo-kindle/state.json`.

## Step 0: connect the Kindle (direct cable recommended)
Recommend connecting directly by USB cable — it is the fastest, cleanest way: nothing to drag or
sort by hand, no folder mix-ups, and everything needed for analysis is right on the device.

Say: "Plug your Kindle into this computer with its USB cable and unlock the screen. Direct cable is
the best way — no manual copying, and I can inspect everything straight from the device."

1. **Direct USB read (recommended):**
   - **Older Kindles (USB drive):** mounted directly (e.g. `/Volumes/Kindle` on macOS).
   - **Newer Kindles and Kindle Scribe (MTP on macOS):** macOS does not mount them in Finder, so
     check for a bundled MTP CLI already on the computer — for example OpenMTP's built-in
     `/Applications/OpenMTP.app/Contents/Resources/bin/mtp-cli -b` — or a Python USB library
     (`pyusb` + `libusb`) if already installed.
   - Drive `mtp-cli` by piping commands through stdin, e.g.
     `printf 'cd documents\nlsext\nquit\n' | mtp-cli -b`. Quote every name, including the local
     destination path: `get "My Clippings.txt" "<tmp>/My Clippings.txt"`.
   - In `lsext` / `lsext-r` listings the type field of some files (thumbnails, e.g. `380b`) is not
     numeric — treat it as text, never parse it as a number.
   - Pull only what is needed to a temp folder: `documents/My Clippings.txt` and, on a Scribe,
     `.notebooks/<id>/nbk` files plus `.notebooks/thumbnails/<id>.png` (pages after the first: ask
     for a PDF export or screenshots, since thumbnails show page 1 only).
2. **Fallback — copy or export into a folder:** if no MTP tool is installed yet, offer either to
   install OpenMTP (for direct reads from now on) or to copy `documents/My Clippings.txt` with
   OpenMTP / Amazon's USB File Manager, or export Scribe notebooks as PDF / page images into any
   folder, then ask: "Which folder did you put them in?"

Use what is already installed; never install software without a yes. Copy files only; never change,
move or delete anything on the Kindle (including Quick Notes — if the person wants to clear old Quick
Notes pages, they do that on the Scribe itself so Whispersync stays intact).

## What the sources hold
- **`documents/My Clippings.txt`:** entries split by `==========`. Line 1 is book title and author;
  line 2 is `- Your Highlight|Note|Underline|Circle|Bookmark … | Added on <Date Time>`; then the
  text. Accept both US (`Friday, April 17, 2026 5:02:00 PM`) and EU (`17 April 2026 17:02:00`) date
  formats. Keep highlights, notes, underlines and circles; skip bookmarks, and skip books that have
  only bookmarks. Ignore color.
- **Kindle Scribe `.notebooks/<id>/nbk`:** standalone notebooks (UUID), `QUICKNOTES!!notebook`, and
  in-book notebooks (`!!EBOK!!notebook`, `!!PDOC!!notebook`). Each `nbk` file stores Amazon's own
  handwriting recognition (`nmdl.hwr`) as UTF-8 text blocks (marked by bytes `01 91 8e`) readable
  with a tiny standard-library Python scan and zero extra dependencies — enough to catch handwritten
  notes and tasks directly over cable. Strip trailing binary leftovers, merge repeated drafts (see
  Duplicates), and treat noisy drawing blocks as unreadable. Because on-device recognition can have
  minor typos, treat extracted text as a draft and confirm wording with the person.
- **In-book notebooks** (annotations stored inside a book or PDF) keep no recognized text on the
  device. Fall back to what reached `My Clippings.txt` from that book, or ask for a PDF export of
  the notebook from the Scribe.
- **Titles:** `.notebooks/thumbnails/<id>.png` holds a clean color PNG of page 1 for standalone
  notebooks and Quick Notes — read the handwritten title from it (if none is written, ask the person
  to name it). If the stored name is a file name or a UUID, infer a readable title from the content;
  do the same for books whose title is a file name.
- **Pages and drawings:** hand-drawn checkboxes (`☐`, `☑`, `✗`) and diagram labels usually do not
  survive into recognized text: read diagram labels and checkbox state from the thumbnail images,
  and for multi-page checklists, charts or drawings ask for that notebook exported as PDF, page
  images or screenshots. Never guess illegible handwriting; mark unreadable words with `[?]` and
  tell the person which items have them. A page with drawings only and no text is offered as a
  picture when the person wants it as material, otherwise skipped.
- **Dated pages:** items on a page that carries its own date get that page's date.
- **Highlights PDFs:** blocks like `Page NN | Highlight` with text; `Page NN | Note` is handwriting.

## Duplicates
- Kindle re-saves a highlight each time it is resized, so one highlight can appear many times.
  Merge overlapping versions and keep the last or longest one.
- Neighbouring distinct highlights can share a location number: compare text overlap, not just the
  location, and keep distinct highlights apart.
- Merge repeated drafts of the same handwritten note the same way.
- Count and report unique text blocks, not raw clippings.

## Step 1: only new items (and cutoff date)
- Keep the state file at `~/.config/tempo-kindle/state.json`: the start date, excluded notebooks,
  any fallback folder, and what has been seen.
- One key per clipping: book, type, location, "Added on" time, and a hash of the text. One key per
  notebook, PDF or image: its id or name, modified time (from `lsext-r`), content hash, and page
  count. For a changed notebook or PDF, only blocks or pages not seen before count as new.
- **Already imported notebooks:** ask whether any notebooks were already brought into the journal by
  other means, or list the notebooks and let the person point them out. Record them as excluded in
  the state file and leave them out of every run.
- **First run — ask for a start date first:** a Kindle can hold years of old highlights and
  notebooks, so ask for a start date before showing any diff list (give only a one-line total count
  and date span). Offer quick choices: all of it (no start date), today, start of this month, last 6
  months, or a custom date. With no start date (`start_date` `none`), pull all notebooks and all
  clippings. Otherwise filter `My Clippings.txt` by `Added on` date and `.notebooks/` by modified
  time, mark everything before that start date as already seen, and show the diff list only for
  items on or after that date. Note that an older notebook opened or re-synced later may still
  appear once; skipping it marks it seen permanently.
- **Every later run:** inspect only items new or changed since the last sync.

## Step 2: recognise and classify
Work through every new page and highlight, and pick out only the items that matter:
- **task** — something to do;
- **idea** — a thought to develop or keep for later;
- **note** — an important thing to record.

Give each item one short line in its own words — never the full text of the page. Also give it a
topic tag (see Topic tags). A handwritten checkbox or a line starting with a verb is often a task,
but confirm the kind from the meaning.

Destinations:
- **task** → the Inbox (or today's agenda, if the person wants it there);
- **idea** → the Inbox;
- **note** → the journal on its own date.

A page that is mostly a nicely drawn note or diagram the person wants as **material** is kept as a
**picture**, not transcribed. Pages with nothing actionable or important are skipped and not copied.

**Book highlights:** keep them as in Step 4, one entry per book per day with the highlight text. A
highlight that is really a task or an idea may be routed like a handwritten one instead.

## Step 3: dry-run list (always first)
Always show a **dry-run list** before writing anything, grouped by book or notebook (readable title,
date). One line per item:
```
<n>. <kind: task | idea | note | picture> · <topic tag> · <destination: Inbox | journal YYYY-MM-DD | picture → journal YYYY-MM-DD> · <one-line text, or "picture">
```
Mark journal days that have no file yet (**new day file**). List skipped pages only as a count.

Where the chat supports interactive multi-select checkboxes or stepped cards, present the list as a
multi-select checklist (newest first, up to a handful of items per step) so the person can tick what
to keep; otherwise show a numbered list.

The person confirms or changes each item's kind, topic tag, destination and wording before anything
is written. Never write before they answer. Items and pages they do not pick are marked
seen-skipped in the state file.

## Step 4: write what was confirmed

### Journal
- **Notes:** one short entry per recorded item, stamped with the item's own time:
  ```org
  - [2026-04-17 Fri 18:40] <Notebook title>: <one-line text> #kindle #notebook <topic tag>
  ```
- **Books:** one entry per book per day, stamped with the time of that day's first highlight:
  ```org
  - [2026-04-17 Fri 17:02] <Book title> #kindle #book <topic tag>
    > <highlight text> (p. 12)
    > <highlight text> (loc. 345)
  ```
  Give the page, or the location when there is no page.
- **Pictures:** a short entry with the picture link on its own line under it, indented two spaces:
  ```org
  - [2026-04-17 Fri 18:40] <Notebook title>: <short description of the page> #kindle #notebook <topic tag>
    [[file:../media/2026/2026-04-17-1840.png]]
  ```
  Export the page image or thumbnail as PNG to `media/YYYY/YYYY-MM-DD-HHMM.png` (the entry's own
  date and stamp time; the year of the entry's day), a new file only: if the name is taken, add
  `-2`, `-3`. Make the year's folder when there is none. Never overwrite, rename or delete
  anything in `media/`. If the picture's bytes cannot be written, add the entry without it and
  tell the person to drop the picture onto the entry in Tempo — never a placeholder file.
- **Stamp time:** imported items carry the clipping's "Added on" time (notebooks: the page or file
  modified time), never the time now. Keep the day-of-week abbreviation of the day file's date.
- Lines under an entry are indented two spaces; tags go inline at the end of the first line.
- **Missing day file:** create it only with Tempo's exact day template (title, `#+date`,
  `#+type: day`, the TODO line, then `* Three Outcomes`, `* Pulled from Inbox`, `* Journal`,
  worded as in the vault's other day files), with the entry in place of the example. Never create it when a `.YYYY-MM-DD.org.icloud` placeholder
  sits beside it — tell the person instead.
- A day file with no `* Journal` section: add that heading in its place in Tempo's section order.
- Read the file again right before appending, add the new lines at the end of `* Journal`, and
  change nothing else — never rewrite the whole file from an older copy, never reorder or reformat.

## Topic tags
- Besides `#kindle #book` or `#kindle #notebook`, each item gets one broad topic tag for its
  area (two only when it clearly belongs to two). On a journal entry it is appended at the end of
  the first line; on an Inbox item it goes into the captured words.
- Keep the set small — a handful of broad areas, not one tag per book or notebook. Decide from the
  entry's content, not only its title.
- Reuse tags and area names already in the vault before inventing: look at the tags used in the
  journal and at the perspective names. Add a new tag only for a genuinely new topic.
- Remember the chosen topic tags in the state file, so later syncs reuse the same set.
- Propose the topic tag for each item in the dry-run list, so the person can change it before
  anything is written.

## Inbox and to-dos
For each confirmed task or idea, give one capture link per item for the person to click (see
**tempo-capture**):
- Inbox: `[Add to Inbox](tempo://capture?text=<words>)`
- Today's agenda, for a task the person wants there: `[Add to today](tempo://capture?text=<words>&pull=1)`

Words are URL-encoded (space `%20`, `#` `%23`, `&` `%26`). Add the topic tag to the words, e.g.
`call%20the%20bank%20%23health`. Open a link yourself only when the person asked you to. Never edit
`inbox.org` by hand.

## Step 5: finish
After writing, update the state file: every new item and page shown counts as seen — written or
seen-skipped. Then re-run the dry-run and confirm that everything now shows as skipped. Clean up any
temporary copies pulled from the device. Say in a few lines what was written to which days, which
links were given, which pictures were added, and which words are marked `[?]`.

## Never
- Never copy a handwritten notebook or page into the journal as a whole; record only the confirmed
  items, each as one short line, or the page as a picture.
- Never write anything that was not confirmed in the dry-run list.
- Never create Shelf notes or book pages for Kindle items.
- Never edit outcomes, the Inbox or lists; never rename, move or delete a vault file.
- Never keep the sync state inside the vault, and never write to `media/` over an existing file.
- Never change, move or delete anything on the Kindle, and never install software unasked.
- Never invent text from handwriting you cannot read, and never classify by highlight color.
- Never sign in to Amazon or send anything anywhere.
