# EX_V95_COOLOFF (EX-FIT, 3 Dec 2026): after-a-loss-cluster state rules on v95, replayed on the exact TG trade lists

Base v95 (A4 Asia + London d1 + NY v93 + NPA02 x4): +4,368k / DD 28.5k / ww -17.4k / wd -24.8k. LABEL: closed-trade REPLAY (a skipped or halved entry removes / halves that trade's exact P&L; stack caps, halts and the other books' states are NOT re-run, so a rule that wins here must be re-run as an exact set); thresholds in R / lots-scaled (R of a book = median full-stop loss of that book in the exact trades, scales with lots). Targets: NMC01, NMA06 (NY AM), NP-DOW (NY PM), MX16 (Asia). Rules: (a) the book's own previous trading-day net <= -k R (k = 1 / 2 / 3); (b) whole-book previous day <= -x of the worst day (25 / 40 / 60%); (c) cooling off: N full stops of the book in the last two trading days (N = 2 / 3 / 4); (d) skip entries 09:30-10:00 ET for NMC01 / NMA06 after a whole-book day <= -x. Action skip = weight 0, half = weight 0.5. Code code/ex_fit/r160_cooloff.py, r161_eval.py. (Rule d 09:00-09:30 had no entries; the engine's NY AM entries start 09:30, so d uses 09:30-10:00.) Luck = shift test of the rule's delta (+-3..31 step 2).
```
| rule | threshold | action | entries affected | income | %% v95 | DD | worst week | worst day | held-out score / DD | luck | WF all / L26 / L13 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| a | 1 | skip | 393 | +4050k | 92.7% | 28.9k | -21.4k | -24.8k | 0/10, 6/10 | 30/30 | 28% / 27% / 15% |
| a | 1 | half | 393 | +4209k | 96.4% | 28.3k | -19.4k | -24.8k | 0/10, 8/10 | 29/30 | 37% / 38% / 23% |
| a | 2 | skip | 151 | +4236k | 97.0% | 28.9k | -17.4k | -24.8k | 3/10, 6/10 | 30/30 | 30% / 38% / 8% |
| a | 2 | half | 151 | +4302k | 98.5% | 27.7k | -17.4k | -24.8k | 5/10, 9/10 | 30/30 | 33% / 38% / 8% |
| a | 3 | skip | 41 | +4327k | 99.1% | 28.5k | -17.4k | -24.8k | 0/10, 9/10 | 3/30 | 13% / 31% / 8% |
| a | 3 | half | 41 | +4347k | 99.5% | 28.5k | -17.4k | -24.8k | 0/10, 10/10 | 1/30 | 12% / 31% / 8% |
| b | 0.25 | skip | 449 | +4097k | 93.8% | 28.2k | -20.8k | -24.8k | 1/10, 5/10 | 30/30 | 39% / 54% / 23% |
| b | 0.25 | half | 449 | +4233k | 96.9% | 27.6k | -18.2k | -24.8k | 1/10, 8/10 | 30/30 | 45% / 62% / 38% |
| b | 0.4 | skip | 204 | +4293k | 98.3% | 28.2k | -20.8k | -24.8k | 3/10, 4/10 | 30/30 | 34% / 35% / 8% |
| b | 0.4 | half | 204 | +4330k | 99.1% | 27.6k | -18.2k | -24.8k | 6/10, 9/10 | 30/30 | 43% / 46% / 15% |
| b | 0.6 | skip | 66 | +4345k | 99.5% | 27.1k | -20.8k | -24.8k | 6/10, 10/10 | 30/30 | 27% / 8% / 8% |
| b | 0.6 | half | 66 | +4356k | 99.7% | 27.6k | -18.2k | -24.8k | 6/10, 10/10 | 30/30 | 27% / 8% / 8% |
| c | 2 | skip | 576 | +4060k | 93.0% | 28.9k | -17.9k | -24.8k | 2/10, 3/10 | 30/30 | 30% / 42% / 23% |
| c | 2 | half | 576 | +4214k | 96.5% | 27.1k | -17.4k | -24.8k | 4/10, 5/10 | 30/30 | 34% / 42% / 23% |
| c | 3 | skip | 323 | +4194k | 96.0% | 28.5k | -17.9k | -24.8k | 0/10, 5/10 | 28/30 | 24% / 42% / 31% |
| c | 3 | half | 323 | +4281k | 98.0% | 28.5k | -17.4k | -24.8k | 0/10, 8/10 | 14/30 | 24% / 42% / 31% |
| c | 4 | skip | 165 | +4289k | 98.2% | 28.5k | -17.4k | -24.8k | 0/10, 6/10 | 12/30 | 9% / 12% / 23% |
| c | 4 | half | 165 | +4328k | 99.1% | 28.5k | -17.4k | -24.8k | 0/10, 9/10 | 7/30 | 7% / 12% / 23% |
| d | 0.25 | skip | 81 | +4312k | 98.7% | 30.9k | -17.3k | -24.8k | 1/10, 1/10 | 14/30 | 39% / 38% / 8% |
| d | 0.25 | half | 81 | +4340k | 99.4% | 29.7k | -17.3k | -24.8k | 2/10, 6/10 | 7/30 | 39% / 38% / 8% |
| d | 0.4 | skip | 40 | +4374k | 100.1% | 30.9k | -17.4k | -24.8k | 1/10, 1/10 | 7/30 | 25% / 38% / 8% |
| d | 0.4 | half | 40 | +4371k | 100.1% | 29.7k | -17.4k | -24.8k | 4/10, 6/10 | 4/30 | 27% / 42% / 15% |
| d | 0.6 | skip | 10 | +4370k | 100.1% | 30.9k | -17.4k | -24.8k | 5/10, 6/10 | 0/30 | 10% / 8% / 8% |
| d | 0.6 | half | 10 | +4369k | 100.0% | 29.7k | -17.4k | -24.8k | 5/10, 6/10 | 0/30 | 10% / 8% / 8% |

base v95: +4368k DD 28.5k ww -17.4k wd -24.8k
NESTED over rule x threshold x action (24 variants): picked 7/10; test DD<=v95 6, income>=97% 5, mean test DD +0.1%; picks [('c', 2, 'half'), None, ('a', 2, 'half'), ('b', 0.6, 'skip'), ('b', 0.6, 'skip'), None, ('b', 0.6, 'skip'), ('a', 2, 'skip'), None, ('b', 0.6, 'skip')]

LADDER (rule on the x2 / x3 / x5 trade lists, thresholds lots-scaled):
b 0.4 half x1 base DD 28.5k rule DD 27.6k (0.97 of base) income 99.1%
b 0.4 half x2 base DD 57.6k rule DD 55.4k (0.96 of base) income 98.9%
b 0.4 half x3 base DD 86.1k rule DD 83.0k (0.96 of base) income 98.9%
b 0.4 half x5 base DD 143.7k rule DD 138.4k (0.96 of base) income 98.9%
a 2 half x1 base DD 28.5k rule DD 27.7k (0.97 of base) income 98.5%
a 2 half x2 base DD 57.6k rule DD 55.9k (0.97 of base) income 98.4%
a 2 half x3 base DD 86.1k rule DD 83.6k (0.97 of base) income 98.5%
a 2 half x5 base DD 143.7k rule DD 139.5k (0.97 of base) income 98.4%
```
## Reading
No cooling-off rule is validated. The DD effect is small (28.5k -> 27.1-28.9k, i.e. at most -1.4k) and mixed: the largest cuts (b 0.6 skip 27.1k at 99.5% income, c 2 half 27.1k at 96.5% income, b 0.4 / 0.25 half 27.6k, a 2 half 27.7k) keep income but have equal-DD walk-forward only 27-45% over all periods (bar 58%; L13 8-38%), held-out on score 0-6/10 and nested over the 24 rule variants: picked 7/10, test DD <= v95 in 6 but income >= 97% in only 5 and mean test DD +0.1%. The shift luck is 30/30 for the active rules but the deltas are tiny (a shift of a +-1k series cannot be distinguished). Rule d (09:30-10:00 skip) RAISES DD (29.7-30.9k) because it removes winners in the day-after rebound. Worst week improves with (c) / (a, k = 2) (-17.4k stays; b half -18.2k worse), nothing beats -17.4k. The ladder keeps the 3-4% DD cut proportional (0.96-0.97 of base at x2-x5, income 98.4-98.9%) but the base ladder is the same cut, so it is not a new effect. The episodes of 2025-05 / 2025-01 / 2024-03 are multi-day: by the second day the books are already stopped, and a previous-day filter removes as many winners as losers (rule a k = 1 removes 393 entries for -0.2k).
