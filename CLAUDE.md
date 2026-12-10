# MORE+ App — Claude Code handover

_Last updated 10 Dec 2026 — the 16 November prototype build went live in place of the October "live site" build._

## Read this first — what is live (10 Dec 2026)

**`main` and https://more-plus-app.onrender.com now carry the 16 Nov 2026 prototype build**, taken from the Drive working copy (`CORP - More+/MORE+ App (Rebuild)/index.html`, 16 Nov) with the changes below. Bridget chose this on 10 Dec for an investor pitch: it is the build with the Shop-the-Show player, 25 shows and "The Edit" covers on Breakthroughs.

**The October "MORE+ Verified" build is not lost.** It is commit `ea3a483`, tagged `live-2026-10-07`. To put it back: `git revert <the 10 Dec commit>` and push, or redeploy that commit from the Render dashboard. Everything from "What this is" downwards in this file describes that October build (schemas, the 48 verified listings, its asset names) — keep it for when work returns to the verified data.

### What the live build is
- A **demo on sample data**, `noindex,nofollow`. Evidence scores (/100), star ratings, user counts, prices and the six tiers are illustrative. Many trial IDs are placeholders (`MORE-A1`, `PMID:HRT001` …) and brand names are the pre-correction ones (e.g. p1 "Vira Health"). **Do not present these numbers as real, and do not take the noindex off this build.**
- `PRODUCTS` — 61: the 48 that survived October plus 13 added on 10 Dec (`p24`–`p36`). The 16 listings removed in October for weak evidence (list below) were removed from this build too on 10 Dec, with every reference to them (`CATEGORIES`, `SHOW_SHOP`, `STRAND_SHOP`, the "How MORE+ works" card). The "Personalised health" shelf category held only removed products and is gone.
- **The 13 added on 10 Dec** (Somryst, Quviviq, Wegovy, Mounjaro, ZOE, Prolia, Evenity, Onero, NovaSure, Cefaly, Nurtec/Vydura, Ryeqo/Myfembree, Zurzuvae) carry a `verified:'2026-12-10'` field: their `trial` and `review` links are real and were checked that day on PubMed / ClinicalTrials.gov, and each `claim` quotes the trial's own result. Their `evidence` score, `users` and `rating` are sample values like the rest (Bridget's choice). All 13 sit at tier `reviewed` on purpose: from `proof` upwards the product drawer says MORE+ lab-tested the product and that the brand paid for the evaluation, which must not be said of a company that did neither. Osteoboost was considered and left out — no peer-reviewed report of its pivotal trial on PubMed.
- Stills for the 13: `marketing_studio_image`, 3:2, 2 credits each (26 in all). Cefaly and NovaSure restage the brand's own product photo; the rest are unbranded lifestyle stills (no pack, no logo), styled from `prod-a36.jpg`. PNG masters and JPGs are in `~/Claude/Projects/More+/_site-build/stills-20261210/`.
- `CATEGORIES` — 13 issue rows, and **every product sits in one** (p3 and p6 sit in two). The 16 Nov file put only the "p" products in rows; the "a" products could be reached by filter or search only, so the Shelf page showed 16 cards. The eight original row names are kept; five rows (cycle & contraception, pregnancy & after, screening, gynae procedures, pain/migraine/mood) and the placement of each product come from the October build. `transform.py` fails if a product is left out of the rows.
- `SHOWS` — 25 (17 with key art). Art is `assets/<img>.jpg` (16:9) and `assets/<img>-v.jpg` (2:3) — **no `show-` prefix** in this build. Preview loops exist for four: `CLIPS` in the script lists them.
- `BREAKTHROUGHS` — 6, covers `assets/edit-b1…b6.jpg`.
- Extra views the October build does not have: `partner`, `badge`, the "Client demo" panel and guided tour (`TOUR`). `localStorage` key is `moreplus.v2`.
- The October build's `show-*.jpg` / `ep-*.jpg` and all 64 `prod-*.jpg` are still in `assets/` (unreferenced files are harmless and make a revert clean).

