# Invite Coaching Terminology Report — Jan 1, 2027

**Target file:** `invite/index.html`
**Branch:** `invite-terminology-20270101` (not pushed or deployed)
**Scope:** Words-only pass inside the approved Living Hand 2.0 layout, motion, palette, and shipped figures.

## Language of Record Consulted

- `/Volumes/Work/work/b22followup-proof/COACHING-CORPUS.md` — current player-facing coaching lines, matched-denominator odds rule, plain hand/board wording, grade-first verdict structure.
- `/Volumes/Work/work/b22followup-proof/COACHING-RESEARCH.md` — coaching standard, Gates G1–G6 (no pure narration, no jargon, no hidden-card knowledge, Thumb Test), matched-denominator odds (§2.2, §10.2), plain player vocabulary (§4).
- `/Volumes/Work/work/b22followup-proof/brief-opus-coaching-100x.md` — teach never narrate; insight first in plain player language; `"the estimated difference"` standing alone banned.
- `/Volumes/Work/work/subrouter/runs/20270101-102235-4da61c/checkout-codex/build/FOCUSED-20-REPORT.md` — worked current vocabulary for hints, verdicts, and review lines.
- **Micah’s Jan 1, 2027 three-verdict ruling:** **Played well** (plain word, never a pill), **A close one** (plain word, never a pill), and **Mistake** (Variant A solid oxblood pill, the single exception to the no-pills rule).
- Cross-checked against current game source in `/Volumes/Work/work/subrouter/runs/20270101-102235-4da61c/checkout-codex/PokerTrainer/` (`LivingHand.swift`, `HandReplayView.swift`, `TurnOddsPanel.swift`, `TimelineChoreography.swift`, `CoachTalkSpot.swift`, `CoachTalkPostflop.swift`, `HandHistory2View.swift`) and `/Volumes/Work/work/b22followup-proof/lh2-package/STEP-LABELLING-2.0.md`.

---

## 1. Wording Changes (`old wording → new wording`)

