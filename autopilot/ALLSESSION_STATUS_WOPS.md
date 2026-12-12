# ALLSESSION_STATUS_WOPS (W-OPS; updated every 30 min; 22:05Z page 2: NY status from EX-NYPM 22:03Z; grid_note NY: 5-second grid, asked every second, tested on 47,406 one-second rows, fire rate per row same at every offset, thresholds valid, fires about 3 s earlier per trade). Columns: target table landed | trained | bundled | verified | exact row. Y / n / -.
| session | action | table | trained | bundled | verified | exact row |
|---|---|---|---|---|---|---|
| NYAM | tighten_post | path table; exact per-step table n | Y (v002, path-trained) | Y v002 | Y | (a) +40.2k vs WL05 alone +56.1k (exact) |
| NYPM | tighten_post | path table; exact n | Y (v002) | Y v002 | Y | model +12.5k vs WL05 +27.9k (exact) |
| ASIA | tighten_post | n | n | n | n | n |
| ASIA | tighten_pre (-0.5) and tighten_pre_025 (-0.25; first dropped if capacity runs out) | n | n | n | n | n |
| ASIA | take | n | n | n | n | n |
| ASIA | cut_half | n | n | n | n | n |
| LONDON | tighten_post / tighten_pre + tighten_pre_025 (first dropped) / take / cut_half | n | n | n | n | n |
| NYAM, NYPM | take | exact table n; path leads (AM +4k to +14k, PM negative) | n | n | n | flag lists at EX-GATE |
| NYAM, NYPM | tighten_pre + tighten_pre_025 (first dropped) | n (straight-stop label) | n | n | n | n |
| NYAM, NYPM | cut_half | n | n | n | n | path: every dial loses; default LOW or OFF |
| ASIA | start_half | Y (M-SIZE v4) | Y (v4) | Y bundle_exlon_msize_v4 | Y | research-team exact rows (rolling); pair-alone increment pending |
| NYAM | start_half | exact trade lists | Y (path-scaled; LOGIT +30.3k path) | n | n | flag lists at EX-GATE |
| LONDON / NYPM | start_half | n | n | n | n | n |
| ASIA / LONDON / NYAM / NYPM | add | n | n | n | n | n |
Sets now 16 + 8 = 24 (28 folders: tighten_pre + tighten_pre_025 (first dropped)). Priority: M-SIZE, tighten_post, take, tighten_pre, start_half/add, cut_half.
Separate live pieces: Asia M-SIZE entry size (bundle_exlon_msize_v4, verified, research-team exact rows). Updated rows from agents' posts only.

Page 3 (22:10Z, from EX-LON): Asia and London tighten_post and take: EX-GATE exact target tables (step runs, close-all steps) about 00:30Z, training right after, then EX-GATE replays flags for the exact row. tighten_pre (-0.5 R, -0.25 R at 60/180/600 s) and cut_half: pre-half cells queued at EX-GATE, training aimed at the 03:30Z window. ASIA_start_half = M-SIZE v4; ASIA_add waits on EX-GATE's start-half and add tables. grid_note Asia/London: trained on the 5-second grid, asked every second; row fire rate 5 / 10 / 20 percent at both grids (path-only grid test, chain target); per trade LOW / MEDIUM about the same (3.8 to 3.8, 6.7 to 7.2 percent), HIGH more (33.2 to 37.3 percent); median 2 s earlier in 76-84 percent of trades. EX-LON has its own code/ex_lon_cut/wb/shared_builder.py: to be run through the W-OPS verifier (or replaced by walkback_bundle_builder_wops.py) before freeze.

Page 4 (2305Z): column 'exact row at K15?': NY tighten_post v002 (a) +40.2k vs WL05 alone +56.1k = K10 only; NY PM model +12.5k = K10 only; Asia M-SIZE v4 research-team exact rows = K10 only; every other set N (no exact row yet). Rerun order at K15: pair, WL05 NODE / OFI, HC60, M-START / M-ADD, Asia first. Cap = 15,000 dollars per entry, decided (Josh, via the relay 2305Z).

Page 5 (22:12Z): no new landings; waiting on EX-GATE exact action tables (about 00:30Z for step runs / close-all; pre-half cells queued). Trial folder trial_allsession (ASIA_take, pseudo table) passes the verifier: not a set. 02:00Z list is due.

Page 6 (22:30Z): ASIA start_half (M-SIZE v4) increment on top of the pair now exact at K10: research 5 percent +9.3 / +6.4 / +9.9 / +8.0 / +4.8k (2026 / 32w / 13w / 8w / 6w), 10 percent -53.2 / -20.0 / +2.6 / +3.9 / +4.2k; trio 5 percent -65.3 / -23.9 / +1.0 / +0.3 / -0.4k; lead recommends LOW (5 percent) as starting dial. exact row at K15? K10 only. Everything else unchanged; EX-GATE action tables about 00:30Z.

Page 7 (22:47Z, for the 23:00Z board). Exact row at K15?: Asia pair Y; Asia M-SIZE v4 (research flags) Y (5 percent +10.6 / +6.3 / +9.7 / +7.8 / +4.6k; 10 percent -58.7 / -27.1 / +2.4 / +3.8 / +4.0k); WL05 NY AM NODE+OFI Y (+112.4k); WL05 NY PM DELTA/DOW Y (positive every window); NY tighten_post v002 K10 only (exact-trained model: no beat of WL05); Asia take / tighten_post: history test no consistent gain, ships LOW, K10 only; London take-rest MLP / cut-all MLP K10 only; everything else N. Tables: NY post-half about 23:00Z; Asia/London per-step about 00:15Z; K15 start-half/add about 02:30Z. Data note: corrupt 2025-11-27 print excluded. Liveness at 22:45Z: EX-NYPM reports every ~2 minutes (last 22:29Z report seen, watcher armed 22:23Z); EX-LON posted 22:38Z (Asia history build + history test).
