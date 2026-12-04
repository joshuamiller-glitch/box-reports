# EX_V105_NMD03 - NMD03 x16 on v102c: lots, reallocation and per-trade loss keys (EX-FIT, 2026-12-04)

**FIRST LINE: the best NMD03 setting is x16 as built; lots 16 is DEFENSIBLE. Cutting NMD03 to 8 / 10 / 12 lots lowers DD by only 2.4-3.1k at a 3.3-6.6% income loss (and makes the worst week 0.4-0.8k worse at 8 / 10), fails held-out (4 of 9 / 4 of 10) and the equal-DD walk-forward (40-49% against the 58% bar), and the nested test picks x16 in 10 of 10 splits; moving the freed lots to NMC01 or NMA06 makes DD much worse (28.5-47.7k against 27.8k); the per-trade loss keys do nothing (15 / 30 / 60-minute cuts never act on a trade book whose median trade lasts 2.3 minutes).** Base v102c = +4,308k / DD 27.82k / ww -19.20k / wd -23.64k. Exact NY AM rows (R440 N47 sets; other sessions v102); code code/ex_fit/r472_nmd03.py.

## What the three forward losses are (the "largest single-trade risk")
NMD03 is an opening-minutes book: 459 trades in 38 months, median hold 2.3 minutes, 90% under 12 minutes, 276 stops / 166 targets; a full-size stop at 16 lots costs 4.8-4.9k (worst of 459 trades -4.90k, 2025-06-16). The forward -11.3k are three-plus stops at 16 lots on separate days (11-19 -4.5k, 11-27 -4.7k, and 8-lot stops 11-10 / 11-20; the 11-13 +12.8k target and 11-09 / 11-12 targets +6.4k offset): each trade is capped at 4.8k by its own stop; the live 12-03 loss (-10.3k, 2 trades, 32 lots) is two stops of 5.1k. The per-trade loss risk is therefore bounded by the stop; a key that cuts earlier than the stop would have to act inside 1 minute (median hold 2.3 min).

| row | income % | DD k | ww k | wd k | episodes b/w/s | P(DD lower) | held-out | luck | WF all/L26/L13 | 1st-half fit | planning DD 12m x1 p50/p90/p99 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NMD03 x16 (v102c) | 100.0 | 27.82 | -19.20 | -23.64 | 0/0/10 | - | -/- | - | 0/0/0 | no | 31.1/42.0/53.4 |
| NMD03 x8, freed lots to nothing | 93.4 | 24.76 | -20.02 | -23.64 | 7/0/3 | 67% | 4/9 | 30 | 40/58/62 | no | 30.1/41.0/50.6 |
| NMD03 x8, freed lots to NMC01 | 109.1 | 47.65 | -36.36 | -33.00 | 5/5/0 | 3% | 0/0 | 21 | 21/31/31 | no | 44.6/62.8/81.8 |
| NMD03 x8, freed lots to NMA06 | 104.4 | 43.40 | -43.40 | -32.42 | 1/9/0 | 4% | 0/0 | 5 | 15/12/15 | no | 43.4/60.9/84.2 |
| NMD03 x8, freed lots to split | 106.8 | 36.19 | -31.99 | -29.51 | 5/5/0 | 6% | 0/0 | 22 | 25/38/46 | no | 39.0/53.7/70.8 |
| NMD03 x10, freed lots to nothing | 95.0 | 24.83 | -19.81 | -23.64 | 7/0/3 | 70% | 4/10 | 30 | 46/69/85 | no | 30.2/41.1/51.3 |
| NMD03 x10, freed lots to NMC01 | 106.9 | 41.17 | -30.06 | -30.66 | 5/5/0 | 7% | 0/0 | 14 | 25/38/38 | no | 39.5/55.2/70.0 |
| NMD03 x10, freed lots to NMA06 | 103.2 | 37.35 | -37.35 | -29.82 | 1/9/0 | 8% | 0/0 | 9 | 18/12/15 | no | 37.7/54.1/73.6 |
| NMD03 x10, freed lots to split | 105.6 | 34.52 | -27.68 | -28.32 | 5/5/0 | 9% | 0/0 | 19 | 28/46/54 | no | 36.7/50.1/65.6 |
| NMD03 x12, freed lots to nothing | 96.7 | 25.45 | -19.61 | -23.64 | 7/0/3 | 70% | 4/10 | 30 | 49/73/92 | no | 30.4/40.9/51.5 |
| NMD03 x12, freed lots to NMC01 | 104.6 | 34.38 | -23.76 | -28.32 | 5/5/0 | 16% | 1/0 | 12 | 27/42/46 | no | 35.4/48.1/61.3 |
| NMD03 x12, freed lots to NMA06 | 102.2 | 32.62 | -31.30 | -27.23 | 1/9/0 | 16% | 0/0 | 9 | 19/15/23 | no | 34.6/48.6/63.5 |
| NMD03 x12, freed lots to split | 103.4 | 28.53 | -21.38 | -25.98 | 5/5/0 | 17% | 4/0 | 23 | 33/54/62 | no | 33.9/45.9/59.3 |
| NMD03 x16 key cut15_50 | 100.0 | 27.82 | -19.20 | -23.64 | 0/0/10 | 9% | 4/10 | 0 | 3/0/0 | no | 31.1/42.0/53.4 |
| NMD03 x16 key cut30_50 | 100.0 | 27.82 | -19.20 | -23.64 | 0/0/10 | 0% | 0/10 | 0 | 0/0/0 | no | 31.1/42.0/53.4 |
| NMD03 x16 key cut15_75 | 100.0 | 27.82 | -19.20 | -23.64 | 0/0/10 | 0% | 0/10 | 0 | 0/0/0 | no | 31.1/42.0/53.4 |
| NMD03 x16 key cut60_50 | 100.0 | 27.82 | -19.20 | -23.64 | 0/0/10 | 0% | 0/10 | 0 | 0/0/0 | no | 31.1/42.0/53.4 |
| NMD03 x16 key gb80_30 | 98.3 | 27.82 | -19.20 | -23.64 | 1/0/9 | 14% | 0/10 | 25 | 12/12/15 | no | 31.3/42.2/54.3 |


