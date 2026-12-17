---
name: tempo-kindle
description: Brings Kindle and Kindle Scribe reading and handwritten notes into a Tempo vault — highlights, typed notes, pen marks, and Scribe notebook tasks, read directly over USB (recommended) or from a folder of exported files, only the items new since the last sync. Keeps one Shelf note per book or notebook (Tasks and Notes), logs what matters in the Journal by date, and stays interactive. Use when someone says "sync my Kindle", "import my Kindle highlights", "read my Scribe notes", "catch tasks from my Kindle", or "log my reading". Requires the tempo-vault skill.
---

# Kindle and Scribe in Tempo

Read **tempo-vault** first, then **tempo-shelf** and **tempo-day**. This skill reads what the person
highlighted or hand-wrote on a Kindle or Kindle Scribe, shows only what is new, catches tasks from
handwritten meeting or reading notes, and writes only what they pick: one Shelf note per book or
notebook, and dated Journal entries for what matters.

## Where it lives in the vault
- Ask once which vault or perspective's Shelf folder holds book and reading notes (often under
  `shelf/3-Resources/`), and remember it in the external state file. Keep one Shelf note per book or
  Scribe notebook; search that Shelf folder for the title before assuming a new file.
- Journal entries in `days/YYYY-MM-DD.<ext>`, by the item's own date.
- The sync state stays **outside** the vault (see Step 1).

## Step 0: connect the Kindle (direct cable recommended)
Recommend connecting directly by USB cable — it is the fastest, cleanest way: nothing to drag or
sort by hand, no folder mix-ups, and everything needed for analysis is right on the device.

Say: "Plug your Kindle into this computer with its USB cable and unlock the screen. Direct cable is
the best way — no manual copying, and I can inspect everything straight from the device."

1. **Direct USB read (recommended):**
   - **Older Kindles (USB drive):** mounted directly (e.g. `/Volumes/Kindle` on macOS).
   - **Newer Kindles and Kindle Scribe (MTP on macOS):** macOS does not mount them in Finder, so
     check for a bundled MTP CLI already on the computer — for example OpenMTP's built-in
     `/Applications/OpenMTP.app/Contents/Resources/bin/mtp-cli -b` (read-only `lsext-r`, `cd`,
     `cd /`, and `get`, quoting names with spaces like `get "My Clippings.txt" <dst>`) — or a Python
     USB library (`pyusb` + `libusb`) if already installed.
   - Pull only what is needed to a temp folder: `documents/My Clippings.txt` and, on a Scribe,
     changed `.notebooks/<id>/nbk` files plus `.notebooks/thumbnails/<id>.png`.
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
  formats. Keep highlights, notes, underlines and circles; skip bare bookmarks; ignore color.
- **Kindle Scribe `.notebooks/<id>/nbk`:** standalone notebooks (UUID), `QUICKNOTES!!notebook`, and
  in-book notebooks (`!!EBOK!!notebook`, `!!PDOC!!notebook`). Each `nbk` file stores Amazon's own
  handwriting recognition (`nmdl.hwr`) as UTF-8 text blocks (marked by bytes `01 91 8e`) readable
  with a tiny standard-library Python scan and zero extra dependencies — enough to catch handwritten
  notes and tasks directly over cable. Strip trailing binary leftovers, deduplicate repeated blocks,
  and treat noisy drawing blocks as unreadable. Because on-device recognition can have minor typos,
  treat extracted text as a draft and confirm wording with the person.
- **Notebook titles, thumbnails, and checkboxes:** `.notebooks/thumbnails/<id>.png` holds a clean
  color PNG of page 1 for standalone notebooks and Quick Notes — inspect it to read the handwritten
  title (if none is written, ask the person to name it) and visually verify page 1. Hand-drawn
  checkboxes (`☐`, `☑`, `✗`) usually do not survive into recognized text: use the page-1 thumbnail
  to see checkbox state on page 1, and for multi-page checklists or drawings ask for that notebook
  exported as PDF or page images. Never guess illegible handwriting; mark doubtful words and ask.
- **Highlights PDFs:** blocks like `Page NN | Highlight` with text; `Page NN | Note` is handwriting.

## Step 1: only new items (and cutoff date)
- Keep a small state file outside the vault: in a cache folder in the person's home folder (or their
  sync folder). Remember the target Shelf folder/perspective and any fallback folder in it.
