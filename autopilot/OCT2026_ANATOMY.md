# OCTOBER 2026 ANATOMY AND THE AFTER-SELECTION WINDOW (W-OPS, 12 Dec; research only; tape-level, 22 books, plan lots; code OCT2026_ANATOMY.py)
## A. OCTOBER 2026 (the month the day-state pieces fail: asym 12k/6k +3k / -8k, 15k/7.5k runner-exempt -13k / -11k)
| design | Oct income | worst day | days < 0 | KO-FIB |
|---|---|---|---|---|
| bare | +1,312k | -106.1k (26 Oct) | 9 | -115k |
| cap 10k | +576k | -59.2k (29 Oct) | 10 | -102k |
| cap 12k | +688k | -72.9k (29 Oct) | 10 | -115k |
| asym 12k/6k | +531k | -49.7k (26 Oct) | 13 | -64k |
| 15k/7.5k runner-exempt | +621k | -77.5k (15 Oct) | 12 | -115k |
| S3 8k (cap 10k) | +554k | -37.5k (8 Oct) | 11 | -67k |
| clip (cap 10k) | +541k | -68.3k (29 Oct) | 10 | -103k |
- WHAT OCTOBER IS: a high-income month (bare +1.31M) with a SMALL worst day (-106k, the lowest of the year) and only 9 losing days. Three days make the bare worst-day list: 26 Oct (-106k: NP-DELTA -56k, KO-RVWB -44k, NY-NODE -44k), 8 Oct (-80k: LO-CRUDE -79k, NP-DELTA -39k, AS-PNF -33k), 29 Oct (-60k: KO-RVWB -79k offset, NP-DELTA -42k, KO-FIB -31k, konmc01 -29k). A cap 10k already cuts the worst day to -59k: there is little left for a day-state tightening to remove, and every tightening costs income on the recovering days that follow.
- THE KO-FIB RUNNER STREAK: 89 trades, 67 losers, -115k in the month; the worst KO-FIB days 23 Oct (-98k), 15 Oct (-72k), 28 Oct (-44k), 20 Oct (-33k), 21 Oct (-33k); it was paid back by 3 days (22 Oct +75k, 18 Oct +43k, 13 Oct +32k). The asymmetric cap (which tightens KO-FIB too) halves that month's KO-FIB loss (-64k) but also its recoveries; the runner-exempt form keeps the loss (-115k) and the 15 Oct worst day (-77k) since the state tightens everything else but not the books that lose.
- WHAT EACH PIECE DID IN THE THREE WORST DAYS (day: cap10k / asym / 15k-7.5k / clip / S3): 26 Oct -54k / -50k / -53k / -23k / -17k; 8 Oct -35k / -36k / -45k / -35k / -38k; 29 Oct -59k / -44k / -65k / -68k / -30k; 14 Oct -21k / -35k / -32k / -41k / -11k. The day-state pieces help on 26 and 29 Oct (the day state was already <= -20k when the later entries were taken) and hurt on 14 Oct and 8 Oct (the state had not fired yet: the loss arrived in one trade). READ: October is a month of SINGLE-TRADE losses (a day's drawdown that arrives before the state can act) and a KO-FIB streak: that is exactly where a state-based cap cannot work and S3 / the clip (which act on the entry) do better: S3 and clip are the pieces that look good on 26 Oct.
## B. THE AFTER-SELECTION WINDOW (31 Oct onward; RDO6 13 Nov) AGAINST THE MONTH CUTS: RECONCILED
| design | window income | worst day | max drawdown |
|---|---|---|---|
| bare | +347k | -333.0k (6 Nov) | 588k |
| cap 10k | +265k | -245.6k (6 Nov) | 417k |
| cap 12k | +308k | -286.5k (6 Nov) | 477k |
| asym 12k/6k | +214k | -183.0k (6 Nov) | 340k |
| 15k/7.5k runner-exempt | +249k | -241.0k (6 Nov) | 475k |
| clip (cap 10k) | +266k | -180.1k (6 Nov) | 278k |
- ONE DAY DECIDES THE WINDOW: 6 NOVEMBER is the worst day of EVERY design (bare -333k; KO-FIB -112k, NY-OFI -52k, NP-DELTA -39k, AS-RSI -29k at cap 10k) and the max-drawdown path of every design runs through it. The next worst days are -127k (20 Nov), -216k (9 Dec, the book's second-worst; -58k at cap 10k) and -113k (8 Dec).
- WHY THE ASYMMETRIC CAP IS 'BELOW THE FRONTIER' IN THE WINDOW BUT POSITIVE IN THE MONTH CUTS: in the window the asym 12k/6k loses 94k of income against cap 12k (+214k vs +308k) for a worst day only 6 Nov determines. Against cap 12k by day: 6 Nov +103k (the state had fired: the 6 Nov entries after the first losses were halved), 20 Nov +20k, 10 Nov +18k, 12 Nov +17k, 9 Dec +15k; against it: 25 Nov -73k, 13 Nov -35k, 19 Nov -29k, 24 Nov -28k, 23 Nov -27k (days when the state tightened after a -20k morning and the book then recovered: V-turn / recovering days). So the window result is: ONE day for the benefit (6 Nov) and ~5 recovering days for the cost; with the window's income only +0.2M, the equal-income step back to a lower cap is a small, steep move on the ladder, so the equal-income delta is highly sensitive to the exact interpolation: a SINGLE DAY (6 Nov, or the 25 Nov recovery) flips the sign. The month cuts (Nov: asym +78k worst day / +130k max DD, because 6 Nov is in the month and the interpolation uses the November ladder) do not disagree: they weigh 6 Nov in the whole month's frontier.
- ANSWER TO 'IS THE AFTER-SELECTION NEGATIVE DRIVEN BY 2-3 DAYS?': YES: 6 Nov (benefit) against 25 Nov, 13 Nov, 19 Nov (cost); the window cannot be read as a rate for any piece. The CLIP is the one piece that keeps the window gain (worst day -180k vs -246k, max DD 278k vs 417k at the SAME income as cap 10k) and its gain does not depend on a state: it acts on 36% of the entries in the window.