nested over all 18 rows (min training DD at income >= 97% of v102c): picks ['NMD03 x16 (v102c)', 'NMD03 x16 (v102c)', 'NMD03 x16 (v102c)', 'NMD03 x16 (v102c)', 'NMD03 x16 (v102c)', 'NMD03 x16 (v102c)', 'NMD03 x16 (v102c)', 'NMD03 x16 (v102c)', 'NMD03 x16 (v102c)', 'NMD03 x16 (v102c)'] ; mean test DD ratio 1.000 income 100.0%

KO of the NMD03 own series (set minus NMD03 off) H0..H4 k, both boundaries (05-01 / 04-30):
  NMD03 x16 (v102c)                    05-01: ['114', '126', '79', '58', '83'] KO True
  NMD03 x16 (v102c)                    04-30: ['133', '120', '66', '59', '89'] KO False
  NMD03 x10, freed lots to nothing     05-01: ['70', '77', '50', '36', '52'] KO True
  NMD03 x10, freed lots to nothing     04-30: ['82', '73', '41', '37', '55'] KO False
  NMD03 x8, freed lots to nothing      05-01: ['55', '61', '39', '29', '41'] KO True
  NMD03 x8, freed lots to nothing      04-30: ['64', '58', '33', '29', '44'] KO False
  NMD03 x12, freed lots to nothing     05-01: ['84', '94', '59', '44', '62'] KO True
  NMD03 x12, freed lots to nothing     04-30: ['99', '89', '49', '44', '66'] KO False

NMD03 x16 worst in-sample days (own series): {'2025-10-22': -7.6, '2025-02-12': -7.2, '2024-06-28': -7.2, '2026-01-29': -7.1, '2025-03-14': -7.1, '2025-03-03': -7.1}

## Reading
- Lots only (freed lots to nothing): x8 / x10 / x12 give DD 24.8 / 24.8 / 25.5k (-3.1 / -3.0 / -2.4k), income 93.4 / 95.0 / 96.7%, 7 better / 0 worse / 3 same deep episodes, bootstrap P(DD lower) 67-70%, luck 30 of 30; held-out 4 of 9 / 4 of 10 / 4 of 10 (fail), WF 40 / 46 / 49% (fail; the last-26 and last-13 fortnights pass: 58-73% and 62-92%), first-half fit picks none (income drops under 97% on the first half), planning DD 12m p50 / p90 / p99 = 30.1 / 41.0 / 50.6k (x8) against 31.1 / 42.0 / 53.4k (x16): the cut buys about 1k at p50 and 2.8k at p99 for 6.6% of income. x12 at 96.7% fails Josh's 97% income bar.
- Freed lots to NMC01 / NMA06 / split: DD 28.5 to 47.7k, worst week -21.4 to -43.4k, held-out 0-4 of 10, luck 5-23 of 30: strictly worse; NMC01 and NMA06 carry more drawdown per lot than NMD03 (NMA06: 1 better / 9 worse deep episodes).
- Loss keys: cutat 15 / 30 / 60 minutes (R 0.5 / 0.75) are identical to the dollar to x16 (no NMD03 trade is still open and under -0.5 R after 15 minutes: the series, income 100.0% and DD 27.82k, do not change; luck 0 = identical); give-back [0.8, 0.3]: income 98.3%, DD unchanged. A sub-minute cut (cutat 1 / 2 min) is queued (R440 N47_key_cut1_50 / cut2_50 / cut1_75, 111 rows) to see whether any time-based loss key exists at this book's time scale.
- Knock-out of the NMD03 own series (set minus NMD03 off), H0..H4: x16 114 / 126 / 79 / 58 / 83k (H0 from 05-01: PASS; H0 from 04-30: 133 / 120 / 66 / 59 / 89k, H2 = 50% of H0: FAIL); x12 84 / 94 / 59 / 44 / 62 (PASS 05-01 / FAIL 04-30); x10 70 / 77 / 50 / 36 / 52 (PASS / FAIL); x8 55 / 61 / 39 / 29 / 41 (PASS / FAIL): the book earns in every half-year at every size; the 04-30 boundary fails because H0 is heavy (the book earned most recently).
- Single day: the worst in-sample NMD03 days at x16 are -7.1 to -7.6k (2025-10-22, 2025-02-12, 2024-06-28, 2026-01-29, 2025-03-14, 2025-03-03): the three forward losses (-11.3k over about two weeks) and the live 12-03 pair (-10.3k) are larger than any in-sample day: a cluster of stops, not one trade.
- Nested over all 18 rows (pick = min training DD at income >= 97%): x16 in 10 of 10 splits, mean test DD ratio 1.000: no out-of-sample reason to move.
- Forward weeks (TL3_FW2_R440_N47_*): partly landed; the 3 forward NMD03 events were copied from the x16 extension with lots set (EX-GATE), so the cut forms cannot act on them anyway (hold < 1 min). Forward table: when the sets land.
