# EX_FADE_NYSESSIONS (EX-NYPM, 4 Dec 2026, relay order 18:25Z item 3): NY AM / NY PM fade-family search on v102c

Base v102c = +4,308k / DD 27.8k / ww -19.2k / wd -23.6k (v105 differs from it only in the Asia V3B16 key and NPA04 off, which sit in other sessions). Search = every fade-flagged exact cell (flag from the cell tables: fade / reject / false_break / inverted / absorb / mrenko, plus the NFA / NK / OFX / OOS families) in the exact pool, not already live, no L2 name: 27 NY AM and 12 NY PM cells; each added at 1 / 2 / 3 / 4 / 6 lots to v102c as a linear screen (income >= 97%), then the three best per session as exact sets (TL3_EXN_FADE_*, NPC04 = TL3_EXN_NP100_ADD_NPC04x1_TG; 37 of 37 months). New cell families (other brick sizes, inversion forms, vote variants) were NOT generated: that needs the tape chain, which is not extended past 2026-11-13 here. Gates: held-out (3 of 5 half-year periods chosen, 2 read; 10 splits), luck (exact delta, date-shifted +-3..31), WF (equal-DD, all / last 26 / last 13), knock-out of the added series on the half-year deltas at both H0 boundaries (05-01 and 05-13).

/bin/bash: line 25: ../.venv/bin/python: No such file or directory

## Linear-screen ranking (before the exact runs; layers change the numbers, see below)
fade-family candidates screened (not live, not L2): 39 {'NY': 27, 'NP': 12}

### NY AM: top candidates by (DD gain + ww gain) at income >= 97% of v102c; KO = knock-out on the added series (H0 = 05-01 / 05-13)
| cell | lots k | income | DD | ww | own H0 / H1 / H2 (1 lot) | KO 05-01 | KO 05-13 | held-out score, DD | luck | WF all / L26 / L13 |
|---|---|---|---|---|---|---|---|---|---|---|
| NFA | 1 | +4401k | 26.2k | -17.2k | +14.9 / +7.1 / +24.9 | FAIL | FAIL | 8/10, 6/10 | 28/30 | 70 / 81 / 77% |
| OFX90 | 3 | +4332k | 27.8k | -15.9k | +0.6 / +4.8 / +1.2 | PASS | PASS | 10/10, 10/10 | 4/30 | 16 / 27 / 23% |
| NMA03 | 2 | +4357k | 26.8k | -18.2k | +5.0 / +8.8 / +4.0 | PASS | FAIL | 6/10, 6/10 | 20/30 | 49 / 85 / 85% |
| NMA01 | 1 | +4333k | 27.0k | -18.4k | +2.9 / +8.2 / +12.1 | PASS | PASS | 5/10, 4/10 | 21/30 | 52 / 69 / 85% |
| NK2 | 1 | +4364k | 27.8k | -17.7k | +8.7 / +14.9 / +12.0 | PASS | PASS | 7/10, 7/10 | 14/30 | 55 / 62 / 62% |
| NK4 | 1 | +4358k | 27.1k | -18.4k | +4.3 / +8.3 / +13.2 | PASS | PASS | 6/10, 6/10 | 21/30 | 54 / 69 / 77% |
| NMD01 | 2 | +4385k | 27.8k | -18.4k | +7.6 / +3.2 / +9.3 | FAIL | FAIL | 6/10, 5/10 | 22/30 | 42 / 46 / 54% |
| NMD05 | 1 | +4385k | 29.1k | -17.9k | +27.7 / +11.5 / +13.2 | FAIL | FAIL | 1/10, 1/10 | 15/30 | 33 / 27 / 23% |
| NMD06 | 1 | +4399k | 30.2k | -16.9k | +20.3 / +9.2 / +28.9 | FAIL | FAIL | 1/10, 1/10 | 12/30 | 31 / 23 / 15% |
| NME09 | 1 | +4327k | 28.1k | -19.1k | +4.4 / +2.2 / +6.9 | FAIL | FAIL | 4/10, 4/10 | 5/30 | 36 / 31 / 38% |

