# Chain test: strict-bar F1-F6 and no-N3 retrains of the NY post-half sets (EX-NYPM, 13 Dec 2026; exact K10 per-step tables, expanding rolling fit, HL6, same scoreboard; rolling 2026 gain LOW / MEDIUM (months positive), last 8 weeks; K15 chain not replayed: signs do not change)
Basis: the refit-type team (Extra Trees + LightGBM + ridge, 2023-04 on), the same procedure as ny_v5. Stored = as shipped inputs; strict-F = F1-F6 recomputed with bar END <= D (fill print time + t); no-N3 = N3_dstopR dropped (29 inputs).
| set | stored | strict F | no N3 |
|---|---|---|---|
| NYAM take | LOW +12.1k (8/9) / MED +14.0k (7/11) | +12.3k / +13.9k | +14.7k (9/10) / +12.9k |
| NYAM tighten_post | LOW +4.2k / MED +18.7k | +5.3k / +14.0k | +5.9k / +14.6k |
| NYPM take | LOW +7.1k / MED +15.1k (last8 -0.3k) | +9.9k / +14.6k | +6.3k / +9.6k |
| NYPM tighten_post | LOW +5.5k / MED +1.5k | +7.0k / -1.0k | +6.4k / +7.1k |
Reading: strict-bar F changes no sign (differences within about 5k at MEDIUM, noise); dropping N3 costs nothing on NYAM take and tighten_post and about 5.5k at NYPM take MEDIUM (+15.1k to +9.6k, still positive). The leaked share of rows is 1.35 percent (NY AM) and 0.57 percent (NY PM) (audit3: bar closes after D; values change up to 0.2-0.3 percent return on those rows).
Change-point take without N3 (7 inputs; three fixed ends 2025-12 / 2026-03 / 2026-06; K10 table sums LOW / MEDIUM): +12.6k / +10.6k, +16.1k / +21.4k, +8.9k / +5.9k, against the 8-input +18.5k / +13.5k, +20.1k / +29.1k, +13.0k / +12.6k: positive in every end but lower; a 7-input final fit needs its own thresholds and matrices (not built).
Other inputs defined from the working stop: none. N3_dstopR is the only one (training = original stop; see NYRUN_N3_CORRECTION_EXNYPM_v2.md). N10_half_done = peak >= 0.5 T and 2+ lots (matches live while the half sale fires at that moment); N11_lots_share follows from N10; T_over_R is the fixed target over the original stop; no other input uses a stop price, lock, WL05 or pace-of-stop state.
Verdict: a no-N3 bundle (new name, e.g. ny_v7cp3) is a viable alternative if the relay prefers not to send 1 + opR; not built. Strict-bar F rebuild: recommended for the weekly retrain (no sign changes now).
