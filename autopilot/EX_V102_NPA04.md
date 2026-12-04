# EX_V102_NPA04 (EX-NYPM, 4 Dec 2026, order 0320Z): NPA04 x2 rows, knock-out reconciliation, base dependence

## 1. The set as run (TL3_EXN_NP100_ADD_NPA04x2_TG, read from the JSON and the event file; tape/exact engine)
- NPA04 stream MF33: 1,252 entries, 2 lots, stop 25 / target 25 points (rr 1.0), exit_ts = entry + 35 minutes (cell d_x25_T35_cd1), plain ls_mgr rr 1.0, no gb / tr / cut key. Stream day cap [28,000, 8,400] (= 14,000 / 4,200 per lot x 2).
- NY PM layers with NPA04 added (tags MF2 MF3 MF30 MF31 MF33): lay_hooks stack_caps profit = 20,160 (= 11,200 x 18 / 10, 18 lots = MF2 + MF3 + MF30 x4 + MF31 x2 ... as the set sums them) loss 0; dl_hooks book X = 3 close (per book) and stack Y = 6,000 per lot, mode new; sizer thr 0.4 lo 0.5; MF30 NPA02 x4 cap [56,000, 16,800], MF31 NPA10 x2 [28,000, 8,400], MF2 / MF3 [84,000, 25,200].
- The alternative 20 / 20 + 20-minute exit is NOT the passing row.

## 2. Knock-out reconciliation (rule applied: Josh's text: net > 0 in H0, H1, H2 and H1, H2 >= 60% of H0; H0 = newest 6-month, counted back from 2026-10-30)
- My earlier 'knock-out PASS' used a period split of my own (the P0..P4 of the gates run) that does not reproduce the H0..H4 below; it is VOID. With the rule above and H0 = 2026-05-01..2026-10-30, EX-GATE's result reproduces: NPA04 x2 FAILS (H2 = 43% of H0; EX-GATE 39% on its slightly different edge dates). Every KO PASS / no in my 4 Dec gates table (EX_V100_NYPM.md) is replaced by the table below.
- Half-years ($k, exact daily series, Nov 2025 zeroed): H0 2026-05-01..10-30, H1 2025-10-31..2026-04-30, H2 2025-05-01..10-30, H3 2024-10-31..2025-04-30, H4 2024-05-01..10-30.

Delta of each row vs the v102 / v100 NY PM set (identical to 0.1k on v100 and v102: the chop cap sits in NY AM and does not touch the NY PM delta):

| row | H0 / H1 / H2 / H3 / H4 ($k) | H1, H2 vs H0 | knock-out |
|---|---|---|---|
| A NPA04 x2 | +12.7 / +17.1 / +5.5 / +13.1 / +4.4 | H1 135% H2 43% | FAIL |
| A pair ext15tr50+cut15r38 | +13.3 / +17.6 / +8.2 / +8.7 / +4.1 | H1 132% H2 61% | PASS |
| C NPC04 x1 | +16.5 / +5.9 / +0.2 / -22.1 / +5.4 | H1 36% H2 1% | FAIL |
| A+C | +27.9 / +15.5 / +6.6 / -9.9 / +6.5 | H1 56% H2 24% | FAIL |
| A+D | +29.0 / +35.9 / +37.0 / +32.9 / +11.2 | H1 124% H2 127% | PASS |
| C+D | +43.8 / +34.0 / +30.2 / -1.6 / +9.1 | H1 78% H2 69% | PASS |
| A+C+D | +55.9 / +40.3 / +41.9 / +17.9 / +11.4 | H1 72% H2 75% | PASS |

Own streams inside the NPA04 x2 set (x lots, with layers): MF33 NPA04 x2 +12.7 / +4.9 / +7.4 / +13.1 / +4.4 (39% / 58%: fails); MF31 NPA10 x2 +15.1 / +6.4 / +10.0 / +18.0 / +16.3 (42% / 66%: fails on H1); MF30 NPA02 x4 +7.4 / +23.7 / +24.6 / +18.5 / +7.5 (H0 smallest: 322% / 333%, passes); MF2 BOND +77.4 / +29.7 / +42.4 (38% / 55%); MF3 DOW +66.7 / +36.5 / +13.1 (55% / 20%). So the NY PM family itself shows the same recency pattern (best in the newest half): NPA04 is not worse than NPA10 on this rule.

## 3. Reading
- NPA04 x2 plain: KO FAIL (H2 43%). The profit + loss key pair (target x1.5 + trail armed 50% + cut-at 15 min R 0.38) PASSES at +13.3 / +17.6 / +8.2 (H2 61%, margin thin; H3 / H4 +8.7 / +4.1). That key pair is therefore the candidate to carry, not the plain row.
- NPA04 + NPC04 fails (C is negative in H3). A + D and C + D and A + C + D pass the rule but A + C + D has the 2024-02 interplay day (DD 30.9k).
- BASE DEPENDENCE (EX-GATE luck by base: v84 19-23, v93 16, v96 10, v100 30, v102 30). The half-year delta does not depend on the base (same +12.7 / +17.1 / +5.5 on v100 and v102); what moves is the whole-book luck, which passes only on bases that carry NPA10 x2 plus the NY AM chop rule: label for Josh: NPA04 x2 is a base-dependent add (interaction inside the NY PM family), the plain KO fails, only the key pair passes the KO.
- Luck / held-out of the key pair on v93 / v96 not re-run here (EX-GATE owns the luck runs); v102 + plain NPA04 x2 (EX-FIT v101): +4,407k / DD 23.9k / ww -15.0k / wd -22.6k, luck 29-30 / 30.

## HALF-YEAR TABLE, books added since v84 (EX-NYPM, order follow-up 1; own series in-set with layers, $k, exact; H0 = 2026-05-01..10-30, H1 = 2025-10-31..2026-04-30, H2 = 2025-05-01..10-30, H3 = 2024-10-31..2025-04-30, H4 = 2024-05-01..10-30). Rule tested: profit > 0 in H0, H1, H2 AND H1 >= 0.6 x H0 AND H2 >= 0.6 x H0 (ratios H1 / H0 and H2 / H0 of the series). The removal-delta columns (v102 with minus without the book) fill when the removal runs land (rows TL3_EXN_RM_*).
| book (set tag) | OWN series H0 / H1 / H2 / H3 / H4 ($k) | H1/H0, H2/H0 | own KO | v102 REMOVAL delta H0..H4 (base - base without the book) | H1/H0, H2/H0 | delta KO |
|---|---|---|---|---|---|---|
| NPA02 x4 (NP MF30) | +7.4 / +21.0 / +24.6 / +18.5 / +7.5 | 285% / 333% | PASS | removal run not made | | - |
| NPA10 x2 (NP MF31) | +15.1 / +7.1 / +10.0 / +18.0 / +16.3 | 47% / 66% | FAIL | removal run not made | | - |
| NPA04 x2 (NP MF33) | +12.7 / +4.9 / +7.4 / +13.1 / +4.4 | 39% / 58% | FAIL | +12.7 / +17.1 / +5.5 / +13.1 / +4.4 | 135% / 43% | FAIL (NPA04 added on v102 = A - NP set) |
| V3C18d15 x4 (AS MF12) | +31.4 / +56.2 / +25.6 / +6.8 / +30.6 | 179% / 82% | PASS | removal run not made | | - |
| V3B16 x3 (AS MF11) | +13.0 / +43.8 / +22.9 / +22.3 / +12.8 | 337% / 176% | PASS | removal run not made | | - |
| V2_pnf_7_1 x3 (AS MF10) | +28.4 / +37.9 / +12.3 / +24.8 / +7.1 | 133% / 43% | FAIL | removal run not made | | - |
| NP-BOND (NP MF2) | +77.4 / +21.7 / +44.3 / +33.8 / +33.3 | 28% / 57% | FAIL | removal run not made | | - |
| NP-DOW (NP MF3) | +66.7 / +34.2 / +13.1 / +48.0 / +117.6 | 51% / 20% | FAIL | removal run not made | | - |
| NMD03 x16 (NY AM MF11) | +116.0 / +138.4 / +79.9 / +59.0 / +83.5 | 119% / 69% | PASS | removal run not made | | - |
| NMA06 x5 (NY AM MF8) | +89.0 / +43.2 / +28.1 / +66.2 / +41.2 | 49% / 32% | FAIL | removal run not made | | - |
| NMC01 x4 (NY AM MF6) | +75.1 / +40.8 / +119.5 / +55.4 / +30.9 | 54% / 159% | FAIL | removal run not made | | - |
| LNA03 x4 (LO MF11) | +28.3 / +11.1 / +21.4 / +29.4 / +16.4 | 39% / 76% | FAIL | removal run not made | | - |

