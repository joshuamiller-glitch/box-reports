# RUNNER-MODE SCORES OF LANDED PREDICTION FILES (W-OPS, 17:28Z box clock; code autopilot/MODEL_SCOREBOARD_wops_runner_sim_v3.py; labels EXGATE_WEEKS_*_RUNNER_LABELS_v2; 32 weeks, 3,108 runner legs; take now = next print less a tick, tighten to entry = ns-exact first-return flag, fee 4.84 a lot; rank dial top 5 / 10 / 20% of scores, threshold from the other 31 weeks (leave-one-WEEK-out, NOT walk-forward); chain level: exact is 0.2-0.7 of chain; signs and ranks only). File scored: EXNYPM_runner_preds_loo_v1.parquet (NY legs only: Asia / London legs keep the live result, so ALL below = NY gain only). EX-LON's runner_window_preds_v2.parquet (win_* models; p_take_now empty = tighten only) is not yet scored (12.9M rows).
BASELINE TO BEAT (mechanical tighten at the first row after the half, same legs): NY AM +65.6k, NY PM +33.2k, ALL +119.1k (+1.9%); worst day +4.0k vs +1.5k live; largest loss -1.1k vs -11.0k; days below half 0 vs 3.
| model | top x% | NY AM income change | NY PM | ALL (= NY) | worst day (policy vs live) | largest loss | days below half |
|---|---|---|---|---|---|---|---|
| logistic | 5% | +73.1k | +5.1k | +78.1k | +3.3k vs +1.5k | -11.0k vs -11.0k | 0 vs 3 |
| logistic | 10% | +64.2k | +12.1k | +76.3k | +3.3k vs +1.5k | same | 0 vs 3 |
| logistic | 20% | +57.4k | -0.5k | +56.9k | +3.3k vs +1.5k | same | 0 vs 3 |
| LightGBM | 5% / 10% / 20% | +48.1k / +70.4k / +49.7k | -8.3k / -3.6k / -10.9k | +39.8k / +66.8k / +38.8k | +3.3k / +3.3k / +3.8k vs +1.5k | same | 0-1 vs 3 |
| mixavg3 | 5% / 10% / 20% | +43.9k / +49.9k / +54.8k | -5.9k / -7.5k / +7.0k | +37.9k / +42.3k / +61.8k | +1.2k / +3.3k / +3.8k vs +1.5k | same | 0-1 vs 3 |
READING: no model reaches the mechanical tighten on the whole (+119.1k): the best (logistic top 5%) is +78.1k; on NY AM logistic top 5% (+73.1k) and LightGBM top 10% (+70.4k) are within noise of the mechanical +65.6k (+7k, not a result: leave-one-week-out, one file, rank dial chosen by me for display); on NY PM every model is far below the mechanical +33.2k and several are negative. Consistent with EX-NYPM's 'no model beats the mechanical tighten': the spec keeps the mechanical rule (P4) and uses no model.

## 2. EX-LON's runner_window_preds_v2.parquet (Asia + London legs only; win_* models, TIGHTEN only (p_take_now empty); scored 17:31Z box clock; same rules; NY legs unchanged = 0 here)
BASELINE (mechanical tighten at the first row, same legs): Asia +10.4k, London +10.0k (Asia + London +20.3k).
| model | top x% | Asia | London | Asia + London | worst day (London) policy vs live | days below half (ALL) |
|---|---|---|---|---|---|---|
| win_logistic | 5% | +57.5k | +44.7k | +102.2k | -14.6k vs -14.6k | 2 vs 3 |
| win_logistic | 10% | +25.9k | +98.3k | +124.2k | -9.9k vs -14.6k | 2 vs 3 |
| win_lightgbm | 5% / 10% | +19.6k / +20.1k | +20.6k / +20.2k | +40.2k | -14.6k vs -14.6k | 3 vs 3 |
| win_mix_avg | 5% / 10% | +39.8k / +0.7k | +25.8k / +27.2k | +65.6k / +27.8k | -14.6k vs -14.6k | 3 vs 3 |
READING: win_logistic is the one model that beats the mechanical tighten in Asia and London on the chain (+102k to +124k vs +20.3k), but (a) the result moves 4x between top 5% and top 10% (London +44.7k -> +98.3k, Asia +57.5k -> +25.9k): a sign without a stable size; (b) leave-one-week-out, not walk-forward; (c) EX-LON's own audit says the London gain is concentrated (LO-CRUDE +92.5k, top 5 legs = 57%); (d) the other two models give +28k to +66k; (e) the largest loss is unchanged (-11.0k) and the worst day improves only for logistic top 10% London (-9.9k vs -14.6k). Status: CHAIN-LEAD, NOT CODED; the exact cell with EX-LON's tighten flags on London / Asia (EXLON_FLAGS_RUNNER_TIGHTEN_GATE_v1.csv) is the test: request to EX-GATE. The mechanical rule stays in P4.
