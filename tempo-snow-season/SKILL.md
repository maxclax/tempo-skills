---
name: tempo-snow-season
description: Plans ski and snowboard days in a Tempo vault around the person's lift pass, and watches the season from opening to closing by open piste km per resort (open lifts when piste km is unknown). Use when someone says "where can I ski today", "which resort has sun tomorrow", "plan a ski day", "track my resorts", "log a ski day", "which resorts opened", or "which ski pass should I buy". Requires the tempo-vault skill.
---

# Ski days by pass

Read **tempo-vault** first. This skill picks ski or snowboard days by weather, open piste km and distance.
It always starts from the lift pass the person holds and keeps a pass checklist in the vault.

## Where it lives in the vault
- A Shelf note tagged `ski` (a project or an area), e.g. `shelf/1-Projects/` or `shelf/2-Areas/`.
- One checklist note per pass and season (e.g. "Pass A 2026-27 — visit all"), grouped by region.
- Vault-relative paths only, unless the person gave a path to an existing Org file outside the vault.

## What to check, step by step

Always write the date checked next to every status, opening date and price.

### Step 0: find the project file
When the skill starts, first ask about the ski project file. Don't push any app on the person.
1. Ask: "Do you already have a file for your ski season? Where is it: in Tempo, in Emacs/Org,
   or somewhere else?" If they have one, use it (a vault-relative path, or the path they give).
2. If they have none, offer to create one. Mention once, briefly, that Tempo is the recommended
   place because the same plain-text file is then on their phone, on the road and on their
   computer. Don't ask them to download Tempo or switch from Emacs. Their choice stands.
3. Create the project note only after they say yes. Make it plain text (Org or Markdown,
   matching what they use). In a Tempo vault, follow tempo-vault for the place in the Shelf
   (`shelf/1-Projects/` or `shelf/2-Areas/`), file name, header, tags and headings.
   Outside Tempo, use the same plain-text structure at the path they choose.
4. Write the file's location into the note itself so the next run finds it, then go on to Step 1.

### Step 1: ask which pass covers them
Always ask first, before any research:
- "Which ski pass or card do you have this season?" (a regional pass, a resort season ticket, a
  multi-resort card, or none).
- Also ask their starting town or region, if not already in the vault.
- Write the answer into the ski note, with the date it was given. Next time, read it from there
  and only confirm it is still valid.

### Step 2a: they have a pass, follow its rules
1. Find the pass's official site. Read and note, with the date checked:
   - which resorts and regions it covers (the official list, not a blog),
   - validity dates, blackout days, partner resorts, and anything excluded (e.g. glaciers, night skiing),
   - whether a day ticket is needed anyway somewhere.
2. Use only resorts the pass covers, unless the person asks for others. In answers, mark each
   resort as covered ✅ or not covered ❌, and list covered resorts first. These marks are
   for chat answers only; the note keeps no pass marks.