## REMOVAL RUNS AND v102 ROWS (EX-NYPM, 03:39Z; code/nypm/rm_table.py; Asia removal rows still queued, rerun the script to fill the three Asia delta cells)
| book (set tag) | OWN series H0 / H1 / H2 / H3 / H4 ($k) | H1/H0, H2/H0 | own KO | v102 REMOVAL delta H0..H4 (base - base without the book) | H1/H0, H2/H0 | delta KO |
|---|---|---|---|---|---|---|
| NPA02 x4 (NP MF30) | +7.4 / +21.0 / +24.6 / +18.5 / +7.5 | 285% / 333% | PASS | -5.1 / +21.2 / +30.4 / +34.3 / +7.5 | -413% / -593% | FAIL |
| NPA10 x2 (NP MF31) | +15.1 / +7.1 / +10.0 / +18.0 / +16.3 | 47% / 66% | FAIL | +1.2 / +9.2 / +11.9 / +13.2 / +15.4 | 768% / 1000% | PASS |
| NPA04 x2 (NP MF33) | +12.7 / +4.9 / +7.4 / +13.1 / +4.4 | 39% / 58% | FAIL | +12.7 / +17.1 / +5.5 / +13.1 / +4.4 | 135% / 43% | FAIL (NPA04 added on v102 = A - NP set) |

V102 ROWS (held-out vs v102 as built; ladder; luck vs v102)
| row | income | % v102 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| v102 as built (chop cap 3 + NPA10 x2) | +4357k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 0/10, 10/10 | 0/30 |
| v102 minus NPA10 x2 | +4304k | 98.8% | 24.7k | -16.4k | -24.7k | 19.8k / 20.1k | 174.5 | 0/10, 2/10 | 29/30 |
| v102 + NPA04 x2 plain | +4407k | 101.1% | 23.9k | -15.0k | -22.6k | 19.6k / 20.1k | 184.2 | 8/10, 7/10 | 30/30 |
| v102 + NPA04 x2 key pair | +4411k | 101.2% | 23.7k | -15.3k | -22.1k | 20.1k / 20.1k | 186.3 | 8/10, 7/10 | 30/30 |

WF equal-DD vs v102 (all / L26 / L13)
  v102 as built (chop cap 3 + NPA10 x2)        0% / 0% / 0%
  v102 minus NPA10 x2                          25% / 35% / 23%
  v102 + NPA04 x2 plain                        64% / 77% / 77%
  v102 + NPA04 x2 key pair                     67% / 73% / 62%

LADDER x1 / x2 / x3 / x5 (DD ratio to x1)
  v102 minus NPA10 x2: x2 +8266k DD 48.4k ww -30.6k wd -46.4k | x3 +12588k DD 72.7k ww -46.2k wd -69.3k | x5 +20916k DD 120.3k ww -76.8k wd -115.8k
  v102 + NPA04 x2 key pair: x2 +8433k DD 46.6k ww -30.7k wd -43.5k | x3 +12842k DD 68.6k ww -46.2k wd -64.3k | x5 +21238k DD 113.0k ww -76.9k wd -107.8k
  v102 + NPA04 x2 + NPD09 x2 (A+D): x2 +8609k DD 47.4k ww -36.2k wd -46.6k | x3 +13075k DD 71.3k ww -54.5k wd -68.9k | x5 +21657k DD 118.0k ww -90.8k wd -115.6k

READING. Removal delta = whole-book exact series of v102 minus the same book set without the stream. NPA10 x2: delta +1.2 / +9.2 / +11.9 / +13.2 / +15.4k: passes the ratio rule only because H0 is near zero (the ratios 768% / 1000% are meaningless); its value is oldest-heavy and almost nothing in the last 6 months: whole-book, NPA10 is worth +53k income and -0.3k DD / -0.5k worst week / -1.1k worst day, held-out DD 10/10 on the base, but v102 minus NPA10 has luck 29/30, WF 25%. NPA02 x4: own passes; its REMOVAL delta is -5.1k in H0 (whole-book net negative in the last 6 months, positive earlier): FAIL on the delta. 
OPTIONS for Josh (exact, v102 base): (a) v102 as built: +4,357k / DD 24.4k / ww -15.9k / wd -23.6k / score 178.4. (b) v102 minus NPA10 x2 (chop cap 3 alone): +4,304k (98.8%) / DD 24.7k / ww -16.4k / wd -24.7k / 174.5; held-out DD 2/10, WF 25%, luck 29/30; ladder x2 DD 48.4k, x3 72.7k, x5 120.3k. (c) v102 + NPA04 x2 plain: +4,407k / 23.9k / -15.0k / -22.6k / 184.2, knock-out FAIL (H2 43%), held-out 8/10 and 7/10, luck 30, WF 64 / 77 / 77. (d) v102 + NPA04 x2 key pair: +4,411k / 23.7k / -15.3k / -22.1k / 186.3, knock-out PASS (H2 61%, thin), held-out 8/10, 7/10, luck 30, WF 67 / 73 / 62; ladder x2 DD 46.6k, x3 68.6k, x5 113.0k. (e) v102 + NPA04 + NPD09 x2: x2 / x3 / x5 DD 47.4k / 71.3k / 118.0k, ww -36.2k at x2.
WHICH ROW THE RULE SUPPORTS: only (d) passes the knock-out on its delta; NPA10 is neither supported nor contradicted (its own series fails on H1, 47%, its removal delta passes only by a near-zero H0); removing it costs 53k income and worsens DD, ww, wd, so (b) is not supported by the numbers. The lead's DD 24.66k for the minus-NPA10 row reproduces as 24.7k.