### Changed on 10 Dec (on top of the 16 Nov file)
1. Shows open **already playing** (`showModal` calls `plPlay` after 350 ms; clips are muted so browsers allow it). Shows without a clip use their key art instead of requesting a missing `.mp4`.
2. The play button on the home carousel opens that show's player (`cfPlay`) — it used to show a "coming to the live build" toast.
3. 16 products and their references removed; saved state pointing at a removed product is dropped on load (`ensure()`).
4. `noindex`, canonical and link-preview tags added to `<head>`.
5. Phone layout: the header is one row for the mark and icons plus one row for the five links (the hover-only "Solve" label was forcing it to four rows, 160 px tall, over the page top); the product card in the player is a slim bar under 640 px (it was clipped); the Watch → Understand → Shop → Prove row fits one line; the partner dashboard stacks under 820 px. All of it sits in one block at the end of the `<style>`, headed "10 Dec — phone parity".
6. Player timestamps past a minute read `1:17` (was `0:77`); slightly stronger top scrim so the show title reads over bright frames.
7. Shelf: every product placed in an issue row (13 rows), then 13 products with checked study links added to the thin rows. The drawer shows the real check date for records that carry `verified`.

The edit is scripted: `transform.py` in `~/Claude/Projects/More+/_site-build/` rebuilds this `index.html` from the 16 Nov Drive file.

**After a push, the bare link can lag.** Render's CDN keeps `/` for up to five minutes (`s-maxage=300`). To see a new deploy at once, open `/index.html` or add `?v=2`; the bare link follows within five minutes. Pushes from a Claude cloud session are refused for this repo (the Claude GitHub App is not installed on BJ888BJ) — on 10 Dec the commits went to the Mac clone as git bundles in `_site-build/` and were pushed from there.

### Two builds — decide before the next change
The Drive copy and this repo drifted apart between 7 Oct and 10 Dec because the 16 Nov rebuild was done in Drive and never pushed. **Edit here and push; treat the Drive folder as an archive.** The open product question is how to bring the October verified data (real study links, corrected brands, no invented numbers) into this build's interface.

---

## What this is (the October build, tag `live-2026-10-07`)

The **MORE+** live site — "the trusted decision network for women's health". A static single-page app (`index.html`) plus `assets/`. No build step, no framework, no npm.
`<meta name="robots" content="noindex,nofollow">` is still present on `index.html` pending Bridget's go-ahead to index; the four partner demo pages keep it permanently.

## Where things live