### Scene D2 — Hand One Decisions (`#sceneD2 .d2-left`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 1 | Decisions header tally — desktop `.d2-head-pills` (L3236–3238) and JS `paintHandOne` (L5810–5816) | `✓ 3 good` + `[× 1]` (`aria-label="1 mistake"`) → **`✓ Played well 2`** + **`~ A close one 1`** + **`[× Mistake 1]`** (`aria-label="Mistake 1"`, compact Variant A oxblood pill) | **Micah’s Jan 1, 2027 three-verdict ruling** (`Played well` plain green, `A close one` plain brass, `Mistake` Variant A pill). Presenting two verdicts or naming them `good` is outdated by definition. JS live count updated from `1 → 2 → 3 good` to `✓ Played well 1 → 2`, revealing `~ A close one 1` at Beat 3 (`t >= 880`) and stamping `[× Mistake 1]` at Beat 4 (`t >= 1340`). |
| 2 | Beat 1 street tag — `[data-d2="b1"] .d2-street-tag` (L3253) | `1 of 4 / Preflop` → **`1 of 4 / Before the flop`** | `COACHING-CORPUS.md` (section "Before the flop"), `COACHING-RESEARCH.md` Gate G5 (plain player language), `STEP-LABELLING-2.0.md` (`Before the flop` replaces technical `Preflop` in player-facing copy). |
| 3 | Beat 1 verdict — `[data-d2="b1"] .d2-good-inline` (L3254) | `✓ Good decision` → **`✓ Played well`** | **Micah’s Jan 1, 2027 three-verdict ruling** (`Played well`, plain word, never a pill); `LivingHand.swift` (`GradeWord.good`). |
| 4 | Beat 1 action heading — `[data-d2="b1"] h3` (L3256) | `Raised to 30 [chip] preflop` → **`Raised to 30 [chip] before the flop`** | `COACHING-CORPUS.md` / `COACHING-RESEARCH.md` Gate G5 / `STEP-LABELLING-2.0.md` (`before the flop` instead of `preflop`). Chip mark stays after `30`, no trailing period. |
| 5 | Beat 1 coach line — `[data-d2="b1"] p` (L3257) | `They’ve got fewer ways to reraise with aces when you hold one.` → **`Good raise. Plenty of hands that call are behind ace-king.`** | `COACHING-CORPUS.md` `P3.V3` & Verdict Rule ("The first words always carry the grade"), `COACHING-RESEARCH.md` §4 (grade-first review line; replaces abstract blocker math with why raising earns money). |
| 6 | Beat 2 verdict — `[data-d2="b2"] .d2-good-inline` (L3264) | `✓ Good decision` → **`✓ Played well`** | **Micah’s Jan 1, 2027 three-verdict ruling** (`Played well`, plain word). |
| 7 | Beat 2 coach line — `[data-d2="b2"] p` (L3267) | `You hit your king with a kicker worth betting.` → **`Good bet. Worse pairs can still pay you there.`** | `COACHING-CORPUS.md` `F1.V1` & `FOCUSED-20-REPORT.md` §1 (grade first, teaches who pays you; replaces hand-description narration and `"kicker"` jargon per `COACHING-RESEARCH.md` §2.3 & §4). |
| 8 | Beat 3 verdict — `[data-d2="b3"] .d2-close-inline` (L3274) | `✓ Good decision` → **`~ A close one`** | **Micah’s Jan 1, 2027 three-verdict ruling** (`A close one`, plain brass word, never a pill; brass spine node matching `LivingHand.swift` `GradeWord.close`). Betting `A♠ K♣` on a turn that pairs the board (`K♦ 9♣ 4♠ 9♥`) is the natural close decision on the hand so the invite accurately displays all three verdicts. |
| 9 | Beat 3 coach line — `[data-d2="b3"] p` (L3277, added) | *(none)* → **`A paired nine makes betting and checking nearly even.`** | `COACHING-CORPUS.md` `T1.V4` & Verdict Rule ("Every close line says which play was made and that the margin was small"); `COACHING-RESEARCH.md` §10.1. |
| 10 | Beat 4 street tag — `[data-d2="b4"] .sc-eyebrow` (L3284) | `4 of 4 / River coach` → **`4 of 4 / River`** | `STEP-LABELLING-2.0.md` — street labels on the decision spine name the street (`Before the flop`, `Flop`, `Turn`, `River`), matching Beats 1–3 cleanly without mixing a surface name (`River coach`) into a street label. |
| 11 | Beat 4 mistake reason — `[data-d2="b4"] p` (L3297, added) | *(none)* → **`One pair rarely beats a river raise. Calling there costs about 65 [chip] each time.`** | `FOCUSED-20-REPORT.md` §5, `COACHING-CORPUS.md` `R7.C1` / `R7.V7`, `COACHING-RESEARCH.md` §4 & Gate G6 ("costs about N [chip] each time" — never `"the estimated difference"`). Math matches the River Odds panel exactly: calling 200 into a 700 pot at 15.0% equity nets `0.15 × 700 − 0.85 × 200 = −65`. Amount-mark law obeyed: clay chip SVG after `65`, sentence ends on `each time.` (no period after amount). |

### Scene D2 — River Odds (`#sceneD2 .d2-odds`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 12 | Break-even ratio subtitle — `.d2-pct-grid .d2-pct-sub` (L3331) | `The pot asks better than 1 in 5` → **`Needed over 4 in 20`** | `COACHING-CORPUS.md` ("Odds that share a number"), `COACHING-RESEARCH.md` §2.2 & §10.2 (`"Needed 7 in 18. Your hand wins 4 in 18."`), `CoachTalkSpot.swift` (`base = 20`). Replaces unmatched denominators (`1 in 5` vs `1 in 7`) with matched denominator `20` (`22.2% = 4.44/20` vs `15.0% = 3.00/20`). |
| 13 | Equity ratio subtitle — `.d2-pct-grid .d2-pct-sub` (L3335) | `Your hand wins 1 in 7` → **`Your hand wins 3 in 20`** | `COACHING-CORPUS.md` ("Odds that share a number"), `COACHING-RESEARCH.md` §2.2 & §10.2 (matched denominator `20`, present tense `wins` rather than past tense `won`, exact `15.0% = 3/20`). |
| 14 | Equity bar label — `.d2-bar-meta` (L3344) | `Ace-King vs Rosa’s raise` → **`Ace-king against Rosa’s raise`** | `COACHING-CORPUS.md` / `TurnOddsPanel.swift` (`handVsOpponentLabel` uses plain `"against"`, never `"vs"`, and sentence-case hand names matching `"Ten-eight offsuit"` in D3). |