## ALL-BOOK REMOVAL TABLE, NPA02 VARIANTS, NY PM NEW BOOKS (EX-NYPM, 03:55Z snapshot; regenerate with code/nypm/rm_table2.py; NMA04 / LNH07 / NPA10 off also in EX-FIT's TL3_EXF_R344_* rows via code/ex_fit/r346_read.py; London, Asia and several NPD rows still landing)
ALL-BOOK TABLE (own series in-set; removal delta = v102 minus v102 without the book)
| book | own H0 / H1 / H2 / H3 / H4 | own ratios | own KO | removal delta H0..H4 | ratios | delta KO | whole-book effect of removing: income / DD / ww |
|---|---|---|---|---|---|---|---|
| AS MF1 (ASL_F2_MF1) | +14.1 / +38.2 / +32.0 / +19.2 / +15.0 | 271% / 227% | PASS | not landed | | | | |
| AS MF2 (ASL_F2_MF2) | +89.6 / +60.0 / +81.9 / +59.5 / +55.2 | 67% / 91% | PASS | not landed | | | | |
| AS MF3 (ASL_F2_MF3) | +31.7 / +30.5 / +6.6 / +15.1 / +8.8 | 96% / 21% | FAIL | not landed | | | | |
| AS MF4 (V3A21 x8) | +50.6 / +34.5 / +61.6 / +60.0 / +40.0 | 68% / 122% | PASS | not landed | | | | |
| AS MF10 (V2_pnf_7_1 x3) | +28.4 / +37.9 / +12.3 / +24.8 / +7.1 | 133% / 43% | FAIL | not landed | | | | |
| AS MF11 (V3B16 x3) | +13.0 / +43.8 / +22.9 / +22.3 / +12.8 | 337% / 176% | PASS | not landed | | | | |
| AS MF12 (V3C18d15 x4) | +31.4 / +56.2 / +25.6 / +6.8 / +30.6 | 179% / 82% | PASS | not landed | | | | |
| LO MF5 (LNC08 x2) | +19.9 / +10.8 / +36.0 / +29.7 / +16.8 | 54% / 181% | FAIL | not landed | | | | |
| LO MF7 (LNB09 x2) | +13.6 / +34.7 / +15.7 / +1.3 / +18.1 | 256% / 116% | PASS | not landed | | | | |
| LO MF9 (LNB07 x3) | +17.4 / +25.3 / +22.4 / +28.5 / +12.4 | 145% / 128% | PASS | not landed | | | | |
| LO MF11 (LNA03 x4) | +28.3 / +11.1 / +21.4 / +29.4 / +16.4 | 39% / 76% | FAIL | not landed | | | | |
| LO MF13 (LNB04 x2) | +18.9 / +14.7 / +13.9 / +14.8 / +6.8 | 78% / 73% | PASS | not landed | | | | |
| LO MF14 (LNH07) | +18.8 / +13.4 / +3.6 / +2.8 / +3.8 | 71% / 19% | FAIL | not landed | | | | |
| NY MF1 (FIB lots2) | +78.6 / +82.2 / +49.8 / +134.7 / +9.4 | 105% / 63% | PASS | +59.7 / +100.7 / +35.1 / +128.5 / -10.6 | 169% / 59% | FAIL | -331k / +4.5k / -1.9k |
| NY MF6 (NMC01 x4) | +75.1 / +40.8 / +119.5 / +55.4 / +30.9 | 54% / 159% | FAIL | +76.5 / +47.0 / +117.4 / +56.8 / +32.3 | 61% / 153% | PASS | -347k / +4.4k / -4.6k |
| NY MF7 (NMA04) | +15.2 / +1.2 / +9.6 / -1.9 / +21.9 | 8% / 64% | FAIL | +22.1 / -2.0 / +12.8 / +10.8 / +19.3 | -9% / 58% | FAIL | -66k / +0.8k / +1.3k |
| NY MF8 (NMA06 x5) | +89.0 / +43.2 / +28.1 / +66.2 / +41.2 | 49% / 32% | FAIL | +89.6 / +47.5 / +31.0 / +61.7 / +41.2 | 53% / 35% | FAIL | -318k / +5.7k / -3.7k |
| NY MF11 (NMD03 x16) | +116.0 / +138.4 / +79.9 / +59.0 / +83.5 | 119% / 69% | PASS | +111.5 / +135.5 / +79.4 / +58.3 / +82.6 | 122% / 71% | PASS | -572k / +5.1k / -8.0k |
| NP MF2 (NP-BOND) | +77.4 / +21.7 / +44.3 / +33.8 / +33.3 | 28% / 57% | FAIL | not landed | | | | |
| NP MF3 (NP-DOW) | +66.7 / +34.2 / +13.1 / +48.0 / +117.6 | 51% / 20% | FAIL | not landed | | | | |
| NP MF30 (NPA02 x4) | +7.4 / +21.0 / +24.6 / +18.5 / +7.5 | 285% / 333% | PASS | -5.1 / +21.2 / +30.4 / +34.3 / +7.5 | -413% / -593% | FAIL | -104k / +0.5k / -1.3k |
| NP MF31 (NPA10 x2) | +15.1 / +7.1 / +10.0 / +18.0 / +16.3 | 47% / 66% | FAIL | +1.2 / +9.2 / +11.9 / +13.2 / +15.4 | 768% / 1000% | PASS | -54k / +0.2k / -0.4k |

NPA02 VARIANTS on v102 (exact; delta = variant NP set minus v102 NP set, H0..H4)
| row | income | % v102 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| v102 as built (NPA02 x4, tr + cut keys) | +4357k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 0/10, 10/10 | 0/30 | delta +0.0 / +0.0 / +0.0 / +0.0 / +0.0 | 0% / 0% KO FAIL |
| NPA02 lots 2 | +4307k | 98.8% | 23.7k | -14.1k | -23.6k | 20.5k / 20.5k | 181.5 | 5/10, 8/10 | 30/30 | delta -5.0 / -11.9 / -13.2 / -9.2 / -3.7 | 235% / 262% KO FAIL |
| NPA02 lots 3 | +4354k | 99.9% | 24.4k | -15.4k | -23.6k | 20.7k / 20.7k | 178.3 | 3/10, 10/10 | 8/30 | delta +0.5 / -0.3 / -2.0 / -0.4 / -0.3 | -63% / -414% KO FAIL |
| NPA02 lots 5 | +4403k | 101.0% | 25.4k | -17.4k | -23.6k | 20.9k / 20.9k | 173.6 | 4/10, 2/10 | 9/30 | delta +4.2 / +12.0 / +9.3 / +9.4 / +3.4 | 287% / 222% KO PASS |
| NPA02 x4 key C15_50 | +4369k | 100.3% | 24.4k | -15.3k | -23.6k | 19.6k / 23.4k | 178.9 | 6/10, 6/10 | 19/30 | delta +1.1 / +0.6 / +2.4 / +0.6 / +7.6 | 50% / 212% KO FAIL |
| NPA02 x4 key G50_75C15 | +4349k | 99.8% | 24.4k | -16.4k | -23.6k | 20.5k / 20.5k | 178.1 | 3/10, 8/10 | 28/30 | delta +8.7 / +0.3 / -3.8 / -3.2 / +4.0 | 3% / -44% KO FAIL |
| NPA02 x4 key G50_75 | +4350k | 99.8% | 24.4k | -16.2k | -23.6k | 20.5k / 20.5k | 178.1 | 3/10, 8/10 | 28/30 | delta +10.0 / +0.1 / -4.4 / -3.2 / +3.5 | 1% / -44% KO FAIL |
| NPA02 x4 key TR50_10 | +4356k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 0/10, 10/10 | 0/30 | delta -0.1 / +0.0 / -0.1 / -0.2 / -0.1 | -0% / 67% KO FAIL |
| NPA02 x4 key G75_90C30 | +4363k | 100.1% | 24.4k | -15.8k | -23.6k | 19.8k / 19.8k | 178.7 | 3/10, 6/10 | 26/30 | delta +21.5 / -3.5 / -2.8 / +1.1 / -0.2 | -16% / -13% KO FAIL |
| NPA02 x4 key G50_50 | +4351k | 99.9% | 24.4k | -16.4k | -23.6k | 20.7k / 20.7k | 178.2 | 4/10, 7/10 | 28/30 | delta +8.6 / -6.8 / -7.8 / -0.7 / +3.4 | -80% / -91% KO FAIL |
| v102 minus NPA02 x4 | +4253k | 97.6% | 24.9k | -17.2k | -23.6k | 20.2k / 20.5k | 170.6 | 1/10, 4/10 | 28/30 | delta +5.1 / -21.2 / -30.4 / -34.3 / -7.5 | -413% / -593% KO FAIL |

NY PM NEW BOOKS exact on v102 (adds as MF33)
| row | income | % v102 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| NPD20x1 | +4366k | 100.2% | 24.7k | -15.8k | -24.0k | 20.3k / 20.3k | 176.7 | 2/10, 2/10 | 22/30 | delta -18.8 / +25.3 / +7.6 / -22.3 / +5.0 | -134% / -40% KO FAIL |
| NPD13x1 | +4396k | 100.9% | 24.3k | -16.7k | -24.0k | 20.3k / 20.3k | 180.8 | 5/10, 6/10 | 27/30 | delta -6.0 / +28.2 / +11.0 / -12.8 / +5.9 | -471% / -183% KO FAIL |
| NPD22x1 | +4294k | 98.5% | 26.4k | -17.0k | -20.4k | 21.3k / 21.3k | 162.6 | 2/10, 2/10 | 18/30 | delta -21.4 / -20.1 / +4.2 / -22.4 / +3.9 | 94% / -20% KO FAIL |
| NPD23x1 | not landed |
| NPD27x2 | not landed |
| NPD25x1 | not landed |
| NPD10x1 | not landed |
| NPD26x1 | not landed |
| NPC05x1 | not landed |
| NPB04x1 | not landed |

READING (snapshot). NPA02: lots 2 = +4,307k (98.8%) / DD 23.7k (-0.7k) / ww -14.1k (+1.8k) / wd unchanged, held-out 5/10 and 8/10, luck 30/30: a lower-DD and lower-worst-week version at 1.2% income cost, the own series is half the x4 (own KO unchanged: PASS). Lots 3 and 5 and the key variants do not beat x4 on DD and ww (key C15_50: ww -15.3k, +0.4k income, luck 19; G75_90C30: L13 DD 19.8k, KO fail by H1/H2 ratio). The delta KO of the lots / key rows is not a book test (variant minus base). v102 minus NPA02: income -104k, DD +0.5k, ww -1.3k, held-out 1/10 and 4/10: removal costs; the H0 negative is the 2026-06-09 halt interaction (-13.6k). NY AM removals: NMD03 x16 passes both (delta 122% / 71%), NMC01 delta passes (61% / 153%) though own fails, FIB fails on delta (H2 59%), NMA06 fails both (53% / 35%), NMA04 fails (H1 -9%). Whole-book effect of removing any NY AM book raises DD by 4-5k except NMA04 (+0.8k, ww +1.3k better without it: NMA04 off is the candidate). NY PM new books (exact): NPD20 / NPD13 / NPD22 all fail the delta KO (H0 negative) despite the linear screen: exact layer interplay differs from linear. 

