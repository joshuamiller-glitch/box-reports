*** STALE-CHECK BANNER (EX-LON, 12 Dec ~04:20Z): numbers and rules below are the OLD derivation and are SUPERSEDED where they differ from the final recipe in AL_BUILD_SPEC.md (top block) / AL_ONE_PAGE_FOR_JOSH.md: S3 (8k smaller next entry) is STRUCK; the first clip with floor is WITHDRAWN (exact engine: drawdown 1.5-2.4 x the flat cap); the AS-PNF base was stop-only (live is a take rule, arm ~24 / exit best-5, INFERRED); LO-BOND is 120/60 live; the clip definition (two completed 1-minute bars, > R/2, x0.5) is UNCONFIRMED vs live v157; the clip list is KO-FIB, KO-RVWB, AS-RSI, AS-FADE and the T1 list (-R/2) LO-BOND, KO-RVWB, AS-RSI, LO-CRUDE (not 'all books'); the CURRENT install bundle is bundle_v005b_small (20,390,827 bytes, 114 files, SHA-256 of SHA256SUMS 402e2e8b96a5969a1b1826caa8e0c392e1a8293a09d4e4b6845768372479c84d; v005 and the 03:34Z line are superseded), not bundle_v003 (46/42 inputs). ***

**FIRST-CLIP WITH FLOOR: NOT CONFIRMED in the exact engine (EX-GATE 03:46Z): drawdown 1.5-2.4 x the flat cap (Asia 191 vs 115, London 267 vs 113 on the selection history). My chain claim 'cheaper per dollar of largest loss' is WITHDRAWN: re-run with floor fill slippage on my chain (ten books, 12 months, cap 10k): flat cap max DD 680k, worst day -148.2k, full-stop$ -18.1M, income +3,647k; first clip floor fill 0 pt: max DD 699k, worst day -159.2k, full-stop$ -21.7M, income +4,382k; -1 pt: 741k / -162.9k / -22.1M / +3,962k; -2 pt: 794k / -166.6k / -22.5M / +3,543k; -3 pt: 846k / -170.4k / -22.9M / +3,124k. IT IS NOT BETTER THAN THE FLAT CAP ON DRAWDOWN, WORST DAY OR FULL STOPS EVEN AT A PERFECT FLOOR FILL; its only edge is income, which flips below the flat cap at about -2 points. Do not use it.**

# PLAIN RULES SPEC (EX-LON, Sat 12 Dec; research only): the rules that carry the gain without a model, exact, for the relay

All results are TAPE / chain-level (not the exact engine) on my ten Asia / London books, Dec 2025 - Nov 2026 (6,103 trades, one position per book, bare bracket T / R), and LIVE = the 189 live Asia / London rows 23 Nov - 11 Dec (live lots). Units are the book's own: R = the book's stop in points, T = its target in points, 1 point = 20 USD per lot, round turn 0.242 pt per lot. Nothing here changes the execution server, a chart, a key, spend or data.

