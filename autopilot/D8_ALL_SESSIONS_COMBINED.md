# D8 ALL SESSIONS COMBINED (W-COMBINED; order 0745Z; Josh: "do we have combined #s now that we have all books by ny pm? like weekly DD/prfit?")

Generated 2026-12-01 12:40Z UTC by code/d8_combined/combine.py (reads finished engine sets only; queues and edits nothing; refreshed by cron every 2 h). Information only: no new runs.

# W-COMB6 (order 1930Z, Josh 25 Nov 19:14Z): ALL FOUR SESSIONS COMBINED AT 6 LOTS, THEN BEST LOTS PER SESSION

Refreshed 2026-12-01 12:40Z UTC by code/d8_combined/combine.py + combine6.py (cron every 2 h). Reporting only; every number is a whole-stack engine run at the stated lots (net of $4.84 per lot round trip); sessions are added by Globex trading date on ONE common trading-day calendar (union of the dates of every set on this block, zero-filled; weeks Monday-Sunday), so combined max DD / ulcer come from the true combined daily curve, not a sum of session drawdowns. Windows: L6M = 202605-202610 (lead), L3M = 202608-202610, 2023 (from 202304), 2024, 2025 (without 202511). Engine sets end at month 202610 (last trade date 20261030; November is not in them). Lots rule of the file: book lots = round-half-up(weight x session lots), min 1.

## PART 1: COMBINED AT 6 LOTS PER SESSION

### Lots per session and per book at 6

| session | picks as the file runs them | lots per book | books |
|---|---|---|---|
| Asia | STKd8da2eb47b + JT110 (4 books) | 6 / 6 / 6 / 6 | Lb0e6dfa3.BRF40_80, L385f4f2e.J502, L9c2622b0.BRP45, L4aaacdb2.BRP30 |
| London | STKd8w42lo + JT4 (3 books) | 6 / 3 / 2 (variant 6 / 3 / 1) | L19201dfc.BRF90_30, L12842dde.BRP45, L74274eca.BRF120_60 |
| NY AM | STKd8cd0279ff + JT91 (9 books) | 6 / 6 / 6 / 6 / 3 / 6 / 2 / 2 / 3 (variant 6 / 3 / 1: 6 / 6 / 6 / 6 / 3 / 6 / 1 / 1 / 3) | MF1..MF9 = L43f0cbfb, B7bfd33b7, Bf428c4a1, Le4fede95, Lf0346d55, L8cfda948, L4407508c, L39287638, L64390867 |
| NY PM | STKd8w42pm + JT19 (5 books) | 6 / 6 / 12 / 6 / 3 | L6d238076.BRF90_30, L8dff280f.BRP90, L4bdd521a.BRF80_40, L8e0bf58c.BRS8U, L52359bf4.BRP30 |

Honest note on the picks: London JT4 is GATE FAIL (prior-year bands RED / RED / RED; see LONDON_PRIMARY_FILE_SIZE.md) and NY AM JT91 has 2023 RED; NY PM JT19 is PROVISIONAL. Asia JT110 is the delivered Asia pick (bands RED / GREEN / AMBER). These are the picks the file runs today, shown as asked; the filter-first re-rank below replaces them when W-LAYERS2 posts it. The file's CURRENT lots (Asia 6, London 6, NY AM 4, NY PM 3 per the order) differ from 6 / 6 / 6 / 6: the second table row in part 2 shows that mix.

### AS THE FILE RUNS THEM (6 lots in every session)

| session | set | lots per book | data end (last trade date / last month with trades) |
|---|---|---|---|
| Asia | `TL3_SR_AS_STKd8da2eb47b_BF6J_BASE` | 6 / 6 / 6 / 6 | None / None |
| NY AM | `TL3_SR_NY_STKd8cd0279ff_FS632_PICKC` | 6 / 6 / 6 / 6 / 3 / 6 / 2 / 2 / 3 | None / None |
| London | `TL3_SR_LO_STKd8w42lo_FSlo6b_PICKC` | 6 / 3 / 2 (6b; the 6a variant 6 / 3 / 1 below) | None / None |
| NY PM | `TL3_SR_NP_STKd8w42pm_FSpm6_PICKC` | 6 / 6 / 12 / 6 / 3 | None / None |

Last 6 months (lead) and last 3 months: whole-stack dollars at the stated lots; max DD of the combined daily curve (not a sum of session drawdowns).

