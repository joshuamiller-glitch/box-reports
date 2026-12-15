# Pseudo-forward test of the early-cut members, Asia and London: train before 2026-11-05, test 2026-11-05 to 2026-12-09 (EX-LON v1)

Research only, no profit tables. The shipped pack stays; this asks whether weighting recent trades more (half-lives 30 / 60 / 120 days) or cutting the training end helps. **Control = the same members fitted UNWEIGHTED on the same training end (fixed rows), so the effect of recency is separate from the effect of the training end.** Same members and design as the early-cut page: stop-300 head (trees + logistic, label = stop within 300 s) and the ybest members (A fixed, B half-life, C last-6-months-only), live set = stored out-of-fold scores, state-only lookup, random-second at the same rate (mean of 3 seeds). Act rate: Asia 0.158, London 0.156 first fires per trade, K = 5, once per trade. Right = cut_right (exit counted). Shrunk right (k = 25) = toward the random-second right share at the same rate. Last-month rows = fires on nights from 2026-12-01.

**Window caveat:** the Asia tables hold no trades from 2026-10-31 to 2026-11-04 (one on 11-05), so the Asia test window is effectively 11-06..12-09 (465 trades); London has only 60 trades since 11-05 (9 fires per variant): London reads are nearly empty.

## ASIA (465 test trades)

| row | fires per 100 | fires | right | shrunk right (k = 25) | median fire s | December fires / right |
|---|---|---|---|---|---|---|
| live set (stored out-of-fold) | 11.6 | 54 | 0.815 | 0.726 | 457 | 20 / 0.95 |
| stop-300 head UNWEIGHTED (control) | 10.8 | 50 | 0.920 | 0.792 | 266 | 16 / 1.00 |
| stop-300 head, half-life 30 d | 10.3 | 48 | 0.917 | 0.786 | 228 | 16 / 0.94 |
| stop-300 head, half-life 60 d | 10.8 | 50 | 0.900 | 0.778 | 274 | 16 / 0.94 |
| stop-300 head, half-life 120 d | 10.5 | 49 | 0.918 | 0.789 | 231 | 17 / 0.94 |
| ybest member UNWEIGHTED (A fixed) | 11.4 | 53 | 0.830 | 0.736 | 471 | 16 / 0.94 |
| ybest member, half-life 30 d (B) | 10.5 | 49 | 0.735 | 0.667 | 604 | 18 / 0.89 |
| ybest member, half-life 60 d (B) | 11.4 | 53 | 0.792 | 0.710 | 494 | 19 / 0.89 |
| ybest member, half-life 120 d (B) | 11.4 | 53 | 0.792 | 0.710 | 457 | 17 / 0.88 |
| ybest member, last 6 months only (C) | 12.0 | 56 | 0.893 | 0.782 | 433 | 20 / 0.90 |
| state-only (its own rate, not matched) | 21.5 | 100 | 0.800 | 0.747 | 122 | 20 / 0.90 |
| random-second, same rate (mean of 3 seeds) | 11.3 | 52 | 0.535 | 0.535 | 345 | 20 / 0.54 |

## LONDON (60 test trades)

| row | fires per 100 | fires | right | shrunk right (k = 25) | median fire s | December fires / right |
|---|---|---|---|---|---|---|
| live set (stored out-of-fold) | 15.0 | 9 | 0.778 | 0.658 | 327 | 0 / - |
| stop-300 head UNWEIGHTED (control) | 15.0 | 9 | 0.778 | 0.658 | 603 | 0 / - |
| stop-300 head, half-life 30 d | 15.0 | 9 | 0.889 | 0.687 | 619 | 0 / - |
| stop-300 head, half-life 60 d | 13.3 | 8 | 0.875 | 0.678 | 654 | 0 / - |
| stop-300 head, half-life 120 d | 15.0 | 9 | 0.778 | 0.658 | 269 | 0 / - |
| ybest member UNWEIGHTED (A fixed) | 13.3 | 8 | 0.625 | 0.617 | 317 | 0 / - |
| ybest member, half-life 30 d (B) | 15.0 | 9 | 0.556 | 0.599 | 198 | 1 / 1.00 |
| ybest member, half-life 60 d (B) | 13.3 | 8 | 0.625 | 0.617 | 210 | 2 / 0.50 |
| ybest member, half-life 120 d (B) | 13.3 | 8 | 0.625 | 0.617 | 228 | 0 / - |
| ybest member, last 6 months only (C) | 15.0 | 9 | 0.556 | 0.599 | 634 | 0 / - |
| state-only (its own rate, not matched) | 18.3 | 11 | 0.455 | 0.566 | 191 | 3 / 0.33 |
| random-second, same rate (mean of 3 seeds) | 15.6 | 9 | 0.615 | 0.615 | 389 | 4 / 0.56 |

## Reading

- Asia: the unweighted stop-300 head (right 0.920) is at least as good as every weighted variant (0.900-0.918): recency weighting gives no gain on this window, and shortening the training end to 11-05 does not change the picture (0.920 against 0.920 on the earlier 11-01 test split). The ybest members are weaker than the stop-300 head and more variable by half-life (0.735-0.830). The live set reads 0.815, state-only 0.800 at twice the rate.
- London: the window holds 60 trades, so these rows cannot separate the variants; I read them as no information, not as a result.
- Conclusion: no candidate "v2" (recent-weighted refit) from this test; the shipped pack stays. Best-of-N: 3 half-lives x 2 label heads x 2 sessions were tried.

Files: /mnt/l2/l2vast/_work_exlon/EARLYCUT_{AS,LO}_cut3_s3hl{30,60,120}.json and EARLYCUTX_{AS,LO}_cut3_x1105_seed{0,1,2}.json (+ parquet fire files).