### Scene D2 — Replay (`#sceneD2 .d2-replay`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 15 | Replay step counter — `.d2-replay-head .sc-eyebrow` (L3354) | `Replay / Event 8 of 9` → **`Replay / Step 8 of 9`** | `HandReplayView.swift` (`Step N of M`) & `STEP-LABELLING-2.0.md` — replay progress uses `Step`, not engineering term `Event`. |
| 16 | Replay street stepper — `[data-d2-step="0"]` (L3367) | `✓ Preflop` → **`✓ Before the flop`** | `COACHING-CORPUS.md` / `COACHING-RESEARCH.md` Gate G5 / `STEP-LABELLING-2.0.md`. |

### Scene D2 — Table Read (`#sceneD2 .sc-read`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 17 | Table Read headline — `#sceneD2 .sc-read-title` (L3385) | `Rosa called twice, then raised. I’d let it go.` → **`Rosa could have just called. I’d fold.`** | `COACHING-CORPUS.md` `R7.C11` verbatim; uses the button word `fold` rather than `"let it go"` (`COACHING-RESEARCH.md` §2.4 & Gate G5). |
| 18 | Table Read subline — `#sceneD2 .sc-read-line` (L3386) | `Rosa called preflop, called the flop and turn, then raised the river.` → **`River raises are rarely bluffs. Worse hands usually just call.`** | `brief-opus-coaching-100x.md` Rule 1 ("teach, never narrate"), `COACHING-RESEARCH.md` Gate G1 (pure action-log narration is a zero-score gate failure) & Gate G5 (`preflop`), `COACHING-CORPUS.md` `R7.C1`–`R7.C2`. |
| 19 | Bucket 1 label — `#sceneD2 .sc-read-bucket` (L3391) | `Full houses & quads` → **`Full houses & four of a kind`** | `COACHING-RESEARCH.md` Gate G5 (plain player language; `"quads"` is poker-room jargon absent from `COACHING-CORPUS.md`). |
| 20 | Bucket 2 label — `#sceneD2 .sc-read-bucket` (L3398) | `Trip nines` → **`Three nines`** | `FOCUSED-20-REPORT.md` (`"three nines"`) & `COACHING-RESEARCH.md` Gate G5 (plain English over `"Trip"` jargon). |
| 21 | Table Read footer note — `[data-d2="readNote"]` (L3411) | `Full houses, quads, and trip nines make up 85 of 100 raises like this one.` → **`Full houses, four of a kind, and three nines make up 85 of 100 raises like this one.`** | Matches updated plain-language bucket names (`four of a kind`, `three nines`) per `COACHING-RESEARCH.md` Gate G5 and `FOCUSED-20-REPORT.md`. |

### Scene D2 — Compact Mobile Stub (`#sceneD2 .sc-mobile`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 22 | Mobile stub eyebrow — `.m-d2-head .sc-eyebrow` (L3421) | `Hand One / River coach` → **`Hand One / River`** | Consistent with Beat 4 street tag (`STEP-LABELLING-2.0.md`). |
| 23 | Mobile stub tally — `.m-d2-head .d2-head-pills` (L3423–3425) | `✓ 3 good` + `[× 1 mistake]` → **`✓ Played well 2`** + **`~ A close one 1`** + **`[× Mistake 1]`** | **Micah’s Jan 1, 2027 three-verdict ruling**; matches desktop Decisions header tally. |
| 24 | Mobile stub odds label — `.m-d2-asks` (L3460) | `Asks 22.2%` → **`Needs 22.2%`** | `COACHING-CORPUS.md` / `COACHING-RESEARCH.md` §10.2 (`Needed` / `Needs` replaces legacy `Asks`). |