3. Leave out lift ticket prices for covered resorts. The person already paid.
4. For "where today/tomorrow":
   - Check opening status on the resort's own site and a snow report site. For Austria,
     Switzerland, Germany and South Tyrol use bergfex (bergfex.com): its snow report pages give
     lifts and slopes open, and its weather pages give sunshine hours per resort. Elsewhere use
     a public snow report site that covers the region (for example OnTheSnow or skiresort.info)
     and the resort's own site.
   - For Austria and Switzerland also use Outdooractive (outdooractive.com) and alpenvereinaktiv
     (alpenvereinaktiv.com, the Alpine clubs' platform) for resort and piste info, snow conditions,
     the winter map with pistes and lifts, and ski tours or winter hikes nearby. Give a map link
     at the resort with the winter layer on, e.g.
     `https://www.outdooractive.com/en/map/#bm=oac%3Awinter&zc=ZOOM,LON,LAT` and
     `https://www.alpenvereinaktiv.com/de/karte/#bm=oac%3Awinter&zc=ZOOM,LON,LAT`
     (longitude before latitude; alpenvereinaktiv only has the `/de/karte/` path).
   - Give lifts as "X of Y open" and open piste km "A of B km" with the piste percentage.
     Lift counts alone mislead: all lifts can run while only a small share of the piste km is open.
     If the open piste km is not listed, say "pistes no data". Note that counts are current and
     may change tomorrow.
   - Check the weather at slope altitude, not in the valley. Give sunshine hours, the sunny time
     window, low cloud, precipitation in mm (not chance %), and the temperature range.
   - Use hourly cloud by time of day from a weather model to find the sunny window.
     Prefer cloud at slope altitude over cloud in the valley.
   - When two sources disagree on sunshine hours, show both values.
   - On holidays and weekends, note that there will be more crowds.
   - Give the driving distance and time from their starting point.
   - Rank by weather and convenience only: sun, open terrain, snow, drive. Include resorts they
     have already visited.
   - Give the top 3 with a short reason each, then a short list of the others, sorted by distance.
   - Every resort line in the answer:
     - an Apple Maps link to the main valley station (or the person's preferred map app). Take coordinates only from OpenStreetMap or Wikidata,
       never estimated; reuse coordinates already stored in the checklist.
     - a bergfex link (or another snow report site outside bergfex's area), only if that URL was actually seen. Never build one by guessing.
     - the pass mark ✅ or ❌.
     - `lifts X/Y · pistes A/B km (P%)`, the percentage being piste km; when the piste km is
       unknown: `lifts X/Y (P%) · pistes no data`.
5. Cost of a day, if asked: count fuel or charging, paid parking and food. Leave out what the
   pass covers and any road toll or vignette the person already owns. Never quote lift prices
   for covered resorts.

### Step 2b: no pass, research what to buy
1. Ask which territory they want to ski: a region, a country, or "within N hours' drive". Also ask
   how many days they expect this season and whether they ski weekdays or weekends.
2. Search the web for passes valid there: regional multi-resort passes, resort season tickets,
   points cards, and day-ticket bundles. Use official sites only for prices and coverage.
3. Compare them in a table: price, resorts covered, km of slopes, validity dates, and the break-even
   number of days against day tickets.
4. Recommend the pass that is cheaper per expected day and covers the most of their territory.
   Mark every price as "check before buying" and give the date checked.
5. Once they choose a pass, write it to the ski note and continue with Step 2a.

### US and Canada: Epic and Ikon
If their territory is the US or Canada, or they plan a ski trip there, explain the two big
multi-resort passes before anything else:
- Epic Pass (Vail Resorts) is unlimited at the resorts Vail Resorts owns and has limited days at
  partner resorts. A smaller day version exists for short trips.
- Ikon Pass (Alterra Mountain Company) covers more destinations, mostly partners, with a fixed
  number of days per destination and blackout dates on the cheaper tier. A smaller session
  version exists for short trips.
- In North America one of the two is usually the default choice: day tickets at big resorts are
  expensive, so a pass often pays off within a few days.
- Both sell in advance (roughly spring to autumn) and stop selling early in the season. Late
  buyers are left with day tickets.
- How to choose: pick the resorts first, then the pass that covers them. The map at
  `https://www.epicorikon.com/map` shows which pass covers which resort.
- Both also list some resorts in Europe, Japan and elsewhere, with limited days. Outside North
  America compare them with the local regional pass, which usually covers more for less.
- Check current coverage, day limits, blackout dates and prices on `https://www.epicpass.com`
  and `https://www.ikonpass.com`; mark them check before buying with the date checked.

### Season watch: from opening to closing
Once the pass is known, offer once to set up a recurring check, once a day on weekday mornings,
with whatever scheduler the agent has. Set it up only after the person says yes, and tell them in
one line that it runs and how to stop it. From then on the watch works on its own and updates the
note itself. Never ask the person to update the list or check a resort.
0. Keep runs cheap. Two kinds of run:
   - Light run (daily): check only resorts that are not open yet, have an opening or closing date
     in the next 7 days, or were closed for weather last run. Skip resorts that are steadily open.
   - Full run (once a week, on the last weekday before the weekend, or when the person asks):
     refresh lift and piste km counts for every resort.
   - One source per resort, one page each; don't cross-check several sources unless a value looks
     wrong. Edit the note in one batch, and write the comparison state in one short memory note.
   - No weather in the watch; weather is only for a ski-day question.
1. Each run, compare with the last saved run.
2. Tell the person only on a useful change: a resort opened, an opening or closing date was
   announced or moved, or a resort closed. Stay quiet otherwise. Tell the person through the
   agent's normal message or chat, not through a Tempo Inbox or capture link.
   Every resort in the message gets its own short block:
   - name, pass mark ✅ or ❌ (covered first), distance in km;
   - what changed: "opened", "start moved from A to B", "closed";
   - `lifts X/Y · pistes A/B km (P%)`, the percentage being piste km; when the piste km is
     unknown: `lifts X/Y (P%) · pistes no data`;
   - clickable links on one line: an Apple Maps link to the main valley station
     (`https://maps.apple.com/?ll=LAT,LON&q=NAME`, coordinates from OpenStreetMap or Wikidata only)
     and the resort's bergfex page (`https://www.bergfex.com/<slug>/`, only a URL actually seen).
   Example:
   - **Resort A**, ✅, 95 km: start moved from 05.12 to 19.12; lifts 0/3 · pistes 0/12 km (0%).
     [Apple Maps](https://maps.apple.com/?ll=LAT,LON&q=Resort%20A) · [bergfex](https://www.bergfex.com/resort-a/)
   Short lines, one fact per line, readable on a phone. Say which checklist counts were updated
   quietly in one line at the end.
3. Even when quiet, update the checklist for the resorts that run checked: change the lift and
   piste km counts in the resort's heading and on its line in place. Add a new dated status line
   only when the status changed (opened, closed, date moved), not for count changes alone (see
   "Changing lines" below). Never change or remove older status lines.
4. Sources:
   - The resort's official site first, for resorts whose snow report page is unreliable.
     Otherwise bergfex.
   - Live lift-status feeds such as Intermaps.
   - For opening dates in Austria and Switzerland, also Outdooractive and alpenvereinaktiv.
   - Record the source and time of each status.
5. Before the season: track each covered resort's announced opening date. When a date moves,
   write "start moved A -> B" with the source in a new status line.
6. During the season: track open lifts "X of Y" and open piste km "A of B km" with the piste
   percentage, snow depth (top and valley) and fresh snow. Count lifts and piste km per individual
   resort, never summed over a lift system or a region. When a source only gives combined figures
   for several resorts, the per-resort piste km is "no data".
7. Weather for the next days: sunshine hours, sunny time window, low cloud at slope altitude,
   precipitation in mm, temperature range. Highlight the best day and the best resort.
8. End of season: track announced closing dates and partial closures. Record closing dates in the
   checklist, mark closed resorts, and stop the watch after the last covered resort closes.
9. In answers, always sort by driving distance from the person's starting point, nearest first,
   and give the distance on each line. Use the resort-line format from Step 2a.

### Daily nudge: why not on the snow? (offered once, runs daily after a yes)
Offer it once: when the pass and the checklist are set, or when the first covered resort opens. Set
it up only on a yes, as one short daily message around 08:00 local time, on top of the season watch.
It runs daily while at least one covered resort is open. It stays quiet if today is already logged
as a ski day, or if no covered resort is open. Tempo keeps no streaks and no guilt: a missed day
stays blank, so the message is friendly, never a scolding.
1. Check the person's note: when was the last visit logged?
2. Ask briefly and friendly whether today is a snow day, with the days since the last visit
   (or "no visit yet this season"). One question, no nagging, no guilt, no counting of missed days.
3. Offer to check the weather for a better day: "Shall I find the best day and resort this week?"
4. If they say yes, run the weather check from step 7 of the season watch for the next 3 to 5 days
   and give the best day, the best resort with its resort line, and one backup.
5. Stop it after the last covered resort closes. Stop or move it whenever the person asks.

## How to write it down
Write the checklist in the language the person prefers for notes
(default: the language the note already uses). Make exact, minimal edits. Never rename, move or
rewrite a file; never write the whole file back from an older copy (tempo-vault).

### Follow the note's own format
- Before writing, read the note and copy the format it already uses: heading style, line style,
  date style, emoji. If the note already uses short dates like `19.12`, keep writing `19.12`.
- The formats below are the usual ones for a new ski checklist. An existing note's own format wins.
- Emoji: ✅ and ❌ are pass marks for chat answers. In the note, do not add emoji the note does not
  already use.

### Changing lines
- These may change **in place**, one line at a time: the lift and piste km counts in a heading and on a resort's
  line, a `start` date in a heading or on a resort's line, a heading's summary, `not visited:` list and `[n/m]` progress,
  the `Visited so far` line, the `- planned start:` / `- season started:` line, and the
  `SCHEDULED:` line (25% rule below).
- Everything else is added, never rewritten: status lines, visit log lines, the person's own notes.
- Order: a new resort or region goes in at its distance place when first added. Never reorder
  existing headings or lines afterwards; sort by distance in answers instead.
- Read the file again right before each change and change only the line it is about.
- "Rewrite" means writing the whole file again, or reordering or reformatting what is there.
  Changing a value on a resort's own line is not a rewrite. The season watch does that, and adds
  a new status line for what it found.

### Top of the note
- A top line lists every visit: `- Visited so far: Resort A (YYYY-MM-DD), Resort B (YYYY-MM-DD)`

### Open percentage (piste km)
- Lift percentage misleads: all lifts can run while only a small share of the piste km is open.
  The percentage shown for a resort is therefore the share of piste km open.
- Open resort: `lifts X/Y · pistes A/B km (P%)`, e.g. `lifts 7/13 · pistes 19/40 km (48%)`.
- Piste km unknown: `lifts X/Y (P%) · pistes no data`; the percentage then falls back to lifts.
- Before the season, unchanged: `lifts 0/Y · start DD.MM`.

### Headings
- When first added, place resort and region headings by driving distance from the starting point,
  nearest first (see "Changing lines": no reordering later).
- Single resort, open:
  - Org: `** TODO Resort A · 60 km · lifts 6/10 · pistes 18/30 km (60%)`
  - Markdown: `## [ ] Resort A · 60 km · lifts 6/10 · pistes 18/30 km (60%)`
  - Piste km unknown, Org: `** TODO Resort A · 60 km · lifts 6/10 (60%) · pistes no data`
- Single resort, before the season (no percentage):
  - Org: `** TODO Resort C · 45 km · lifts 0/12 · start 19.12`
  - Markdown: `## [ ] Resort C · 45 km · lifts 0/12 · start 19.12`
- Region with several resorts: the heading shows how many resorts are running now
  (`open now X/Y`), the best resort with its lifts and piste km (best by piste %, or by lift %
  when its piste km is unknown), the resorts not visited yet, and the visit progress
  `[visited/total]`:
  - Org: `** TODO Region D · 130 km · open now 3/4 · best Resort E lifts 5/5 · pistes 20/22 km (91%) · not visited: Resort E, Resort G, Resort H [1/4]`
  - Markdown: `## [ ] Region D · 130 km · open now 3/4 · best Resort E lifts 5/5 · pistes 20/22 km (91%) · not visited: Resort E, Resort G, Resort H (1/4)`
  - `open now` is not a visit count. Name the missing resorts so nobody has to guess which one is
    left; write `not visited: —` once all are visited.

### Lifts and piste km per resort
- Count lifts and piste km per individual resort, never summed over a lift system or a region.
- In a region, each resort sub-item carries its own `lifts X/Y · pistes A/B km (P%)`
  (or `lifts X/Y (P%) · pistes no data`).
- Example of a region with its resorts (Org):
  ```org
  ** TODO Region D · 130 km · open now 3/4 · best Resort E lifts 5/5 · pistes 20/22 km (91%) · not visited: Resort E, Resort G, Resort H [1/4]
  SCHEDULED: <YYYY-MM-DD Day>
  - Resorts [1/4] — visits are tracked per resort
    - [ ] Resort E · 125 km · lifts 5/5 · pistes 20/22 km (91%) · visits: 0
      - log:
    - [X] Resort F · 130 km · lifts 9/12 · pistes 24/40 km (60%) · visits: 1
      - log: [2026-12-06 Sun] visited
    - [ ] Resort G · 140 km · lifts 0/6 · start 18.12 · visits: 0
      - log:
    - [ ] Resort H · 150 km · lifts 3/4 · pistes 8/10 km (80%) · visits: 0
      - log:
  ```

### Agenda date (25% rule)
- A single resort gets an active scheduled date only when at least 25% of its piste km is open.
  Only when its piste km is unknown, use at least 25% of its lifts.
- A region gets one when at least one of its resorts meets that rule.
- Add the date when the resort crosses 25%. Remove it when it drops below.
- Below 25%, keep the season start as plain inactive text, so it does not show in the agenda.
- Org: active is `SCHEDULED: <YYYY-MM-DD Day>` on the line under the heading. Inactive is
  `- planned start: [YYYY-MM-DD Day]` (after the start: `- season started: [YYYY-MM-DD Day]`).
- Markdown: use the due or scheduled date in the vault's format (see tempo-vault). If there is
  none, write the start as plain text and do not invent a syntax.

### Resort lines and status
- Under a single-resort heading, the resort's own checkbox:
  - Org:
    ```org
    - [ ] Resort C
      - ~45 km · open: 19.12.2026 – 11.04.2027 · visits: 0
      - log:
      - map link · snow report link
      - status 01.12 09:15: closed, 0 of 12 lifts, 0 pistes (snow report 01.12 08:40)
      - status 05.12 18:15: still closed, 0 of 12 lifts, 0 pistes; start moved 12.12 -> 19.12 (official site 05.12)
    ```
  - Markdown:
    ```markdown
    - [ ] Resort C
      - ~45 km · open: 19.12.2026 – 11.04.2027 · visits: 0
      - log:
      - map link · snow report link
      - status 01.12 09:15: closed, 0 of 12 lifts, 0 pistes (snow report 01.12 08:40)
      - status 05.12 18:15: still closed, 0 of 12 lifts, 0 pistes; start moved 12.12 -> 19.12 (official site 05.12)
    ```
- Status lines are a history: `- status DD.MM HH:MM: open X of Y lifts, A of B km pistes (source time)`
  (when the piste km is unknown: `open X of Y lifts, pistes no data (source time)`).
  Add a new status line under the resort's older ones, at the bottom. Never change or delete an
  older status line; the newest one is the current status.
- A moved opening date is written in the new status line: `start moved 12.12 -> 19.12`.
- Opening dates: keep the announced opening date per resort on its heading and line. When it moves,
  update it there and write the move in the new status line. At season end, record closing dates.

### Visits
- Track visits per resort, never per region.
- Visited resort:
  - Org: `  - [X] Resort E · 130 km · lifts 9/12 · pistes 24/40 km (60%) · visits: 1` and under it
    `    - log: [2026-12-09 Wed] visited`.
  - Markdown: `  - [x] Resort E · 130 km · lifts 9/12 · pistes 24/40 km (60%) · visits: 1` and under it
    `    - log: 2026-12-09 visited`.
- The log line says `visited`, or names the activity (ski, snowboard) when known. Follow how the
  note's earlier log lines are written.
- In a region, a sub-heading lists the resorts: `- Resorts [1/4] — visits are tracked per resort`.
- A region is done only when all its resorts are visited. Never mark a whole region because one
  resort was visited. Update the `[visited/total]` progress, remove the resort from the heading's
  `not visited:` list, and update the "Visited so far" line.
- A single-resort heading becomes done (`DONE` / `[x]`) on its first visit.

## Never
- Never buy a pass or ticket, pay, book, sign in, or message anyone.
- Never create the ski note before the person says yes.
- Never reorder the note's headings or lines, and never change or delete an older status line.
- Never put a season watch change in a Tempo Inbox or send it as a capture link; use the agent's
  normal message or chat.
- Never set up the season watch or the daily nudge without the person's yes.
- Never give lift prices for resorts the pass covers.
- Never send a season watch message when nothing useful changed.
- Never sum lifts or piste km over a lift system or a region.
- Never use the lift percentage when the piste km is known.
- Never estimate coordinates, and never build a snow report link that was not seen.
- Never keep a season watch running after the season ends.
- Never ask the person to update the list; the watch updates it.
- Never guess opening dates, lift counts, piste km or weather. If a source has no data, say "no data".
