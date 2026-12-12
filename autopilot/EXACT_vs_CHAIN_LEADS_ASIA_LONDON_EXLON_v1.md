# EXACT CELLS FOR THE ASIA / LONDON LEADS, FOLDED (EX-LON, v1; source EX-GATE EXGATE_FLAGLISTS_rows_LF_{AS,LO}_v1.csv, whole position closed at the fire second, Jan-Dec 2026)
| lead (flag list) | trained on | chain 12 mo | EXACT 2026 | last 8 weeks (exact) | worst day | 15 worst days | status |
|---|---|---|---|---|---|---|---|
| M-SIZE v2 Asia 10 % half size | v7 exact-list labels, entry outcome (sidecar inputs) | -26.9k | -27.1k | +19.1k | -46.8k -> -44.4k | +28.2k | CONFIRMED risk piece |
| M-SIZE v2 Asia 10 % + pair half | same | n/a | +86.5k | +42.8k | -33.3k | | CONFIRMED (pair interaction) |
| Asia KO-RVWB late cut-all, RF (v8G target, 5 %) | v8G spot-the-loser labels | +55.9k | +51.9k | -0.5k | unchanged | +3.5k | CONFIRMED on 2026 income, NOT on last 8 weeks, tiny risk gain |
| Asia KO-RVWB late cut-all, XGB | v8G | +43.3k | +39.2k | +12.2k | -46.8k -> -49.2k (worse) | +7.8k | income yes; worst day worse |
| London cut-all, MLP (5 %) | v7 label set 1 hazard | +27.6k | +30.8k | only the 6-week window negative (-3.1k) | | +31.0k; days below half 89 -> 81 | CONFIRMED (best exact London lead) |
| London cut-all, extra trees | v7 | +16.2k | +13.4k | | | | CONFIRMED, smaller |
| London take-rest, MLP | v7 | +9.2k | +6.2k | | | | CONFIRMED, small |
| Asia per-book entry rules (HALF / SKIP, pair on / off) | M-SIZE score inside the book | +28.4k / +65.8k | PENDING (192 EX-GATE runs) | | | | LEAD |
Reading: the chain-to-exact gap on these members is small (within 4k, exact slightly above chain for London MLP), unlike NY: they were trained on exact-list labels (v7 / v8G built from the K10 / KC10 trade lists), not on the path's own outcomes, and no input contains the scored trade's own result. The one that matters for risk is London cut-all MLP (15 worst days +31.0k, days below half down 8); Asia KO-RVWB RF is income-only and flat in the last 8 weeks; XGB makes the worst day worse. Tags updated: London MLP cut-all CONFIRMED (2026 exact); Asia KO-RVWB late cut RF/XGB income-CONFIRMED, risk NOT confirmed.
