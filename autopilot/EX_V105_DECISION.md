# EX_V105_DECISION (EX-NYPM, 4 Dec 2026): NY PM decision sheet 2 on v102c (NY AM = TL3_EXF_R437_NY_FIBcorr_TG)

Base v102c = Asia R182 EXG + London SN1_LO + NY AM R437 FIBcorr + NY PM R263 (BOND with 15:00 skip, DOW 0.75, NPA02 x4, NPA10 x2 plain): +4,308k / DD 27.8k / ww -19.2k / wd -23.6k. Every row exact (code/nypm/v105_decision.py; sets TL3_EXN_K10_*, TL3_EXN_K10J_*, TL3_EXF_R390_LOO_*, TL3_EXN_NP100_ADD_NPA04x2, TL3_EXN_KA4J_*, TL3_EXN_V105_*). Single-day / episode-breadth screen = EX-FIT's r416 method (greedy neutralising of the days that carry the DD gain; episodes = the 10 deepest of the WITHOUT book). Held-out / luck / WF as in EX_V103_DECISION.md. Ladder rows and sheet row c (b + NPA04 plain) wait on TL3_EXN_V105_* (259 rows queued; regenerate with the script when they land).

## PART A: NPA10 keys on v102c (K10 grid sets = NY PM set with the NPA10 key changed; whole book exact on v102c; plain = as built)

K10 forms landed: 74
| form | kind | income | DD | ww | wd | vs plain DD / ww |
|---|---|---|---|---|---|---|
| K10_be30 | profit | +4273k | 27.82k | -19.20k | -23.6k | +0.00k / +0.00k |
| K10_be50 | profit | +4275k | 27.82k | -19.20k | -23.6k | +0.00k / +0.00k |
| K10_be70 | profit | +4296k | 27.82k | -19.20k | -23.6k | +0.00k / +0.00k |
| K10_cut10r25 | loss | +4304k | 27.82k | -19.20k | -23.6k | +0.00k / +0.00k |
| K10_cut10r38 | loss | +4307k | 27.82k | -19.20k | -23.6k | +0.00k / +0.00k |
| K10_cut10r50 | loss | +4305k | 27.82k | -19.20k | -23.6k | +0.00k / +0.00k |
| K10J_be30_cut15r38 | pair | +4272k | 27.82k | -19.20k | -23.6k | +0.00k / +0.00k |
| K10J_gA70K70_cut15r38 | pair | +4305k | 28.34k | -19.20k | -23.6k | +0.53k / +0.00k |

plain NPA10 x2 on v102c: +4308k DD 27.82k ww -19.20k wd -23.6k

| rule (with vs without) | DD gain (+ = rule lowers DD) | ww change | income change | gain left after the 1 most important day | after the 3 most important days | the 3 days carrying the gain | episodes (10 deepest of the without book) changed by >= 0.2k | top-episode share of the gain |
|---|---|---|---|---|---|---|---|---|
| NPA10 x2 plain (with) vs NPA10 off | +1.20k | -0.44k | +1.3% | +0.00k | +0.00k | 2026-03-25 (+1.2k); 2023-09-01 (+0.4k); 2023-09-06 (+0.7k) | 9 of 10 (8 better, 1 worse) | 29% |
| K10J gA70K70 + cut15 R0.38 (relay coded) vs plain | -0.53k | +0.00k | -0.1% | -0.53k | -0.53k | 2023-09-06 (-0.1k); 2023-09-20 (-0.1k); 2023-10-02 (-0.5k) | 2 of 10 (0 better, 2 worse) | nan% |
| best profit-only/pair form K10_be30 vs plain | +0.00k | +0.00k | -0.8% | +0.00k | +0.00k | 2023-09-13 (+0.4k); 2023-09-18 (+0.1k); 2023-09-20 (-1.4k) | 2 of 10 (1 better, 1 worse) | 88% |
| best loss-only/pair form K10_cut10r25 vs plain | +0.00k | +0.00k | -0.1% | +0.00k | +0.00k | 2023-11-01 (-2.6k); 2023-11-09 (+0.5k); 2024-01-31 (-2.9k) | 1 of 10 (1 better, 0 worse) | 100% |
| best pair-only/pair form K10J_be30_cut15r38 vs plain | +0.00k | +0.00k | -0.8% | +0.00k | +0.00k | 2023-09-13 (+0.4k); 2023-09-18 (+0.1k); 2023-09-20 (-1.4k) | 2 of 10 (1 better, 1 worse) | 88% |
| K10J_be30_cut15r38 vs plain | +0.00k | +0.00k | -0.8% | +0.00k | +0.00k | 2023-09-13 (+0.4k); 2023-09-18 (+0.1k); 2023-09-20 (-1.4k) | 2 of 10 (1 better, 1 worse) | 88% |

