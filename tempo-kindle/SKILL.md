---
name: tempo-kindle
description: Brings Kindle and Kindle Scribe reading and handwritten notes into a Tempo vault journal — highlights, typed notes, pen marks, and Scribe notebook pages, read directly over USB (recommended) or from a folder of exported files, only the items new since the last sync. Each item becomes an Org journal entry in days/YYYY-MM-DD.org on its own date, tagged #kindle, and every write is picked by the user from a dry-run list. Use when someone says "sync my Kindle", "import my Kindle highlights", "read my Scribe notes", "catch tasks from my Kindle", or "log my reading". Requires the tempo-vault skill.
---

# Kindle and Scribe in Tempo

Read **tempo-vault** first, then **tempo-day**. This skill reads what the person highlighted or
hand-wrote on a Kindle or Kindle Scribe, merges duplicates, shows a dry-run list of only what is
new, and writes only what they pick: journal entries in `days/YYYY-MM-DD.org`, each on the date of
the item itself.

## Where it goes in the vault
- **The journal only.** Every item becomes a journal entry at the end of the `* Journal` section of
  `days/YYYY-MM-DD.org`, on the item's own date. Never create Shelf notes or book pages.
- Always the vault's Org format, never Markdown.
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
  tell the person which entries have them. Notebooks with drawings only and no text are skipped.
- **Dated pages:** a notebook whose pages carry their own dates is split into one entry per page
  date.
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

## Step 2: dry-run list (always first)
Always show a **dry-run diff list** of every book or Scribe notebook that has new items, before
writing anything: its readable title, count of new unique items, date range, and the day files the
entries would go to, marking days that have no file yet (**new day file**).

Where the chat supports interactive multi-select checkboxes or stepped cards, present the list as a
multi-select checklist (newest first, up to a handful of items per step) so the person can tick what
to sync; otherwise show a numbered list.

The destination is always the journal on the item's own date, with tags `#kindle #book` or
`#kindle #notebook`. Never write before the person picks. Items they do not pick are marked
seen-skipped in the state file.

## Step 3: write the Journal
Write only what the person picked, as Org entries.
- **Books:** one entry per book per day, stamped with the time of that day's first highlight:
  ```org
  - [2026-04-17 Fri 17:02] <Book title> #kindle #book
    > <highlight text> (p. 12)
    > <highlight text> (loc. 345)
  ```
  Give the page, or the location when there is no page.
- **Notebooks:** one entry per notebook per page date, stamped with the page's (or file's) modified
  time:
  ```org
  - [2026-04-17 Fri 18:40] <Notebook title> #kindle #notebook
    <recognized text, line by line>
  ```
- **Stamp time:** imported items carry the clipping's "Added on" time (notebooks: the page or file
  modified time), never the time now. Keep the day-of-week abbreviation of the day file's date.
- Lines under an entry are indented two spaces; tags go inline at the end of the first line.
- **Missing day file:** create it only with Tempo's exact day template (title, `#+date`,
  `#+type: day`, the TODO line, then `* Three Outcomes`, `* Pulled from Inbox`, `* Journal`), with
  the entry in place of the example. Never create it when a `.YYYY-MM-DD.org.icloud` placeholder
  sits beside it — tell the person instead.
- A day file with no `* Journal` section: add that heading in its place in Tempo's section order.
- Read the file again right before appending, add the new lines at the end of `* Journal`, and
  change nothing else — never rewrite the whole file from an older copy, never reorder or reformat.

## Step 4: finish
After writing, update the state file: every new item shown counts as seen — written or
seen-skipped. Then re-run the dry-run and confirm that everything now shows as skipped. Clean up any
temporary copies pulled from the device. Say in a few lines what was written to which days, which
new day files were made, and which words are marked `[?]`.

## Never
- Never dump all highlights or notebook lines into the Journal without the person's pick.
- Never create Shelf notes or book pages for Kindle items.
- Never edit outcomes, the Inbox or lists; never rename, move or delete a vault file.
- Never keep the sync state inside the vault, and never write to `media/` over an existing file.
- Never change, move or delete anything on the Kindle, and never install software unasked.
- Never invent text from handwriting you cannot read, and never classify by highlight color.
- Never sign in to Amazon or send anything anywhere.
