# 🌕 Vespers

**New Orleans happy hours. Only the ones the bar itself confirmed.**

Vespers is a lamp for New Orleans eventide. Open it and a willow dowsing rod swings toward the nearest bar whose happy hour is on *right now*. Tap **Walk there** and your map app walks you in. No scrolling through a reskinned Yelp app. Vespers verifies with actual restaurants and bars to make sure everything is *fresh* and accurate.

Live site: **https://nhenalys.github.io/vespers/** (once GitHub Pages is switched on, see [Publishing](#publishing)).

---

## How it feels to use

| Moment | What you see |
|---|---|
| **First visit** | A welcome under Spanish moss and a moon, with a count of how many bars are lit right now. *Follow the rod* asks for your location; *Start from Jackson Square* doesn't. |
| **Every visit after** | Straight to the rod. |
| **The rod** | Points at the nearest lit bar, or the next one to light today. North is up, or tap *Turn the rod with my phone* to use the compass. When nothing's on, the rod hangs slack and says so. |
| **The moon** | Full when something near you is lit, a thin crescent when nothing is. |
| **Map** | The street map after dark. Glowing moons are lit, half-moons light later today, rings are dark tonight, dashed rings mean *call first*. |
| **List** | Lit now · Lights later today · Not tonight · Call first. |
| **A bar's card** | Today's special, hours, Walk there, Call, Website, and the receipt: which page the happy hour came from and the date it was checked. |

Always New Orleans time. Works offline after the first visit. Installs to a phone's home screen. Built to be fast for anyone, from grandma to a bartender coming off shift.

## The one rule: only what's lit

Vespers would rather show nothing than show something wrong.

| What we know | What the app shows |
|---|---|
| The bar's own website or staff said it, within the last 21 days | **Lit** (when it's on) |
| Same, but more than 21 days ago | Fades to **Call first** on its own |
| Only press, a tourism site or a listing says it | **Call first**, never lit |
| Nothing found | Left out, and put on the call list |

Coverage is New Orleans proper (Orleans Parish). Kenner, Metairie, Chalmette and the other suburbs are fenced out automatically.

## What's inside

```
src/
  deals.json          ← the bars and their happy hours (the file you'll edit most)
  vespers/            ← the app: rod, map, list, moon, welcome screen
    logic.ts          ← New Orleans clock, "is it on now?", opening hours, walking time
data/call-list.json   ← bars to phone because their own site doesn't say
scripts/              ← the data robot
.github/workflows/    ← publishing + twice-weekly data checks
.claude/skills/       ← the checklist Claude follows to re-verify bars
tests/                ← logic tests + phone/desktop browser checks
tasks/todo.md         ← what's done and what's next
```

## Editing the happy hours

Everything lives in `src/deals.json`. One bar looks like this:

```json
{
  "id": "kingfish",
  "name": "Kingfish",
  "area": "French Quarter",
  "address": "337 Chartres St, New Orleans, LA 70130",
  "lat": 29.95459, "lng": -90.06639,
  "kind": ["cocktails", "wine", "beer", "food"],
  "price": 5,
  "deal": "$6 French 75, $7 Sazerac, ...",
  "days": [1, 2, 3, 4],
  "start": "16:00", "end": "18:00",
  "hours": ["09:00-22:00", "11:00-21:00", "..."],
  "phone": "(504) 598-5005",
  "website": "https://www.kingfishneworleans.com/",
  "source": "https://www.kingfishneworleans.com/happy-hour/",
  "verified": "2026-12-06",
  "confidence": "confirmed"
}
```

Cheat sheet:

- **`days`**: 0 = Sunday … 6 = Saturday. Times are 24-hour (`"15:00"`). A window past midnight just ends "earlier" than it starts.
- **`hours`**: seven entries, **Sunday first**. Use `"closed"`, `null` if not posted, or two windows joined by a comma.
- **`price`**: the cheapest posted happy-hour price, or `null`. Use `deal: ""` when the bar posts times but not specials.
- **`byDay`**: a different special each day, e.g. `{ "1": "Half-price pitchers" }`.
- **`hhUnposted`**: the bar has a happy hour but doesn't post the times.
- **Confirmed by phone?** Set `"source": "phone: Dana, bar manager"` and today's date in `verified`.
- **New bar?** Copy an entry and give it a unique `id`. Leave out `lat`/`lng` and the robot will map it.

### Where the data stands (checked 2026-12-06)

- **13 confirmed** on the bar's own site: Muriel's, Kingfish, Cane & Table, Lüke, Copper Vine, Couvant, Maypop, Bacchanal, Toups Meatery, Pizza Domenica, Costera, Bywater American Bistro, Cooter Brown's.
- **3 leads** from press only, shown as *Call first*: Broussard's, Tujague's, Effervescence.
- **30 on the call list** (`data/call-list.json`): no happy hour on their own site, or the site couldn't be read.

## Keeping it honest

- **Data robot** (`.github/workflows/refresh-data.yml`) runs Mondays and Thursdays and whenever the data changes. It maps missing addresses, enforces the Orleans Parish fence, checks every source link, notices when a bar's happy-hour page changes, and opens a *Happy hours to re-check* issue. It never edits a happy hour itself; a human always confirms.
- **Re-check skill** (`.claude/skills/verify-happy-hours/SKILL.md`): Claude re-confirms 6 bars at a time against their own sites, opens a pull request for anything that changed, and works through the call list.
- **Report a mistake**: every bar card links to a GitHub issue form in this repo.
- **Coming next**: a weekly yes/no text check-in with each bar's bartender or manager. See `tasks/todo.md`.

## Running it on a computer

```
pnpm install
pnpm dev          # local preview at http://localhost:5173
pnpm test         # logic + data checks
pnpm typecheck
pnpm build && pnpm preview --port 4173
python tests/e2e.py http://localhost:4173/   # phone + desktop browser checks, accessibility audit
```

## Publishing

The site publishes itself to GitHub Pages every time `main` changes, and refuses to publish if any test fails. To switch it on once: **Settings → Pages → Source: GitHub Actions**.

## Lineage

Vespers started life as **Fais DoDo** ([nhenia/faisdodo](https://github.com/nhenia/faisdodo)), whose history is kept here. Its engine (the New Orleans clock, happy-hour windows, opening hours, walking time, offline copy) comes from the Clutched / Moyster oyster happy-hour app ([nhenia/moystermoi](https://github.com/nhenia/moystermoi)). The look, the data and the dowsing rod are Vespers' own.