| row | L6M $/wk | max DD | ulcer | worst day | worst week | trades/day | L3M $/wk | max DD | ulcer | worst day | worst week | trades/day |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Asia | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY AM | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| London | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY PM | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| **COMBINED (four sessions, one daily curve)** | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

Prior years (not-a-disaster check): $ per week / max DD.

| row | 2023 | 2024 | 2025 (no 202511) |
|---|---|---|---|
| Asia | n/a | n/a | n/a |
| NY AM | n/a | n/a | n/a |
| London | n/a | n/a | n/a |
| NY PM | n/a | n/a | n/a |
| **COMBINED (four sessions, one daily curve)** | n/a | n/a | n/a |

### FILTER-FIRST PICKS (6 lots in every session)

PENDING: NY PM: BARE (no layer set): no combo passes / none beats bare inside the guard; London: BARE (no layer set): no combo passes / none beats bare inside the guard; NY AM: NEW pick c162 (6-lot run FSff6_PICKC); Asia: NEW pick c75 (6-lot run FSff6_PICKC). The table is added here on the next refresh once all four sessions' filter-first picks are known and their 6-lot runs have landed (non-bare picks need a 6-lot build: size_build.build(session, 6, pick=...)).

## PART 2: BEST LOTS PER SESSION (max income with least drawdown), engine run per session and size, every mix combined on the common calendar

Session base lots from {0, 2, 3, 4, 6, 8}; book lots = round-half-up(weight x session lots), min 1 (the file rule). Each cell is a whole-stack engine run of the pick at those lots (results are not linear in lots, nothing scaled by arithmetic). Picks as the file runs them: Asia JT110, London JT4, NY AM JT91, NY PM JT19 (static caps scaled by file lots / fit lots, the stack day-stop thresholds unchanged, as in the existing file-size runs). The size builder `code/d8_combined/size_build.py` reproduces the existing 6- and 3-lot sets exactly. Window L6M = 202605-202610 (lead), prior years are the not-a-disaster check.

### Cell inventory (session size runs landed, 42 of 42 months)

| session | 0 | 2 | 3 | 4 | 6 | 8 |
|---|---|---|---|---|---|---|
| Asia | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| NY AM | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| London | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| NY PM | off | PENDING | PENDING | PENDING | PENDING | PENDING |

Per-session sizes alone (whole-stack engine runs, pick as the file runs it; L6M $/wk / max DD / ulcer; L3M $/wk / max DD; 2023, 2024, 2025 $/wk / max DD):

| session | base lots | book lots | L6M | L3M | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|---|---|

Mixes combined: 0 of 1295 (a mix needs all its session-size runs landed). Order of sessions in a mix: Asia / London / NY AM / NY PM; 0 = session off. 

No mixes complete yet.

## PART 2 on the FILTER-FIRST PICKS: NY PM = primary five-book STKd8w42pm BARE

Picks: Asia 4-book JT275 (STC-free), London STKd8w42lo BARE, NY AM nine JT162, NY PM = primary five-book STKd8w42pm BARE. Same method as Part 2 above: one engine run per session and size (book lots = round-half-up(weight x base), min 1), every mix combined on one calendar, L6M lead, prior years as the not-a-disaster check. Asia and NY AM at base 2/3/4 use the pick with caps scaled by file lots / fit lots (as FSff*). 

### Cell inventory (session size runs landed, 42 of 42 months)

| session | 0 | 2 | 3 | 4 | 6 | 8 |
|---|---|---|---|---|---|---|
| Asia | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| NY AM | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| London | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| NY PM | off | PENDING | PENDING | PENDING | PENDING | PENDING |

Per-session sizes alone (whole-stack engine runs, pick as the file runs it; L6M $/wk / max DD / ulcer; L3M $/wk / max DD; 2023, 2024, 2025 $/wk / max DD):

| session | base lots | book lots | L6M | L3M | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|---|---|

Mixes combined: 0 of 1295 (a mix needs all its session-size runs landed). Order of sessions in a mix: Asia / London / NY AM / NY PM; 0 = session off. 

No mixes complete yet.

## PART 2 on the FILTER-FIRST PICKS: NY PM = delivered four STKd893133bd8 + JT241 (STC-free), second NY PM row