| Thing | Location |
|---|---|
| Repo (source of truth) | `https://github.com/BJ888BJ/more-plus-app` — branch `main` |
| Local clone (Bridget's Mac mini) | `~/Projects/more-plus-app` — `gh` logged in as **BJ888BJ**, plain `git push` works |
| Live site | **https://more-plus-app.onrender.com** |
| Render service | Static site `more-plus-app`, id `srv-dar3dbk9v7es739bhdng`, workspace **Colibri Studios** — auto-deploys on push to `main` (~15 s) |
| Show key art originals | Google Drive `CORP - More+/Platform Shows/` (+ `More + Show artwork/`), PNG 1672×941 and 1024×1536 |
| Product stills originals | Drive `CORP - More+/MORE+ App (Rebuild)/assets/` (Production Studio renders, 1264×848) |
| Project notes | `~/Claude/Projects/More+/` — MASTER MEMORY, MIPCOM pitch copy (`MIPCOM 2026 Trailers/One-page pitches/*.md`), Verified methodology docs |
| Build scratch | `~/Claude/Projects/More+/_site-build/` (outpainted art, git bundle) |

## How `index.html` is organised

1. `<head>` + one `<style>` block (brand CSS; live-site additions at the end under "MORE+ Verified — live-site additions").
2. Body: nav, `<main id="app">`, footer, mobile nav, drawer/modal/toast overlays.
3. `<script>`: CONFIG → DATA (`PRODUCTS`, `CATEGORIES`, `NEEDS`, `STAGES`, `SHOWS`, `HERO_SLIDES`, `BREAKTHROUGHS`, `GOV_LINES`, `VERIFIED_CHECKS`) → persistence (`localStorage` key `moreplus.v3`: saved ids, profile, email only) → router `go(view,arg)` → view functions (`Home, Results, ShelfBrowse, Shows, Breakthroughs, Article, Standard, Participate`) → product drawer `openProduct(id)` → show modal `showModal(slug)` → My Shelf / profile quiz → email capture → motion.

### Product record schema
`{id, cat, brand, name, forr, type, access, need[], stage[], url, regulatory, scope:'product'|'class', claim, trial:{label,id,url,design,n,year,finding}|null, review:{label,id,url}|null, summary, safety?}`
- `id` must match `assets/prod-<id>.jpg`.
- Every `trial.url` / `review.url` was verified on 6 Oct 2026 (PubMed IDs via NCBI E-utilities, NCT numbers via ClinicalTrials.gov API v2, guideline/brand URLs by fetch). Keep it that way: **no ID goes in without verification.**
- No scores, ratings, user counts or prices — deliberately. `access` is plain words ("Prescription (UK)", "Buy direct (US)").

### Show record schema
`{slug, title, strand, format, status, log, about[], how[], tone, season[]?, episodes[{n,title,log,img}]?, video?, v:true, shop[]}`
- `assets/show-<slug>.jpg` (1600×900) and `show-<slug>-v.jpg` (800×1200) must both exist. Episode art is `assets/ep-<slug>.jpg` (1280×720).
- `video` names an `assets/<name>.mp4` preview loop (exists for built-to-move, code, first-time-at-40, invisible-battles).

### Breakthrough record schema
`{id, cat, img, read, date, prods[], title, dek, body:[{h}|{p}|{ev:{tag,title,finding,links[{l,u}]}}], sources[{l,u}]}`

## Products removed from the shelf on 6 Oct 2026 (and why)
Stills still exist in Drive; re-add only with verified evidence.
- a4 FemBloc — CE-marked but pivotal trial still enrolling; early data in a non-indexed journal.
- a5 Mira — only peer-reviewed comparison is n=4; FDA-registered, not cleared.
- a9 Oova — no published validation.
- a13 NUA SteriCISION — company site says pre-clinical, not approved anywhere (listing claim was false).
- a23 iSono ATUSA — no published study; AI features investigational.
- a32 PeriGen PeriWatch — adjusted outcome non-significant; claim unsupported.
- a39 Elvie Pump, a40 Willow 360 — no trials (convenience products).
- a41 Coroflo — company-reported validation only.
- p10 Health & Her — the "Menopause CBT Programme" product doesn't exist (site = supplements + free app).
- p14 Wild Nutrition myo-inositol 40:1 — product doesn't exist; still was generic.
- p16 Invivo Femme V — no strain codes or trials published.
- p17 BioTwin — "validated model" unsupported (one preprint).
- p18 BIOMES INTEST.pro — no peer-reviewed validation found.
- p19 Function Health — US-only, no outcome evidence.
- p20 BetterYou magnesium spray — transdermal magnesium has no sleep evidence.

Brand/name corrections made: p1 Vira Health → Theramex Evorel; p3 "Gynae Health" → Novo Nordisk Gina; p6 "Accredited Imaging" → DEXA scan (NHS/private, NHS page linked); p7 → Abbott FreeStyle Libre 3 Plus; a3 Phexxi → Phexx (Evofem); a14 Gynesonics (Hologic); a18 INNOVO (Caldera Medical); a26 Kheiron → DeepHealth; a29 Nuvo (post-bankruptcy owner); a31 Sonio (Samsung Medison).

## Known soft spots
- p3 still shows a cream; Gina is a vaginal tablet (re-render the still, or swap to an estriol cream product).
- `show-strong-at-any-age.jpg` is an AI outpaint of the vertical poster (Higgsfield, 6 Oct); `show-100-healthy-years-v.jpg` and `show-longevity-oncology-v.jpg` are AI re-compositions of the horizontals. Replace with designed art when it exists.
- a7 inne's effectiveness study is cited via a ScienceDirect listing (publisher blocks bots); confirm DOI when convenient.
- Email sign-up: `SIGNUP_ENDPOINT` is empty → join buttons fall back to a pre-filled mailto. Paste a Formspree endpoint to go live.
- Google Fonts are still external.
- Usage rights for brand product stills are unlogged (as before).

## Working on it
```
cd ~/Projects/more-plus-app
python3 -m http.server 8123          # open http://localhost:8123
git add -A && git commit -m "…" && git push   # Render auto-deploys
```
Sanity checks after edits: `node --check` on the extracted script; every `go('x')` has a handler; every `assets/…` ref and every `show-/ep-/prod-` pattern resolves to a file; `grep -c 'name="robots"' index.html`.

## Commit conventions
End commits with `Co-Authored-By: Claude <noreply@anthropic.com>`. Author `Bridget Jaeger <298619132+BJ888BJ@users.noreply.github.com>` (set in `.git/config` on the Mac).
