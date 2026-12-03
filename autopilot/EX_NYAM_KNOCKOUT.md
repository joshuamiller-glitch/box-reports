# EX-GATE: NY AM registry ranking on Josh's knock-out rule (order 1730Z item 3; ranking only, no new search)

Labels: exact engine, 1-lot MF1 daily series of every TL3_HF_<cell> NY AM set (192 cells whose event entries are >= 80% inside 09:30-12:00 ET), fee $4.84, size-neutral; half-years counted back from the data end 2026-10-30: H0 2026-04-30..10-30, H1 2025-10-30..2026-04-29, H2 2025-04-30..10-29 (H3, H4 = the two earlier half-years, read only). Nov 2025 is absent from the exact sets and counts as zero inside H1 (so H1 is slightly understated). RULE (as in KNOCKOUT_NYAM.md): net > 0 in H0, H1 and H2 AND H1, H2 >= 60% of H0 net ("keep"). Not in v90 = excluding NYC27, NY-FIB, NMC01, NMA04, NMA06, NMD03; NME03 / NMC10 (coded OFF) may appear. In-sample. Ranking key = the weakest half-year net among H0..H2 (stability), duplicates of the same cell at several lots and the NYS4 / NYS6 twins removed.

Result: 85 of 192 NY AM cells pass the rule; 47 are also positive in H3 and H4. Full list: session_proc/EX_NYAM_KNOCKOUT_all.csv.

## Top 10 (not in v90), 1 lot
| # | Cell | H0 / H1 / H2 net (k$) | keep H1 / H2 | H3 / H4 (k$) | Trades per half H0 / H1 / H2 | Win rate % | Full stops H0 / H1 / H2 | Long / short net (k$, H0..H2) | Top-10-days share of net | Corr with v90 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | NYT4_L1_renko_14 (renko_14 family) | 52.7 / 56.0 / 38.3 | 1.06 / 0.73 | 25.2 / 30.4 | 246 / 235 / 253 | 70 / 70 / 64 | 50 / 42 / 38 | 74 / 73 | 0.35 | +0.10 |
| 2 | NMU30 | 40.8 / 36.1 / 35.0 | 0.89 / 0.86 | 34.2 / 22.3 | 302 / 270 / 312 | 66 / 66 / 62 | 65 / 45 / 34 | 60 / 52 | 0.55 | +0.12 |
| 3 | NMU08 | 28.5 / 31.8 / 42.6 | 1.12 / 1.50 | 21.6 / 7.1 | 100 / 83 / 120 | 54 / 54 / 63 | 24 / 15 / 13 | 80 / 23 | 0.40 | +0.07 |
| 4 | NYB17_pnf_10 | 40.6 / 28.0 / 30.0 | 0.69 / 0.74 | 7.2 / 32.7 | 151 / 189 / 199 | 68 / 66 / 61 | 24 / 32 / 19 | 54 / 44 | 0.43 | +0.09 |
| 5 | NYC3 | 36.8 / 25.4 / 29.0 | 0.69 / 0.79 | 2.9 / 6.2 | 99 / 109 / 144 | 59 / 55 / 56 | 18 / 13 / 11 | 32 / 59 | 0.52 | +0.11 |
| 6 | NMU16 | 31.3 / 30.5 / 24.8 | 0.97 / 0.79 | 21.0 / 13.0 | 170 / 146 / 191 | 41 / 43 / 45 | 82 / 70 / 82 | 35 / 52 | 0.61 | +0.19 |
| 7 | NMB08 | 26.2 / 29.8 / 23.0 | 1.14 / 0.88 | 9.0 / 27.2 | 152 / 150 / 192 | 66 / 66 / 61 | 27 / 25 / 18 | 43 / 36 | 0.50 | +0.22 |
| 8 | NME04 | 21.7 / 20.3 / 34.6 | 0.93 / 1.59 | 40.0 / 28.2 | 307 / 266 / 286 | 63 / 62 / 65 | 101 / 87 / 77 | 62 / 15 | 0.45 | +0.14 |
| 9 | NMU10 | 24.5 / 23.2 / 19.0 | 0.95 / 0.78 | 37.8 / 32.1 | 63 / 48 / 84 | 49 / 52 / 48 | 30 / 20 / 37 | 41 / 26 | 0.46 | +0.16 |
| 10 | NMU09 | 23.9 / 22.6 / 16.7 | 0.94 / 0.70 | 11.2 / 21.6 | 174 / 165 / 213 | 66 / 67 / 62 | 53 / 50 / 64 | 24 / 39 | 0.42 | +0.14 |
Also on the rule but outside the top 10: NMB05 (14.4 / 30.3 / 20.0, keep 2.10 / 1.38, top-10-days share 0.68), NMC10 (coded OFF: 21.0 / 23.5 / 14.4, keep 1.12 / 0.69, top-10-days share 0.71), NMA05, NMU06.
NY-FIB for reference is not repeated here (EX_NYFIB item 1 table).