## NY PM NEW BOOKS, exact on v102 (final of this round; EX-NYPM 04:05Z)
|---|---|---|---|---|---|---|---|
| row | income | % v102 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
| NPD20x1 | +4366k | 100.2% | 24.7k | -15.8k | -24.0k | 20.3k / 20.3k | 176.7 | 2/10, 2/10 | 22/30 | delta -18.8 / +25.3 / +7.6 / -22.3 / +5.0 | -134% / -40% KO FAIL |
| NPD13x1 | +4396k | 100.9% | 24.3k | -16.7k | -24.0k | 20.3k / 20.3k | 180.8 | 5/10, 6/10 | 27/30 | delta -6.0 / +28.2 / +11.0 / -12.8 / +5.9 | -471% / -183% KO FAIL |
| NPD22x1 | +4325k | 99.3% | 25.5k | -17.0k | -20.4k | 21.3k / 21.3k | 169.5 | 2/10, 2/10 | 18/30 | delta -21.4 / +10.9 / +4.2 / -22.4 / +3.9 | -51% / -20% KO FAIL |
| NPD23x1 | +4326k | 99.3% | 25.5k | -14.9k | -23.5k | 19.9k / 20.8k | 169.6 | 2/10, 2/10 | 17/30 | delta -23.9 / +12.8 / -0.4 / -31.0 / +6.2 | -54% / 2% KO FAIL |
| NPD27x2 | +4347k | 99.8% | 24.4k | -15.5k | -23.6k | 20.1k / 20.3k | 178.0 | 9/10, 7/10 | 15/30 | delta +2.5 / +5.9 / -0.2 / -0.2 / +2.8 | 238% / -6% KO FAIL |
| NPD25x1 | +4332k | 99.4% | 25.5k | -15.3k | -22.9k | 21.0k / 21.0k | 169.7 | 3/10, 2/10 | 17/30 | delta -21.7 / +13.4 / -1.1 / -16.9 / -2.7 | -62% / 5% KO FAIL |
| NPD10x1 | +4395k | 100.9% | 26.9k | -16.7k | -25.0k | 21.0k / 21.0k | 163.3 | 2/10, 1/10 | 10/30 | delta -5.9 / +31.9 / +10.7 / -17.4 / +8.6 | -543% / -183% KO FAIL |
| NPD26x1 | +4327k | 99.3% | 25.5k | -15.6k | -22.9k | 21.0k / 21.0k | 169.5 | 3/10, 2/10 | 17/30 | delta -23.0 / +14.2 / -0.2 / -19.7 / -2.0 | -62% / 1% KO FAIL |
| NPC05x1 | +4309k | 98.9% | 26.9k | -20.5k | -20.7k | 20.7k / 20.7k | 160.5 | 2/10, 2/10 | 24/30 | delta -28.7 / +1.4 / +12.7 / -33.6 / +3.6 | -5% / -44% KO FAIL |
| NPB04x1 | +4451k | 102.2% | 30.4k | -15.7k | -24.7k | 23.1k / 24.7k | 146.3 | 1/10, 1/10 | 8/30 | delta +8.6 / +45.1 / +14.9 / -12.5 / +11.9 | 525% / 174% KO PASS |

READING: of 10 exact adds only NPB04 x1 passes the knock-out on its delta (H0 +8.6k, H1 +45.1k, H2 +14.9k) and it is a DD book in the wrong direction (DD 30.4k, luck 8/30, held-out 1/10). NPD27 x2 is neutral (DD 24.4k, ww -15.5k, held-out 9/10 and 7/10, luck 15/30, KO fail by H2 -6%). No no-L2 NY PM book clears KO + DD on v102; the linear screen overstates (exact layer interplay). Asia / London removal rows (TL3_EXN_RM_AS_*, _LO_*) are still queued: rerun code/nypm/rm_table2.py.

## CHECK 0435Z: NPA04 signal 2026-11-06 12:03 ET (bar 423622), tm180, EX-NYPM tape chain (code: scratchpad chk.py, th_grid triggers_b impl_um / core)
Bars are RAW trade-print bars, NOT back-adjusted: tm180 built from /_bars/trades (px ticks x 0.25, constant instrument id 261401 on 5-6 Nov), bucket = floor(ts / 180 s) on the UTC epoch grid, o = first print, c = last print of the bucket, h / l = extreme prints; no iid in the bar frame so adj = 0 on every bar; roll prints are ignored for time bars (earlier contract rolls are stitched raw: irrelevant on 6 Nov, the last roll is > 16,000 bars back).
MACD = EMA12 - EMA26 of the close, signal = EMA9 of MACD; every EMA alpha = 2 / (n + 1), SEED = the first value of the series (pandas ewm adjust=False), run continuously over the whole row from 2023-04-02 (426,022 bars, no reset at session or day start; weekend / maintenance gaps are simply absent bars). sigcross = edge of (macd > signal) / (macd < signal); first 35 bars (s + g) suppressed.
| bar | time ET (close) | close | high | low | MACD | signal | hist (MACD - signal) | CCI(14) |
|---|---|---|---|---|---|---|---|---|
| 423620 | 11:57:00 | 27267.50 | 27294.00 | 27256.50 | 17.6355 | 12.7937 | +4.8418 | 58.11 |
| 423621 | 12:00:00 | 27266.00 | 27275.50 | 27235.75 | 17.6495 | 13.7649 | +3.8846 | 25.73 |
| 423622 | 12:03:00 | 27219.25 | 27269.75 | 27203.75 | 13.7299 | 13.7579 | -0.0280 | -78.66 |
| 423623 | 12:06:00 | 27195.75 | 27224.50 | 27168.25 | 8.6279 | 12.7319 | -4.1039 | -196.94 |
| 423624 | 12:09:00 | 27191.50 | 27235.75 | 27186.75 | 4.1933 | 11.0242 | -6.8309 | -135.13 |
(bar 423619, 11:54: close 27288.50, hist +5.6252, CCI +57.73.) On my chain the MACD signal-line cross is ON bar 423622 (hist +3.88 -> -0.028) and the CCI zero cross is on the same bar (+25.7 -> -78.7).
Warm-up: the result is converged after ~100 bars of history (EMA26 seed weight < 1e-3 after 90 bars): seeding the EMAs 100 / 150 / 200 / 300 / 500 / 1000 / 3000 / 20000 bars before the bar gives hist at 423622 of -0.0272 / -0.0274 / -0.0280 (all negative = cross). Only a seed shorter than ~60 bars moves it (60 bars: -0.147, still a cross). So the relay's +0.030 is NOT a warm-up or seed effect on that scale; it is a difference of +0.058 in hist: hist sensitivity to the current close = (2/13 - 2/27) x (1 - 2/10) = 0.0638 per point, so the relay's bar-12:03 close (or a recent close) differs from mine by about +0.9 point (3-4 ticks) - for example the relay using the last tick before 12:03:00 vs my last print of the bucket [12:00:00, 12:03:00), a different bar boundary (prints stamped exactly on the second boundary, ts_event vs ts_recv), or a differently built bar 423621 / 423620. This bar is the knife-edge case (|hist| = 0.03): it flips with a 1-point close difference. Ask the relay for its closes of bars 423619..423622 to compare with the column above; CORRECTION of my first wording: the other 5 listed signals are NOT large-margin either. Hist previous bar -> signal bar / CCI previous -> signal bar: 423646 (13:15) -0.722 -> +2.539 / -14.3 -> +43.3; 423688 (15:21) +1.475 -> -0.949 / +26.2 -> -49.8; 424134 (11-09 14:39) -2.556 -> +4.664 / -7.9 -> +315.5; 424595 (11-10 14:42) +0.022 -> -0.776 / +8.3 -> -10.8; 424602 (11-10 15:03) +0.571 -> -2.525 / +70.5 -> -34.8. Bars 424595 (previous hist +0.022) and 423646 (previous hist -0.722) are also near-edge on the previous bar, but the cross itself is unambiguous (|hist| >= 0.7 on the signal bar); 423622 is the only one whose signal-bar hist is within 0.03 of zero.