## PART B: NY PM components on v102c (single-day / episode breadth; WITH = as built v102c)

| rule (with vs without) | DD gain (+ = rule lowers DD) | ww change | income change | gain left after the 1 most important day | after the 3 most important days | the 3 days carrying the gain | episodes (10 deepest of the without book) changed by >= 0.2k | top-episode share of the gain |
|---|---|---|---|---|---|---|---|---|
| NP-BOND 15:00 skip (with) vs without [NPA10 plain kept] | -0.53k | -2.24k | -0.1% | -1.26k | -1.26k | 2026-03-25 (+0.7k); 2023-09-01 (-0.1k); 2023-09-20 (-1.0k) | 3 of 10 (1 better, 2 worse) | 93% |
| NP-DOW 0.75 dial (with) vs without | -0.03k | +1.15k | -0.2% | -1.62k | -1.62k | 2026-03-25 (+1.6k); 2023-09-01 (-0.4k); 2023-09-06 (-1.4k) | 5 of 10 (5 better, 0 worse) | 39% |
| NPA02 x4 (with) vs without | +5.20k | +6.21k | +2.5% | +4.92k | +4.92k | 2026-03-25 (+0.3k); 2023-09-01 (+1.2k); 2023-09-05 (-0.3k) | 9 of 10 (5 better, 4 worse) | 52% |

## PART C: NPA04 x2 plain on v102c

v102c + NPA04 plain: +4358k DD 26.79k ww -18.18k wd -22.6k score 162.7 (v102c: DD 27.82k ww -19.20k)
| rule (with vs without) | DD gain (+ = rule lowers DD) | ww change | income change | gain left after the 1 most important day | after the 3 most important days | the 3 days carrying the gain | episodes (10 deepest of the without book) changed by >= 0.2k | top-episode share of the gain |
|---|---|---|---|---|---|---|---|---|
| NPA04 x2 plain (with) vs without | +1.03k | +1.02k | +1.1% | -0.01k | -0.51k | 2026-03-30 (+1.0k); 2026-03-24 (+0.5k); 2023-09-01 (+0.4k) | 9 of 10 (7 better, 2 worse) | 29% |

LADDER x1 / x2 / x3 / x5 (Asia R190 K_L, London SN<k>_LO, NY AM FIBcorr ladder TL3_EXN_V105_NYC_L<k>, NY PM ladder):
  v102c: x1 DD 27.8k ww -19.2k | x2 not landed | x3 not landed | x5 not landed
  v102c + NPA04 plain: x1 DD 26.8k ww -18.2k | x2 not landed | x3 not landed | x5 not landed

NESTED among b..f vs a: picked 10/10; test DD <= a 5; income >= 97% 10; mean test DD -0.9%; picks ['d', 'e']
FIRST-HALF FIT pick (income >= 97% on the first half, lowest DD): e a + NPA04 key pair
  second half a v102c                  +2410k DD 27.8k ww -19.2k wd -23.6k
  second half d a + NPA04 plain        +2446k DD 26.8k ww -18.2k wd -22.6k
  second half e a + NPA04 key pair     +2450k DD 27.9k ww -17.9k wd -22.1k
  second half b minus BOND skip        +2401k DD 27.3k ww -17.0k wd -24.0k
  second half f minus DOW dial         +2424k DD 27.8k ww -20.4k wd -23.6k
EXCLUDED WINDOWS (Jan 2025, 2025-05-30, Aug 2025, 2026-03-24..25 removed): whole book DD with NPA04 plain 25.9k vs v102c 26.0k; score 159.9 vs 157.4
BOOTSTRAP (2,000 week-block resamples of the NY PM-only series): P(NY PM DD lower with NPA04 plain) = 66%, P(score higher) = 89%
LUCK of the NPA04 plain delta on bases (delta of the v102c row transplanted; v102 = exact row from the earlier sheet 30/30): v93 13/30, v96 17/30, v102 30/30, v102c 24/30