### Scene D3 — Turn Table & Turn Coach (`#sceneD3 .d3-left`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 25 | Hero draw note — `.d3-outs-note` (L3502) | `8 clean river outs` → **`8 cards help on the river`** | `COACHING-CORPUS.md` (`{outs}` slot renders in plain words as `"cards"` — e.g. `"Eight cards make your straight"` — never jargon `"clean river outs"`), `COACHING-RESEARCH.md` Gate G5. |
| 26 | Live Turn Coach headline — `.d3-coach h2` (L3511) | `A seven or a queen still makes your straight.` → **`A seven or queen makes your straight at a fair price. Call.`** | `COACHING-RESEARCH.md` §1 Thumb Test & §2.4 ("Every live advice line names the play"), `COACHING-CORPUS.md` `F5.C1` / `F5.C4`, `FOCUSED-20-REPORT.md`. The previous line stated the draw cards without naming the price or telling the player to `Call.`. |

### Scene D3 — River Dealt & Hand-End Math (`#sceneD3 .d3-right`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 27 | River Dealt verdict line — `.d3-win-col .sc-pill--win` (L3528) | `✓ Queen-high straight` → **`✓ Played well`** | **Micah’s Jan 1, 2027 three-verdict ruling** (`Played well`, plain green word). Putting the hand rank inside the green `✓` verdict slot repeated the subtitle directly beneath it instead of grading the decision. |
| 28 | River Dealt subtitle — `.d3-win-sub` (L3530) | `Queen-high straight takes the pot at showdown.` → **`Queen-high straight wins the pot.`** | Plain, concise showdown fact without repeating `"Queen-high straight"` across two consecutive lines; removes unnecessary `"at showdown"` filler. |
| 29 | Coach bar headline above math table — `.d3-math h3` (L3537) | `The river completed your straight.` → **`Good call. You had the price for your draw.`** | `brief-opus-coaching-100x.md` Rule 1 ("teach, never narrate"), `COACHING-RESEARCH.md` Gate G1 & §4 (grade first, judge the decision rather than narrating the lucky river card), `COACHING-CORPUS.md` `F5.V1` / `E4.1`. |

### Scene D3 — Table Read (`#sceneD3 .sc-read`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 30 | Table Read headline — `#sceneD3 .sc-read-title` (L3553) | `Rosa bet 400 [chip] on the turn.` → **`A second bet usually means a real hand.`** | `brief-opus-coaching-100x.md` Rule 1 & `COACHING-RESEARCH.md` Gate G1 (the previous line only narrated the bet already shown in the header `Bet 400 [chip]` right above it); `COACHING-CORPUS.md` `T4.C1` / `T4.C8`. |
| 31 | Table Read subline — `#sceneD3 .sc-read-line` (L3554) | `Rosa raised preflop, bet the flop, and bet 400 [chip] on the turn.` → **`Hands that bet twice can pay you when your straight lands.`** | `brief-opus-coaching-100x.md` Rule 1, `COACHING-RESEARCH.md` Gate G1 (action-log narration) & Gate G5 (`preflop`), `COACHING-CORPUS.md` `F5.C2` / `F5.C5` (explains why Rosa’s strong range helps your implied payoff when calling with an open-ended straight draw). |
| 32 | Bucket 2 label — `#sceneD3 .sc-read-bucket` (L3566) | `Two pair and sets` → **`Two pair and three of a kind`** | `CoachTalkPostflop.swift` & `COACHING-RESEARCH.md` Gate G5 (`three of a kind` in plain English, never jargon `sets`). |
| 33 | Table Read footer note — `[data-d3="readNote"]` (L3579) | `Your straight beats every hand she can hold here.` → **`Top pair, two pair, and three of a kind make up 82 of 100 bets like this one.`** | `COACHING-RESEARCH.md` Gate G3 (factual accuracy): on the turn (`J♣ 9♦ 4♠ 2♦`), hero holds `10♠ 8♥` (a draw, not yet a straight), and on a `Q` river `K-10` makes a higher straight. Replaced with the exact range-share summary (`52% + 30% = 82 of 100`) mirroring D2’s range note and respecting copy law (range-based, never implying knowledge of hidden cards). |

