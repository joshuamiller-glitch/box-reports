# K15 (cap 15,000 dollars per entry): EXPECTED LOTS AND FIRST-NIGHT BANDS, ASIA AND LONDON (EX-LON, 12 Dec 2026; chain scaling, exact K15 base pending from EX-GATE)
RULE (cap first): lots = max(1, min(plan, floor(15000 / (stop x 20)))); then clip (KO-FIB range2 > 15, AS-RSI > 30: half, round half up); then ER half (ER20 below the book's threshold: round half up, min 1; AS-FADE bare: none; thresholds Asia books 0.40, KO books in London 0.40, LO-CRUDE / LO-BOND 0.30); then M-SIZE half if flagged (round half up, min 1; 1-lot unchanged); then pair half from the third counted stop (round half up, min 1; six cluster books, not KO-V3B16). The earlier K10 values (KO-FIB 8, AS-PNF 6) are the ER-LOW sizes: HIGH at K10 was 16 and 11.
| book | plan | stop pts | cap K10 | cap K15 | HIGH K15 | LOW K15 (ER half) | with clip HIGH / LOW | M-SIZE half of HIGH / LOW | pair half of HIGH / LOW |
|---|---|---|---|---|---|---|---|---|---|
| KO-FIB | 18 | 30 | 16 | 25 | 18 | 9 | 9 / 5 | 9 / 5 (clip: 5 / 3) | 9 / 5 |
| KO-RVWB | 18 | 60 | 8 | 12 | 12 | 6 | none | 6 / 3 | 6 / 3 |
| AS-PNF | 18 | 45 | 11 | 16 | 16 | 8 | none | 8 / 4 | 8 / 4 |
| AS-RSI | 18 | 60 | 8 | 12 | 12 | 6 | 6 / 3 | 6 / 3 (clip: 3 / 2) | 6 / 3 |
| KO-FADE | 6 | 60 | 8 | 12 | 6 | 3 | none | 3 / 2 | 3 / 2 |
| KO-V3B16 | 9 | 60 | 8 | 12 | 9 | 5 | none | 5 / 3 | not in the pair |
| AS-FADE (bare) | 3 | 45 | 11 | 16 | 3 | 3 | none | 2 / 2 | 2 / 2 |
| LO-CRUDE | 24 | 90 | 5 | 8 | 8 | 4 | none | 4 / 2 | no pair in London |
| LO-BOND | 6 | 120 | 4 | 6 | 6 | 3 | none | 3 / 2 | no pair in London |
| kolnb09 | 6 | 60 | 8 | 12 | 6 | 3 | none | 3 / 2 | no pair in London |
| LO-IMB | 3 | (cap not binding) | n/a | n/a | 3 | 2 | none | 2 / 1 | no pair in London |
Changed by K15 versus K10: KO-FIB 16/8 -> 18/9, KO-RVWB 8/4 -> 12/6, AS-PNF 11/6 -> 16/8, AS-RSI 8/4 -> 12/6, KO-V3B16 8/4 -> 9/5, LO-CRUDE 5/3 -> 8/4, LO-BOND 4/2 -> 6/3; unchanged: KO-FADE 6/3, AS-FADE 3/3, kolnb09 6/3, LO-IMB 3/2.
## BANDS AT K15 (CHAIN: the exact K10 trade lists with each trade's lots mapped K10 -> K15 by the table above and its dollars scaled per lot; no pair half, no M-SIZE; AS-FADE bare 3 lots; exact K15 base from EX-GATE replaces this when posted)
| session | entries a night (median, 10-90 %) | night net K15: p10 / median / p90 | worst night band (K10 -> K15) | FAIL LINE (a night worse than the worst of history at K15) | max drawdown (K10 -> K15) |
|---|---|---|---|---|---|
| ASIA, 60 nights of the 14 Sep-9 Dec list | 14 (9-25); last 25 nights 19 | -32.0k / +2.1k / +39.7k | -35.9k -> -52.2k; p10 -26.2k -> -32.0k | worse than -52.2k (K10: -35.9k) | 96k -> 150k |
| LONDON, 603 sessions of the list (2024-07..2026-12) | 4 (2-9); last 25 sessions 3 | -5.8k / -0.0k / +8.0k | -26.8k -> -42.8k (last 25 sessions -8.4k -> -15.2k) | worse than -42.8k (all history); last 25: worse than -15.2k | 62k -> 83k |
Reading: K15 raises the mean lots by about 1.34x (Asia 90 percent of trades change lots; London 75 percent), the worst Asia night in the 60-night list from -35.9k to -52.2k and the Asia drawdown from 96k to 150k (chain); income 131k -> 170k on those 60 nights. This is CHAIN scaling (per-lot dollars times the new lots; same stops and exits), sign and rank reliable, level about 0.2-0.7 of exact.
## WHICH EXACT ROWS EXIST AT K15: NONE of mine. All my exact rows (M-SIZE v1 and v2 flags, KO-RVWB late cut, London cut-all MLP and ET, London take-rest MLP) were run by EX-GATE at K10 (KC10 Asia with the pair, K10 London). M-SIZE v4 flags are rank-based on entry-time inputs and do not change with the cap; its dollars and worst-day numbers are K10 and need his K15 re-run. Training targets of my sets are in stops per lot (lot-independent); cap_usd and trained_at are added to the manifests when the sets are built.
