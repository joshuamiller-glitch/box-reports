# RUNNER MODE BASELINES (W-OPS, ~16:45Z 12 Dec; code code/wops_runner_sim.py, copy autopilot/MODEL_SCOREBOARD_wops_runner_sim.py; labels EXGATE_WEEKS_<week>_RUNNER_LABELS_v2.parquet, 32 weeks, 3,108 runner legs). Runner leg = the lots left after the engine's half at 0.5 T; baseline = the live runner result (hold). Take now = next print less a tick, fee 4.84 a lot; tighten to entry priced with runner_first_return_to_entry_sec_after_t (ns-exact; stop fills at entry less a tick, fee 4.84 a lot). NO MODEL YET: these are the two mechanical rules at the FIRST row after the half, the floor any model must beat. Predictions format for the model run: columns day, trade_id, t_since_fill_s, model, p_hold, p_tighten, p_take_now (rows may be per second or per 5 s); run python code/wops_runner_sim.py --pred F --models a,b (rank dial top 5/10/20% leave-one-WEEK-out, WORST WEEK over 32 weeks).
Chain level (path of the live runner leg, not the exact engine; lots as live-uncapped in these label files): signs and ranks only.

| policy | session | runner legs | runner income change $ (% of |live|) | worst day policy vs live | WORST WEEK policy vs live | largest loss (trade) policy vs live | days below half peak policy vs live |
|---|---|---|---|---|---|---|---|
| BASELINE take now at the first row | ALL | 3108 | -14032 (-0.2% of |live| 6332292) | +4812 vs +1530 | +89248 vs +90794 | -430 vs -10980 | 0 vs 3 |
| BASELINE take now at the first row | Asia | 1014 | +73601 (+3.0% of |live| 2489856) | +400 vs -5510 | +8143 vs +6640 | -110 vs -5355 | 0 vs 5 |
| BASELINE take now at the first row | London | 500 | +19212 (+2.7% of |live| 721120) | +621 vs -14640 | +3721 vs -2275 | -430 vs -10980 | 0 vs 14 |
| BASELINE take now at the first row | NY AM | 1127 | +12687 (+0.7% of |live| 1788793) | +600 vs -6830 | +22083 vs +12009 | +46 vs -8640 | 0 vs 7 |
| BASELINE take now at the first row | NY PM | 467 | -119531 (-9.0% of |live| 1332524) | +330 vs -5580 | +10820 vs +11755 | +140 vs -7155 | 0 vs 8 |
| BASELINE tighten to entry at the first row | ALL | 3108 | +9341 (+0.1% of |live| 6332292) | +1530 vs +1530 | +91020 vs +90794 | -8460 vs -10980 | 1 vs 3 |
| BASELINE tighten to entry at the first row | Asia | 1014 | -44405 (-1.8% of |live| 2489856) | -4340 vs -5510 | +6640 vs +6640 | -5355 vs -5355 | 3 vs 5 |
| BASELINE tighten to entry at the first row | London | 500 | +9463 (+1.3% of |live| 721120) | -5310 vs -14640 | +3441 vs -2275 | -6300 vs -10980 | 6 vs 14 |
| BASELINE tighten to entry at the first row | NY AM | 1127 | +43244 (+2.4% of |live| 1788793) | -680 vs -6830 | +12009 vs +12009 | -8460 vs -8640 | 1 vs 7 |
| BASELINE tighten to entry at the first row | NY PM | 467 | +1039 (+0.1% of |live| 1332524) | -5565 vs -5580 | +11755 vs +11755 | -6930 vs -7155 | 1 vs 8 |

READING: take-now at the first row costs 0.2% of runner income, removes every day below half (0 vs 3 ALL; 0 vs 14 London) and cuts the largest loss -0.4k vs -11.0k and the worst day (+4.8k vs +1.5k), but costs -119.5k (9.0%) in NY PM and gains in Asia (+73.6k): by session, not blanket. Tighten-to-entry at the first row: +0.1% income, worst day London -5.3k vs -14.6k, NY AM -0.7k vs -6.8k, but Asia -44.4k. The lead for a model: act in London and NY AM, leave Asia/NY PM (tighten) as the baselines say. Not exact-confirmed.