### Scene D3 — Compact Mobile Stub (`#sceneD3 .sc-mobile`)

| # | Page location (`invite/index.html`) | Old wording → New wording | Source in language of record |
|---|---|---|---|
| 34 | Mobile stub verdict — `.m-d3-verdict .sc-pill--win` (L3591) | `✓ Straight` → **`✓ Played well`** | **Micah’s Jan 1, 2027 three-verdict ruling**; matches desktop River Dealt verdict. |
| 35 | Mobile stub draw note — `.m-d3-outs` (L3609) | `8 clean outs` → **`8 cards help`** | `COACHING-CORPUS.md` / `COACHING-RESEARCH.md` Gate G5 (plain `cards`, no `outs` jargon). |

---

## 2. Minimal Supporting CSS & JS Alignment

No layout, palette, motion curves, card artwork, or Living Hand 2.0 choreography were redesigned. Only the exact styling/scripting hooks needed to render the third verdict (`~ A close one`) inside existing palette token `--sc-brass` (`#E0C389`, matching `LivingHand.swift`) were added:

- **CSS (L236, L411, L501–503, L536–541, L1437–1438, L2678–2680, L2952–2953):** `.sc-pill--close`, `.d2-close-inline`, `.d2-beat--close .d2-node`, `.p-stop.is-close` (all `var(--sc-brass)`), and `.d2-head-pills { gap: 9px }` so all three verdicts (`✓ Played well 2`, `~ A close one 1`, `[× Mistake 1]`) stay on one single line within the existing 366px left flank.
- **JS (L5407, L5809–5816, L7498, L7532):** wired `d2Els.tallyClose` into `paintHandOne` (revealing `~ A close one 1` at Beat 3) and marked Beat 3’s phone spine station `isClose: true` so its dot renders in brass on mobile.

---

## 3. Judged Current — Left Untouched

| Page location (`invite/index.html`) | Wording kept verbatim | Why it stands |
|---|---|---|
| `<head>` OG & Twitter meta tags (L6, L16, L23) | `Straddle` / `The poker game that teaches you how to win.` | Locked tagline by brief. |
| `#leftProof` Solver Proof (L3690–3709) | `Solver proof` / `Flop protocol` / `59× tighter` / `% of pot in error` / `Published solver (flop) 0.108%` / `Straddle (flop) 0.0018%` / `The leading published solver averages 0.108% of the pot in error. Straddle averages 0.0018% of the pot in error. That is about 59 times tighter than 0.108% of the pot.` | Locked shipped solver figures (`0.0018%`, `59 times tighter`). Never names a competitor. |
| `#quadrantDoor` The Invitation (L3713–3725) | `The invitation` / `Button` / `Friends and family. Play with friends online.` / `Scan the card or tap the gold seal for TestFlight` / `Private TestFlight` / `Straddle is $19.99, once.` | Locked price line (`Straddle is $19.99, once.`) and approved invite copy. |
| `#sceneD2` Beat 1–3 action headings (L3266, L3276) | `Bet 45 [chip] on the flop` / `Bet 75 [chip] on the turn` | Plain street words, trailing clay chip mark, no period after amount. |
| `#sceneD2` Beat 4 verdict & split (L3285–3295, L3429–3437) | `[× Mistake]` (Variant A oxblood pill) / `× Your play: Called 200 [chip]` / `→ Best play: Fold` | Matches Micah’s Jan 1 ruling (Variant A `Mistake` pill is the single exception to no-pills) and current `LivingHand.swift` split labels. |
| `#sceneD2` River Odds header, pot, call-price bar (L3325–3340) | `River odds / Priced in dollars` / `Pot 700 [chip]` / `22.2%` / `15.0%` / `Call price (200 [chip] into 700 [chip])` | `"Priced in dollars"` locked by brief; `Call price (200 into 700)` matches `TurnOddsPanel.swift` verbatim. |
| `#sceneD2` Replay action, street checks, CTA (L3355, L3368–3372) | `Rosa raised to 300 [chip] on the river.` / `✓ Flop` / `✓ Turn` / `River` / `Practice this spot` | Accurate public-action event line, plain street labels, and current `HandReplayView` CTA. |
| `#sceneD2` Table Read header & Bucket 3 (L3380, L3405) | `Table read` / `Raised 300 [chip]` / `Missed draws & bluffs J-10, Q-J` | Plain player vocabulary, range-based (never implies knowledge of hidden cards). |
| `#sceneD3` Turn Table, Coach header, buttons (L3475–3515) | `Turn` / `Pot 1,840 [chip]` / `Rosa 400 [chip]` / `You 6,250 [chip]` / `Ten-eight offsuit` / `Turn coach / Call price 17.9%` / `Call 400 [chip]` / `Hint` | Matches `CoachTalkHand` sentence-case hand name, live button labels, and amount-mark law. |
| `#sceneD3` River Dealt & Settlement Math rows (L3522–3542) | `River dealt` / `+1,840 [chip]` / `You put in 400 [chip]` / `You got back 2,240 [chip]` / `The difference was +1,840 [chip]` | Verified current settlement-ledger copy in `HandHistory2View.swift`, `LastHandSheet.swift`, `RoomRail.swift`, and `STEP-LABELLING-2.0.md`. Note: `"The difference was"` is the realized pot-settlement row (`got back − put in`), distinct from the banned coaching phrase `"the estimated difference"` (which never appears anywhere on the page). |
| `#sceneD3` Table Read header & Buckets 1, 3 (L3548, L3559, L3573) | `Table read` / `Bet 400 [chip]` / `Top pair J-8, J-10` / `Draws and bluffs 10-7, 8-7` | Plain player vocabulary, accurate public range breakdown. |
| Invitation card artwork & wave copy (L3636–3655, JS `WAVE_COPY`) | `You are invited to the table.` / `Private TestFlight` / `You’re in. Welcome to Straddle.` / `Friends & family` / `Waitlist` / `Founding` | Ceremony copy outside coaching scope; unchanged. |

