# EX_V108_CANDIDATE - v108 = v105 + NFA x1 gA50K90 + LNG03 x2 ext15tr50 + NPA04 x2 plain (exact rows; EX-FIT, written 19:39Z; research only)
v105 = +4,296k / DD 26.03k / ww -18.03k / wd -23.64k (exact, 38 months, $4.84 per lot, trading day = exit date + 7 h as the series, entry + 6 h for day rules). Rows are sums of the exact session sets. Ladder and bootstrap rows for v108 wait on the NY AM ladder sets R620 (queued); everything else below is exact and landed.
**FIRST LINE - the exact v108 row (NFA INSIDE the NY AM layers as the relay built it: governor on, chop (a) lots list on, NOT in chop (a)'s count list; sizer 0.30 and the chop halving are inert at 1 lot; session stack stop 37,964 at 29 lots; LNG03 x2 ext15tr50; NPA04 x2 plain): income +4,402k (+106k, 102.5% of v105), DD 23.75k (-2.3k), ww -16.80k (+1.2k), wd -22.50k (+1.1k), 7 of the 10 deepest v105 episodes better / 3 worse, held-out 9 / 9, luck 30 of 30, WF 66 / 77 / 77%, knock-out of the delta PASS on both boundaries, +58.1k on v105's 60 worst days, forward 11-16..12-02 +9.0k (DD 15.6k) against -4.4k (20.7k) for v105; nested over the 8 subsets of {NPA04, NFA, LNG03}: v108 in 7 of 10 splits (without LNG03 in 3), mean test DD ratio 0.957 (-4.3%) at 101.9% income; first half DD 24.4 -> 23.7k, second half 26.0 -> 23.4k.**
| row | income vs v105 | DD | ww | wd | episodes b / w / s | held-out | luck | WF | knock-out of the delta | 60-worst-day delta | forward 11-16..12-02 (DD) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **v108** | +106k (102.5%) | 23.75k | -16.80k | -22.50k | 7 / 3 / 0 | 9 / 9 | 30 | 66 / 77 / 77 | PASS / PASS | +58.1k | +9.0k (15.6k) |
| v108 without NPA04 | +57k (101.3%) | 24.24k | -18.20k | -22.50k | 7 / 3 / 0 | 7 / 8 | 30 | 61 / 77 / 77 | PASS / PASS | +40.4k | +10.4k (15.6k) |
| v108 without NFA | +102k (102.4%) | 24.98k | -16.37k | -23.11k | 6 / 4 / 0 | 9 / 9 | 29 | 69 / 85 / 77 | FAIL / FAIL | +16.2k | -4.6k (21.6k) |
| v108 without LNG03 | +54k (101.3%) | 24.31k | -16.80k | -21.52k | 7 / 3 / 0 | 9 / 9 | 30 | 67 / 73 / 77 | PASS / PASS | +59.6k | +7.8k (14.7k) |
| v108 + NK2 x1 tr50k50 (relay spec, not counted) | +162k (103.8%) | 24.12k | -17.67k | -21.70k | 7 / 3 / 0 | 9 / 8 | 30 | 70 / 81 / 77 | PASS / PASS | +62.3k | +11.6k (14.3k) |
| v105 | | 26.03k | -18.03k | -23.64k | | | | | | | -4.4k (20.7k) |
Order of value in DD: NFA (+1.2k when removed from v108: 24.98k) < NPA04 (24.24k) < LNG03 (24.31k); NFA also carries the forward weeks (without it +9.0k becomes -4.6k).
## (2) Is NFA inside the NY AM session stop, and do NFA's losses count for the other books' governor? (exact set TL3_EXF_R542_NFA_haltedNotCounting_gov_TG = the v108 NY AM set)
- Session / stack stop: YES. lay_hooks stack_caps tags = [MF1 NY-FIB, MF6 NMC01, MF7 NMA04, MF8 NMA06, MF11 NMD03, MF14 NFA], loss 37,964.1 = 1,309.1 x 29 lots (28 base lots + NFA x1). The hook sums the DAY P&L of the listed books ("daily loss cap on the SUM of the day P&L of the listed books": lay_hooks.py check_limits) and, when the sum reaches -37,964, day-halts every listed book and exits the open ones (DayHalt). NFA's P&L is inside that sum and NFA is halted with the others. In 38 months the stack stop never fired in this set (0 DayHalt exits; the largest simultaneous planned stop risk of the NY AM book with NFA and NK2 was $24,000 against the cap of $39,273 at 30 lots; 0 days over the cap; peak simultaneous open lots 26, p99 24, median 8): the stack stop is inert in-sample.
- Governor (c_gov): NO cross-effect. The governor keeps one history per book (th_works_c/c_gov.py: self._gH = {tag: Sess() for tag in gov_book}; a closing trade is added only to the history of its own tag; the "loss_same_ge 2, noevid 1, skip" rule reads the entering book's own history). NFA is in gov_book = [MF1, MF6, MF7, MF8, MF11, MF14] and is skipped after ITS OWN two same-side losses (27 NFA trades skipped over 38 months, costing about 5k); NFA's losses do not enter any other book's governor, and the other books' losses do not enter NFA's.
- Chop (a) (sess_stop, mode opp, n 1, lo 0.5, cap 3): NFA is in lots_tags (it would be halved after an opposite-side full stop, inert at 1 lot: floor(1 x 0.5 + 0.5) = 1) and NOT in count_tags (its full stops do not halve the other books). THE ONE-LINE CODE: count_tags = [MF1, MF6, MF7, MF8, MF11] (the five existing books), lots_tags = [..., MF14]; with MF14 added to count_tags the NFA delta falls from +4k to -85k and fails the knock-out (EX_V105_JOINT.md).
## (3) NK2 (EX-NYPM) on v108
Exact rows: v108 + NK2 x1 tr50k50 in the relay spec: +162k (+56k over v108), DD 24.12k (+0.4k WORSE than v108), ww -17.67k (0.9k worse), wd -21.70k (0.8k better), held-out 9 / 8, luck 30, WF 70 / 81 / 77, knock-out PASS both boundaries, +62.3k on the 60 worst days (+4.2k over v108), forward +11.6k (DD 14.3k) vs +9.0k (15.6k). NK2 alone on v105: +56k, DD 25.93k (-0.1k), held-out 9 / 9, luck 25, WF 63 / 81 / 85, first-half fit picks it; both gate sets R590 (NK2 + NFA, outside and spec) and R610 (NK2 alone in the spec) landed and the numbers are in EX_V105_NK2.md. NK2 is VERIFIED 702 / 702 (EX-GATE) and KO_PACK_NK2x1.md was last modified at 19:12Z (EX-GATE's forward write); nothing in the pack changed after the R590 / R610 rows. Verdict: an income add of +56k that raises the v108 DD by 0.4k; the relay can add it or not.
## (4) NPA04 x2 plain: profit-protection key forms on v108 (exact; NP session replaced; 74 forms landed; v108 NP = TL3_EXN_NP100_ADD_NPA04x2_TG)
The DD of v108 is set by episodes outside the NY PM stack, so the key changes DD by 0.0 to +/-0.25k in nearly every form; the table is the cost in income and the gates.
| key form | d income | d DD | d ww | d wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|
| gA95K70 (give-back arm 95% keep 70%; EX-NYPM's pick) | +4.3k | 0.00 | 0.00 | 0.0 | 9 / 10 | 5 | 22 / 23 / 23 |
| gA80K80 / gA80K70 | +7.6k / +7.6k | 0.00 | -0.2k | 0.0 | 5 / 8 | 25-27 | 40 / 35-38 / 31 |
| gA90K60 | +3.9k | 0.00 | 0.00 | 0.0 | 8 / 8 | 7 | 37 / 35 / 31 |
| ext15tr50 (target extension + trail 0.5 R) | -0.6k | -0.25k | -0.4k | 0.0 | 10 / 10 | 24 | 67 / 65 / 62 |
| ext15tr75 | -2.0k | -0.25k | -0.8k | 0.0 | 10 / 10 | 24 | 63 / 69 / 77 |
| be70 / be50 / be30 | +0.2k / -2.2k / -13.1k | 0.0 / +0.14 / +0.5k | -0.3 to -0.5k | 0.0 | 2 / 8, 2 / 6, 2 / 3 | 7-27 | 33-50 |
| tr50k50 / tr75k75 | -3.5k / +3.9k | +0.01 / 0.0 | -0.1 / -0.5k | 0.0 | 3 / 6, 3 / 8 | 17, 27 | 42 / 62 / 54, 40 / 38 / 38 |
| gA50K70 / gA50K90 | -5.3k / -15.2k | +0.23 / +0.22k | -0.1 / 0.0k | 0.0 | 3 / 3, 2 / 3 | 17-19 | 39-50 |
| cut15r38 (loss cut, reference) | +2.1k | 0.0 | 0.0 | 0.0 | 4 / 10 | 8 | 33 / 23 / 31 |
Least-cost profit-protection key forms: the give-back forms with arm 80-95% cost nothing (income +3.4k to +7.6k, DD and ww unchanged) but they protect only trades that already reached 80-95% of the target, so they are cost-free and nearly inert (WF 22-40%, luck 1-27); the only protective form that passes held-out (10 / 10) and the walk-forward (67 / 65 / 62%) is ext15tr50: income -0.6k, DD -0.25k, ww -0.4k; give-back forms with arm 50-70% lose 0.5k to 15k and raise the DD by 0.2k. Recommendation: NPA04 stays plain; if the relay wants a key on it, ext15tr50 is the least-cost one (cost 0.6k of 4.4M).
## Code spec pointers (per element)
NFA x1 gA50K90: autopilot/KO_PACK_NFAx1.md (renko 28 scale-fixed bars, inverted momentum vote v3of5 thr 0.25, filter B_hma_turn, entry 09:30-10:30 ET, bracket 120 / 120, key give-back arm 50% keep 90%, verified 1,056 / 1,056). LNG03 x2 ext15tr50: autopilot/KO_PACK_LNG03x2.md (time_m_2, tape-run fade LAD_tape_run_runv_fade_35511, filters ema100 + B_heikin, stop 30 / target 60, once 30 points up trail 30 behind; verified 555 / 558 on history, 15 forward events). NPA04 x2 plain: autopilot/KO_PACK_NPA04x4.md (x2 lots, profit stop 20,160 = 1,120 x 18 lots; plain bracket 25 / 25 + 35-minute exit as the relay set it). NK2 x1 tr50k50: autopilot/KO_PACK_NK2x1.md.
## What is fitted on the same 38 months (selection count) and the nested test of the package
Candidates examined per element (counts of exact sets on disk, approximate): NFA: the fade search over the NY AM add family (R443C: 80 NY AM candidates, best of 80), the key grid (58 sets: 29 forms x 2 lots), 12 layer arrangements = about 150 rows; LNG03: the key grid (29 forms), size / form variants (16 sets), x1 / x2 / x3 = about 45; NPA04: 53 sets in the NPA04 family plus 74 key forms; NK2: 6 forms. Each element was therefore the best of 6 to 80 candidates; the in-sample gates (held-out, luck, WF) are on the same 38 months and the package is not independent of its selection. The honest tests of the package: (a) nested over the 8 subsets of the three elements (training blocks pick the subset, test blocks judge it): 0.957 mean DD ratio (a 4.3% out-of-sample DD gain) at 101.9% income; (b) first half DD 24.4 -> 23.7k and second half 26.0 -> 23.4k (the gain is in the second half); (c) forward 11-16..12-02: +9.0k vs -4.4k, one regime, 13 days, 23 NFA events and 15 LNG03 events; (d) NFA is the only element whose removal changes the forward sign (-4.6k): so the forward evidence for v108 is the evidence for NFA.

## Ladders and bootstrap for v108 (exact; appended 20:18Z; NY AM ladder = R620 NFA spec, scaled lots and stack cap x k; v108 without NK2; code r650_ladder.py)
| ladder | v105 income / DD / ww / wd | v108 income / DD / ww / wd |
|---|---|---|
| x1 | +4,296k / 26.03k / -18.03k / -23.64k | +4,402k / 23.75k / -16.80k / -22.50k |
| x2 | +8,271k / 50.1k / -39.3k / -44.4k | +8,530k / 48.3k / -32.9k / -48.3k |
| x3 | +12,588k / 75.6k / -58.3k / -66.3k | +12,963k / 70.5k / -46.9k / -70.5k |
| x5 | +20,830k / 123.8k / -97.6k / -110.7k | +21,427k / 118.8k / -79.9k / -118.8k |
Note: DD and ww improve at every scale, but the worst day is WORSE than v105 at x2 (-48.3k vs -44.4k), x3 (-70.5k vs -66.3k) and x5 (-118.8k vs -110.7k): the worst day is a one-day event the add books do not help.
Bootstrap planning DD (k), week blocks, 2,000 draws, Nov 2025 excluded, p50 / p90 / p99:
| horizon | scale | v105 | v108 |
|---|---|---|---|
| 6m | x1 | 26.7 / 38.2 / 49.4 | 25.9 / 36.6 / 46.1 |
| 6m | x2 | 52.4 / 74.5 / 98.2 | 50.7 / 72.7 / 91.3 |
| 6m | x3 | 78.5 / 112.4 / 143.8 | 76.5 / 108.5 / 137.3 |
| 12m | x1 | 31.4 / 41.9 / 52.4 | 30.3 / 40.2 / 50.5 |
| 12m | x2 | 61.2 / 82.7 / 105.6 | 59.5 / 79.2 / 102.1 |
| 12m | x3 | 92.1 / 125.2 / 157.8 | 89.5 / 119.3 / 150.9 |
| 24m | x1 | 35.7 / 45.3 / 56.4 | 34.6 / 44.5 / 55.0 |
| 24m | x2 | 70.4 / 89.0 / 108.8 (v105 111.4) | 68.0 / 87.6 / 108.8 |
| 24m | x3 | 105.5 / 134.2 / 168.2 | 102.6 / 131.2 / 162.4 |
(24m x2 v105 p99 is 111.4; v108 108.8.) v108 is lower at every cell, by 1 to 4% at p50 and 2 to 7% at p99.

## R640 v108 lots surface (every book at -2 / -1 / +1 / +2 lots, exact, all 85 sets landed; appended 20:18Z; code r651_lots.py)
Rows are v108 with the one book's session set replaced. Gates: income >= 97% of v108 (and shown vs v105), held-out, luck, WF, knock-out both boundaries.
**The single lot change that lowers DD most and passes everything: London LNB07 +2 lots: DD 22.50k (-1.25k from 23.75k), income 98.9% of v108 (101.4% of v105), ww -14.79k (+2.0k), wd -22.50k (same), episodes 8 better / 2 worse, held-out 10 / 10, luck 30, WF 70 / 85 / 77, knock-out PASS / PASS.** +1 lot: DD 23.04k, 98.7%, held-out 9 / 10, WF 67 / 85 / 77, KO pass.
Next, all pass the gates: NP NPA02 -1 lot (and -2): DD 22.90k (-0.85k), income 101.1% of v108 (it earns MORE), ww -16.35k, wd -22.29k, held-out 9 / 9, luck 30, WF 75 / 85 / 77 (-1), KO pass; NP NPA04 -1 lot: DD 23.31k, income 100.9%, ww -15.41k, WF 69 / 81 / 77; AS MX16 +1: DD 23.16k, 99.5%, held-out 9 / 10, WF 70 / 77 / 77; LO LNG03 +1: DD 23.40k, 99.7%, wd -21.89k; AS MX02 -1: DD 23.48k, 102.3%.
Fail: AS MX16 +2 (DD 23.41k, 97.0%, knock-out FAIL), NY NMC01 +1 and NY NYFIB +1 (knock-out FAIL). Every other book at any of the four changes leaves DD at 23.75k or higher. NK2 and V2 are not in v108.
Caution: each row is the best of 85 lot changes on the same 38 months (selection count 85); the +2 on LNB07 and the -1 on NPA02 are the two to put through the nested test if the relay wants one; I have not run a combined row (LNB07 +2 with NPA02 -1) yet.
