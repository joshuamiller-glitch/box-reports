# ASIA_TAKE_REFIT_RECOMMENDATION_EXLON_v1 (EX-LON, 14 Dec 2026)
Exact K15 numbers only (EX-GATE, pair on, causal yes, EXGATE_REPLAY_ASIA_REFITCMP_TAKE_v1.txt and earlier replays), income over 2026 / 32w / 13w / 8w. Take is income-only: drawdown never moves (worst day -46,718 over 2026 / 32w / 13w, -28,607 over 8w; exceptions: weekly MEDIUM 8w -25,572, frozen 8w -28,637).

## 1. Refit schedule: refit MONTHLY (at least), three-year table, HL6
| schedule | LOW | MEDIUM |
|---|---|---|
| FROZEN (fit to 2025-12-31, never refit) | +5.1k / +9.5k / -8.8k / -2.9k | +9.9k / +7.3k / -5.3k / +0.6k |
| MONTHLY | +36.1k / +42.4k / +4.2k / +4.6k | +37.1k / +41.0k / -3.1k / +0.8k |
| WEEKLY | +23.7k / +25.2k / +11.1k / +9.6k | +8.5k / +21.3k / +12.5k / +10.7k |
Monthly beats frozen by +31.0k (LOW) / +27.2k (MEDIUM) over 2026, +32.9k / +33.7k over 32w, +13.0k / +2.2k over 13w, +7.5k / +0.2k over 8w. Weekly beats frozen by +15.7k / +14.0k over 32w and +19.9k / +17.8k over 13w. Frozen is negative over 13w at both dials. Weekly is better than monthly over the last 13 and 8 weeks and worse over 2026 and 32w (LOW -10.5k / -17.0k lower than monthly, MEDIUM -24.7k / -17.5k): income only, no drawdown effect. Recommendation: refit every month (first Monday), HL6 weights, the three-year K10 table, 3 seeds averaged; weekly refit gives no reliable gain (better recently, worse over the year; each is one draw) and costs a bundle swap every week. A frozen file decays: do not run a frozen model past about one month.

## 2. Dial: keep MEDIUM as default; LOW is not reliable
Exact rows of the three different draws of the same recipe (original features, 2026 / 32w / 13w / 8w): MEDIUM avg3 +18.8k / +29.8k / +9.4k / +12.6k, avg3b +8.1k / +20.1k / -2.1k / +3.1k, avg5 +25.5k / +34.3k / +7.5k / +8.8k (positive in every draw over 2026 and 32w); LOW avg3 -15.0k / -6.0k / -0.6k / -0.3k, avg3b +19.2k / +26.7k / +8.0k / +4.7k, avg5 +6.6k / +16.8k / -2.7k / -3.7k (sign flips with the draw). Single seeds at LOW: seed 0 +30.0k, seed 1 -16.4k, seed 2 -10.6k over 2026. Refits on the monthly schedule give LOW +36.1k and MEDIUM +37.1k (no separation). So MEDIUM is the dial that has been positive in every draw over the year; LOW is positive in the monthly refit, in 2 of 3 draws and negative in the single-seed rows. LOW vs MEDIUM over the last 13 weeks is a lottery on the 22-28 extra MEDIUM trades (AS-FADE mostly): the LOW set (21-24 trades) is a strict subset of MEDIUM. Luck band: +/-15k between draws of the same recipe.

## 3. What to ship as the Asia take file
Ship the monthly-refit 3-seed average, MEDIUM default, as the next weekly-update bundle (call it al_v7); al_v5 stays installed until then. Do NOT build al_v7 now. What it needs, in order:
1. EX-GATE: extend the three-year K10 take table (EXGATE_STEPS_Asia_v3H + v3 'takerest' rows) through the latest finished night.
2. EX-LON: rebuild the causal feature file through that night (team_feats_c.py, SES=AS HIST=1 H3=1; needs the nightly tape and the 1-minute cross-market bars through the same night), then run the monthly rolling test with the new month (widen5.py / widen5b.py) and write the flag file with the standard header.
3. EX-GATE: exact K15 on the new month's flags (pair on): worst day, largest loss, full stops before the half not worse than the base cell; income positive over 2026 and 32w at MEDIUM.
4. EX-LON: build the bundle: WEEKNAME=al_v7 BASENAME=al_v5 FEATFILE=team_feats_causal.parquet SES=AS HIST=1 H3=1 START=2023-04-01 python build_al_weekly.py (copies al_v5 untouched, replaces ASIA_take only: one 450-tree ensemble leaf / 3 from seeds 0, 1, 2, three identical members, thresholds from the training score quantiles, dial_default MEDIUM, manifest evidence = the exact rows above, refit_note, diff -r against al_v5 shows only ASIA_take and the root IDs).
5. Checks (all must pass): ensemble parity <= 1e-12 against the mean of the three library predictions on the 1,000 test vectors; causality audit page re-run if any input changed (N3 = 1 + (price - entry) x side / R_original; F1-F6 bar lagged); sha256sum -c; the seed spread of the three single-seed rows reported in the manifest.
6. W-OPS: verify and package; the relay installs under the NEW folder name next to al_v5, keeps al_v5 for rollback, and swaps only if the exact K15 rows of step 3 pass.
Cadence after that: repeat monthly (steps 1-6 with the month's table); skip a month if step 3 fails and keep the installed bundle.