## DAY-HALT STRUCTURE LEVER on v102 (EX-NYPM 04:16Z; code/nypm/rm_table3.py, sets TL3_EXN_HALT_*; exact, whole book). Mechanism: the stack halt compares the SUM of day P&L of the governed books with -Y x (base lots of the book being checked), so a 2-lot book (NPA10) / 4-lot (NPA02) check fires at -12k / -24k while BOND / DOW (4 / 6 lots) would need -24k / -36k: the smallest book's check decides; variants test removing the small books from the stack tags, no stack hook, mode close, Y 8000 / 10000.

READING. No variant lowers DD or worst week at income >= 97% on either base: every variant that releases the small books lifts income by +0.4 to +0.6% (+21k to +28k, H0 +13.3k: the 2026-06-09 day) but raises DD from 24.4k to 24.7k and worst day from -23.6k to -24.7k (base B); with NPA04 added (base A) DD stays 23.9k, ww -15.0k, wd -22.6k -> -23.7k, income -0.1% and luck 18-21/30. Stack mode close (flat) lowers worst day -23.6k -> -22.2k (+1.4k) at DD 24.4k and income 98.6%, held-out 3/10 and 8/10, luck 29/30, WF 25 / 19 / 15%, but its deltas are negative in H3 (-41.1k) and H4: not a DD lever either. The halt is protective on other days (H1, H4 deltas negative for the tags-removed forms), so the 06-09 loss is the price of a rule that pays elsewhere. Held-out DD 5/10, luck 0-3/30 for the income-only variants: no variant passes the gates. Not recommended; the lever as designed does not give a lower DD / ww. (Alternatives not tested: threshold on the sum of governed lots, i.e. the code change: Y x total governed lots, would make the check independent of which book checks.)

## NP-DOW REPLACEMENT SWAPS on v102 (EX-NYPM 04:32Z; order 0435Z task A; code/nypm/dow_pool.py, build_dow_swap.py, rm_table4.py; pool = 59 exact NY PM cells, 8 pass H0..H4 all positive and H1..H4 >= 60% of H0: NPA10 (in base), NPB04, NPD10, NPD16, NPD20, NPB01, NPD19, NPD26 - table autopilot/session_proc/DOW_POOL_H.csv; all 19 swap sets exact, sorted by DD)

| row | income | % v102 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck | WF | delta H0..H4 | KO |
| half | +4206k | 96.5% | 27.6k | -18.3k | -22.0k | 21.3k / 21.3k | 152.3 | 5/10, 5/10 | 30/30 | 37% / 35% / 31% | -20.2 / -16.4 / -7.3 / -6.7 / -55.2 | 81% / 36% | FAIL |
| half_NPD10x2 | +4301k | 98.7% | 28.7k | -19.1k | -24.4k | 21.3k / 21.3k | 149.9 | 6/10, 6/10 | 23/30 | 46% / 58% / 46% | -3.5 / +7.7 / +9.1 / +10.8 / -41.9 | -220% / -258% | FAIL |
| half_NPB04x1 | +4304k | 98.8% | 31.2k | -18.1k | -24.7k | 23.7k / 24.7k | 137.7 | 0/10, 0/10 | 16/30 | 28% / 23% / 8% | -13.0 / +31.8 / +13.9 / -18.9 / -43.1 | -245% / -107% | FAIL |
| half_NPD16x3 | +4319k | 99.1% | 33.0k | -20.4k | -24.3k | 19.9k / 20.1k | 131.0 | 6/10, 6/10 | 18/30 | 52% / 54% / 62% | -3.0 / +5.8 / +24.3 / +14.9 / -47.1 | -194% / -811% | FAIL |
| half_NPB04x2 | +4361k | 100.1% | 34.1k | -18.1k | -22.4k | 23.7k / 23.7k | 127.9 | 1/10, 0/10 | 8/30 | 34% / 38% / 31% | +2.1 / +14.3 / +32.8 / +15.0 / -34.5 | 694% / 1585% | PASS |
| off_NPD20x5 | +4146k | 95.2% | 36.7k | -19.8k | -25.5k | 23.8k / 23.8k | 113.0 | 1/10, 2/10 | 30/30 | 31% / 35% / 31% | -30.1 / -4.4 / +19.6 / -22.2 / -104.1 | 14% / -65% | FAIL |
| off_NPD20x3 | +4090k | 93.9% | 37.7k | -20.6k | -24.3k | 21.0k / 22.7k | 108.6 | 5/10, 5/10 | 29/30 | 31% / 35% / 23% | -42.0 / -15.3 / +10.0 / -28.2 / -111.5 | 36% / -24% | FAIL |
| off_NPD26x5 | +4036k | 92.6% | 39.0k | -21.3k | -22.0k | 23.4k / 23.4k | 103.6 | 1/10, 2/10 | 27/30 | 25% / 35% / 15% | -48.7 / -23.8 / +8.0 / -22.6 / -127.7 | 49% / -16% | FAIL |
| off | +3968k | 91.1% | 39.6k | -22.3k | -22.0k | 22.4k / 22.4k | 100.1 | 1/10, 3/10 | 27/30 | 21% / 23% / 8% | -71.9 / -40.7 / -8.9 / -38.5 / -127.0 | 57% / 12% | FAIL |
| off_NPD10x2 | +4073k | 93.5% | 40.7k | -23.1k | -24.4k | 22.4k / 22.4k | 100.1 | 3/10, 4/10 | 27/30 | 28% / 27% / 8% | -48.1 / -10.3 / +6.2 / -21.5 / -116.5 | 21% / -13% | FAIL |
| off_NPD10x4 | +4167k | 95.6% | 41.8k | -23.9k | -26.7k | 22.4k / 22.4k | 99.7 | 4/10, 4/10 | 24/30 | 36% / 42% / 31% | -30.4 / +15.0 / +22.3 / -4.5 / -106.4 | -49% / -73% | FAIL |
| off_NPB04x1 | +4111k | 94.3% | 43.3k | -22.0k | -24.7k | 24.8k / 24.8k | 95.0 | 1/10, 1/10 | 22/30 | 25% / 12% / 0% | -51.2 / +14.1 / +12.9 / -34.2 / -111.1 | -27% / -25% | FAIL |
| off_NPB01x3 | +4039k | 92.7% | 44.5k | -24.7k | -23.0k | 22.4k / 22.4k | 90.8 | 2/10, 3/10 | 18/30 | 22% / 23% / 8% | -50.2 / -21.4 / +1.5 / -34.9 / -109.4 | 43% / -3% | FAIL |
| off_NPD16x3 | +4090k | 93.9% | 44.7k | -24.3k | -24.3k | 21.0k / 21.1k | 91.5 | 3/10, 3/10 | 22/30 | 33% / 27% / 15% | -46.2 / -15.4 / +20.3 / -15.3 / -121.7 | 33% / -44% | FAIL |
| off_NPB04x2 | +4121k | 94.6% | 46.1k | -24.1k | -22.4k | 24.8k / 24.8k | 89.4 | 0/10, 0/10 | 13/30 | 27% / 19% / 15% | -47.7 / -3.6 / +20.1 / -19.9 / -100.7 | 8% / -42% | FAIL |
| off_NPD19x5 | +4083k | 93.7% | 46.3k | -25.6k | -19.9k | 23.6k / 25.6k | 88.2 | 0/10, 0/10 | 24/30 | 25% / 27% / 0% | -43.1 / -14.9 / +21.7 / +0.2 / -117.9 | 35% / -50% | FAIL |
| off_NPB01x5 | +4070k | 93.4% | 47.1k | -26.0k | -23.5k | 22.4k / 22.4k | 86.4 | 2/10, 3/10 | 13/30 | 25% / 31% / 15% | -41.3 / -12.3 / +6.6 / -33.4 / -101.5 | 30% / -16% | FAIL |
| off_NPD16x5 | +4140k | 95.0% | 47.2k | -25.4k | -25.5k | 23.8k / 23.8k | 87.7 | 2/10, 2/10 | 21/30 | 31% / 23% / 15% | -37.0 / -4.6 / +35.9 / -9.0 / -119.7 | 12% / -97% | FAIL |
| off_NPB04x3 | +4261k | 97.8% | 49.7k | -28.0k | -24.8k | 29.2k / 29.2k | 85.7 | 0/10, 0/10 | 12/30 | 27% / 23% / 15% | -25.9 / +33.2 / +51.1 / -17.4 / -77.5 | -128% / -197% | FAIL |

