# BEFORE THE HALF BOARD (W-OPS; first post 15:11Z box clock, 13 Dec 2026; PARTIAL; research only; relay order 1512Z: the box's main job: before the half, all sessions, Asia first). EX-LON (Asia, London) and EX-NYPM (NY) send one line per result; EX-GATE exact K15 rows; updates as new versions (BEFORE_THE_HALF_BOARD_r2.md ...). Rows below are what we already have. Columns: session / action / model kind / input set / yardstick (exact K15 replay, exact K10 per-step table, chain, path) / what the setting was picked on / cells looked at / seeds or training ends / DRAWDOWN FIRST (worst day, largest loss, full stops before the half) / income recent windows first (8w, 13w, 32w, 2026). Spans: the Asia / London shipped sets are 13-month fits (TRAINING_SPANS_V161E.md); three-year runs are marked.
## ASIA (first)
| action | model kind | input set | yardstick; picked on; cells looked at; seeds | drawdown columns (worst day / largest loss / full stops before the half) | income 8w / 13w / 32w / 2026 | verdict |
|---|---|---|---|---|---|---|
| cut_half | boosted classifier, three-year, LOW (EX-GATE replay) | the 30 in-trade inputs | exact K15, pair on; dial LOW fixed in advance; one of many cells; one training end | worst day 2026 -46.7k -> -41.8k, 8w unchanged; largest loss unchanged | -5.2k / +6.2k / +10.9k (32w consecutive) / +9.6k | LEAD (best Asia before-the-half row; last 8 weeks negative; not seed-checked) |
| tighten_pre_025 | per-book GBM (KO-RVWB), three-year | 30 inputs | exact K15, pair on; failing-trade question; 209 acts; one seed | 2026 worst day -46.7k -> -41.4k, 8w -28.6k -> -30.8k (worse); full stops 454 -> 433 | -5.3k / -0.9k / -34.2k / -26.0k (LOW) | NO READ (chain +27.9k did not survive the exact engine) |
| tighten_pre, tighten_pre_025, cut_half | ET + LightGBM + ridge vote (the shipped al_v5 team, 13 months) | 30 inputs | exact K10 step table, rolling 2026 months; LOW fixed in advance; 3 actions; 1 fit per month | n/e (no exact flag row) | LOW 2026: -47.6k / -19.1k / -4.6k (8w +8.0k / +4.7k / -4.1k; months positive 4 / 7 / 6 of 12) | NO READ (OFF) |
| tighten_pre, tighten_pre_025, cut_half | GBM / ET / logit / CatBoost / XGBoost pooled, question change (failing-trade; full stop within 120 / 300 / 900 s) | 30 inputs | exact K10 step sums, rolling 2026; best of many | n/e | LOW 2026 best about -160k / -230k / -170k | NO READ, no seat |
| tighten_pre, tighten_pre_025, cut_half | MLP and kNN look-alikes (failing-trade / full-stop-within-300 s, pooled) | 30 inputs | exact K10 step sums, rolling 2026 | n/e | LOW 2026 -193k..-300k / -265k..-514k / -167k..-390k (2-4 of 12 months positive) | NO READ |
| tighten_pre_025, cut_half | change-point (EX-NYPM closed-form Mahalanobis); regime (wide / narrow 60-minute range); per-book deep GBM | 8 / 30 inputs | exact K10 step sums, rolling 2026; 8 cells looked at; deterministic / seed 0 | n/e | tighten_pre_025 -77.3k / -217.1k (change-point), -92.8k / -142.0k (per-book); cut_half -97.3k / -149.2k, -35.0k / -77.6k | NO READ |
| (running now) | GRU / TCN, hazard / Cox before the half | sequences / 30 inputs | (EX-LON; results to come) | | | RUNNING |
Asia top three so far: (1) cut_half three-year GBM LOW (lead, exact K15); (2) tighten_pre_025 KO-RVWB (no read at K15); (3) the shipped vote team cut_half (-4.6k K10): none has a seat.
## LONDON
| action | model kind | input set | yardstick; picked on; seeds | drawdown columns | income | verdict |
|---|---|---|---|---|---|---|
| tighten_pre, tighten_pre_025, cut_half | ET + LightGBM + ridge vote, 13 months | 30 inputs | exact K10 step table, rolling 2026 (9 months); LOW fixed in advance | n/e | LOW 2026: -8.8k / -13.8k / -9.4k (8w -1.8k / +0.8k / -0.6k) | NO READ (OFF) |
| everything else | every London row is single-seed; none offered | | | | | none |
## NY AM
| action | model kind | input set | yardstick; picked on; seeds | drawdown columns | income | verdict |
|---|---|---|---|---|---|---|
| tighten_pre -0.5R | per-book kNN (EX-GATE K15, rolling flags) | 30 inputs | exact K15; LOW; best of several | 2026 worst day -39.0k -> -44.1k, 32w / 13w -27.6k -> -36.3k (WORSE in every window); full stops 469 -> 420 | LOW 8w +20.1k / 13w +18.5k / 32w +44.9k / 2026 +2.6k | LEAD, NO SEAT (worse worst day) |
| tighten_pre, tighten_pre_025, cut_half | boosted classifier, logistic, kNN, MLP, GRU, Cox, tape readings, internals, per-regime, per-book (EX-NYPM passes 1 to 3) | 30 inputs (+ tape / internals) | exact K10 rolling 2026 | n/e | all negative: -8k to -190k per cell | NO READ |
| tighten_pre (v4 span) | ET + LightGBM + ridge vote, 2.4 years | 30 inputs | exact K10, rolling; one fit | n/e | LOW 2026 +14.6k (8w -7.8k); the three-year refit -33.8k rejected | NO READ (unstable) |
NY AM top three: per-book kNN tighten_pre -0.5R (lead, worse worst day); vote tighten_pre (+14.6k, unstable); none else.
## NY PM
| action | model kind | input set | yardstick; picked on; seeds | drawdown columns | income 8w / 13w / 32w / 2026 | verdict |
|---|---|---|---|---|---|---|
| cut_half | boosted classifier + ten tape readings (stopclfTX), LOW | 30 inputs + 10 tape readings | exact K15 (rolling flags); LOW; K10 3-seed +25.4k / +20.8k / +29.8k positive in every seed; one of many cells | worst day base -25.3k improved to about -24k; largest loss unchanged; full stops before the half 156 -> 80 | -4.8k / +3.2k / +28.0k / +32.9k (LOW) | LEAD: the best before-the-half row on the box; 8w negative; needs the ten live tape readings (ny_v7 option) |
| tighten_pre -0.25R | same + tape (K15) | 30 + 10 | exact K15; K10 3 seeds +20.9k / +15.3k / +20.9k | worst day improved; full stops 156 -> 89 | -24.6k / +2.8k / +16.0k / +18.3k (LOW) | LEAD, 8w negative |
| tighten_pre -0.5R | same + tape (K15) | 30 + 10 | exact K15; K10 3 seeds +10.7k / +4.8k / +4.8k | 2026 worst day -25.3k -> -36.2k (WORSE) | -42.6k / -13.1k / +31.4k / -8.4k (LOW) | NO READ |
| cut_half, tighten_pre -0.5R | kNN look-alikes (K15); plain boosted classifier (K15) | 30 inputs | exact K15 rolling flags | cut_half kNN LOW +52.1k 2026 but 8w -18.7k; classifier LOW +14.7k / +21.3k / +8.6k / -6.9k | see rows | cut_half classifier: LEAD (3 seeds +14.7k / +9.0k / +18.4k); kNN NO READ |
NY PM top three: (1) cut_half classifier + tape; (2) tighten_pre -0.25R + tape; (3) cut_half plain classifier.
## HELD (lead, waiting for the owner's decision): scale-in ADD sets (all sessions), NY AM / NY PM start_half, LONDON_start_half retry. NOT started.
## HOW TO READ: income is exact dollars of the acts only; drawdown columns come first because Josh leads with them: 'n/e' = no exact flag row yet; every 'LEAD' is the best of many cells (selection effect) and no row is offered on a single run (seed rule). EX-LON / EX-NYPM / EX-GATE lines are folded in as they arrive.