## (a) THE DOLLAR CAP (plain rule; the action alone carries it)
cap_lots = max(1, floor(CAP / (R x 20))). Entry lots = min(plan lots, cap_lots), where plan lots = the lots the book would trade after the sizer and any half clip. CAP = 10,000 or 15,000 (Josh's choice).
Evidence (tape, ten books, 12 months, base lots): none: largest loss -43.3k, full-stop$ -28.6M, worst day -264k, income 100 percent; 15k: -14.5k, -23.1M, -199k, 73 percent; 10k: -10.0k, -18.1M, -148k, 56 percent; 7.5k: -7.3k, -14.4M, -110k, 46 percent; 5k: -4.8k, -10.2M, -73k, 32 percent. Half years: the worst-day gain at 10k is -326k -> -192k, -141k -> -97k, -195k -> -133k, -264k -> -148k (2025H1 ... 2026H2), same sign every half. NY (19 NY books, NMD03 at 16 lots): 10k: largest loss -32.5k -> -9.8k, worst day -189k -> -78k, income 63 percent.
FIRST-CLIP FORM (cheaper per dollar of largest loss: 63k of income per 1k removed vs 85k flat): if plan lots > cap_lots: first clip = cap_lots (as tested; the half-of-plan alternative `min(plan / 2, cap_lots)` was NOT tested); the rest (plan - first clip) is added at the FIRST print with open profit >= T/6 ("on proof"), halved if another book of the session holds the same side; after the add the stop moves to the level where the whole position's loss equals the first clip's full-stop dollars. If plan <= cap_lots the entry is the plan, unchanged. Result at 10k: largest loss -10.0k, full-stop$ -21.7M, worst day -159k, run -148k, income 68 percent (flat 10k: -18.1M, -148k, -143k, 56 percent).
Group cap (open same-side full-stop dollars per session <= 10k / 15k / 25k) is the strongest on worst day (-92k at 10k) and the dearest (157-179k income per 1k removed): not part of the plain list.

## (b) THE HALF FIRST CLIP, WITH OR WITHOUT THE f SCORE
Plain rule: first clip = round(plan x 0.5), at least 1 lot; multiplies the sizer lots (never replaces the sizer). Tested forms on top of CAP 10k (tape; "(x)" vs cap alone): 
| form | full-stop$ | worst day | losing run | income |
|---|---|---|---|---|
| half clip on EVERY entry of every book | +4.78M | +28.6k | +33.3k | -830k |
| half clip on every MX16 (KO-FIB) entry | +2.47M | +15.2k | +16.9k | -196k |
| F model f >= 0.25 (flags 12.6 percent of entries, 94 percent of them MX16) | +2.23M | +29.8k | +16.9k | -109k |
| F model f >= 0.35 (8.0 percent, 99 percent MX16) | +1.48M | +6.6k | 0 | -179k |
| random 57 percent of MX16 entries at half (12 seeds, the rate of f >= 0.35) | +1.42M | +8.9k | +10.6k | -135k |
| random 85 percent of MX16 at half (rate of f >= 0.25) | +2.08M | +15.9k | +15.2k | -188k |
LIVE (189 rows, live lots, CAP 10k): half clip on every entry: full-stop$ +114k, worst day +3.8k, run +10.4k, income -26k; half clip on every KO-FIB entry: +49k, -7.5k, 0, -22k; F at 0.25 (29 flags, 7 of them +120 winners): +41k, -7.5k, 0, -29k; F at 0.35 (3 flags): +7k, 0, 0, +7k.
VERDICT: the f score is a KO-FIB (MX16) flag: it has no selectivity beyond the clip size at f >= 0.35 (beats random-within-MX16 on full-stop$ 10 of 12, on worst day 2 of 12, on run 0 of 12), and at 0.25 a modest one (worst day 11 of 12, income 10 of 12, run 5 of 12). Same finding as EX-GATE in NY AM: the clip carries it. The strongest plain form is the constant half clip on every entry (price: 23 percent of the capped income; live price 26k for +114k of full-stop dollars). A book-specific clip (MX16 only) is a per-book rule and is NOT proposed.

## (c) SELL HALF AT A THIRD OF THE STOP AGAINST (plain trigger; replaces the a_rest_worse band)
Once per trade, at the first print (tested on the 30-s decision grid, 30 s on) where open profit <= -R/3 (long: price <= entry - R/3; short: price >= entry + R/3): sell floor(N / 2) lots at market (N >= 2, never all). N = 1: pull the stop to (the price at that print) - R/4 in the trade's favour (never looser than the original stop). The rest keeps the stop and the target.
Evidence (tape, on top of CAP 10k, acts on 47 percent of trades): full-stop$ +3.23M, worst day +29.4k, losing run +20.3k, income -589k; the a >= 0.70 model band: +2.82M, +24.3k, +14.0k, -300k (acts on 35 percent), random trades and seconds at its rate: +2.81M, +28.2k, +26.3k, -65k. LIVE (hold-out grid): the rule: full-stop$ +50k, worst day +2.4k, run +5.6k, income +9k (the model band: +50k, -3.0k, +3.4k, -17k). The "only if not under water" alternative is moot (it turns the band into the cap + half clip: acts on 2.7 percent of trades). Untested: print-level triggering (the test is the 30-s grid), partial fills.

## (d) ORDER OF OPERATIONS AND PER-BOOK TABLE
At the signal: (1) SD stand-down gate (SHADOW ONLY in v1: log the skip); (2) plan lots = the book's lots x sizer; (3) dollar cap (a): lots = min(plan, cap_lots) (first-clip form: first clip = cap_lots and the add at T/6); (4) half first clip (b) if adopted: lots = max(1, round(lots / 2)) (CAP THEN HALF is the order of every tape table; the earlier live table used half then cap and is weaker on largest loss: -6.7k vs -3.4k, see MORNING.md); (5) fill. In the trade: (6) the add on proof at T/6 (first-clip form only); (7) sell half at -R/3 (c) if adopted; (8) the book's own stop / target / exits unchanged.
| my book | live tag | R (stop pts) | T (target pts) | plan lots (my tape) | live base lots (public file) | M (checklist minutes) | full stop at base lots |
|---|---|---|---|---|---|---|---|
| MX16 | KO-FIB | 30 | 120 | 18 | 24 | 35 | 10.8k (14.4k live base) |
| N0122 | KO-FADE | 60 | 120 | 6 | 8 | 60 | 7.2k |
| V3B16 | KO-V3B16 | 60 | 60 | 12 | 12 | 64 | 14.4k |
| ASRSI | AS-RSI | 60 | 60 | 18 | 6 | 48 | 21.6k (7.2k live base) |
| ASPNF | AS-PNF | 45 | 45 nominal (no target order) | 18 | 6 | 41 | 16.2k (5.4k live base) |
| ASFADE | AS-FADE | 45 | 45 | 3 | 3 | 43 | 2.7k |
| RDO6 | KO-RVWB | 60 | 60 | 18 | 18 | 35 | 21.6k |
| LOCRUDE | LO-CRUDE | 90 | 30 | 24 | 24 | 31 | 43.2k |
| LOBOND | LO-BOND | 120 | 60 | 2 | 2 | 78 | 4.8k |
| LNB09 | kolnb09 | 60 | 40 | 6 | 2 | 36 | 7.2k (2.4k live base) |
Live lots are the base lots times the sizer (0.50 on 64 percent of rows, 1.00 on 30 percent). The tape results use MY plan lots; scale the dollar columns, not the shape, to the live base.

## (e) THE DAY-STATE HALF SIZE (W-OPS: after the day's closed result >= +50k, entries at half size)
Definition requested from W-OPS in MORNING.md (which results count, from what clock, rounding, which books, stacking with the sizer). Not written here until it is given; I have not tested it.


CORRECTION (12 Dec late): the random-control numbers quoted in section (c) (random trades and seconds: +2.81M, +28.2k, +26.3k, -65k) came from a non-tradable control (one uniform second over the trade's whole life). With the tradable hazard control: random sell half at the model's rate +2.83M, +14.5k, +21.8k, -564k; the a >= 0.70 model band +2.82M, +24.3k, +14.0k, -300k (beats random on worst day and income on the tape; fails live); the plain -R/3 trigger +3.2M, +29.4k, +20.3k, -589k. The decision (the action carries most of it; ship the plain rule if a sell half is wanted) is unchanged.