READING. NO swap works: none of the 19 rows has income >= 97% and a lower DD or ww than v102 (24.4k / -15.9k). NP-DOW is worth +398k of the 4,357k and anchors the book: dropping it costs 8.9% income and raises DD to 39.6k (worst week -22.3k, worst day -22.0k); halving it costs 3.5% income and DD 27.6k. Every candidate replacement at lots that restore income >= 97% (NPB04 x3: 97.8%, DD 49.7k, ww -28.0k) carries a larger DD than DOW's own: the candidates are lower-R books whose lots have to be scaled 3-5x and their losses cluster with BOND / the other books (held-out DD 0/10 to 4/10). The only knock-out PASS (halve DOW + NPB04 x2: delta +2.1 / +14.3 / +32.8k) has DD 34.1k, held-out DD 0/10 and luck 8/30. NP-DOW stays; its recency (own H0 +66.7k, H1 +34.2k, H2 +13.1k; H2 = 20% of H0 fails the rule) is a feature of the book as the strongest recent book, not of the older half-years. A replacement search with L2 cells or other sessions' cells moved into NY PM is not covered here.

## NPA02 LOTS 2 FULL DOSSIER on v102 and FINAL halt rows (EX-NYPM 05:35Z; code/nypm/rm_table3.py; all sets landed)
### base B = v102 NY PM set as built (NPA10 + NPA02, no NPA04)
| row | income | % base | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---| WF | delta H0..H4 | KO |
| as built | +4357k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 0/10, 10/10 | 0/30 | 0% / 0% / 0% | +0.0 / +0.0 / +0.0 / +0.0 / +0.0 | 0% / 0% | FAIL |
| stack tags BOND+DOW only (small books outside Y), Y 6000 | +4378k | 100.5% | 24.7k | -15.9k | -24.7k | 20.7k / 20.7k | 177.5 | 5/10, 5/10 | 0/30 | 15% / 12% / 15% | +13.3 / -3.0 / +4.0 / +6.8 / -0.4 | -23% / 30% | FAIL |
| stack tags BOND+DOW only, Y 8000 | +4385k | 100.6% | 24.7k | -15.9k | -24.7k | 20.7k / 20.7k | 177.8 | 6/10, 5/10 | 0/30 | 13% / 8% / 15% | +13.3 / -3.0 / +7.1 / +9.9 / +0.8 | -23% / 53% | FAIL |
| no stack hook (own halts only) | +4379k | 100.5% | 24.7k | -15.9k | -24.7k | 20.7k / 20.7k | 177.6 | 5/10, 5/10 | 3/30 | 13% / 8% / 15% | +13.3 / -2.2 / -2.4 / +9.9 / +2.7 | -17% / -18% | FAIL |
| stack mode close (flat), all books | +4298k | 98.6% | 24.4k | -15.9k | -22.2k | 20.7k / 20.7k | 176.0 | 3/10, 8/10 | 29/30 | 25% / 19% / 15% | -3.5 / +0.8 / -5.5 / -41.1 / -10.4 | -23% / 155% | FAIL |
| stack BOND+DOW only, mode close | +4373k | 100.4% | 24.7k | -15.9k | -24.7k | 20.7k / 20.7k | 177.3 | 5/10, 5/10 | 22/30 | 19% / 15% / 23% | +14.0 / -2.2 / +9.7 / +6.8 / -12.5 | -16% / 69% | FAIL |
| stack Y 8000 all books | +4383k | 100.6% | 24.7k | -15.9k | -24.7k | 20.7k / 20.7k | 177.7 | 5/10, 5/10 | 3/30 | 15% / 12% / 15% | +13.3 / +0.0 / +4.6 / +9.2 / -1.6 | 0% / 34% | FAIL |
| stack Y 10000 all books | +4377k | 100.4% | 24.7k | -15.9k | -24.7k | 20.7k / 20.7k | 177.5 | 6/10, 5/10 | 3/30 | 12% / 8% / 15% | +13.3 / +0.0 / -4.8 / +9.9 / +1.0 | 0% / -36% | FAIL |
### base A = v102 NY PM set + NPA04 x2 (A)
| row | income | % base | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---| WF | delta H0..H4 | KO |
| as built | +4407k | 100.0% | 23.9k | -15.0k | -22.6k | 19.6k / 20.1k | 184.2 | 0/10, 10/10 | 0/30 | 0% / 0% / 0% | +0.0 / +0.0 / +0.0 / +0.0 / +0.0 | 0% / 0% | FAIL |
| stack tags BOND+DOW only (small books outside Y), Y 6000 | +4418k | 100.2% | 23.9k | -15.0k | -23.7k | 19.6k / 20.1k | 184.6 | 6/10, 7/10 | 8/30 | 16% / 15% / 15% | +13.3 / -12.1 / +3.6 / +5.9 / +0.1 | -91% / 27% | FAIL |
| stack tags BOND+DOW only, Y 8000 | +4425k | 100.4% | 23.9k | -15.0k | -23.7k | 19.6k / 20.1k | 184.9 | 6/10, 7/10 | 9/30 | 16% / 12% / 15% | +13.3 / -12.1 / +6.8 / +8.9 / +1.3 | -91% / 51% | FAIL |
| no stack hook (own halts only) | +4418k | 100.3% | 23.9k | -15.0k | -23.7k | 19.6k / 20.1k | 184.7 | 6/10, 7/10 | 5/30 | 16% / 12% / 15% | +13.3 / -11.3 / -2.8 / +8.9 / +3.1 | -85% / -21% | FAIL |
| stack mode close (flat), all books | +4341k | 98.5% | 23.9k | -15.0k | -22.5k | 19.6k / 20.1k | 181.5 | 1/10, 10/10 | 29/30 | 27% / 19% / 15% | -3.3 / -7.2 / -7.5 / -39.6 / -8.3 | 223% / 229% | FAIL |
| stack BOND+DOW only, mode close | +4413k | 100.1% | 23.9k | -15.0k | -23.7k | 19.6k / 20.1k | 184.4 | 5/10, 7/10 | 25/30 | 21% / 19% / 23% | +14.0 / -11.3 / +9.3 / +5.9 / -12.0 | -81% / 67% | FAIL |
| stack Y 8000 all books | +4426k | 100.4% | 23.9k | -15.0k | -23.7k | 19.6k / 20.1k | 185.0 | 6/10, 7/10 | 3/30 | 15% / 12% / 15% | +13.3 / -9.6 / +4.7 / +12.4 / -1.6 | -72% / 35% | FAIL |
| stack Y 10000 all books | +4416k | 100.2% | 23.9k | -15.0k | -23.7k | 19.6k / 20.1k | 184.6 | 6/10, 7/10 | 7/30 | 15% / 12% / 15% | +13.3 / -9.6 / -5.1 / +8.9 / +2.0 | -72% / -38% | FAIL |