## Exact-series luck on v90 (v90 base +3,974k / DD 29.9k / score 133.1; cell x k on v90: score / whole-book DD / luck of 30, bar 27; rule +-3..31 step 2, zero-fill, strict)
| Cell | x1 | x2 | x3 | x4 |
|---|---|---|---|---|
| NYT4_L1_renko_14 | 129.2 / 32.3k / 18 | 110.6 / 39.5k / 20 | 87.6 / 52.1k / 14 | 70.3 / 67.8k / 10 |
| NMU30 | 119.3 / 34.8k / 6 | 91.0 / 47.7k / 2 | 74.7 / 60.6k / 1 | 64.1 / 73.4k / 0 |
| NMU08 | 131.2 / 31.4k / 16 | 113.1 / 37.6k / 11 | 100.2 / 43.9k / 13 | 90.4 / 50.2k / 16 |
| NYB17_pnf_10 | 122.8 / 33.4k / 11 | 114.4 / 36.9k / 25 | 107.5 / 40.4k / 30 | 97.2 / 46.0k / 30 |
| NYC3 | 130.1 / 31.3k / 7 | 117.2 / 35.6k / 7 | 107.0 / 39.9k / 11 | 98.8 / 44.2k / 15 |
| NMU16 | 133.2 / 30.8k / 16 | 115.4 / 36.6k / 13 | 102.4 / 42.5k / 13 | 86.0 / 52.0k / 9 |
| NMB08 | 137.8 / 29.7k / 26 | 111.8 / 37.6k / 10 | 83.4 / 51.8k / 3 | 66.9 / 66.3k / 2 |
| NME04 | 135.0 / 30.5k / 20 | 123.7 / 34.4k / 22 | 114.8 / 38.3k / 27 | 107.5 / 42.2k / 30 |
| NMU10 | 127.8 / 32.2k / 0 | 123.3 / 34.4k / 1 | 119.3 / 36.7k / 4 | 115.7 / 39.0k / 8 |
| NMU09 | 130.9 / 31.2k / 7 | 128.9 / 32.6k / 12 | 110.2 / 39.2k / 6 | 94.3 / 47.0k / 5 |
| (ref) NMC10 OFF | 138.0 / 29.7k / 25 | 141.9 / 29.7k / 27 | 135.2 / 32.1k / 30 | 124.3 / 35.9k / 30 |
| (ref) NMB05 | 119.1 / 34.1k / 8 | 103.7 / 40.0k / 14 | 92.2 / 45.9k / 19 | 83.3 / 51.8k / 27 |
Luck here is on the exact 1-lot daily series added linearly to v90 (the v90 NY row is not re-run with each cell: caps and stack rules are not applied).

## Answer for Josh's question
- The registry DOES hold NY AM books that pass the rule: 85 cells; 47 of them are positive in all five half-years. The best on the rule that is not in v90 is NYT4_L1_renko_14 (the renko_14 family, also the largest earner: +52.7k / +56.0k / +38.3k per lot, win rate 64-70%, 9 sibling cells also pass), then NMU30, NMU08, NYB17_pnf_10, NYC3.
- But the rule is not the same as helping v90's drawdown: every cell raises v90's whole-book DD above 29.9k at 2+ lots, only a few add score at x1 (NMB08 x1 137.8 / DD 29.7k, luck 26; NMU16 x1 133.2 / 30.8k) and only NMC10 (OFF) x2 reaches both lower DD (29.7k) and luck 27 (141.9). The best by luck are NMC10 (27-30 at x2-x4), NYB17_pnf_10 x3-4 (30) and NME04 x3-4 (27-30), but at those lots DD rises to 36-46k.
- Islands / flags: top-10-days share of net above 0.5 (episode dependent): NMU16 0.61, NMU30 0.55, NYC3 0.52, NMB08 0.50, also NMB05 0.68 and NMC10 0.71; NMU16 has a 41-45% win rate with 70-82 full stops per half-year (stop-heavy, the NY-FIB profile). Long-skewed: NMU08 (80k long vs 23k short), NME04 (62k vs 15k): drift exposure. The renko_14 family (NYT4, NYT6, NYK, NYQ) and NMU30 / NMU10 are the NYC27-type drift-family relatives that earn mostly outside the v90 failure windows (earlier EX_STEADY_OFFSET). Drift percentile of random-trigger draws is available only where the cell definition is in a gate table (NMC10 and NME03: 100, earlier EX_NO_NYC27_GATES); it was NOT computed for the other cells (no new searches ordered); net by side above is the drift-exposure proxy. Sibling-pass count is the plateau proxy: NME04 (4 NME cells pass) and NMB08 / NMB05 (7), NMC10 (5) are the thinnest; NYB17 (19), NYC3 (16) and the NMU family (11) sit in broad passing families.