### NY PM: top candidates by (DD gain + ww gain) at income >= 97% of v102c; KO = knock-out on the added series (H0 = 05-01 / 05-13)
| cell | lots k | income | DD | ww | own H0 / H1 / H2 (1 lot) | KO 05-01 | KO 05-13 | held-out score, DD | luck | WF all / L26 / L13 |
|---|---|---|---|---|---|---|---|---|---|---|
| NPC04 | 1 | +4366k | 27.2k | -17.6k | +15.6 / +9.4 / +14.4 | PASS | PASS | 6/10, 6/10 | 21/30 | 60 / 58 / 85% |
| NPA03 | 1 | +4327k | 26.6k | -18.5k | +10.7 / +1.2 / +15.3 | FAIL | PASS | 6/10, 6/10 | 27/30 | 54 / 77 / 77% |
| NPA06 | 2 | +4464k | 30.4k | -14.7k | -2.3 / +18.2 / +20.5 | FAIL | FAIL | 3/10, 2/10 | 24/30 | 46 / 42 / 15% |
| NPC07 | 1 | +4347k | 28.3k | -17.2k | +19.6 / +10.7 / +5.2 | FAIL | FAIL | 3/10, 1/10 | 23/30 | 27 / 46 / 69% |
| NPB05 | 1 | +4382k | 27.6k | -18.1k | +13.5 / +9.7 / +13.7 | PASS | PASS | 9/10, 9/10 | 13/30 | 45 / 54 / 85% |
| NPC08 | 1 | +4321k | 26.7k | -19.7k | +8.1 / +0.6 / +20.0 | FAIL | PASS | 6/10, 4/10 | 27/30 | 52 / 77 / 77% |
| NPB09 | 1 | +4334k | 28.1k | -19.0k | +3.8 / +6.5 / +6.0 | PASS | PASS | 3/10, 3/10 | 8/30 | 48 / 35 / 31% |
| NPB03 | 1 | +4348k | 28.4k | -19.2k | +4.7 / +13.0 / +7.9 | PASS | PASS | 3/10, 1/10 | 0/30 | 46 / 42 / 31% |
| NPC01 | 1 | +4357k | 27.7k | -20.2k | +15.7 / +0.2 / +13.5 | FAIL | FAIL | 10/10, 9/10 | 23/30 | 66 / 62 / 77% |
| NPA07 | 1 | +4382k | 31.2k | -17.1k | -12.4 / +27.3 / +20.6 | FAIL | FAIL | 5/10, 3/10 | 8/30 | 37 / 35 / 0% |