PIECE KNOCK-OUT TABLES side by side (delta H0..H4 $k, H0 = 2026-05-01..10-30; piece in base = WITH minus WITHOUT):
| piece | H0 | H1 | H2 | H3 | H4 | H1/H0, H2/H0 | KO |
|---|---|---|---|---|---|---|---|
| NPA04 plain (cand) | +12.7 | +17.1 | +5.5 | +13.1 | +4.4 | 135% / 43% | FAIL |
| NPA04 key pair (cand) | +13.3 | +17.6 | +8.2 | +8.7 | +4.1 | 132% / 61% | PASS |
| BOND skip (with - without) | +9.6 | -5.7 | +5.2 | -9.8 | -7.0 | -59% / 54% | FAIL |
| DOW dial (with - without) | -1.7 | -4.0 | -6.8 | +8.3 | +7.6 | 238% / 403% | FAIL |
| NPA10 x2 (with - without) | +1.2 | +9.2 | +11.9 | +13.2 | +15.4 | 768% / 1000% | PASS |
| NPA02 x4 (with - without) | -5.1 | +21.2 | +30.4 | +34.3 | +7.5 | -413% / -593% | FAIL |

## DECISION SHEET 2 on v102c (rows vs a; held-out / luck / WF with row as candidate)
| row | income | DD | ww | wd | L13 / L26 DD | score | held-out score, DD | luck | WF all / L26 / L13 | 2nd-half DD / ww |
|---|---|---|---|---|---|---|---|---|---|---|
| a v102c | +4308k | 27.8k | -19.2k | -23.6k | 20.7k / 20.7k | 154.9 | -, - | - | - | 27.8k / -19.2k |
| d a + NPA04 plain | +4358k | 26.8k | -18.2k | -22.6k | 19.6k / 20.1k | 162.7 | 9, 9 | 24/30 | 69 / 88 / 100% | 26.8k / -18.2k |
| e a + NPA04 key pair | +4362k | 27.9k | -17.9k | -22.1k | 20.1k / 20.1k | 156.1 | 9, 5 | 9/30 | 69 / 77 / 69% | 27.9k / -17.9k |
| b minus BOND skip | +4315k | 27.3k | -17.0k | -24.0k | 20.7k / 24.0k | 158.1 | 7, 8 | 23/30 | 54 / 50 / 62% | 27.3k / -17.0k |
| f minus DOW dial | +4318k | 27.8k | -20.4k | -23.6k | 20.7k / 20.7k | 155.4 | 5, 5 | 14/30 | 30 / 42 / 46% | 27.8k / -20.4k |

## Plain notes
- (a) NPA10 keys: on v102c NO key helps. All 74 K10 forms leave DD 27.82k and ww -19.20k identical to plain; income -0.1% to -0.8%; the relay-coded K10J pair (gA70K70 + cut15 R0.38) is worse: DD 28.34k (+0.53k, two episodes worse, none better). Keep NPA10 x2 plain. NPA10 itself: DD gain +1.2k, worst week -0.4k, income +1.3%, 8 of 10 episodes better, but the whole DD gain is one day (2026-03-25, +1.2k; nothing left after neutralising it): a real income book, DD effect single-day.
- (b) BOND 15:00 skip: on v102c it costs DD (-0.53k, worst week -2.2k): remove it (b row: DD 27.3k, ww -17.0k, wd -24.0k, income +7k; held-out 7/10 and 8/10, luck 23/30). NP-DOW 0.75 dial: DD effect nil (-0.03k), worst week +1.15k, income -0.2%; 5 of 10 episodes better but the gain left after the top day is negative, knock-out fails: a dial for worst week only, not DD. NPA02 x4: broad and real: +5.2k DD, +6.2k ww, +2.5% income, +4.9k left after the top day, 9 of 10 episodes changed (5 better, 4 worse).
- (c) NPA04 x2 plain on v102c: DD 26.8k (-1.0k), ww -18.2k (+1.0k), wd -22.6k, income +50k (+1.1%), held-out 9/10 and 9/10, luck 24/30 (base dependent: v93 13/30, v96 17/30 transplanted, v102 30/30, v102c 24/30), WF 69 / 88 / 100%, second half DD 26.8k vs 27.8k and ww -18.2k vs -19.2k (the forward row HOLDS on v102c). BUT the DD gain is one day (2026-03-30, +1.0k) and is gone once the deep windows are excluded (25.9k vs 26.0k); the bootstrap says P(NY PM DD lower) 66%, P(score higher) 89%: NPA04 is an income add (+50k) with a one-day DD effect. Knock-out: plain fails at H0 = 05-01 (H2 43%), key pair passes (H2 61%) but the pair has DD 27.9k and luck 9/30.
- Decision-sheet rows: nested picks d or e (10/10, test DD <= a 5); first-half fit picks e (key pair); none of the rows lowers DD outside the deep windows.