Picks: Asia 4-book JT275 (STC-free), London STKd8w42lo BARE, NY AM nine JT162, NY PM = delivered four STKd893133bd8 + JT241 (STC-free), second NY PM row. Same method as Part 2 above: one engine run per session and size (book lots = round-half-up(weight x base), min 1), every mix combined on one calendar, L6M lead, prior years as the not-a-disaster check. Asia and NY AM at base 2/3/4 use the pick with caps scaled by file lots / fit lots (as FSff*). 

### Cell inventory (session size runs landed, 42 of 42 months)

| session | 0 | 2 | 3 | 4 | 6 | 8 |
|---|---|---|---|---|---|---|
| Asia | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| NY AM | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| London | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| NY PM | off | PENDING | PENDING | PENDING | PENDING | PENDING |

Per-session sizes alone (whole-stack engine runs, pick as the file runs it; L6M $/wk / max DD / ulcer; L3M $/wk / max DD; 2023, 2024, 2025 $/wk / max DD):

| session | base lots | book lots | L6M | L3M | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|---|---|

Mixes combined: 0 of 1295 (a mix needs all its session-size runs landed). Order of sessions in a mix: Asia / London / NY AM / NY PM; 0 = session off. 

No mixes complete yet.

## PART 2 on the FILTER-FIRST PICKS: London = LO-CRUDE alone (single book L19201dfc.BRF90_30, CL cross-market trigger, bare; what the file runs now) with NY PM = delivered four JT241

Picks: Asia 4-book JT275 (STC-free), London LO-CRUDE (L19201dfc, bare), NY AM nine JT162, London = LO-CRUDE alone (single book L19201dfc.BRF90_30, CL cross-market trigger, bare; what the file runs now) with NY PM = delivered four JT241. Same method as Part 2 above: one engine run per session and size (book lots = round-half-up(weight x base), min 1), every mix combined on one calendar, L6M lead, prior years as the not-a-disaster check. Asia and NY AM at base 2/3/4 use the pick with caps scaled by file lots / fit lots (as FSff*). 

### Cell inventory (session size runs landed, 42 of 42 months)

| session | 0 | 2 | 3 | 4 | 6 | 8 |
|---|---|---|---|---|---|---|
| Asia | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| NY AM | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| London | off | PENDING | PENDING | PENDING | PENDING | PENDING |
| NY PM | off | PENDING | PENDING | PENDING | PENDING | PENDING |

Per-session sizes alone (whole-stack engine runs, pick as the file runs it; L6M $/wk / max DD / ulcer; L3M $/wk / max DD; 2023, 2024, 2025 $/wk / max DD):

| session | base lots | book lots | L6M | L3M | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|---|---|

Mixes combined: 0 of 1295 (a mix needs all its session-size runs landed). Order of sessions in a mix: Asia / London / NY AM / NY PM; 0 = session off. 

No mixes complete yet.


_COMB6 block built in 0 s._

---

