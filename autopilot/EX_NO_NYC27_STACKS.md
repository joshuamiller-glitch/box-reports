# EX_NO_NYC27_STACKS (EX-FIT, 3 Dec 2026; order 1126Z; research only)

**FIRST LINE: YES.** Without NYC27, the stack London R37 a (LNA10 x2 + LNC10 x1) + NY PM NPA04 x4 + Asia V3C18 60 min on base A (v84, no new NY AM book) gets whole-book max DD 32.9k with income +4,320k (v84 +3,925k, v87 DD 33.9k): +4,320k / DD 32.9k / worst week -18.5k / worst day -28.0k / score 131.4; the variant with RDO2 x2 in place of V3C18 60 is +4,279k / DD 33.3k / score 128.4 (RDO2 is the approximate delta). It is the only base-A row that clears both bounds besides that variant; on base B (v84 + NME03 x2 + NMC10 x2) NO stack reaches 33.9k (best DD 36.3k with R37 a + NPC02 x3 + RDO2 x2).

Method: exact, size-neutral, all caps lots-scaled; whole book = sum of independent exact session sets (Asia / London / NY AM / NY PM); RDO2 x2 = EX-GATE AJ2R minus AJ2 delta added to the v84 Asia part (APPROXIMATION); NY PM adds from EX-NYPM (TL3_EXS_SN1_NP_*); London R37 a = TL3_EXF_R37_LO_a_SN (builder cap 847 per lot; the cap at d1's 1,543 per lot gives the same result, 143.5 vs 143.4 on v87: it does not bind). In-sample, 37 months. Base A = v84 = +3,925k / DD 38.2k / ww -24.1k / score 102.8. Base B = Asia v84 + d1 London + NY AM (v84 NY + NME03 x2 + NMC10 x2, TL3_EXF_R41_NY_e2c2_SN, caps lots-scaled) + NY PM: +4,380k / DD 41.8k / ww -35.3k / score 104.7. Held-out = plain, pick 3 of 5 blocks, read on 2 (score>base / DD<=base of 10); nested = the row picked vs its base on 3 blocks, read on 2 (score / DD of 10); WF = equal-DD (a) then plain (b), last 13 / last 26 weeks / all periods (EX-NYPM method; tables autopilot/ex_fit_work/r46A_wf.md and r46B_wf.md).

## Base A (v84)
| row | income | DD | ww | wd | L26 (DD) | L13 (DD) | score | held-out | nested | WF (a) | WF (b) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| v84 | +3,925k | 38.2k | -24.1k | -29.2k | +860k (29.7k) | +391k (29.7k) | 102.8 | | | | |
| R37 a | +4,072k | 36.6k | | | | | 111.4 | 9 / 8 | 10 / 9 | 77 / 65 / 69% | 62 / 65 / 52% |
| R37 a, LNA10 without L2 (noL2) | +4,017k | 42.6k | | | | | 94.3 | 3 / 3 | not run | 8 / 15 / 46% | 54 / 50 / 48% |
| NPA04 x4 | +4,021k | 37.7k | | | | | 106.5 | 10 / 10 | 4 / 6 | 77 / 77 / 78% | 69 / 69 / 66% |
| NPC02 x3 | +4,016k | 39.1k | | | | | 102.7 | 6 / 5 | | 85 / 81 / 66% | 62 / 65 / 60% |
| NPA02 x2 | +3,977k | 39.1k | | | | | 101.9 | 5 / 4 | | 77 / 73 / 58% | 77 / 77 / 66% |
| RDO2 x2 (delta approx) | +4,036k | 39.9k | | | | | 101.3 | 2 / 0 | | 46 / 50 / 42% | 62 / 58 / 48% |
| V3C18 60 | +4,077k | 37.1k | | | | | 109.9 | 8 / 8 | 10 / 9 | 77 / 77 / 69% | 54 / 58 / 48% |
| R37 a + NPA04 x4 | +4,168k | 35.5k | -26.6k | -28.0k | +925k (28.0k) | +426k (19.2k) | 117.6 | 10 / 10 | 10 / 10 | 77 / 81 / 79% | 69 / 69 / 63% |
| R37 a + NPC02 x3 | +4,163k | 36.6k | -23.2k | -26.4k | +928k (26.4k) | +425k (22.3k) | 113.8 | 10 / 10 | | 100 / 92 / 73% | 54 / 62 / 57% |
| R37 a + NPC02 x3 + V3C18 60 | +4,315k | 35.5k | -18.2k | -26.4k | +961k (28.2k) | +428k (26.0k) | 121.5 | 10 / 10 | 10 / 9 | 100 / 88 / 78% | 69 / 69 / 58% |
| **R37 a + NPA04 x4 + V3C18 60** | **+4,320k** | **32.9k** | **-18.5k** | -28.0k | +958k (28.0k) | +429k (23.0k) | **131.4** | **10 / 10** | **10 / 10** | **100 / 92 / 88%** | 62 / 65 / 61% |
| R37 a + NPA04 x4 + RDO2 x2 (approx) | +4,279k | 33.3k | -27.2k | -28.0k | +965k (28.0k) | +447k (22.7k) | 128.4 | 10 / 8 | 10 / 10 | 100 / 88 / 78% | 69 / 69 / 55% |
Nested over the family of seven stacked rows on base A: score>base 10/10, DD<=base 10/10 (picks R37 a + NPA04 x4 + V3C18 60 x6, R37 a + NPC02 x3 + V3C18 60 x4).
LADDER of the best stack (exact London R40 LOa{k}, NY AM SN k, Asia SN k and NY PM SN k; the V3C18 60 and NPA04 x4 parts are their x1 deltas times k: LINEAR APPROXIMATION): x1 +4,320k / 32.9k / ww -18.5k / 131.4; x2 +8,393k / 66.5k / -35.8k / 126.3 (DD ratio 2.02); x3 +12,438k / 101.1k / -53.6k / 123.1 (3.07); x5 +20,400k / 171.5k / -88.6k / 119.0 (5.22). Base A alone: 102.8 / 98.2 / 98.2 / 96.6, ww -125.6k at x5.

## Base B (v84 + NME03 x2 + NMC10 x2, no NYC27)
| row | income | DD | ww | score | held-out | nested | WF (a) | WF (b) |
|---|---|---|---|---|---|---|---|---|
| base B | +4,380k | 41.8k | -35.3k | 104.7 | | | | |
| R37 a | +4,527k | 41.1k | | 110.0 | 7 / 7 | 3 / 4 | 77 / 69 / 54% | 62 / 65 / 51% |
| R37 a noL2 | +4,473k | 48.3k | | 92.5 | 6 / 3 | | 23 / 23 / 40% | 54 / 50 / 49% |
| NPA04 x4 | +4,476k | 41.2k | | 108.6 | 10 / 10 | 7 / 5 | 85 / 81 / 78% | 69 / 65 / 63% |
| NPC02 x3 | +4,471k | 41.3k | | 108.2 | 7 / 5 | | 77 / 77 / 61% | 62 / 65 / 61% |
| NPA02 x2 | +4,433k | 40.7k | | 108.9 | 8 / 8 | | 85 / 77 / 51% | 85 / 81 / 67% |
| RDO2 x2 (approx) | +4,492k | 43.5k | | 103.3 | 3 / 0 | | 46 / 50 / 43% | 54 / 54 / 43% |
| V3C18 60 | +4,532k | 44.5k | | 101.8 | 6 / 6 | 0 / 6 | 69 / 69 / 63% | 54 / 54 / 46% |
| R37 a + NPA04 x4 | +4,623k | 41.2k | -28.3k | 112.3 | 8 / 8 | 9 / 8 | 77 / 77 / 78% | 69 / 62 / 58% |
| R37 a + NPA04 x4 + V3C18 60 | +4,775k | 38.6k | -23.7k | 123.7 | 10 / 8 | 10 / 8 | 100 / 88 / 82% | 54 / 62 / 55% |
| R37 a + NPC02 x3 + RDO2 x2 (approx) | +4,730k | 36.3k | -24.5k | 130.3 | 7 / 7 | | 100 / 88 / 61% | 62 / 65 / 54% |
| R37 a + NPC02 x3 + V3C18 60 | +4,770k | 37.1k | -22.9k | 128.6 | 8 / 7 | 8 / 7 | 100 / 85 / 64% | 62 / 69 / 58% |
Nested over the same family on base B: score>base 6/10, DD<=base 4/10. No base-B stack gets DD <= 33.9k (best 36.3k).

## Facts that matter
- LNA10 is L2-dependent: replacing it by LNA10_noL2 (filters without L2_ofi5) takes R37 a on base A from 111.4 to 94.3 (DD 36.6k -> 42.6k, held-out 3 / 3) and on v87 from 143.4 to 116.4 (DD 33.0k -> 40.2k): R37 a needs L2 live; Josh decides on L2. NPA04, NPC02, NPA02 (NY PM) and V3C18, RDO2 (Asia) L2 needs are EX-NYPM / EX-GATE's to state.
- London stack cap: lots-scaled at every k; the cap at d1's per-lot value gives 143.5 vs 143.4 (does not bind).
- Luck 'cell x k', own bracket / exit search, neighbours, drift percentile and packs for the books of the best stack (R37 a, NPA04 x4, V3C18 60): EX-GATE / EX-LON / EX-NYPM tools (not mine): requested via the lead.

---
## Update 13:50Z: base A (v84) WITHOUT any NY PM book (NPA04 x4 and NPC02 x3 fail the date-shift luck test on v84: 19 of 30 each, EX-NYPM)
Exact, size-neutral, all caps lots-scaled; v84 = +3,925k / DD 38.2k / ww -24.1k / L13 DD 29.7k / score 102.8.
| row | income | DD | ww | L26 (DD) | L13 (DD) | score | held-out | nested | WF (a) | WF (b) |
|---|---|---|---|---|---|---|---|---|---|---|
| R37 a | +4,072k | 36.6k | -25.7k | | L13 DD 21.7k | 111.4 | 9 / 8 | 10 / 9 | 77 / 65 / 69% | 62 / 65 / 52% |
| V3C18 60 | +4,077k | 37.1k | -19.2k (stream alone) | | L13 DD 33.5k | 109.9 | 8 / 8 | 10 / 9 | 77 / 77 / 69% | 54 / 58 / 48% |
| **R37 a + V3C18 60** | +4,224k | 35.5k | -20.1k | +930k (29.8k) | +417k (25.5k) | 119.0 | 10 / 9 | 10 / 9 | 100 / 88 / 79% | 46 / 54 / 52% |
**Does the pair reach DD <= 33.9k? NO**: 35.5k (2.7k above v84's 38.2k cut, 1.6k above 33.9k), income +4,224k (>= v84). The DD <= 33.9k row needs the NY PM NPA04 x4 (32.9k) which fails the luck test on v84.
Ladder (London R40 exact, NY AM / Asia / NY PM SN k exact; V3C18 60 part = its x1 delta x k, LINEAR approximation): v84 102.8 / 98.2 / 98.2 / 96.6 at x1 / x2 / x3 / x5; R37 a alone 111.4 / 107.1 / 104.5 / 101.1 (DD 36.6k / 73.7k / 111.9k / 189.6k, ratios 1.00 / 2.02 / 3.06 / 5.18); V3C18 60 alone 109.9 / 105.0 / 105.1 / 103.3 (DD 37.1k / 75.6k / 112.0k / 187.3k); the pair 119.0 / 115.1 / 113.3 / 109.6 (DD 35.5k / 71.3k / 107.2k / 181.8k, ratios 1.00 / 2.01 / 3.02 / 5.12; ww -20.1k / -37.2k / -57.3k / -94.5k; income +4,224k / +8,201k / +12,150k / +19,920k). The pair stays above v84 at every scale (x5 109.6 vs 96.6) and its worst week stays 25% shallower.
Pending: EX-NYPM's exact NPA04 variants (777 rows) not landed; scoring them with the pair when they do.