## FINAL ADDITIONS (09:03Z; all 259 TL3_EXN_V105_* rows landed)

Row c and the ladders, regenerated by code/nypm/v105_decision.py:
LADDER x1 / x2 / x3 / x5 (Asia R190 K_L, London SN<k>_LO, NY AM FIBcorr ladder TL3_EXN_V105_NYC_L<k>, NY PM ladder):
  v102c: x1 DD 27.8k ww -19.2k | x2 +8293k DD 58.1k ww -41.3k | x3 +12623k DD 85.0k ww -61.5k | x5 +20886k DD 143.1k ww -102.7k
  v102c + NPA04 plain: x1 DD 26.8k ww -18.2k | x2 +8380k DD 56.0k ww -39.2k | x3 +12770k DD 81.9k ww -58.4k | x5 +21112k DD 137.9k ww -97.6k

| row | income | DD | ww | wd | L13 / L26 DD | score | held-out score, DD | luck | WF all / L26 / L13 | 2nd-half DD / ww |
|---|---|---|---|---|---|---|---|---|---|---|
| a v102c | +4308k | 27.8k | -19.2k | -23.6k | 20.7k / 20.7k | 154.9 | -, - | - | - | 27.8k / -19.2k |
| d a + NPA04 plain | +4358k | 26.8k | -18.2k | -22.6k | 19.6k / 20.1k | 162.7 | 9, 9 | 24/30 | 69 / 88 / 100% | 26.8k / -18.2k |
| e a + NPA04 key pair | +4362k | 27.9k | -17.9k | -22.1k | 20.1k / 20.1k | 156.1 | 9, 5 | 9/30 | 69 / 77 / 69% | 27.9k / -17.9k |
| b minus BOND skip | +4315k | 27.3k | -17.0k | -24.0k | 20.7k / 24.0k | 158.1 | 7, 8 | 23/30 | 54 / 50 / 62% | 27.3k / -17.0k |
| f minus DOW dial | +4318k | 27.8k | -20.4k | -23.6k | 20.7k / 20.7k | 155.4 | 5, 5 | 14/30 | 30 / 42 / 46% | 27.8k / -20.4k |
| c b + NPA04 plain | +4365k | 26.9k | -15.9k | -24.0k | 19.6k / 24.0k | 162.0 | 8, 8 | 24/30 | 66 / 73 / 69% | 26.9k / -15.9k |

- Row c (minus BOND skip + NPA04 plain) is the best row on worst week and score together: +4,365k, DD 26.9k, ww -15.9k (+3.3k vs v102c), wd -24.0k, score 162.0, held-out 8/10 and 8/10, luck 24/30, WF 66 / 73 / 69%, second-half DD 26.9k / ww -15.9k. Row d (NPA04 plain on v102c as built) has the best DD (26.8k) and wd (-22.6k), held-out 9/10 and 9/10, WF 69 / 88 / 100%.
- Ladder (all sessions at x2 / x3 / x5, FIBcorr ladder at the NY AM): v102c DD 58.1k / 85.0k / 143.1k, ww -41.3k / -61.5k / -102.7k; v102c + NPA04 plain 56.0k / 81.9k / 137.9k (about -3.6% at every step), ww -39.2k / -58.4k / -97.6k: the NPA04 plain add scales without turning the ladder worse.
- Caveat for every NPA04 row on v102c: the DD gain is carried by one day (2026-03-30) and disappears outside the deep windows; the add is an income add (+50k) with luck 24/30 (base dependent).