**Basis.** Every D8 row is TRULY BARE (R0): trigger + own bracket + scheduled session-end exit, no D7 account layers, no stack rules, no sizer, no zones/TH; 1 lot per book, dollars NET of $4.84 per lot round trip. Daily P&L is by Globex trading date; all series are put on ONE common trading-day calendar (union of every series' trading dates in the window, zero-filled), weeks are Monday-Sunday. $ per week = mean weekly P&L; ulcer = root-mean-square of the daily drawdown from the running peak; max DD = worst peak-to-trough on the daily cumulative; trades per day = trades per common trading day. Windows: L6M = 202605-202610, L3M = 202608-202610, prior years 2023 (from 202304), 2024, 2025 (without 202511).

**Data end (per series, last trade date):** Asia D8 None; Asia D7 None; NY AM D8 None; NY AM D7 None; London D8 None; London D7 None; NY PM D8 None; NY PM D7 None. The engine sets run to month 202610 (the November tape hole 11-02..04 and later days are not in them); the newest live-week data (td 20261113) is NOT in these series.

**How each D8 session stack is built here (all truly bare, 1 lot per book):** Asia = the bare run of the pinned 5-book stack `TL3_SR_AS_STKd8106b26ef_BF1_BASE` (Lb0e6dfa3.BRF40_80, L385f4f2e.J502, L92a90948, L6b373671.BRP60, L578701ed.BRF30_90). NY AM = bare run of `TL3_SR_NY_STKd8b76ecd35_BF1_BASE` (L8cfda948, Lf0346d55, L7cc56d99, Lbb254083, L8f11883e). London = the single book L19201dfc.BRF90_30 (`TL3_ALN_LO_L19201dfc_R0BRF90_30`, R0 base; recent-basis FINAL on the complete pool; exits pending). NY PM = the 4-book FINAL (L52359bf4.BRP30, L8e0bf58c.BRS8U, L4bdd521a.BRF80_40, L2c6916a5.BRP60), bare stack run `TL3_SR_NP_STKd893133bd8_BF1_BASE` (stack identity STKd893133bd8; it equals the sum of the four members' own bare R0 sets, as books do not interact when bare). BARE D7 = the bare D7 stack of that session at 1 lot per book: Asia A7+H7+K7+P7+U7 `TL3_ALN_AS_STKLIVE_BARE`, NY AM `TL3_ALN_NY_STKLIVE_BARE`, London `TL3_ALN_LO_STKLIVE_BARE`, NY PM = K7 alone `TL3_ALN_NP_STKLIVE_BARER0` (see BARE_D7_YARDSTICK.md).

## 2-LOT REFRESH: combined profit and drawdown as tonight's D8 file runs (2 lots per book, plain 2-lot dollars)

Refreshed 2026-12-01 12:40Z UTC by combine.py (cron every 2 h; re-resolves the NY PM pick each run). Directive: DIRECTIVE_COMBINED_REFRESH_20261123_2010Z.md. Reporting only.

**NY PM = `TL3_SR_NP_STKd893133bd8_BF2_JT9`, which contains the cancel-tape STC cut on 2 books: NOT RUNNABLE IN THE FILE.** The STC-free pick (TL3_SR_NP_STKd893133bd8_BF2_JT201..280, W-LAYERS2, rank 0.002) has not landed as a verdict (verdict page names TL3_SR_NP_STKd893133bd8_BF2_JT209 but its months are not all landed); this section re-runs on the cron and switches by itself when a verdict page names an STC-free JTxxx whose 42 months are all DONE. Until then the all-four row is a preview, not the file.

Merged run = the four daily series added by trading date on one common calendar (true combined drawdown, not a sum of session drawdowns). Asia = BF2_JT19, NY AM = BF2_JT68, London = L19201dfc bare (BF2_BASE), NY PM as above. Dollars net of $4.84 per lot round trip, 2 lots per book, whole-stack plain 2-lot dollars (what the NinjaTrader panel shows with 2 in the lots field). Columns: $ per week = mean Monday-Sunday week; max DD = worst peak-to-trough of the daily cumulative; worst wk; worst day; ulcer = RMS daily drawdown.

**Series end (last trade date in the sets used):** Asia None; NY AM None; London None; NY PM None; bare Asia None; bare NY AM None; bare NY PM None. Engine sets stop at month 202610; November and the live weeks are NOT in them. Base: landed series only.

### L6M (202605-202610) with L3M (202608-202610) beside

| row | L6M $/wk | max DD | worst wk | worst day | ulcer | L3M $/wk | max DD | worst wk | worst day | ulcer |
|---|---|---|---|---|---|---|---|---|---|---|
| Asia alone (BF2_JT19) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY AM alone (BF2_JT68) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| London alone (bare) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY PM alone (JT9) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| **ALL FOUR, as tonight's file runs (merged run)** | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| reference only: all four truly BARE at 2 lots | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY PM, all four sessions WITHOUT L8e0bf58c | not computable from landed series (see below) | | | | | | | | | |

### 2023

| row | $/wk | max DD | worst wk | worst day | ulcer |
|---|---|---|---|---|---|
| Asia alone (BF2_JT19) | n/a | n/a | n/a | n/a | n/a |
| NY AM alone (BF2_JT68) | n/a | n/a | n/a | n/a | n/a |
| London alone (bare) | n/a | n/a | n/a | n/a | n/a |
| NY PM alone (JT9) | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | n/a | n/a | n/a | n/a | n/a |
| **ALL FOUR, as tonight's file runs (merged run)** | n/a | n/a | n/a | n/a | n/a |
| reference only: all four truly BARE at 2 lots | n/a | n/a | n/a | n/a | n/a |
| NY PM, all four sessions WITHOUT L8e0bf58c | not computable from landed series | | | | |

### 2024

| row | $/wk | max DD | worst wk | worst day | ulcer |
|---|---|---|---|---|---|
| Asia alone (BF2_JT19) | n/a | n/a | n/a | n/a | n/a |
| NY AM alone (BF2_JT68) | n/a | n/a | n/a | n/a | n/a |
| London alone (bare) | n/a | n/a | n/a | n/a | n/a |
| NY PM alone (JT9) | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | n/a | n/a | n/a | n/a | n/a |
| **ALL FOUR, as tonight's file runs (merged run)** | n/a | n/a | n/a | n/a | n/a |
| reference only: all four truly BARE at 2 lots | n/a | n/a | n/a | n/a | n/a |
| NY PM, all four sessions WITHOUT L8e0bf58c | not computable from landed series | | | | |

### 2025 (without 202511)

| row | $/wk | max DD | worst wk | worst day | ulcer |
|---|---|---|---|---|---|
| Asia alone (BF2_JT19) | n/a | n/a | n/a | n/a | n/a |
| NY AM alone (BF2_JT68) | n/a | n/a | n/a | n/a | n/a |
| London alone (bare) | n/a | n/a | n/a | n/a | n/a |
| NY PM alone (JT9) | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | n/a | n/a | n/a | n/a | n/a |
| **ALL FOUR, as tonight's file runs (merged run)** | n/a | n/a | n/a | n/a | n/a |
| reference only: all four truly BARE at 2 lots | n/a | n/a | n/a | n/a | n/a |
| NY PM, all four sessions WITHOUT L8e0bf58c | not computable from landed series | | | | |

### the 42 months (202304-202610)

| row | $/wk | max DD | worst wk | worst day | ulcer |
|---|---|---|---|---|---|
| Asia alone (BF2_JT19) | n/a | n/a | n/a | n/a | n/a |
| NY AM alone (BF2_JT68) | n/a | n/a | n/a | n/a | n/a |
| London alone (bare) | n/a | n/a | n/a | n/a | n/a |
| NY PM alone (JT9) | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | n/a | n/a | n/a | n/a | n/a |
| **ALL FOUR, as tonight's file runs (merged run)** | n/a | n/a | n/a | n/a | n/a |
| reference only: all four truly BARE at 2 lots | n/a | n/a | n/a | n/a | n/a |
| NY PM, all four sessions WITHOUT L8e0bf58c | not computable from landed series | | | | |

**NY PM "without L8e0bf58c" row: NOT BUILT.** The NY PM file tonight runs 3 books (L52359bf4, L4bdd521a, L2c6916a5; L8e0bf58c coded but OFF). The merged 2-lot sets (BF2_BASE, BF2_JT*) are whole-stack runs of all 4 books with stack rules and sizer acting across books, so L8e0bf58c cannot be subtracted, and the per-book bare 2-lot sets (TL3_ALN_NP_<book>_R0*_BF2S) have only 1 of 42 months landed. NEW ENGINE ROWS NEEDED, NOT QUEUED: 42 month-rows for the 3-book stack at the chosen pick (one set x 42 months, after the STC-free pick is named), plus 42 more for its bare 3-book reference (84 total). ETA once leased: at the current fleet rate of about 1,100 JT2xx rows per hour that is about 5 minutes of fleet throughput; wall time is set by when the rows are leased (needs an explicit order).

---

## Headline (last 6 months, 1 lot per book, truly bare, net of $4.84 per lot)

- Reading: in the last 6 months the combined bare D8 book had few losing weeks (see section 2); over all 42 months the whole history is much rougher (max DD and worst week in the all-months table). Bare D7 at the same 1 lot per book is far weaker and rougher on every window. Every window shorter than the whole history is a recent-conditions view.

## AS THE D8 FILE RUNS AT 2 LOTS PER BOOK (fitted picks where they exist; whole-stack dollars at 2 lots per book, NOT per lot)

Josh (order 1725Z): "i want the numbers with the fittings - not bare - so i have an idea". Each row states its basis. **Asia** = the 5-book stack with its 2-lot joint pick `TL3_SR_AS_STKd8106b26ef_BF2_JT19`; **NY AM** = the 5-book stack with its 2-lot joint pick `TL3_SR_NY_STKd8b76ecd35_BF2_JT68`; **London** = L19201dfc BARE at 2 lots (`TL3_SR_LO_L19201dfc_R0BRF90_30_BF2_BASE`; London's fitted pick is not used here, not yet delivered); **NY PM** = the 4-book FINAL BARE at 2 lots (`TL3_SR_NP_STKd893133bd8_BF2_BASE`; a real 2-lot bare run exists, so no 1 lot x 2 stand-in is needed). Bare D8 rows are shown beside the fitted ones; bare D7 is NOT on this table (never fitted D8 beside bare D7).

**Status of each fitted pick (read before the numbers):**
- **Asia 2-lot pick TL3_SR_AS_STKd8106b26ef_BF2_JT19**: label WEAK-BUT-POSITIVE / BEST-AVAILABLE-NOT-PROVEN. Rolling walk-forward vs bare 0.850 over 80 periods (floor 0.58, passes); fixed-pick persistence 0.817; year bands vs bare (equal-risk $/wk) RED / RED / RED; search-aware null FAILED (on the 5-book stack's 1-lot screen the real pick beats 3 of 5 null draws; gate 4 of 5). 29 of 30 date-shift controls (shown, not a gate).
- **NY AM 2-lot pick TL3_SR_NY_STKd8b76ecd35_BF2_JT68**: walk-forward vs bare 0.838 over 80 periods (passes); persistence 0.914; year bands vs bare RED / GREEN / GREEN; null PENDING (not yet run); not yet labelled proven.
- **London** and **NY PM** rows are BARE (no delivered pick; London's and NY PM's null and fit picks are pending).
- **Asia on the 4-lot pick's settings (BF4_JT1, the NinjaTrader file's Asia defaults) run at 2 lots: NO such set exists.** The joint stage builds its levels per lot basis, so none of the 80 combos of the 2-lot joint carries the 4-lot pick's settings (checked on the joint state files). No new run under this item.

### last 6 months (2 lots per book, whole-stack dollars)

| row | basis | $/wk | max DD | worst wk | worst day | losing wks | ulcer |
|---|---|---|---|---|---|---|---|
| all four, as the D8 file runs (Asia FITTED + NY AM FITTED + London bare + NY PM bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM + London (Asia FITTED + NY AM FITTED + London bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM only (both FITTED) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia FITTED (BF2_JT19) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| NY AM FITTED (BF2_JT68) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| London bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| NY PM bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: all four, ALL BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia + NY AM, both BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: NY AM BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |

### last 3 months (2 lots per book, whole-stack dollars)

| row | basis | $/wk | max DD | worst wk | worst day | losing wks | ulcer |
|---|---|---|---|---|---|---|---|
| all four, as the D8 file runs (Asia FITTED + NY AM FITTED + London bare + NY PM bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM + London (Asia FITTED + NY AM FITTED + London bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM only (both FITTED) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia FITTED (BF2_JT19) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| NY AM FITTED (BF2_JT68) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| London bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| NY PM bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: all four, ALL BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia + NY AM, both BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: NY AM BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |

### 2023 (2 lots per book, whole-stack dollars)

| row | basis | $/wk | max DD | worst wk | worst day | losing wks | ulcer |
|---|---|---|---|---|---|---|---|
| all four, as the D8 file runs (Asia FITTED + NY AM FITTED + London bare + NY PM bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM + London (Asia FITTED + NY AM FITTED + London bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM only (both FITTED) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia FITTED (BF2_JT19) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| NY AM FITTED (BF2_JT68) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| London bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| NY PM bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: all four, ALL BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia + NY AM, both BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: NY AM BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |

### 2024 (2 lots per book, whole-stack dollars)

| row | basis | $/wk | max DD | worst wk | worst day | losing wks | ulcer |
|---|---|---|---|---|---|---|---|
| all four, as the D8 file runs (Asia FITTED + NY AM FITTED + London bare + NY PM bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM + London (Asia FITTED + NY AM FITTED + London bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM only (both FITTED) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia FITTED (BF2_JT19) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| NY AM FITTED (BF2_JT68) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| London bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| NY PM bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: all four, ALL BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia + NY AM, both BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: NY AM BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |

### 2025 (2 lots per book, whole-stack dollars)

| row | basis | $/wk | max DD | worst wk | worst day | losing wks | ulcer |
|---|---|---|---|---|---|---|---|
| all four, as the D8 file runs (Asia FITTED + NY AM FITTED + London bare + NY PM bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM + London (Asia FITTED + NY AM FITTED + London bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM only (both FITTED) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia FITTED (BF2_JT19) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| NY AM FITTED (BF2_JT68) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| London bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| NY PM bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: all four, ALL BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia + NY AM, both BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: NY AM BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |

### all 42 months (2 lots per book, whole-stack dollars)

| row | basis | $/wk | max DD | worst wk | worst day | losing wks | ulcer |
|---|---|---|---|---|---|---|---|
| all four, as the D8 file runs (Asia FITTED + NY AM FITTED + London bare + NY PM bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM + London (Asia FITTED + NY AM FITTED + London bare) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia + NY AM only (both FITTED) | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| Asia FITTED (BF2_JT19) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| NY AM FITTED (BF2_JT68) alone | fitted + bare mix | n/a (series not complete for this window) | | | | | |
| London bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| NY PM bare alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: all four, ALL BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia + NY AM, both BARE at 2 lots | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: Asia BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |
| reference: NY AM BARE alone | bare (R0) | n/a (series not complete for this window) | | | | | |

Reading guide: the first row is what the D8 file runs at 2 lots per book if Asia and NY AM carry their joint picks and London and NY PM run bare; the "reference" rows are the same books bare, so the cost or gain of the fittings is the difference. Prior-year and all-month rows show how the picks behave outside the last 6 months (the Asia pick is RED there).

## 1. The four session stacks, bare D8 beside bare D7 (1 lot per book)

Columns: $/wk | ulcer | max DD | worst week | worst day | losing weeks | trades per day.

### L6M (0 trading days)

| session | basis | $/wk | ulcer | max DD | worst wk | worst day | losing wks | trades/day |
|---|---|---|---|---|---|---|---|---|
| Asia | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY AM | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY AM | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| London | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| London | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY PM | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY PM | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

### L3M (0 trading days)

| session | basis | $/wk | ulcer | max DD | worst wk | worst day | losing wks | trades/day |
|---|---|---|---|---|---|---|---|---|
| Asia | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY AM | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY AM | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| London | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| London | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY PM | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| NY PM | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

### Prior years ($ per week / max DD)

| session | basis | 2023 | 2024 | 2025 | all 42 months ($/wk / ulcer / max DD) |
|---|---|---|---|---|---|
| Asia | bare D8 | n/a | n/a | n/a | n/a |
| Asia | bare D7 | n/a | n/a | n/a | n/a |
| NY AM | bare D8 | n/a | n/a | n/a | n/a |
| NY AM | bare D7 | n/a | n/a | n/a | n/a |
| London | bare D8 | n/a | n/a | n/a | n/a |
| London | bare D7 | n/a | n/a | n/a | n/a |
| NY PM | bare D8 | n/a | n/a | n/a | n/a |
| NY PM | bare D7 | n/a | n/a | n/a | n/a |

## 2. The COMBINED book (four daily series added by trading date, 1 lot per book)

### L6M

| combination | basis | $/wk | ulcer | max DD | worst wk | worst day | losing wks | trades/day |
|---|---|---|---|---|---|---|---|---|
| Asia + NY AM (launch set) | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

### L3M

| combination | basis | $/wk | ulcer | max DD | worst wk | worst day | losing wks | trades/day |
|---|---|---|---|---|---|---|---|---|
| Asia + NY AM (launch set) | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare D8 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare D7 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

### Combined, prior years ($ per week / max DD) and all 42 months

| combination | basis | 2023 | 2024 | 2025 | all 42 months ($/wk / ulcer / max DD / worst wk) |
|---|---|---|---|---|---|
| Asia + NY AM (launch set) | bare D8 | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | bare D7 | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare D8 | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare D7 | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare D8 | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare D7 | n/a | n/a | n/a | n/a |

## 3. The same at 2 and 4 lots per book (bare D8 only; size-dependent fills, so NOT 1-lot x N)

Only sessions whose bare run at that size is on disk are shown. Asia and NY AM: full history. London and NY PM: bare runs at 2 and 4 lots are on disk for all 42 months (from their bare all-layers fits). "per lot" = raw / lots per book.

## 4. Yardstick at equal risk: bare D7 scaled to the bare D8 combined max drawdown (last 6 months, 1 lot)

One factor k per row scales the whole bare D7 combination so its L6M max DD equals the bare D8 one (a linear stand-in; fills are not linear, so read it as the approved yardstick, not a tradable size). Bare D8 next to bare D7 only.

| combination | bare D8 $/wk | bare D8 max DD | bare D7 $/wk | bare D7 max DD | k | bare D7 x k: $/wk | bare D7 x k: worst wk | bare D8 worst wk |
|---|---|---|---|---|---|---|---|---|
| Asia | n/a | | | | | | | |
| NY AM | n/a | | | | | | | |
| London | n/a | | | | | | | |
| NY PM | n/a | | | | | | | |
| Asia + NY AM (launch set) | n/a | | | | | | | |
| Asia + NY AM + London | n/a | | | | | | | |
| all four (Asia + NY AM + London + NY PM) | n/a | | | | | | | |

## 5. FITTED where available (Asia all-layers joint pick; every other session is still the bare row)

Status of each fitted series: **Asia 5-book**: best joint pick of the truly bare all-layers fit (1 lot `TL3_SR_AS_STKd8106b26ef_BF1_JT57`, 2 lots `TL3_SR_AS_STKd8106b26ef_BF2_JT19`, 4 lots `TL3_SR_AS_STKd8106b26ef_BF4_JT1`; keys in D8_LAYER_KEYS.md / D8_LAYER_DEFAULTS_ASIA.md): label WEAK-BUT-POSITIVE / BEST-AVAILABLE-NOT-PROVEN: walk-forward vs bare 0.60 / 0.85 / 0.91 at 1 / 2 / 4 lots, year bands vs bare RED/RED/RED, search-aware null FAILED (beats 3 of 5 draws, gate 4), 29 of 30 date-shift controls. **NY AM / London / NY PM**: no fitted series yet (NY AM joint, London fit and the NY PM fit are queued or running): their rows below are the BARE rows. The fitted pick is the weak option; the tested-and-proven state is bare (layers OFF).

### L6M: fitted Asia + bare others (1 lot per book)

| combination | basis | $/wk | ulcer | max DD | worst wk | worst day | losing wks | trades/day |
|---|---|---|---|---|---|---|---|---|
| Asia alone | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia alone | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

### L3M: fitted Asia + bare others (1 lot per book)

| combination | basis | $/wk | ulcer | max DD | worst wk | worst day | losing wks | trades/day |
|---|---|---|---|---|---|---|---|---|
| Asia alone | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia alone | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

### ALL: fitted Asia + bare others (1 lot per book)

| combination | basis | $/wk | ulcer | max DD | worst wk | worst day | losing wks | trades/day |
|---|---|---|---|---|---|---|---|---|
| Asia alone | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia alone | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM (launch set) | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Asia + NY AM + London | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | bare (R0) | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| all four (Asia + NY AM + London + NY PM) | Asia FITTED (BF1 joint pick) + bare others | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

Fitted at 2 and 4 lots per book (Asia alone, last 6 months, truly bare vs joint pick):

| lots | basis | $/wk | ulcer | max DD | worst wk | worst day | losing wks | trades/day |
|---|---|---|---|---|---|---|---|---|
| 2 | bare | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| 2 | FITTED JT19 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| 4 | bare | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| 4 | FITTED JT1 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

## 6. Caveats (one line each)

- DATA END: these series stop at month 202610 (last trade dates listed at the top); the live week td 20261113 and later days are not in the engine sets.
- LONDON: single book, recent-basis FINAL on the complete pool; its exit verdict and the all-layers fit pick are pending (the bare 2- and 4-lot runs are on disk).
- NY PM: the 4-book FINAL is the stack identity STKd893133bd8 (bare stack runs at 1, 2 and 4 lots); its exit verdict and fitted pick are pending; here it is bare.
- R0 vs R1: every D8 row here is truly bare R0; the stack searches' own FINAL pages (ALL_NEW_STACK_*) carry today's D7 account layers (R1) and are NOT these numbers.
- BARE D7 is built from the same raw trigger calls as the D8 books with the live layers removed (1 lot per book, plain 60/60 brackets, O7 40/90); NY PM D7 is K7 alone; compare bare with bare only.
- NO FITTED D7 beside bare D8 and no fitted D8 beside bare D7 anywhere on this page; section 5 compares the fitted Asia row only with the bare D8 rows.
- ALL-MONTHS NOTE: the fitted Asia pick looks worse than bare over all 42 months (higher ulcer and lower $/wk in the all-months table), which is the RED prior-year band of its fit page; it is a recent-window improvement only.
- FILLS: 2- and 4-lot series are real engine runs (size-dependent fills), not multiples of the 1-lot series.
- NEW BOOKS IN THE LIVE FILE: the Asia stack is the first one live; no live P&L is in this page.

_Generated in 0 s._
