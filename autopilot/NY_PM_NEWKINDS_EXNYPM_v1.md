# NY PM cut fractions: new model kinds on the 43 causal inputs (EX-NYPM, 13 Dec 2026; exact K10 table sums per FIXED training end 2025-12 / 2026-03 / 2026-06; each cell = all test months after the end / last 13 weeks / last 8 weeks; LOW and MEDIUM dial; about 190 cells looked at; chain, K15 replay pending; fits are deterministic with fixed seeds)
Kinds: hgb = the shipped-style boosted classifier (HistGradientBoosting); mono = LightGBM binary with monotone limits (a higher open / peak P&L lowers the chance of a full stop, a deeper worst excursion raises it); vote = Extra Trees + monotone boosting + logistic, 2 of 3 at each member's own dial; rank = mean-rank stack of four families (hgb, mono, ET, logit); cox = penalised Cox hazard (time to the full stop); gru = GRU on the last two minutes of 5 s path readings + the 43 inputs, 3 seeds averaged (EX-LON's isolated venv_seq, read-only).
## cut two thirds, LOW (all / 13w / 8w)
| kind | end 2025-12 | end 2026-03 | end 2026-06 |
|---|---|---|---|
| hgb | +29.6k / +15.0k / +3.6k | +21.3k / +9.3k / -4.3k | +33.1k / +22.1k / +7.1k |
| mono | +22.6k / +18.0k / -0.6k | +45.9k / +19.9k / +4.0k | +29.7k / +24.2k / +9.0k |
| vote | -14.7k / +5.0k / -10.5k | +16.2k / +9.6k / -8.5k | +24.1k / +17.4k / -1.8k |
| rank | +7.2k / +10.9k / -2.1k | +20.9k / +2.7k / -7.9k | +26.2k / +20.8k / +3.9k |
| cox | -36.0k / -14.6k / -19.9k | -15.6k / -6.8k / -12.8k | -7.6k / -2.6k / -8.6k |
| gru | -23.1k / +0.6k / -12.0k | -9.0k / -2.9k / -14.5k | +21.5k / +20.1k / +1.3k |
## cut a third and cut half, LOW (all / 13w / 8w), hgb against mono
| action | kind | end 2025-12 | end 2026-03 | end 2026-06 |
|---|---|---|---|---|
| cut a third | hgb | +16.9k / +7.8k / +3.5k | +11.0k / +2.8k / -1.5k | +17.3k / +10.6k / +4.4k |
| cut a third | mono | +13.7k / +8.2k / +0.5k | +25.0k / +7.9k / +2.0k | +16.2k / +11.9k / +5.6k |
| cut half | hgb | +21.0k / +11.3k / +3.3k | +15.9k / +5.3k / -4.1k | +26.7k / +17.4k / +6.6k |
| cut half | mono | +14.7k / +13.9k / -0.3k | +38.8k / +15.2k / +3.5k | +23.9k / +19.4k / +8.6k |
## Reading
- The MONOTONE-constrained boosting fixes the 2026-03 end's negative last-8-weeks row on all three cuts (cut two thirds -4.3k to +4.0k, cut a third -1.5k to +2.0k, cut half -4.1k to +3.5k), improves the 13-week gain in that end and the last end, and gives up a little in the first end's total (cut two thirds +29.6k to +22.6k; 8w -0.6k). It is the one new kind that beats the shipped-style team on the weak row.
- Vote team, rank stack, Cox hazard and the GRU do not: the Cox hazard and the GRU are negative in two of three ends (the GRU is +21.5k only in the 2026-06 end); the vote and rank stacks are worse than hgb or mono.
- MEDIUM (not shown): the hgb and mono MEDIUM rows are positive over the totals but negative over 8 weeks in every end for every kind, as in the exact replays.
- Flag files for EX-GATE's K15 replay (worst day first): NY_CHALLENGER_FLAGS_NYPM_{cut_two_thirds, cut_third, cut_half_desk}_mono_v3_end{2025-12, 2026-03, 2026-06}_EXNYPM_v1.csv.
Causality: the 43 inputs are the audited set (30 in-trade inputs 0.0 on 200 rows; desk and range inputs rebuilt and recomputed 0.0); the monotone limits use no information beyond the entry and the path to D.