- One key per clipping: book, type, location, "Added on" time, and a hash of the text. One key per
  notebook, PDF or image: its id or name, modified time (from `lsext-r`), content hash, and page
  count. For a changed notebook or PDF, only blocks or pages not seen before count as new.
- **First run — ask for a start date first:** a Kindle can hold years of old highlights and
  notebooks, so **always** ask for a start date before showing any diff list (give only a one-line
  total count and date span, e.g. "Found 131 clippings from Apr–Dec 2026 and 26 notebooks — from
  which date should we start syncing?"). Offer quick choices (today, start of this month, last 6
  months, or a custom date). Filter `My Clippings.txt` by `Added on` date and `.notebooks/` by
  modified time, mark everything before that start date as already seen, and show the diff list
  only for items on or after that date. Note that an older notebook opened or re-synced later may
  still appear once; skipping it marks it seen permanently.
- **Every later run:** inspect only items new or changed since the last sync.

## Step 2: review together (interactive diff checklist)
First show a **diff list** of every book or Scribe notebook that has new items — normally each one
maps to its own Shelf file — showing its title, count of new items, date range, and whether its
Shelf file already exists (**update**) or is **new (create?)**.

Where the chat supports interactive multi-select checkboxes or stepped cards, present the diff list
as a multi-select checklist (newest first, up to 6 items per step, with a Next step and an option to
mark older items as seen) so the person can tick what to create or update; otherwise show a numbered
list.

For each chosen book or notebook, list its new items with their dates and suggest a kind:
- **todo** — a task or action item (especially from handwritten meeting or Scribe notes);
- **quote** — a line worth keeping;
- **idea** — a thought to develop;
- **research** — a question or reference to look up;
- **note** — everything else.

Then ask, per chosen book or notebook:
1. Which items go into its Shelf file (Tasks or Notes)?
2. Which go into the Journal, on which date?
3. Is there a standalone urgent to-do for the Inbox?

Never write before they answer. Never offer every highlight as a Journal log.

## Step 3: the Shelf note
- **No note for this book or notebook yet:** ask before making one, using the confirmed Shelf folder
  and perspective. Follow **tempo-shelf**: a Denote name and head, in the vault's format. If the
  person keeps their own book note layout, follow it.
- **Org:**
  ```org
  * Tasks
  ** TODO <action>
  ** TODO <idea>   :idea:
  ** TODO <question>   :research:
  * Notes
  ** <highlight or quote>   :quote:
  ** <reading or meeting note>
  ```
- **Markdown:**
  ```markdown
  ## Tasks
  - [ ] <action>
  - [ ] <idea> #idea
  - [ ] <question> #research
  ## Notes
  - <highlight or quote> #quote
  - <reading or meeting note>
  ```
- **Later syncs:** append only the new, chosen items at the end of the matching section. Read the
  file again right before writing, change nothing else, never reorder or rewrite.

## Step 4: the Journal
Log only what the person picked, on the item's own date (today if it has none), at the end of that
day's Journal section, as **tempo-day** says. Search earlier days for how they log reading and use
the same lines and tags.
- Org: `- [YYYY-MM-DD Ddd HH:MM] <words> #tag`, with the quote or note indented two spaces under it.
- Markdown: `- HH:MM — <words> #tag`, lines under it indented two spaces.
- The stamp's time is the real time now; the item's own date picks the day file.
- No file for that day: don't make one. Ask the person to open that day in Tempo
  (`tempo://open?page=day:YYYY-MM-DD`), then add the entry.

## Inbox, only when asked
Only for a standalone urgent item the person wants in the Inbox, one link per item:
`[Add to Inbox](tempo://capture?text=<words>)`, words URL-encoded (space `%20`, `#` `%23`,
`&` `%26`). Book and notebook to-dos go to the Shelf note, not the Inbox.

## Step 5: finish
When the review is done, update the state file: every new item shown counts as seen, chosen or
skipped. Clean up any temporary copies pulled from the device. Say in a few lines what was written
where, and which links were given.

## Never
- Never dump all highlights or notebook lines into the Shelf, the Journal or the Inbox without the
  person's pick.
- Never edit outcomes, the Inbox or lists; never rename, move or delete a vault file, and never
  create a Shelf note before the person says yes.
- Never keep the sync state inside the vault, and never write to `media/` over an existing file.
- Never change, move or delete anything on the Kindle, and never install software unasked.
- Never invent text from handwriting you cannot read, and never classify by highlight color.
- Never sign in to Amazon or send anything anywhere.