## Reading
- The linear screen overstated every candidate; the exact rows carry the layer interplay. NY AM: NFA x1 exact = +4,324k (+16k), DD 24.6k (-3.2k), ww -17.2k (+2.0k), luck 30/30, WF 64 / 77 / 85%, held-out 6/10 and 6/10, but the knock-out fails at both boundaries (H0 delta -17.3k: NFA lost money in the last six months on v102c, +12.2k in H2). NK2 x1: +4,367k (+59k), DD 26.8k (-1.0k), ww -18.8k (+0.4k), wd -22.8k, held-out 7/10 and 6/10, luck 21/30, WF 60 / 73 / 77%, knock-out PASS at both boundaries (+5.5 / +20.6 / +8.8): the only NY AM fade that passes the knock-out and the WF bar; luck 21 is below 27. NK4 x1: +4,367k, DD 27.1k (-0.7k), ww -18.4k, luck 16/30, WF 52 / 69 / 77%, KO pass both.
- NY PM: no fade helps on v102c. NPC04 x1 DD 28.5k (+0.7k), ww -20.3k, held-out 3/10 and 3/10, KO fails; NPA03 x1 and NPC08 x1 DD 33.6k (+5.8k; the exact run on v102c's layers differs strongly from the linear +-0.0k), held-out 2/10 and 2/10, luck 5 to 6/30. NP-DOW / NPA10 stay the NY PM mix; the only NY PM fade that ever worked (NPA02 = anchored-VWAP fade) is already in the book.
- Best 3 per session: NY AM = NK2 x1 (knock-out clean, WF 60 / 73 / 77, DD -1.0k), NFA x1 (largest DD gain -3.2k and luck 30, fails the knock-out because H0 is negative), NK4 x1 (knock-out clean, small gain); NY PM = none passes; NPC04 x1 is the nearest (fails knock-out and held-out 3/10).
- Caveat: the fade flag comes from cell-name and table strings; the pool is the exact-landed cells (not all 1,073); no new cell families were generated.

## NOTE (follow-up, 4 Dec): NFA rows
The NFA rows on this page are the PLAIN form (no key) on v102c (fails the knock-out, H0 delta -17.3k). EX-FIT's NFA x1 gA50K90 on v105 (give-back arm 50% keep 90%, exact set TL3_EXG_KG6_NFAx1_gA50K90_TG family) is a SEPARATE row: it passes both knock-out boundaries (held-out 8/8, luck 30 per EX-FIT) and NFA is verified (1,056 of 1,056 events reproduced on the corrected-scale bars, KO_PACK_NFAx1.md). Read the NFA verdict from the gA50K90 row, not from the plain row here. NK2 x1 with the give-back keys gA50K90 / cut15r25 / tr50k50 on the v102c NY AM set (TL3_EXN_FADE_NK2_<key>_TG) is queued; the widened NFA-family generation is with EX-GATE (the chain owner).

## FOLLOW-UP (18:32Z): NK2 x1 with give-back keys on v102c (exact, TL3_EXN_FADE_NK2_<key>_TG, 37 of 37 months; v105 differs from v102c only outside NY AM)
| NY AM add (1 lot) | income | DD | ww | wd | held-out score, DD | luck | WF all / L26 / L13 | KO 05-01 | KO 05-13 | delta H0 / H1 / H2 |
|---|---|---|---|---|---|---|---|---|---|---|
| v102c as built | +4308k | 27.8k | -19.2k | -23.6k | - | - | - | - | - | - |
| NK2 plain | +4367k | 26.8k | -18.8k | -22.8k | 7/10, 6/10 | 21/30 | 60 / 73 / 77% | PASS | PASS | +5.5 / +20.6 / +8.8 |
| NK2 gA50K90 (give-back arm 50% keep 90%) | +4321k | 25.9k | -19.2k | -23.3k | 9/10, 9/10 | 30/30 | 69 / 85 / 85% | FAIL | FAIL | -7.1 / +10.2 / -4.3 |
| NK2 cut15r25 (cut 15 min R0.25) | +4351k | 29.1k | -18.1k | -22.8k | 3/10, 3/10 | 7/30 | 48 / 50 / 23% | FAIL | PASS | +8.2 / +17.2 / +2.6 |
| NK2 tr50k50 (trail arm 50% dist 0.5 R) | +4357k | 26.3k | -18.8k | -22.8k | 9/10, 8/10 | 23/30 | 66 / 77 / 85% | PASS | PASS | +2.9 / +25.3 / +6.2 |

Reading: tr50k50 is the best NK2 form: +4,357k, DD 26.3k (-1.5k), held-out 9/10 and 8/10, luck 23/30, WF 66 / 77 / 85%, knock-out PASS at both boundaries (+2.9 / +25.3 / +6.2); it misses the luck bar of 27. gA50K90 has the lowest DD (25.9k, -1.9k), held-out 9/10 and 9/10, luck 30/30, WF 69 / 85 / 85%, but its knock-out fails at both boundaries (H0 delta -7.1k, H2 -4.3k): the same pattern as the plain NFA, whose give-back form EX-FIT reports as passing (a different row; see the note above). cut15r25 does not hold (DD 29.1k, luck 7/30).

## WIDENED NFA FAMILY (EX-GATE chain, 2,566 cells: bricks 14 / 20 / 28 / 40 / 56 / 80, mvote v3of5 / v4of5 / v5of5 plain and native, scale 0.25..2, thr 0.25..1, WITH and INV, filters B_hma_turn / bare / dlt, bracket e_t120_s120_T0, entries 09:30-10:30 ET; summaries /mnt/l2/l2vast/_fwd1116/ev_NFW/summary_*.csv; my screen autopilot/session_proc/NFW_family_summary_screen.csv)
- 1,270 inverted (fade) cells: 22 pass the P0..P2 knock-out on the chain's net, none of them also keeps P3 and P4 >= 60% of P0, 4 are positive in all five periods (3 with fewer than 200 events). The best inverted cells by score: f56 v5of5 s2 t0.25 INV bare (n 508, P0..P4 +11.2k / +16.3k / +10.3k / +1.7k / +7.8k), f28 v3of5 s1 t1 INV hma_turn (n 636), f80 v4of5 s0.5 t1 INV bare (n 325).
- NFA itself on this chain (f28 v3of5 s1 t0.25 INV hma_turn, n 1,079): P0..P4 net +33.3k / -9.9k / +15.0k / +44.5k / +12.0k: P1 is negative on the chain estimator while the exact engine shows NFA positive in H1: the chain net is a screen, not the exact-engine net (EX-GATE asked why).
- The non-fade WITH momentum votes carry the grid (f14 v4of5N s0.25 t0.5 WITH bare: all five periods positive and above 60% of P0, n 1,669): not a fade, listed as a control.
- Exact sets for 9 cells requested from EX-GATE; the full gates (held-out, luck, WF, both knock-out boundaries on exact) follow when they land.