### NPA02 LOTS 2 DOSSIER (base v102 as built = NPA02 x4)
own series NPA02 x4 H0..H4 +7.4 / +21.0 / +24.6 / +18.5 / +7.5 | 285% / 333% KO PASS ; NPA02 x2 +3.4 / +10.5 / +12.3 / +9.2 / +3.7 | 307% / 359% KO PASS
delta lots2 - lots4 H0..H4 -5.0 / -11.9 / -13.2 / -9.2 / -3.7 | 235% / 262%
lots 2 vs NO NPA02 (value of the 2 lots) H0..H4 -10.2 / +9.3 / +17.2 / +25.1 / +3.7 | -92% / -169% KO FAIL
| row | income | % v102 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| v102 x4 | +4357k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 0/10, 10/10 | 0/30 |
| lots 2 | +4307k | 98.8% | 23.7k | -14.1k | -23.6k | 20.5k / 20.5k | 181.5 | 5/10, 8/10 | 30/30 | WF 48% / 65% / 92% |
| lots 3 | +4354k | 99.9% | 24.4k | -15.4k | -23.6k | 20.7k / 20.7k | 178.3 | 3/10, 10/10 | 8/30 | WF 10% / 12% / 15% |
| lots 5 | +4403k | 101.0% | 25.4k | -17.4k | -23.6k | 20.9k / 20.9k | 173.6 | 4/10, 2/10 | 9/30 | WF 48% / 31% / 8% |
| minus NPA02 | +4253k | 97.6% | 24.9k | -17.2k | -23.6k | 20.2k / 20.5k | 170.6 | 1/10, 4/10 | 28/30 | WF 31% / 35% / 38% |
| lots2 key C15_50 | +4312k | 99.0% | 23.6k | -14.6k | -23.6k | 19.9k / 21.9k | 182.4 | 5/10, 7/10 | 30/30 | WF 48% / 54% / 69% |
| lots2 key G75_90C30 | +4309k | 98.9% | 23.6k | -14.3k | -23.6k | 20.0k / 20.0k | 182.3 | 5/10, 8/10 | 30/30 | WF 55% / 77% / 100% |
| lots2 key G50_75C15 | +4303k | 98.7% | 24.2k | -14.8k | -23.6k | 20.4k / 20.4k | 178.1 | 4/10, 7/10 | 29/30 | WF 55% / 73% / 92% |
| lots2 key trcut_C30 | +4305k | 98.8% | 23.7k | -14.2k | -23.6k | 20.5k / 20.5k | 181.4 | 5/10, 8/10 | 30/30 | WF 48% / 65% / 92% |
NESTED over 8 stacks (pick on 3 of 5 periods, test on 2): picked 8/10; test DD <= base 5; income >= 97% 8; mean test DD -0.0%; picks ['lots 2', 'lots2 key C15_50']
FIRST-HALF FIT (2023-09..2025-04-29): lots choice on first half = lots2 key C15_50
  second half v102 x4                +2459k DD 23.6k ww -11.2k wd -23.6k
  second half lots 2                 +2429k DD 23.6k ww -14.1k wd -23.6k
  second half lots 3                 +2457k DD 23.6k ww -11.2k wd -23.6k
  second half lots 5                 +2485k DD 23.6k ww -9.6k wd -23.6k
  second half minus NPA02            +2413k DD 24.2k ww -17.2k wd -23.6k
  second half lots2 key C15_50       +2430k DD 23.6k ww -14.6k wd -23.6k
  second half lots2 key G75_90C30    +2437k DD 23.6k ww -14.3k wd -23.6k
  second half lots2 key G50_75C15    +2432k DD 23.6k ww -13.7k wd -23.6k
  second half lots2 key trcut_C30    +2429k DD 23.6k ww -14.1k wd -23.6k
LUCK of the lots-2 delta (transplanted, NOT re-run through those bases layers): v102 30/30, v93 23/30, v96 22/30 (v93 / v96 NY AM partner as in r340_ko)

LADDER (partners Asia R190 K_L<k>, London SN<k>_LO, NY AM R262 opp1 L<k>):
  lots 2 set: x2 +8249k DD 44.7k ww -32.2k wd -44.7k | x3 +12541k DD 68.0k ww -48.8k wd -66.3k | x5 +20741k DD 112.0k ww -81.1k wd -110.8k
  v102 as built: x2 +8344k DD 45.9k ww -29.0k wd -44.4k | x3 +12691k DD 70.8k ww -44.8k wd -66.3k | x5 +21005k DD 116.7k ww -73.7k wd -110.7k

READING. (a) Halt lever, final (both bases): no variant lowers DD or worst week; best income variants +0.3 to +0.4% (stack Y 8000: +4,426k on base A) with worst day -22.6k -> -23.7k and luck 3-9 of 30; stack mode close gives wd -22.5k (+0.1k on base A) at income 98.5%, held-out 1/10 and 10/10 DD, luck 29/30, WF 27 / 19 / 15%: neutral. (b) NPA02 lots 2 on v102: +4,307k (98.8%) / DD 23.7k / ww -14.1k / wd -23.6k / held-out 5/10 and 8/10 / luck 30 (v93 23, v96 22 transplanted, label) / WF 48 / 65 / 92%; nested picks lots 2 or its C15_50 key in 8 of 10 splits, test DD <= base in 5 of 8, income >= 97% in 8; own series KO PASS (307% / 359%); delta lots2 - lots4 is a stake reduction, not a book. Key pair at 2 lots: G75_90C30 = +4,309k (98.9%) / DD 23.6k / ww -14.3k / wd -23.6k / 5/10, 8/10 / luck 30 / WF 55 / 77 / 100%; C15_50 +4,312k / 23.6k / -14.6k; (the two best). FORWARD CHECK FAILS: with the lots choice fitted on the first half (2023-09..2025-04-29, which picks lots 2 key C15_50) the second half shows DD unchanged (23.6k) and worst week WORSE (-14.6k vs -11.2k for lots 4); the worst-week gain of lots 2 lives in the first half. LADDER: lots 2 set x2 / x3 / x5 DD 44.7k / 68.0k / 112.0k (v102 as built 45.9k / 70.8k / 116.7k, -2.6% to -4%) but worst week -32.2k / -48.8k / -81.1k vs -29.0k / -44.8k / -73.7k as built: DD ladder better, ww ladder worse. VERDICT: lots 2 (with key G75_90C30) is a modest stake reduction that lowers DD 0.7-0.8k and ww 1.6-1.8k at 1.1% income with 30/30 luck; it does not carry forward on worst week in the second half and has a worse ww ladder; relay can code lots, Josh's choice, not a pass of every gate.

## NY PM PROFIT-SIDE SESSION STOP AND ENTRY-WINDOW END on v102 (EX-NYPM 06:10Z; sets TL3_EXN_PSTOP_* / TL3_EXN_WEND_*, code/nypm/rm_table6.py; exact whole book; gates vs v102 as built; delta = NY PM set variant minus v102 NP set, H0..H4)
| row | income | % v102 | DD | ww | wd | L13 / L26 | score | held-out score / DD | luck | WF all / L26 / L13 | 2nd-half DD / ww | delta H0..H4 | KO |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| profit stop x0.5 | +4361k | 100.1% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.6 | 6/10, 8/10 | 14/30 | 16 / 23 / 23% | 23.6k / -11.2k | +12.9 / -17.8 / +2.6 / +14.1 / -1.8 | FAIL |
| profit stop x0.75 | +4341k | 99.6% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 177.8 | 0/10, 9/10 | 5/30 | 1 / 0 / 0% | 23.6k / -11.2k | -1.1 / -6.7 / -4.7 / +0.0 / +0.0 | FAIL |
| v102 (x1 = 11,200 x lots / 10) | +4357k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 0/10, 10/10 | 0/30 | 0 / 0 / 0% | 23.6k / -11.2k | +0.0 / +0.0 / +0.0 / +0.0 / +0.0 | FAIL |
| profit stop x1.5 | +4355k | 99.9% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.3 | 3/10, 9/10 | 2/30 | 4 / 8 / 0% | 23.6k / -11.2k | +0.0 / +0.4 / -1.9 / +0.0 / +0.0 | FAIL |
| profit stop off | +4355k | 99.9% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.3 | 3/10, 9/10 | 2/30 | 4 / 8 / 0% | 23.6k / -11.2k | +0.0 / +0.4 / -1.9 / +0.0 / +0.0 | FAIL |
| entries stop 15:00 ET | +4260k | 97.8% | 25.2k | -15.4k | -23.6k | 20.1k / 20.1k | 169.0 | 0/10, 2/10 | 26/30 | 30 / 42 / 31% | 23.6k / -12.2k | -24.8 / -0.3 / -19.7 / -18.3 / -2.4 | FAIL |
| entries stop 15:30 ET | +4334k | 99.5% | 25.1k | -15.3k | -23.6k | 19.8k / 20.1k | 172.6 | 1/10, 2/10 | 18/30 | 46 / 73 / 85% | 23.6k / -12.6k | -7.0 / +3.3 / -8.6 / +1.5 / +0.9 | FAIL |

READING. The NY PM profit stop (stack cap 11,200 x lots / 10 = 17,920 at 16 lots) is nearly inert at x0.75 / x1 / x1.5 / off: DD 24.4k, ww -15.9k, wd -23.6k on all four; income within -0.5% to +0.1%; x1.5 and off are identical (the cap is not reached beyond 1.5x), x0.75 loses 16k (H1 -6.7k). Only x0.5 changes anything: +4k income (+0.1%) with H1 -17.8k, luck 14/30, KO fail: no lever. Entry window end: stopping new entries at 15:00 costs 2.2% income and raises DD to 25.2k (ww -15.4k, +0.5k; luck 26/30, held-out DD 2/10, KO fail: H0 -24.8k); 15:30 costs 0.5% income, DD 25.1k (+0.7k), ww -15.3k (+0.6k), WF 46 / 73 / 85% but held-out 1/10 and 2/10, KO fail (H0 -7.0k): the 15:00 to 16:00 entries are net positive and the window end is not a DD lever. Neither lever lowers DD or ww at income >= 97% with held-out >= 5/10 and luck >= 27/30: no change recommended.