---

## 4. Verification

1. **Automated copy-law audit (Python across all visible DOM text & `<script>` blocks):**
   - `0` instances of `"the estimated difference"`, `"preflop"`, `"quads"`, `"trip"`, `"sets"`, `"outs"`, `"good decision"`, `"3 good"`, `"Event 8 of 9"`, spelled `"chips"` beside numerals, trailing periods after chip or dollar amounts, em dashes (`—`), middle dots (`·`), competitor names, or AI-player counts.
   - All locked strings confirmed verbatim (`0.0018%`, `59 times tighter`, `Straddle is $19.99, once.`, `Priced in dollars`, `The poker game that teaches you how to win.`).
2. **JavaScript syntax validation (`jsc` `new Function(...)`):** both `<script>` blocks pass with exit code `0` and zero syntax or runtime errors.
3. **Rendered visual & DOM-geometry check (native macOS `WKWebView`):**
   - **Desktop (`1440×900`):** verified D2 settled, D2 mid-motion (`sceneChoreo = 0.50`), and D3 settled. Three-verdict tally row fits on a single row (`277px` pills inside `366px` flank, zero wrapping/clipping), Beat 3 brass dot and Beat 4 `~65 [chip]` reason leave `48.4px` clear gap above `Board / Hand One`, River Odds subtitles sit cleanly single-line side-by-side (`Needed over 4 in 20` / `Your hand wins 3 in 20`), Turn Coach headline is 2 clean lines, D3 math headline is 1 clean line, and both Table Reads align without overflow.
   - **Mobile (`390×844`):** verified all 4 scrolled sections (`D2 Hand One`, `D2 River Odds / Replay / Table Read`, `D3 Turn / River Dealt`, `D3 Math / Table Read / Solver Proof`). Horizontal overflow `0` (`scrollWidth/innerWidth = 390/390`), 3-verdict tally single-line (`290px` inside `342px`), brass Beat 3 dot on phone spine, and single-line symmetry on `Needed over 4 in 20` / `Your hand wins 3 in 20` (caught and fixed a 2-line `"20"` orphan from an earlier longer draft).
