# NY RUNNER SUMMARY (EX-NYPM, 12 Dec 2026, for MANAGER_SPEC draft 2). Chain level (path lots from the label files, uncapped): signs and ranks only; exact BE0 cells (EX-GATE, about 18:30Z) decide.
Engine stop after the half (EX-GATE ENGINE_LOCK_AFTER_HALF): the half does not move the stop; locks arm at 0.33 T (stop to -0.5 R) and break-even only at 0.67 T. So after the half at 0.5 T the stop is BELOW entry on most NY books. MECHANICAL TIGHTEN = stop to entry at the first 5-s row after the half with the price above entry (96-100 percent of runners: only NY-BOLL 1.8 percent and NY-NODE 0.9 percent are at or below entry at that row, so this equals the unconditional BE0 to within 2 percent). Gain = policy minus live runner result, 32 weeks, tighten priced with the first-return-to-entry flag (stop fills entry less a tick, fee 4.84 a lot).

| book | stop after the half (pts vs entry) | mechanical tighten, path gain (recent 12 / random 20 weeks) | weeks positive | read |
|---|---|---|---|---|
| NY-NODE | -45 | +44.5k (+36.4k / +8.0k) | 16 of 32 | APPLY candidate (largest, both sets positive); exact BE0 decides |
| NY-OFI | -30 | +32.3k (+10.0k / +22.2k) | 13 of 28 | APPLY candidate (both sets positive) |
| NY-BOLL | -60 | +23.0k (+18.1k / +5.0k) | 9 of 18 | APPLY candidate (small n, 56 legs) |
| NP-DOW | -40 | +27.4k (+23.1k / +4.4k) | 7 of 27 | APPLY candidate, mostly recent weeks |
| NP-DELTA | -30 | +7.3k (+6.9k / +0.4k) | 13 of 32 | marginal: description only |
| NY-EMA | -40 | -8.5k (-2.8k / -5.8k) | 1 of 18 | DO NOT APPLY (loses in both sets) |
| konmc01 | -60 | -12.7k (+11.4k / -24.1k) | 6 of 26 | DO NOT APPLY (sign flips by set) |
| KO-NK2 | -40 | -11.3k (-6.8k / -4.5k) | 5 of 32 | DO NOT APPLY |
| konma04 | -30 | -8.3k (-2.7k / -5.6k) | 7 of 31 | DO NOT APPLY |
| NY-FIB | +45 (stop already above entry) | -6.4k | 0 of 22 | no change available: leave |
| KO-NPA04 | entry | -1.5k | 0 of 28 | already at entry: leave |
| NP-BOND | +20 | 0 | - | leave |

Two cautions: (1) the gain depends on the week type: by week-range tercile (mean daily NQ RTH range 252 / 360 / 579 pts) the mechanical tighten is NY AM -21k / +60k / +14k and NY PM -20k / +37k / +16k: NARROW weeks lose, so the recent gain is partly a wide-range-week gain; (2) dollars are path lots and 3-5x the exact set; use signs.
Models that did NOT beat the mechanical bar (gated, leave-one-week-out, 32 weeks, top 5/10/20 percent row dial): LightGBM / XGBoost / CatBoost / RF / logistic / kNN / avg-of-3 and avg-of-6 mixes, vote, quantile 10 and 50, hazard 30 / 60 s (loses), flattened-120-s MLP (level with the bar: NY AM +53k..+80k vs +52.5k, NY PM +32k..+47k vs +33.2k). INPUTS: 9 futures at 1 minute, internals (TICK, TICKQ, ADD, TRIN to 27 Nov): no add. 5-SECOND x5 (NQ / ES / RTY, 25 weeks): take-now NY AM +31k with vs -18.5k without (shuffle band -39k..+4k): one cell adds; NY PM take-now stays negative (-22k); tighten: no add. Sidecar b: not separable from NQ's own open and best. Take-the-rest-now: NY AM about the baseline +12.7k, NY PM negative (-120k at the first row; models -20k..-110k): DO NOT take the rest on NY PM.
Runner anatomy: NODE 434 runners: 13 percent reach T (30 pts), 59 percent end between 0.5 T and T, 12 percent back through entry; DELTA 192: 54 percent reach T, 21 percent back through entry; deep pullback after the first push separates the ones that come back (NODE 25 percent vs 2 percent; DELTA 28 vs 14). Phase 1 (0.5 to 0.67 T) is short on NODE (median 7 s), 40-100 s on BOLL / OFI / DELTA; the price falls to the lock inside phase 1 on 9 percent (NODE) to 18 percent (BOLL) of runners.
Flag files for the exact cells (trade_id, week, day, second, flag; GATED = price above entry): EXNYPM_FLAGS_MECHANICAL_TIGHTEN_FIRSTROW_ABOVE_ENTRY_gated_v2.csv (NODE, OFI, BOLL, DOW), EXNYPM_FLAGS_PHASE1_TIGHTEN_{loo,wf}_gated_v2.csv, EXNYPM_FLAGS_NYBOLL_WEAKRUNNER_{loo,wf}_gated_v2.csv.