## ASIA / LONDON REMOVAL DELTAS on v102 (EX-NYPM 09:32Z; sets EX-GATE R399_RED_* / R397 LO MF5 drm = the book removed with loss cap rescaled; my own RM_AS / RM_LO sets failed on a builder bug and are replaced; whole table regenerated by code/nypm/rm_table2.py; v102c table of record is EX-GATE's; LNH07 off and NMA04 off are also EX-FIT's R344 rows)
ALL-BOOK TABLE (own series in-set; removal delta = v102 minus v102 without the book)
| book | own H0 / H1 / H2 / H3 / H4 | own ratios | own KO | removal delta H0..H4 | ratios | delta KO | whole-book effect of removing: income / DD / ww |
|---|---|---|---|---|---|---|---|
| AS MF1 (ASL_F2_MF1) | +14.1 / +38.2 / +32.0 / +19.2 / +15.0 | 271% / 227% | PASS | not landed | | | | |
| AS MF2 (ASL_F2_MF2) | +89.6 / +60.0 / +81.9 / +59.5 / +55.2 | 67% / 91% | PASS | not landed | | | | |
| AS MF3 (ASL_F2_MF3) | +31.7 / +30.5 / +6.6 / +15.1 / +8.8 | 96% / 21% | FAIL | not landed | | | | |
| AS MF4 (V3A21 x8) | +50.6 / +34.5 / +61.6 / +60.0 / +40.0 | 68% / 122% | PASS | not landed | | | | |
| AS MF10 (V2_pnf_7_1 x3) | +28.4 / +37.9 / +12.3 / +24.8 / +7.1 | 133% / 43% | FAIL | +28.4 / +37.9 / +12.3 / +24.8 / +7.1 | 133% / 43% | FAIL | -112k / +1.0k / -0.8k |
| AS MF11 (V3B16 x3) | +13.0 / +43.8 / +22.9 / +22.3 / +12.8 | 337% / 176% | PASS | +13.0 / +43.8 / +22.9 / +22.3 / +12.8 | 337% / 176% | PASS | -132k / +1.0k / -0.2k |
| AS MF12 (V3C18d15 x4) | +31.4 / +56.2 / +25.6 / +6.8 / +30.6 | 179% / 82% | PASS | +31.4 / +56.2 / +25.6 / +6.8 / +30.6 | 179% / 82% | PASS | -171k / +0.0k / -2.6k |
| LO MF5 (LNC08 x2) | +19.9 / +10.8 / +36.0 / +29.7 / +16.8 | 54% / 181% | FAIL | +19.9 / +10.8 / +36.0 / +29.7 / +16.8 | 54% / 181% | FAIL | -104k / +1.9k / -3.7k |
| LO MF7 (LNB09 x2) | +13.6 / +34.7 / +15.7 / +1.3 / +18.1 | 256% / 116% | PASS | +13.6 / +34.7 / +15.7 / +1.3 / +18.1 | 256% / 116% | PASS | -96k / +3.5k / +1.2k |
| LO MF9 (LNB07 x3) | +17.4 / +25.3 / +22.4 / +28.5 / +12.4 | 145% / 128% | PASS | +17.4 / +25.3 / +22.4 / +28.5 / +12.4 | 145% / 128% | PASS | -105k / +5.2k / -1.9k |
| LO MF11 (LNA03 x4) | +28.3 / +11.1 / +21.4 / +29.4 / +16.4 | 39% / 76% | FAIL | +28.3 / +11.1 / +21.4 / +29.4 / +16.4 | 39% / 76% | FAIL | -111k / +3.6k / -0.8k |
| LO MF13 (LNB04 x2) | +18.9 / +14.7 / +13.9 / +14.8 / +6.8 | 78% / 73% | PASS | +18.9 / +14.7 / +13.9 / +14.8 / +6.8 | 78% / 73% | PASS | -73k / +3.4k / +1.8k |
| LO MF14 (LNH07) | +18.8 / +13.4 / +3.6 / +2.8 / +3.8 | 71% / 19% | FAIL | not landed | | | | |
| NY MF1 (FIB lots2) | +78.6 / +82.2 / +49.8 / +134.7 / +9.4 | 105% / 63% | PASS | +59.7 / +100.7 / +35.1 / +128.5 / -10.6 | 169% / 59% | FAIL | -331k / +4.5k / -1.9k |
| NY MF6 (NMC01 x4) | +75.1 / +40.8 / +119.5 / +55.4 / +30.9 | 54% / 159% | FAIL | +76.5 / +47.0 / +117.4 / +56.8 / +32.3 | 61% / 153% | PASS | -347k / +4.4k / -4.6k |
| NY MF7 (NMA04) | +15.2 / +1.2 / +9.6 / -1.9 / +21.9 | 8% / 64% | FAIL | +22.1 / -2.0 / +12.8 / +10.8 / +19.3 | -9% / 58% | FAIL | -66k / +0.8k / +1.3k |
| NY MF8 (NMA06 x5) | +89.0 / +43.2 / +28.1 / +66.2 / +41.2 | 49% / 32% | FAIL | +89.6 / +47.5 / +31.0 / +61.7 / +41.2 | 53% / 35% | FAIL | -318k / +5.7k / -3.7k |
| NY MF11 (NMD03 x16) | +116.0 / +138.4 / +79.9 / +59.0 / +83.5 | 119% / 69% | PASS | +111.5 / +135.5 / +79.4 / +58.3 / +82.6 | 122% / 71% | PASS | -572k / +5.1k / -8.0k |
| NP MF2 (NP-BOND) | +77.4 / +21.7 / +44.3 / +33.8 / +33.3 | 28% / 57% | FAIL | not landed | | | | |
| NP MF3 (NP-DOW) | +66.7 / +34.2 / +13.1 / +48.0 / +117.6 | 51% / 20% | FAIL | not landed | | | | |
| NP MF30 (NPA02 x4) | +7.4 / +21.0 / +24.6 / +18.5 / +7.5 | 285% / 333% | PASS | -5.1 / +21.2 / +30.4 / +34.3 / +7.5 | -413% / -593% | FAIL | -104k / +0.5k / -1.3k |
| NP MF31 (NPA10 x2) | +15.1 / +7.1 / +10.0 / +18.0 / +16.3 | 47% / 66% | FAIL | +1.2 / +9.2 / +11.9 / +13.2 / +15.4 | 768% / 1000% | PASS | -54k / +0.2k / -0.4k |

READING (Asia / London on v102). For every Asia and London book the removal delta equals the book's own series to the dollar (no cross-book layer interaction in these sessions), so the own and removal knock-out columns agree. Knock-out PASS (H1, H2 >= 60% of H0, all > 0): Asia V3B16 x3, V3C18d15 x4, ASL_F2 MF1 / MF2 / MF4 (V3A21 x8); London LNB09 x2, LNB07 x3, LNB04 x2; NY AM NMD03 x16 and NMC01 (delta). FAIL: V2_pnf_7_1 x3 (H2 43%), ASL_F2 MF3 (H2 21%), LNC08 x2 (H1 54%), LNA03 x4 (H1 39%), LNH07 (H2 19%), NY-FIB (H2 59%), NMA04, NMA06, NP-BOND, NP-DOW, NPA02 (delta), NPA10 (delta at the 05-13 boundary). Whole-book effect of removing a book (positive = whole-book DD rises when the book is removed): V2 +1.0k, V3B16 +1.0k, V3C18d15 +0.0k, LNC08 +1.9k, LNB09 +3.5k, LNB07 +5.2k, LNA03 +3.6k, LNB04 +3.4k; so every Asia / London book lowers or leaves DD, including the ones that fail the half-year knock-out (V2, LNC08, LNA03); worst week when removed: LNB09 +1.2k and LNB04 +1.8k better without them, the others 0.2k to 3.7k worse. ASL_F2 MF1..MF4 removal rows were not run (not in my lists); their own series are listed.
