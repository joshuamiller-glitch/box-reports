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
