# DS3_SIGNAL_BAR_GRID - whole trigger library x every bar row x session (W-GRIDA), FIRST PASS, NAKED SCREEN
VERDICT (data ends 2026-11-12; naked screen with bar-scaled brackets, no layers, NOT an engine verdict; first heat table on built bars; nulls: random-entry replicas rand1,randd8a,randd8ax,randd8b,randd8bx): see the headline table - a trigger x bar counts only by EXCESS over the null distribution of the BEST pick; nothing here is a pass until the engine row with layers exists.

Header: pick window end = newest data week (2026-11-12); refit date = every 2 weeks, this table refreshed 2026-12-02 22:50Z; trials counted = number of cells (below); correction = best-pick null (random-entry replicas, shifted labels 2/3/5 weeks), no White/SPA at screen level; PBO not computed here; selection = walk-forward rolling (trailing 26 weeks pick, next 2 weeks scored), all numbers out of sample; prior-year flags AMBER 15-30% / RED >30% worse than doing nothing; data end 2026-11-12. Spec: autopilot/PREREG_SIGNAL_BAR_GRID.md.

**CORRECTION 02:30Z (read first): every random-entry null file produced by the fast path before 02:30Z was an exact COPY of the real result (the fast runner did not recognise the tag p1randN), so all earlier excess / percentile / null columns and the claim of null draws were INVALID (excess 0.0, percentile 1.00 = no null). 31,413 such files were deleted; the 1,411 legacy-runner null files are valid. Nulls are being regenerated; a null column is shown only when the null pool covers >= 80% of the real pool, otherwise it reads NO NULL YET. Real results are unaffected.**

**NULL AUDIT (assertions: a null file must differ from its real file; null mean pts/trade at plain 60/60 must be negative and above -6; a tag failing is rejected and its columns read NO NULL YET):**
| null tag | files | sampled | identical to real | mean pts/trade London / NYAM / NYPM / Asia | accepted | share of real cells covered (per session) | note |
|---|---|---|---|---|---|---|---|
| p1rand1 | 67386 | 400 | 0.000 | -0.67 / -0.61 / -0.64 / -0.91 | YES | {"Asia": 0.964, "London": 0.959, "NYAM": 0.959, "NYPM": 0.959} |  |
| p1rand10 | 459 | 400 | 0.000 | -0.66 / -0.57 / -0.59 / -0.97 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand11 | 459 | 400 | 0.000 | -0.67 / -0.58 / -0.58 / -0.99 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand12 | 453 | 400 | 0.000 | -0.65 / -0.59 / -0.59 / -0.99 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand13 | 348 | 348 | 0.000 | -0.64 / -0.59 / -0.61 / -0.96 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand14 | 317 | 317 | 0.000 | -0.65 / -0.61 / -0.60 / -0.96 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand15 | 317 | 317 | 0.000 | -0.63 / -0.60 / -0.60 / -0.91 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand16 | 317 | 317 | 0.000 | -0.66 / -0.59 / -0.60 / -0.96 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand17 | 317 | 317 | 0.000 | -0.64 / -0.60 / -0.59 / -0.98 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand18 | 317 | 317 | 0.000 | -0.66 / -0.59 / -0.61 / -0.96 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand19 | 400 | 400 | 0.000 | -0.66 / -0.61 / -0.62 / -0.95 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand2 | 67386 | 400 | 0.000 | -0.69 / -0.63 / -0.63 / -0.91 | YES | {"Asia": 0.964, "London": 0.959, "NYAM": 0.959, "NYPM": 0.959} |  |
| p1rand20 | 527 | 400 | 0.000 | -0.65 / -0.61 / -0.62 / -0.98 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand21 | 135 | 135 | 0.000 | -0.65 / -0.62 / -0.61 / -0.92 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand22 | 135 | 135 | 0.000 | -0.66 / -0.61 / -0.60 / -0.94 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand23 | 135 | 135 | 0.000 | -0.66 / -0.60 / -0.60 / -0.95 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand24 | 135 | 135 | 0.000 | -0.64 / -0.63 / -0.62 / -0.93 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand25 | 135 | 135 | 0.000 | -0.68 / -0.60 / -0.61 / -0.94 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand26 | 2 | 2 | 0.000 | -0.35 / -0.30 / -0.63 / -0.63 | NO | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} | fewer than 20 comparable files |
| p1rand27 | 2 | 2 | 0.000 | -0.93 / -0.57 / -0.62 / -0.64 | NO | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} | fewer than 20 comparable files |
| p1rand28 | 2 | 2 | 0.000 | -0.53 / -0.51 / -1.04 / -0.84 | NO | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} | fewer than 20 comparable files |
| p1rand29 | 2 | 2 | 0.000 | -0.47 / -0.77 / -0.68 / -0.71 | NO | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} | fewer than 20 comparable files |
| p1rand3 | 26674 | 400 | 0.000 | -0.65 / -0.63 / -0.62 / -0.90 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand30 | 2 | 2 | 0.000 | -0.85 / -0.67 / -0.71 / -0.70 | NO | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} | fewer than 20 comparable files |
| p1rand4 | 26536 | 400 | 0.000 | -0.69 / -0.63 / -0.62 / -0.93 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand5 | 26443 | 400 | 0.000 | -0.66 / -0.61 / -0.63 / -0.92 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand6 | 459 | 400 | 0.000 | -0.66 / -0.61 / -0.58 / -0.96 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand7 | 459 | 400 | 0.000 | -0.65 / -0.59 / -0.60 / -0.97 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand8 | 459 | 400 | 0.000 | -0.65 / -0.59 / -0.59 / -0.99 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
| p1rand9 | 459 | 400 | 0.000 | -0.66 / -0.59 / -0.59 / -0.98 | YES | {"Asia": null, "London": null, "NYAM": null, "NYPM": null} |  |
Draws per cell = number of accepted null tags covering the pool (see per-session null_cover); needs >= 5 before any LEAD label.

**STATUS (PARTIAL until pass 1 completes; refreshed 2026-12-02 22:50Z):** result files per tag {"acctt1": 4, "acctt2": 1, "bench14": 1, "bench7": 1, "bfl17": 6036, "bfl17test": 1, "bfl7test": 1, "d8real": 24, "d8realx": 622, "p1audit": 436, "p1audit2": 436, "p1det": 3, "p1flow_absorbx": 213, "p1flow_bookx": 213, "p1flow_deltax": 214, "p1flow_speedx": 212, "p1flow_wallx": 212, "p1gridops_test": 0, "p1probe": 2, "p1rand1": 67727, "p1rand10": 459, "p1rand11": 459, "p1rand12": 453, "p1rand13": 348, "p1rand14": 317, "p1rand15": 317, "p1rand16": 317, "p1rand17": 317, "p1rand18": 317, "p1rand19": 400, "p1rand2": 67727, "p1rand20": 527, "p1rand21": 135, "p1rand22": 135, "p1rand23": 135, "p1rand24": 135, "p1rand25": 135, "p1rand26": 2, "p1rand27": 2, "p1rand28": 2, "p1rand29": 2, "p1rand3": 26674, "p1rand30": 2, "p1rand4": 26536, "p1rand5": 26443, "p1rand6": 459, "p1rand7": 459, "p1rand8": 459, "p1rand9": 459, "p1real": 69683, "p1realx": 4124, "p1stale": 67, "p1stamptest": 1, "rand1": 0, "randd8a": 0, "randd8ax": 0, "randd8b": 0, "randd8bx": 0, "real": 1654}; bar families present as columns: ACTIVITY, ACTIVITY(book), ANCHORED, COMPOSITE, FOOTPRINT, INFORMATION, INFORMATION(book), PRICE, PROFILE, SESSION-RELATIVE, SMOOTHING, TIME, UNKNOWN; null draws per cell (random-entry replicas in the scored sessions): {"Asia": 2, "London": 2, "NYAM": 2, "NYPM": 2}; live-seven baseline: IN (125 rows). Sessions published: Asia, London, NYAM, NYPM (a session whose scoring failed is simply absent). Next refresh within 30 min (gcycle).

**Every number on this page comes from: PASS 1 (coarse grid: 2-3 settings per variant spanning the range; brackets plain 60/60 + sym15u; real + rand1/rand2 nulls; long/short = side split).**

## Five-line summary
1. Tried: every trigger module (bands, trend flips, momentum; W-GRIDB/C/D families join as their modules pass the contract check) on every built bar row, long/short/both, 7 brackets, tape fills + measured slippage + $4.84, flat at session end.
2. Judged: rolling pick on the trailing 26 weeks, scored on the next 2 weeks; neighbour-agreed pick beside the free pick; excess over random-entry null of the best pick.
3. Holds / does not: see the heat tables below (only cells with positive excess AND percentile >= 0.9 deserve attention).
4. Needs in D7: trigger modules are bar-indicator only (no new feed) except book/tape families flagged in TRIGGER_REGISTRY.md; non-time bars need a custom BarsType (BAR_REGISTRY.md).
5. Next: top cells -> live layers (fast replay) -> exact JL3 engine with controls (identity first); then Asia.

## Progress (2026-12-02 22:50Z)
COVERAGE (this table is PARTIAL while pass 1 runs): result files per tag {"acctt1": 4, "acctt2": 1, "bench14": 1, "bench7": 1, "bfl17": 6036, "bfl17test": 1, "bfl7test": 1, "d8real": 24, "d8realx": 622, "p1audit": 436, "p1audit2": 436, "p1det": 3, "p1flow_absorbx": 213, "p1flow_bookx": 213, "p1flow_deltax": 214, "p1flow_speedx": 212, "p1flow_wallx": 212, "p1gridops_test": 0, "p1probe": 2, "p1rand1": 67727, "p1rand10": 459, "p1rand11": 459, "p1rand12": 453, "p1rand13": 348, "p1rand14": 317, "p1rand15": 317, "p1rand16": 317, "p1rand17": 317, "p1rand18": 317, "p1rand19": 400, "p1rand2": 67727, "p1rand20": 527, "p1rand21": 135, "p1rand22": 135, "p1rand23": 135, "p1rand24": 135, "p1rand25": 135, "p1rand26": 2, "p1rand27": 2, "p1rand28": 2, "p1rand29": 2, "p1rand3": 26674, "p1rand30": 2, "p1rand4": 26536, "p1rand5": 26443, "p1rand6": 459, "p1rand7": 459, "p1rand8": 459, "p1rand9": 459, "p1real": 69683, "p1realx": 4124, "p1stale": 67, "p1stamptest": 1, "rand1": 0, "randd8a": 0, "randd8ax": 0, "randd8b": 0, "randd8bx": 0, "real": 1654}; loop status: 2026-12-02T22:50Z rows=327 mods=147 todo=9 running=0. 
Cells scored per session: {"Asia": 11813355, "London": 12747364, "NYAM": 13942723, "NYPM": 13954138}

## London
### Headline: best pick over the whole grid (OOS mean pts/week at 1 lot, 4.84 incl)
| pick | OOS pts/wk | R/trade | ulcer (wk pts) | persistence | L6M pts/wk | L3M pts/wk | null mean | null max | excess | pctile | shifted-label mean | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| free | -29.7 | -0.026 | 1523.6 | 0.44 | -49.2 | 29.5 | 0.4 | 10.5 | -30.1 | 0.00 | -7.6 | {"2023": "RED", "2024": "RED", "2025": "RED", "2026": "RED"} |
| agreed | -38.8 | -0.034 | 1943.6 | 0.44 | -58.7 | 29.5 | 4.8 | 15.4 | -43.7 | 0.00 | -7.3 | {"2023": "RED", "2024": "RED", "2025": "RED", "2026": "RED"} |
### Heat table (neighbour-agreed pick): trigger family x bar family; cell = OOS pts/wk [excess over null best-pick; percentile among null draws]; ulcer/persistence in the csv
| trigger family | ACTIVITY | ACTIVITY(book) | ANCHORED | COMPOSITE | FOOTPRINT | INFORMATION | INFORMATION(book) | PRICE | PROFILE | SESSION-RELATIVE | SMOOTHING | TIME | UNKNOWN |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| bands | -33.7 [-43.8; 0.00] | -29.8 [-15.0; 0.00] | 3.9 [10.0; 1.00] | -10.7 [20.7; 1.00] | -8.0 [15.8; 1.00] | -3.9 [-14.7; 0.00] | -21.3 [-17.9; 0.50] | -36.3 [-46.8; 0.00] | -5.1 [-8.6; 0.50] | -13.5 [8.6; 0.50] | -3.9 [6.8; 1.00] | -13.6 [-15.5; 0.50] | -10.5 [2.3; 0.50] |
| bands (native) | -11.1 [16.1; 1.00] | 1.4 [11.8; 1.00] | 16.0 [21.9; 1.00] | -12.1 [-13.7; 0.00] | -9.4 [12.2; 1.00] | 2.8 [10.8; 1.00] | -9.3 [-3.8; 0.50] | -17.6 [1.2; 0.50] | -24.2 [-23.2; 0.00] | -19.1 [-31.8; 0.00] | -21.2 [5.1; 1.00] | -5.5 [16.2; 1.00] | -14.6 [2.2; 0.50] |
| barnative | -20.2 [3.0; 0.50] | 3.1 [11.4; 0.50] | -4.8 [-6.8; 0.00] | 3.7 [3.6; 0.50] | 1.3 [-1.3; 0.50] | -38.9 [2.3; 0.50] | -20.3 [-2.5; 0.50] | 1.1 [35.5; 1.00] | 3.4 [-4.6; 0.00] | -6.8 [12.7; 1.00] | -30.3 [-36.0; 0.00] | -12.0 [0.9; 0.50] | -4.5 [3.7; 0.50] |
| book | -2.2 [-9.3; 0.50] | -26.5 [-38.8; 0.00] | n/a (no signals by construction) | -22.8 [-43.4; 0.00] | n/a (no signals by construction) | -28.3 [-13.6; 0.00] | -29.4 [-20.1; 0.00] | 19.6 [37.6; 1.00] | n/a (no signals by construction) | 18.4 [41.0; 1.00] | -29.0 [-9.6; 0.00] | -12.6 [-7.7; 0.00] | -26.1 [-26.5; 0.00] |
| book (native) | -1.1 [-2.3; 0.50] | -20.9 [-26.8; 0.00] | n/a (no signals by construction) | -6.8 [-3.1; 0.50] | n/a (no signals by construction) | -9.5 [-5.5; 0.50] | -6.1 [-3.4; 0.00] | -9.5 [-13.5; 0.00] | n/a (no signals by construction) | -8.1 [-9.9; 0.50] | -5.9 [-12.4; 0.50] | -9.4 [-1.5; 0.50] | -6.4 [-7.1; 0.00] |
| confluence | -3.3 [-13.5; 0.00] | -23.9 [-8.0; 0.00] | -3.9 [-1.7; 0.50] | -33.1 [-23.2; 0.00] | -16.2 [4.0; 1.00] | -5.1 [8.7; 0.50] | -6.3 [14.5; 1.00] | -14.2 [-32.2; 0.00] | -5.5 [-2.3; 0.50] | -5.0 [-0.3; 0.50] | -27.6 [-20.1; 0.00] | 3.6 [4.6; 1.00] | -27.0 [-35.3; 0.00] |
| levels | -19.2 [-13.9; 0.00] | -16.2 [5.3; 0.50] | -7.3 [-2.8; 0.50] | 3.6 [13.6; 1.00] | -35.8 [-17.2; 0.00] | 1.8 [-0.1; 0.50] | -7.8 [10.7; 1.00] | 23.5 [29.2; 1.00] | -12.3 [-21.0; 0.00] | 10.0 [27.6; 1.00] | -13.1 [-17.2; 0.50] | 2.4 [21.3; 1.00] | -26.5 [-11.3; 0.00] |
| levels (native) | -13.9 [1.1; 0.50] | -33.0 [-26.3; 0.00] | 0.5 [7.5; 0.50] | -6.4 [26.5; 1.00] | 11.0 [35.6; 1.00] | -29.8 [4.1; 0.50] | -34.5 [-17.3; 0.00] | 2.6 [11.9; 0.50] | -24.0 [-27.7; 0.00] | -30.5 [-28.7; 0.00] | -2.8 [-1.5; 0.50] | 14.3 [7.6; 1.00] | -2.0 [31.0; 1.00] |
| live | -5.7 [1.2; 0.50] | -44.6 [-46.2; 0.00] | -1.1 [4.4; 1.00] | -38.7 [-14.2; 0.50] | -11.4 [-12.4; 0.00] | -6.3 [-15.1; 0.50] | -29.8 [-20.7; 0.00] | -9.1 [-16.0; 0.00] | n/a (no signals by construction) | -25.4 [-17.9; 0.00] | -7.5 [8.6; 1.00] | 3.0 [6.4; 1.00] | 2.9 [9.2; 0.50] |
| manual | -20.3 [-1.7; 0.50] | -3.2 [-0.7; 0.50] | -16.6 [-10.0; 0.00] | -33.1 [-37.2; 0.00] | -11.3 [-18.6; 0.00] | 13.3 [21.7; 0.50] | -9.1 [-2.0; 0.00] | -12.4 [0.6; 0.50] | 2.6 [1.3; 0.50] | -6.9 [-1.9; 0.50] | -7.2 [5.2; 0.50] | -25.2 [-15.1; 0.00] | -8.0 [9.5; 1.00] |
| manual (native) | 0.6 [-4.1; 0.00] | 0.9 [17.7; 1.00] | 0.0 [5.3; 1.00] | -3.8 [13.4; 1.00] | 2.2 [no null yet] | -7.7 [-7.5; 0.00] | 16.4 [27.3; 1.00] | -19.9 [-21.5; 0.50] | n/a (no signals by construction) | 4.8 [19.9; 1.00] | 1.6 [25.7; 1.00] | -20.9 [6.9; 1.00] | -28.9 [-11.9; 0.00] |
| momentum | -6.2 [2.9; 1.00] | -2.3 [9.4; 1.00] | 0.1 [-4.0; 0.50] | 1.4 [4.0; 0.50] | 2.7 [20.4; 1.00] | -24.9 [-19.1; 0.00] | -7.3 [0.7; 0.50] | 0.6 [-2.4; 0.50] | 3.9 [9.7; 1.00] | -22.3 [-27.1; 0.00] | 10.7 [15.4; 1.00] | -27.0 [-15.1; 0.00] | 19.9 [15.1; 1.00] |
| momentum (native) | -19.6 [4.4; 0.50] | 5.4 [1.6; 0.50] | -20.6 [-36.7; 0.00] | -9.1 [-12.7; 0.50] | 5.1 [1.5; 0.50] | -17.1 [-1.2; 0.50] | -1.6 [19.6; 1.00] | -8.6 [9.1; 1.00] | 1.8 [-1.5; 0.50] | 11.6 [14.1; 1.00] | -3.7 [-2.1; 0.50] | -17.4 [4.8; 0.50] | -11.2 [-9.0; 0.00] |
| pullback | -22.3 [-25.4; 0.00] | -5.8 [17.8; 1.00] | 4.9 [2.8; 0.50] | 4.1 [28.6; 1.00] | -20.2 [-5.2; 0.50] | -3.3 [-11.0; 0.50] | -8.8 [5.2; 0.50] | 10.2 [-15.4; 0.00] | 0.1 [3.4; 1.00] | -31.2 [-30.4; 0.00] | -22.7 [-12.2; 0.00] | -4.2 [20.3; 1.00] | 1.1 [35.0; 1.00] |
| pullback (native) | -7.7 [-10.3; 0.50] | -16.6 [-9.4; 0.00] | -1.5 [-3.0; 0.50] | 16.5 [29.4; 1.00] | -27.0 [-19.9; 0.00] | 11.4 [4.7; 0.50] | 3.1 [11.1; 0.50] | -10.9 [33.3; 1.00] | 0.3 [5.8; 1.00] | 8.8 [23.0; 1.00] | 6.9 [11.4; 1.00] | -29.7 [-14.6; 0.00] | 10.0 [-10.5; 0.50] |
| structure | 7.3 [31.4; 1.00] | -28.1 [-26.4; 0.00] | -11.1 [-3.9; 0.00] | 1.5 [5.2; 1.00] | -20.3 [-38.5; 0.00] | -35.2 [-47.1; 0.00] | -17.7 [-24.0; 0.00] | -42.1 [-39.4; 0.00] | -1.0 [-16.7; 0.00] | -4.1 [7.6; 1.00] | 5.3 [-1.7; 0.50] | 1.8 [24.7; 1.00] | -1.1 [22.9; 1.00] |
| structure (native) | -2.2 [6.1; 1.00] | 26.9 [56.4; 1.00] | n/a (no signals by construction) | 3.6 [10.2; 1.00] | 4.2 [11.3; 1.00] | -14.9 [0.0; 0.50] | 2.4 [-1.1; 0.50] | 4.5 [11.2; 1.00] | n/a (no signals by construction) | -20.4 [-11.7; 0.00] | -6.6 [1.0; 0.50] | -19.8 [-16.2; 0.00] | -8.1 [-19.6; 0.00] |
| tape | 7.4 [13.2; 1.00] | -10.8 [-21.6; 0.00] | -0.2 [-1.8; 0.50] | -30.0 [-7.7; 0.00] | -3.2 [6.4; 0.50] | -1.1 [16.1; 1.00] | -25.9 [-26.5; 0.00] | -0.5 [0.6; 0.50] | -0.8 [9.5; 1.00] | -6.6 [4.0; 0.50] | -21.5 [-0.3; 0.50] | -39.4 [-34.7; 0.00] | -28.9 [-19.5; 0.00] |
| tape (native) | -17.3 [-26.0; 0.00] | -32.7 [-32.3; 0.00] | -13.2 [no null yet] | 15.4 [16.2; 1.00] | -35.0 [-28.6; 0.00] | -31.0 [-11.1; 0.50] | -21.7 [-18.7; 0.00] | -25.0 [-8.2; 0.50] | -7.7 [-22.3; 0.00] | 6.8 [14.0; 1.00] | -8.9 [-2.7; 0.50] | -30.3 [-16.5; 0.00] | -29.6 [-41.0; 0.00] |
| trend | -28.7 [-36.3; 0.00] | -12.1 [7.1; 0.50] | -6.4 [3.4; 0.50] | -7.8 [-12.5; 0.00] | -22.9 [-12.0; 0.00] | -10.0 [0.9; 0.50] | -17.9 [-28.5; 0.00] | -1.2 [3.1; 1.00] | 2.7 [8.7; 0.50] | -24.8 [-5.2; 0.50] | -14.2 [4.0; 1.00] | -26.0 [-0.6; 0.50] | 1.7 [20.2; 1.00] |
| trend (native) | -6.4 [0.9; 0.50] | 11.8 [45.9; 1.00] | -12.8 [-17.6; 0.00] | 12.4 [12.6; 1.00] | -3.4 [5.8; 1.00] | -5.5 [1.0; 0.50] | -24.9 [5.8; 1.00] | -28.2 [-16.5; 0.00] | 1.9 [21.2; 1.00] | -18.9 [-7.5; 0.50] | -18.3 [-12.2; 0.00] | -21.1 [-22.8; 0.50] | -6.3 [-19.5; 0.00] |
| xmarket | 0.3 [-2.1; 0.50] | 11.2 [5.3; 1.00] | 3.5 [6.0; 1.00] | 4.4 [34.8; 1.00] | 6.6 [23.8; 1.00] | -25.8 [-35.1; 0.00] | -51.1 [-57.2; 0.00] | 12.4 [13.1; 1.00] | -10.6 [-23.1; 0.00] | -24.1 [-5.4; 0.00] | -1.4 [0.4; 0.50] | -18.2 [-14.7; 0.50] | 1.7 [-4.8; 0.50] |
### PASS 1: 10 best family cells in London (trigger family x bar family; neighbour-agreed rolling pick, out of sample, pts/week per lot)
| family cell | OOS pts/wk | R/trade | ulcer | persistence | L6M | L3M | by year (pts/wk) | null mean | excess | pctile | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| structure (native)|ACTIVITY(book) | 26.9 | 0.033 | 251.8 | 0.58 | 96.5 | -43.2 | {"2023": 31.1, "2024": -0.5, "2025": 17.6, "2026": 68.9} | -29.5 | 56.4 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| levels|PRICE | 23.5 | 0.027 | 234.6 | 0.54 | 3.6 | 18.3 | {"2023": -26.6, "2024": 25.7, "2025": 31.0, "2026": 28.0} | -5.7 | 29.2 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| momentum|UNKNOWN | 19.9 | 0.033 | 263.5 | 0.56 | -1.5 | -46.0 | {"2023": 68.2, "2024": 4.2, "2025": 40.7, "2026": -1.4} | 4.9 | 15.1 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| book|PRICE | 19.6 | 0.022 | 271.9 | 0.51 | 41.1 | 40.2 | {"2023": -22.3, "2024": -0.9, "2025": 33.5, "2026": 40.8} | -18.0 | 37.6 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| book|SESSION-RELATIVE | 18.4 | 0.010 | 260.6 | 0.56 | 60.6 | 6.8 | {"2023": -19.2, "2024": 5.3, "2025": -1.7, "2026": 69.8} | -22.5 | 41.0 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| pullback (native)|COMPOSITE | 16.5 | 0.028 | 324.2 | 0.54 | 32.9 | 18.7 | {"2023": -1.2, "2024": -4.4, "2025": 43.6, "2026": 14.8} | -12.9 | 29.4 | 1.00 | {"2023": "ok", "2024": "AMBER", "2025": "ok", "2026": "ok"} |
| manual (native)|INFORMATION(book) | 16.4 | 0.013 | 251.3 | 0.49 | 65.5 | 45.8 | {"2023": -1.8, "2024": -2.4, "2025": 9.7, "2026": 52.2} | -10.9 | 27.3 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| bands (native)|ANCHORED | 16.0 | 0.255 | 8.0 | 0.40 | 18.5 | 4.9 | {"2025": 0.0, "2026": 17.1} | -5.9 | 21.9 | 1.00 | {"2025": "ok", "2026": "ok"} |
| tape (native)|COMPOSITE | 15.4 | 0.012 | 367.5 | 0.51 | 34.2 | -3.6 | {"2023": 5.1, "2024": -4.0, "2025": 2.1, "2026": 57.2} | -0.9 | 16.2 | 1.00 | {"2023": "ok", "2024": "AMBER", "2025": "ok", "2026": "ok"} |
| levels (native)|TIME | 14.3 | 0.017 | 264.1 | 0.60 | 19.8 | 47.4 | {"2023": -41.6, "2024": 24.4, "2025": 26.2, "2026": 6.0} | 6.7 | 7.6 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
Live books in London on their live bars (same screen, plain 60/60): K7 tm180 L6M -52.7 pts/wk, rank 5% (top 94.8%); M7 tm60 L6M -39.6 pts/wk, rank 9% (top 90.6%); U7 tm600 L6M -10.7 pts/wk, rank 33% (top 67.2%); P7 tm60 L6M 65.6 pts/wk, rank 99% (top 1.3%); H7 tm60 L6M 2.9 pts/wk, rank 62% (top 38.1%); A7 tm60 L6M 14.3 pts/wk, rank 79% (top 21.1%). Rank = share of ALL London cells with a lower trailing-26w result.

### PASS 2 (full grid, 7 brackets, selected pairs, own nulls): 10 best family cells in London (trigger family x bar family; neighbour-agreed rolling pick, out of sample, pts/week per lot)
| family cell | OOS pts/wk | R/trade | ulcer | persistence | L6M | L3M | by year (pts/wk) | null mean | excess | pctile | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| levels|PRICE | 20.4 | 0.020 | 385.4 | 0.56 | 52.8 | 96.1 | {"2023": -49.6, "2024": 31.2, "2025": 2.1, "2026": 51.6} | -5.6 | 26.0 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| barnative|PRICE | 16.2 | 0.010 | 532.4 | 0.54 | 57.6 | 114.1 | {"2023": -16.3, "2024": 43.7, "2025": -35.7, "2026": 55.2} | -24.1 | 40.3 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "RED", "2026": "ok"} |
| levels (native)|INFORMATION | 13.4 | 0.018 | 313.0 | 0.54 | 62.6 | 35.7 | {"2023": 14.9, "2024": 1.9, "2025": -20.5, "2026": 66.5} | -13.2 | 26.6 | 0.50 | {"2023": "ok", "2024": "ok", "2025": "RED", "2026": "ok"} |
| structure (native)|PRICE | 13.3 | 0.017 | 354.6 | 0.53 | 52.3 | 190.9 | {"2023": 17.8, "2024": 7.0, "2025": -17.2, "2026": 55.4} | -20.3 | 33.6 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "RED", "2026": "ok"} |
| levels (native)|COMPOSITE | 12.6 | 0.013 | 328.0 | 0.54 | 101.6 | 70.6 | {"2023": -44.6, "2024": 13.0, "2025": -4.7, "2026": 50.7} | -18.4 | 31.0 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "RED", "2026": "ok"} |
| momentum|PRICE | 11.0 | 0.013 | 327.3 | 0.58 | -12.9 | -84.0 | {"2023": -21.8, "2024": 28.7, "2025": 16.5, "2026": -6.1} | 19.2 | -8.3 | 0.50 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "RED"} |
| tape|COMPOSITE | 6.4 | 0.006 | 685.1 | 0.53 | 102.4 | 13.8 | {"2023": -26.1, "2024": -34.2, "2025": 11.3, "2026": 58.8} | 8.4 | -2.0 | 0.50 | {"2023": "RED", "2024": "RED", "2025": "ok", "2026": "ok"} |
| pullback (native)|INFORMATION | 4.7 | 0.010 | 328.8 | 0.54 | 7.9 | 45.8 | {"2023": -34.5, "2024": 23.8, "2025": -2.3, "2026": 3.0} | 1.5 | 3.3 | 0.50 | {"2023": "RED", "2024": "ok", "2025": "RED", "2026": "ok"} |
| live|TIME | 4.4 | -0.007 | 388.6 | 0.51 | 49.4 | 19.6 | {"2023": -44.0, "2024": -5.4, "2025": 8.4, "2026": 26.7} | -15.5 | 19.9 | 1.00 | {"2023": "RED", "2024": "RED", "2025": "ok", "2026": "ok"} |
| confluence|TIME | 3.8 | -0.007 | 284.1 | 0.56 | -2.1 | -52.6 | {"2023": -34.3, "2024": 12.4, "2025": 21.8, "2026": -15.7} | -11.7 | 15.4 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "RED"} |

### Top 20 cells (pick window = trailing 26 weeks to the newest data day; agreed by neighbours; naked)
| # | bar row | trigger.variant | params | bracket | side | L6M pts | L3M pts | trades | nb agree | cell null draws / mean / max L6M pts / pctile | pts by year |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | urenko_10 | momentum.momentum_stoch.zone_break_native | {"len": 14, "lvl": 70} | asym15u/30u | both | 6512 | 2679 | 332 | 1.00 | 5 / -610 / 1359 / 1.00 | {"2023": 46.0, "2024": 711.0, "2025": 731.0, "2026": 5289.0} |
| 2 | vnorm_400 | manual.manual_macd.histturn_native | {"f": 5, "s": 13, "g": 4} | sym8u | both | 6399 | 2685 | 273 | 1.00 | 5 / 1480 / 2815 / 1.00 | {"2023": 106.0, "2024": 410.0, "2025": -2975.0, "2026": 6199.0} |
| 3 | vnorm_400 | manual.manual_macd.histturn_native | {"f": 5, "s": 13, "g": 4} | sym30u | both | 6399 | 2685 | 273 | 1.00 | 5 / 1480 / 2815 / 1.00 | {"2023": 94.0, "2024": 833.0, "2025": -2983.0, "2026": 6202.0} |
| 4 | vnorm_400 | manual.manual_macd.histturn_native | {"f": 5, "s": 13, "g": 4} | asym15u/30u | both | 6399 | 2685 | 273 | 1.00 | 5 / 1480 / 2815 / 1.00 | {"2023": 94.0, "2024": 833.0, "2025": -2983.0, "2026": 6202.0} |
| 5 | vnorm_400 | manual.manual_macd.histturn_native | {"f": 5, "s": 13, "g": 4} | asym10u/20u | both | 6399 | 2685 | 273 | 1.00 | 5 / 1480 / 2815 / 1.00 | {"2023": 94.0, "2024": 872.0, "2025": -2975.0, "2026": 6202.0} |
| 6 | vnorm_400 | manual.manual_macd.histturn_native | {"f": 5, "s": 13, "g": 4} | asym20u/10u | both | 6399 | 2685 | 273 | 1.00 | 5 / 1480 / 2815 / 1.00 | {"2023": 12.0, "2024": 600.0, "2025": -2983.0, "2026": 6202.0} |
| 7 | vnorm_400 | manual.manual_macd.histturn_native | {"f": 5, "s": 13, "g": 4} | sym15u | both | 6399 | 2685 | 273 | 1.00 | 5 / 1480 / 2815 / 1.00 | {"2023": 94.0, "2024": 833.0, "2025": -2983.0, "2026": 6202.0} |
| 8 | mrenko_20 | levels.levels_vwap.break_native | {"n": 2, "k": 0.5} | asym20u/10u | both | 6284 | 2991 | 226 | 1.00 | 5 / 801 / 1930 / 1.00 | {"2023": 120.0, "2024": -1085.0, "2025": -1977.0, "2026": 7689.0} |
| 9 | vsess_600 | trend.trend_ma_hma.cross | {"len": 21, "width": 2, "hyst": 0.0} | sym8u | both | 6120 | 2666 | 701 | 1.00 | 5 / -1086 / 562 / 1.00 | {"2023": -421.0, "2024": -1541.0, "2025": -1139.0, "2026": 6064.0} |
| 10 | dltor_B130 | levels.levels_vwap.reject_native | {"tol": 0.5, "conf": "body"} | asym20u/10u | both | 6084 | 2102 | 245 | 1.00 | 5 / -256 / 3416 / 1.00 | {"2023": 76.0, "2024": 61.0, "2025": 1363.0, "2026": 7110.0} |
| 11 | dltor_B130 | levels.levels_vwap.reject_native | {"tol": 0.5, "conf": "body"} | asym15u/30u | both | 6002 | 1997 | 238 | 1.00 | 5 / -514 / 2989 / 1.00 | {"2023": 228.0, "2024": 4.0, "2025": 1073.0, "2026": 6927.0} |
| 12 | dltor_B130 | levels.levels_vwap.reject_native | {"tol": 0.5, "conf": "body"} | sym30u | both | 5987 | 1982 | 237 | 1.00 | 5 / -358 / 3219 / 1.00 | {"2023": 378.0, "2024": 121.0, "2025": 1041.0, "2026": 6917.0} |
| 13 | dltor_B130 | levels.levels_vwap.reject_native | {"tol": 0.5, "conf": "body"} | sym15u | both | 5984 | 1978 | 238 | 1.00 | 5 / -458 / 2964 / 1.00 | {"2023": 222.0, "2024": -104.0, "2025": 1188.0, "2026": 6903.0} |
| 14 | dib_6000 | levels.levels_fvg15.reject_native | {"tol": 1.0, "conf": "body"} | asym10u/20u | both | 5901 | 2810 | 163 | 1.00 | 5 / -603 / -23 / 1.00 | {"2023": -179.0, "2024": -307.0, "2025": 309.0, "2026": 6270.0} |
| 15 | dib_6000 | levels.levels_fvg15.reject_native | {"tol": 1.0, "conf": "body"} | sym30u | both | 5901 | 2810 | 163 | 1.00 | 5 / -618 / -55 / 1.00 | {"2023": -66.0, "2024": -38.0, "2025": 327.0, "2026": 6224.0} |
| 16 | dib_6000 | levels.levels_fvg15.reject_native | {"tol": 1.0, "conf": "body"} | asym15u/30u | both | 5901 | 2810 | 163 | 1.00 | 5 / -618 / -55 / 1.00 | {"2023": -59.0, "2024": -200.0, "2025": 331.0, "2026": 6224.0} |
| 17 | dib_6000 | levels.levels_fvg15.reject_native | {"tol": 1.0, "conf": "body"} | sym15u | both | 5901 | 2810 | 163 | 1.00 | 5 / -618 / -55 / 1.00 | {"2023": -61.0, "2024": -106.0, "2025": 331.0, "2026": 6224.0} |
| 18 | trb_400 | levels.levels_vwap.reject_native | {"tol": 1.0, "conf": "body"} | sym15u | both | 5883 | 2756 | 237 | 1.00 | 5 / 1241 / 2630 / 1.00 | {"2023": 724.0, "2024": 960.0, "2025": -101.0, "2026": 4877.0} |
| 19 | dib_6000 | levels.levels_fvg15.reject_native | {"tol": 1.0, "conf": "body"} | asym20u/10u | both | 5879 | 2787 | 163 | 1.00 | 5 / -622 / -55 / 1.00 | {"2023": -366.0, "2024": 177.0, "2025": 450.0, "2026": 6170.0} |
| 20 | wrenko_14 | levels.levels_vwap.break_native | {"n": 3, "k": 0.25} | sym8u | both | 5853 | 2720 | 229 | 1.00 | 5 / -1824 / -468 / 1.00 | {"2023": 121.0, "2024": -1860.0, "2025": -2427.0, "2026": 7121.0} |

## NYAM
### Headline: best pick over the whole grid (OOS mean pts/week at 1 lot, 4.84 incl)
| pick | OOS pts/wk | R/trade | ulcer (wk pts) | persistence | L6M pts/wk | L3M pts/wk | null mean | null max | excess | pctile | shifted-label mean | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| free | -13.7 | -0.019 | 1511.2 | 0.48 | -97.1 | -12.4 | -28.5 | -16.7 | 14.8 | 1.00 | -14.0 | {"2023": "RED", "2024": "RED", "2025": "ok", "2026": "RED"} |
| agreed | -7.5 | -0.010 | 1193.5 | 0.48 | -101.8 | -22.8 | -38.7 | -17.6 | 31.2 | 1.00 | -12.0 | {"2023": "RED", "2024": "RED", "2025": "ok", "2026": "RED"} |
### Heat table (neighbour-agreed pick): trigger family x bar family; cell = OOS pts/wk [excess over null best-pick; percentile among null draws]; ulcer/persistence in the csv
| trigger family | ACTIVITY | ACTIVITY(book) | ANCHORED | COMPOSITE | FOOTPRINT | INFORMATION | INFORMATION(book) | PRICE | PROFILE | SESSION-RELATIVE | SMOOTHING | TIME | UNKNOWN |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| bands | 12.5 [8.3; 1.00] | 11.6 [18.4; 0.50] | -4.1 [16.5; 0.50] | 15.3 [2.0; 0.50] | -72.8 [-47.6; 0.00] | -0.8 [51.5; 1.00] | 44.1 [51.0; 1.00] | 16.0 [36.2; 1.00] | -12.7 [-18.7; 0.00] | 20.8 [12.0; 0.50] | 27.4 [11.9; 0.50] | 54.0 [45.1; 1.00] | 29.1 [26.5; 1.00] |
| bands (native) | 6.9 [18.9; 1.00] | 12.2 [32.3; 1.00] | 10.7 [9.3; 1.00] | -32.8 [-25.5; 0.00] | -12.5 [-2.0; 0.50] | 25.9 [30.5; 1.00] | -14.1 [-8.9; 0.50] | 44.2 [75.6; 1.00] | -11.3 [-21.4; 0.00] | -8.1 [3.1; 0.50] | 16.3 [8.5; 0.50] | 48.4 [84.0; 1.00] | 5.9 [15.4; 0.50] |
| barnative | -40.6 [-34.9; 0.00] | -16.5 [17.1; 1.00] | -22.8 [-23.4; 0.00] | 11.4 [48.9; 1.00] | 13.8 [43.7; 1.00] | -6.2 [10.4; 0.50] | -13.6 [-0.4; 0.50] | 41.3 [80.0; 1.00] | -3.5 [5.9; 0.50] | 52.9 [77.4; 1.00] | -8.0 [-23.8; 0.50] | 17.2 [-7.4; 0.50] | -6.2 [13.2; 1.00] |
| book | 23.0 [32.9; 1.00] | 7.1 [25.1; 1.00] | n/a (no signals by construction) | 31.5 [50.5; 1.00] | n/a (no signals by construction) | 64.3 [65.3; 1.00] | 3.6 [12.7; 0.50] | 2.9 [32.9; 1.00] | n/a (no signals by construction) | 48.2 [57.7; 1.00] | 29.2 [50.5; 1.00] | 34.5 [39.1; 1.00] | 22.6 [58.7; 1.00] |
| book (native) | 0.7 [26.1; 1.00] | 39.4 [57.1; 1.00] | n/a (no signals by construction) | 37.0 [34.7; 1.00] | n/a (no signals by construction) | -24.8 [14.9; 1.00] | 26.8 [41.3; 1.00] | 29.7 [59.6; 1.00] | n/a (no signals by construction) | 26.5 [4.1; 0.50] | 25.0 [25.8; 1.00] | -26.3 [19.1; 1.00] | 49.1 [68.5; 1.00] |
| confluence | 12.2 [5.5; 1.00] | 28.9 [42.8; 1.00] | 2.7 [-3.1; 0.00] | 0.2 [2.5; 0.50] | 12.7 [36.7; 1.00] | -10.8 [12.7; 0.50] | 16.2 [29.5; 1.00] | 64.9 [69.7; 1.00] | -9.8 [-0.7; 0.50] | -16.5 [-13.0; 0.50] | -8.8 [17.0; 1.00] | 1.9 [6.2; 0.50] | 0.6 [26.0; 1.00] |
| levels | 10.4 [63.4; 1.00] | 0.5 [-13.6; 0.00] | 18.3 [-0.8; 0.50] | 21.9 [42.7; 1.00] | -23.5 [7.5; 0.50] | -34.0 [-9.0; 0.00] | 8.4 [24.7; 1.00] | -22.4 [17.7; 1.00] | -15.6 [-10.4; 0.00] | 46.0 [47.5; 1.00] | 32.8 [74.2; 1.00] | -24.8 [20.9; 1.00] | 27.2 [54.9; 1.00] |
| levels (native) | 23.7 [36.7; 1.00] | 8.7 [5.4; 0.50] | -10.7 [-26.9; 0.00] | 10.7 [8.5; 0.50] | -46.8 [-48.2; 0.00] | -12.6 [6.0; 0.50] | -10.5 [35.1; 1.00] | 24.6 [0.1; 0.50] | -35.6 [-49.1; 0.00] | 28.4 [53.7; 1.00] | 25.0 [43.3; 1.00] | 27.9 [37.5; 1.00] | 27.0 [74.1; 1.00] |
| live | 6.5 [27.3; 1.00] | 11.5 [23.5; 1.00] | -8.3 [-8.8; 0.00] | 4.8 [14.3; 1.00] | 9.8 [1.0; 0.50] | 4.9 [23.9; 0.50] | 39.0 [70.8; 1.00] | -6.0 [-26.9; 0.00] | n/a (no signals by construction) | 37.2 [51.9; 1.00] | 12.8 [31.6; 1.00] | -10.9 [-16.1; 0.00] | 3.3 [42.1; 1.00] |
| manual | 29.4 [55.3; 1.00] | 13.1 [31.1; 1.00] | -13.3 [5.7; 0.50] | 13.2 [14.3; 0.50] | 15.5 [21.4; 1.00] | 29.0 [40.2; 0.50] | 3.0 [-37.5; 0.00] | 0.8 [-19.8; 0.00] | -10.2 [-4.4; 0.00] | -23.0 [5.4; 0.50] | 21.6 [35.6; 1.00] | 37.8 [41.5; 1.00] | 33.4 [9.5; 0.50] |
| manual (native) | -66.3 [-45.9; 0.00] | -27.0 [-1.7; 0.50] | 5.6 [16.0; 1.00] | -12.1 [31.1; 1.00] | -48.2 [no null yet] | -40.6 [-47.0; 0.00] | -31.4 [-17.9; 0.00] | -14.5 [-25.8; 0.00] | n/a (no signals by construction) | -14.8 [26.3; 1.00] | -26.9 [-26.4; 0.00] | -22.0 [-3.7; 0.50] | -29.0 [-16.3; 0.00] |
| momentum | 22.7 [-9.6; 0.50] | 43.3 [51.5; 1.00] | 4.1 [17.3; 1.00] | 24.7 [10.5; 1.00] | -19.0 [-19.7; 0.00] | -13.2 [-7.4; 0.50] | 21.3 [21.9; 1.00] | 7.2 [13.2; 0.50] | -2.4 [2.4; 0.50] | 0.5 [8.4; 0.50] | -3.3 [24.0; 0.50] | 21.9 [21.7; 1.00] | 24.2 [31.7; 1.00] |
| momentum (native) | 26.2 [30.8; 1.00] | 16.7 [31.3; 1.00] | 9.7 [24.5; 1.00] | -2.9 [-13.8; 0.50] | -10.1 [-8.8; 0.50] | -12.8 [-1.1; 0.50] | 4.4 [10.5; 1.00] | 54.6 [99.4; 1.00] | -16.3 [-19.8; 0.00] | 5.0 [40.2; 1.00] | -8.2 [-5.3; 0.50] | 28.2 [43.2; 1.00] | -2.8 [1.1; 0.50] |
| pullback | 31.8 [42.9; 1.00] | -0.7 [16.1; 0.50] | 12.8 [23.4; 1.00] | -8.7 [7.5; 0.50] | -13.8 [-21.9; 0.00] | 18.5 [15.2; 1.00] | 34.4 [31.2; 1.00] | -32.2 [13.1; 1.00] | 2.1 [5.3; 1.00] | -9.6 [22.0; 1.00] | 40.1 [43.0; 1.00] | 5.6 [18.6; 1.00] | -24.7 [-24.5; 0.00] |
| pullback (native) | 16.0 [55.7; 1.00] | 14.4 [36.0; 1.00] | -22.3 [-17.6; 0.50] | 5.7 [10.1; 1.00] | 4.6 [31.1; 1.00] | 5.0 [-5.6; 0.50] | 1.8 [15.0; 0.50] | -4.4 [3.3; 0.50] | -5.8 [6.3; 0.50] | 7.7 [11.6; 1.00] | 9.4 [28.6; 1.00] | 18.6 [42.6; 1.00] | -5.8 [17.6; 0.50] |
| structure | 15.1 [-2.2; 0.50] | 3.0 [20.1; 1.00] | 7.5 [23.2; 1.00] | -2.6 [40.1; 1.00] | 41.8 [63.5; 1.00] | 42.4 [84.3; 1.00] | 58.6 [57.7; 1.00] | 47.1 [57.6; 1.00] | -21.0 [-11.4; 0.00] | -20.8 [-19.7; 0.00] | 10.0 [32.1; 1.00] | -2.2 [19.4; 0.50] | 8.9 [8.6; 0.50] |
| structure (native) | 36.1 [50.1; 1.00] | 2.5 [-1.7; 0.50] | 5.0 [24.6; 1.00] | -1.3 [21.7; 1.00] | -0.0 [28.2; 1.00] | 15.2 [6.9; 0.50] | -8.2 [-11.7; 0.50] | -2.0 [-7.4; 0.50] | n/a (no signals by construction) | -7.4 [-1.6; 0.50] | 25.6 [23.3; 1.00] | 25.4 [29.8; 1.00] | 9.1 [0.3; 0.50] |
| tape | -6.6 [-35.6; 0.00] | -11.7 [2.0; 1.00] | -8.9 [-0.5; 0.50] | 3.7 [43.9; 1.00] | 11.3 [25.2; 1.00] | -16.4 [-14.4; 0.00] | -9.0 [29.3; 0.50] | 2.2 [-3.7; 0.50] | -5.4 [-9.7; 0.00] | -26.4 [6.3; 1.00] | -0.3 [6.1; 0.50] | -20.4 [-2.6; 0.50] | -13.7 [36.7; 1.00] |
| tape (native) | 4.5 [28.7; 1.00] | 32.7 [31.8; 1.00] | -10.5 [no null yet] | -0.0 [24.1; 0.50] | -11.9 [5.3; 0.50] | -20.4 [8.0; 1.00] | -9.7 [24.5; 1.00] | 35.4 [53.1; 1.00] | -6.1 [-5.6; 0.50] | -4.4 [-22.6; 0.00] | -19.4 [-46.3; 0.00] | -28.4 [-38.2; 0.00] | -34.3 [-66.1; 0.00] |
| trend | -26.7 [-17.0; 0.00] | 12.3 [13.2; 1.00] | -20.3 [-9.3; 0.00] | -8.0 [19.2; 1.00] | -34.2 [-23.8; 0.50] | 14.6 [16.3; 1.00] | -17.4 [-10.9; 0.50] | -0.8 [3.8; 0.50] | -10.4 [-12.2; 0.00] | -11.1 [9.6; 0.50] | 17.9 [12.9; 0.50] | -24.2 [-7.1; 0.00] | 37.7 [29.7; 1.00] |
| trend (native) | -45.1 [-48.0; 0.00] | 2.4 [38.9; 1.00] | -23.6 [-0.5; 0.50] | -36.5 [-41.5; 0.00] | -9.3 [14.6; 0.50] | -12.7 [-5.4; 0.50] | -7.4 [-20.0; 0.00] | 8.3 [2.0; 0.50] | -29.6 [-30.9; 0.00] | -49.6 [-22.9; 0.00] | 17.5 [33.5; 1.00] | -12.0 [-2.8; 0.50] | 21.0 [55.8; 1.00] |
| xmarket | -11.7 [9.2; 0.50] | -37.7 [-33.6; 0.00] | 10.1 [21.8; 1.00] | -41.1 [-12.4; 0.00] | 8.5 [33.9; 1.00] | -35.4 [-31.8; 0.00] | -12.9 [8.9; 1.00] | -23.4 [-1.6; 0.50] | -4.9 [2.4; 1.00] | -12.3 [-4.8; 0.50] | 7.1 [24.1; 0.50] | 13.8 [36.4; 1.00] | 14.0 [44.3; 1.00] |
### PASS 1: 10 best family cells in NYAM (trigger family x bar family; neighbour-agreed rolling pick, out of sample, pts/week per lot)
| family cell | OOS pts/wk | R/trade | ulcer | persistence | L6M | L3M | by year (pts/wk) | null mean | excess | pctile | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| confluence|PRICE | 64.9 | 0.066 | 302.9 | 0.62 | 93.6 | -55.2 | {"2023": 82.5, "2024": 67.3, "2025": 59.4, "2026": 62.8} | -4.9 | 69.7 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| book|INFORMATION | 64.3 | 0.046 | 417.2 | 0.60 | 183.8 | 247.7 | {"2023": 37.0, "2024": 2.5, "2025": 124.6, "2026": 74.6} | -1.1 | 65.3 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| structure|INFORMATION(book) | 58.6 | 0.041 | 377.7 | 0.57 | 71.1 | 146.1 | {"2023": 112.6, "2024": 17.6, "2025": 67.4, "2026": 79.5} | 0.9 | 57.7 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| momentum (native)|PRICE | 54.6 | 0.031 | 299.6 | 0.53 | 54.1 | 131.5 | {"2023": 55.2, "2024": 16.2, "2025": 115.5, "2026": 27.8} | -44.8 | 99.4 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| bands|TIME | 54.0 | 0.030 | 466.9 | 0.59 | 94.7 | 36.4 | {"2023": 10.3, "2024": 24.4, "2025": 67.7, "2026": 86.9} | 8.9 | 45.1 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| barnative|SESSION-RELATIVE | 52.9 | 0.044 | 306.9 | 0.63 | 64.7 | -116.2 | {"2023": 21.3, "2024": 22.3, "2025": 67.2, "2026": 82.1} | -24.6 | 77.4 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| book (native)|UNKNOWN | 49.1 | 0.028 | 857.9 | 0.59 | -28.6 | -124.2 | {"2023": -129.0, "2024": 22.3, "2025": 126.4, "2026": 46.0} | -19.5 | 68.5 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| bands (native)|TIME | 48.4 | 0.031 | 516.9 | 0.54 | -23.9 | 44.8 | {"2023": 15.7, "2024": -2.5, "2025": 140.8, "2026": 9.9} | -35.6 | 84.0 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| book|SESSION-RELATIVE | 48.2 | 0.019 | 651.5 | 0.58 | 25.2 | -19.2 | {"2023": -10.5, "2024": 1.4, "2025": 176.6, "2026": -29.6} | -9.6 | 57.7 | 1.00 | {"2023": "AMBER", "2024": "ok", "2025": "ok", "2026": "RED"} |
| structure|PRICE | 47.1 | 0.026 | 679.1 | 0.57 | 19.2 | -129.8 | {"2023": 13.8, "2024": -18.0, "2025": 109.6, "2026": 60.7} | -10.5 | 57.6 | 1.00 | {"2023": "ok", "2024": "RED", "2025": "ok", "2026": "ok"} |
Live books in NYAM on their live bars (same screen, plain 60/60): K7 tm180 L6M -75.5 pts/wk, rank 7% (top 93.4%); M7 tm60 L6M -8.9 pts/wk, rank 45% (top 54.9%); U7 tm600 L6M -11.4 pts/wk, rank 42% (top 57.8%); P7 tm60 L6M -60.7 pts/wk, rank 11% (top 89.5%); H7 tm60 L6M 28.8 pts/wk, rank 85% (top 14.6%); A7 tm60 L6M -17.2 pts/wk, rank 36% (top 63.6%); O7 tm60 L6M 15.1 pts/wk, rank 76% (top 23.6%). Rank = share of ALL NYAM cells with a lower trailing-26w result.

### PASS 2 (full grid, 7 brackets, selected pairs, own nulls): 10 best family cells in NYAM (trigger family x bar family; neighbour-agreed rolling pick, out of sample, pts/week per lot)
| family cell | OOS pts/wk | R/trade | ulcer | persistence | L6M | L3M | by year (pts/wk) | null mean | excess | pctile | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| book|ACTIVITY | 72.6 | 0.059 | 242.8 | 0.60 | 42.4 | -77.0 | {"2023": 33.1, "2024": 61.0, "2025": 94.5, "2026": 72.9} | 19.5 | 53.1 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| structure|PRICE | 57.4 | 0.034 | 581.1 | 0.58 | 25.9 | -15.7 | {"2023": 56.8, "2024": -2.3, "2025": 111.4, "2026": 64.6} | -2.2 | 59.6 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| bands|TIME | 56.1 | 0.032 | 466.2 | 0.59 | 94.7 | 36.4 | {"2023": 10.3, "2024": 30.8, "2025": 67.7, "2026": 86.9} | 1.4 | 54.7 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| momentum (native)|PRICE | 53.1 | 0.030 | 534.1 | 0.56 | -25.6 | 86.2 | {"2023": 26.1, "2024": 7.2, "2025": 145.2, "2026": 7.1} | -46.8 | 99.9 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| bands (native)|TIME | 48.4 | 0.031 | 516.9 | 0.54 | -23.9 | 44.8 | {"2023": 15.7, "2024": -2.5, "2025": 140.8, "2026": 9.9} | -28.5 | 77.0 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| momentum|PRICE | 42.3 | 0.030 | 856.4 | 0.57 | 24.1 | 175.4 | {"2023": 77.7, "2024": -28.3, "2025": 115.0, "2026": 28.4} | -26.3 | 68.6 | 1.00 | {"2023": "ok", "2024": "RED", "2025": "ok", "2026": "ok"} |
| structure|INFORMATION | 42.2 | 0.032 | 764.3 | 0.65 | -7.0 | 130.1 | {"2023": 60.9, "2024": 26.1, "2025": 97.7, "2026": -10.5} | -33.8 | 76.0 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "AMBER"} |
| structure (native)|ACTIVITY | 38.3 | 0.028 | 817.5 | 0.59 | -16.8 | 60.5 | {"2023": 12.5, "2024": 39.1, "2025": 94.6, "2026": -21.1} | -36.0 | 74.3 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "RED"} |
| manual|TIME | 37.9 | 0.027 | 627.7 | 0.63 | 27.7 | 281.0 | {"2023": -23.4, "2024": 17.6, "2025": 69.5, "2026": 43.9} | 6.4 | 31.4 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| levels (native)|TIME | 37.2 | 0.044 | 302.9 | 0.57 | 27.9 | -23.2 | {"2023": 36.3, "2024": 4.2, "2025": 62.5, "2026": 46.6} | -5.2 | 42.5 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |

### Top 20 cells (pick window = trailing 26 weeks to the newest data day; agreed by neighbours; naked)
| # | bar row | trigger.variant | params | bracket | side | L6M pts | L3M pts | trades | nb agree | cell null draws / mean / max L6M pts / pctile | pts by year |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | pnf_5 | book.book_cancel.ratio_follow | {"L": 100, "z": 2.0} | asym20u/10u | both | 9583 | 3157 | 460 | 0.75 | 5 / 2121 / 4337 / 1.00 | {"2023": -15.0, "2024": -2940.0, "2025": 2189.0, "2026": 11746.0} |
| 2 | frenko_28 | tape.tape_delta.cvd_fade | {"N": 10, "L": 100, "z": 1.0} | asym10u/20u | both | 9365 | 2858 | 566 | 0.67 | 0 /  /  /  | {"2023": -3459.0, "2024": 2614.0, "2025": -2110.0, "2026": 8465.0} |
| 3 | sessrng_B500 | tape.tape_run.runv_fade | {"thr": 15} | plain60/60 | both | 8892 | 1908 | 1498 | 1.00 | 2 / -1785 / 84 / 1.00 | {"2023": -256.0, "2024": -3791.0, "2025": -5506.0, "2026": 5948.0} |
| 4 | vib_25000 | tape.tape_delta.fade | {"L": 50, "z": 1.0} | plain60/60 | both | 8835 | 4421 | 979 | 0.75 | 5 / -848 / 1000 / 1.00 | {"2023": -1810.0, "2024": -908.0, "2025": -5425.0, "2026": 9879.0} |
| 5 | pnf_5 | book.book_cancel.ratio_follow | {"L": 200, "z": 2.0} | asym20u/10u | both | 8787 | 2421 | 460 | 0.67 | 5 / -524 / 716 / 1.00 | {"2023": -243.0, "2024": -2348.0, "2025": 5773.0, "2026": 9826.0} |
| 6 | pnf_5 | book.book_cancel.ratio_follow | {"L": 50, "z": 1.0} | sym15u | both | 8704 | 3814 | 509 | 1.00 | 5 / 445 / 2979 / 1.00 | {"2023": -91.0, "2024": -1608.0, "2025": 3335.0, "2026": 10363.0} |
| 7 | dib_700 | structure.structure_level.round_break | {"grid": 50, "buf": 0.25} | asym15u/30u | both | 8661 | 3987 | 680 | 0.80 | 5 / -1300 / 178 / 1.00 | {"2023": -1266.0, "2024": -205.0, "2025": 2174.0, "2026": 9610.0} |
| 8 | urenko_10 | levels.levels_round.reject | {"tol": 1.0, "conf": "close"} | sym15u | both | 8603 | 1159 | 656 | 0.67 | 5 / -821 / 963 / 1.00 | {"2023": -677.0, "2024": -3216.0, "2025": -3967.0, "2026": 9974.0} |
| 9 | swing_atr_0.1 | levels.levels_fibr_dev.reject | {"tol": 1.0, "conf": "body"} | asym20u/10u | both | 8522 | 2122 | 547 | 1.00 | 5 / -511 / 1325 / 1.00 | {"2023": -43.0, "2024": 275.0, "2025": 2378.0, "2026": 10833.0} |
| 10 | lbrk_4_10 | barnative.barnative_speed.burst_fade | {"len": 100, "r": 0.6} | plain60/60 | both | 8520 | 3011 | 1635 | 1.00 | 5 / 561 / 4165 / 1.00 | {"2023": 911.0, "2024": 1308.0, "2025": -5892.0, "2026": 11502.0} |
| 11 | volor_B500 | tape.tape_run.runv_fade | {"thr": 15} | plain60/60 | both | 8517 | 2708 | 1511 | 1.00 | 5 / -1733 / 104 / 1.00 | {"2023": -228.0, "2024": -2941.0, "2025": -4636.0, "2026": 6130.0} |
| 12 | swing_atr_0.1 | levels.levels_fibr_dev.reject_native | {"tol": 0.5, "conf": "body"} | asym20u/10u | both | 8491 | 2173 | 549 | 0.75 | 3 / -2307 / -1963 / 1.00 | {"2023": 737.0, "2024": -1630.0, "2025": 3712.0, "2026": 9549.0} |
| 13 | rngor_B500 | book.book_sweep.cnt_fade | {"thr": 2} | plain60/60 | both | 8485 | 4234 | 1592 | 1.00 | 2 / -1614 / 1998 / 1.00 | {"2023": -685.0, "2024": -412.0, "2025": -1026.0, "2026": 8813.0} |
| 14 | urenko_14 | book.book_micro.follow | {"L": 50, "z": 2.0} | sym15u | both | 8473 | 1752 | 476 | 0.67 | 5 / 1914 / 4230 / 1.00 | {"2023": 1064.0, "2024": -1822.0, "2025": -1352.0, "2026": 8902.0} |
| 15 | pnf_5 | book.book_cancel.ratio_follow | {"L": 50, "z": 1.0} | asym15u/30u | both | 8456 | 3566 | 508 | 1.00 | 5 / 428 / 2954 / 1.00 | {"2023": 15.0, "2024": 239.0, "2025": 2832.0, "2026": 9992.0} |
| 16 | dib_700 | bands.bands_bollinger.break | {"n": 14, "k": 1.5} | asym20u/10u | both | 8440 | 3980 | 1152 | 0.60 | 5 / -950 / 759 / 1.00 | {"2023": -1554.0, "2024": 596.0, "2025": 771.0, "2026": 6996.0} |
| 17 | pnf_5 | book.book_cancel.ratio_follow | {"L": 50, "z": 1.0} | sym30u | both | 8430 | 3540 | 508 | 1.00 | 5 / 311 / 2691 / 1.00 | {"2023": 1715.0, "2024": -318.0, "2025": 3183.0, "2026": 10176.0} |
| 18 | time_s_20 | xmarket.xmarket_fast.follow_RTY | {"w": 5, "thr": 1.0} | sym15u | both | 8370 | 2950 | 570 | 0.75 | 5 / -1518 / 1839 / 1.00 | {"2023": 2445.0, "2024": -2021.0, "2025": 3099.0, "2026": 9901.0} |
| 19 | pnf_5 | book.book_cancel.ratio_follow | {"L": 200, "z": 2.0} | sym15u | both | 8334 | 2137 | 439 | 0.67 | 5 / -1000 / -40 / 1.00 | {"2023": -974.0, "2024": 373.0, "2025": 5390.0, "2026": 6562.0} |
| 20 | tick_3200 | xmarket.xmarket_es.revert | {"w": 1, "thr": 1.0} | asym15u/30u | both | 8330 | 2851 | 454 | 1.00 | 5 / -1219 / 1308 / 1.00 | {"2023": 1949.0, "2024": 71.0, "2025": 270.0, "2026": 9143.0} |

## NYPM
### Headline: best pick over the whole grid (OOS mean pts/week at 1 lot, 4.84 incl)
| pick | OOS pts/wk | R/trade | ulcer (wk pts) | persistence | L6M pts/wk | L3M pts/wk | null mean | null max | excess | pctile | shifted-label mean | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| free | -6.2 | -0.000 | 1093.6 | 0.48 | 41.7 | -24.2 | -10.6 | 4.7 | 4.4 | 0.50 | -17.5 | {"2023": "RED", "2024": "ok", "2025": "RED", "2026": "ok"} |
| agreed | -5.2 | 0.000 | 935.7 | 0.48 | 36.8 | -24.2 | -16.9 | -14.3 | 11.8 | 1.00 | -10.8 | {"2023": "RED", "2024": "ok", "2025": "RED", "2026": "ok"} |
### Heat table (neighbour-agreed pick): trigger family x bar family; cell = OOS pts/wk [excess over null best-pick; percentile among null draws]; ulcer/persistence in the csv
| trigger family | ACTIVITY | ACTIVITY(book) | ANCHORED | COMPOSITE | FOOTPRINT | INFORMATION | INFORMATION(book) | PRICE | PROFILE | SESSION-RELATIVE | SMOOTHING | TIME | UNKNOWN |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| bands | 19.6 [18.0; 1.00] | -18.3 [-13.5; 0.00] | -17.6 [-39.8; 0.00] | -1.2 [-13.1; 0.00] | 19.0 [30.1; 1.00] | 14.0 [31.0; 0.50] | -16.5 [5.2; 0.50] | -4.2 [27.9; 1.00] | -12.1 [-7.9; 0.00] | 2.8 [-21.2; 0.00] | 16.3 [28.4; 0.50] | -44.8 [-33.0; 0.50] | -26.9 [-38.5; 0.00] |
| bands (native) | 26.3 [30.6; 1.00] | -20.6 [-2.7; 0.50] | 5.6 [2.5; 1.00] | -16.7 [0.2; 0.50] | -39.7 [-43.5; 0.00] | -73.0 [-38.9; 0.00] | -31.0 [-5.9; 0.00] | 19.5 [44.0; 1.00] | -29.2 [-24.1; 0.00] | -52.3 [-42.9; 0.00] | -31.7 [-16.9; 0.00] | -23.6 [-36.2; 0.00] | -41.6 [-42.4; 0.00] |
| barnative | -0.9 [-5.2; 0.50] | 20.5 [47.2; 1.00] | -8.2 [4.2; 0.50] | -5.9 [8.1; 1.00] | -10.3 [-3.3; 0.50] | 1.0 [41.2; 1.00] | -7.0 [-22.1; 0.00] | 14.5 [18.1; 1.00] | -10.9 [-2.1; 0.50] | 6.9 [4.5; 1.00] | -2.1 [18.7; 1.00] | -37.5 [-72.0; 0.00] | 10.5 [29.3; 1.00] |
| book | -15.9 [-23.9; 0.00] | -33.8 [-32.8; 0.00] | n/a (no signals by construction) | -16.7 [-23.3; 0.00] | n/a (no signals by construction) | -17.0 [-12.8; 0.00] | -31.9 [-16.9; 0.00] | 1.8 [3.7; 0.50] | n/a (no signals by construction) | -8.4 [31.4; 1.00] | 2.2 [39.2; 1.00] | -23.7 [-14.5; 0.00] | 11.2 [47.5; 1.00] |
| book (native) | -20.8 [-26.1; 0.00] | -12.1 [-1.7; 0.50] | n/a (no signals by construction) | 20.5 [31.0; 1.00] | n/a (no signals by construction) | -47.3 [-42.5; 0.00] | 1.2 [24.5; 1.00] | 12.1 [18.9; 1.00] | n/a (no signals by construction) | -13.6 [-18.5; 0.00] | 39.1 [41.2; 1.00] | -31.7 [-13.0; 0.00] | 43.8 [43.2; 1.00] |
| confluence | 9.8 [8.9; 0.50] | 4.6 [17.2; 1.00] | -6.9 [-11.9; 0.00] | -29.0 [10.1; 1.00] | -30.1 [-31.5; 0.00] | -5.7 [-4.1; 0.50] | -7.8 [-1.9; 0.00] | -23.5 [-9.6; 0.00] | 0.6 [-7.9; 0.50] | 3.7 [14.4; 1.00] | -40.7 [-27.1; 0.00] | -26.3 [-40.6; 0.00] | 6.9 [-4.0; 0.50] |
| levels | 17.1 [18.3; 0.50] | 14.7 [31.3; 1.00] | -0.7 [-3.0; 0.50] | 6.5 [4.1; 0.50] | 1.3 [-15.0; 0.00] | -25.7 [-15.5; 0.00] | 7.4 [7.9; 1.00] | -36.0 [-61.8; 0.00] | -8.3 [1.7; 0.50] | -2.7 [-1.4; 0.50] | -21.5 [-44.6; 0.00] | -18.8 [-27.7; 0.00] | -39.7 [-47.8; 0.00] |
| levels (native) | -6.4 [16.0; 1.00] | 20.1 [18.0; 1.00] | -1.8 [8.1; 1.00] | -30.7 [-47.3; 0.00] | 36.3 [44.0; 1.00] | -23.7 [-19.9; 0.00] | 32.2 [39.4; 1.00] | -18.8 [-5.4; 0.50] | 6.7 [6.4; 1.00] | -9.1 [-28.5; 0.00] | -21.9 [-2.8; 0.50] | -15.4 [-6.9; 0.50] | -24.9 [-22.9; 0.00] |
| live | -18.9 [0.9; 0.50] | 1.8 [-10.9; 0.50] | -29.2 [-27.8; 0.00] | -20.7 [-17.5; 0.00] | -26.5 [-27.4; 0.00] | -46.0 [-21.5; 0.00] | -51.8 [-43.2; 0.00] | -33.7 [-53.8; 0.00] | n/a (no signals by construction) | -31.1 [3.2; 0.50] | 24.9 [35.9; 1.00] | -31.3 [-53.1; 0.00] | -7.0 [-4.7; 0.50] |
| manual | 33.4 [9.5; 0.50] | -16.0 [9.1; 0.50] | -51.0 [-36.1; 0.00] | -12.4 [9.3; 0.50] | 5.1 [21.6; 1.00] | -16.1 [-4.7; 0.50] | -5.2 [-12.6; 0.50] | -3.6 [16.5; 1.00] | -4.7 [2.3; 1.00] | -14.8 [-8.7; 0.50] | -22.2 [16.9; 1.00] | 5.6 [6.3; 0.50] | -33.3 [-19.1; 0.50] |
| manual (native) | 27.6 [12.7; 0.50] | 9.7 [7.9; 0.50] | -25.2 [-13.7; 0.00] | 38.5 [46.6; 1.00] | -15.6 [no null yet] | 3.4 [16.1; 1.00] | -15.4 [-6.0; 0.00] | 28.6 [22.3; 1.00] | n/a (no signals by construction) | 6.6 [17.1; 0.50] | -10.4 [-7.8; 0.00] | -17.8 [-0.5; 0.50] | -33.5 [-35.5; 0.00] |
| momentum | 7.8 [12.9; 1.00] | -7.1 [8.9; 1.00] | -10.7 [3.5; 0.50] | -27.2 [-16.2; 0.00] | -35.3 [-21.8; 0.00] | 12.1 [10.3; 0.50] | -13.2 [8.6; 0.50] | -7.5 [12.3; 1.00] | -11.3 [-11.8; 0.00] | -10.9 [-18.1; 0.50] | -42.8 [-42.2; 0.00] | -8.8 [7.7; 0.50] | -35.2 [-24.2; 0.00] |
| momentum (native) | 9.6 [30.3; 1.00] | 4.2 [5.8; 0.50] | -0.6 [-10.8; 0.00] | -24.8 [-17.6; 0.00] | -11.1 [-4.2; 0.50] | -12.7 [-2.8; 0.50] | -11.2 [-19.9; 0.00] | -3.4 [16.8; 1.00] | -4.3 [-2.6; 0.50] | 8.1 [11.1; 1.00] | -17.7 [1.6; 0.50] | -7.5 [4.1; 0.50] | -30.7 [-43.7; 0.00] |
| pullback | -33.6 [-44.3; 0.00] | -20.0 [-25.7; 0.00] | 28.3 [17.8; 1.00] | 21.6 [55.9; 1.00] | -21.5 [-10.3; 0.50] | -44.6 [-50.7; 0.00] | 8.8 [26.4; 1.00] | -6.8 [-3.5; 0.00] | 0.8 [16.0; 1.00] | -20.6 [-17.8; 0.00] | -30.5 [-8.3; 0.50] | -17.4 [6.0; 1.00] | -3.3 [-1.4; 0.50] |
| pullback (native) | -18.9 [22.7; 1.00] | -19.8 [-17.4; 0.00] | -21.5 [-25.9; 0.00] | -24.8 [-47.0; 0.00] | -28.9 [-7.6; 0.00] | -19.9 [4.9; 0.50] | -4.3 [-26.4; 0.00] | -8.3 [11.3; 1.00] | -29.6 [-27.4; 0.00] | -0.7 [-2.3; 0.50] | -7.0 [-9.9; 0.50] | -14.0 [7.5; 0.50] | 2.9 [15.6; 1.00] |
| structure | 19.9 [48.2; 1.00] | -7.6 [34.8; 1.00] | -25.2 [-11.1; 0.00] | -17.9 [-13.7; 0.00] | 2.0 [-11.2; 0.50] | 11.3 [29.2; 1.00] | 15.2 [49.8; 1.00] | -35.7 [-25.4; 0.00] | -7.4 [-4.0; 0.50] | -23.5 [15.5; 0.50] | -30.8 [-41.4; 0.00] | 15.7 [32.7; 1.00] | -43.1 [-13.3; 0.50] |
| structure (native) | -0.2 [-14.7; 0.50] | -38.5 [-36.6; 0.00] | -9.9 [-12.0; 0.00] | -25.7 [10.5; 1.00] | -39.7 [-31.3; 0.00] | -28.9 [-11.4; 0.00] | 2.6 [-13.1; 0.50] | -25.2 [5.8; 0.50] | n/a (no signals by construction) | -9.2 [-20.5; 0.00] | 22.4 [32.3; 1.00] | 31.5 [49.1; 1.00] | -5.9 [-14.5; 0.00] |
| tape | -7.4 [-14.1; 0.00] | 16.6 [47.5; 1.00] | -7.8 [7.9; 0.50] | 4.4 [13.4; 1.00] | -53.4 [-54.1; 0.00] | 9.2 [12.8; 1.00] | 29.5 [38.4; 1.00] | -12.3 [-10.4; 0.00] | -8.0 [-12.2; 0.00] | -51.4 [-59.8; 0.00] | -25.0 [-15.1; 0.50] | -9.6 [14.0; 1.00] | 0.3 [18.1; 1.00] |
| tape (native) | 14.2 [21.4; 1.00] | -11.8 [2.2; 0.50] | -26.2 [no null yet] | -31.8 [-19.5; 0.00] | -7.5 [14.6; 1.00] | -25.0 [-28.9; 0.00] | -20.8 [-38.4; 0.00] | 29.1 [42.9; 1.00] | n/a (no signals by construction) | 27.4 [41.1; 1.00] | -31.8 [-15.6; 0.00] | 7.6 [23.6; 1.00] | -15.2 [-18.8; 0.00] |
| trend | -30.5 [-5.8; 0.50] | 24.0 [43.4; 1.00] | -12.5 [-26.9; 0.00] | 12.5 [43.4; 1.00] | -13.7 [-44.6; 0.00] | 43.7 [79.9; 1.00] | -36.2 [-39.3; 0.00] | 2.1 [31.2; 1.00] | 3.6 [13.3; 1.00] | -2.6 [27.5; 1.00] | -32.0 [-37.0; 0.00] | 35.4 [22.1; 1.00] | -39.6 [-34.7; 0.00] |
| trend (native) | 12.5 [27.1; 1.00] | -8.3 [-6.8; 0.50] | 4.0 [-3.0; 0.00] | -22.1 [-3.0; 0.50] | -4.7 [-19.5; 0.00] | -13.7 [-13.2; 0.00] | -12.0 [-14.9; 0.00] | -22.9 [-35.1; 0.00] | -11.6 [-14.1; 0.00] | -15.2 [8.3; 0.50] | -28.7 [-15.8; 0.00] | 23.1 [41.4; 1.00] | -16.0 [-29.3; 0.00] |
| xmarket | 31.2 [46.2; 1.00] | -6.9 [-1.0; 0.50] | -16.8 [-30.1; 0.00] | -11.8 [-5.6; 0.00] | -22.9 [-28.4; 0.00] | -34.2 [-28.0; 0.00] | -16.9 [-33.2; 0.00] | -52.5 [-65.9; 0.00] | 13.7 [15.9; 1.00] | -15.9 [-30.1; 0.00] | 0.6 [5.3; 1.00] | -28.8 [-16.3; 0.00] | -1.6 [8.1; 0.50] |
### PASS 1: 10 best family cells in NYPM (trigger family x bar family; neighbour-agreed rolling pick, out of sample, pts/week per lot)
| family cell | OOS pts/wk | R/trade | ulcer | persistence | L6M | L3M | by year (pts/wk) | null mean | excess | pctile | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| book (native)|UNKNOWN | 43.8 | 0.042 | 427.0 | 0.56 | 104.5 | 40.9 | {"2023": 1.3, "2024": 25.1, "2025": 12.9, "2026": 116.0} | 0.7 | 43.2 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| trend|INFORMATION | 43.7 | 0.026 | 805.7 | 0.54 | 77.3 | 71.7 | {"2023": 0.9, "2024": -35.8, "2025": 134.1, "2026": 44.6} | -36.2 | 79.9 | 1.00 | {"2023": "ok", "2024": "RED", "2025": "ok", "2026": "ok"} |
| book (native)|SMOOTHING | 39.1 | 0.033 | 482.7 | 0.57 | 93.2 | -17.2 | {"2023": 1.3, "2024": 21.2, "2025": -6.6, "2026": 126.3} | -2.1 | 41.2 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "AMBER", "2026": "ok"} |
| manual (native)|COMPOSITE | 38.5 | 0.030 | 437.2 | 0.57 | 77.6 | 46.5 | {"2023": 7.6, "2024": -31.4, "2025": 99.7, "2026": 58.4} | -8.1 | 46.6 | 1.00 | {"2023": "ok", "2024": "RED", "2025": "ok", "2026": "ok"} |
| levels (native)|FOOTPRINT | 36.3 | 0.033 | 451.9 | 0.68 | 113.5 | 67.4 | {"2023": 63.2, "2024": 10.2, "2025": 3.8, "2026": 97.1} | -7.6 | 44.0 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| trend|TIME | 35.4 | 0.023 | 375.2 | 0.54 | 98.7 | -47.7 | {"2023": -58.2, "2024": -4.4, "2025": 73.9, "2026": 66.9} | 13.3 | 22.1 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| manual|ACTIVITY | 33.4 | 0.029 | 364.0 | 0.52 | 49.6 | 70.9 | {"2023": 91.4, "2024": 6.8, "2025": 63.8, "2026": 10.5} | 23.9 | 9.5 | 0.50 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| levels (native)|INFORMATION(book) | 32.2 | 0.030 | 242.0 | 0.53 | 48.1 | -44.7 | {"2023": 11.9, "2024": 25.4, "2025": 51.9, "2026": 23.4} | -7.2 | 39.4 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| structure (native)|TIME | 31.5 | 0.026 | 328.1 | 0.59 | 21.9 | -43.7 | {"2023": 49.7, "2024": -2.0, "2025": 41.2, "2026": 53.8} | -17.6 | 49.1 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| xmarket|ACTIVITY | 31.2 | 0.033 | 333.7 | 0.54 | 3.8 | -34.4 | {"2023": 49.9, "2024": 8.2, "2025": 81.0, "2026": -6.6} | -15.1 | 46.2 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "AMBER"} |
Live books in NYPM on their live bars (same screen, plain 60/60): K7 tm180 L6M -22.5 pts/wk, rank 25% (top 75.5%); M7 tm60 L6M -36.8 pts/wk, rank 15% (top 84.5%); U7 tm600 L6M 4.8 pts/wk, rank 61% (top 39.3%); P7 tm60 L6M -35.9 pts/wk, rank 16% (top 84.1%); H7 tm60 L6M -20.1 pts/wk, rank 26% (top 73.6%); A7 tm60 L6M -32.5 pts/wk, rank 18% (top 82.2%). Rank = share of ALL NYPM cells with a lower trailing-26w result.

### PASS 2 (full grid, 7 brackets, selected pairs, own nulls): 10 best family cells in NYPM (trigger family x bar family; neighbour-agreed rolling pick, out of sample, pts/week per lot)
| family cell | OOS pts/wk | R/trade | ulcer | persistence | L6M | L3M | by year (pts/wk) | null mean | excess | pctile | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| momentum|ACTIVITY | 61.3 | 0.052 | 229.5 | 0.62 | 89.0 | -74.6 | {"2023": 89.1, "2024": 25.9, "2025": 62.7, "2026": 92.5} | 15.2 | 46.0 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| trend|TIME | 42.0 | 0.026 | 323.5 | 0.57 | 98.7 | -47.7 | {"2023": -34.1, "2024": -2.6, "2025": 86.1, "2026": 66.9} | 16.2 | 25.8 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| trend|INFORMATION | 41.3 | 0.025 | 851.5 | 0.53 | 77.3 | 71.7 | {"2023": 26.8, "2024": -50.3, "2025": 134.1, "2026": 44.6} | -32.0 | 73.3 | 1.00 | {"2023": "ok", "2024": "RED", "2025": "ok", "2026": "ok"} |
| confluence|INFORMATION | 38.4 | 0.022 | 446.6 | 0.52 | 41.1 | 70.9 | {"2023": 19.1, "2024": 7.0, "2025": 119.0, "2026": -13.7} | 11.3 | 27.0 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "RED"} |
| structure|ACTIVITY | 33.6 | 0.023 | 510.6 | 0.53 | 111.9 | 189.5 | {"2023": -23.2, "2024": 6.9, "2025": 29.5, "2026": 88.0} | -22.7 | 56.3 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| manual (native)|ACTIVITY | 28.1 | 0.029 | 324.7 | 0.58 | 29.2 | -2.4 | {"2023": -42.5, "2024": 7.0, "2025": 83.4, "2026": 10.2} | 10.2 | 17.9 | 0.50 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| bands (native)|ACTIVITY | 27.5 | 0.031 | 345.5 | 0.52 | 56.3 | 3.0 | {"2023": 25.8, "2024": 49.9, "2025": 27.4, "2026": 1.8} | -6.4 | 33.9 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| trend (native)|TIME | 27.5 | 0.013 | 440.0 | 0.57 | 8.4 | -26.8 | {"2023": -59.9, "2024": 6.7, "2025": 114.6, "2026": -23.0} | -23.6 | 51.1 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "RED"} |
| trend (native)|ACTIVITY | 27.0 | 0.027 | 357.0 | 0.53 | 60.0 | 89.7 | {"2023": 22.5, "2024": -6.7, "2025": 56.4, "2026": 33.7} | -6.2 | 33.2 | 1.00 | {"2023": "ok", "2024": "AMBER", "2025": "ok", "2026": "ok"} |
| structure|INFORMATION | 26.9 | 0.011 | 445.0 | 0.53 | 97.5 | 52.9 | {"2023": 50.5, "2024": 2.0, "2025": 2.9, "2026": 77.1} | -22.7 | 49.6 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |

### Top 20 cells (pick window = trailing 26 weeks to the newest data day; agreed by neighbours; naked)
| # | bar row | trigger.variant | params | bracket | side | L6M pts | L3M pts | trades | nb agree | cell null draws / mean / max L6M pts / pctile | pts by year |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | time_m_1 | book.book_cancel.canc_follow | {"L": 50, "z": 1.0} | sym8u | both | 7366 | 2160 | 380 | 1.00 | 5 / -1132 / 135 / 1.00 | {"2023": -3094.0, "2024": -995.0, "2025": 1960.0, "2026": 4416.0} |
| 2 | tsf_5_200 | book.book_ofi.norm_follow | {"L": 50, "z": 1.0} | sym15u | both | 7160 | 603 | 320 | 1.00 | 5 / -290 / 1480 / 1.00 | {"2023": 1849.0, "2024": 706.0, "2025": 273.0, "2026": 6236.0} |
| 3 | dol_2600 | book.book_ofi.follow | {"L": 200, "z": 1.0} | asym15u/30u | both | 7013 | 4035 | 316 | 1.00 | 5 / -265 / 561 / 1.00 | {"2023": 272.0, "2024": -280.0, "2025": -3018.0, "2026": 5787.0} |
| 4 | dol_2600 | book.book_ofi.follow | {"L": 200, "z": 1.0} | sym30u | both | 7013 | 4035 | 316 | 1.00 | 5 / -265 / 561 / 1.00 | {"2023": 272.0, "2024": -280.0, "2025": -3018.0, "2026": 5787.0} |
| 5 | dol_2600 | book.book_ofi.follow | {"L": 200, "z": 1.0} | sym15u | both | 7013 | 4035 | 316 | 1.00 | 5 / -265 / 561 / 1.00 | {"2023": 272.0, "2024": -280.0, "2025": -3018.0, "2026": 5787.0} |
| 6 | dol_2600 | book.book_ofi.follow | {"L": 200, "z": 1.0} | asym10u/20u | both | 7013 | 4035 | 316 | 1.00 | 5 / -265 / 561 / 1.00 | {"2023": 410.0, "2024": -292.0, "2025": -3018.0, "2026": 5787.0} |
| 7 | dol_2600 | book.book_ofi.follow | {"L": 200, "z": 1.0} | asym20u/10u | both | 7013 | 4035 | 316 | 1.00 | 5 / -265 / 561 / 1.00 | {"2023": 230.0, "2024": -352.0, "2025": -2964.0, "2026": 5787.0} |
| 8 | dol_2600 | book.book_ofi.follow | {"L": 50, "z": 1.0} | asym20u/10u | both | 7007 | 4043 | 319 | 1.00 | 5 / -168 / 1360 / 1.00 | {"2023": -334.0, "2024": 36.0, "2025": -677.0, "2026": 5485.0} |
| 9 | dol_2600 | book.book_ofi.follow | {"L": 50, "z": 1.0} | asym10u/20u | both | 7007 | 4043 | 319 | 1.00 | 5 / -168 / 1360 / 1.00 | {"2023": -142.0, "2024": 126.0, "2025": -731.0, "2026": 5485.0} |
| 10 | dol_2600 | book.book_ofi.follow | {"L": 50, "z": 1.0} | asym15u/30u | both | 7007 | 4043 | 319 | 1.00 | 5 / -168 / 1360 / 1.00 | {"2023": -307.0, "2024": 115.0, "2025": -731.0, "2026": 5485.0} |
| 11 | dol_2600 | book.book_ofi.follow | {"L": 50, "z": 1.0} | sym15u | both | 7007 | 4043 | 319 | 1.00 | 5 / -168 / 1360 / 1.00 | {"2023": -307.0, "2024": 115.0, "2025": -731.0, "2026": 5485.0} |
| 12 | dol_2600 | book.book_ofi.follow | {"L": 50, "z": 1.0} | sym30u | both | 7007 | 4043 | 319 | 1.00 | 5 / -168 / 1360 / 1.00 | {"2023": -307.0, "2024": 115.0, "2025": -731.0, "2026": 5485.0} |
| 13 | dol_2600 | book.book_ofi.follow | {"L": 200, "z": 1.0} | sym8u | both | 6997 | 4019 | 316 | 1.00 | 5 / -254 / 586 / 1.00 | {"2023": 936.0, "2024": -146.0, "2025": -3078.0, "2026": 5771.0} |
| 14 | dib_2000 | barnative.barnative_speed.burst_fade | {"len": 100, "r": 0.6} | plain60/60 | both | 6993 | 1620 | 1029 | 0.75 | 5 / 991 / 2269 / 1.00 | {"2023": 627.0, "2024": 603.0, "2025": -1983.0, "2026": 6898.0} |
| 15 | dol_2600 | book.book_ofi.follow | {"L": 50, "z": 1.0} | sym8u | both | 6991 | 4027 | 319 | 1.00 | 5 / -231 / 1348 / 1.00 | {"2023": 121.0, "2024": 418.0, "2025": -963.0, "2026": 5469.0} |
| 16 | tick_300 | tape.tape_stack.r3_follow | {"k": 3} | sym15u | both | 6975 | 1405 | 353 | 1.00 | 5 / -1233 / 2865 / 1.00 | {"2023": 598.0, "2024": 177.0, "2025": 3798.0, "2026": 6775.0} |
| 17 | dib_240 | trend.trend_heikin.run_native | {"len": 4, "width": 0.0} | sym15u | both | 6891 | 2495 | 1640 | 1.00 | 5 / -403 / 1479 / 1.00 | {"2023": -1257.0, "2024": -2365.0, "2025": 548.0, "2026": 6215.0} |
| 18 | dib_240 | trend.trend_heikin.run | {"len": 4, "width": 0.0} | sym15u | both | 6891 | 2495 | 1640 | 1.00 | 5 / -3332 / -350 / 1.00 | {"2023": -1257.0, "2024": -2365.0, "2025": 548.0, "2026": 6215.0} |
| 19 | tick_300 | tape.tape_stack.r3_follow | {"k": 3} | asym15u/30u | both | 6807 | 1237 | 352 | 1.00 | 5 / -1270 / 2922 / 1.00 | {"2023": 671.0, "2024": 1010.0, "2025": 3843.0, "2026": 6718.0} |
| 20 | tib_1200 | tape.tape_libvol.vwmacd | {"f": 19, "s": 39} | asym10u/20u | both | 6770 | 2602 | 474 | 1.00 | 5 / -213 / 1776 / 1.00 | {"2023": 1368.0, "2024": -2641.0, "2025": 3953.0, "2026": 5664.0} |

## Asia
### Headline: best pick over the whole grid (OOS mean pts/week at 1 lot, 4.84 incl)
| pick | OOS pts/wk | R/trade | ulcer (wk pts) | persistence | L6M pts/wk | L3M pts/wk | null mean | null max | excess | pctile | shifted-label mean | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| free | -21.0 | -0.015 | 1551.3 | 0.44 | 28.1 | -2.1 | -13.4 | -12.4 | -7.6 | 0.00 | -12.9 | {"2023": "RED", "2024": "RED", "2025": "RED", "2026": "RED"} |
| agreed | -19.5 | -0.013 | 1526.0 | 0.44 | 28.1 | -2.1 | -19.8 | -15.1 | 0.3 | 0.50 | -13.8 | {"2023": "RED", "2024": "RED", "2025": "RED", "2026": "ok"} |
### Heat table (neighbour-agreed pick): trigger family x bar family; cell = OOS pts/wk [excess over null best-pick; percentile among null draws]; ulcer/persistence in the csv
| trigger family | ACTIVITY | INFORMATION | PRICE | TIME | UNKNOWN |
|---|---|---|---|---|---|
| bands | 8.0 [26.1; 1.00] | 16.1 [12.5; 0.50] | 20.7 [17.2; 1.00] | 13.5 [13.2; 1.00] | 8.0 [14.7; 1.00] |
| bands (native) | -3.1 [6.1; 1.00] | 34.5 [51.7; 1.00] | -1.4 [33.9; 1.00] | 15.0 [19.9; 1.00] | -17.2 [-12.7; 0.00] |
| barnative | -15.4 [-8.3; 0.50] | -45.5 [-31.5; 0.00] | -20.3 [-13.3; 0.50] | -23.0 [-11.2; 0.50] | -18.2 [-7.1; 0.50] |
| book | -10.4 [3.0; 0.50] | -8.3 [-5.8; 0.50] | -7.0 [30.0; 1.00] | -8.2 [3.4; 0.50] | n/a (no signals by construction) |
| book (native) | 1.7 [10.1; 1.00] | -34.7 [-18.3; 0.50] | 1.7 [8.2; 1.00] | -28.8 [-13.2; 0.00] | n/a (no signals by construction) |
| confluence | 17.9 [20.1; 1.00] | 7.8 [19.8; 1.00] | 26.0 [21.3; 1.00] | -19.5 [-9.9; 0.50] | 6.8 [8.0; 1.00] |
| levels | 9.8 [32.0; 1.00] | 7.6 [13.8; 1.00] | -7.4 [-3.6; 0.50] | -9.4 [23.6; 1.00] | 12.6 [16.4; 1.00] |
| levels (native) | 26.8 [54.2; 1.00] | -15.8 [-0.4; 0.00] | -0.9 [-4.8; 0.50] | -18.7 [4.3; 0.50] | -12.3 [-2.1; 0.50] |
| live | 15.4 [11.9; 1.00] | -2.5 [8.0; 0.50] | -4.9 [-1.5; 0.00] | -4.1 [4.7; 1.00] | n/a (no signals by construction) |
| manual | 12.9 [12.1; 1.00] | 0.5 [-6.8; 0.00] | 4.6 [23.7; 1.00] | -19.3 [-2.0; 0.50] | 19.3 [25.9; 1.00] |
| manual (native) | -1.9 [16.4; 1.00] | -25.3 [-23.8; 0.00] | -15.1 [0.6; 0.50] | 7.4 [17.0; 1.00] | n/a (no signals by construction) |
| momentum | 12.0 [21.3; 1.00] | -4.7 [20.9; 1.00] | 28.7 [35.7; 1.00] | -0.5 [17.7; 1.00] | 4.8 [11.8; 1.00] |
| momentum (native) | -8.7 [-12.8; 0.00] | 14.1 [11.1; 1.00] | 7.6 [5.9; 0.50] | 3.7 [-23.3; 0.00] | 10.0 [22.1; 1.00] |
| pullback | 18.6 [26.7; 1.00] | 4.7 [9.3; 0.50] | -17.6 [6.0; 1.00] | -22.2 [-19.7; 0.00] | 6.1 [3.2; 0.50] |
| pullback (native) | 16.8 [28.9; 1.00] | 8.2 [-4.2; 0.00] | 23.6 [39.6; 1.00] | 6.1 [30.7; 1.00] | 18.8 [18.0; 1.00] |
| structure | -19.2 [-5.3; 0.00] | 7.1 [-6.9; 0.00] | 5.6 [10.4; 0.50] | -7.1 [1.6; 0.50] | 24.0 [28.1; 1.00] |
| structure (native) | 17.8 [13.6; 0.50] | 15.7 [2.3; 0.50] | 16.2 [41.6; 1.00] | -20.1 [-13.9; 0.00] | -6.0 [11.7; 0.50] |
| tape | 3.5 [-8.6; 0.00] | -11.8 [1.3; 0.50] | -0.7 [-2.6; 0.50] | 8.6 [25.6; 1.00] | -5.2 [17.3; 1.00] |
| tape (native) | 9.1 [14.6; 1.00] | 20.1 [36.9; 1.00] | -0.8 [43.2; 1.00] | -1.7 [-2.1; 0.50] | -11.3 [-4.5; 0.50] |
| trend | 5.4 [28.5; 1.00] | 21.6 [32.2; 1.00] | -10.2 [4.2; 0.50] | -1.2 [6.3; 1.00] | 3.0 [-2.6; 0.50] |
| trend (native) | -14.1 [-14.2; 0.00] | 14.0 [48.1; 1.00] | -12.4 [-4.8; 0.50] | -20.1 [-27.9; 0.00] | -1.3 [-0.2; 0.50] |
| xmarket | 7.4 [34.2; 1.00] | -26.6 [-6.5; 0.50] | 10.1 [-14.7; 0.00] | -26.0 [-15.6; 0.00] | -6.5 [-18.4; 0.00] |
### PASS 1: 10 best family cells in Asia (trigger family x bar family; neighbour-agreed rolling pick, out of sample, pts/week per lot)
| family cell | OOS pts/wk | R/trade | ulcer | persistence | L6M | L3M | by year (pts/wk) | null mean | excess | pctile | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bands (native)|INFORMATION | 34.5 | 0.040 | 239.3 | 0.60 | 117.2 | 78.2 | {"2023": 10.9, "2024": 13.1, "2025": 24.2, "2026": 79.4} | -17.2 | 51.7 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| momentum|PRICE | 28.7 | 0.022 | 302.4 | 0.59 | 4.3 | -2.8 | {"2023": 8.9, "2024": 37.5, "2025": 48.5, "2026": 1.3} | -7.0 | 35.7 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| levels (native)|ACTIVITY | 26.8 | 0.031 | 183.0 | 0.56 | 51.8 | 12.3 | {"2023": 14.2, "2024": 7.5, "2025": 40.5, "2026": 37.3} | -27.4 | 54.2 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| confluence|PRICE | 26.0 | 0.029 | 565.5 | 0.48 | 114.1 | 72.4 | {"2023": -7.8, "2024": -18.9, "2025": 3.3, "2026": 116.8} | 4.8 | 21.3 | 1.00 | {"2023": "AMBER", "2024": "RED", "2025": "ok", "2026": "ok"} |
| structure|UNKNOWN | 24.0 | 0.019 | 329.9 | 0.56 | 139.3 | 93.6 | {"2023": 7.6, "2024": 38.8, "2025": -9.4, "2026": 51.2} | -4.1 | 28.1 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "RED", "2026": "ok"} |
| pullback (native)|PRICE | 23.6 | 0.024 | 217.3 | 0.57 | -29.3 | 16.9 | {"2023": 42.5, "2024": 26.8, "2025": 18.5, "2026": 19.8} | -15.9 | 39.6 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| trend|INFORMATION | 21.6 | 0.025 | 219.8 | 0.54 | 2.8 | -33.4 | {"2023": 6.6, "2024": 24.0, "2025": 7.4, "2026": 40.2} | -10.6 | 32.2 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| bands|PRICE | 20.7 | 0.018 | 218.9 | 0.52 | 36.8 | -14.0 | {"2023": 9.4, "2024": 10.6, "2025": 30.2, "2026": 24.8} | 3.5 | 17.2 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| tape (native)|INFORMATION | 20.1 | 0.022 | 478.8 | 0.53 | 64.2 | 8.1 | {"2023": -37.6, "2024": 22.2, "2025": -25.3, "2026": 89.6} | -16.8 | 36.9 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "RED", "2026": "ok"} |
| manual|UNKNOWN | 19.3 | 0.021 | 164.5 | 0.60 | 14.1 | 52.5 | {"2023": -1.9, "2024": 25.6, "2025": 35.6, "2026": -0.7} | -6.6 | 25.9 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
Live books in Asia on their live bars (same screen, plain 60/60): K7 tm180 L6M 72.1 pts/wk, rank 98% (top 2.0%); M7 tm60 L6M 80.8 pts/wk, rank 99% (top 1.4%); U7 tm600 L6M 35.4 pts/wk, rank 90% (top 10.2%); P7 tm60 L6M 66.1 pts/wk, rank 97% (top 2.7%); H7 tm60 L6M 25.1 pts/wk, rank 84% (top 15.9%); A7 tm60 L6M 6.5 pts/wk, rank 65% (top 34.7%). Rank = share of ALL Asia cells with a lower trailing-26w result.

### PASS 2 (full grid, 7 brackets, selected pairs, own nulls): 10 best family cells in Asia (trigger family x bar family; neighbour-agreed rolling pick, out of sample, pts/week per lot)
| family cell | OOS pts/wk | R/trade | ulcer | persistence | L6M | L3M | by year (pts/wk) | null mean | excess | pctile | year flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bands (native)|INFORMATION | 43.2 | 0.050 | 219.5 | 0.63 | 117.2 | 78.2 | {"2023": 10.9, "2024": 11.4, "2025": 50.4, "2026": 82.6} | -8.1 | 51.4 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| live|INFORMATION | 37.7 | 0.054 | 150.5 | 0.60 | 69.0 | 11.2 | {"2023": 51.3, "2024": 49.1, "2025": 11.7, "2026": 50.7} | 17.9 | 19.9 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| confluence|PRICE | 33.3 | 0.036 | 442.6 | 0.49 | 114.1 | 72.4 | {"2023": -11.1, "2024": -12.0, "2025": 20.1, "2026": 116.5} | 8.0 | 25.2 | 1.00 | {"2023": "RED", "2024": "RED", "2025": "ok", "2026": "ok"} |
| pullback (native)|PRICE | 33.0 | 0.040 | 174.6 | 0.56 | 20.6 | -62.6 | {"2023": 42.5, "2024": 32.9, "2025": 16.6, "2026": 49.3} | -28.8 | 61.8 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| momentum (native)|PRICE | 28.8 | 0.034 | 250.5 | 0.57 | -18.1 | -167.0 | {"2023": -11.2, "2024": 23.0, "2025": 30.6, "2026": 46.3} | -22.2 | 51.1 | 1.00 | {"2023": "RED", "2024": "ok", "2025": "ok", "2026": "ok"} |
| levels (native)|ACTIVITY | 28.6 | 0.035 | 178.5 | 0.54 | 74.8 | 12.3 | {"2023": 11.9, "2024": 12.9, "2025": 29.2, "2026": 51.6} | -26.0 | 54.6 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| trend|INFORMATION | 26.9 | 0.031 | 181.2 | 0.57 | 2.8 | -33.4 | {"2023": 6.6, "2024": 32.9, "2025": 15.0, "2026": 40.2} | -8.7 | 35.5 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| book (native)|ACTIVITY | 26.4 | 0.028 | 227.0 | 0.52 | 59.5 | 125.0 | {"2023": 6.5, "2024": 8.7, "2025": 18.9, "2026": 62.6} | 4.6 | 21.8 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| trend (native)|INFORMATION | 22.4 | 0.020 | 214.9 | 0.60 | 48.7 | -8.0 | {"2023": -1.5, "2024": 31.2, "2025": 7.5, "2026": 37.3} | -12.9 | 35.3 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "ok", "2026": "ok"} |
| book|ACTIVITY | 22.1 | 0.035 | 602.1 | 0.62 | 76.9 | 156.8 | {"2023": 24.8, "2024": 19.5, "2025": -7.5, "2026": 59.4} | -22.7 | 44.8 | 1.00 | {"2023": "ok", "2024": "ok", "2025": "RED", "2026": "ok"} |

### Top 20 cells (pick window = trailing 26 weeks to the newest data day; agreed by neighbours; naked)
| # | bar row | trigger.variant | params | bracket | side | L6M pts | L3M pts | trades | nb agree | cell null draws / mean / max L6M pts / pctile | pts by year |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | dib_400 | trend.trend_ma_hma.cross | {"len": 13, "width": 3, "hyst": 0.0} | sym30u | both | 7428 | 3631 | 401 | 0.83 | 5 / -601 / 763 / 1.00 | {"2023": 254.0, "2024": -1383.0, "2025": 13.0, "2026": 5811.0} |
| 2 | vsess_450 | levels.levels_channel.break_native | {"n": 3, "k": 0.25} | sym15u | both | 7008 | 3095 | 376 | 1.00 | 5 / -472 / 721 / 1.00 | {"2023": -848.0, "2024": -46.0, "2025": -14.0, "2026": 8343.0} |
| 3 | urenko_14 | book.book_pslope.follow_native | {"L": 1800, "z": 1.0} | plain60/60 | both | 6879 | 4405 | 1062 | 0.75 | 5 / 607 / 2495 / 1.00 | {"2023": 406.0, "2024": 466.0, "2025": -3165.0, "2026": 6685.0} |
| 4 | vol_350 | levels.levels_profile_nodes.break_native | {"n": 2, "k": 0.25} | sym8u | both | 6822 | 2719 | 315 | 1.00 | 25 / -1048 / 2016 / 1.00 | {"2023": -337.0, "2024": 673.0, "2025": 881.0, "2026": 6105.0} |
| 5 | mom_20 | confluence.confluence_xfam.orbflow | {"k": 2, "w": 3} | asym10u/20u | both | 6781 | 2426 | 210 | 1.00 | 3 / 167 / 294 / 1.00 | {"2023": -251.0, "2024": 509.0, "2025": -919.0, "2026": 7266.0} |
| 6 | mom_20 | confluence.confluence_xfam.orbflow | {"k": 2, "w": 3} | asym15u/30u | both | 6781 | 2426 | 210 | 1.00 | 3 / 105 / 299 / 1.00 | {"2023": -229.0, "2024": 593.0, "2025": -1048.0, "2026": 7260.0} |
| 7 | mom_20 | confluence.confluence_xfam.orbflow | {"k": 2, "w": 3} | sym15u | both | 6781 | 2426 | 210 | 1.00 | 3 / 105 / 299 / 1.00 | {"2023": -229.0, "2024": 579.0, "2025": -1048.0, "2026": 7260.0} |
| 8 | mom_20 | confluence.confluence_xfam.orbflow | {"k": 2, "w": 3} | asym20u/10u | both | 6781 | 2426 | 210 | 1.00 | 3 / 105 / 299 / 1.00 | {"2023": -211.0, "2024": 742.0, "2025": -961.0, "2026": 7259.0} |
| 9 | mom_20 | confluence.confluence_xfam.orbflow | {"k": 2, "w": 3} | sym30u | both | 6781 | 2426 | 210 | 1.00 | 3 / 105 / 299 / 1.00 | {"2023": -199.0, "2024": 595.0, "2025": -1058.0, "2026": 7260.0} |
| 10 | mrenko_14 | book.book_imb.delta_follow | {"lv": 1, "thr": 0.2} | asym20u/10u | both | 6755 | 1461 | 463 | 0.67 | 5 / -222 / 1625 / 1.00 | {"2023": -8.0, "2024": 145.0, "2025": -790.0, "2026": 6225.0} |
| 11 | drb_240 | trend.trend_macd.hist_turn | {"len": 12, "width": 0.01} | sym15u | both | 6751 | 922 | 421 | 1.00 | 5 / 1088 / 3330 / 1.00 | {"2023": -77.0, "2024": -853.0, "2025": 1402.0, "2026": 4274.0} |
| 12 | rng_20 | book.book_pslope.follow_native | {"L": 1800, "z": 1.5} | sym30u | both | 6726 | 1912 | 361 | 1.00 | 5 / -1769 / 48 / 1.00 | {"2023": 200.0, "2024": -1629.0, "2025": 358.0, "2026": 5560.0} |
| 13 | rng_20 | book.book_pslope.follow_native | {"L": 1800, "z": 1.5} | asym15u/30u | both | 6726 | 1912 | 361 | 1.00 | 5 / -1768 / 48 / 1.00 | {"2023": 35.0, "2024": -1811.0, "2025": -37.0, "2026": 5560.0} |
| 14 | tib_1200 | trend.trend_adx_di.adx_cross | {"len": 28, "width": 15} | asym20u/10u | both | 6722 | 3365 | 335 | 1.00 | 5 / -1269 / 852 / 1.00 | {"2023": -605.0, "2024": -765.0, "2025": -1284.0, "2026": 6260.0} |
| 15 | rng_20 | book.book_pslope.follow_native | {"L": 1800, "z": 1.5} | sym15u | both | 6709 | 1912 | 361 | 1.00 | 5 / -1774 / 48 / 1.00 | {"2023": 18.0, "2024": -1198.0, "2025": 523.0, "2026": 5386.0} |
| 16 | mrenko_14 | book.book_thin.spr_fade | {"w": 2, "i": 0.2} | asym10u/20u | both | 6643 | 3503 | 344 | 1.00 | 5 / -948 / 1080 / 1.00 | {"2023": 289.0, "2024": 1057.0, "2025": 623.0, "2026": 6124.0} |
| 17 | mom_20 | confluence.confluence_xfam.orbflow | {"k": 2, "w": 3} | sym8u | both | 6630 | 2281 | 212 | 1.00 | 3 / 336 / 692 / 1.00 | {"2023": -60.0, "2024": 406.0, "2025": -614.0, "2026": 6530.0} |
| 18 | tib_240 | barnative.barnative_run.fade | {"n": 6} | sym30u | both | 6625 | 1797 | 384 | 1.00 | 5 / -28 / 1297 / 1.00 | {"2023": 28.0, "2024": -2037.0, "2025": 970.0, "2026": 4953.0} |
| 19 | dib_700 | structure.structure_level.round_break | {"grid": 100, "buf": 0.5} | asym15u/30u | both | 6615 | 1940 | 372 | 0.80 | 5 / 992 / 4259 / 1.00 | {"2023": -496.0, "2024": 51.0, "2025": 520.0, "2026": 4794.0} |
| 20 | cusum_28 | tape.tape_stack.r5_fade | {"k": 4} | asym20u/10u | both | 6597 | 3447 | 333 | 1.00 | 5 / -608 / 2211 / 1.00 | {"2023": 154.0, "2024": 1956.0, "2025": 393.0, "2026": 4461.0} |

## Exit families (second result column; stage a2, screen-level): flip study and best exit family
Flip study (random 2% sample of pass-1 cells, capped): cells negative on EVERY fixed bracket that become positive with their best of 68 exit specs. A best-of-68 pick is biased upward: read it against the null3 sample / random-entry nulls (null_pctile in the candidates table), not as a gain.
| session | cells | negative on every fixed bracket | flipped positive with an exit family |
|---|---|---|---|
| Asia | 73 | 29 | 28 |
| London | 74 | 29 | 23 |
| NYAM | 70 | 21 | 19 |
| NYPM | 73 | 20 | 15 |
| session | best exit family | cells | mean exit L6M (pts) | mean gain vs best fixed bracket |
|---|---|---|---|---|
| Asia | market target | 386 | 1499 | -932 |
| Asia | order flow | 1 | 18 | 176 |
| Asia | staged | 40 | 1773 | -42 |
| Asia | stop-and-reverse | 19 | 2115 | 93 |
| Asia | structure stop | 5 | 933 | 597 |
| Asia | time / behaviour | 156 | 1850 | -487 |
| Asia | trailing | 200 | 1949 | 244 |
| London | market target | 527 | 1128 | -1217 |
| London | order flow | 15 | -44 | 442 |
| London | staged | 56 | 1783 | -362 |
| London | stop-and-reverse | 16 | 1101 | -274 |
| London | structure stop | 3 | 1139 | -52 |
| London | time / behaviour | 129 | 1212 | -850 |
| London | trailing | 117 | 1466 | -1061 |
| NYAM | market target | 240 | 1404 | -1226 |
| NYAM | order flow | 8 | 466 | 716 |
| NYAM | staged | 20 | 1640 | 270 |
| NYAM | stop-and-reverse | 37 | 2269 | -472 |
| NYAM | structure stop | 15 | 1550 | 677 |
| NYAM | time / behaviour | 382 | 1990 | -807 |
| NYAM | trailing | 124 | 1881 | 482 |
| NYPM | market target | 495 | 1767 | -234 |
| NYPM | order flow | 9 | 115 | 500 |
| NYPM | staged | 32 | 1586 | 58 |
| NYPM | stop-and-reverse | 10 | 2575 | 200 |
| NYPM | structure stop | 7 | 1172 | 133 |
| NYPM | time / behaviour | 145 | 1250 | -638 |
| NYPM | trailing | 100 | 1574 | -97 |
Family 6 (order-flow exits) by component, candidate + live-seven + book/tape cells: best flow spec vs the cell best fixed bracket / best non-flow exit
| session | component | cells | mean best flow-spec L6M (pts) | share beating best fixed bracket | share beating best exit |
|---|---|---|---|---|---|
| Asia | absorb | 210 | -1851 | 0.06 | 0.00 |
| Asia | book | 210 | -2417 | 0.02 | 0.00 |
| Asia | delta | 210 | -2747 | 0.04 | 0.00 |
| Asia | speed | 210 | -2284 | 0.03 | 0.00 |
| Asia | wall | 210 | -2394 | 0.04 | 0.00 |
| London | absorb | 214 | -1952 | 0.07 | 0.00 |
| London | book | 214 | -2242 | 0.06 | 0.00 |
| London | delta | 214 | -2408 | 0.05 | 0.00 |
| London | speed | 214 | -2248 | 0.06 | 0.00 |
| London | wall | 214 | -2380 | 0.05 | 0.01 |
| NYAM | absorb | 224 | -3389 | 0.11 | 0.00 |
| NYAM | book | 224 | -3363 | 0.13 | 0.00 |
| NYAM | delta | 224 | -3563 | 0.17 | 0.00 |
| NYAM | speed | 224 | -2918 | 0.18 | 0.02 |
| NYAM | wall | 224 | -3021 | 0.15 | 0.01 |
| NYPM | absorb | 200 | -2809 | 0.14 | 0.00 |
| NYPM | book | 200 | -2992 | 0.12 | 0.00 |
| NYPM | delta | 201 | -3709 | 0.11 | 0.00 |
| NYPM | speed | 200 | -2824 | 0.12 | 0.01 |
| NYPM | wall | 200 | -3266 | 0.12 | 0.00 |

## Baseline: the seven live triggers on their live bars (same screen: plain 60/60 bracket, tape fills, measured slippage, $4.84, flat at session end, 1 lot; pts per week)
Live bar per book used here: EXACT live bars: K7 tm180 (3-min), M7 tm60 (1-min), U7 tm600 (10-min), P7 / H7 / A7 / O7 tm60 (engine 1-min bars per W-SWB fidelity); the two time rows either side of each live row are shown as neighbour; weak cells flagged. This is a TRIGGER baseline: no layers, no confluence/conditions.
| session | book | row | kind | L6M pts/wk | L3M pts/wk | since 2023-10 pts/wk | ulcer (wk pts) | persistence | trades L6M | rank (share of all session cells with lower L6M) | weak cell |
|---|---|---|---|---|---|---|---|---|---|---|
| Asia | K7 | tm180 | LIVE | 72.1 | 61.6 | 11.3 | 978.2 | 0.56 | 683 | 0.98 |  |
| Asia | K7 | tm60 | neighbour | 82.2 | -34.7 | 23.8 | 585.9 | 0.57 | 896 | 0.99 |  |
| Asia | K7 | tm120 | neighbour | 98.9 | 36.5 | 26.2 | 556.4 | 0.56 | 759 | 0.99 |  |
| Asia | K7 | tm240 | neighbour | 115.3 | 117.7 | 38.9 | 543.2 | 0.65 | 635 | 1.00 |  |
| Asia | K7 | tm300 | neighbour | 97.3 | 106.9 | 35.3 | 360.3 | 0.60 | 570 | 0.99 |  |
| Asia | M7 | tm60 | LIVE | 80.8 | 126.3 | 38.6 | 423.4 | 0.63 | 593 | 0.99 |  |
| Asia | M7 | tm30 | neighbour | 90.3 | 89.8 | 35.0 | 444.9 | 0.65 | 795 | 0.99 |  |
| Asia | M7 | tm45 | neighbour | 49.4 | 102.7 | 29.0 | 480.3 | 0.65 | 697 | 0.94 |  |
| Asia | M7 | tm120 | neighbour | 130.5 | 160.7 | 34.4 | 344.2 | 0.59 | 438 | 1.00 |  |
| Asia | M7 | tm180 | neighbour | 50.4 | 113.2 | 25.0 | 304.0 | 0.59 | 339 | 0.95 |  |
| Asia | U7 | tm600 | LIVE | 35.4 | 16.8 | 13.8 | 169.9 | 0.64 | 153 | 0.90 |  |
| Asia | U7 | tm300 | neighbour | -6.4 | -26.1 | 8.6 | 258.9 | 0.56 | 274 | 0.39 |  |
| Asia | U7 | tm420 | neighbour | 32.2 | 35.3 | 11.1 | 206.8 | 0.59 | 216 | 0.88 |  |
| Asia | U7 | tm780 | neighbour | -39.7 | -29.7 | 2.1 | 400.0 | 0.52 | 119 | 0.11 |  |
| Asia | U7 | tm900 | neighbour | -19.1 | 18.1 | 4.1 | 252.7 | 0.56 | 100 | 0.24 |  |
| Asia | P7 | tm60 | LIVE | 66.1 | 109.3 | 25.7 | 292.4 | 0.60 | 658 | 0.97 |  |
| Asia | P7 | tm30 | neighbour | 41.5 | 67.2 | 13.3 | 602.1 | 0.54 | 799 | 0.92 |  |
| Asia | P7 | tm45 | neighbour | 79.5 | 72.1 | 12.5 | 826.8 | 0.53 | 705 | 0.99 |  |
| Asia | P7 | tm120 | neighbour | -2.0 | -8.2 | 10.6 | 430.0 | 0.54 | 521 | 0.47 |  |
| Asia | P7 | tm180 | neighbour | -33.3 | 45.4 | 1.8 | 573.7 | 0.48 | 418 | 0.14 |  |
| Asia | H7 | tm60 | LIVE | 25.1 | 1.9 | 3.5 | 502.0 | 0.49 | 134 | 0.84 |  |
| Asia | H7 | tm30 | neighbour | 27.4 | -3.2 | 2.9 | 543.2 | 0.51 | 135 | 0.86 |  |
| Asia | H7 | tm45 | neighbour | 29.5 | 7.8 | 5.4 | 398.5 | 0.51 | 141 | 0.87 |  |
| Asia | H7 | tm120 | neighbour | 42.1 | 24.9 | 7.7 | 427.8 | 0.54 | 145 | 0.92 |  |
| Asia | H7 | tm180 | neighbour | 50.4 | 58.7 | 10.4 | 291.2 | 0.57 | 104 | 0.95 |  |
| Asia | A7 | tm60 | LIVE | 6.5 | -18.2 | 26.0 | 229.9 | 0.62 | 358 | 0.65 |  |
| Asia | A7 | tm30 | neighbour | -4.3 | -2.8 | 24.3 | 313.1 | 0.57 | 415 | 0.43 |  |
| Asia | A7 | tm45 | neighbour | -11.4 | -0.1 | 22.8 | 221.2 | 0.56 | 386 | 0.32 |  |
| Asia | A7 | tm120 | neighbour | 22.5 | 40.1 | 21.0 | 201.4 | 0.62 | 256 | 0.82 |  |
| Asia | A7 | tm180 | neighbour | 34.3 | 58.3 | 24.7 | 134.5 | 0.67 | 238 | 0.89 |  |
| London | K7 | tm180 | LIVE | -52.7 | -45.8 | -11.6 | 962.7 | 0.46 | 583 | 0.05 | WEAK |
| London | K7 | tm60 | neighbour | 54.5 | 141.0 | -0.1 | 1758.2 | 0.48 | 719 | 0.98 | WEAK |
| London | K7 | tm120 | neighbour | -44.5 | -49.4 | -26.0 | 2358.0 | 0.43 | 635 | 0.08 | WEAK |
| London | K7 | tm240 | neighbour | -6.1 | -63.6 | 10.4 | 616.5 | 0.47 | 542 | 0.40 | WEAK |
| London | K7 | tm300 | neighbour | -35.6 | -49.3 | -3.1 | 724.9 | 0.47 | 490 | 0.11 | WEAK |
| London | M7 | tm60 | LIVE | -39.6 | -40.6 | -27.5 | 3018.7 | 0.35 | 527 | 0.09 | WEAK |
| London | M7 | tm30 | neighbour | 19.0 | 1.2 | -14.1 | 2314.0 | 0.37 | 622 | 0.84 | WEAK |
| London | M7 | tm45 | neighbour | 19.1 | -4.2 | -11.7 | 2066.1 | 0.41 | 565 | 0.84 | WEAK |
| London | M7 | tm120 | neighbour | -62.6 | -22.3 | -29.8 | 2972.8 | 0.42 | 388 | 0.03 | WEAK |
| London | M7 | tm180 | neighbour | 2.4 | -15.6 | -18.7 | 2143.6 | 0.41 | 316 | 0.61 | WEAK |
| London | U7 | tm600 | LIVE | -10.7 | -43.5 | -5.5 | 798.5 | 0.44 | 131 | 0.33 | WEAK |
| London | U7 | tm300 | neighbour | -68.4 | -111.4 | -14.2 | 1004.3 | 0.41 | 233 | 0.03 | WEAK |
| London | U7 | tm420 | neighbour | 13.8 | -18.8 | -3.0 | 756.1 | 0.52 | 178 | 0.78 | WEAK |
| London | U7 | tm780 | neighbour | 13.4 | 9.9 | -1.3 | 643.7 | 0.53 | 96 | 0.78 | WEAK |
| London | U7 | tm900 | neighbour | -16.3 | -16.5 | -8.7 | 943.2 | 0.47 | 86 | 0.26 | WEAK |
| London | P7 | tm60 | LIVE | 65.6 | 48.7 | -7.1 | 2273.6 | 0.40 | 545 | 0.99 | WEAK |
| London | P7 | tm30 | neighbour | 74.2 | 118.0 | -6.1 | 2442.4 | 0.40 | 673 | 0.99 | WEAK |
| London | P7 | tm45 | neighbour | 78.7 | 89.4 | 0.4 | 1932.2 | 0.48 | 608 | 0.99 | WEAK |
| London | P7 | tm120 | neighbour | 37.9 | 1.4 | 6.5 | 873.0 | 0.52 | 445 | 0.94 | WEAK |
| London | P7 | tm180 | neighbour | 26.7 | 28.5 | 3.7 | 897.9 | 0.47 | 378 | 0.89 | WEAK |
| London | H7 | tm60 | LIVE | 2.9 | 23.9 | 2.8 | 372.3 | 0.53 | 121 | 0.62 |  |
| London | H7 | tm30 | neighbour | 0.6 | 23.9 | 2.5 | 357.5 | 0.52 | 122 | 0.57 |  |
| London | H7 | tm45 | neighbour | -14.1 | 8.4 | 3.1 | 362.4 | 0.52 | 130 | 0.28 |  |
| London | H7 | tm120 | neighbour | 3.2 | 25.6 | 4.9 | 378.8 | 0.49 | 128 | 0.62 |  |
| London | H7 | tm180 | neighbour | 0.7 | 28.9 | -0.9 | 584.4 | 0.53 | 81 | 0.57 |  |
| London | A7 | tm60 | LIVE | 14.3 | 18.2 | -6.1 | 830.6 | 0.43 | 326 | 0.79 |  |
| London | A7 | tm30 | neighbour | -23.7 | -11.2 | -4.8 | 641.2 | 0.46 | 394 | 0.19 |  |
| London | A7 | tm45 | neighbour | -26.3 | -19.0 | -8.6 | 786.3 | 0.46 | 362 | 0.17 |  |
| London | A7 | tm120 | neighbour | 18.1 | 25.1 | 5.9 | 324.1 | 0.54 | 190 | 0.83 |  |
| London | A7 | tm180 | neighbour | 12.1 | -7.9 | 6.2 | 280.0 | 0.52 | 185 | 0.76 |  |
| NYAM | K7 | tm180 | LIVE | -75.5 | -76.7 | -13.6 | 2327.5 | 0.49 | 509 | 0.07 | WEAK |
| NYAM | K7 | tm60 | neighbour | -40.6 | -106.5 | -10.8 | 1575.2 | 0.44 | 915 | 0.19 | WEAK |
| NYAM | K7 | tm120 | neighbour | -30.0 | -123.0 | -10.5 | 1468.1 | 0.49 | 643 | 0.26 | WEAK |
| NYAM | K7 | tm240 | neighbour | -79.8 | -92.5 | -9.8 | 1102.8 | 0.47 | 407 | 0.06 | WEAK |
| NYAM | K7 | tm300 | neighbour | 15.3 | 65.7 | 15.3 | 614.4 | 0.56 | 353 | 0.77 | WEAK |
| NYAM | M7 | tm60 | LIVE | -8.9 | -62.9 | 8.8 | 799.6 | 0.49 | 469 | 0.45 | WEAK |
| NYAM | M7 | tm30 | neighbour | -80.7 | -67.0 | -11.3 | 1320.0 | 0.48 | 691 | 0.06 | WEAK |
| NYAM | M7 | tm45 | neighbour | -56.7 | -96.2 | 4.9 | 873.5 | 0.57 | 550 | 0.12 | WEAK |
| NYAM | M7 | tm120 | neighbour | -59.2 | -52.4 | -4.9 | 928.0 | 0.48 | 350 | 0.11 | WEAK |
| NYAM | M7 | tm180 | neighbour | -7.9 | 23.6 | 3.6 | 686.7 | 0.46 | 295 | 0.46 | WEAK |
| NYAM | U7 | tm600 | LIVE | -11.4 | 7.0 | 9.9 | 250.3 | 0.52 | 80 | 0.42 |  |
| NYAM | U7 | tm300 | neighbour | -11.9 | -0.8 | 17.6 | 278.5 | 0.52 | 146 | 0.42 |  |
| NYAM | U7 | tm420 | neighbour | -0.2 | 29.1 | 12.1 | 359.1 | 0.58 | 117 | 0.57 |  |
| NYAM | U7 | tm780 | neighbour | 7.6 | -23.3 | 4.7 | 450.9 | 0.48 | 83 | 0.69 |  |
| NYAM | U7 | tm900 | neighbour | -8.3 | -13.3 | 6.2 | 425.8 | 0.51 | 72 | 0.46 |  |
| NYAM | P7 | tm60 | LIVE | -60.7 | -138.1 | -12.1 | 1779.0 | 0.52 | 524 | 0.11 | WEAK |
| NYAM | P7 | tm30 | neighbour | -114.1 | -109.0 | 6.3 | 1239.6 | 0.56 | 735 | 0.02 | WEAK |
| NYAM | P7 | tm45 | neighbour | -84.3 | -131.4 | -3.6 | 1258.5 | 0.52 | 602 | 0.05 | WEAK |
| NYAM | P7 | tm120 | neighbour | -83.3 | -108.9 | -8.8 | 1172.0 | 0.47 | 360 | 0.05 | WEAK |
| NYAM | P7 | tm180 | neighbour | -58.3 | -110.6 | -12.9 | 1064.8 | 0.51 | 297 | 0.11 | WEAK |
| NYAM | H7 | tm60 | LIVE | 28.8 | 20.1 | 6.1 | 506.0 | 0.48 | 86 | 0.85 | WEAK |
| NYAM | H7 | tm30 | neighbour | 31.1 | 29.4 | 6.0 | 514.6 | 0.49 | 87 | 0.87 | WEAK |
| NYAM | H7 | tm45 | neighbour | 13.9 | 13.9 | -3.7 | 932.6 | 0.51 | 87 | 0.75 | WEAK |
| NYAM | H7 | tm120 | neighbour | 32.4 | 23.7 | 9.9 | 457.8 | 0.51 | 80 | 0.87 | WEAK |
| NYAM | H7 | tm180 | neighbour | 1.7 | 43.8 | 3.6 | 360.5 | 0.49 | 76 | 0.62 | WEAK |
| NYAM | A7 | tm60 | LIVE | -17.2 | 3.9 | -1.6 | 946.9 | 0.46 | 241 | 0.36 |  |
| NYAM | A7 | tm30 | neighbour | -52.8 | -39.6 | -10.3 | 971.6 | 0.49 | 382 | 0.13 |  |
| NYAM | A7 | tm45 | neighbour | -39.4 | -34.4 | -12.0 | 1445.4 | 0.49 | 299 | 0.20 |  |
| NYAM | A7 | tm120 | neighbour | 16.1 | 37.4 | 2.8 | 451.4 | 0.38 | 116 | 0.77 |  |
| NYAM | A7 | tm180 | neighbour | 11.4 | 8.0 | -0.0 | 509.3 | 0.47 | 85 | 0.73 |  |
| NYAM | O7 | tm60 | LIVE | 15.1 | 12.8 | 16.7 | 224.3 | 0.52 | 61 | 0.76 |  |
| NYAM | O7 | tm30 | neighbour | 8.0 | 17.4 | 16.2 | 173.8 | 0.51 | 64 | 0.70 |  |
| NYAM | O7 | tm45 | neighbour | 15.0 | 8.2 | 17.0 | 147.8 | 0.53 | 63 | 0.76 |  |
| NYAM | O7 | tm120 | neighbour | -14.7 | -19.3 | 9.2 | 236.5 | 0.47 | 44 | 0.39 |  |
| NYAM | O7 | tm180 | neighbour | -19.1 | -0.4 | -2.2 | 446.7 | 0.36 | 30 | 0.35 |  |
| NYPM | K7 | tm180 | LIVE | -22.5 | -53.2 | -4.6 | 1319.7 | 0.49 | 476 | 0.25 | WEAK |
| NYPM | K7 | tm60 | neighbour | -75.2 | -104.7 | -30.9 | 2334.8 | 0.44 | 710 | 0.04 | WEAK |
| NYPM | K7 | tm120 | neighbour | 30.2 | -57.2 | 10.2 | 977.1 | 0.59 | 545 | 0.83 | WEAK |
| NYPM | K7 | tm240 | neighbour | -31.7 | -33.9 | -20.3 | 2013.8 | 0.52 | 404 | 0.18 | WEAK |
| NYPM | K7 | tm300 | neighbour | -59.0 | -94.6 | -28.9 | 2031.6 | 0.42 | 345 | 0.07 | WEAK |
| NYPM | M7 | tm60 | LIVE | -36.8 | -112.7 | -1.0 | 758.8 | 0.54 | 410 | 0.15 |  |
| NYPM | M7 | tm30 | neighbour | -24.1 | -0.2 | -18.6 | 1872.2 | 0.41 | 561 | 0.23 |  |
| NYPM | M7 | tm45 | neighbour | -16.4 | -50.4 | -16.0 | 2237.2 | 0.46 | 485 | 0.30 |  |
| NYPM | M7 | tm120 | neighbour | 22.5 | 16.8 | -2.3 | 871.2 | 0.52 | 254 | 0.78 |  |
| NYPM | M7 | tm180 | neighbour | -32.0 | -25.8 | -9.6 | 889.0 | 0.48 | 195 | 0.18 |  |
| NYPM | U7 | tm600 | LIVE | 4.8 | 17.0 | 0.1 | 545.2 | 0.46 | 39 | 0.61 |  |
| NYPM | U7 | tm300 | neighbour | -12.4 | -31.6 | -0.9 | 607.1 | 0.44 | 116 | 0.33 |  |
| NYPM | U7 | tm420 | neighbour | 10.4 | 17.1 | -2.2 | 833.3 | 0.48 | 67 | 0.68 |  |
| NYPM | U7 | tm780 | neighbour | -19.1 | -8.4 | -0.7 | 469.3 | 0.46 | 33 | 0.27 |  |
| NYPM | U7 | tm900 | neighbour | -12.1 | -14.3 | -6.2 | 692.8 | 0.33 | 26 | 0.34 |  |
| NYPM | P7 | tm60 | LIVE | -35.9 | -97.6 | -18.4 | 3000.2 | 0.56 | 449 | 0.16 |  |
| NYPM | P7 | tm30 | neighbour | -58.7 | -112.1 | -20.5 | 1985.4 | 0.48 | 579 | 0.07 |  |
| NYPM | P7 | tm45 | neighbour | -44.7 | -54.7 | -3.1 | 902.4 | 0.59 | 514 | 0.12 |  |
| NYPM | P7 | tm120 | neighbour | -23.9 | -61.9 | -4.2 | 1017.5 | 0.48 | 334 | 0.23 |  |
| NYPM | P7 | tm180 | neighbour | -38.7 | -76.0 | -17.9 | 1375.5 | 0.49 | 251 | 0.14 |  |
| NYPM | H7 | tm60 | LIVE | -20.1 | -38.4 | -5.7 | 682.5 | 0.47 | 86 | 0.26 |  |
| NYPM | H7 | tm30 | neighbour | -20.1 | -38.4 | -6.4 | 719.8 | 0.47 | 86 | 0.26 |  |
| NYPM | H7 | tm45 | neighbour | -0.5 | -7.8 | -4.5 | 734.8 | 0.44 | 86 | 0.50 |  |
| NYPM | H7 | tm120 | neighbour | -16.8 | -8.0 | -7.7 | 849.5 | 0.46 | 85 | 0.29 |  |
| NYPM | H7 | tm180 | neighbour | 4.4 | -0.1 | -7.5 | 1241.3 | 0.48 | 54 | 0.60 |  |
| NYPM | A7 | tm60 | LIVE | -32.5 | -34.7 | -22.7 | 2732.8 | 0.46 | 199 | 0.18 |  |
| NYPM | A7 | tm30 | neighbour | -37.0 | -44.4 | -15.0 | 1771.1 | 0.48 | 238 | 0.15 |  |
| NYPM | A7 | tm45 | neighbour | -47.2 | -63.9 | -17.9 | 1674.2 | 0.47 | 225 | 0.11 |  |
| NYPM | A7 | tm120 | neighbour | -14.8 | -5.5 | -13.2 | 1971.7 | 0.49 | 133 | 0.31 |  |
| NYPM | A7 | tm180 | neighbour | 3.2 | 34.3 | -3.2 | 962.2 | 0.51 | 118 | 0.58 |  |

## Which weak cell each session top cell would replace (naked screen: top cell trailing-26w pts/wk vs the weak book baseline; replace only if better AND neighbour-agreed AND excess over null; verdict = engine row)
- London: top cell urenko_10 momentum.momentum_stoch.zone_break_native asym15u/30u L6M 250.5 pts/wk vs weak baselines K7 -52.7; M7 -39.6; U7 -10.7; P7 65.6
- NYAM: top cell pnf_5 book.book_cancel.ratio_follow asym20u/10u L6M 368.6 pts/wk vs weak baselines K7 -75.5; M7 -8.9; P7 -60.7; H7 28.8
- NYPM: top cell time_m_1 book.book_cancel.canc_follow sym8u L6M 283.3 pts/wk vs weak baselines K7 -22.5
## LEVEL triggers per session (supply/demand first, then Fibonacci, pivots, swing S/R, level stack, others): best cell per (module, variant) over all bar rows / parameters / brackets, last 26 weeks, >= 30 trades, in-sample pick: a LEAD needs the candidates-table nulls
### London (level modules)
| module | variant (entry type / definition) | best bar row | params | bracket / side | trades L6M | L6M pts | 2023 | 2024 | 2025 | 2026 | pass | bar rows with data |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| sd5 | break | urenko_56 | {"n": 1, "F": 2} | sym8u / both | 32 | 694 | -279 | -907 | 16 | 278 | 2 | 360 |
| sd5 | break_native | urenko_56 | {"n": 1, "F": 2} | sym8u / both | 32 | 694 | -279 | -907 | 16 | 278 | 2 | 360 |
| sd5 | reject | entropy_B200 | {"F": 0, "D": 15, "tol": 0.0} | sym15u / both | 33 | 900 | -59 | -353 | -551 | 1202 | 1 | 360 |
| sd5 | reject_flow | time_s_20 | {"F": 2, "D": 15} | sym15u / both | 32 | 659 | 82 | 156 | -196 | 765 | 1 | 360 |
| sd5 | reject_flow_native | time_s_20 | {"F": 2, "D": 15} | sym15u / both | 32 | 659 | 82 | 156 | -196 | 765 | 1 | 360 |
| sd5 | reject_native | mrenko_14 | {"F": 2, "D": 15, "tol": 0.5} | asym10u/20u / both | 40 | 1014 | 209 | 45 | -119 | 1147 | 2 | 360 |
| sdx15 | break | kagi_80 | {"d": "A", "F": 9, "n": 1} | sym15u / both | 140 | 2579 | 645 | -535 | -454 | 2325 | 1 | 361 |
| sdx15 | lim_mid | swing_pct_12 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 225 | 2295 | 526 | -206 | -1801 | 916 | 1 | 361 |
| sdx15 | lim_prox | swing_pct_12 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 230 | 2391 | 129 | -344 | -452 | 1089 | 1 | 361 |
| sdx15 | rej | rngor_B130 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 390 | 1972 | -86 | -424 | 1241 | 1767 | 1 | 361 |
| sdx15 | rej_flow | sessrng_B030 | {"d": "A", "F": 0} | sym15u / both | 59 | 1752 | 25 | -408 | -911 | 1172 | 1 | 361 |
| sdx15 | rej_native | vrb_700 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 460 | 2407 | 914 | -42 | -1257 | 1411 | 1 | 361 |
| sdx15 | rej_zone | vrb_700 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 460 | 2407 | 914 | -42 | -1257 | 1411 | 1 | 361 |
| sdx15 | retest | kagi_80 | {"d": "A", "M": 6, "tol": 0.5} | sym15u / both | 73 | 1895 | -252 | -737 | -146 | 1593 | 1 | 361 |
| sdx3 | break | vnorm_150 | {"d": "A", "F": 9, "n": 1} | sym15u / both | 209 | 3117 | 98 | -196 | -24 | 3447 | 1 | 361 |
| sdx3 | lim_mid | kagi_10 | {"d": "A", "F": 0, "tgt": "opp"} | sym15u / both | 276 | 3690 | 400 | 1269 | -2651 | 4082 | 1 | 361 |
| sdx3 | lim_prox | rngor_B130 | {"d": "A", "F": 0, "tgt": "opp"} | sym15u / both | 269 | 3865 | 19 | 362 | -948 | 5901 | 1 | 361 |
| sdx3 | rej | vrb_240 | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 293 | 2490 | 568 | 801 | -2604 | 2253 | 1 | 361 |
| sdx3 | rej_flow | vib_2000 | {"d": "A", "F": 0} | sym15u / both | 185 | 1480 | 1193 | -1298 | -1838 | 2162 | 1 | 361 |
| sdx3 | rej_native | kagi_10 | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 245 | 3620 | 859 | 1354 | 441 | 3653 | 1 | 361 |
| sdx3 | rej_zone | vrb_700 | {"d": "A", "F": 0, "tgt": "opp"} | sym15u / both | 219 | 3956 | 1228 | 1976 | -779 | 5574 | 1 | 361 |
| sdx3 | retest | sessrng_B080 | {"d": "A", "M": 6, "tol": 0.5} | sym15u / both | 168 | 2520 | -702 | 36 | -2009 | 3162 | 1 | 361 |
| sdx30 | break | kagi_112 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 75 | 1445 | 411 | -743 | -552 | 1630 | 1 | 361 |
| sdx30 | lim_mid | swing_pct_8 | {"d": "A", "F": 0, "tgt": "opp"} | sym15u / both | 122 | 2295 | -541 | 457 | 1326 | 2249 | 1 | 361 |
| sdx30 | lim_prox | swing_atr_0.6 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 210 | 3905 | -417 | 886 | 2588 | 2684 | 1 | 361 |
| sdx30 | rej | tpo_30m | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 70 | 1381 | 736 | -454 | -0 | 833 | 1 | 361 |
| sdx30 | rej_flow | rv_12_8 | {"d": "E", "F": 9} | plain60/60 / both | 79 | 848 | -593 | -181 | 375 | 993 | 1 | 361 |
| sdx30 | rej_native | vfp_t5m | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 123 | 1886 | 872 | -405 | 317 | 1591 | 1 | 361 |
| sdx30 | rej_zone | time_m_45 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 130 | 2103 | -471 | -5 | -430 | 2659 | 1 | 361 |
| sdx30 | retest | kagi_80 | {"d": "A", "M": 6, "tol": 0.5} | sym15u / both | 30 | 255 | -23 | 87 | -248 | -102 | 1 | 361 |
| sdx5 | break | sessrng_B050 | {"d": "A", "F": 9, "n": 1} | sym15u / both | 203 | 4421 | -905 | -450 | 482 | 2419 | 1 | 361 |
| sdx5 | lim_mid | kagi_80 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 214 | 2364 | 118 | 1141 | -997 | 2486 | 1 | 361 |
| sdx5 | lim_prox | vrb_400 | {"d": "A", "F": 0, "tgt": "opp"} | plain60/60 / both | 584 | 2703 | -466 | -813 | 2051 | 3816 | 1 | 361 |
| sdx5 | rej | vrb_700 | {"d": "B", "F": 9, "tol": 0.5} | plain60/60 / both | 216 | 2671 | -193 | -1603 | 1240 | 2253 | 1 | 361 |
| sdx5 | rej_flow | vfp_vol1000 | {"d": "A", "F": 0} | sym15u / both | 115 | 2098 | 859 | 978 | 26 | 1907 | 1 | 361 |
| sdx5 | rej_native | tsf_5_400 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 165 | 2227 | -549 | 758 | 1107 | 1438 | 1 | 361 |
| sdx5 | rej_zone | tsf_5_400 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 165 | 2227 | -549 | 758 | 1107 | 1438 | 1 | 361 |
| sdx5 | retest | kagi_20 | {"d": "A", "M": 6, "tol": 0.5} | sym15u / both | 156 | 3004 | -581 | -1198 | -562 | 1728 | 1 | 361 |
| sdx60 | break | swing_atr_0.6 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 34 | 1368 | -315 | -138 | -116 | 1874 | 1 | 361 |
| sdx60 | lim_mid | kagi_56 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 162 | 2417 | -215 | 125 | -1666 | 2534 | 1 | 361 |
| sdx60 | lim_prox | tsf_10_400 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 91 | 1950 | 215 | -941 | 416 | 2107 | 1 | 361 |
| sdx60 | rej | tsf_2_2000 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / long | 41 | 1175 | -119 | 260 | 408 | 1212 | 1 | 361 |
| sdx60 | rej_flow | mom_40 | {"d": "E", "F": 9} | sym15u / both | 47 | 940 | 64 | -332 | -304 | 922 | 1 | 361 |
| sdx60 | rej_native | vnorm_150 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / long | 57 | 1273 | -150 | 571 | 127 | 787 | 1 | 361 |
| sdx60 | rej_zone | pnf_20 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 62 | 2668 | -308 | -306 | -20 | 2502 | 2 | 361 |
| sdx_renko28 | break | kagi_112 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 144 | 2263 | -119 | -618 | -1891 | 1174 | 1 | 361 |
| sdx_renko28 | lim_mid | tpo_30m | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 269 | 3664 | -871 | 1371 | -394 | 2778 | 1 | 361 |
| sdx_renko28 | lim_prox | kagi_112 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 156 | 3623 | -359 | -657 | -693 | 3375 | 1 | 361 |
| sdx_renko28 | rej | vrb_400 | {"d": "B", "F": 0, "tol": 0.5} | plain60/60 / both | 104 | 1060 | -479 | 152 | 1216 | 187 | 1 | 361 |
| sdx_renko28 | rej_flow | vfp_rng40 | {"d": "E", "F": 0} | sym15u / short | 66 | 932 | 336 | 342 | -61 | 1096 | 1 | 361 |
| sdx_renko28 | rej_native | tib_25000 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 232 | 2001 | 692 | -362 | -10 | 2149 | 1 | 361 |
| sdx_renko28 | rej_zone | vnorm_40 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 169 | 2921 | -147 | -117 | 1565 | 3866 | 1 | 361 |
| sdx_renko28 | retest | swing_pct_12 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 166 | 1786 | -301 | 327 | 635 | 1549 | 1 | 361 |
| sdx_rng28 | break | lbrk_3_20 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 233 | 3527 | 904 | -349 | 756 | 2289 | 1 | 361 |
| sdx_rng28 | lim_mid | swing_atr_0.6 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 240 | 3534 | -117 | 505 | 2396 | 4289 | 1 | 361 |
| sdx_rng28 | lim_prox | rngor_B200 | {"d": "E", "F": 0, "tgt": "opp"} | plain60/60 / both | 762 | 3634 | -436 | -821 | -2509 | 3179 | 1 | 361 |
| sdx_rng28 | rej | tsf_2_1200 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 200 | 1530 | 948 | -321 | -1697 | 1451 | 1 | 361 |
| sdx_rng28 | rej_flow | rngor_B200 | {"d": "E", "F": 0} | plain60/60 / both | 347 | 1385 | 1012 | -831 | -1202 | -173 | 1 | 361 |
| sdx_rng28 | rej_native | mrenko_10 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 362 | 2075 | -573 | -292 | 1394 | 3024 | 1 | 361 |
| sdx_rng28 | rej_zone | vnorm_40 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 179 | 3114 | -352 | -595 | 153 | 3357 | 1 | 361 |
| sdx_rng28 | retest | kagi_80 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 197 | 2393 | -337 | 390 | -2202 | 908 | 1 | 361 |
| sdx_vol1100 | break | trb_2000 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 176 | 2888 | 358 | -693 | 670 | 3632 | 1 | 361 |
| sdx_vol1100 | lim_mid | dol_6000 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 209 | 3784 | 896 | 457 | 888 | 4785 | 1 | 361 |
| sdx_vol1100 | lim_prox | tsf_2_100 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 261 | 3126 | -132 | -733 | -1341 | 4632 | 1 | 361 |
| sdx_vol1100 | rej | rngor_B500 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 311 | 1701 | -107 | 182 | 390 | 3719 | 1 | 361 |
| sdx_vol1100 | rej_flow | rngor_B030 | {"d": "E", "F": 9} | sym15u / both | 172 | 1970 | 44 | -427 | 2007 | 3095 | 1 | 361 |
| sdx_vol1100 | rej_native | kagi_56 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 190 | 2477 | 1072 | -510 | -2133 | 1187 | 1 | 361 |
| sdx_vol1100 | rej_zone | kagi_56 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 190 | 2477 | 1072 | -510 | -2133 | 1187 | 1 | 361 |
| sdx_vol1100 | retest | swing_pct_5 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 153 | 1926 | 778 | -1615 | 824 | 2113 | 1 | 361 |
| fib15 | break | pnf_5 | {"n": 3, "k": 0.5} | sym8u / both | 288 | 4201 | -619 | -2233 | -1116 | 4287 | 2 | 361 |
| fib15 | break_native | swing_atr_0.15 | {"n": 2, "k": 0.25} | sym15u / both | 241 | 3875 | -629 | -511 | 2215 | 4625 | 1 | 361 |
| fib15 | false_break | dchg_56 | {"M": 3, "k": 0.5} | sym15u / both | 243 | 4145 | 434 | 267 | -571 | 3261 | 1 | 361 |
| fib15 | false_break_native | dchg_56 | {"M": 1, "k": 0.0} | sym15u / both | 243 | 3977 | 403 | 295 | -878 | 3409 | 1 | 361 |
| fib15 | pullback | tsf_10_30 | {"tol": 1.0, "conf": "body"} | sym15u / both | 146 | 1994 | 210 | 313 | -1254 | 2290 | 1 | 361 |
| fib15 | pullback_native | tsf_10_30 | {"tol": 0.5, "conf": "body"} | sym15u / both | 160 | 2562 | 527 | 71 | 107 | 2897 | 1 | 361 |
| fib15 | reject | vrb_2000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 204 | 4032 | 109 | 80 | 979 | 6002 | 1 | 361 |
| fib15 | reject_native | urenko_10 | {"tol": 1.0, "conf": "close"} | asym15u/30u / both | 277 | 4378 | 246 | -820 | 694 | 6291 | 2 | 361 |
| fib15 | retest | tib_6000 | {"M": 10, "tol": 0.5} | sym15u / both | 215 | 3026 | 594 | -427 | -629 | 2938 | 1 | 361 |
| fib15 | retest_native | tib_3500 | {"M": 3, "tol": 0.0} | sym15u / both | 204 | 2963 | 937 | 328 | -1139 | 1614 | 1 | 361 |
| fib5 | break | entropy_B130 | {"n": 1, "k": 0.0} | sym15u / both | 262 | 2770 | -1307 | 1484 | -335 | 2778 | 1 | 361 |
| fib5 | break_native | trb_3500 | {"n": 2, "k": 0.25} | sym15u / both | 221 | 2984 | -125 | -737 | 2280 | 2984 | 1 | 361 |
| fib5 | false_break | dchg_80 | {"M": 2, "k": 0.5} | sym15u / both | 215 | 3386 | 719 | 315 | -1355 | 3421 | 1 | 361 |
| fib5 | false_break_native | tm1800 | {"M": 2, "k": 0.5} | sym15u / both | 232 | 3243 | 1008 | -540 | 1443 | 3077 | 1 | 361 |
| fib5 | pullback | dol_2600 | {"tol": 1.0, "conf": "body"} | sym15u / both | 169 | 2572 | -11 | -107 | 971 | 3053 | 1 | 361 |
| fib5 | pullback_native | lbrk_5_10 | {"tol": 1.0, "conf": "body"} | sym15u / both | 199 | 2218 | 689 | 627 | -142 | 2266 | 1 | 361 |
| fib5 | reject | cusum_56 | {"tol": 0.5, "conf": "body"} | sym15u / both | 229 | 3943 | -37 | -55 | 1500 | 4956 | 1 | 361 |
| fib5 | reject_native | cusum_56 | {"tol": 0.0, "conf": "close"} | sym15u / both | 231 | 3849 | -85 | 719 | -430 | 3661 | 1 | 361 |
| fib5 | retest | entropy_B320 | {"M": 10, "tol": 0.5} | sym15u / both | 262 | 3406 | 265 | 1097 | 465 | 2883 | 1 | 361 |
| fib5 | retest_native | tm2700 | {"M": 10, "tol": 0.5} | sym15u / both | 231 | 3970 | -348 | 302 | 2508 | 3180 | 1 | 361 |
| fib60 | break | urenko_10 | {"n": 2, "k": 0.0} | asym15u/30u / both | 219 | 3359 | 339 | -1093 | 322 | 3865 | 2 | 361 |
| fib60 | break_native | cusum_10 | {"n": 2, "k": 0.25} | sym15u / both | 239 | 3697 | -809 | -1703 | -422 | 3980 | 1 | 361 |
| fib60 | false_break | kagi_10 | {"M": 1, "k": 0.5} | asym10u/20u / both | 222 | 3269 | 330 | 1054 | -527 | 4521 | 2 | 361 |
| fib60 | false_break_native | swing_atr_0.25 | {"M": 2, "k": 0.5} | sym15u / both | 208 | 2893 | 639 | 1418 | -423 | 3303 | 1 | 361 |
| fib60 | pullback | tsf_25_20 | {"tol": 0.0, "conf": "close"} | sym15u / both | 64 | 1454 | -594 | -222 | 755 | 1483 | 1 | 361 |
| fib60 | pullback_native | trend_40 | {"tol": 1.0, "conf": "body"} | sym15u / both | 124 | 1824 | 223 | -126 | -1859 | -12 | 1 | 361 |
| fib60 | reject | vib_1200 | {"tol": 0.5, "conf": "body"} | plain60/60 / both | 441 | 2856 | -318 | -1663 | 309 | 2863 | 1 | 361 |
| fib60 | reject_native | dltor_B050 | {"tol": 0.5, "conf": "body"} | sym15u / both | 188 | 3256 | 434 | -472 | -3792 | 3416 | 1 | 361 |
| fib60 | retest | vsess_300 | {"M": 3, "tol": 0.0} | sym15u / both | 179 | 3386 | -443 | -174 | -2425 | 996 | 1 | 361 |
| fib60 | retest_native | dchg_80 | {"M": 10, "tol": 0.5} | sym15u / both | 170 | 3614 | -723 | 596 | -705 | 4775 | 1 | 361 |
| fibr_dev | break | tm3600 | {"n": 1, "k": 0.0} | sym15u / both | 202 | 3411 | -301 | -3018 | -885 | 3990 | 1 | 361 |
| fibr_dev | break_native | tm3600 | {"n": 1, "k": 0.0} | sym15u / both | 202 | 3411 | -252 | -3018 | -885 | 3990 | 1 | 361 |
| fibr_dev | false_break | rng_14 | {"M": 2, "k": 0.0} | plain60/60 / both | 664 | 3275 | 147 | 840 | -915 | 2372 | 2 | 361 |
| fibr_dev | false_break_native | rng_14 | {"M": 2, "k": 0.0} | plain60/60 / both | 664 | 3275 | 147 | 840 | -915 | 2372 | 2 | 361 |
| fibr_dev | reject | rng_40 | {"tol": 0.0, "conf": "close"} | sym8u / both | 238 | 3876 | -228 | 278 | 379 | 3560 | 2 | 361 |
| fibr_dev | reject_native | tm180 | {"tol": 1.0, "conf": "close"} | sym30u / both | 268 | 4128 | 954 | -593 | -59 | 4838 | 2 | 361 |
| fibr_dev | retest | vib_2000 | {"M": 10, "tol": 0.5} | plain60/60 / both | 623 | 3322 | 130 | 1241 | -198 | 2311 | 1 | 361 |
| fibr_dev | retest_native | dib_1200 | {"M": 10, "tol": 0.5} | plain60/60 / both | 651 | 4022 | 430 | 1105 | -649 | 3133 | 1 | 361 |
| fibr_ib | break | volor_B500 | {"n": 1, "k": 0.0} | sym15u / both | 99 | 1067 | -431 | 845 | 1616 | 149 | 1 | 91 |
| fibr_ib | break_native | volor_B500 | {"n": 1, "k": 0.0} | sym15u / both | 99 | 1067 | -431 | 845 | 1616 | 149 | 1 | 91 |
| fibr_ib | false_break | volor_B500 | {"M": 1, "k": 0.0} | sym15u / both | 99 | 1067 | -431 | 845 | 1563 | 149 | 1 | 91 |
| fibr_ib | false_break_native | dltor_B130 | {"M": 3, "k": 0.5} | sym15u / both | 95 | 1106 | -847 | 576 | 393 | 556 | 1 | 91 |
| fibr_ib | reject | anch_L0200_B50 | {"tol": 0.0, "conf": "close"} | sym15u / both | 45 | 742 | 532 | -814 | 411 | 633 | 1 | 91 |
| fibr_ib | reject_native | tpo_30m | {"tol": 1.0, "conf": "body"} | sym15u / both | 47 | 963 | 1255 | -152 | -897 | 648 | 1 | 91 |
| fibr_ib | retest | anch_L0200_B10 | {"M": 10, "tol": 0.5} | plain60/60 / both | 44 | 430 | -86 | -239 | 291 | 428 | 1 | 91 |
| fibr_ib | retest_native | anch_L0200_B10 | {"M": 10, "tol": 0.5} | plain60/60 / both | 52 | 491 | -44 | -256 | 352 | 478 | 1 | 91 |
| fibr_on | break | vfp_vol2500 | {"n": 1, "k": 0.0} | sym15u / both | 84 | 1874 | -164 | 425 | 630 | 910 | 1 | 91 |
| fibr_on | break_native | vfp_vol2500 | {"n": 1, "k": 0.0} | sym15u / both | 84 | 1874 | -164 | 425 | 630 | 910 | 1 | 91 |
| fibr_on | false_break | vfp_vol2500 | {"M": 3, "k": 0.5} | sym15u / both | 84 | 1874 | -171 | 614 | 670 | 1031 | 1 | 91 |
| fibr_on | false_break_native | vfp_vol2500 | {"M": 2, "k": 0.5} | sym15u / both | 77 | 2214 | -355 | 416 | 779 | 1250 | 1 | 91 |
| fibr_on | reject | anch_L0200_B10 | {"tol": 0.0, "conf": "close"} | sym15u / both | 36 | 250 | -55 | 157 | -259 | 211 | 1 | 91 |
| fibr_on | reject_native | tpo_30m | {"tol": 1.0, "conf": "body"} | sym15u / both | 49 | 936 | 789 | -652 | -597 | 848 | 1 | 91 |
| fibr_on | retest | anch_L0200_B10 | {"M": 10, "tol": 0.5} | plain60/60 / both | 36 | 504 | 55 | -170 | 165 | 149 | 1 | 91 |
| fibr_on | retest_native | anch_L0200_B10 | {"M": 10, "tol": 0.5} | plain60/60 / both | 44 | 356 | 80 | -284 | 96 | 211 | 1 | 91 |
| fibr_or | break | vfp_vol2500 | {"n": 1, "k": 0.0} | sym15u / long | 45 | 1059 | -104 | 870 | 866 | 456 | 1 | 91 |
| fibr_or | break_native | vfp_vol2500 | {"n": 1, "k": 0.0} | sym15u / long | 45 | 1059 | -104 | 870 | 866 | 456 | 1 | 91 |
| fibr_or | false_break | vfp_vol2500 | {"M": 1, "k": 0.0} | sym15u / long | 45 | 1059 | -104 | 870 | 866 | 456 | 1 | 91 |
| fibr_or | false_break_native | vfp_vol2500 | {"M": 1, "k": 0.0} | sym15u / long | 45 | 1059 | -104 | 870 | 866 | 456 | 1 | 91 |
| fibr_or | reject | tpo_30m | {"tol": 0.5, "conf": "body"} | sym15u / both | 31 | 1032 | 508 | 85 | -339 | 1621 | 1 | 91 |
| fibr_or | reject_native | tpo_30m | {"tol": 1.0, "conf": "body"} | sym15u / both | 43 | 1681 | 973 | 147 | -513 | 1666 | 1 | 91 |
| fibr_or | retest | anch_L0200_B10 | {"M": 10, "tol": 0.5} | plain60/60 / both | 41 | 416 | -13 | -330 | 136 | 203 | 1 | 91 |
| fibr_or | retest_native | anch_L0200_B10 | {"M": 6, "tol": 0.5} | plain60/60 / both | 36 | 477 | -37 | -292 | 40 | 245 | 1 | 91 |
| fibr_pd | break | tm240 | {"n": 3, "k": 0.5} | sym15u / both | 186 | 3753 | 257 | -4 | -1554 | 3468 | 1 | 361 |
| fibr_pd | break_native | tib_6000 | {"n": 3, "k": 0.5} | sym15u / both | 185 | 3419 | -502 | -354 | -1620 | 3200 | 1 | 361 |
| fibr_pd | false_break | vfp_rng16 | {"M": 1, "k": 0.0} | sym15u / both | 448 | 2964 | -383 | -233 | -993 | 1916 | 1 | 361 |
| fibr_pd | false_break_native | volor_B500 | {"M": 2, "k": 0.5} | sym15u / both | 260 | 3280 | -780 | 77 | 1451 | 2750 | 1 | 361 |
| fibr_pd | reject | time_m_5 | {"tol": 1.0, "conf": "body"} | sym15u / both | 182 | 3343 | -167 | 28 | -1101 | 2457 | 1 | 361 |
| fibr_pd | reject_native | vsess_50 | {"tol": 1.0, "conf": "close"} | sym8u / both | 238 | 4946 | 52 | 1358 | -1082 | 4614 | 2 | 361 |
| fibr_pd | retest | pasl_56 | {"M": 10, "tol": 0.0} | sym8u / both | 177 | 3458 | -444 | -145 | -1644 | 4193 | 2 | 361 |
| fibr_pd | retest_native | pasl_56 | {"M": 10, "tol": 0.0} | sym8u / both | 177 | 3458 | -444 | -145 | -1644 | 4193 | 2 | 361 |
| piv_cama | break | tm780 | {"n": 1, "k": 0.0} | sym15u / both | 201 | 3247 | -541 | -904 | -1274 | 1697 | 1 | 361 |
| piv_cama | break_native | tm780 | {"n": 1, "k": 0.0} | sym15u / both | 201 | 3247 | -541 | -904 | -1274 | 1697 | 1 | 361 |
| piv_cama | false_break | vsess_450 | {"M": 1, "k": 0.5} | sym30u / both | 220 | 3740 | -686 | -219 | -3580 | 3406 | 2 | 361 |
| piv_cama | false_break_native | vsess_450 | {"M": 1, "k": 0.5} | asym15u/30u / both | 209 | 4652 | -769 | -597 | 31 | 3222 | 2 | 361 |
| piv_cama | reject | trb_6000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 149 | 2757 | -307 | -952 | -146 | 3434 | 1 | 361 |
| piv_cama | reject_native | vnorm_150 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 577 | 4012 | -191 | -1152 | -1087 | 4672 | 1 | 361 |
| piv_cama | retest | dchg_40 | {"M": 3, "tol": 0.0} | sym15u / both | 201 | 3132 | -573 | 297 | 2088 | 1823 | 1 | 361 |
| piv_cama | retest_native | renko_20 | {"M": 3, "tol": 0.5} | asym10u/20u / both | 187 | 3306 | -823 | 102 | -483 | 2289 | 2 | 361 |
| piv_floor | break | tm600 | {"n": 3, "k": 0.5} | sym15u / both | 159 | 3362 | 14 | -442 | -2052 | 4155 | 1 | 361 |
| piv_floor | break_native | sessrng_B050 | {"n": 3, "k": 0.5} | sym15u / both | 216 | 3570 | -953 | 185 | 639 | 2916 | 1 | 361 |
| piv_floor | false_break | pasl_14 | {"M": 2, "k": 0.5} | sym15u / both | 203 | 3561 | -443 | -1227 | -389 | 4694 | 2 | 361 |
| piv_floor | false_break_native | pasl_10 | {"M": 2, "k": 0.5} | asym20u/10u / both | 196 | 3800 | -676 | -1857 | -894 | 5556 | 2 | 361 |
| piv_floor | reject | vrb_2000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 163 | 2394 | 666 | 286 | -937 | 3218 | 1 | 361 |
| piv_floor | reject_native | tm780 | {"tol": 1.0, "conf": "body"} | sym15u / both | 219 | 3389 | 177 | 449 | -550 | 3714 | 1 | 361 |
| piv_floor | retest | kagi_14 | {"M": 3, "tol": 0.0} | asym10u/20u / both | 169 | 3970 | 252 | -952 | -637 | 3561 | 2 | 361 |
| piv_floor | retest_native | kagi_14 | {"M": 3, "tol": 0.0} | asym10u/20u / both | 169 | 3970 | 252 | -952 | -637 | 3561 | 2 | 361 |
| piv_wf | break | time_m_13 | {"n": 3, "k": 0.5} | sym15u / both | 181 | 4213 | -1022 | -1316 | -385 | 3980 | 1 | 361 |
| piv_wf | break_native | pasl_14 | {"n": 2, "k": 0.5} | sym15u / both | 200 | 3595 | -50 | -327 | 1 | 3781 | 2 | 361 |
| piv_wf | false_break | entropy_B320 | {"M": 2, "k": 0.5} | sym15u / both | 246 | 3639 | -129 | 115 | -1911 | 1725 | 1 | 361 |
| piv_wf | false_break_native | entropy_B320 | {"M": 2, "k": 0.5} | sym15u / both | 243 | 3898 | -139 | 18 | -1695 | 2281 | 1 | 361 |
| piv_wf | reject | tick_2000 | {"tol": 0.0, "conf": "close"} | sym8u / both | 186 | 3393 | -160 | 815 | 1052 | 2237 | 2 | 361 |
| piv_wf | reject_native | vol_2600 | {"tol": 1.0, "conf": "close"} | sym8u / both | 233 | 3793 | 11 | 1257 | 183 | 3247 | 2 | 361 |
| piv_wf | retest | entropy_B200 | {"M": 3, "tol": 0.0} | sym15u / both | 194 | 2651 | -208 | -737 | -2974 | -25 | 1 | 361 |
| piv_wf | retest_native | tm3600 | {"M": 10, "tol": 0.5} | sym15u / both | 180 | 3612 | 618 | -634 | -723 | 4764 | 1 | 361 |
| swcluster | break | tpo_30m | {"n": 2, "k": 0.25} | sym15u / both | 59 | 1755 | 23 | 316 | -2 | 1564 | 1 | 361 |
| swcluster | break_native | time_m_1 | {"n": 1, "k": 0.5} | asym15u/30u / both | 51 | 1763 | -747 | 486 | 31 | 1800 | 2 | 361 |
| swcluster | false_break | swing_pct_20 | {"M": 2, "k": 0.0} | sym8u / both | 76 | 1820 | 75 | -944 | -585 | 1157 | 2 | 361 |
| swcluster | false_break_native | swing_pct_20 | {"M": 2, "k": 0.0} | sym8u / both | 76 | 1820 | 75 | -944 | -585 | 1157 | 2 | 361 |
| swcluster | reject | vol_1100 | {"tol": 1.0, "conf": "body"} | sym8u / both | 49 | 1735 | -451 | -219 | -223 | 1906 | 2 | 361 |
| swcluster | reject_native | tm3600 | {"tol": 1.0, "conf": "body"} | sym15u / both | 75 | 2174 | -228 | -430 | -145 | 2452 | 1 | 361 |
| swcluster | retest | vfp_vol1000 | {"M": 6, "tol": 0.5} | sym15u / both | 39 | 1668 | 261 | -71 | -578 | 1803 | 1 | 361 |
| swcluster | retest_native | dltor_B050 | {"M": 10, "tol": 0.5} | sym15u / both | 51 | 1708 | 238 | 94 | -774 | 1926 | 1 | 361 |
| swsr15 | break | tm180 | {"n": 2, "k": 0.25} | sym15u / both | 236 | 3948 | -36 | -443 | 1132 | 5269 | 1 | 361 |
| swsr15 | break_native | sessrng_B200 | {"n": 3, "k": 0.5} | sym15u / both | 250 | 3789 | -863 | 393 | 182 | 4067 | 1 | 361 |
| swsr15 | false_break | tm1800 | {"M": 3, "k": 0.5} | sym15u / both | 224 | 2590 | 871 | -57 | 1236 | 4286 | 1 | 361 |
| swsr15 | false_break_native | swing_atr_0.9 | {"M": 1, "k": 0.5} | sym8u / both | 206 | 2945 | -263 | -371 | -1469 | 2253 | 2 | 361 |
| swsr15 | reject | dlt_150 | {"tol": 0.0, "conf": "close"} | sym15u / both | 190 | 3961 | -158 | 603 | -157 | 6111 | 1 | 361 |
| swsr15 | reject_native | cdr_160 | {"tol": 1.0, "conf": "body"} | sym15u / both | 236 | 4580 | 111 | 166 | -1960 | 5125 | 1 | 361 |
| swsr15 | retest | time_m_4 | {"M": 10, "tol": 0.5} | sym15u / both | 207 | 3437 | 341 | -341 | -609 | 2002 | 1 | 361 |
| swsr15 | retest_native | cusum_56 | {"M": 10, "tol": 0.5} | sym15u / both | 224 | 3304 | -601 | -765 | 1414 | 2444 | 1 | 361 |
| swsr5 | break | tm1800 | {"n": 3, "k": 0.5} | sym15u / both | 202 | 3957 | -250 | -300 | -1697 | 2972 | 1 | 361 |
| swsr5 | break_native | pasl_14 | {"n": 3, "k": 0.5} | asym10u/20u / both | 238 | 3201 | -72 | -1037 | -1784 | 3184 | 2 | 361 |
| swsr5 | false_break | rng_10 | {"M": 2, "k": 0.0} | asym20u/10u / both | 436 | 2677 | 83 | -1203 | -1141 | 1317 | 2 | 361 |
| swsr5 | false_break_native | swing_atr_0.9 | {"M": 1, "k": 0.5} | sym8u / both | 218 | 2940 | -352 | 441 | -1195 | 4298 | 2 | 361 |
| swsr5 | reject | vnorm_700 | {"tol": 0.0, "conf": "close"} | plain60/60 / both | 609 | 2674 | 459 | -255 | 90 | 3729 | 1 | 361 |
| swsr5 | reject_native | vib_15000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 232 | 3646 | 239 | 1058 | 2008 | 3609 | 1 | 361 |
| swsr5 | retest | tib_1200 | {"M": 3, "tol": 0.0} | plain60/60 / both | 550 | 3553 | 1346 | -972 | -590 | 3478 | 1 | 361 |
| swsr5 | retest_native | tib_1200 | {"M": 3, "tol": 0.0} | plain60/60 / both | 550 | 3553 | 1346 | -972 | -590 | 3478 | 1 | 361 |
| swsr60 | break | tm1200 | {"n": 3, "k": 0.5} | sym15u / both | 155 | 3042 | -320 | -1598 | -700 | 3353 | 1 | 361 |
| swsr60 | break_native | entropy_B030 | {"n": 2, "k": 0.25} | sym15u / both | 189 | 2885 | -1387 | -586 | 2620 | 2510 | 1 | 361 |
| swsr60 | false_break | tm1800 | {"M": 3, "k": 0.5} | sym15u / both | 147 | 2707 | 194 | -307 | -200 | 4178 | 1 | 361 |
| swsr60 | false_break_native | vsess_450 | {"M": 1, "k": 0.5} | asym10u/20u / both | 180 | 2996 | 50 | -1605 | 94 | 4389 | 2 | 361 |
| swsr60 | reject | vib_15000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 138 | 2627 | -204 | -1067 | 651 | 1457 | 1 | 361 |
| swsr60 | reject_native | vol_500 | {"tol": 0.5, "conf": "body"} | asym10u/20u / both | 191 | 3184 | -1017 | -2263 | 1121 | 2705 | 2 | 361 |
| swsr60 | retest | vsess_450 | {"M": 3, "tol": 0.0} | asym15u/30u / both | 151 | 2388 | 405 | -814 | 39 | 4111 | 2 | 361 |
| swsr60 | retest_native | swing_atr_0.6 | {"M": 10, "tol": 0.5} | sym15u / both | 196 | 2660 | -428 | 211 | -803 | 3281 | 1 | 361 |
| stack | break | swing_pct_5 | {"k": 3, "cw": 1.0} | sym15u / both | 146 | 3658 | 150 | 1374 | -1383 | 2692 | 1 | 361 |
| stack | break_native | dib_3500 | {"k": 2, "cw": 1.0} | plain60/60 / both | 573 | 3719 | 485 | -1377 | 2323 | 4201 | 2 | 361 |
| stack | reject | urenko_28 | {"k": 2, "cw": 2.0} | sym8u / both | 173 | 3206 | 785 | 399 | 25 | 3385 | 2 | 361 |
| stack | reject_native | rngor_B050 | {"k": 3, "cw": 1.0} | sym15u / both | 243 | 4621 | 305 | 261 | 353 | 4855 | 1 | 361 |
| book_walls | break | dib_700 | {"n": 1, "k": 0.0} | sym15u / both | 50 | 1289 | -272 | -1504 | -9 | 988 | 1 | 357 |
| book_walls | break_native | vsess_450 | {"n": 1, "k": 0.5} | plain60/60 / both | 58 | 1392 | -147 | -714 | 639 | 1742 | 2 | 357 |
| book_walls | false_break | swing_atr_0.1 | {"M": 1, "k": 0.0} | asym15u/30u / both | 32 | 894 | 868 | -1852 | 65 | 1184 | 2 | 357 |
| book_walls | false_break_native | tm10 | {"M": 3, "k": 0.5} | plain60/60 / both | 56 | 1019 | -536 | -1198 | -714 | 848 | 1 | 357 |
| book_walls | reject | dib_240 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 77 | 1348 | -552 | -1085 | 294 | 1099 | 1 | 357 |
| book_walls | reject_native | volor_B320 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 68 | 1320 | 743 | -827 | -593 | 1228 | 1 | 357 |
| book_walls | retest | tib_240 | {"M": 10, "tol": 0.5} | plain60/60 / both | 46 | 978 | -549 | -37 | -855 | 476 | 1 | 357 |
| book_walls | retest_native | vsess_600 | {"M": 3, "tol": 0.5} | sym15u / both | 31 | 948 | -210 | -159 | 387 | 775 | 2 | 357 |
| book_walls_loose | break | tm60 | {"n": 1, "k": 0.5} | asym20u/10u / both | 183 | 3236 | -198 | -2781 | -228 | 2860 | 2 | 359 |
| book_walls_loose | break_native | tm60 | {"n": 1, "k": 0.25} | asym20u/10u / both | 183 | 3094 | -1657 | -1003 | -262 | 2925 | 2 | 359 |
| book_walls_loose | false_break | time_s_5 | {"M": 1, "k": 0.0} | plain60/60 / both | 255 | 1836 | -1493 | 606 | -1053 | 1533 | 1 | 359 |
| book_walls_loose | false_break_native | time_s_5 | {"M": 1, "k": 0.0} | plain60/60 / both | 255 | 1836 | -1493 | 606 | -1053 | 1533 | 1 | 359 |
| book_walls_loose | reject | vib_400 | {"tol": 0.5, "conf": "body"} | sym15u / both | 182 | 4393 | -631 | 670 | -1174 | 4438 | 1 | 359 |
| book_walls_loose | reject_native | vib_400 | {"tol": 1.0, "conf": "body"} | sym15u / both | 222 | 4062 | -115 | 655 | -1969 | 4447 | 1 | 359 |
| book_walls_loose | retest | dib_400 | {"M": 10, "tol": 0.5} | sym15u / both | 151 | 3593 | 15 | -764 | -863 | 4117 | 1 | 359 |
| book_walls_loose | retest_native | dib_400 | {"M": 10, "tol": 0.5} | sym15u / both | 150 | 3442 | -152 | -1165 | 168 | 4113 | 1 | 359 |
| channel | break | urenko_20 | {"n": 2, "k": 0.5} | sym15u / both | 252 | 3809 | -719 | -923 | 1234 | 5553 | 2 | 361 |
| channel | break_native | tib_3500 | {"n": 2, "k": 0.25} | sym15u / both | 242 | 4938 | 1342 | 691 | -1153 | 4270 | 1 | 361 |
| channel | false_break | dchg_112 | {"M": 1, "k": 0.0} | sym15u / both | 172 | 2912 | -145 | -287 | -2232 | 2997 | 1 | 361 |
| channel | false_break_native | dchg_80 | {"M": 2, "k": 0.5} | sym15u / both | 201 | 3347 | 377 | 1744 | 1107 | 4645 | 1 | 361 |
| channel | reject | drb_400 | {"tol": 1.0, "conf": "close"} | sym8u / both | 339 | 4166 | -730 | -2386 | -1372 | 5930 | 2 | 361 |
| channel | reject_native | drb_700 | {"tol": 1.0, "conf": "body"} | sym15u / both | 265 | 5291 | -476 | 768 | 36 | 3512 | 1 | 361 |
| channel | retest | drb_400 | {"M": 3, "tol": 0.5} | asym20u/10u / both | 245 | 4178 | 410 | 1020 | -639 | 2593 | 2 | 361 |
| channel | retest_native | tsf_5_50 | {"M": 10, "tol": 0.5} | sym15u / both | 244 | 3901 | 166 | 463 | -554 | 4061 | 1 | 361 |
| fvg15 | break | pasl_10 | {"n": 2, "k": 0.25} | asym10u/20u / both | 134 | 2462 | -71 | -21 | -790 | 2381 | 2 | 361 |
| fvg15 | break_native | swing_atr_0.25 | {"n": 1, "k": 0.5} | sym8u / both | 180 | 3500 | -231 | 1292 | -686 | 3901 | 2 | 361 |
| fvg15 | false_break | tsf_2_2000 | {"M": 3, "k": 0.5} | plain60/60 / both | 119 | 1305 | 260 | 241 | 232 | 1413 | 1 | 361 |
| fvg15 | false_break_native | tib_2000 | {"M": 1, "k": 0.5} | sym30u / both | 134 | 1209 | 112 | -821 | -576 | 1107 | 2 | 361 |
| fvg15 | reject | tm45 | {"tol": 1.0, "conf": "close"} | sym15u / both | 186 | 4558 | -705 | -648 | -2527 | 6105 | 2 | 361 |
| fvg15 | reject_native | dib_6000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 163 | 5901 | -61 | -106 | 331 | 6224 | 2 | 361 |
| fvg15 | retest | tm3600 | {"M": 10, "tol": 0.5} | sym15u / both | 90 | 3210 | 507 | -733 | -913 | 3727 | 1 | 361 |
| fvg15 | retest_native | swing_atr_0.4 | {"M": 10, "tol": 0.5} | sym15u / both | 160 | 3378 | 303 | 614 | -905 | 3895 | 1 | 361 |
| fvg5 | break | pnf_10 | {"n": 1, "k": 0.25} | sym15u / both | 231 | 3643 | 664 | 630 | 132 | 3824 | 2 | 361 |
| fvg5 | break_native | pnf_10 | {"n": 1, "k": 0.0} | sym15u / both | 228 | 3565 | 411 | 793 | 1067 | 3507 | 2 | 361 |
| fvg5 | false_break | pasl_20 | {"M": 3, "k": 0.0} | sym8u / both | 186 | 3577 | 440 | -951 | 211 | 4321 | 2 | 361 |
| fvg5 | false_break_native | pasl_20 | {"M": 3, "k": 0.0} | sym8u / both | 186 | 3577 | 440 | -951 | 211 | 4321 | 2 | 361 |
| fvg5 | reject | dib_25000 | {"tol": 0.0, "conf": "close"} | plain60/60 / both | 166 | 2882 | 86 | -520 | 29 | 3642 | 1 | 361 |
| fvg5 | reject_native | rng_10 | {"tol": 1.0, "conf": "close"} | asym15u/30u / both | 285 | 3008 | 382 | -3550 | 277 | 3608 | 2 | 361 |
| fvg5 | retest | rng_10 | {"M": 6, "tol": 0.0} | sym15u / both | 275 | 2627 | -786 | 667 | -2294 | 2821 | 2 | 361 |
| fvg5 | retest_native | frenko_40 | {"M": 10, "tol": 0.5} | sym15u / both | 189 | 3090 | -276 | -1553 | 384 | 2624 | 1 | 361 |
| gaps | break | dltor_B130 | {"n": 2, "k": 0.25} | sym15u / both | 158 | 2944 | -154 | 1653 | 91 | 1981 | 1 | 361 |
| gaps | break_native | dltor_B130 | {"n": 2, "k": 0.25} | sym15u / both | 167 | 3226 | -208 | 1396 | -211 | 1755 | 1 | 361 |
| gaps | false_break | pasl_20 | {"M": 1, "k": 0.5} | sym8u / both | 123 | 2280 | 374 | -58 | -311 | 3616 | 2 | 361 |
| gaps | false_break_native | pasl_20 | {"M": 3, "k": 0.5} | sym8u / both | 120 | 2263 | 350 | -145 | 14 | 3737 | 2 | 361 |
| gaps | reject | sessrng_B050 | {"tol": 1.0, "conf": "body"} | sym15u / both | 108 | 2501 | -672 | -948 | -1438 | 2977 | 1 | 361 |
| gaps | reject_native | tm1200 | {"tol": 1.0, "conf": "body"} | sym15u / both | 135 | 3052 | 190 | 323 | -236 | 4051 | 1 | 361 |
| gaps | retest | sessrng_B500 | {"M": 3, "tol": 0.0} | sym15u / both | 97 | 2386 | 324 | -960 | -350 | 1663 | 1 | 361 |
| gaps | retest_native | dchg_40 | {"M": 10, "tol": 0.5} | sym15u / both | 100 | 2965 | -26 | 445 | -1444 | 3373 | 1 | 361 |
| mmove | break | time_s_5 | {"n": 3, "k": 0.5} | plain60/60 / both | 563 | 3454 | -202 | -98 | -363 | 3125 | 1 | 361 |
| mmove | break_native | tm240 | {"n": 3, "k": 0.5} | sym15u / both | 230 | 3345 | 1130 | -642 | 997 | 3399 | 1 | 361 |
| mmove | false_break | vib_1200 | {"M": 1, "k": 0.0} | plain60/60 / both | 637 | 3289 | 490 | -690 | -2281 | 1178 | 1 | 361 |
| mmove | false_break_native | vnorm_400 | {"M": 2, "k": 0.5} | plain60/60 / both | 577 | 3846 | -272 | -1178 | 1132 | 2802 | 1 | 361 |
| mmove | reject | rng_10 | {"tol": 1.0, "conf": "close"} | plain60/60 / both | 599 | 4025 | -915 | -1615 | -366 | 4170 | 2 | 361 |
| mmove | reject_native | rng_10 | {"tol": 0.5, "conf": "close"} | plain60/60 / both | 572 | 4441 | -1068 | -581 | -1627 | 3739 | 2 | 361 |
| mmove | retest | pnf_5 | {"M": 3, "tol": 0.5} | asym10u/20u / both | 229 | 4422 | 566 | -839 | -1285 | 5508 | 2 | 361 |
| mmove | retest_native | urenko_20 | {"M": 10, "tol": 0.0} | asym10u/20u / both | 219 | 3605 | 287 | -158 | -1618 | 2842 | 2 | 361 |
| ob15 | break | rngor_B320 | {"n": 2, "k": 0.25} | sym15u / both | 79 | 1695 | -628 | -1096 | 132 | 2278 | 1 | 361 |
| ob15 | break_native | rngor_B200 | {"n": 3, "k": 0.5} | sym15u / both | 83 | 2147 | -435 | -1057 | 762 | 1762 | 1 | 361 |
| ob15 | false_break | dib_400 | {"M": 1, "k": 0.5} | plain60/60 / both | 73 | 1333 | 197 | -244 | 865 | 1421 | 2 | 361 |
| ob15 | false_break_native | dib_400 | {"M": 1, "k": 0.5} | sym30u / both | 59 | 1576 | -66 | -302 | 1358 | 1764 | 2 | 361 |
| ob15 | reject | sessrng_B080 | {"tol": 0.5, "conf": "body"} | sym15u / both | 63 | 2223 | 620 | -603 | 451 | 2383 | 1 | 361 |
| ob15 | reject_native | sessrng_B080 | {"tol": 0.5, "conf": "body"} | sym15u / both | 76 | 1939 | 458 | -656 | -148 | 1849 | 1 | 361 |
| ob15 | retest | vsess_450 | {"M": 6, "tol": 0.0} | sym8u / both | 67 | 1362 | -216 | -261 | -579 | 1336 | 2 | 361 |
| ob15 | retest_native | vsess_450 | {"M": 6, "tol": 0.0} | sym8u / both | 67 | 1362 | -216 | -261 | -579 | 1336 | 2 | 361 |
| ob5 | break | entropy_B200 | {"n": 1, "k": 0.0} | sym15u / both | 145 | 2754 | 121 | 567 | 1696 | 1088 | 1 | 361 |
| ob5 | break_native | entropy_B200 | {"n": 1, "k": 0.0} | sym15u / both | 145 | 2754 | 121 | 567 | 1696 | 1088 | 1 | 361 |
| ob5 | false_break | entropy_B200 | {"M": 3, "k": 0.5} | sym15u / both | 145 | 2646 | -81 | -307 | 1857 | 1139 | 1 | 361 |
| ob5 | false_break_native | entropy_B200 | {"M": 1, "k": 0.0} | sym15u / both | 145 | 2582 | 537 | 358 | 2113 | 1170 | 1 | 361 |
| ob5 | reject | renko_14 | {"tol": 1.0, "conf": "body"} | asym10u/20u / both | 103 | 1955 | -283 | -741 | -264 | 1763 | 2 | 361 |
| ob5 | reject_native | urenko_40 | {"tol": 0.5, "conf": "body"} | sym8u / both | 109 | 1981 | -439 | -838 | -604 | 757 | 2 | 361 |
| ob5 | retest | vib_10000 | {"M": 10, "tol": 0.5} | sym15u / both | 107 | 2918 | 474 | -691 | -688 | 2305 | 1 | 361 |
| ob5 | retest_native | mrenko_14 | {"M": 6, "tol": 0.5} | asym10u/20u / both | 113 | 2684 | -357 | -1108 | 54 | 2180 | 2 | 361 |
| open_range | break | dltor_B130 | {"n": 1, "k": 0.0} | sym15u / both | 88 | 893 | -920 | 603 | 1453 | 158 | 1 | 91 |
| open_range | break_native | dltor_B130 | {"n": 1, "k": 0.0} | sym15u / both | 88 | 893 | -920 | 603 | 1453 | 158 | 1 | 91 |
| open_range | false_break | dltor_B130 | {"M": 1, "k": 0.0} | sym15u / both | 88 | 893 | -920 | 593 | 1334 | 158 | 1 | 91 |
| open_range | false_break_native | sessrng_B030 | {"M": 3, "k": 0.5} | sym15u / both | 83 | 992 | -869 | 99 | 428 | 316 | 1 | 91 |
| open_range | reject | tpo_30m | {"tol": 0.0, "conf": "close"} | sym15u / both | 31 | 360 | 467 | 147 | -459 | 285 | 1 | 91 |
| open_range | reject_native | tpo_30m | {"tol": 1.0, "conf": "body"} | sym15u / both | 45 | 1259 | 937 | 255 | -269 | 1312 | 1 | 91 |
| open_range | retest | anch_L0200_B10 | {"M": 10, "tol": 0.5} | plain60/60 / both | 45 | 409 | -30 | -174 | 387 | 442 | 1 | 91 |
| open_range | retest_native | anch_L0200_B10 | {"M": 10, "tol": 0.5} | plain60/60 / both | 52 | 191 | -68 | -256 | 46 | 223 | 1 | 91 |
| opens | break | wrenko_14 | {"n": 1, "k": 0.25} | asym10u/20u / both | 188 | 3964 | 257 | 743 | 507 | 3189 | 2 | 361 |
| opens | break_native | renko_14 | {"n": 1, "k": 0.25} | asym20u/10u / both | 213 | 4141 | 36 | 1264 | 62 | 3545 | 2 | 361 |
| opens | false_break | pasl_20 | {"M": 1, "k": 0.0} | plain60/60 / both | 429 | 3114 | 444 | -588 | -837 | 2750 | 2 | 361 |
| opens | false_break_native | pasl_20 | {"M": 1, "k": 0.0} | plain60/60 / both | 429 | 3114 | 444 | -588 | -837 | 2750 | 2 | 361 |
| opens | reject | time_s_45 | {"tol": 0.0, "conf": "close"} | sym15u / both | 214 | 4551 | -246 | 238 | 430 | 3334 | 2 | 361 |
| opens | reject_native | time_s_45 | {"tol": 0.0, "conf": "close"} | sym15u / both | 214 | 4551 | -246 | 238 | 430 | 3334 | 2 | 361 |
| opens | retest | pasl_28 | {"M": 10, "tol": 0.5} | plain60/60 / both | 365 | 3307 | 120 | -78 | -1413 | 3961 | 2 | 361 |
| opens | retest_native | vsess_80 | {"M": 3, "tol": 0.5} | sym8u / both | 169 | 3360 | 887 | -2108 | -1120 | 1558 | 2 | 361 |
| prior_day | break | tm600 | {"n": 3, "k": 0.5} | sym15u / both | 112 | 2773 | 102 | -1087 | -1733 | 4007 | 2 | 361 |
| prior_day | break_native | time_s_45 | {"n": 3, "k": 0.0} | asym20u/10u / both | 138 | 2725 | 52 | -398 | -1585 | 1165 | 2 | 361 |
| prior_day | false_break | volor_B500 | {"M": 1, "k": 0.0} | sym15u / both | 187 | 2871 | 220 | 1502 | -275 | 2410 | 1 | 361 |
| prior_day | false_break_native | volor_B500 | {"M": 1, "k": 0.0} | sym15u / both | 187 | 2871 | 220 | 1502 | -275 | 2410 | 1 | 361 |
| prior_day | reject | tm60 | {"tol": 0.0, "conf": "body"} | sym30u / both | 104 | 2190 | -1249 | 794 | 865 | 2404 | 2 | 361 |
| prior_day | reject_native | tm240 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 281 | 2224 | 66 | -917 | -270 | 1824 | 1 | 361 |
| prior_day | retest | tm300 | {"M": 10, "tol": 0.5} | plain60/60 / both | 167 | 2609 | 12 | -329 | 707 | 2514 | 2 | 361 |
| prior_day | retest_native | dltor_B050 | {"M": 10, "tol": 0.5} | sym15u / both | 119 | 3556 | -235 | -293 | -833 | 3575 | 1 | 361 |
| profile_nodes | break | volor_B080 | {"n": 1, "k": 0.0} | sym15u / both | 173 | 3157 | -39 | -257 | -1676 | 2400 | 1 | 361 |
| profile_nodes | break_native | tm20 | {"n": 1, "k": 0.5} | sym30u / both | 165 | 3227 | -565 | 323 | -1499 | 2266 | 2 | 361 |
| profile_nodes | false_break | dltor_B500 | {"M": 2, "k": 0.5} | sym15u / both | 233 | 3215 | -266 | 424 | 785 | 2028 | 1 | 361 |
| profile_nodes | false_break_native | dltor_B500 | {"M": 2, "k": 0.5} | sym15u / both | 231 | 3337 | -127 | 59 | 585 | 2388 | 1 | 361 |
| profile_nodes | reject | wrenko_14 | {"tol": 0.0, "conf": "close"} | sym8u / both | 156 | 3014 | -896 | -766 | -1696 | 3023 | 2 | 361 |
| profile_nodes | reject_native | wrenko_14 | {"tol": 0.0, "conf": "close"} | sym8u / both | 156 | 3014 | -896 | -766 | -1696 | 3023 | 2 | 361 |
| profile_nodes | retest | vsess_80 | {"M": 10, "tol": 0.0} | sym8u / both | 143 | 3414 | -678 | -771 | -1539 | 1542 | 2 | 361 |
| profile_nodes | retest_native | vsess_80 | {"M": 10, "tol": 0.0} | sym8u / both | 143 | 3414 | -678 | -771 | -1539 | 1542 | 2 | 361 |
| profile_va | break | tm300 | {"n": 3, "k": 0.5} | sym15u / both | 137 | 2970 | -121 | -1950 | -524 | 1758 | 2 | 361 |
| profile_va | break_native | tm300 | {"n": 3, "k": 0.0} | sym8u / both | 140 | 2699 | -69 | -2143 | -949 | 1447 | 2 | 361 |
| profile_va | false_break | rngor_B500 | {"M": 3, "k": 0.5} | sym15u / both | 194 | 3979 | -184 | 386 | -294 | 4155 | 1 | 361 |
| profile_va | false_break_native | sessrng_B500 | {"M": 2, "k": 0.5} | sym15u / both | 190 | 4021 | 65 | 271 | 78 | 4692 | 1 | 361 |
| profile_va | reject | tib_2000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 128 | 2405 | -523 | 863 | 668 | 2266 | 1 | 361 |
| profile_va | reject_native | dib_10000 | {"tol": 0.5, "conf": "body"} | sym8u / both | 132 | 2545 | 134 | -897 | 308 | 1340 | 2 | 361 |
| profile_va | retest | mom_28 | {"M": 10, "tol": 0.5} | sym15u / both | 133 | 3198 | 93 | -1886 | -354 | 2602 | 1 | 361 |
| profile_va | retest_native | tm3600 | {"M": 10, "tol": 0.5} | sym15u / both | 144 | 3224 | -311 | -329 | -209 | 2404 | 1 | 361 |
| round | break | volor_B320 | {"n": 1, "k": 0.0} | sym15u / both | 279 | 4289 | -337 | 598 | 2614 | 5233 | 1 | 479 |
| round | break_native | volor_B320 | {"n": 1, "k": 0.0} | sym15u / both | 279 | 4289 | -337 | 598 | 2614 | 5233 | 1 | 479 |
| round | false_break | sessrng_B500 | {"M": 1, "k": 0.0} | sym15u / both | 305 | 4311 | -729 | -298 | 887 | 3838 | 1 | 479 |
| round | false_break_native | typ_qmid_B080 | {"M": 3, "k": 0.5} | sym15u / both | 277 | 4927 | 217 | -2006 | -1716 | 4318 | 1 | 479 |
| round | reject | time_s_20 | {"tol": 0.0, "conf": "body"} | sym15u / both | 350 | 4952 | 55 | -457 | -569 | 5515 | 2 | 479 |
| round | reject_native | swing_atr_0.4 | {"tol": 1.0, "conf": "body"} | sym15u / both | 264 | 5128 | -1159 | 392 | 2022 | 5678 | 1 | 479 |
| round | retest | rng_10 | {"M": 6, "tol": 0.0} | sym30u / both | 246 | 4477 | -191 | -320 | -645 | 5031 | 2 | 479 |
| round | retest_native | rng_10 | {"M": 6, "tol": 0.0} | sym30u / both | 246 | 4477 | -191 | -320 | -645 | 5031 | 2 | 479 |
| session_hl | break | time_s_10 | {"n": 1, "k": 0.25} | asym20u/10u / both | 302 | 1967 | -451 | -883 | 870 | 1633 | 2 | 359 |
| session_hl | break_native | pasl_20 | {"n": 2, "k": 0.5} | sym8u / both | 127 | 3325 | -563 | -193 | -420 | 4576 | 2 | 359 |
| session_hl | false_break | pnf_5 | {"M": 1, "k": 0.0} | sym8u / both | 142 | 1886 | -97 | -644 | -522 | 2232 | 2 | 359 |
| session_hl | false_break_native | rng_14 | {"M": 1, "k": 0.5} | asym20u/10u / both | 114 | 2154 | 41 | 535 | 418 | 2967 | 2 | 359 |
| session_hl | reject | tick_300 | {"tol": 1.0, "conf": "close"} | asym20u/10u / both | 130 | 1634 | -79 | 16 | 319 | 1221 | 2 | 359 |
| session_hl | reject_native | vrb_6000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 127 | 1815 | 335 | -612 | -95 | 2394 | 1 | 359 |
| session_hl | retest | time_m_13 | {"M": 10, "tol": 0.5} | sym15u / both | 95 | 2698 | 463 | -1670 | -1618 | 2468 | 1 | 359 |
| session_hl | retest_native | swing_pct_12 | {"M": 10, "tol": 0.5} | sym15u / both | 142 | 2330 | -299 | -559 | 604 | 3117 | 1 | 359 |
| trendline | break | vsess_450 | {"n": 2, "k": 0.0} | sym30u / both | 226 | 3816 | 433 | 539 | -674 | 4843 | 2 | 361 |
| trendline | break_native | mom_14 | {"n": 3, "k": 0.5} | asym20u/10u / both | 240 | 4400 | -179 | -509 | 529 | 5700 | 2 | 361 |
| trendline | false_break | pasl_28 | {"M": 3, "k": 0.5} | sym8u / both | 231 | 2852 | -883 | 486 | 900 | 2905 | 2 | 361 |
| trendline | false_break_native | pasl_10 | {"M": 3, "k": 0.5} | sym8u / both | 238 | 2887 | -922 | -122 | -500 | 605 | 2 | 361 |
| trendline | reject | time_s_15 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 639 | 4531 | -670 | 951 | -1990 | 6834 | 2 | 361 |
| trendline | reject_native | wrenko_14 | {"tol": 0.0, "conf": "close"} | sym8u / both | 215 | 4460 | -240 | -1707 | -184 | 4109 | 2 | 361 |
| trendline | retest | volor_B200 | {"M": 10, "tol": 0.5} | sym15u / both | 219 | 4477 | -350 | -1163 | -317 | 3562 | 1 | 361 |
| trendline | retest_native | vsess_600 | {"M": 6, "tol": 0.5} | sym8u / both | 435 | 3422 | -468 | -1462 | 1198 | 3408 | 2 | 361 |
| uw_dp | break | tpo_30m | {"n": 1, "k": 0.0} | sym15u / both | 118 | 2850 | 0 | 0 | -452 | 3235 | 1 | 361 |
| uw_dp | break_native | tpo_30m | {"n": 1, "k": 0.0} | sym15u / both | 118 | 2850 | 0 | 0 | -452 | 3235 | 1 | 361 |
| uw_dp | false_break | entropy_B500 | {"M": 3, "k": 0.5} | sym15u / both | 143 | 3129 | 0 | 0 | -31 | 3967 | 1 | 361 |
| uw_dp | false_break_native | tpo_30m | {"M": 2, "k": 0.5} | sym15u / both | 123 | 3358 | 0 | 0 | -119 | 3632 | 1 | 361 |
| uw_dp | reject | lbrk_4_10 | {"tol": 1.0, "conf": "body"} | sym15u / both | 105 | 2169 | 0 | 0 | -278 | 2211 | 1 | 361 |
| uw_dp | reject_native | sessrng_B050 | {"tol": 1.0, "conf": "body"} | sym15u / both | 112 | 2128 | 0 | 0 | -83 | 1462 | 1 | 361 |
| uw_dp | retest | pasl_20 | {"M": 10, "tol": 0.5} | sym8u / both | 88 | 2915 | 0 | 0 | -57 | 3691 | 2 | 361 |
| uw_dp | retest_native | pasl_10 | {"M": 3, "tol": 0.5} | sym8u / both | 91 | 2902 | 0 | 0 | 255 | 2844 | 2 | 361 |
| uw_ndx | break | tm180 | {"n": 3, "k": 0.25} | asym10u/20u / both | 113 | 3528 | 0 | 168 | -2224 | 3855 | 2 | 361 |
| uw_ndx | break_native | time_m_2 | {"n": 2, "k": 0.5} | asym10u/20u / both | 112 | 3662 | 0 | -280 | -459 | 3598 | 2 | 361 |
| uw_ndx | false_break | sessrng_B500 | {"M": 2, "k": 0.5} | plain60/60 / both | 265 | 3213 | 0 | 683 | 826 | 1221 | 1 | 361 |
| uw_ndx | false_break_native | sessrng_B500 | {"M": 2, "k": 0.5} | plain60/60 / both | 262 | 3282 | 0 | 598 | 532 | 1225 | 1 | 361 |
| uw_ndx | reject | drb_700 | {"tol": 0.5, "conf": "body"} | sym15u / both | 103 | 3115 | 0 | -345 | 406 | 1676 | 1 | 361 |
| uw_ndx | reject_native | vol_500 | {"tol": 0.0, "conf": "body"} | sym8u / both | 96 | 2723 | 0 | -340 | 1465 | 2885 | 2 | 361 |
| uw_ndx | retest | dib_400 | {"M": 10, "tol": 0.5} | sym15u / both | 142 | 2949 | 0 | -109 | -693 | 2727 | 1 | 361 |
| uw_ndx | retest_native | vsess_300 | {"M": 6, "tol": 0.5} | asym10u/20u / both | 110 | 2874 | 0 | -127 | -998 | 2826 | 2 | 361 |
| uw_qqq | break | renko_20 | {"n": 2, "k": 0.25} | sym8u / both | 144 | 2987 | 0 | -70 | -7 | 3329 | 2 | 361 |
| uw_qqq | break_native | renko_20 | {"n": 2, "k": 0.0} | sym8u / both | 145 | 2846 | 0 | 48 | 263 | 2703 | 2 | 361 |
| uw_qqq | false_break | rng_20 | {"M": 1, "k": 0.5} | asym20u/10u / both | 122 | 3111 | 0 | 268 | -100 | 2849 | 2 | 361 |
| uw_qqq | false_break_native | vsess_120 | {"M": 3, "k": 0.5} | sym8u / both | 125 | 2832 | 0 | -304 | -463 | 2243 | 2 | 361 |
| uw_qqq | reject | trend_28 | {"tol": 1.0, "conf": "body"} | sym15u / both | 109 | 3288 | 0 | 305 | -1998 | 1890 | 1 | 361 |
| uw_qqq | reject_native | cdr_160 | {"tol": 0.5, "conf": "body"} | sym15u / both | 121 | 3084 | 0 | 263 | -571 | 3471 | 1 | 361 |
| uw_qqq | retest | pasl_56 | {"M": 10, "tol": 0.5} | sym8u / both | 124 | 3332 | 0 | 198 | -544 | 3834 | 2 | 361 |
| uw_qqq | retest_native | wrenko_20 | {"M": 3, "tol": 0.5} | sym8u / both | 118 | 3048 | 0 | 302 | 191 | 1592 | 2 | 361 |
| vwap | break | urenko_20 | {"n": 3, "k": 0.5} | asym10u/20u / both | 224 | 5588 | 1041 | -2125 | -2077 | 5185 | 2 | 361 |
| vwap | break_native | mrenko_20 | {"n": 2, "k": 0.5} | asym20u/10u / both | 226 | 6284 | 120 | -1085 | -1977 | 7689 | 2 | 361 |
| vwap | false_break | trb_2000 | {"M": 2, "k": 0.5} | sym15u / both | 181 | 3231 | -238 | -642 | 725 | 1849 | 1 | 361 |
| vwap | false_break_native | tm3600 | {"M": 1, "k": 0.0} | sym15u / both | 160 | 2710 | 122 | 637 | 249 | 2886 | 1 | 361 |
| vwap | reject | rngor_B050 | {"tol": 0.0, "conf": "close"} | sym15u / both | 207 | 4934 | 712 | -854 | 272 | 4131 | 1 | 361 |
| vwap | reject_native | dltor_B130 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 245 | 6084 | 76 | 61 | 1363 | 7110 | 2 | 361 |
| vwap | retest | dlt_45 | {"M": 10, "tol": 0.5} | asym20u/10u / both | 221 | 4700 | 559 | 726 | -1028 | 4660 | 2 | 361 |
| vwap | retest_native | vfp_t5m | {"M": 10, "tol": 0.5} | sym15u / both | 208 | 4967 | 40 | 270 | 1512 | 5907 | 1 | 361 |
| vwap_bands | break | drb_700 | {"n": 3, "k": 0.5} | sym15u / both | 245 | 4128 | 539 | -1135 | -304 | 5386 | 1 | 361 |
| vwap_bands | break_native | cusum_14 | {"n": 3, "k": 0.5} | sym15u / both | 292 | 3642 | 1104 | 410 | -1140 | 1707 | 1 | 361 |
| vwap_bands | false_break | tm15 | {"M": 1, "k": 0.5} | plain60/60 / both | 705 | 3509 | -455 | -467 | -528 | 2159 | 2 | 361 |
| vwap_bands | false_break_native | vsess_450 | {"M": 1, "k": 0.5} | sym15u / both | 278 | 3666 | 603 | 1354 | -2537 | 3909 | 2 | 361 |
| vwap_bands | reject | tm420 | {"tol": 0.5, "conf": "body"} | sym15u / both | 249 | 3847 | -1624 | 1607 | 609 | 3094 | 1 | 361 |
| vwap_bands | reject_native | tm20 | {"tol": 1.0, "conf": "close"} | sym15u / both | 547 | 4046 | -1550 | -51 | -2596 | 3340 | 2 | 361 |
| vwap_bands | retest | vib_25000 | {"M": 10, "tol": 0.5} | sym15u / both | 210 | 3848 | 316 | 279 | -1912 | 3192 | 1 | 361 |
| vwap_bands | retest_native | vib_25000 | {"M": 10, "tol": 0.5} | sym15u / both | 214 | 3984 | 196 | 78 | -2025 | 3844 | 1 | 361 |
| week_month | break | pnf_7 | {"n": 2, "k": 0.25} | sym15u / both | 42 | 1567 | 304 | -30 | -1454 | 1575 | 2 | 361 |
| week_month | break_native | pnf_28 | {"n": 1, "k": 0.5} | sym8u / both | 64 | 1661 | 81 | 301 | -986 | 1262 | 2 | 361 |
| week_month | false_break | vfp_t15m | {"M": 1, "k": 0.0} | sym15u / both | 56 | 1432 | -324 | 477 | 227 | 1444 | 1 | 361 |
| week_month | false_break_native | vfp_t15m | {"M": 2, "k": 0.5} | sym15u / both | 54 | 1719 | -197 | 647 | 517 | 955 | 1 | 361 |
| week_month | reject | tib_6000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 34 | 1905 | -46 | -393 | -862 | 2501 | 1 | 361 |
| week_month | reject_native | tib_6000 | {"tol": 0.5, "conf": "body"} | sym15u / both | 42 | 1981 | -30 | -448 | -602 | 2427 | 1 | 361 |
| week_month | retest | volor_B130 | {"M": 10, "tol": 0.5} | sym15u / both | 34 | 1407 | -167 | 227 | 691 | 2082 | 1 | 361 |
| week_month | retest_native | pnf_40 | {"M": 10, "tol": 0.5} | sym8u / both | 30 | 1759 | 102 | -138 | -542 | 2195 | 2 | 361 |
| zones | break | pnf_10 | {"n": 1, "k": 0.5} | sym15u / both | 164 | 2713 | 1125 | 1861 | -1983 | 4035 | 2 | 361 |
| zones | break_native | pasl_20 | {"n": 1, "k": 0.25} | sym8u / both | 182 | 2870 | 391 | 170 | 1123 | 4075 | 2 | 361 |
| zones | false_break | rng_10 | {"M": 1, "k": 0.5} | sym30u / both | 162 | 2098 | -451 | -622 | -1038 | 3686 | 2 | 361 |
| zones | false_break_native | sessrng_B500 | {"M": 2, "k": 0.5} | plain60/60 / both | 299 | 1919 | -864 | 734 | -1012 | 1161 | 1 | 361 |
| zones | reject | rng_10 | {"tol": 0.0, "conf": "close"} | asym10u/20u / both | 201 | 3168 | 225 | -131 | -1006 | 2880 | 2 | 361 |
| zones | reject_native | rng_10 | {"tol": 0.0, "conf": "close"} | asym10u/20u / both | 201 | 3168 | 225 | -131 | -1006 | 2880 | 2 | 361 |
| zones | retest | rngor_B030 | {"M": 10, "tol": 0.5} | sym15u / both | 104 | 2481 | -216 | -1079 | 670 | 2117 | 1 | 361 |
| zones | retest_native | rngor_B030 | {"M": 10, "tol": 0.5} | sym15u / both | 131 | 2426 | -424 | 61 | 1307 | 2239 | 1 | 361 |

### NYAM (level modules)
| module | variant (entry type / definition) | best bar row | params | bracket / side | trades L6M | L6M pts | 2023 | 2024 | 2025 | 2026 | pass | bar rows with data |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| sd15 | break | pnf_14 | {"n": 1, "F": 2} | plain60/60 / both | 30 | 503 | -165 | 211 | -237 | -26 | 2 | 369 |
| sd15 | break_native | pnf_14 | {"n": 1, "F": 2} | plain60/60 / both | 30 | 503 | -165 | 211 | -237 | -26 | 2 | 369 |
| sd15 | reject | rngor_B500 | {"F": 2, "D": 15, "tol": 0.0} | plain60/60 / both | 36 | 223 | 87 | -203 | -334 | 286 | 1 | 369 |
| sd15 | reject_flow | vfp_rng16 | {"F": 2, "D": 15} | plain60/60 / both | 31 | 210 | -35 | -333 | -45 | 266 | 1 | 369 |
| sd15 | reject_flow_native | vfp_rng16 | {"F": 2, "D": 15} | plain60/60 / both | 31 | 210 | -35 | -333 | -45 | 266 | 1 | 369 |
| sd15 | reject_native | rngor_B500 | {"F": 2, "D": 15, "tol": 0.0} | plain60/60 / both | 36 | 223 | 87 | -203 | -334 | 286 | 1 | 369 |
| sd5 | break | dol_350 | {"n": 2, "F": 2} | plain60/60 / both | 30 | -93 | -177 | 306 | -382 | -313 | 1 | 369 |
| sd5 | break_native | dol_350 | {"n": 2, "F": 2} | plain60/60 / both | 30 | -93 | -177 | 306 | -382 | -313 | 1 | 369 |
| sd5 | reject | wrenko_10 | {"F": 2, "D": 15, "tol": 0.5} | sym15u / both | 33 | 1327 | 442 | -169 | -629 | 1028 | 2 | 369 |
| sd5 | reject_flow | drb_240 | {"F": 2, "D": 15} | sym15u / both | 31 | 689 | -139 | 92 | -489 | 882 | 1 | 369 |
| sd5 | reject_flow_native | drb_240 | {"F": 2, "D": 15} | sym15u / both | 31 | 689 | -139 | 92 | -489 | 882 | 1 | 369 |
| sd5 | reject_native | urenko_56 | {"F": 2, "D": 15, "tol": 0.5} | sym8u / both | 31 | 1120 | 380 | 67 | -61 | 958 | 2 | 369 |
| sd5 | retest | tib_240 | {"M": 6, "tol": 0.0} | sym15u / both | 30 | -216 | 58 | 23 | 278 | -447 | 1 | 369 |
| sd5 | retest_native | wrenko_20 | {"M": 6, "tol": 0.5} | plain60/60 / both | 30 | -115 | -213 | 319 | -270 | -121 | 2 | 369 |
| sdx15 | break | kagi_20 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 171 | 2399 | -85 | 715 | 2594 | 3384 | 1 | 369 |
| sdx15 | lim_mid | trb_700 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 899 | 3718 | -1603 | -1657 | -1980 | 2546 | 1 | 369 |
| sdx15 | lim_prox | kagi_56 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 373 | 3815 | 30 | -593 | -1777 | 5127 | 1 | 369 |
| sdx15 | rej | frenko_40 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 68 | 2107 | -1412 | -869 | 341 | 1563 | 1 | 369 |
| sdx15 | rej_flow | trb_2000 | {"d": "E", "F": 9} | sym15u / long | 87 | 1795 | 81 | -337 | -1305 | 1954 | 1 | 369 |
| sdx15 | rej_native | tsf_10_400 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 295 | 2836 | -1371 | -712 | -1473 | 2690 | 1 | 369 |
| sdx15 | rej_zone | trend_80 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 167 | 4203 | -2089 | -2089 | -1211 | 2114 | 1 | 369 |
| sdx15 | retest | vrb_15000 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 59 | 1800 | 436 | 786 | 2832 | 1896 | 1 | 369 |
| sdx3 | break | swing_pct_5 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 348 | 3621 | 1673 | 1990 | 4370 | 3707 | 1 | 369 |
| sdx3 | lim_mid | trb_700 | {"d": "A", "F": 0, "tgt": "opp"} | sym15u / both | 321 | 4337 | 517 | -3301 | -4246 | 5152 | 1 | 369 |
| sdx3 | lim_prox | tsf_5_100 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 478 | 3525 | -367 | 611 | -2894 | 3417 | 1 | 369 |
| sdx3 | rej | mom_56 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 227 | 3907 | -1697 | -2395 | -1090 | 2988 | 1 | 369 |
| sdx3 | rej_flow | mom_56 | {"d": "E", "F": 9} | sym15u / both | 183 | 3580 | -989 | -2612 | -1066 | 3611 | 1 | 369 |
| sdx3 | rej_native | vfp_t5m | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 304 | 3972 | 1368 | -2603 | -2297 | 4740 | 1 | 369 |
| sdx3 | rej_zone | vfp_t5m | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 304 | 3972 | 1368 | -2603 | -2297 | 4740 | 1 | 369 |
| sdx3 | retest | swing_pct_5 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 253 | 2854 | 2716 | 284 | 6090 | 2296 | 1 | 369 |
| sdx30 | break | swing_atr_0.4 | {"d": "A", "F": 9, "n": 1} | sym15u / both | 79 | 3068 | 97 | 97 | 1008 | 2612 | 1 | 369 |
| sdx30 | lim_mid | trb_700 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 661 | 2058 | -317 | -2087 | -3100 | 2344 | 1 | 369 |
| sdx30 | lim_prox | sessrng_B050 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 637 | 2384 | -2138 | -2167 | -957 | 3793 | 1 | 369 |
| sdx30 | rej | rngor_B050 | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 67 | 1561 | -783 | -714 | -1359 | 1711 | 1 | 369 |
| sdx30 | rej_flow | rngor_B030 | {"d": "A", "F": 0} | sym15u / both | 32 | 1718 | -1022 | 27 | -971 | 1839 | 1 | 369 |
| sdx30 | rej_native | tsf_10_400 | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 106 | 2187 | -525 | -1312 | -583 | 2469 | 1 | 369 |
| sdx30 | rej_zone | pasl_40 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / long | 88 | 2061 | 108 | -188 | -665 | 2504 | 1 | 369 |
| sdx30 | retest | kagi_80 | {"d": "A", "M": 6, "tol": 0.5} | plain60/60 / both | 59 | 971 | 228 | -723 | -36 | 825 | 1 | 369 |
| sdx5 | break | dol_350 | {"d": "E", "F": 9, "n": 1} | sym15u / short | 113 | 1986 | -19 | 351 | 1701 | 2104 | 1 | 369 |
| sdx5 | lim_mid | tsf_2_2000 | {"d": "A", "F": 0, "tgt": "opp"} | plain60/60 / both | 428 | 2802 | -574 | -497 | 457 | 2253 | 1 | 369 |
| sdx5 | lim_prox | vnorm_150 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 443 | 3828 | -84 | 727 | -1994 | 6421 | 1 | 369 |
| sdx5 | rej | vfp_t5m | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 278 | 2182 | 436 | -787 | -1748 | 4332 | 1 | 369 |
| sdx5 | rej_flow | vfp_t5m | {"d": "E", "F": 9} | sym15u / both | 178 | 1492 | -1186 | -1048 | -633 | 1824 | 1 | 369 |
| sdx5 | rej_native | lbrk_3_10 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 557 | 3047 | -1480 | -1346 | -2698 | 3975 | 1 | 369 |
| sdx5 | rej_zone | pasl_56 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 231 | 3243 | -997 | 523 | -622 | 2429 | 1 | 369 |
| sdx5 | retest | tsf_5_100 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / short | 82 | 2437 | 256 | -53 | 1953 | 3076 | 1 | 369 |
| sdx60 | break | swing_atr_0.4 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 45 | 1465 | 154 | -315 | 1544 | 651 | 1 | 369 |
| sdx60 | lim_mid | vfp_vol1000 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 498 | 1603 | -1618 | -389 | -981 | 1968 | 1 | 369 |
| sdx60 | lim_prox | dltor_B030 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 140 | 1882 | -798 | -95 | 767 | 1669 | 1 | 369 |
| sdx60 | rej | lbrk_3_10 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 124 | 2540 | -595 | -1785 | -237 | 2453 | 1 | 369 |
| sdx60 | rej_flow | trb_400 | {"d": "E", "F": 9} | plain60/60 / both | 171 | 1402 | -573 | -175 | -990 | 1694 | 1 | 369 |
| sdx60 | rej_native | lbrk_3_10 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 145 | 2102 | -330 | -834 | -199 | 1844 | 1 | 369 |
| sdx60 | rej_zone | lbrk_3_10 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 145 | 2102 | -330 | -834 | -199 | 1844 | 1 | 369 |
| sdx_renko28 | break | tsf_10_30 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 333 | 2492 | 1837 | 224 | 3015 | 2695 | 1 | 369 |
| sdx_renko28 | lim_mid | sessrng_B030 | {"d": "E", "F": 0, "tgt": "opp"} | plain60/60 / both | 955 | 4452 | -35 | -961 | 1248 | 5098 | 1 | 369 |
| sdx_renko28 | lim_prox | rngor_B030 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 425 | 5506 | -807 | -4099 | -1786 | 6259 | 1 | 369 |
| sdx_renko28 | rej | volor_B200 | {"d": "E", "F": 0, "tol": 0.5} | plain60/60 / both | 760 | 3146 | -803 | -1693 | -2904 | 520 | 1 | 369 |
| sdx_renko28 | rej_flow | trend_10 | {"d": "E", "F": 0} | sym15u / both | 202 | 2765 | 594 | -3292 | 921 | 2868 | 1 | 369 |
| sdx_renko28 | rej_native | swing_atr_0.6 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 372 | 3059 | 304 | -1195 | -2485 | 703 | 1 | 369 |
| sdx_renko28 | rej_zone | swing_atr_0.6 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 372 | 3059 | 304 | -1195 | -2485 | 703 | 1 | 369 |
| sdx_renko28 | retest | swing_atr_0.4 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 292 | 2318 | 1864 | 1109 | 974 | 2037 | 1 | 369 |
| sdx_rng28 | break | dol_500 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 480 | 4135 | -249 | -747 | 7833 | 6261 | 1 | 369 |
| sdx_rng28 | lim_mid | frenko_28 | {"d": "E", "F": 0, "tgt": "opp"} | plain60/60 / both | 1515 | 4008 | -446 | -1587 | -7328 | 4734 | 1 | 369 |
| sdx_rng28 | lim_prox | vfp_vol2500 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 485 | 4480 | 1447 | 4399 | 2473 | 6450 | 1 | 369 |
| sdx_rng28 | rej | frenko_40 | {"d": "E", "F": 0, "tol": 0.5} | sym15u / both | 243 | 2685 | 823 | -338 | 409 | 1641 | 1 | 369 |
| sdx_rng28 | rej_flow | rngor_B050 | {"d": "E", "F": 9} | sym15u / long | 172 | 1927 | -35 | 430 | 662 | 2549 | 1 | 369 |
| sdx_rng28 | rej_native | mom_40 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 427 | 3544 | 2586 | 2911 | -5364 | 2703 | 1 | 369 |
| sdx_rng28 | rej_zone | frenko_40 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 284 | 4594 | 559 | -3692 | -3237 | 3340 | 1 | 369 |
| sdx_rng28 | retest | sessrng_B500 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 477 | 6689 | -782 | 2111 | 1871 | 8355 | 1 | 369 |
| sdx_vol1100 | break | rngor_B200 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 472 | 3019 | 932 | 228 | 3304 | 3493 | 1 | 369 |
| sdx_vol1100 | lim_mid | volor_B030 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 428 | 4293 | -1122 | 788 | -72 | 2782 | 1 | 369 |
| sdx_vol1100 | lim_prox | sessrng_B320 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 551 | 4519 | 330 | 1410 | -413 | 4778 | 1 | 369 |
| sdx_vol1100 | rej | kagi_14 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 429 | 5058 | -1453 | -1789 | -1589 | 7224 | 1 | 369 |
| sdx_vol1100 | rej_flow | vfp_rng40 | {"d": "E", "F": 0} | plain60/60 / both | 609 | 3997 | -1428 | -1523 | -691 | 6516 | 1 | 369 |
| sdx_vol1100 | rej_native | vnorm_150 | {"d": "E", "F": 0, "tol": 0.5} | plain60/60 / both | 1109 | 4606 | -1663 | -1693 | -4883 | 5521 | 1 | 369 |
| sdx_vol1100 | rej_zone | frenko_28 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 284 | 4710 | -906 | -898 | -3639 | 4361 | 1 | 369 |
| sdx_vol1100 | retest | tsf_5_50 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 360 | 4153 | 401 | -1695 | 2577 | 3815 | 1 | 369 |
| fib15 | break | dchg_20 | {"n": 1, "k": 0.0} | sym15u / both | 346 | 3526 | 555 | 2339 | 3572 | 2098 | 1 | 369 |
| fib15 | break_native | dol_6000 | {"n": 3, "k": 0.5} | sym15u / both | 309 | 3889 | 1224 | -1144 | 3109 | 4406 | 1 | 369 |
| fib15 | false_break | pnf_5 | {"M": 1, "k": 0.5} | asym20u/10u / both | 369 | 4016 | 565 | 3166 | 2420 | 3650 | 2 | 369 |
| fib15 | false_break_native | pnf_5 | {"M": 1, "k": 0.0} | asym20u/10u / both | 372 | 3672 | 357 | 2841 | 4060 | 3234 | 2 | 369 |
| fib15 | pullback | pnf_5 | {"tol": 1.0, "conf": "close"} | sym8u / both | 264 | 2932 | 963 | -352 | 854 | 2872 | 2 | 369 |
| fib15 | pullback_native | urenko_80 | {"tol": 1.0, "conf": "close"} | sym8u / both | 192 | 2987 | 1008 | -1831 | -2463 | 3193 | 2 | 369 |
| fib15 | reject | cusum_14 | {"tol": 1.0, "conf": "body"} | sym15u / both | 361 | 4272 | -1022 | 147 | 2523 | 4051 | 1 | 369 |
| fib15 | reject_native | swing_pct_5 | {"tol": 0.5, "conf": "body"} | sym15u / both | 361 | 5051 | 722 | -694 | 2601 | 3935 | 1 | 369 |
| fib15 | retest | time_s_10 | {"M": 3, "tol": 0.0} | sym15u / both | 353 | 5325 | 2094 | 2404 | 1544 | 5364 | 1 | 369 |
| fib15 | retest_native | time_s_10 | {"M": 3, "tol": 0.0} | sym15u / both | 353 | 5325 | 2094 | 2404 | 1544 | 5364 | 1 | 369 |
| fib5 | break | pnf_10 | {"n": 2, "k": 0.0} | sym15u / both | 387 | 5560 | -169 | -1634 | 1552 | 5305 | 2 | 369 |
| fib5 | break_native | wrenko_10 | {"n": 3, "k": 0.25} | sym8u / both | 496 | 5756 | -2306 | -3717 | -1682 | 5521 | 2 | 369 |
| fib5 | false_break | rng_28 | {"M": 2, "k": 0.5} | sym15u / both | 395 | 5122 | 509 | -759 | 2913 | 3226 | 1 | 369 |
| fib5 | false_break_native | mrenko_14 | {"M": 1, "k": 0.5} | asym20u/10u / both | 448 | 5943 | -1631 | -3809 | 1048 | 5841 | 2 | 369 |
| fib5 | pullback | urenko_14 | {"tol": 1.0, "conf": "close"} | asym20u/10u / both | 353 | 4013 | -1059 | -193 | 760 | 6596 | 2 | 369 |
| fib5 | pullback_native | dlt_45 | {"tol": 1.0, "conf": "body"} | sym15u / both | 351 | 3050 | -717 | -1303 | -243 | 5196 | 1 | 369 |
| fib5 | reject | vrb_1200 | {"tol": 0.0, "conf": "body"} | sym8u / both | 375 | 4520 | -365 | -1515 | 620 | 5572 | 2 | 369 |
| fib5 | reject_native | vrb_1200 | {"tol": 0.0, "conf": "body"} | sym8u / both | 375 | 4520 | -365 | -1515 | 620 | 5572 | 2 | 369 |
| fib5 | retest | vsess_120 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 349 | 5845 | -496 | -1256 | 2672 | 6272 | 2 | 369 |
| fib5 | retest_native | vsess_120 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 349 | 5845 | -496 | -1256 | 2672 | 6272 | 2 | 369 |
| fib60 | break | vnorm_150 | {"n": 3, "k": 0.5} | sym15u / both | 274 | 4746 | 195 | 2278 | 58 | 4400 | 1 | 369 |
| fib60 | break_native | dlt_45 | {"n": 3, "k": 0.5} | sym15u / both | 318 | 5222 | -1532 | -573 | 828 | 5732 | 1 | 369 |
| fib60 | false_break | vnorm_250 | {"M": 3, "k": 0.5} | sym15u / both | 275 | 4788 | 651 | 49 | 1652 | 3843 | 1 | 369 |
| fib60 | false_break_native | swing_pct_8 | {"M": 2, "k": 0.5} | sym15u / both | 308 | 4583 | 2331 | 2922 | 2124 | 5925 | 1 | 369 |
| fib60 | pullback | tsf_5_700 | {"tol": 0.5, "conf": "body"} | sym15u / both | 97 | 2509 | -224 | 1972 | -1446 | 1514 | 1 | 369 |
| fib60 | pullback_native | tick_5000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 164 | 2539 | -702 | 2326 | 50 | 1531 | 1 | 369 |
| fib60 | reject | tick_300 | {"tol": 0.5, "conf": "body"} | sym15u / both | 291 | 4010 | -1870 | -1434 | 2221 | 3583 | 1 | 369 |
| fib60 | reject_native | dib_6000 | {"tol": 0.5, "conf": "body"} | sym15u / both | 303 | 4392 | 0 | -661 | -328 | 4902 | 1 | 369 |
| fib60 | retest | wrenko_14 | {"M": 6, "tol": 0.5} | sym8u / both | 291 | 4996 | 651 | -1039 | 72 | 3321 | 2 | 369 |
| fib60 | retest_native | renko_14 | {"M": 6, "tol": 0.5} | sym15u / both | 273 | 4745 | 238 | -75 | 4108 | 2780 | 1 | 369 |
| fibr_dev | break | pnf_10 | {"n": 1, "k": 0.5} | sym15u / both | 451 | 5109 | 2053 | 1251 | 608 | 7788 | 2 | 369 |
| fibr_dev | break_native | tm60 | {"n": 1, "k": 0.0} | sym15u / both | 417 | 4933 | -349 | 802 | 2045 | 5492 | 1 | 369 |
| fibr_dev | false_break | pasl_28 | {"M": 3, "k": 0.0} | sym8u / both | 411 | 6011 | 2568 | -1293 | 7299 | 3506 | 2 | 369 |
| fibr_dev | false_break_native | pasl_28 | {"M": 3, "k": 0.0} | sym8u / both | 411 | 6011 | 2568 | -1293 | 7299 | 3506 | 2 | 369 |
| fibr_dev | reject | swing_atr_0.1 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 547 | 8522 | -43 | 275 | 2378 | 10833 | 2 | 369 |
| fibr_dev | reject_native | swing_atr_0.1 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 549 | 8491 | 737 | -1630 | 3712 | 9549 | 2 | 369 |
| fibr_dev | retest | pnf_7 | {"M": 10, "tol": 0.5} | sym8u / both | 425 | 6500 | -433 | 1223 | 3603 | 6424 | 2 | 369 |
| fibr_dev | retest_native | swing_atr_0.25 | {"M": 3, "tol": 0.5} | sym8u / both | 426 | 5424 | 863 | 2451 | 6897 | 6151 | 2 | 369 |
| fibr_ib | break | swing_atr_0.15 | {"n": 3, "k": 0.0} | sym8u / both | 400 | 4583 | -1139 | -47 | -217 | 5704 | 2 | 367 |
| fibr_ib | break_native | swing_atr_0.15 | {"n": 3, "k": 0.0} | sym8u / both | 400 | 4583 | -1139 | -47 | -217 | 5704 | 2 | 367 |
| fibr_ib | false_break | dchg_40 | {"M": 1, "k": 0.0} | sym15u / both | 325 | 4548 | 1798 | -1940 | 2039 | 3927 | 1 | 367 |
| fibr_ib | false_break_native | dchg_40 | {"M": 1, "k": 0.0} | sym15u / both | 325 | 4548 | 1798 | -1940 | 2039 | 3927 | 1 | 367 |
| fibr_ib | reject | tib_400 | {"tol": 0.0, "conf": "close"} | plain60/60 / both | 823 | 4829 | -562 | -855 | 904 | 5182 | 1 | 367 |
| fibr_ib | reject_native | tib_400 | {"tol": 0.0, "conf": "close"} | plain60/60 / both | 823 | 4829 | -562 | -855 | 904 | 5182 | 1 | 367 |
| fibr_ib | retest | anch_R0830_B25 | {"M": 6, "tol": 0.5} | sym15u / both | 202 | 3484 | 934 | -1580 | 1874 | 3228 | 1 | 367 |
| fibr_ib | retest_native | tib_240 | {"M": 6, "tol": 0.5} | plain60/60 / both | 827 | 4348 | 1609 | -2863 | -433 | 2603 | 1 | 367 |
| fibr_on | break | dol_1100 | {"n": 2, "k": 0.25} | sym15u / both | 378 | 4421 | 587 | 341 | 5542 | 5217 | 1 | 367 |
| fibr_on | break_native | dchg_40 | {"n": 2, "k": 0.5} | sym8u / both | 380 | 5102 | 2132 | -559 | 2922 | 6379 | 2 | 367 |
| fibr_on | false_break | pnf_5 | {"M": 1, "k": 0.0} | asym20u/10u / both | 422 | 5477 | 1103 | 5617 | 1085 | 7440 | 2 | 367 |
| fibr_on | false_break_native | pnf_10 | {"M": 1, "k": 0.5} | sym15u / both | 381 | 5512 | 761 | 1389 | 392 | 8972 | 2 | 367 |
| fibr_on | reject | dol_2600 | {"tol": 0.5, "conf": "body"} | sym15u / both | 359 | 5962 | -130 | 1420 | -849 | 7214 | 1 | 367 |
| fibr_on | reject_native | dib_15000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 412 | 5588 | -668 | 2988 | 1323 | 4894 | 1 | 367 |
| fibr_on | retest | vib_3500 | {"M": 6, "tol": 0.5} | sym15u / both | 371 | 6895 | 468 | 685 | 1681 | 6510 | 1 | 367 |
| fibr_on | retest_native | dib_2000 | {"M": 6, "tol": 0.5} | sym15u / both | 421 | 5382 | 313 | -1869 | 4373 | 5259 | 1 | 367 |
| fibr_or | break | dlt_250 | {"n": 1, "k": 0.0} | sym15u / both | 331 | 5801 | -767 | 1687 | 1719 | 4913 | 1 | 367 |
| fibr_or | break_native | dlt_250 | {"n": 1, "k": 0.0} | sym15u / both | 331 | 5801 | -767 | 1687 | 1719 | 4913 | 1 | 367 |
| fibr_or | false_break | dltor_B050 | {"M": 2, "k": 0.5} | sym15u / both | 325 | 5278 | 538 | 1649 | 424 | 5582 | 1 | 367 |
| fibr_or | false_break_native | tib_6000 | {"M": 2, "k": 0.5} | sym15u / both | 354 | 5941 | -286 | 3902 | -1175 | 4149 | 1 | 367 |
| fibr_or | reject | vib_15000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 343 | 4621 | -917 | 906 | -1102 | 4797 | 1 | 367 |
| fibr_or | reject_native | swing_atr_0.6 | {"tol": 1.0, "conf": "body"} | sym15u / both | 380 | 5085 | 440 | -1183 | -3296 | 8286 | 1 | 367 |
| fibr_or | retest | vsess_600 | {"M": 10, "tol": 0.5} | asym10u/20u / both | 375 | 6822 | 26 | -2127 | 3125 | 7665 | 2 | 367 |
| fibr_or | retest_native | vsess_600 | {"M": 6, "tol": 0.5} | asym10u/20u / both | 374 | 6648 | 711 | -1838 | 3287 | 6878 | 2 | 367 |
| fibr_pd | break | dchg_20 | {"n": 3, "k": 0.5} | sym15u / both | 363 | 6038 | -978 | 1126 | 3400 | 6256 | 1 | 369 |
| fibr_pd | break_native | swing_pct_5 | {"n": 2, "k": 0.25} | sym15u / both | 354 | 6098 | -429 | -415 | -229 | 6578 | 1 | 369 |
| fibr_pd | false_break | pnf_56 | {"M": 1, "k": 0.0} | sym8u / both | 193 | 3574 | -320 | 484 | 1967 | 1800 | 2 | 369 |
| fibr_pd | false_break_native | pnf_56 | {"M": 1, "k": 0.0} | sym8u / both | 193 | 3574 | -278 | 484 | 1967 | 1800 | 2 | 369 |
| fibr_pd | reject | rng_28 | {"tol": 1.0, "conf": "close"} | sym8u / both | 374 | 5880 | -950 | -383 | -3329 | 8480 | 2 | 369 |
| fibr_pd | reject_native | dol_4000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 401 | 6885 | 992 | -343 | 3378 | 7753 | 1 | 369 |
| fibr_pd | retest | vsess_120 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 297 | 5743 | -250 | -23 | 1081 | 5974 | 2 | 369 |
| fibr_pd | retest_native | vsess_120 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 297 | 5743 | -250 | -23 | 1081 | 5974 | 2 | 369 |
| piv_cama | break | pnf_10 | {"n": 2, "k": 0.5} | sym15u / both | 355 | 6151 | 1543 | 1204 | -3675 | 7073 | 2 | 369 |
| piv_cama | break_native | pnf_10 | {"n": 2, "k": 0.5} | sym15u / both | 354 | 7364 | 1679 | -3115 | -1088 | 9415 | 2 | 369 |
| piv_cama | false_break | dib_2000 | {"M": 1, "k": 0.5} | asym15u/30u / both | 384 | 3255 | -948 | 2360 | 3357 | 1776 | 2 | 369 |
| piv_cama | false_break_native | wrenko_10 | {"M": 1, "k": 0.5} | sym8u / both | 411 | 5216 | -1977 | -1550 | 1057 | 2687 | 2 | 369 |
| piv_cama | reject | vib_1200 | {"tol": 0.0, "conf": "close"} | sym15u / both | 469 | 8327 | 252 | 754 | 109 | 4800 | 1 | 369 |
| piv_cama | reject_native | vib_1200 | {"tol": 0.0, "conf": "close"} | sym15u / both | 469 | 8327 | 252 | 754 | 109 | 4800 | 1 | 369 |
| piv_cama | retest | urenko_10 | {"M": 10, "tol": 0.5} | sym30u / both | 362 | 6283 | -385 | -1382 | 321 | 4058 | 2 | 369 |
| piv_cama | retest_native | tick_5000 | {"M": 6, "tol": 0.5} | sym8u / both | 326 | 6926 | 709 | 1083 | 2673 | 9373 | 2 | 369 |
| piv_floor | break | time_s_20 | {"n": 2, "k": 0.25} | sym15u / both | 366 | 4617 | 2232 | 1684 | -940 | 4314 | 1 | 369 |
| piv_floor | break_native | pnf_10 | {"n": 2, "k": 0.25} | sym15u / both | 354 | 4181 | 1622 | 504 | 3964 | 2860 | 2 | 369 |
| piv_floor | false_break | swing_pct_35 | {"M": 1, "k": 0.5} | sym8u / both | 233 | 4424 | 202 | -1978 | 92 | 5034 | 2 | 369 |
| piv_floor | false_break_native | swing_pct_35 | {"M": 3, "k": 0.5} | sym8u / both | 223 | 4897 | -863 | -1594 | 296 | 5486 | 2 | 369 |
| piv_floor | reject | dib_40000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 293 | 3916 | 983 | 2932 | 492 | 3221 | 1 | 369 |
| piv_floor | reject_native | tib_40000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 358 | 4124 | -439 | 4759 | 3148 | 6290 | 1 | 369 |
| piv_floor | retest | tib_10000 | {"M": 6, "tol": 0.5} | sym15u / both | 291 | 4485 | 1649 | 989 | 2127 | 4087 | 1 | 369 |
| piv_floor | retest_native | dlt_250 | {"M": 6, "tol": 0.5} | sym15u / both | 312 | 6438 | -984 | 241 | 1279 | 7220 | 1 | 369 |
| piv_wf | break | tm15 | {"n": 3, "k": 0.5} | sym15u / both | 387 | 5413 | -241 | 2600 | -1345 | 6668 | 1 | 369 |
| piv_wf | break_native | tsf_5_200 | {"n": 3, "k": 0.5} | sym15u / both | 354 | 5333 | 64 | -2615 | 1177 | 6384 | 1 | 369 |
| piv_wf | false_break | rng_14 | {"M": 2, "k": 0.5} | sym30u / both | 369 | 3761 | 1242 | 52 | 2350 | 2491 | 2 | 369 |
| piv_wf | false_break_native | swing_pct_35 | {"M": 1, "k": 0.5} | sym8u / both | 210 | 5023 | -454 | -1347 | 1295 | 6194 | 2 | 369 |
| piv_wf | reject | frenko_20 | {"tol": 1.0, "conf": "body"} | sym15u / both | 439 | 4464 | -582 | -2715 | -307 | 5216 | 1 | 369 |
| piv_wf | reject_native | tick_1300 | {"tol": 1.0, "conf": "close"} | plain60/60 / both | 1156 | 5264 | 351 | 937 | -3558 | 4568 | 2 | 369 |
| piv_wf | retest | cusum_40 | {"M": 6, "tol": 0.5} | sym15u / both | 322 | 6154 | -169 | 1020 | 879 | 6130 | 1 | 369 |
| piv_wf | retest_native | swing_atr_0.6 | {"M": 6, "tol": 0.5} | sym15u / both | 393 | 5146 | 2815 | 1011 | 430 | 4962 | 1 | 369 |
| swcluster | break | vol_350 | {"n": 1, "k": 0.5} | sym8u / both | 105 | 1917 | -751 | 551 | 191 | 1152 | 2 | 369 |
| swcluster | break_native | cusum_10 | {"n": 2, "k": 0.25} | sym15u / both | 103 | 1934 | -1417 | 119 | -467 | 1021 | 1 | 369 |
| swcluster | false_break | swing_atr_0.25 | {"M": 1, "k": 0.5} | plain60/60 / both | 198 | 1636 | -603 | 697 | -377 | 1347 | 2 | 369 |
| swcluster | false_break_native | pnf_40 | {"M": 3, "k": 0.5} | sym8u / both | 84 | 1583 | -538 | -389 | -652 | 2255 | 2 | 369 |
| swcluster | reject | vol_750 | {"tol": 0.0, "conf": "body"} | asym20u/10u / both | 73 | 1906 | 429 | -867 | -1391 | 1531 | 2 | 369 |
| swcluster | reject_native | vol_750 | {"tol": 0.0, "conf": "body"} | asym20u/10u / both | 73 | 1906 | 429 | -867 | -1391 | 1531 | 2 | 369 |
| swcluster | retest | tsf_2_400 | {"M": 3, "tol": 0.0} | sym15u / both | 67 | 1887 | -6 | -284 | -232 | 1393 | 1 | 369 |
| swcluster | retest_native | swing_atr_0.15 | {"M": 3, "tol": 0.5} | asym10u/20u / both | 84 | 2493 | -757 | 676 | -1249 | 1899 | 2 | 369 |
| swsr15 | break | tick_300 | {"n": 1, "k": 0.25} | sym8u / both | 384 | 4660 | 642 | -3437 | -929 | 3812 | 2 | 369 |
| swsr15 | break_native | vol_500 | {"n": 1, "k": 0.25} | asym10u/20u / both | 335 | 4674 | -1132 | -548 | 4235 | 5477 | 2 | 369 |
| swsr15 | false_break | swing_pct_8 | {"M": 2, "k": 0.5} | sym15u / both | 368 | 5210 | 130 | -399 | 962 | 4650 | 1 | 369 |
| swsr15 | false_break_native | urenko_14 | {"M": 1, "k": 0.5} | asym10u/20u / both | 390 | 5308 | 599 | 1950 | 3177 | 6110 | 2 | 369 |
| swsr15 | reject | swing_atr_0.1 | {"tol": 0.5, "conf": "close"} | sym15u / both | 352 | 4705 | -526 | 81 | -297 | 5810 | 2 | 369 |
| swsr15 | reject_native | pnf_14 | {"tol": 1.0, "conf": "close"} | sym8u / both | 334 | 4437 | -1906 | 1047 | 112 | 6990 | 2 | 369 |
| swsr15 | retest | vfp_vol1000 | {"M": 10, "tol": 0.5} | sym15u / both | 313 | 5139 | -340 | 414 | 2372 | 4377 | 1 | 369 |
| swsr15 | retest_native | renko_14 | {"M": 6, "tol": 0.5} | asym20u/10u / both | 360 | 5300 | 138 | -1296 | 3633 | 2816 | 2 | 369 |
| swsr5 | break | dchg_28 | {"n": 1, "k": 0.0} | sym8u / both | 435 | 5687 | 883 | -668 | -1576 | 4634 | 2 | 369 |
| swsr5 | break_native | dchg_28 | {"n": 1, "k": 0.0} | sym8u / both | 435 | 5687 | 883 | -668 | -1576 | 4634 | 2 | 369 |
| swsr5 | false_break | dchg_28 | {"M": 1, "k": 0.5} | sym8u / both | 442 | 5680 | 480 | -1094 | -1798 | 5181 | 2 | 369 |
| swsr5 | false_break_native | dchg_28 | {"M": 2, "k": 0.5} | sym8u / both | 432 | 8191 | 1106 | -2029 | 689 | 8585 | 2 | 369 |
| swsr5 | reject | vfp_rng40 | {"tol": 0.0, "conf": "close"} | sym15u / both | 390 | 4483 | 1577 | -1581 | -937 | 4245 | 1 | 369 |
| swsr5 | reject_native | drb_2000 | {"tol": 0.5, "conf": "body"} | sym15u / both | 432 | 4873 | -387 | 1582 | 3386 | 4026 | 1 | 369 |
| swsr5 | retest | vnorm_1000 | {"M": 10, "tol": 0.5} | sym15u / both | 386 | 5555 | 366 | 289 | -703 | 6502 | 1 | 369 |
| swsr5 | retest_native | tsf_2_400 | {"M": 10, "tol": 0.5} | sym15u / both | 392 | 5647 | 2386 | 2871 | 1919 | 5813 | 1 | 369 |
| swsr60 | break | dltor_B080 | {"n": 3, "k": 0.5} | sym15u / both | 246 | 5404 | -1599 | -1913 | 1151 | 4471 | 1 | 369 |
| swsr60 | break_native | tsf_5_100 | {"n": 2, "k": 0.25} | sym15u / both | 264 | 5009 | -1528 | 305 | -759 | 2393 | 1 | 369 |
| swsr60 | false_break | swing_pct_35 | {"M": 2, "k": 0.5} | sym8u / both | 212 | 3629 | -683 | -2090 | 154 | 4928 | 2 | 369 |
| swsr60 | false_break_native | swing_pct_35 | {"M": 1, "k": 0.5} | sym8u / both | 170 | 4566 | -185 | -1814 | 667 | 4746 | 2 | 369 |
| swsr60 | reject | drb_700 | {"tol": 0.5, "conf": "body"} | asym10u/20u / both | 275 | 4906 | 305 | -476 | -5557 | 2727 | 2 | 369 |
| swsr60 | reject_native | vsess_120 | {"tol": 1.0, "conf": "body"} | sym30u / both | 303 | 4598 | -1518 | -2698 | -3759 | 2065 | 2 | 369 |
| swsr60 | retest | cusum_40 | {"M": 10, "tol": 0.5} | sym15u / both | 241 | 5728 | 497 | 26 | -245 | 7311 | 1 | 369 |
| swsr60 | retest_native | rng_40 | {"M": 10, "tol": 0.0} | sym8u / both | 229 | 4768 | -1143 | 863 | -880 | 4342 | 2 | 369 |
| stack | break | tm45 | {"k": 2, "cw": 0.5} | sym15u / both | 308 | 5701 | -288 | 436 | 195 | 4988 | 1 | 369 |
| stack | break_native | wrenko_10 | {"k": 3, "cw": 2.0} | asym20u/10u / both | 387 | 5844 | -1457 | 759 | 3127 | 5255 | 2 | 369 |
| stack | reject | dib_3500 | {"k": 2, "cw": 2.0} | asym10u/20u / both | 444 | 3917 | 834 | -372 | -324 | 2370 | 2 | 369 |
| stack | reject_native | vib_700 | {"k": 2, "cw": 0.5} | sym15u / both | 574 | 6768 | -1475 | -2487 | -2051 | 7068 | 1 | 369 |
| book_walls_loose | break | rng_10 | {"n": 1, "k": 0.5} | asym15u/30u / both | 101 | 1642 | -1133 | 498 | 721 | 2376 | 2 | 369 |
| book_walls_loose | break_native | tm60 | {"n": 1, "k": 0.0} | asym10u/20u / both | 65 | 1404 | -828 | 726 | 600 | 1707 | 2 | 369 |
| book_walls_loose | false_break | dchg_10 | {"M": 1, "k": 0.0} | sym15u / both | 70 | 1436 | -1803 | -2147 | -1329 | 2140 | 1 | 369 |
| book_walls_loose | false_break_native | dchg_10 | {"M": 1, "k": 0.0} | sym15u / both | 70 | 1436 | -1803 | -2147 | -1329 | 2140 | 1 | 369 |
| book_walls_loose | reject | rng_14 | {"tol": 1.0, "conf": "close"} | sym30u / both | 93 | 1730 | 66 | 6 | 2266 | 2356 | 2 | 369 |
| book_walls_loose | reject_native | vib_700 | {"tol": 1.0, "conf": "body"} | sym15u / both | 127 | 1641 | -460 | -781 | 368 | 1490 | 1 | 369 |
| book_walls_loose | retest | vib_700 | {"M": 6, "tol": 0.5} | sym15u / both | 107 | 1294 | -426 | 1051 | 1393 | 1941 | 1 | 369 |
| book_walls_loose | retest_native | dchg_14 | {"M": 10, "tol": 0.5} | sym15u / both | 46 | 1406 | -798 | -684 | 1371 | 1763 | 1 | 369 |
| channel | break | dol_1100 | {"n": 1, "k": 0.0} | sym15u / both | 408 | 5392 | 377 | 2559 | 4340 | 2433 | 1 | 369 |
| channel | break_native | vsess_80 | {"n": 1, "k": 0.5} | asym10u/20u / both | 416 | 5529 | 45 | -564 | 1427 | 3007 | 2 | 369 |
| channel | false_break | dol_1100 | {"M": 1, "k": 0.0} | sym15u / both | 408 | 5126 | 775 | 2752 | 3733 | 3007 | 1 | 369 |
| channel | false_break_native | dol_1100 | {"M": 1, "k": 0.0} | sym15u / both | 408 | 5126 | 775 | 2752 | 3733 | 3007 | 1 | 369 |
| channel | reject | vrb_400 | {"tol": 0.5, "conf": "body"} | plain60/60 / both | 1127 | 4027 | 2194 | -2323 | -1894 | 1091 | 1 | 369 |
| channel | reject_native | time_s_45 | {"tol": 1.0, "conf": "body"} | sym15u / both | 440 | 4572 | 1255 | 143 | 2266 | 7564 | 1 | 369 |
| channel | retest | urenko_10 | {"M": 10, "tol": 0.0} | asym15u/30u / both | 434 | 5757 | -474 | 1493 | -1307 | 3940 | 2 | 369 |
| channel | retest_native | swing_atr_0.25 | {"M": 10, "tol": 0.5} | sym8u / both | 429 | 7827 | 775 | 2639 | 1926 | 7185 | 2 | 369 |
| fvg15 | break | swing_pct_35 | {"n": 1, "k": 0.0} | sym8u / both | 113 | 3385 | 258 | -198 | 1294 | 3715 | 2 | 369 |
| fvg15 | break_native | swing_pct_35 | {"n": 1, "k": 0.0} | sym8u / both | 113 | 3385 | 190 | -198 | 1294 | 3715 | 2 | 369 |
| fvg15 | false_break | dlt_30 | {"M": 1, "k": 0.5} | asym15u/30u / both | 180 | 3006 | 438 | 1194 | -304 | 1658 | 2 | 369 |
| fvg15 | false_break_native | dlt_30 | {"M": 1, "k": 0.5} | asym15u/30u / both | 178 | 3336 | -704 | 1487 | -309 | 2484 | 2 | 369 |
| fvg15 | reject | time_m_1 | {"tol": 0.5, "conf": "body"} | sym15u / both | 152 | 2592 | 227 | 1406 | 1791 | 2160 | 1 | 369 |
| fvg15 | reject_native | dltor_B200 | {"tol": 0.0, "conf": "close"} | sym15u / both | 174 | 2179 | -391 | -645 | 286 | 2088 | 1 | 369 |
| fvg15 | retest | vrb_1200 | {"M": 10, "tol": 0.0} | sym15u / both | 156 | 3753 | 530 | -71 | -1029 | 4108 | 2 | 369 |
| fvg15 | retest_native | vrb_1200 | {"M": 10, "tol": 0.0} | sym15u / both | 156 | 3753 | 530 | -71 | -1029 | 4108 | 2 | 369 |
| fvg5 | break | pasl_28 | {"n": 2, "k": 0.25} | sym8u / both | 170 | 3495 | 1867 | 1203 | 3141 | 2967 | 2 | 369 |
| fvg5 | break_native | pasl_28 | {"n": 2, "k": 0.0} | sym8u / both | 171 | 3227 | 1295 | 2184 | 2774 | 2661 | 2 | 369 |
| fvg5 | false_break | pasl_28 | {"M": 1, "k": 0.0} | sym8u / long | 104 | 2322 | 434 | 200 | -232 | 2472 | 2 | 369 |
| fvg5 | false_break_native | wrenko_10 | {"M": 1, "k": 0.5} | asym10u/20u / both | 191 | 2772 | 705 | 209 | -285 | 2061 | 2 | 369 |
| fvg5 | reject | tm1200 | {"tol": 0.0, "conf": "close"} | sym15u / both | 127 | 2695 | 1075 | -645 | 767 | 2352 | 1 | 369 |
| fvg5 | reject_native | swing_atr_0.4 | {"tol": 1.0, "conf": "body"} | sym15u / both | 300 | 2857 | 1827 | 1574 | 1148 | 2893 | 1 | 369 |
| fvg5 | retest | swing_atr_0.6 | {"M": 10, "tol": 0.5} | sym15u / both | 219 | 3970 | -587 | 167 | 1432 | 2456 | 1 | 369 |
| fvg5 | retest_native | swing_atr_0.6 | {"M": 10, "tol": 0.5} | plain60/60 / both | 465 | 2861 | 535 | 83 | 335 | 1538 | 1 | 369 |
| gaps | break | urenko_40 | {"n": 3, "k": 0.0} | sym8u / both | 202 | 3166 | 871 | 1141 | 833 | 5047 | 2 | 369 |
| gaps | break_native | vsess_600 | {"n": 2, "k": 0.25} | plain60/60 / both | 472 | 3782 | 294 | 168 | 135 | 4630 | 2 | 369 |
| gaps | false_break | rng_10 | {"M": 1, "k": 0.5} | sym15u / both | 271 | 3346 | 166 | 1506 | 60 | 2315 | 2 | 369 |
| gaps | false_break_native | vol_350 | {"M": 1, "k": 0.5} | asym20u/10u / both | 210 | 3204 | -597 | -1103 | 83 | 3216 | 2 | 369 |
| gaps | reject | mom_20 | {"tol": 0.0, "conf": "close"} | sym8u / both | 206 | 3721 | -510 | -2611 | -2607 | 2843 | 2 | 369 |
| gaps | reject_native | mom_20 | {"tol": 0.0, "conf": "close"} | sym8u / both | 206 | 3721 | -510 | -2611 | -2607 | 2843 | 2 | 369 |
| gaps | retest | tick_1300 | {"M": 10, "tol": 0.0} | sym8u / both | 171 | 3082 | 139 | -672 | -744 | 2136 | 2 | 369 |
| gaps | retest_native | tick_1300 | {"M": 10, "tol": 0.0} | sym8u / both | 171 | 3082 | 139 | -672 | -744 | 2136 | 2 | 369 |
| mmove | break | pnf_5 | {"n": 1, "k": 0.0} | sym8u / both | 420 | 4383 | 417 | 304 | 4120 | 4672 | 2 | 369 |
| mmove | break_native | pnf_5 | {"n": 1, "k": 0.0} | sym8u / both | 420 | 4383 | 417 | 304 | 4120 | 4672 | 2 | 369 |
| mmove | false_break | pnf_56 | {"M": 1, "k": 0.0} | sym8u / both | 177 | 2201 | 17 | 122 | 1471 | 1317 | 2 | 369 |
| mmove | false_break_native | pnf_56 | {"M": 3, "k": 0.5} | sym8u / both | 175 | 2638 | 531 | -330 | 1424 | 1843 | 2 | 369 |
| mmove | reject | urenko_10 | {"tol": 1.0, "conf": "close"} | asym20u/10u / both | 492 | 3921 | -543 | 678 | -4065 | 3680 | 2 | 369 |
| mmove | reject_native | swing_atr_0.1 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 422 | 4510 | 407 | 214 | -3647 | 2903 | 2 | 369 |
| mmove | retest | cusum_56 | {"M": 10, "tol": 0.5} | sym15u / both | 279 | 4983 | 304 | -938 | 1973 | 3740 | 1 | 369 |
| mmove | retest_native | tick_5000 | {"M": 10, "tol": 0.5} | plain60/60 / both | 635 | 4656 | -593 | 485 | 1386 | 4006 | 2 | 369 |
| ob15 | break | vsess_600 | {"n": 2, "k": 0.0} | asym15u/30u / both | 131 | 3654 | 942 | -28 | -992 | 2441 | 2 | 369 |
| ob15 | break_native | vsess_600 | {"n": 2, "k": 0.0} | asym15u/30u / both | 131 | 3654 | 942 | -28 | -992 | 2441 | 2 | 369 |
| ob15 | false_break | vol_1100 | {"M": 1, "k": 0.5} | sym8u / both | 121 | 3516 | -735 | -19 | 1507 | 2501 | 2 | 369 |
| ob15 | false_break_native | vib_2000 | {"M": 2, "k": 0.5} | sym15u / both | 127 | 2853 | 631 | -828 | 317 | 2297 | 1 | 369 |
| ob15 | reject | sessrng_B320 | {"tol": 0.5, "conf": "body"} | sym15u / both | 128 | 3010 | 333 | -942 | -296 | 2287 | 1 | 369 |
| ob15 | reject_native | vsess_600 | {"tol": 0.5, "conf": "body"} | asym10u/20u / both | 140 | 2541 | 249 | -1340 | -201 | 2194 | 2 | 369 |
| ob15 | retest | vol_350 | {"M": 10, "tol": 0.5} | asym15u/30u / both | 125 | 3183 | -635 | 319 | -1377 | 2426 | 2 | 369 |
| ob15 | retest_native | time_s_5 | {"M": 6, "tol": 0.5} | sym15u / both | 123 | 3275 | 213 | -367 | -83 | 2869 | 1 | 369 |
| ob5 | break | swing_atr_0.1 | {"n": 1, "k": 0.25} | asym20u/10u / both | 178 | 4092 | -1158 | -490 | 852 | 3754 | 2 | 369 |
| ob5 | break_native | renko_10 | {"n": 1, "k": 0.25} | asym20u/10u / both | 192 | 3659 | -258 | -81 | 297 | 2636 | 2 | 369 |
| ob5 | false_break | swing_atr_0.1 | {"M": 1, "k": 0.0} | asym20u/10u / both | 169 | 3054 | 467 | 683 | -381 | 1469 | 2 | 369 |
| ob5 | false_break_native | swing_atr_0.1 | {"M": 1, "k": 0.0} | asym20u/10u / both | 169 | 3054 | 467 | 683 | -381 | 1469 | 2 | 369 |
| ob5 | reject | tsf_2_200 | {"tol": 1.0, "conf": "body"} | sym15u / both | 151 | 2770 | -252 | 383 | -372 | 3347 | 1 | 369 |
| ob5 | reject_native | lbrk_5_10 | {"tol": 1.0, "conf": "body"} | sym15u / both | 166 | 2609 | 201 | 26 | 639 | 2010 | 1 | 369 |
| ob5 | retest | vol_500 | {"M": 3, "tol": 0.0} | asym10u/20u / both | 125 | 4330 | -1303 | -1284 | 422 | 3296 | 2 | 369 |
| ob5 | retest_native | vol_500 | {"M": 3, "tol": 0.0} | asym10u/20u / both | 125 | 4330 | -1303 | -1284 | 422 | 3296 | 2 | 369 |
| open_range | break | vsess_450 | {"n": 2, "k": 0.5} | sym8u / both | 449 | 4868 | -1100 | -643 | 2668 | 3172 | 2 | 367 |
| open_range | break_native | vsess_120 | {"n": 2, "k": 0.5} | sym15u / both | 394 | 5790 | 809 | -1370 | 684 | 4105 | 2 | 367 |
| open_range | false_break | urenko_14 | {"M": 1, "k": 0.5} | asym10u/20u / both | 433 | 2504 | 701 | -141 | -115 | 1566 | 2 | 367 |
| open_range | false_break_native | renko_20 | {"M": 1, "k": 0.5} | sym8u / both | 420 | 2670 | 231 | -183 | -1477 | 2468 | 2 | 367 |
| open_range | reject | tick_800 | {"tol": 1.0, "conf": "close"} | sym15u / both | 403 | 6353 | 476 | -605 | -960 | 4974 | 2 | 367 |
| open_range | reject_native | vsess_80 | {"tol": 1.0, "conf": "close"} | sym8u / both | 486 | 6685 | -2083 | -217 | -2884 | 5321 | 2 | 367 |
| open_range | retest | swing_atr_0.6 | {"M": 10, "tol": 0.5} | sym15u / both | 360 | 4800 | 1260 | 1255 | -2074 | 5665 | 1 | 367 |
| open_range | retest_native | dol_1700 | {"M": 10, "tol": 0.5} | sym15u / both | 396 | 4464 | 1014 | 1428 | -3237 | 2332 | 1 | 367 |
| opens | break | pnf_5 | {"n": 1, "k": 0.25} | sym8u / both | 417 | 5574 | 26 | -309 | 880 | 7975 | 2 | 369 |
| opens | break_native | vsess_600 | {"n": 1, "k": 0.25} | sym30u / both | 353 | 6071 | 649 | 200 | 2660 | 6158 | 2 | 369 |
| opens | false_break | pnf_56 | {"M": 3, "k": 0.0} | sym8u / both | 168 | 4705 | -460 | -329 | 1329 | 4754 | 2 | 369 |
| opens | false_break_native | pnf_56 | {"M": 2, "k": 0.5} | sym8u / both | 139 | 4781 | -690 | 144 | 2901 | 3989 | 2 | 369 |
| opens | reject | time_s_15 | {"tol": 1.0, "conf": "body"} | asym15u/30u / both | 349 | 5699 | -312 | 1439 | -2592 | 3753 | 2 | 369 |
| opens | reject_native | trb_400 | {"tol": 0.0, "conf": "close"} | sym15u / both | 344 | 5546 | -263 | 563 | 1910 | 8183 | 1 | 369 |
| opens | retest | vnorm_1500 | {"M": 3, "tol": 0.0} | sym15u / both | 292 | 5037 | -961 | 1561 | -339 | 4486 | 1 | 369 |
| opens | retest_native | vnorm_1500 | {"M": 3, "tol": 0.0} | sym15u / both | 292 | 5037 | -961 | 1561 | -339 | 4486 | 1 | 369 |
| prior_day | break | mrenko_14 | {"n": 1, "k": 0.25} | sym30u / both | 188 | 6470 | 806 | -1588 | 3353 | 5276 | 2 | 369 |
| prior_day | break_native | swing_atr_0.25 | {"n": 1, "k": 0.0} | sym15u / both | 203 | 5918 | 1300 | 387 | 6559 | 6302 | 2 | 369 |
| prior_day | false_break | swing_atr_0.25 | {"M": 1, "k": 0.5} | sym15u / both | 200 | 6361 | 1485 | 894 | 6206 | 6268 | 2 | 369 |
| prior_day | false_break_native | swing_atr_0.25 | {"M": 1, "k": 0.0} | sym15u / both | 202 | 5639 | 1638 | 523 | 6789 | 6233 | 2 | 369 |
| prior_day | reject | dib_6000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 170 | 3323 | 195 | -118 | 844 | 3659 | 1 | 369 |
| prior_day | reject_native | renko_10 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 236 | 3941 | -100 | 955 | 4507 | 4286 | 2 | 369 |
| prior_day | retest | cusum_10 | {"M": 3, "tol": 0.0} | sym15u / both | 208 | 4776 | 180 | -1521 | -450 | 3980 | 1 | 369 |
| prior_day | retest_native | cusum_10 | {"M": 3, "tol": 0.0} | sym15u / both | 208 | 4776 | 180 | -1521 | -450 | 3980 | 1 | 369 |
| profile_nodes | break | tib_25000 | {"n": 1, "k": 0.0} | sym15u / both | 241 | 3760 | -105 | 2744 | 3238 | 4007 | 1 | 369 |
| profile_nodes | break_native | swing_atr_0.15 | {"n": 1, "k": 0.5} | sym15u / both | 295 | 4157 | 1481 | -709 | -2748 | 3147 | 2 | 369 |
| profile_nodes | false_break | tib_25000 | {"M": 3, "k": 0.5} | sym15u / both | 240 | 3719 | 2 | 1783 | 3064 | 3861 | 1 | 369 |
| profile_nodes | false_break_native | cusum_40 | {"M": 1, "k": 0.5} | sym8u / both | 224 | 4514 | -1520 | 711 | -645 | 4653 | 2 | 369 |
| profile_nodes | reject | urenko_20 | {"tol": 1.0, "conf": "close"} | plain60/60 / both | 478 | 3792 | 537 | -2223 | -199 | 2712 | 2 | 369 |
| profile_nodes | reject_native | drb_400 | {"tol": 1.0, "conf": "body"} | sym15u / both | 305 | 4170 | 488 | -242 | -812 | 3982 | 1 | 369 |
| profile_nodes | retest | dol_350 | {"M": 3, "tol": 0.0} | sym15u / both | 242 | 4251 | -587 | -1214 | 1954 | 2715 | 1 | 369 |
| profile_nodes | retest_native | dol_350 | {"M": 3, "tol": 0.0} | sym15u / both | 242 | 4251 | -587 | -1214 | 1954 | 2715 | 1 | 369 |
| profile_va | break | time_s_15 | {"n": 3, "k": 0.0} | sym30u / both | 217 | 3996 | -373 | 2086 | 165 | 2934 | 2 | 369 |
| profile_va | break_native | urenko_14 | {"n": 1, "k": 0.5} | sym8u / both | 371 | 5148 | -151 | -940 | 863 | 5266 | 2 | 369 |
| profile_va | false_break | tm60 | {"M": 1, "k": 0.5} | asym15u/30u / both | 190 | 3555 | 543 | 90 | 1199 | 2542 | 2 | 369 |
| profile_va | false_break_native | tm60 | {"M": 1, "k": 0.5} | asym15u/30u / both | 170 | 3630 | 750 | -1770 | 1720 | 3066 | 2 | 369 |
| profile_va | reject | time_s_10 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 487 | 4134 | 580 | -764 | 1549 | 4242 | 2 | 369 |
| profile_va | reject_native | swing_atr_0.25 | {"tol": 0.5, "conf": "close"} | sym8u / both | 222 | 5177 | -1672 | -530 | -78 | 6694 | 2 | 369 |
| profile_va | retest | mom_20 | {"M": 3, "tol": 0.5} | sym15u / both | 192 | 3856 | 88 | 1356 | 1820 | 3081 | 2 | 369 |
| profile_va | retest_native | swing_atr_0.1 | {"M": 10, "tol": 0.5} | plain60/60 / both | 472 | 5646 | -87 | 79 | 1170 | 3842 | 2 | 369 |
| round | break | vol_500 | {"n": 2, "k": 0.5} | asym20u/10u / both | 505 | 8284 | -852 | -683 | 2764 | 7588 | 2 | 487 |
| round | break_native | vol_350 | {"n": 3, "k": 0.25} | sym30u / both | 480 | 8082 | 547 | 474 | 3963 | 8386 | 2 | 487 |
| round | false_break | vol_500 | {"M": 1, "k": 0.5} | asym10u/20u / both | 531 | 6712 | -926 | -3185 | 1543 | 6684 | 2 | 487 |
| round | false_break_native | dib_3500 | {"M": 1, "k": 0.5} | asym20u/10u / both | 579 | 7357 | -777 | -1171 | -5154 | 8350 | 2 | 487 |
| round | reject | urenko_10 | {"tol": 1.0, "conf": "close"} | sym15u / both | 656 | 8603 | -677 | -3216 | -3967 | 9974 | 2 | 487 |
| round | reject_native | swing_atr_0.1 | {"tol": 0.5, "conf": "close"} | asym20u/10u / both | 627 | 6578 | -2215 | 614 | 572 | 8498 | 2 | 487 |
| round | retest | vsess_120 | {"M": 10, "tol": 0.5} | sym8u / both | 602 | 6345 | -467 | 1846 | 1394 | 5830 | 2 | 487 |
| round | retest_native | vib_25000 | {"M": 10, "tol": 0.5} | sym15u / both | 475 | 6796 | 130 | -2984 | 617 | 3909 | 1 | 487 |
| session_hl | break | cdr_400 | {"n": 1, "k": 0.0} | sym15u / both | 289 | 5222 | 455 | 152 | -732 | 4801 | 1 | 369 |
| session_hl | break_native | cdr_400 | {"n": 1, "k": 0.0} | sym15u / both | 289 | 5222 | 391 | 152 | -732 | 4801 | 1 | 369 |
| session_hl | false_break | tsf_5_200 | {"M": 1, "k": 0.0} | sym15u / both | 304 | 5700 | 445 | 717 | 2007 | 4594 | 1 | 369 |
| session_hl | false_break_native | tsf_5_200 | {"M": 1, "k": 0.0} | sym15u / both | 304 | 5700 | 445 | 717 | 2007 | 4594 | 1 | 369 |
| session_hl | reject | lbrk_4_10 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 723 | 2762 | 1054 | -2325 | -1011 | 1727 | 1 | 369 |
| session_hl | reject_native | dib_40000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 364 | 4887 | -1490 | 1571 | -1284 | 4483 | 1 | 369 |
| session_hl | retest | renko_10 | {"M": 6, "tol": 0.0} | asym20u/10u / both | 398 | 5395 | -994 | -1033 | -525 | 5963 | 2 | 369 |
| session_hl | retest_native | renko_10 | {"M": 6, "tol": 0.0} | asym20u/10u / both | 398 | 5395 | -994 | -1033 | -525 | 5963 | 2 | 369 |
| trendline | break | rng_14 | {"n": 3, "k": 0.25} | sym30u / both | 276 | 4545 | -251 | 2203 | 169 | 4114 | 2 | 369 |
| trendline | break_native | rng_14 | {"n": 1, "k": 0.5} | asym15u/30u / both | 291 | 4015 | 63 | 685 | 1792 | 3154 | 2 | 369 |
| trendline | false_break | pnf_20 | {"M": 3, "k": 0.0} | sym8u / both | 287 | 4301 | 1436 | 831 | 1839 | 6117 | 2 | 369 |
| trendline | false_break_native | pnf_20 | {"M": 3, "k": 0.5} | sym8u / both | 275 | 4692 | 24 | 1618 | 1101 | 5496 | 2 | 369 |
| trendline | reject | anch_R0830_B50 | {"tol": 0.0, "conf": "close"} | sym15u / both | 193 | 4365 | -1173 | -676 | 3045 | 5913 | 1 | 369 |
| trendline | reject_native | anch_R0830_B50 | {"tol": 0.0, "conf": "close"} | sym15u / both | 193 | 4365 | -1117 | -676 | 3045 | 5913 | 1 | 369 |
| trendline | retest | vfp_vol2500 | {"M": 6, "tol": 0.5} | sym15u / both | 203 | 3963 | -17 | 1344 | 476 | 3910 | 1 | 369 |
| trendline | retest_native | vol_6000 | {"M": 10, "tol": 0.5} | sym8u / both | 250 | 4133 | -1484 | 1143 | 2430 | 4860 | 2 | 369 |
| uw_dp | break | rng_10 | {"n": 3, "k": 0.0} | asym20u/10u / both | 222 | 3431 | 0 | 0 | 374 | 2879 | 2 | 369 |
| uw_dp | break_native | tick_300 | {"n": 2, "k": 0.25} | plain60/60 / both | 324 | 3901 | 0 | 0 | -440 | 3278 | 2 | 369 |
| uw_dp | false_break | swing_pct_8 | {"M": 1, "k": 0.0} | sym15u / both | 166 | 2760 | 0 | 0 | 430 | 2509 | 1 | 369 |
| uw_dp | false_break_native | swing_pct_8 | {"M": 1, "k": 0.0} | sym15u / both | 166 | 2760 | 0 | 0 | 430 | 2509 | 1 | 369 |
| uw_dp | reject | vfp_rng40 | {"tol": 0.0, "conf": "close"} | sym15u / both | 129 | 4506 | 0 | 0 | 241 | 3031 | 1 | 369 |
| uw_dp | reject_native | vfp_rng40 | {"tol": 0.0, "conf": "close"} | sym15u / both | 129 | 4506 | 0 | 0 | 241 | 3031 | 1 | 369 |
| uw_dp | retest | wrenko_14 | {"M": 6, "tol": 0.0} | sym8u / both | 135 | 4422 | 0 | 0 | 353 | 4185 | 2 | 369 |
| uw_dp | retest_native | rng_10 | {"M": 3, "tol": 0.5} | asym15u/30u / both | 155 | 4448 | 0 | 0 | 599 | 5392 | 2 | 369 |
| uw_ndx | break | vsess_120 | {"n": 1, "k": 0.5} | asym15u/30u / both | 164 | 3136 | 0 | -374 | 1450 | 3813 | 2 | 369 |
| uw_ndx | break_native | pnf_56 | {"n": 1, "k": 0.0} | sym8u / both | 127 | 3128 | 0 | -546 | 405 | 3823 | 2 | 369 |
| uw_ndx | false_break | pnf_56 | {"M": 1, "k": 0.0} | sym8u / both | 132 | 3610 | 0 | -751 | 396 | 4581 | 2 | 369 |
| uw_ndx | false_break_native | pnf_56 | {"M": 3, "k": 0.5} | sym8u / both | 123 | 3723 | 0 | -835 | 637 | 4863 | 2 | 369 |
| uw_ndx | reject | wrenko_14 | {"tol": 0.5, "conf": "body"} | sym15u / both | 164 | 2550 | 0 | -500 | 237 | 5607 | 2 | 369 |
| uw_ndx | reject_native | tm1800 | {"tol": 0.5, "conf": "body"} | sym15u / both | 102 | 2410 | 0 | -964 | 135 | 3727 | 1 | 369 |
| uw_ndx | retest | dchg_20 | {"M": 3, "tol": 0.0} | sym15u / both | 157 | 3552 | 0 | 364 | 3186 | 2732 | 1 | 369 |
| uw_ndx | retest_native | dchg_20 | {"M": 3, "tol": 0.0} | sym15u / both | 157 | 3552 | 0 | 364 | 3186 | 2732 | 1 | 369 |
| uw_qqq | break | pasl_20 | {"n": 3, "k": 0.0} | sym8u / both | 158 | 4866 | 0 | -723 | 1432 | 5398 | 2 | 369 |
| uw_qqq | break_native | pasl_20 | {"n": 3, "k": 0.0} | sym8u / both | 158 | 4866 | 0 | -723 | 1432 | 5398 | 2 | 369 |
| uw_qqq | false_break | swing_atr_0.6 | {"M": 2, "k": 0.5} | sym15u / both | 224 | 3700 | 0 | 196 | 4339 | 4603 | 1 | 369 |
| uw_qqq | false_break_native | mrenko_14 | {"M": 1, "k": 0.5} | asym15u/30u / both | 196 | 3405 | 0 | -623 | 536 | 4401 | 2 | 369 |
| uw_qqq | reject | rngor_B200 | {"tol": 0.5, "conf": "body"} | sym15u / both | 218 | 4150 | 0 | -273 | 2534 | 3126 | 1 | 369 |
| uw_qqq | reject_native | mrenko_14 | {"tol": 0.5, "conf": "close"} | asym15u/30u / both | 199 | 4884 | 0 | -874 | 557 | 6493 | 2 | 369 |
| uw_qqq | retest | vsess_450 | {"M": 10, "tol": 0.0} | asym10u/20u / both | 199 | 4154 | 0 | -745 | 236 | 5297 | 2 | 369 |
| uw_qqq | retest_native | vsess_450 | {"M": 10, "tol": 0.0} | asym10u/20u / both | 199 | 4154 | 0 | -745 | 236 | 5297 | 2 | 369 |
| vwap | break | tsf_10_120 | {"n": 3, "k": 0.5} | sym15u / both | 300 | 5066 | 1744 | 2102 | 1335 | 5377 | 1 | 369 |
| vwap | break_native | swing_atr_0.15 | {"n": 1, "k": 0.5} | sym8u / both | 443 | 5263 | -105 | 964 | -769 | 6158 | 2 | 369 |
| vwap | false_break | pnf_56 | {"M": 3, "k": 0.0} | sym8u / both | 179 | 4715 | 63 | -174 | 2542 | 4827 | 2 | 369 |
| vwap | false_break_native | pnf_56 | {"M": 3, "k": 0.0} | sym8u / both | 179 | 4715 | 278 | -174 | 2542 | 4827 | 2 | 369 |
| vwap | reject | vol_500 | {"tol": 1.0, "conf": "body"} | asym10u/20u / both | 336 | 6019 | 1125 | -146 | -239 | 7732 | 2 | 369 |
| vwap | reject_native | vnorm_150 | {"tol": 1.0, "conf": "body"} | sym15u / both | 379 | 6884 | 93 | -773 | 2670 | 8896 | 1 | 369 |
| vwap | retest | vrb_400 | {"M": 6, "tol": 0.5} | sym15u / both | 364 | 5402 | 219 | -90 | 1699 | 5388 | 1 | 369 |
| vwap | retest_native | vrb_400 | {"M": 6, "tol": 0.5} | sym15u / both | 369 | 4676 | 125 | 382 | 2643 | 3279 | 1 | 369 |
| vwap_bands | break | pnf_5 | {"n": 3, "k": 0.5} | asym20u/10u / both | 519 | 6687 | 634 | -1486 | 3449 | 5456 | 2 | 369 |
| vwap_bands | break_native | mrenko_20 | {"n": 2, "k": 0.5} | asym20u/10u / both | 493 | 6664 | 1465 | -811 | 6187 | 5774 | 2 | 369 |
| vwap_bands | false_break | pnf_5 | {"M": 1, "k": 0.5} | sym8u / both | 659 | 4836 | 1070 | 53 | -581 | 4220 | 2 | 369 |
| vwap_bands | false_break_native | tick_3200 | {"M": 3, "k": 0.5} | sym8u / both | 419 | 5308 | -523 | -797 | 1777 | 7540 | 2 | 369 |
| vwap_bands | reject | tm60 | {"tol": 1.0, "conf": "close"} | sym15u / both | 498 | 7209 | 138 | -1461 | -774 | 7274 | 2 | 369 |
| vwap_bands | reject_native | tm60 | {"tol": 0.5, "conf": "close"} | sym15u / both | 505 | 7078 | 213 | -421 | 4075 | 5878 | 2 | 369 |
| vwap_bands | retest | vsess_450 | {"M": 3, "tol": 0.5} | sym30u / both | 471 | 6136 | -230 | 1469 | 2576 | 4825 | 2 | 369 |
| vwap_bands | retest_native | vsess_450 | {"M": 3, "tol": 0.5} | sym30u / both | 481 | 6797 | -241 | -86 | 2150 | 5483 | 2 | 369 |
| week_month | break | renko_14 | {"n": 1, "k": 0.5} | asym20u/10u / both | 81 | 2684 | 577 | 625 | -670 | 1745 | 2 | 369 |
| week_month | break_native | renko_14 | {"n": 1, "k": 0.5} | asym20u/10u / both | 81 | 3092 | 228 | -190 | -164 | 2293 | 2 | 369 |
| week_month | false_break | tib_1200 | {"M": 1, "k": 0.0} | sym15u / both | 77 | 2427 | -395 | -156 | 1122 | 1884 | 1 | 369 |
| week_month | false_break_native | tib_1200 | {"M": 1, "k": 0.0} | sym15u / both | 77 | 2427 | -395 | -156 | 1122 | 1884 | 1 | 369 |
| week_month | reject | wrenko_10 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 71 | 1911 | 719 | -775 | 1482 | 1496 | 2 | 369 |
| week_month | reject_native | mrenko_10 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 85 | 2215 | 295 | -226 | -1069 | 2264 | 2 | 369 |
| week_month | retest | rng_10 | {"M": 6, "tol": 0.5} | sym15u / both | 80 | 2596 | 90 | -1765 | -1604 | 1598 | 2 | 369 |
| week_month | retest_native | tick_300 | {"M": 3, "tol": 0.5} | sym8u / both | 68 | 2858 | 1034 | 105 | -852 | 1578 | 2 | 369 |
| zones | break | rng_14 | {"n": 1, "k": 0.25} | sym8u / both | 258 | 3168 | -553 | -1075 | -778 | 2957 | 2 | 369 |
| zones | break_native | swing_pct_8 | {"n": 3, "k": 0.5} | sym15u / both | 157 | 3433 | -813 | -1533 | -456 | 4515 | 1 | 369 |
| zones | false_break | urenko_28 | {"M": 1, "k": 0.0} | sym8u / both | 172 | 3090 | 872 | 1937 | -2566 | 3074 | 2 | 369 |
| zones | false_break_native | dlt_45 | {"M": 1, "k": 0.5} | sym30u / both | 144 | 3507 | 511 | -1059 | -2712 | 2632 | 2 | 369 |
| zones | reject | tm600 | {"tol": 1.0, "conf": "close"} | sym8u / both | 152 | 2470 | 130 | -559 | 3477 | 2210 | 2 | 369 |
| zones | reject_native | anch_R0830_B25 | {"tol": 0.5, "conf": "body"} | sym15u / both | 144 | 3506 | -498 | -1740 | 2990 | 3437 | 1 | 369 |
| zones | retest | rng_14 | {"M": 10, "tol": 0.5} | sym8u / both | 208 | 3198 | -1554 | -825 | -689 | 2586 | 2 | 369 |
| zones | retest_native | vrb_1200 | {"M": 10, "tol": 0.5} | sym15u / both | 148 | 3375 | 216 | -1398 | 298 | 3696 | 1 | 369 |

### NYPM (level modules)
| module | variant (entry type / definition) | best bar row | params | bracket / side | trades L6M | L6M pts | 2023 | 2024 | 2025 | 2026 | pass | bar rows with data |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| sdx15 | break | kagi_112 | {"d": "E", "F": 9, "n": 1} | plain60/60 / both | 82 | 693 | -404 | 657 | 523 | 30 | 1 | 369 |
| sdx15 | lim_mid | vfp_t15m | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 207 | 4138 | -301 | -1833 | 3154 | 3853 | 1 | 369 |
| sdx15 | lim_prox | dib_3500 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 211 | 4594 | -142 | -1792 | -2175 | 4608 | 1 | 369 |
| sdx15 | rej | tsf_5_50 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 185 | 2999 | 1864 | -411 | -1602 | 2887 | 1 | 369 |
| sdx15 | rej_flow | rngor_B500 | {"d": "E", "F": 9} | sym15u / both | 147 | 2538 | -105 | -854 | 779 | 2399 | 1 | 369 |
| sdx15 | rej_native | swing_atr_0.4 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 181 | 4125 | -32 | 507 | 1180 | 4452 | 1 | 369 |
| sdx15 | rej_zone | rng_56 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 190 | 4546 | 51 | 187 | -481 | 4555 | 1 | 369 |
| sdx15 | retest | kagi_112 | {"d": "E", "M": 6, "tol": 0.5} | plain60/60 / both | 36 | 497 | -432 | 398 | -150 | 70 | 1 | 369 |
| sdx3 | break | rngor_B030 | {"d": "E", "F": 9, "n": 1} | plain60/60 / short | 148 | 2275 | -857 | 44 | -208 | 1895 | 1 | 369 |
| sdx3 | lim_mid | mom_10 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 335 | 3224 | 285 | -3139 | -4576 | 3174 | 1 | 369 |
| sdx3 | lim_prox | vib_2000 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 390 | 3988 | 1994 | -1756 | -4769 | 3834 | 1 | 369 |
| sdx3 | rej | tsf_25_150 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 133 | 2751 | 2102 | -1384 | -369 | 2156 | 1 | 369 |
| sdx3 | rej_flow | volor_B200 | {"d": "E", "F": 9} | sym15u / both | 214 | 2847 | -364 | -2077 | -2866 | 1757 | 1 | 369 |
| sdx3 | rej_native | vfp_t15m | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 201 | 4060 | -147 | 389 | -1156 | 3558 | 1 | 369 |
| sdx3 | rej_zone | tsf_10_120 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 374 | 4249 | -1572 | 1376 | -3168 | 4800 | 1 | 369 |
| sdx3 | retest | swing_pct_12 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / short | 83 | 1545 | -533 | 1182 | 456 | 1380 | 1 | 369 |
| sdx30 | break | kagi_112 | {"d": "A", "F": 9, "n": 1} | plain60/60 / both | 37 | 75 | -721 | 634 | -248 | -497 | 1 | 369 |
| sdx30 | lim_mid | tsf_2_2000 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 204 | 2302 | 95 | -2262 | -530 | 1271 | 1 | 369 |
| sdx30 | lim_prox | dol_6000 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 199 | 3042 | -219 | -1016 | 531 | 2612 | 1 | 369 |
| sdx30 | rej | tsf_2_1200 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / short | 104 | 1231 | 60 | -833 | -582 | 784 | 1 | 369 |
| sdx30 | rej_flow | tsf_25_150 | {"d": "E", "F": 9} | sym15u / both | 35 | 1326 | -175 | -749 | 877 | 264 | 1 | 369 |
| sdx30 | rej_native | volor_B030 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 269 | 2452 | -355 | -979 | -138 | 1620 | 1 | 369 |
| sdx30 | rej_zone | mrenko_80 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 57 | 3495 | -353 | -627 | 874 | 2610 | 1 | 369 |
| sdx5 | break | kagi_56 | {"d": "E", "F": 9, "n": 1} | sym15u / short | 90 | 1699 | -702 | 485 | -4 | 835 | 1 | 369 |
| sdx5 | lim_mid | vrb_700 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 720 | 2734 | 720 | 3 | -3881 | 2478 | 1 | 369 |
| sdx5 | lim_prox | lbrk_5_10 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 438 | 2626 | -666 | -899 | 37 | 1803 | 1 | 369 |
| sdx5 | rej | vrb_240 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / short | 262 | 2521 | -220 | 1136 | -393 | 2008 | 1 | 369 |
| sdx5 | rej_flow | dol_500 | {"d": "A", "F": 0} | sym15u / both | 97 | 1766 | 159 | -855 | -1246 | 2358 | 1 | 369 |
| sdx5 | rej_native | vfp_vol2500 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 555 | 2913 | 2097 | -199 | -3612 | 3497 | 1 | 369 |
| sdx5 | rej_zone | vol_4000 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 362 | 3759 | 51 | -2567 | -2706 | 5488 | 1 | 369 |
| sdx5 | retest | kagi_20 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 82 | 1774 | -756 | -147 | -45 | 2087 | 1 | 369 |
| sdx60 | break | kagi_80 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 30 | 384 | 10 | 407 | 778 | 289 | 1 | 369 |
| sdx60 | lim_mid | swing_pct_8 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / short | 158 | 2069 | 172 | -1085 | -80 | 2408 | 1 | 369 |
| sdx60 | lim_prox | trb_10000 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / short | 67 | 1891 | 173 | 490 | -1232 | 1313 | 1 | 369 |
| sdx60 | rej | sessrng_B500 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 181 | 1164 | -109 | -1211 | 1037 | 1561 | 1 | 369 |
| sdx60 | rej_flow | vfp_vol1000 | {"d": "E", "F": 9} | sym15u / short | 30 | 770 | 19 | -111 | -16 | 1139 | 1 | 369 |
| sdx60 | rej_native | volor_B030 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 179 | 1327 | 494 | -778 | 130 | 1127 | 1 | 369 |
| sdx60 | rej_zone | tm3600 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 72 | 2676 | 119 | 118 | -1586 | 2417 | 1 | 369 |
| sdx_renko28 | break | swing_atr_0.6 | {"d": "E", "F": 9, "n": 1} | sym15u / short | 130 | 2196 | -1790 | 1230 | 187 | 1423 | 1 | 369 |
| sdx_renko28 | lim_mid | vfp_rng16 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 651 | 3979 | 1296 | -1516 | 2248 | 4080 | 1 | 369 |
| sdx_renko28 | lim_prox | kagi_56 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 285 | 3300 | 213 | 469 | 2009 | 5781 | 1 | 369 |
| sdx_renko28 | rej | dol_500 | {"d": "E", "F": 0, "tol": 0.5} | plain60/60 / both | 537 | 5198 | -406 | -1538 | 809 | 6421 | 1 | 369 |
| sdx_renko28 | rej_flow | trb_700 | {"d": "E", "F": 9} | sym15u / short | 114 | 2197 | 304 | 389 | -656 | 1645 | 1 | 369 |
| sdx_renko28 | rej_native | volor_B500 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 691 | 4153 | -458 | -1204 | 2099 | 5934 | 1 | 369 |
| sdx_renko28 | rej_zone | volor_B500 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 691 | 4153 | -458 | -1204 | 2099 | 5934 | 1 | 369 |
| sdx_renko28 | retest | swing_pct_12 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / short | 107 | 1513 | -939 | 272 | 1607 | 3 | 1 | 369 |
| sdx_rng28 | break | sessrng_B050 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 287 | 4666 | -1155 | 1282 | 65 | 5083 | 1 | 369 |
| sdx_rng28 | lim_mid | tsf_10_30 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 345 | 4434 | -1699 | -1015 | -3535 | 5902 | 1 | 369 |
| sdx_rng28 | lim_prox | trb_400 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 1039 | 4227 | 75 | -34 | -1750 | 5334 | 1 | 369 |
| sdx_rng28 | rej | sessrng_B130 | {"d": "E", "F": 0, "tol": 0.5} | sym15u / short | 155 | 2519 | 993 | 608 | -3009 | 1230 | 1 | 369 |
| sdx_rng28 | rej_flow | trend_10 | {"d": "E", "F": 0} | sym15u / both | 223 | 2649 | 268 | -1445 | 2200 | 812 | 1 | 369 |
| sdx_rng28 | rej_native | trb_2000 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 733 | 5151 | -1966 | -85 | -422 | 2702 | 1 | 369 |
| sdx_rng28 | rej_zone | trb_2000 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 733 | 5151 | -1966 | -85 | -422 | 2702 | 1 | 369 |
| sdx_rng28 | retest | vfp_t5m | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 209 | 3215 | -949 | 611 | -1013 | 2615 | 1 | 369 |
| sdx_vol1100 | break | tsf_2_2000 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 256 | 4368 | -2802 | 899 | -462 | 2922 | 1 | 369 |
| sdx_vol1100 | lim_mid | kagi_56 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 275 | 3582 | -268 | -791 | -2605 | 4624 | 1 | 369 |
| sdx_vol1100 | lim_prox | volor_B500 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 1020 | 3867 | 535 | -461 | -2029 | 4907 | 1 | 369 |
| sdx_vol1100 | rej | rv_12_8 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 837 | 3900 | 658 | -3776 | 1643 | 4601 | 1 | 369 |
| sdx_vol1100 | rej_flow | rngor_B500 | {"d": "E", "F": 9} | sym15u / both | 307 | 3199 | -485 | -1630 | 139 | 3278 | 1 | 369 |
| sdx_vol1100 | rej_native | rv_12_8 | {"d": "E", "F": 9, "tol": 0.5} | plain60/60 / both | 841 | 4150 | 383 | -2646 | 273 | 4500 | 1 | 369 |
| sdx_vol1100 | rej_zone | rv_12_8 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 841 | 4150 | 383 | -2646 | 273 | 4500 | 1 | 369 |
| sdx_vol1100 | retest | dol_6000 | {"d": "E", "M": 6, "tol": 0.5} | sym15u / both | 227 | 3437 | -1140 | -704 | 968 | 4601 | 1 | 369 |
| fib15 | break | urenko_10 | {"n": 1, "k": 0.5} | sym30u / short | 139 | 4065 | -378 | 767 | 386 | 4634 | 2 | 369 |
| fib15 | break_native | urenko_10 | {"n": 1, "k": 0.5} | sym30u / short | 143 | 3931 | -807 | 1178 | 491 | 4660 | 2 | 369 |
| fib15 | false_break | time_s_45 | {"M": 1, "k": 0.0} | sym15u / short | 134 | 3485 | -685 | -905 | 709 | 4240 | 1 | 369 |
| fib15 | false_break_native | urenko_14 | {"M": 1, "k": 0.5} | asym10u/20u / both | 317 | 3797 | 654 | -3612 | -545 | 3109 | 2 | 369 |
| fib15 | pullback | anch_L0200_B50 | {"tol": 0.0, "conf": "close"} | sym15u / both | 146 | 2537 | 38 | 763 | -1653 | 1759 | 1 | 369 |
| fib15 | pullback_native | anch_L0200_B50 | {"tol": 0.0, "conf": "close"} | sym15u / both | 146 | 2537 | 38 | 763 | -1653 | 1759 | 1 | 369 |
| fib15 | reject | wrenko_14 | {"tol": 0.0, "conf": "close"} | sym8u / both | 246 | 4144 | 510 | -2720 | 2007 | 5507 | 2 | 369 |
| fib15 | reject_native | urenko_14 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 294 | 4584 | -969 | -1071 | -892 | 5424 | 2 | 369 |
| fib15 | retest | trb_240 | {"M": 3, "tol": 0.0} | sym15u / both | 372 | 4012 | -1755 | -1138 | -2038 | 2975 | 1 | 369 |
| fib15 | retest_native | urenko_14 | {"M": 3, "tol": 0.5} | asym20u/10u / short | 134 | 4095 | -120 | -602 | -331 | 4881 | 2 | 369 |
| fib5 | break | drb_700 | {"n": 2, "k": 0.25} | sym15u / both | 288 | 5454 | 1633 | 3169 | 1237 | 6533 | 1 | 369 |
| fib5 | break_native | drb_700 | {"n": 2, "k": 0.25} | sym15u / both | 294 | 5957 | 1611 | 1641 | 2147 | 5578 | 1 | 369 |
| fib5 | false_break | trb_2000 | {"M": 3, "k": 0.5} | sym15u / both | 273 | 5281 | -115 | -434 | 2246 | 5957 | 1 | 369 |
| fib5 | false_break_native | tick_800 | {"M": 3, "k": 0.5} | sym15u / both | 283 | 5266 | -894 | 115 | 1094 | 7007 | 1 | 369 |
| fib5 | pullback | urenko_28 | {"tol": 1.0, "conf": "body"} | sym15u / both | 177 | 2745 | 927 | 815 | -218 | 2230 | 2 | 369 |
| fib5 | pullback_native | drb_400 | {"tol": 0.5, "conf": "body"} | sym15u / both | 285 | 2734 | -787 | 917 | -2068 | 1989 | 1 | 369 |
| fib5 | reject | vsess_200 | {"tol": 0.5, "conf": "body"} | sym8u / both | 285 | 6289 | -371 | 1437 | -1282 | 4830 | 2 | 369 |
| fib5 | reject_native | vol_500 | {"tol": 0.0, "conf": "close"} | sym15u / both | 274 | 5828 | -819 | 224 | 1500 | 3983 | 1 | 369 |
| fib5 | retest | dol_750 | {"M": 3, "tol": 0.5} | sym8u / both | 291 | 5113 | -82 | -2297 | 382 | 3097 | 2 | 369 |
| fib5 | retest_native | dib_2000 | {"M": 3, "tol": 0.0} | sym15u / both | 320 | 4654 | -1449 | -943 | 319 | 3902 | 1 | 369 |
| fib60 | break | urenko_20 | {"n": 1, "k": 0.25} | asym20u/10u / both | 163 | 4150 | -947 | 1466 | -1260 | 3182 | 2 | 369 |
| fib60 | break_native | urenko_20 | {"n": 1, "k": 0.0} | asym10u/20u / both | 159 | 3742 | -922 | 524 | -1086 | 2576 | 2 | 369 |
| fib60 | false_break | rng_10 | {"M": 2, "k": 0.5} | sym15u / both | 242 | 3422 | -1420 | -398 | -943 | 3829 | 1 | 369 |
| fib60 | false_break_native | urenko_20 | {"M": 1, "k": 0.0} | sym8u / both | 218 | 3355 | -283 | -803 | -1879 | 2388 | 2 | 369 |
| fib60 | pullback | tick_300 | {"tol": 1.0, "conf": "body"} | plain60/60 / short | 122 | 1350 | -490 | -176 | 168 | 1147 | 1 | 369 |
| fib60 | pullback_native | tick_300 | {"tol": 0.5, "conf": "body"} | plain60/60 / short | 126 | 1344 | -501 | -373 | 364 | 1152 | 1 | 369 |
| fib60 | reject | vib_400 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 430 | 3691 | -673 | -1126 | -1933 | 3125 | 1 | 369 |
| fib60 | reject_native | renko_28 | {"tol": 1.0, "conf": "body"} | sym15u / both | 136 | 2932 | -434 | 1783 | -20 | 2164 | 1 | 369 |
| fib60 | retest | vib_1200 | {"M": 6, "tol": 0.5} | sym15u / both | 231 | 3703 | -145 | -5 | 635 | 3658 | 1 | 369 |
| fib60 | retest_native | mrenko_20 | {"M": 3, "tol": 0.5} | asym20u/10u / both | 130 | 3401 | 423 | 522 | 781 | 1846 | 2 | 369 |
| fibr_dev | break | tm420 | {"n": 3, "k": 0.5} | sym15u / both | 286 | 5840 | -1477 | 6 | -302 | 4817 | 1 | 369 |
| fibr_dev | break_native | dlt_150 | {"n": 3, "k": 0.5} | sym15u / both | 316 | 4162 | -221 | -1240 | -22 | 4827 | 1 | 369 |
| fibr_dev | false_break | renko_10 | {"M": 3, "k": 0.5} | asym20u/10u / both | 547 | 3074 | -1447 | -1556 | -381 | 3901 | 2 | 369 |
| fibr_dev | false_break_native | vsess_120 | {"M": 1, "k": 0.5} | sym15u / both | 285 | 5351 | -16 | 3711 | -121 | 4820 | 2 | 369 |
| fibr_dev | reject | vsess_300 | {"tol": 0.5, "conf": "close"} | asym20u/10u / both | 326 | 4870 | -1204 | -2030 | -1242 | 4643 | 2 | 369 |
| fibr_dev | reject_native | rng_10 | {"tol": 0.0, "conf": "body"} | asym15u/30u / both | 362 | 4488 | -1137 | -2550 | -1280 | 5040 | 2 | 369 |
| fibr_dev | retest | tsf_5_1200 | {"M": 6, "tol": 0.5} | plain60/60 / both | 435 | 3723 | -543 | -245 | -71 | 3358 | 1 | 369 |
| fibr_dev | retest_native | rng_28 | {"M": 3, "tol": 0.5} | plain60/60 / both | 795 | 3595 | 1353 | -660 | 1806 | 1945 | 2 | 369 |
| fibr_ib | break | dlt_100 | {"n": 3, "k": 0.5} | sym15u / both | 261 | 5071 | -680 | -216 | 1018 | 5290 | 1 | 369 |
| fibr_ib | break_native | tick_500 | {"n": 3, "k": 0.0} | asym10u/20u / both | 259 | 4459 | -704 | 630 | 101 | 5575 | 2 | 369 |
| fibr_ib | false_break | trb_1200 | {"M": 1, "k": 0.0} | sym15u / both | 253 | 4121 | -1039 | -922 | -2846 | 5732 | 1 | 369 |
| fibr_ib | false_break_native | mrenko_20 | {"M": 1, "k": 0.5} | sym15u / both | 246 | 4146 | 17 | -2291 | 840 | 4923 | 2 | 369 |
| fibr_ib | reject | vol_500 | {"tol": 0.0, "conf": "close"} | asym20u/10u / both | 274 | 3527 | -201 | -1200 | 4259 | 3690 | 2 | 369 |
| fibr_ib | reject_native | vol_500 | {"tol": 0.0, "conf": "close"} | asym20u/10u / both | 274 | 3527 | -201 | -1200 | 4259 | 3690 | 2 | 369 |
| fibr_ib | retest | dltor_B080 | {"M": 3, "tol": 0.0} | sym15u / both | 233 | 4110 | -2991 | -1502 | -1483 | 4638 | 1 | 369 |
| fibr_ib | retest_native | tsf_2_700 | {"M": 6, "tol": 0.5} | sym15u / both | 255 | 4366 | -70 | 1138 | 79 | 4343 | 1 | 369 |
| fibr_on | break | entropy_B130 | {"n": 3, "k": 0.5} | sym15u / both | 214 | 3455 | -1251 | 1686 | 1793 | 2370 | 1 | 369 |
| fibr_on | break_native | tick_800 | {"n": 3, "k": 0.5} | asym10u/20u / both | 235 | 3698 | -1237 | 670 | 191 | 1831 | 2 | 369 |
| fibr_on | false_break | lbrk_4_40 | {"M": 1, "k": 0.0} | sym15u / both | 201 | 2690 | -940 | -532 | -1545 | 4022 | 1 | 369 |
| fibr_on | false_break_native | lbrk_4_40 | {"M": 1, "k": 0.0} | sym15u / both | 201 | 2690 | -940 | -532 | -1545 | 4022 | 1 | 369 |
| fibr_on | reject | vsess_600 | {"tol": 0.0, "conf": "body"} | sym8u / both | 327 | 4816 | -680 | 2527 | -1725 | 4023 | 2 | 369 |
| fibr_on | reject_native | vsess_600 | {"tol": 0.0, "conf": "body"} | sym8u / both | 327 | 4816 | -680 | 2527 | -1725 | 4023 | 2 | 369 |
| fibr_on | retest | renko_14 | {"M": 3, "tol": 0.5} | sym30u / both | 159 | 3503 | -404 | 1165 | -237 | 2098 | 2 | 369 |
| fibr_on | retest_native | dol_2600 | {"M": 10, "tol": 0.5} | sym15u / both | 218 | 4101 | -1837 | 1375 | 655 | 5579 | 1 | 369 |
| fibr_or | break | volor_B320 | {"n": 2, "k": 0.25} | sym15u / both | 225 | 4262 | 817 | -334 | 2355 | 3432 | 1 | 369 |
| fibr_or | break_native | mom_14 | {"n": 3, "k": 0.25} | asym20u/10u / both | 241 | 4421 | -25 | 360 | -498 | 2733 | 2 | 369 |
| fibr_or | false_break | renko_40 | {"M": 1, "k": 0.5} | sym8u / both | 204 | 3212 | -1525 | 96 | -2704 | 3700 | 2 | 369 |
| fibr_or | false_break_native | renko_14 | {"M": 1, "k": 0.5} | asym10u/20u / both | 247 | 2906 | -72 | -55 | -1083 | 1423 | 2 | 369 |
| fibr_or | reject | dltor_B080 | {"tol": 0.5, "conf": "body"} | sym15u / both | 219 | 3742 | 568 | 174 | -951 | 2888 | 1 | 369 |
| fibr_or | reject_native | vsess_200 | {"tol": 1.0, "conf": "close"} | sym8u / both | 253 | 3796 | 1309 | -711 | -2270 | 2585 | 2 | 369 |
| fibr_or | retest | swing_atr_0.1 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 266 | 2996 | -491 | 2131 | -3255 | 2356 | 2 | 369 |
| fibr_or | retest_native | dib_15000 | {"M": 10, "tol": 0.5} | sym15u / both | 223 | 3519 | -276 | -921 | -282 | 3167 | 1 | 369 |
| fibr_pd | break | vfp_rng16 | {"n": 2, "k": 0.25} | plain60/60 / both | 439 | 2945 | -798 | 543 | -2719 | 2087 | 1 | 369 |
| fibr_pd | break_native | vfp_rng16 | {"n": 2, "k": 0.25} | sym15u / both | 434 | 3768 | -859 | 513 | -2779 | 2421 | 1 | 369 |
| fibr_pd | false_break | time_s_5 | {"M": 2, "k": 0.5} | asym20u/10u / both | 440 | 3124 | 622 | 637 | -1340 | 2235 | 2 | 369 |
| fibr_pd | false_break_native | rv_12_8 | {"M": 2, "k": 0.5} | sym15u / both | 291 | 2676 | -1611 | 1063 | 2171 | 2503 | 1 | 369 |
| fibr_pd | reject | pnf_5 | {"tol": 1.0, "conf": "close"} | asym10u/20u / both | 204 | 3250 | -96 | 463 | -1341 | 4182 | 2 | 369 |
| fibr_pd | reject_native | dchg_112 | {"tol": 0.5, "conf": "body"} | sym15u / both | 132 | 3636 | -864 | -62 | -1157 | 2549 | 1 | 369 |
| fibr_pd | retest | rng_10 | {"M": 6, "tol": 0.5} | asym20u/10u / both | 296 | 2852 | -998 | -1350 | -403 | 2990 | 2 | 369 |
| fibr_pd | retest_native | trend_80 | {"M": 10, "tol": 0.5} | sym15u / both | 153 | 3064 | -1434 | 1651 | -2201 | 3131 | 1 | 369 |
| piv_cama | break | tsf_2_700 | {"n": 2, "k": 0.25} | sym15u / both | 217 | 3325 | 165 | 3952 | 1671 | 4519 | 1 | 369 |
| piv_cama | break_native | time_s_15 | {"n": 3, "k": 0.5} | sym15u / both | 268 | 3763 | 1723 | 476 | -1879 | 4281 | 2 | 369 |
| piv_cama | false_break | rng_14 | {"M": 1, "k": 0.5} | sym30u / both | 217 | 3543 | -910 | 1346 | -790 | 2769 | 2 | 369 |
| piv_cama | false_break_native | rng_14 | {"M": 2, "k": 0.5} | sym30u / both | 224 | 3772 | -3046 | -425 | -1892 | 3843 | 2 | 369 |
| piv_cama | reject | tsf_2_100 | {"tol": 0.5, "conf": "body"} | sym15u / both | 247 | 3149 | 1430 | -1551 | -697 | 5269 | 1 | 369 |
| piv_cama | reject_native | rng_14 | {"tol": 0.0, "conf": "close"} | asym20u/10u / both | 261 | 2897 | 486 | 1012 | -1793 | 2561 | 2 | 369 |
| piv_cama | retest | swing_atr_0.1 | {"M": 10, "tol": 0.5} | asym20u/10u / both | 268 | 3561 | -222 | 993 | -2742 | 3492 | 2 | 369 |
| piv_cama | retest_native | swing_atr_0.1 | {"M": 10, "tol": 0.5} | asym20u/10u / both | 271 | 3393 | -1117 | 600 | -2076 | 3274 | 2 | 369 |
| piv_floor | break | renko_28 | {"n": 3, "k": 0.25} | sym8u / both | 173 | 2872 | -1186 | 1998 | -2509 | 1566 | 2 | 369 |
| piv_floor | break_native | mom_56 | {"n": 3, "k": 0.5} | sym15u / both | 165 | 3215 | -1002 | 882 | -641 | 2620 | 1 | 369 |
| piv_floor | false_break | renko_10 | {"M": 1, "k": 0.5} | asym15u/30u / both | 184 | 2213 | 737 | 114 | -2916 | 1001 | 2 | 369 |
| piv_floor | false_break_native | cusum_10 | {"M": 1, "k": 0.5} | asym15u/30u / both | 186 | 3184 | -2 | 683 | -3164 | 4800 | 2 | 369 |
| piv_floor | reject | kagi_14 | {"tol": 1.0, "conf": "body"} | sym8u / both | 185 | 2861 | -914 | -554 | -706 | 2889 | 2 | 369 |
| piv_floor | reject_native | anch_L0200_B25 | {"tol": 1.0, "conf": "body"} | sym15u / both | 215 | 4755 | 411 | 2328 | -3907 | 4862 | 1 | 369 |
| piv_floor | retest | renko_10 | {"M": 10, "tol": 0.5} | sym30u / both | 164 | 2398 | -61 | -2286 | -1219 | 1629 | 2 | 369 |
| piv_floor | retest_native | vol_1700 | {"M": 6, "tol": 0.5} | asym20u/10u / both | 170 | 2715 | -1193 | 1959 | -4686 | 3120 | 2 | 369 |
| piv_wf | break | tick_500 | {"n": 3, "k": 0.25} | asym10u/20u / both | 222 | 4158 | -647 | 2145 | -509 | 4754 | 2 | 369 |
| piv_wf | break_native | tick_500 | {"n": 3, "k": 0.0} | asym10u/20u / both | 215 | 3787 | -1728 | 1576 | -218 | 3649 | 2 | 369 |
| piv_wf | false_break | pasl_56 | {"M": 1, "k": 0.0} | sym8u / both | 227 | 3485 | -963 | 778 | 942 | 2430 | 2 | 369 |
| piv_wf | false_break_native | pasl_56 | {"M": 1, "k": 0.0} | sym8u / both | 227 | 3485 | -963 | 778 | 942 | 2430 | 2 | 369 |
| piv_wf | reject | vrb_1200 | {"tol": 0.0, "conf": "close"} | plain60/60 / both | 418 | 3079 | 2011 | -84 | -469 | 1948 | 2 | 369 |
| piv_wf | reject_native | vrb_1200 | {"tol": 0.0, "conf": "close"} | plain60/60 / both | 418 | 3079 | 2011 | -84 | -469 | 1948 | 2 | 369 |
| piv_wf | retest | vol_350 | {"M": 3, "tol": 0.0} | asym15u/30u / both | 199 | 3078 | -743 | 3445 | 1071 | 6623 | 2 | 369 |
| piv_wf | retest_native | vrb_1200 | {"M": 3, "tol": 0.5} | asym20u/10u / both | 214 | 3335 | -1232 | 2061 | -3025 | 3309 | 2 | 369 |
| swcluster | break | dltor_B030 | {"n": 2, "k": 0.25} | sym15u / both | 51 | 2170 | -961 | -414 | 557 | 2616 | 1 | 369 |
| swcluster | break_native | tib_1200 | {"n": 2, "k": 0.5} | asym10u/20u / both | 55 | 1981 | -413 | -250 | -75 | 2624 | 2 | 369 |
| swcluster | false_break | vsess_600 | {"M": 1, "k": 0.5} | asym10u/20u / both | 53 | 1301 | -228 | -337 | -1082 | 1001 | 2 | 369 |
| swcluster | false_break_native | mrenko_112 | {"M": 1, "k": 0.0} | sym15u / both | 37 | 1207 | -1095 | 1189 | -264 | 1110 | 1 | 369 |
| swcluster | reject | tick_500 | {"tol": 1.0, "conf": "body"} | sym8u / both | 54 | 2015 | 28 | 546 | 1068 | 2032 | 2 | 369 |
| swcluster | reject_native | vsess_80 | {"tol": 1.0, "conf": "close"} | sym8u / both | 64 | 2164 | 828 | -183 | -29 | 3170 | 2 | 369 |
| swcluster | retest | vol_750 | {"M": 10, "tol": 0.5} | sym15u / both | 40 | 1838 | -81 | 920 | 499 | 752 | 2 | 369 |
| swcluster | retest_native | drb_700 | {"M": 10, "tol": 0.5} | sym15u / both | 43 | 1920 | 15 | 166 | 1327 | 1299 | 1 | 369 |
| swsr15 | break | time_m_20 | {"n": 1, "k": 0.0} | sym15u / both | 166 | 3668 | -2883 | -1482 | -14 | 3369 | 1 | 369 |
| swsr15 | break_native | swing_atr_0.25 | {"n": 1, "k": 0.25} | sym15u / both | 244 | 4734 | 1520 | -2692 | 1016 | 4662 | 2 | 369 |
| swsr15 | false_break | pasl_56 | {"M": 2, "k": 0.5} | sym8u / both | 237 | 4412 | -1184 | 135 | 2943 | 2738 | 2 | 369 |
| swsr15 | false_break_native | pasl_56 | {"M": 2, "k": 0.0} | sym8u / both | 237 | 4171 | -1082 | 310 | 2852 | 2497 | 2 | 369 |
| swsr15 | reject | rngor_B320 | {"tol": 1.0, "conf": "body"} | sym15u / short | 138 | 4307 | 106 | 117 | 923 | 4339 | 1 | 369 |
| swsr15 | reject_native | volor_B320 | {"tol": 0.5, "conf": "body"} | sym15u / both | 234 | 4589 | -493 | 619 | 1034 | 3151 | 1 | 369 |
| swsr15 | retest | tsf_2_200 | {"M": 3, "tol": 0.0} | sym15u / both | 207 | 3995 | -575 | 301 | -635 | 3208 | 1 | 369 |
| swsr15 | retest_native | tsf_2_200 | {"M": 3, "tol": 0.0} | sym15u / both | 207 | 3995 | -575 | 301 | -635 | 3208 | 1 | 369 |
| swsr5 | break | vrb_1200 | {"n": 1, "k": 0.5} | sym15u / both | 270 | 5624 | 1255 | -598 | -133 | 7036 | 2 | 369 |
| swsr5 | break_native | vrb_1200 | {"n": 1, "k": 0.25} | sym8u / both | 326 | 6233 | -576 | 694 | -1807 | 7341 | 2 | 369 |
| swsr5 | false_break | swing_atr_0.1 | {"M": 3, "k": 0.5} | asym20u/10u / both | 371 | 4559 | -694 | -151 | 1526 | 3980 | 2 | 369 |
| swsr5 | false_break_native | swing_atr_0.1 | {"M": 1, "k": 0.5} | asym20u/10u / both | 368 | 4906 | -671 | -15 | 1944 | 4524 | 2 | 369 |
| swsr5 | reject | tib_2000 | {"tol": 0.5, "conf": "body"} | sym15u / both | 290 | 4874 | 810 | -1129 | -3662 | 6000 | 1 | 369 |
| swsr5 | reject_native | dib_2000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 316 | 4855 | -1006 | -2814 | 1 | 6421 | 1 | 369 |
| swsr5 | retest | mrenko_20 | {"M": 10, "tol": 0.5} | asym10u/20u / both | 233 | 4454 | -1674 | -1022 | 876 | 5025 | 2 | 369 |
| swsr5 | retest_native | drb_400 | {"M": 10, "tol": 0.5} | sym15u / both | 331 | 4891 | 1457 | -2509 | 801 | 4161 | 1 | 369 |
| swsr60 | break | vrb_10000 | {"n": 2, "k": 0.25} | sym15u / both | 120 | 2607 | -1646 | 597 | -1904 | 2455 | 1 | 369 |
| swsr60 | break_native | dchg_40 | {"n": 3, "k": 0.5} | sym15u / both | 163 | 2881 | -1423 | 835 | -272 | 3349 | 1 | 369 |
| swsr60 | false_break | mom_20 | {"M": 1, "k": 0.5} | sym8u / both | 169 | 2473 | -570 | 989 | -506 | 3769 | 2 | 369 |
| swsr60 | false_break_native | renko_28 | {"M": 1, "k": 0.5} | sym15u / both | 160 | 2524 | -60 | -21 | -1678 | 1283 | 2 | 369 |
| swsr60 | reject | vol_750 | {"tol": 1.0, "conf": "close"} | sym8u / both | 193 | 2888 | -2041 | 250 | 1605 | 3883 | 2 | 369 |
| swsr60 | reject_native | vol_2600 | {"tol": 1.0, "conf": "close"} | sym15u / both | 209 | 4052 | -709 | -30 | -2144 | 3696 | 2 | 369 |
| swsr60 | retest | rng_80 | {"M": 6, "tol": 0.0} | sym8u / both | 102 | 2133 | -1615 | 317 | -156 | 1091 | 2 | 369 |
| swsr60 | retest_native | swing_atr_0.9 | {"M": 10, "tol": 0.5} | sym8u / both | 182 | 2617 | -2238 | 661 | -1997 | 3098 | 2 | 369 |
| stack | break | rng_20 | {"k": 2, "cw": 2.0} | sym8u / both | 291 | 3412 | -1070 | 1079 | 1843 | -886 | 2 | 369 |
| stack | break_native | dib_40000 | {"k": 2, "cw": 0.5} | sym15u / both | 191 | 4230 | -1307 | -208 | -2989 | 2613 | 1 | 369 |
| stack | reject | swing_atr_0.1 | {"k": 2, "cw": 2.0} | asym15u/30u / both | 247 | 3310 | -348 | 801 | 367 | 5115 | 2 | 369 |
| stack | reject_native | tsf_10_60 | {"k": 4, "cw": 2.0} | sym15u / both | 219 | 4390 | -454 | -790 | -4663 | 5642 | 1 | 369 |
| book_walls | break | time_s_10 | {"n": 1, "k": 0.25} | sym30u / both | 32 | 687 | -125 | -207 | 702 | 1091 | 2 | 368 |
| book_walls | break_native | time_s_10 | {"n": 1, "k": 0.5} | sym30u / both | 30 | 642 | 5 | -303 | 453 | 1019 | 2 | 368 |
| book_walls | reject | time_s_15 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 37 | 336 | -508 | -607 | -75 | 264 | 2 | 368 |
| book_walls | reject_native | time_s_15 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 32 | 385 | -383 | -525 | 239 | 311 | 2 | 368 |
| book_walls | retest | tib_240 | {"M": 10, "tol": 0.5} | plain60/60 / both | 32 | 440 | 43 | -28 | -187 | 570 | 1 | 368 |
| book_walls | retest_native | time_s_15 | {"M": 3, "tol": 0.5} | asym20u/10u / both | 31 | 348 | -415 | -561 | 568 | 466 | 2 | 368 |
| book_walls_loose | break | cdr_100 | {"n": 1, "k": 0.0} | sym15u / both | 96 | 1984 | 477 | -129 | -417 | 3812 | 1 | 369 |
| book_walls_loose | break_native | vol_4000 | {"n": 1, "k": 0.25} | sym8u / both | 63 | 2298 | 1117 | -1651 | -239 | 2399 | 2 | 369 |
| book_walls_loose | false_break | dlt_45 | {"M": 3, "k": 0.5} | sym15u / both | 89 | 1908 | -489 | 1460 | -116 | 1811 | 1 | 369 |
| book_walls_loose | false_break_native | dlt_45 | {"M": 3, "k": 0.5} | sym15u / both | 86 | 1871 | -345 | 574 | 531 | 1850 | 1 | 369 |
| book_walls_loose | reject | entropy_B500 | {"tol": 0.0, "conf": "close"} | sym15u / both | 106 | 1224 | 126 | 972 | -75 | 716 | 1 | 369 |
| book_walls_loose | reject_native | vol_4000 | {"tol": 0.5, "conf": "close"} | sym8u / both | 78 | 1240 | 1069 | -1699 | -1249 | 291 | 2 | 369 |
| book_walls_loose | retest | rngor_B200 | {"M": 10, "tol": 0.5} | sym15u / both | 59 | 1173 | 89 | 361 | 1224 | 1614 | 1 | 369 |
| book_walls_loose | retest_native | vsess_300 | {"M": 3, "tol": 0.5} | asym10u/20u / both | 57 | 1239 | -25 | 597 | -490 | 1058 | 2 | 369 |
| channel | break | rng_10 | {"n": 1, "k": 0.25} | asym20u/10u / both | 450 | 4301 | 421 | -1165 | 3188 | 3582 | 2 | 369 |
| channel | break_native | pnf_5 | {"n": 1, "k": 0.25} | sym30u / both | 306 | 5182 | 1362 | -2644 | 1792 | 6050 | 2 | 369 |
| channel | false_break | dib_25000 | {"M": 3, "k": 0.5} | sym15u / both | 248 | 3805 | -2238 | 544 | 2799 | 4182 | 1 | 369 |
| channel | false_break_native | dib_25000 | {"M": 1, "k": 0.0} | sym15u / both | 249 | 3787 | -2213 | 309 | 2705 | 3976 | 1 | 369 |
| channel | reject | vib_3500 | {"tol": 0.0, "conf": "close"} | sym15u / both | 288 | 4323 | -586 | 62 | -2219 | 2002 | 1 | 369 |
| channel | reject_native | cdr_400 | {"tol": 1.0, "conf": "body"} | sym15u / both | 301 | 5024 | -1519 | 276 | 1197 | 4968 | 1 | 369 |
| channel | retest | trend_56 | {"M": 10, "tol": 0.5} | sym15u / both | 193 | 4300 | -1313 | 2900 | -1969 | 4438 | 1 | 369 |
| channel | retest_native | dchg_40 | {"M": 6, "tol": 0.5} | sym15u / both | 279 | 4819 | -149 | -1202 | 1434 | 4949 | 1 | 369 |
| fvg15 | break | swing_atr_0.1 | {"n": 1, "k": 0.25} | asym20u/10u / both | 118 | 2693 | 286 | -1073 | -127 | 1744 | 2 | 369 |
| fvg15 | break_native | swing_atr_0.1 | {"n": 1, "k": 0.25} | asym20u/10u / both | 123 | 2249 | 388 | -829 | 993 | 1277 | 2 | 369 |
| fvg15 | false_break | dlt_30 | {"M": 3, "k": 0.5} | asym20u/10u / both | 145 | 2007 | 50 | -1448 | -1097 | 2198 | 2 | 369 |
| fvg15 | false_break_native | vol_350 | {"M": 1, "k": 0.5} | asym20u/10u / both | 97 | 2091 | 430 | -924 | 63 | 1377 | 2 | 369 |
| fvg15 | reject | vib_2000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 113 | 2116 | 821 | -1469 | -150 | 2206 | 1 | 369 |
| fvg15 | reject_native | vib_2000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 113 | 2116 | 821 | -1469 | -150 | 2206 | 1 | 369 |
| fvg15 | retest | vrb_400 | {"M": 10, "tol": 0.5} | sym15u / both | 120 | 2032 | -538 | -1332 | -2444 | 1430 | 1 | 369 |
| fvg15 | retest_native | vrb_400 | {"M": 10, "tol": 0.5} | sym15u / both | 119 | 2194 | -495 | -740 | -2250 | 1785 | 1 | 369 |
| fvg5 | break | pnf_5 | {"n": 1, "k": 0.25} | asym20u/10u / both | 219 | 3478 | 270 | -233 | 665 | 3442 | 2 | 369 |
| fvg5 | break_native | swing_atr_0.1 | {"n": 1, "k": 0.25} | asym20u/10u / both | 239 | 3544 | 12 | -2613 | -1272 | 3958 | 2 | 369 |
| fvg5 | false_break | rng_14 | {"M": 1, "k": 0.5} | asym15u/30u / both | 197 | 2768 | 969 | -261 | -38 | 3569 | 2 | 369 |
| fvg5 | false_break_native | rng_14 | {"M": 1, "k": 0.5} | sym15u / both | 187 | 3262 | -48 | 1313 | -583 | 2949 | 2 | 369 |
| fvg5 | reject | cusum_10 | {"tol": 0.0, "conf": "close"} | sym15u / both | 231 | 3711 | -316 | 1060 | -1467 | 5283 | 1 | 369 |
| fvg5 | reject_native | cusum_10 | {"tol": 0.0, "conf": "close"} | sym15u / both | 231 | 3711 | -316 | 1060 | -1467 | 5283 | 1 | 369 |
| fvg5 | retest | tm240 | {"M": 6, "tol": 0.5} | sym15u / both | 151 | 2929 | 148 | -1758 | -1309 | 2780 | 1 | 369 |
| fvg5 | retest_native | swing_pct_12 | {"M": 6, "tol": 0.5} | sym15u / both | 170 | 3038 | -497 | 75 | 1971 | 1948 | 1 | 369 |
| gaps | break | rng_14 | {"n": 1, "k": 0.5} | asym10u/20u / both | 117 | 2588 | -44 | 1005 | -1182 | 1826 | 2 | 369 |
| gaps | break_native | rng_14 | {"n": 1, "k": 0.25} | asym10u/20u / both | 117 | 2362 | -556 | 1239 | -1346 | 1099 | 2 | 369 |
| gaps | false_break | dlt_45 | {"M": 1, "k": 0.5} | asym15u/30u / both | 101 | 1892 | -743 | -751 | -540 | 1763 | 2 | 369 |
| gaps | false_break_native | vnorm_1500 | {"M": 2, "k": 0.5} | sym15u / both | 102 | 1911 | -1062 | 645 | -526 | 1686 | 1 | 369 |
| gaps | reject | rng_10 | {"tol": 0.0, "conf": "close"} | sym30u / both | 101 | 2480 | 1711 | -631 | 606 | 2611 | 2 | 369 |
| gaps | reject_native | dchg_28 | {"tol": 1.0, "conf": "body"} | sym15u / both | 132 | 2843 | -341 | 133 | -834 | 2496 | 1 | 369 |
| gaps | retest | trb_700 | {"M": 6, "tol": 0.5} | sym15u / both | 87 | 1928 | -507 | 132 | -112 | 1509 | 1 | 369 |
| gaps | retest_native | dchg_56 | {"M": 10, "tol": 0.5} | sym15u / both | 122 | 2650 | -494 | -94 | 420 | 1218 | 1 | 369 |
| mmove | break | swing_atr_0.6 | {"n": 1, "k": 0.0} | sym15u / both | 242 | 4100 | 306 | -544 | -435 | 3656 | 1 | 369 |
| mmove | break_native | swing_atr_0.6 | {"n": 1, "k": 0.0} | sym15u / both | 242 | 4100 | 306 | -544 | -435 | 3656 | 1 | 369 |
| mmove | false_break | mrenko_14 | {"M": 1, "k": 0.0} | asym20u/10u / both | 326 | 5059 | -1240 | 376 | 248 | 5902 | 2 | 369 |
| mmove | false_break_native | pnf_7 | {"M": 2, "k": 0.5} | sym8u / both | 290 | 5119 | -1034 | 882 | -460 | 3889 | 2 | 369 |
| mmove | reject | vib_40000 | {"tol": 0.5, "conf": "body"} | sym15u / both | 195 | 2793 | -623 | 432 | 19 | 2577 | 1 | 369 |
| mmove | reject_native | dib_15000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 249 | 3357 | -1414 | 1186 | 893 | 2932 | 1 | 369 |
| mmove | retest | dib_10000 | {"M": 10, "tol": 0.5} | sym15u / both | 217 | 3850 | 613 | 1712 | -2599 | 3720 | 1 | 369 |
| mmove | retest_native | mrenko_28 | {"M": 6, "tol": 0.5} | sym15u / both | 190 | 4065 | -134 | 818 | -1533 | 5131 | 1 | 369 |
| ob15 | break | lbrk_5_20 | {"n": 1, "k": 0.0} | sym15u / both | 45 | 1746 | -751 | 882 | -716 | 2194 | 1 | 369 |
| ob15 | break_native | lbrk_5_20 | {"n": 1, "k": 0.0} | sym15u / both | 45 | 1746 | -751 | 882 | -716 | 2194 | 1 | 369 |
| ob15 | false_break | dib_700 | {"M": 2, "k": 0.5} | sym15u / both | 62 | 2142 | 385 | 747 | -1212 | 2256 | 1 | 369 |
| ob15 | false_break_native | lbrk_5_20 | {"M": 1, "k": 0.0} | sym15u / both | 45 | 1860 | -569 | 600 | -852 | 2068 | 1 | 369 |
| ob15 | reject | tsf_5_100 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 75 | 1671 | -77 | -655 | 150 | 2147 | 1 | 369 |
| ob15 | reject_native | wrenko_10 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 61 | 1687 | 188 | 383 | 972 | 2727 | 2 | 369 |
| ob15 | retest | swing_atr_0.1 | {"M": 10, "tol": 0.5} | sym15u / both | 48 | 1957 | -323 | -586 | -292 | 2681 | 2 | 369 |
| ob15 | retest_native | swing_atr_0.1 | {"M": 3, "tol": 0.5} | sym15u / both | 47 | 2065 | -255 | -393 | 30 | 2550 | 2 | 369 |
| ob5 | break | urenko_10 | {"n": 3, "k": 0.0} | sym15u / both | 81 | 2406 | -812 | 353 | 27 | 2783 | 2 | 369 |
| ob5 | break_native | urenko_10 | {"n": 3, "k": 0.0} | sym15u / both | 81 | 2406 | -812 | 353 | 27 | 2783 | 2 | 369 |
| ob5 | false_break | vsess_200 | {"M": 1, "k": 0.5} | sym15u / both | 68 | 2342 | -21 | 333 | 1126 | 3177 | 2 | 369 |
| ob5 | false_break_native | tsf_10_30 | {"M": 2, "k": 0.5} | sym15u / both | 58 | 2155 | 526 | 884 | 2781 | 2434 | 1 | 369 |
| ob5 | reject | lbrk_5_10 | {"tol": 1.0, "conf": "body"} | sym15u / both | 67 | 2252 | 23 | 490 | 905 | 1409 | 1 | 369 |
| ob5 | reject_native | renko_40 | {"tol": 1.0, "conf": "body"} | sym8u / both | 48 | 2254 | -446 | 195 | 350 | 2574 | 2 | 369 |
| ob5 | retest | rng_10 | {"M": 10, "tol": 0.5} | asym10u/20u / both | 82 | 2651 | -343 | 927 | 1549 | 3506 | 2 | 369 |
| ob5 | retest_native | rng_10 | {"M": 10, "tol": 0.5} | sym30u / both | 68 | 2555 | 59 | 406 | 2169 | 3721 | 2 | 369 |
| open_range | break | swing_pct_8 | {"n": 1, "k": 0.0} | sym15u / both | 234 | 3999 | -973 | 293 | 1639 | 4350 | 1 | 369 |
| open_range | break_native | swing_pct_8 | {"n": 1, "k": 0.0} | sym15u / both | 234 | 3999 | -973 | 293 | 1639 | 4350 | 1 | 369 |
| open_range | false_break | swing_pct_8 | {"M": 3, "k": 0.5} | sym15u / both | 234 | 3833 | -796 | 831 | 1402 | 4184 | 1 | 369 |
| open_range | false_break_native | swing_atr_0.6 | {"M": 2, "k": 0.5} | sym15u / both | 233 | 3862 | -340 | 1191 | 2887 | 4260 | 1 | 369 |
| open_range | reject | dlt_100 | {"tol": 0.0, "conf": "body"} | sym30u / both | 212 | 4049 | -262 | 1287 | 558 | 2187 | 2 | 369 |
| open_range | reject_native | dlt_100 | {"tol": 0.0, "conf": "body"} | sym30u / both | 212 | 4049 | -262 | 1287 | 558 | 2187 | 2 | 369 |
| open_range | retest | vib_6000 | {"M": 10, "tol": 0.5} | sym15u / both | 227 | 3820 | -1654 | 280 | 218 | 3319 | 1 | 369 |
| open_range | retest_native | tib_2000 | {"M": 3, "tol": 0.5} | sym15u / both | 232 | 4265 | -854 | -523 | 3727 | 5053 | 2 | 369 |
| opens | break | time_s_15 | {"n": 1, "k": 0.5} | sym15u / both | 197 | 2969 | 256 | -555 | -115 | 4112 | 2 | 369 |
| opens | break_native | tick_300 | {"n": 2, "k": 0.0} | asym10u/20u / both | 161 | 2766 | -1910 | -784 | -471 | 2936 | 2 | 369 |
| opens | false_break | time_m_20 | {"M": 2, "k": 0.5} | sym15u / both | 111 | 2859 | -993 | 34 | -12 | 3095 | 1 | 369 |
| opens | false_break_native | tib_25000 | {"M": 3, "k": 0.5} | sym15u / both | 125 | 2780 | -851 | -477 | -259 | 2715 | 1 | 369 |
| opens | reject | cusum_10 | {"tol": 0.0, "conf": "close"} | asym15u/30u / both | 177 | 2958 | 486 | 88 | 732 | 3754 | 2 | 369 |
| opens | reject_native | cusum_10 | {"tol": 0.0, "conf": "close"} | asym15u/30u / both | 177 | 2958 | 486 | 88 | 732 | 3754 | 2 | 369 |
| opens | retest | dol_1700 | {"M": 3, "tol": 0.0} | sym15u / both | 124 | 3757 | -579 | 363 | -1171 | 2413 | 1 | 369 |
| opens | retest_native | dol_1700 | {"M": 3, "tol": 0.0} | sym15u / both | 124 | 3757 | -579 | 363 | -1171 | 2413 | 1 | 369 |
| prior_day | break | vol_750 | {"n": 1, "k": 0.25} | sym15u / both | 88 | 3218 | -249 | -3166 | -1481 | 3363 | 2 | 369 |
| prior_day | break_native | vib_15000 | {"n": 1, "k": 0.0} | sym15u / both | 89 | 3202 | -185 | -1001 | -2436 | 3301 | 1 | 369 |
| prior_day | false_break | vib_15000 | {"M": 3, "k": 0.5} | sym15u / both | 88 | 2976 | -294 | -308 | -2832 | 2657 | 1 | 369 |
| prior_day | false_break_native | trb_1200 | {"M": 3, "k": 0.5} | sym15u / both | 87 | 2890 | -317 | 530 | -1790 | 2494 | 1 | 369 |
| prior_day | reject | renko_10 | {"tol": 1.0, "conf": "body"} | sym30u / both | 85 | 2231 | -401 | -852 | 528 | 1653 | 2 | 369 |
| prior_day | reject_native | anch_N0930_B50 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 253 | 2826 | 393 | -1113 | -1711 | 3045 | 1 | 369 |
| prior_day | retest | swing_atr_0.25 | {"M": 10, "tol": 0.5} | sym15u / both | 88 | 2704 | -415 | -138 | -1222 | 3080 | 2 | 369 |
| prior_day | retest_native | swing_atr_0.25 | {"M": 10, "tol": 0.5} | sym15u / both | 93 | 2940 | 75 | -924 | -980 | 2719 | 2 | 369 |
| profile_nodes | break | pnf_14 | {"n": 2, "k": 0.5} | sym8u / both | 133 | 2747 | -427 | -834 | -1477 | 2830 | 2 | 369 |
| profile_nodes | break_native | pnf_10 | {"n": 3, "k": 0.5} | sym8u / both | 146 | 2992 | -1043 | 1088 | -1945 | 2117 | 2 | 369 |
| profile_nodes | false_break | mrenko_20 | {"M": 1, "k": 0.5} | asym10u/20u / both | 136 | 2144 | -1882 | -443 | -3452 | 3022 | 2 | 369 |
| profile_nodes | false_break_native | renko_14 | {"M": 1, "k": 0.5} | asym10u/20u / both | 145 | 2340 | -341 | 580 | -1695 | 1244 | 2 | 369 |
| profile_nodes | reject | rng_10 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 202 | 2560 | -341 | -814 | -361 | 4081 | 2 | 369 |
| profile_nodes | reject_native | swing_pct_20 | {"tol": 1.0, "conf": "close"} | sym8u / both | 125 | 3559 | 722 | -697 | -352 | 4212 | 2 | 369 |
| profile_nodes | retest | trb_240 | {"M": 3, "tol": 0.0} | sym15u / both | 181 | 2629 | -801 | 1854 | -941 | 2491 | 1 | 369 |
| profile_nodes | retest_native | pnf_20 | {"M": 10, "tol": 0.5} | sym8u / both | 128 | 2802 | -787 | 830 | -3084 | 3094 | 2 | 369 |
| profile_va | break | time_s_10 | {"n": 1, "k": 0.5} | plain60/60 / both | 218 | 2675 | 167 | -1352 | -1515 | 4084 | 2 | 369 |
| profile_va | break_native | pasl_40 | {"n": 1, "k": 0.5} | sym8u / both | 151 | 2275 | 638 | 938 | -2049 | 2415 | 2 | 369 |
| profile_va | false_break | tick_5000 | {"M": 1, "k": 0.0} | sym8u / both | 94 | 1901 | -1353 | 1885 | -208 | 2123 | 2 | 369 |
| profile_va | false_break_native | dol_350 | {"M": 2, "k": 0.5} | sym15u / both | 113 | 1975 | -1229 | 386 | -282 | 2315 | 1 | 369 |
| profile_va | reject | vsess_450 | {"tol": 0.5, "conf": "body"} | sym8u / both | 154 | 3700 | 582 | -697 | -4906 | 5150 | 2 | 369 |
| profile_va | reject_native | drb_240 | {"tol": 1.0, "conf": "body"} | sym15u / both | 184 | 3050 | -470 | 1055 | -505 | 3721 | 1 | 369 |
| profile_va | retest | vnorm_700 | {"M": 10, "tol": 0.5} | sym15u / both | 95 | 2680 | -666 | 1165 | -2881 | 2087 | 1 | 369 |
| profile_va | retest_native | cusum_10 | {"M": 3, "tol": 0.0} | sym15u / both | 138 | 2551 | 282 | 812 | -308 | 1772 | 1 | 369 |
| round | break | urenko_20 | {"n": 3, "k": 0.5} | asym10u/20u / both | 294 | 4870 | -1460 | 947 | 1665 | 5441 | 2 | 487 |
| round | break_native | mrenko_14 | {"n": 3, "k": 0.25} | asym20u/10u / both | 385 | 5120 | -1745 | -50 | 672 | 5770 | 2 | 487 |
| round | false_break | renko_14 | {"M": 1, "k": 0.5} | asym20u/10u / both | 419 | 4685 | -629 | -2293 | -206 | 6549 | 2 | 487 |
| round | false_break_native | mrenko_20 | {"M": 1, "k": 0.5} | plain60/60 / both | 868 | 4752 | -1374 | 276 | -110 | 6982 | 2 | 487 |
| round | reject | bmsgq_B500 | {"tol": 0.0, "conf": "close"} | sym15u / both | 320 | 4999 | 2058 | 1366 | -2038 | 4402 | 1 | 487 |
| round | reject_native | qmid_B130 | {"tol": 1.0, "conf": "body"} | sym15u / both | 332 | 5382 | 1274 | 778 | -622 | 5313 | 1 | 487 |
| round | retest | ha_bmsgq_B080 | {"M": 10, "tol": 0.5} | sym15u / both | 311 | 5156 | 6 | -401 | -1769 | 5881 | 1 | 487 |
| round | retest_native | t3_entropy_B200 | {"M": 6, "tol": 0.5} | sym15u / both | 344 | 5489 | -104 | 258 | 700 | 4619 | 1 | 487 |
| session_hl | break | frenko_80 | {"n": 2, "k": 0.25} | sym15u / both | 161 | 3527 | -570 | -235 | 1068 | 2358 | 1 | 369 |
| session_hl | break_native | cusum_80 | {"n": 2, "k": 0.25} | sym15u / both | 176 | 3625 | -2152 | 404 | 326 | 3669 | 1 | 369 |
| session_hl | false_break | pnf_5 | {"M": 2, "k": 0.0} | asym20u/10u / both | 224 | 3409 | 91 | -960 | 883 | 2536 | 2 | 369 |
| session_hl | false_break_native | vol_1100 | {"M": 1, "k": 0.5} | asym10u/20u / both | 173 | 3424 | -20 | -574 | 863 | 2619 | 2 | 369 |
| session_hl | reject | tm180 | {"tol": 1.0, "conf": "body"} | sym15u / short | 94 | 3102 | -1056 | 1294 | 418 | 2908 | 2 | 369 |
| session_hl | reject_native | cusum_80 | {"tol": 1.0, "conf": "body"} | sym15u / both | 226 | 4081 | -1531 | 1331 | -428 | 4336 | 1 | 369 |
| session_hl | retest | tsf_2_400 | {"M": 3, "tol": 0.0} | sym15u / both | 190 | 3253 | 644 | 982 | -1094 | 3446 | 1 | 369 |
| session_hl | retest_native | vol_6000 | {"M": 10, "tol": 0.5} | sym8u / both | 198 | 5238 | -2267 | 2114 | 2158 | 4134 | 2 | 369 |
| trendline | break | rng_10 | {"n": 3, "k": 0.5} | sym30u / both | 234 | 3451 | 2114 | 2406 | 4533 | 3920 | 2 | 369 |
| trendline | break_native | dchg_14 | {"n": 3, "k": 0.5} | sym15u / both | 244 | 3815 | 1336 | 2411 | 3343 | 5871 | 1 | 369 |
| trendline | false_break | renko_20 | {"M": 1, "k": 0.5} | sym15u / both | 228 | 3494 | 132 | -1254 | -1369 | 5819 | 2 | 369 |
| trendline | false_break_native | tm1200 | {"M": 1, "k": 0.0} | sym15u / both | 187 | 3271 | -358 | -1129 | 1385 | 3744 | 1 | 369 |
| trendline | reject | rng_14 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 285 | 4159 | 1659 | 4 | 908 | 5310 | 2 | 369 |
| trendline | reject_native | tick_800 | {"tol": 1.0, "conf": "body"} | sym8u / both | 251 | 5198 | 914 | 2811 | 3897 | 4090 | 2 | 369 |
| trendline | retest | urenko_20 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 154 | 3629 | 447 | -1275 | 2 | 3249 | 2 | 369 |
| trendline | retest_native | urenko_20 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 154 | 3629 | 447 | -1275 | 2 | 3249 | 2 | 369 |
| uw_dp | break | vib_40000 | {"n": 2, "k": 0.25} | sym15u / both | 58 | 2267 | 0 | 0 | 169 | 1987 | 1 | 369 |
| uw_dp | break_native | dol_6000 | {"n": 2, "k": 0.25} | sym15u / both | 61 | 2272 | 0 | 0 | 421 | 2655 | 1 | 369 |
| uw_dp | false_break | lbrk_4_40 | {"M": 1, "k": 0.0} | sym15u / both | 60 | 1770 | 0 | 0 | -50 | 1506 | 1 | 369 |
| uw_dp | false_break_native | pasl_10 | {"M": 1, "k": 0.5} | sym15u / both | 77 | 1866 | 0 | 0 | 133 | 1022 | 2 | 369 |
| uw_dp | reject | rv_12_8 | {"tol": 1.0, "conf": "body"} | sym15u / both | 85 | 2162 | 0 | 0 | -204 | 1345 | 1 | 369 |
| uw_dp | reject_native | vol_6000 | {"tol": 1.0, "conf": "body"} | sym8u / both | 92 | 2286 | 0 | 0 | -217 | 1948 | 2 | 369 |
| uw_dp | retest | urenko_10 | {"M": 3, "tol": 0.0} | sym30u / both | 47 | 2099 | 0 | 0 | 595 | 2318 | 2 | 369 |
| uw_dp | retest_native | swing_atr_0.25 | {"M": 3, "tol": 0.5} | sym15u / both | 63 | 2553 | 0 | 0 | -334 | 2758 | 2 | 369 |
| uw_ndx | break | urenko_10 | {"n": 3, "k": 0.25} | sym15u / both | 113 | 2964 | 0 | 144 | 1215 | 1992 | 2 | 369 |
| uw_ndx | break_native | urenko_10 | {"n": 3, "k": 0.25} | sym15u / both | 111 | 2452 | 0 | -191 | 1278 | 1349 | 2 | 369 |
| uw_ndx | false_break | renko_10 | {"M": 1, "k": 0.5} | asym20u/10u / both | 131 | 1789 | 0 | -138 | 1771 | 2103 | 2 | 369 |
| uw_ndx | false_break_native | renko_10 | {"M": 1, "k": 0.5} | sym15u / both | 110 | 1695 | 0 | -451 | 1017 | 2018 | 2 | 369 |
| uw_ndx | reject | trend_28 | {"tol": 0.0, "conf": "close"} | sym15u / both | 84 | 2097 | 0 | -307 | 2131 | 1969 | 1 | 369 |
| uw_ndx | reject_native | trend_28 | {"tol": 0.0, "conf": "close"} | sym15u / both | 84 | 2097 | 0 | -307 | 2131 | 1969 | 1 | 369 |
| uw_ndx | retest | tib_6000 | {"M": 10, "tol": 0.5} | sym15u / both | 90 | 2531 | 0 | -546 | -895 | 2819 | 1 | 369 |
| uw_ndx | retest_native | urenko_10 | {"M": 6, "tol": 0.5} | asym20u/10u / both | 132 | 2673 | 0 | -588 | 1921 | 2632 | 2 | 369 |
| uw_qqq | break | rng_20 | {"n": 2, "k": 0.5} | sym15u / both | 107 | 2086 | 0 | 199 | -1304 | 2295 | 2 | 369 |
| uw_qqq | break_native | vnorm_700 | {"n": 2, "k": 0.25} | sym15u / both | 101 | 2072 | 0 | 116 | -713 | 1810 | 1 | 369 |
| uw_qqq | false_break | vrb_15000 | {"M": 2, "k": 0.5} | sym15u / both | 76 | 1780 | 0 | 278 | -1194 | 1849 | 1 | 369 |
| uw_qqq | false_break_native | vsess_300 | {"M": 2, "k": 0.5} | sym15u / both | 103 | 2069 | 0 | 764 | -695 | 1273 | 2 | 369 |
| uw_qqq | reject | time_s_20 | {"tol": 1.0, "conf": "close"} | asym10u/20u / both | 133 | 1648 | 0 | 326 | -1101 | 2301 | 2 | 369 |
| uw_qqq | reject_native | dchg_112 | {"tol": 1.0, "conf": "body"} | sym15u / both | 105 | 2076 | 0 | 175 | -871 | 3021 | 1 | 369 |
| uw_qqq | retest | vsess_450 | {"M": 3, "tol": 0.5} | sym8u / both | 119 | 2306 | 0 | 571 | -27 | 966 | 2 | 369 |
| uw_qqq | retest_native | vsess_450 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 97 | 2126 | 0 | 144 | 1520 | 1608 | 2 | 369 |
| vwap | break | time_s_20 | {"n": 3, "k": 0.25} | sym15u / both | 185 | 4120 | -1414 | 957 | 986 | 6062 | 2 | 369 |
| vwap | break_native | tm60 | {"n": 1, "k": 0.25} | sym8u / both | 179 | 4235 | -1369 | 181 | 2368 | 5194 | 2 | 369 |
| vwap | false_break | lbrk_4_40 | {"M": 1, "k": 0.0} | sym15u / both | 144 | 3529 | -1031 | -768 | 634 | 3679 | 1 | 369 |
| vwap | false_break_native | cdr_100 | {"M": 1, "k": 0.5} | asym15u/30u / both | 148 | 4046 | -392 | -617 | -202 | 3159 | 2 | 369 |
| vwap | reject | dib_400 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 482 | 2935 | -127 | -273 | 296 | 2916 | 2 | 369 |
| vwap | reject_native | dib_400 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 485 | 2414 | 212 | 64 | 1493 | 3582 | 2 | 369 |
| vwap | retest | cusum_14 | {"M": 10, "tol": 0.5} | sym30u / both | 167 | 4103 | 315 | 215 | 2521 | 4281 | 2 | 369 |
| vwap | retest_native | cusum_14 | {"M": 10, "tol": 0.5} | sym30u / both | 171 | 4078 | 605 | -156 | 1901 | 3767 | 2 | 369 |
| vwap_bands | break | swing_atr_0.1 | {"n": 1, "k": 0.0} | asym20u/10u / both | 336 | 4172 | -110 | -2653 | -2528 | 4650 | 2 | 369 |
| vwap_bands | break_native | swing_atr_0.1 | {"n": 1, "k": 0.0} | asym20u/10u / both | 336 | 4172 | -110 | -2653 | -2528 | 4650 | 2 | 369 |
| vwap_bands | false_break | swing_atr_0.1 | {"M": 1, "k": 0.0} | asym20u/10u / both | 336 | 4189 | -113 | -2084 | -3495 | 4661 | 2 | 369 |
| vwap_bands | false_break_native | swing_atr_0.1 | {"M": 1, "k": 0.0} | asym20u/10u / both | 336 | 4189 | -113 | -2084 | -3495 | 4661 | 2 | 369 |
| vwap_bands | reject | sessrng_B200 | {"tol": 1.0, "conf": "body"} | sym15u / both | 279 | 4596 | 1018 | -618 | 946 | 3912 | 1 | 369 |
| vwap_bands | reject_native | tm1200 | {"tol": 0.5, "conf": "body"} | sym15u / both | 232 | 4941 | -869 | 1336 | -856 | 4552 | 1 | 369 |
| vwap_bands | retest | tib_700 | {"M": 6, "tol": 0.0} | sym15u / both | 374 | 4322 | -815 | 336 | 467 | 3470 | 2 | 369 |
| vwap_bands | retest_native | sessrng_B200 | {"M": 10, "tol": 0.5} | sym15u / both | 247 | 4776 | -1852 | -2671 | -133 | 5279 | 1 | 369 |
| week_month | break | swing_pct_8 | {"n": 2, "k": 0.25} | sym15u / both | 54 | 1996 | -302 | -1266 | -107 | 1728 | 1 | 369 |
| week_month | break_native | vol_4000 | {"n": 3, "k": 0.25} | sym8u / both | 51 | 1935 | -323 | -717 | -1028 | 2200 | 2 | 369 |
| week_month | false_break | time_m_20 | {"M": 1, "k": 0.0} | sym15u / both | 33 | 1414 | 387 | 43 | -551 | 1838 | 1 | 369 |
| week_month | false_break_native | time_m_20 | {"M": 1, "k": 0.0} | sym15u / both | 33 | 1414 | 387 | 43 | -551 | 1838 | 1 | 369 |
| week_month | reject | tsf_2_1200 | {"tol": 0.0, "conf": "close"} | sym15u / both | 42 | 1983 | -358 | -597 | 503 | 1654 | 1 | 369 |
| week_month | reject_native | trb_10000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 68 | 2713 | -386 | -893 | -814 | 2837 | 1 | 369 |
| week_month | retest | dib_3500 | {"M": 6, "tol": 0.5} | sym15u / both | 43 | 1765 | 87 | -540 | 870 | 1874 | 1 | 369 |
| week_month | retest_native | vrb_6000 | {"M": 6, "tol": 0.5} | sym15u / both | 44 | 1755 | -436 | -491 | -744 | 2508 | 1 | 369 |
| zones | break | mom_14 | {"n": 3, "k": 0.5} | sym15u / both | 63 | 2369 | -404 | 426 | 270 | 3020 | 2 | 369 |
| zones | break_native | mom_10 | {"n": 3, "k": 0.5} | sym15u / both | 95 | 2794 | -344 | 462 | -516 | 3524 | 1 | 369 |
| zones | false_break | rng_14 | {"M": 1, "k": 0.5} | asym15u/30u / short | 53 | 1806 | 238 | 747 | -44 | 1799 | 2 | 369 |
| zones | false_break_native | renko_10 | {"M": 1, "k": 0.5} | sym30u / both | 106 | 1849 | -1626 | 1128 | -516 | 2138 | 2 | 369 |
| zones | reject | tib_1200 | {"tol": 0.5, "conf": "close"} | sym15u / both | 154 | 3694 | -964 | -900 | 240 | 4120 | 2 | 369 |
| zones | reject_native | tib_1200 | {"tol": 0.5, "conf": "close"} | sym15u / both | 157 | 3134 | -1438 | -259 | 770 | 3260 | 2 | 369 |
| zones | retest | rng_14 | {"M": 3, "tol": 0.5} | asym15u/30u / both | 85 | 1789 | -304 | -1453 | -436 | 1882 | 2 | 369 |
| zones | retest_native | rng_14 | {"M": 10, "tol": 0.5} | sym30u / short | 52 | 1806 | 541 | -739 | -371 | 2106 | 2 | 369 |

### Asia (level modules)
| module | variant (entry type / definition) | best bar row | params | bracket / side | trades L6M | L6M pts | 2023 | 2024 | 2025 | 2026 | pass | bar rows with data |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| sd5 | break | pnf_5 | {"n": 1, "F": 2} | sym8u / both | 37 | 612 | -29 | -131 | 305 | 845 | 2 | 315 |
| sd5 | break_native | pnf_5 | {"n": 1, "F": 2} | sym8u / both | 37 | 612 | -29 | -131 | 305 | 845 | 2 | 315 |
| sd5 | reject | urenko_10 | {"F": 2, "D": 15, "tol": 0.5} | asym20u/10u / both | 30 | 720 | -153 | 107 | -152 | 821 | 2 | 315 |
| sd5 | reject_native | pnf_7 | {"F": 2, "D": 15, "tol": 0.5} | plain60/60 / both | 38 | 826 | -17 | -51 | -384 | 976 | 2 | 315 |
| sdx15 | break | tsf_2_1200 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 85 | 1121 | -96 | 114 | 567 | 1040 | 1 | 316 |
| sdx15 | lim_mid | trb_2000 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 272 | 2371 | -235 | -775 | 1398 | 2103 | 1 | 316 |
| sdx15 | lim_prox | kagi_10 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 309 | 3416 | 158 | 156 | -2451 | 1640 | 1 | 316 |
| sdx15 | rej | mom_40 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 138 | 2818 | 13 | -624 | -601 | 3328 | 1 | 316 |
| sdx15 | rej_flow | mom_40 | {"d": "E", "F": 9} | sym15u / both | 107 | 1561 | 144 | -471 | -85 | 2226 | 1 | 316 |
| sdx15 | rej_native | tsf_10_30 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 203 | 3589 | 261 | -782 | -1712 | 2848 | 1 | 316 |
| sdx15 | rej_zone | tsf_10_30 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 203 | 3589 | 261 | -782 | -1712 | 2848 | 1 | 316 |
| sdx15 | retest | mom_56 | {"d": "E", "M": 6, "tol": 0.5} | plain60/60 / both | 37 | 493 | -103 | 54 | -70 | 659 | 1 | 316 |
| sdx3 | break | tsf_2_1200 | {"d": "A", "F": 9, "n": 1} | plain60/60 / both | 399 | 4123 | -206 | -383 | 532 | 4546 | 1 | 316 |
| sdx3 | lim_mid | vrb_400 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 361 | 4777 | -1113 | 1932 | -2887 | 3527 | 1 | 316 |
| sdx3 | lim_prox | kagi_10 | {"d": "E", "F": 9, "tgt": "r2"} | plain60/60 / both | 1050 | 6224 | -119 | -224 | -2213 | 5021 | 1 | 316 |
| sdx3 | rej | kagi_10 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 305 | 3708 | -457 | -454 | -1839 | 2258 | 1 | 316 |
| sdx3 | rej_flow | tib_25000 | {"d": "E", "F": 9} | plain60/60 / both | 249 | 2500 | -160 | 121 | -317 | 2530 | 1 | 316 |
| sdx3 | rej_native | vnorm_150 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 293 | 4415 | -526 | 689 | -1903 | 2775 | 1 | 316 |
| sdx3 | rej_zone | cusum_56 | {"d": "E", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 466 | 5203 | -382 | -1657 | 232 | 3715 | 1 | 316 |
| sdx3 | retest | swing_atr_0.4 | {"d": "A", "M": 6, "tol": 0.5} | plain60/60 / both | 420 | 3089 | -9 | 855 | 534 | 3890 | 1 | 316 |
| sdx30 | break | trb_10000 | {"d": "E", "F": 9, "n": 1} | plain60/60 / both | 43 | 971 | -38 | 138 | 295 | 830 | 1 | 316 |
| sdx30 | lim_mid | lbrk_3_20 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 172 | 2786 | -529 | -995 | -2174 | 1262 | 1 | 316 |
| sdx30 | lim_prox | kagi_10 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 235 | 3126 | -531 | -248 | -462 | 2682 | 1 | 316 |
| sdx30 | rej | mom_10 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 171 | 2434 | -533 | -253 | -1571 | 1694 | 1 | 316 |
| sdx30 | rej_flow | mom_10 | {"d": "E", "F": 9} | sym15u / both | 105 | 1918 | -277 | -67 | -1046 | 1638 | 1 | 316 |
| sdx30 | rej_native | tsf_2_100 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 185 | 2793 | -747 | -611 | -619 | 1692 | 1 | 316 |
| sdx30 | rej_zone | tsf_2_100 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 185 | 2793 | -747 | -611 | -619 | 1692 | 1 | 316 |
| sdx5 | break | swing_atr_0.6 | {"d": "A", "F": 9, "n": 1} | sym15u / both | 259 | 2480 | 349 | -439 | 546 | 1982 | 1 | 316 |
| sdx5 | lim_mid | mom_40 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 341 | 5035 | -630 | -1196 | -1515 | 4470 | 1 | 316 |
| sdx5 | lim_prox | kagi_10 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 360 | 5056 | 283 | 711 | -1448 | 2414 | 1 | 316 |
| sdx5 | rej | vrb_700 | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 258 | 5300 | -710 | -111 | -394 | 5406 | 1 | 316 |
| sdx5 | rej_flow | trend_10 | {"d": "E", "F": 9} | sym15u / both | 213 | 2801 | 414 | -156 | -657 | 1036 | 1 | 316 |
| sdx5 | rej_native | vrb_700 | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 284 | 4619 | -598 | -24 | -1073 | 5324 | 1 | 316 |
| sdx5 | rej_zone | vib_2000 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 323 | 3900 | -618 | -933 | -1468 | 1471 | 1 | 316 |
| sdx5 | retest | kagi_40 | {"d": "A", "M": 6, "tol": 0.5} | sym15u / short | 93 | 1465 | -6 | -476 | -174 | 1868 | 1 | 316 |
| sdx60 | break | swing_pct_12 | {"d": "E", "F": 9, "n": 1} | plain60/60 / both | 38 | 251 | -103 | -172 | -446 | 223 | 1 | 316 |
| sdx60 | lim_mid | mom_28 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / short | 83 | 1718 | -116 | -851 | -758 | 1275 | 1 | 316 |
| sdx60 | lim_prox | tsf_10_30 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / short | 81 | 1614 | -31 | -445 | 90 | 1134 | 1 | 316 |
| sdx60 | rej | vrb_400 | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 46 | 2005 | -46 | -249 | 40 | 1993 | 1 | 316 |
| sdx60 | rej_flow | vib_2000 | {"d": "E", "F": 9} | sym15u / short | 43 | 1347 | -2 | -515 | -582 | 1719 | 1 | 316 |
| sdx60 | rej_native | kagi_14 | {"d": "A", "F": 0, "tol": 0.5} | sym15u / both | 49 | 1982 | -33 | -209 | -422 | 2270 | 1 | 316 |
| sdx60 | rej_zone | mrenko_20 | {"d": "A", "F": 9, "tgt": "r2"} | OWN zone/level bracket / both | 68 | 2062 | 78 | -655 | 535 | 2364 | 2 | 316 |
| sdx_renko28 | break | vrb_700 | {"d": "E", "F": 9, "n": 1} | sym15u / both | 182 | 3218 | 348 | 613 | 1501 | 3608 | 1 | 316 |
| sdx_renko28 | lim_mid | swing_pct_5 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 344 | 4485 | -396 | 336 | -1237 | 3672 | 1 | 316 |
| sdx_renko28 | lim_prox | swing_pct_5 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 344 | 4093 | -64 | -165 | -2065 | 1727 | 1 | 316 |
| sdx_renko28 | rej | vnorm_150 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 249 | 2410 | -124 | 111 | -2649 | 459 | 1 | 316 |
| sdx_renko28 | rej_flow | trend_10 | {"d": "E", "F": 0} | sym15u / both | 105 | 2507 | -258 | -463 | -1303 | 1698 | 1 | 316 |
| sdx_renko28 | rej_native | mom_10 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 329 | 3915 | -767 | -2279 | -4673 | 2869 | 1 | 316 |
| sdx_renko28 | rej_zone | mom_10 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 329 | 3915 | -767 | -2279 | -4673 | 2869 | 1 | 316 |
| sdx_renko28 | retest | kagi_56 | {"d": "E", "M": 6, "tol": 0.5} | plain60/60 / both | 377 | 2189 | 230 | -226 | -1251 | 1966 | 1 | 316 |
| sdx_rng28 | break | tsf_2_1200 | {"d": "E", "F": 9, "n": 1} | plain60/60 / both | 539 | 4592 | -253 | -102 | 195 | 6226 | 1 | 316 |
| sdx_rng28 | lim_mid | vrb_400 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 386 | 3058 | -130 | 896 | 302 | 1004 | 1 | 316 |
| sdx_rng28 | lim_prox | rv_12_8 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 673 | 4318 | 268 | 708 | -1115 | 2985 | 1 | 316 |
| sdx_rng28 | rej | frenko_40 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 180 | 4551 | 663 | 859 | -858 | 6367 | 1 | 316 |
| sdx_rng28 | rej_flow | vib_2000 | {"d": "E", "F": 9} | plain60/60 / both | 623 | 3383 | -664 | -794 | -1356 | 1930 | 1 | 316 |
| sdx_rng28 | rej_native | trb_2000 | {"d": "E", "F": 0, "tol": 0.5} | sym15u / both | 270 | 3652 | -372 | 569 | 431 | 3892 | 1 | 316 |
| sdx_rng28 | rej_zone | dol_350 | {"d": "E", "F": 0, "tgt": "r2"} | OWN zone/level bracket / both | 1583 | 3991 | -425 | -288 | -2143 | 2791 | 2 | 316 |
| sdx_rng28 | retest | swing_pct_5 | {"d": "E", "M": 6, "tol": 0.5} | plain60/60 / both | 728 | 3666 | 344 | -27 | -673 | 4291 | 1 | 316 |
| sdx_vol1100 | break | tsf_2_1200 | {"d": "E", "F": 9, "n": 1} | plain60/60 / both | 398 | 3262 | -190 | 260 | 647 | 3853 | 1 | 316 |
| sdx_vol1100 | lim_mid | trb_2000 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 318 | 3301 | -41 | 736 | 456 | 3037 | 1 | 316 |
| sdx_vol1100 | lim_prox | kagi_10 | {"d": "E", "F": 0, "tgt": "opp"} | sym15u / both | 334 | 4466 | -175 | -58 | -998 | 5680 | 1 | 316 |
| sdx_vol1100 | rej | vib_2000 | {"d": "E", "F": 0, "tol": 0.5} | sym15u / both | 293 | 4080 | 627 | -676 | -695 | 3601 | 1 | 316 |
| sdx_vol1100 | rej_flow | trb_400 | {"d": "E", "F": 9} | sym15u / short | 138 | 2858 | -229 | -1146 | 27 | 3160 | 1 | 316 |
| sdx_vol1100 | rej_native | tsf_10_30 | {"d": "E", "F": 9, "tol": 0.5} | sym15u / both | 268 | 4138 | 161 | -461 | -2226 | 4003 | 1 | 316 |
| sdx_vol1100 | rej_zone | tsf_10_30 | {"d": "E", "F": 9, "tgt": "r2"} | sym15u / both | 268 | 4138 | 161 | -461 | -2226 | 4003 | 1 | 316 |
| sdx_vol1100 | retest | swing_atr_0.4 | {"d": "E", "M": 6, "tol": 0.5} | plain60/60 / both | 432 | 2234 | 273 | -543 | 516 | 2758 | 1 | 316 |
| fib15 | break | dol_350 | {"n": 3, "k": 0.5} | plain60/60 / both | 664 | 4358 | 1020 | 111 | 108 | 5473 | 1 | 316 |
| fib15 | break_native | vrb_3500 | {"n": 1, "k": 0.0} | plain60/60 / both | 484 | 3792 | -532 | 1190 | 587 | 3068 | 1 | 316 |
| fib15 | false_break | time_s_15 | {"M": 1, "k": 0.0} | sym15u / both | 744 | 4428 | -1523 | -1122 | -984 | 4812 | 1 | 316 |
| fib15 | false_break_native | urenko_14 | {"M": 1, "k": 0.5} | asym15u/30u / both | 305 | 4705 | 531 | 513 | 309 | 5986 | 2 | 316 |
| fib15 | pullback | vsess_50 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 318 | 3324 | -457 | -527 | 77 | 2115 | 1 | 316 |
| fib15 | pullback_native | vsess_50 | {"tol": 0.5, "conf": "body"} | plain60/60 / both | 356 | 3930 | -915 | 75 | 7 | 2275 | 1 | 316 |
| fib15 | reject | mrenko_14 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 286 | 3594 | 629 | -308 | 751 | 5758 | 2 | 316 |
| fib15 | reject_native | mrenko_14 | {"tol": 0.5, "conf": "close"} | asym20u/10u / both | 328 | 3995 | 614 | -21 | -258 | 4164 | 2 | 316 |
| fib15 | retest | cusum_80 | {"M": 6, "tol": 0.5} | sym15u / both | 224 | 3983 | -247 | 278 | 481 | 3510 | 1 | 316 |
| fib15 | retest_native | urenko_14 | {"M": 3, "tol": 0.5} | asym20u/10u / both | 314 | 4876 | 285 | -463 | 837 | 4724 | 2 | 316 |
| fib5 | break | frenko_80 | {"n": 1, "k": 0.0} | sym15u / both | 269 | 4024 | 255 | 749 | 270 | 4948 | 1 | 316 |
| fib5 | break_native | frenko_10 | {"n": 2, "k": 0.25} | sym15u / both | 1033 | 4222 | -685 | -939 | -690 | 3285 | 1 | 316 |
| fib5 | false_break | vsess_30 | {"M": 3, "k": 0.5} | sym15u / both | 319 | 4950 | 305 | -527 | 1711 | 5618 | 1 | 316 |
| fib5 | false_break_native | vol_4000 | {"M": 1, "k": 0.0} | sym15u / both | 294 | 4515 | -170 | 1754 | 1432 | 4673 | 1 | 316 |
| fib5 | pullback | vsess_300 | {"tol": 0.0, "conf": "close"} | sym8u / both | 432 | 4321 | -117 | -2350 | -621 | 3568 | 2 | 316 |
| fib5 | pullback_native | mrenko_28 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 413 | 5095 | 129 | -1238 | -162 | 7277 | 1 | 316 |
| fib5 | reject | renko_28 | {"tol": 1.0, "conf": "body"} | sym15u / both | 229 | 4892 | 475 | 656 | -543 | 5747 | 1 | 316 |
| fib5 | reject_native | rng_56 | {"tol": 0.0, "conf": "close"} | sym15u / both | 280 | 4572 | -215 | 889 | -1110 | 4953 | 1 | 316 |
| fib5 | retest | dchg_28 | {"M": 3, "tol": 0.0} | sym15u / both | 305 | 5442 | 127 | -748 | -4550 | 7020 | 1 | 316 |
| fib5 | retest_native | dchg_28 | {"M": 3, "tol": 0.0} | sym15u / both | 305 | 5442 | 127 | -748 | -4550 | 7020 | 1 | 316 |
| fib60 | break | urenko_14 | {"n": 3, "k": 0.5} | asym20u/10u / both | 296 | 5269 | -12 | -231 | 1632 | 6299 | 2 | 316 |
| fib60 | break_native | urenko_14 | {"n": 3, "k": 0.25} | asym20u/10u / both | 297 | 5260 | -313 | -211 | 984 | 5803 | 2 | 316 |
| fib60 | false_break | lbrk_5_40 | {"M": 2, "k": 0.5} | plain60/60 / both | 360 | 3487 | 195 | 1384 | 3 | 4074 | 1 | 316 |
| fib60 | false_break_native | vib_400 | {"M": 3, "k": 0.5} | sym15u / both | 432 | 3687 | 162 | -402 | 1352 | 4173 | 1 | 316 |
| fib60 | pullback | urenko_10 | {"tol": 0.5, "conf": "body"} | asym15u/30u / both | 127 | 2980 | 92 | 236 | -1394 | 3644 | 2 | 316 |
| fib60 | pullback_native | urenko_10 | {"tol": 0.5, "conf": "body"} | asym15u/30u / both | 149 | 2871 | 380 | 344 | -1240 | 3551 | 2 | 316 |
| fib60 | reject | kagi_10 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 279 | 5055 | 422 | -1153 | -276 | 5536 | 2 | 316 |
| fib60 | reject_native | kagi_10 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 283 | 4177 | 118 | -368 | -74 | 5093 | 2 | 316 |
| fib60 | retest | urenko_10 | {"M": 3, "tol": 0.5} | asym10u/20u / both | 308 | 3020 | -63 | -797 | -979 | 2840 | 2 | 316 |
| fib60 | retest_native | vol_750 | {"M": 10, "tol": 0.5} | plain60/60 / both | 499 | 3584 | -227 | -506 | -608 | 4451 | 1 | 316 |
| fibr_dev | break | pnf_14 | {"n": 1, "k": 0.5} | sym8u / both | 312 | 4017 | 303 | 1221 | 1354 | 4053 | 2 | 316 |
| fibr_dev | break_native | pasl_20 | {"n": 1, "k": 0.0} | sym8u / both | 325 | 3487 | 330 | -219 | -1640 | 3962 | 2 | 316 |
| fibr_dev | false_break | time_s_15 | {"M": 3, "k": 0.5} | asym10u/20u / both | 810 | 4294 | -943 | 1034 | -5635 | 3340 | 2 | 316 |
| fibr_dev | false_break_native | pnf_14 | {"M": 2, "k": 0.0} | sym8u / both | 315 | 3919 | 868 | 1092 | 899 | 3916 | 2 | 316 |
| fibr_dev | reject | mrenko_14 | {"tol": 0.5, "conf": "close"} | asym20u/10u / both | 366 | 4533 | -86 | -1726 | -2992 | 5092 | 2 | 316 |
| fibr_dev | reject_native | vol_1700 | {"tol": 0.5, "conf": "close"} | sym8u / both | 322 | 4880 | 156 | -1764 | 653 | 5807 | 2 | 316 |
| fibr_dev | retest | swing_atr_0.1 | {"M": 3, "tol": 0.0} | sym8u / both | 589 | 5129 | -604 | -2625 | -1288 | 6667 | 2 | 316 |
| fibr_dev | retest_native | swing_atr_0.1 | {"M": 3, "tol": 0.0} | sym8u / both | 589 | 5129 | -604 | -2625 | -1288 | 6667 | 2 | 316 |
| fibr_ib | break | tsf_10_120 | {"n": 1, "k": 0.0} | plain60/60 / both | 69 | 1378 | -230 | 257 | 192 | 1556 | 1 | 316 |
| fibr_ib | break_native | tsf_10_120 | {"n": 1, "k": 0.0} | plain60/60 / both | 69 | 1378 | -230 | 257 | 192 | 1556 | 1 | 316 |
| fibr_ib | false_break | vnorm_40 | {"M": 3, "k": 0.5} | plain60/60 / both | 70 | 1392 | -102 | 578 | 387 | 1289 | 1 | 316 |
| fibr_ib | false_break_native | tsf_10_120 | {"M": 1, "k": 0.0} | plain60/60 / both | 69 | 1378 | -230 | 257 | 192 | 1556 | 1 | 316 |
| fibr_ib | reject | tib_40000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 48 | 1387 | -172 | 179 | 115 | 1737 | 1 | 316 |
| fibr_ib | reject_native | swing_pct_20 | {"tol": 1.0, "conf": "close"} | sym8u / both | 70 | 1647 | 59 | 390 | 363 | 1513 | 2 | 316 |
| fibr_ib | retest | tib_40000 | {"M": 6, "tol": 0.5} | sym15u / both | 35 | 1852 | -259 | -56 | 317 | 2356 | 1 | 316 |
| fibr_ib | retest_native | tib_40000 | {"M": 6, "tol": 0.5} | sym15u / both | 46 | 1753 | -130 | -119 | 676 | 2334 | 1 | 316 |
| fibr_on | break | vib_70000 | {"n": 1, "k": 0.0} | sym15u / both | 64 | 1852 | 130 | 1064 | 1266 | 2317 | 1 | 316 |
| fibr_on | break_native | vib_70000 | {"n": 1, "k": 0.0} | sym15u / both | 64 | 1852 | 130 | 1064 | 1266 | 2317 | 1 | 316 |
| fibr_on | false_break | vib_70000 | {"M": 2, "k": 0.5} | sym15u / both | 63 | 1972 | 4 | 965 | 1280 | 2438 | 1 | 316 |
| fibr_on | false_break_native | vib_70000 | {"M": 3, "k": 0.5} | sym15u / both | 59 | 1909 | 61 | 856 | 1398 | 2451 | 1 | 316 |
| fibr_on | reject | trb_10000 | {"tol": 0.0, "conf": "close"} | sym15u / both | 51 | 1325 | 37 | 188 | 90 | 1432 | 1 | 316 |
| fibr_on | reject_native | pnf_56 | {"tol": 1.0, "conf": "body"} | sym8u / both | 37 | 1587 | -6 | 47 | -1673 | 1060 | 2 | 316 |
| fibr_on | retest | time_m_60 | {"M": 10, "tol": 0.5} | sym15u / both | 50 | 1320 | 338 | 170 | -197 | 1798 | 1 | 316 |
| fibr_on | retest_native | tib_40000 | {"M": 10, "tol": 0.5} | sym15u / both | 43 | 1379 | 241 | -496 | 279 | 1605 | 1 | 316 |
| fibr_or | break | urenko_80 | {"n": 1, "k": 0.25} | sym8u / both | 73 | 1315 | 58 | -108 | 446 | 2401 | 2 | 316 |
| fibr_or | break_native | vib_70000 | {"n": 1, "k": 0.0} | sym15u / both | 72 | 1254 | 352 | 342 | 362 | 760 | 1 | 316 |
| fibr_or | false_break | vib_70000 | {"M": 1, "k": 0.0} | sym15u / both | 72 | 1254 | 353 | 342 | 362 | 760 | 1 | 316 |
| fibr_or | false_break_native | vib_70000 | {"M": 1, "k": 0.0} | sym15u / both | 72 | 1254 | 353 | 342 | 362 | 760 | 1 | 316 |
| fibr_or | reject | tsf_10_250 | {"tol": 0.0, "conf": "close"} | sym15u / both | 43 | 1219 | -13 | -154 | -144 | 1109 | 1 | 316 |
| fibr_or | reject_native | pasl_28 | {"tol": 0.5, "conf": "close"} | sym8u / both | 46 | 1249 | -196 | 286 | -615 | 1305 | 2 | 316 |
| fibr_or | retest | urenko_80 | {"M": 10, "tol": 0.0} | sym8u / both | 53 | 1198 | 240 | -1200 | 233 | 1688 | 2 | 316 |
| fibr_or | retest_native | urenko_80 | {"M": 10, "tol": 0.5} | sym8u / both | 63 | 1342 | 216 | -1025 | -198 | 1902 | 2 | 316 |
| fibr_pd | break | urenko_14 | {"n": 1, "k": 0.25} | sym8u / both | 478 | 5765 | -299 | -887 | 917 | 6729 | 2 | 316 |
| fibr_pd | break_native | vsess_450 | {"n": 3, "k": 0.5} | sym15u / both | 350 | 5703 | 131 | 312 | -212 | 5343 | 2 | 316 |
| fibr_pd | false_break | urenko_14 | {"M": 2, "k": 0.5} | sym8u / both | 502 | 4337 | -1072 | -1283 | 1146 | 5343 | 2 | 316 |
| fibr_pd | false_break_native | urenko_14 | {"M": 1, "k": 0.0} | sym8u / both | 502 | 4241 | -1138 | -1686 | 744 | 5361 | 2 | 316 |
| fibr_pd | reject | dlt_30 | {"tol": 0.0, "conf": "close"} | sym15u / both | 315 | 5341 | -282 | -568 | 864 | 6484 | 1 | 316 |
| fibr_pd | reject_native | dlt_30 | {"tol": 0.0, "conf": "close"} | sym15u / both | 315 | 5341 | -282 | -568 | 864 | 6484 | 1 | 316 |
| fibr_pd | retest | rng_10 | {"M": 10, "tol": 0.5} | sym15u / both | 335 | 4058 | -172 | -789 | -1006 | 2492 | 2 | 316 |
| fibr_pd | retest_native | vol_4000 | {"M": 6, "tol": 0.0} | sym8u / both | 170 | 3581 | -133 | 288 | 1428 | 5231 | 2 | 316 |
| piv_cama | break | mom_14 | {"n": 1, "k": 0.0} | sym8u / both | 424 | 4941 | -2 | -940 | -595 | 5085 | 2 | 316 |
| piv_cama | break_native | mom_14 | {"n": 1, "k": 0.0} | sym8u / both | 424 | 4941 | -2 | -940 | -595 | 5085 | 2 | 316 |
| piv_cama | false_break | tm30 | {"M": 1, "k": 0.0} | plain60/60 / both | 756 | 4458 | -1001 | -1262 | -3016 | 4644 | 1 | 316 |
| piv_cama | false_break_native | tm30 | {"M": 1, "k": 0.0} | plain60/60 / both | 756 | 4458 | -1001 | -1262 | -3016 | 4644 | 1 | 316 |
| piv_cama | reject | vol_750 | {"tol": 1.0, "conf": "close"} | asym10u/20u / both | 319 | 4729 | 80 | -1224 | 383 | 5394 | 2 | 316 |
| piv_cama | reject_native | dib_400 | {"tol": 0.5, "conf": "body"} | sym15u / both | 524 | 4514 | -959 | 162 | 2233 | 5173 | 1 | 316 |
| piv_cama | retest | swing_atr_0.25 | {"M": 10, "tol": 0.5} | plain60/60 / both | 762 | 3986 | -81 | -205 | -81 | 4658 | 2 | 316 |
| piv_cama | retest_native | pnf_5 | {"M": 10, "tol": 0.5} | plain60/60 / both | 751 | 4190 | -481 | -909 | -37 | 3794 | 2 | 316 |
| piv_floor | break | urenko_14 | {"n": 1, "k": 0.0} | sym8u / both | 382 | 4710 | 141 | -334 | 1289 | 6038 | 2 | 316 |
| piv_floor | break_native | urenko_14 | {"n": 1, "k": 0.0} | sym8u / both | 382 | 4710 | 141 | -334 | 1289 | 6038 | 2 | 316 |
| piv_floor | false_break | renko_14 | {"M": 1, "k": 0.0} | sym8u / both | 421 | 4030 | -789 | -1381 | 163 | 4832 | 2 | 316 |
| piv_floor | false_break_native | vsess_600 | {"M": 2, "k": 0.5} | sym8u / both | 505 | 4114 | -1401 | -606 | 320 | 3891 | 2 | 316 |
| piv_floor | reject | time_m_13 | {"tol": 0.5, "conf": "body"} | sym15u / both | 175 | 2989 | 709 | -2785 | -305 | 2717 | 1 | 316 |
| piv_floor | reject_native | renko_10 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 314 | 3167 | -34 | -152 | -1376 | 4319 | 2 | 316 |
| piv_floor | retest | rng_14 | {"M": 10, "tol": 0.0} | asym20u/10u / both | 256 | 4437 | -302 | -263 | 511 | 3370 | 2 | 316 |
| piv_floor | retest_native | rng_14 | {"M": 10, "tol": 0.0} | asym20u/10u / both | 256 | 4437 | -302 | -263 | 511 | 3370 | 2 | 316 |
| piv_wf | break | vsess_300 | {"n": 1, "k": 0.0} | asym20u/10u / both | 339 | 3910 | -696 | -58 | 2505 | 4975 | 2 | 316 |
| piv_wf | break_native | vsess_600 | {"n": 1, "k": 0.25} | asym20u/10u / both | 383 | 3937 | -644 | -270 | 86 | 4247 | 2 | 316 |
| piv_wf | false_break | mom_80 | {"M": 1, "k": 0.0} | plain60/60 / both | 463 | 3491 | -457 | 754 | 1343 | 3641 | 2 | 316 |
| piv_wf | false_break_native | vsess_200 | {"M": 2, "k": 0.5} | sym8u / both | 424 | 3756 | -1283 | -250 | -620 | 5426 | 2 | 316 |
| piv_wf | reject | rng_14 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 350 | 4928 | -45 | -2724 | -1189 | 4016 | 2 | 316 |
| piv_wf | reject_native | rng_14 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 353 | 5058 | -169 | -1885 | -1437 | 4138 | 2 | 316 |
| piv_wf | retest | rng_20 | {"M": 10, "tol": 0.0} | plain60/60 / both | 454 | 3566 | -208 | -967 | -448 | 4765 | 2 | 316 |
| piv_wf | retest_native | mrenko_14 | {"M": 6, "tol": 0.5} | sym15u / both | 246 | 4286 | -12 | 529 | -29 | 5442 | 2 | 316 |
| swcluster | break | rng_10 | {"n": 2, "k": 0.25} | sym15u / both | 58 | 1626 | -278 | 139 | 621 | 1919 | 2 | 316 |
| swcluster | break_native | urenko_10 | {"n": 2, "k": 0.0} | sym15u / both | 56 | 1563 | -267 | -461 | -723 | 1886 | 2 | 316 |
| swcluster | false_break | vsess_450 | {"M": 2, "k": 0.5} | sym15u / both | 66 | 2023 | -73 | -439 | 1036 | 2700 | 2 | 316 |
| swcluster | false_break_native | vsess_300 | {"M": 1, "k": 0.5} | asym20u/10u / both | 62 | 2179 | -126 | -134 | 526 | 2227 | 2 | 316 |
| swcluster | reject | time_s_20 | {"tol": 0.0, "conf": "close"} | asym20u/10u / both | 70 | 1465 | -216 | 11 | -482 | 514 | 2 | 316 |
| swcluster | reject_native | time_s_20 | {"tol": 0.0, "conf": "close"} | asym20u/10u / both | 70 | 1465 | -216 | 11 | -482 | 514 | 2 | 316 |
| swcluster | retest | drb_400 | {"M": 3, "tol": 0.5} | asym20u/10u / both | 47 | 1940 | -18 | 50 | -70 | 2287 | 2 | 316 |
| swcluster | retest_native | drb_400 | {"M": 3, "tol": 0.5} | asym20u/10u / both | 49 | 1940 | 16 | -65 | -149 | 2378 | 2 | 316 |
| swsr15 | break | mrenko_28 | {"n": 3, "k": 0.5} | plain60/60 / both | 574 | 3791 | -645 | 1502 | -523 | 5252 | 1 | 316 |
| swsr15 | break_native | vsess_600 | {"n": 1, "k": 0.25} | sym15u / both | 392 | 3619 | 209 | -1220 | -45 | 3614 | 2 | 316 |
| swsr15 | false_break | rng_14 | {"M": 1, "k": 0.5} | sym30u / both | 306 | 3229 | -67 | -1774 | -293 | 4938 | 2 | 316 |
| swsr15 | false_break_native | rng_40 | {"M": 1, "k": 0.5} | sym8u / both | 265 | 4348 | -242 | -912 | -1026 | 5583 | 2 | 316 |
| swsr15 | reject | vnorm_80 | {"tol": 0.5, "conf": "body"} | sym15u / both | 215 | 3510 | -164 | -304 | 405 | 3543 | 1 | 316 |
| swsr15 | reject_native | rng_28 | {"tol": 1.0, "conf": "body"} | sym15u / both | 319 | 3412 | -517 | -1304 | -3026 | 1459 | 2 | 316 |
| swsr15 | retest | rng_14 | {"M": 3, "tol": 0.0} | sym8u / both | 405 | 4649 | 96 | -498 | -521 | 4416 | 2 | 316 |
| swsr15 | retest_native | rng_14 | {"M": 3, "tol": 0.0} | sym8u / both | 405 | 4649 | 96 | -498 | -521 | 4416 | 2 | 316 |
| swsr5 | break | rng_56 | {"n": 2, "k": 0.25} | sym8u / both | 307 | 4537 | 869 | 244 | 2603 | 6436 | 2 | 316 |
| swsr5 | break_native | rng_14 | {"n": 3, "k": 0.25} | asym10u/20u / both | 400 | 4526 | 332 | -615 | 3218 | 4400 | 2 | 316 |
| swsr5 | false_break | rng_56 | {"M": 1, "k": 0.5} | sym8u / both | 312 | 4751 | 75 | 91 | 2414 | 3848 | 2 | 316 |
| swsr5 | false_break_native | urenko_56 | {"M": 1, "k": 0.5} | sym8u / both | 261 | 5000 | 423 | 799 | 954 | 3906 | 2 | 316 |
| swsr5 | reject | tick_300 | {"tol": 1.0, "conf": "close"} | asym10u/20u / both | 353 | 4235 | 284 | 440 | 3082 | 2922 | 2 | 316 |
| swsr5 | reject_native | vrb_3500 | {"tol": 0.5, "conf": "body"} | plain60/60 / both | 546 | 3929 | 150 | 374 | 1458 | 4745 | 1 | 316 |
| swsr5 | retest | cusum_40 | {"M": 10, "tol": 0.5} | sym15u / both | 308 | 4720 | 678 | -490 | -858 | 6174 | 1 | 316 |
| swsr5 | retest_native | cusum_56 | {"M": 6, "tol": 0.5} | plain60/60 / both | 742 | 4223 | 47 | -865 | 897 | 5281 | 1 | 316 |
| swsr60 | break | dib_6000 | {"n": 2, "k": 0.25} | sym15u / both | 191 | 3147 | 12 | -785 | 841 | 3304 | 1 | 316 |
| swsr60 | break_native | frenko_10 | {"n": 1, "k": 0.0} | sym15u / both | 405 | 2846 | -549 | 57 | -663 | 3481 | 1 | 316 |
| swsr60 | false_break | rng_14 | {"M": 1, "k": 0.0} | sym8u / both | 334 | 3523 | -235 | -101 | 192 | 5242 | 2 | 316 |
| swsr60 | false_break_native | vsess_200 | {"M": 1, "k": 0.5} | sym8u / both | 253 | 4204 | -609 | -318 | 70 | 4747 | 2 | 316 |
| swsr60 | reject | tick_300 | {"tol": 0.0, "conf": "close"} | asym20u/10u / both | 193 | 2146 | -293 | -1139 | 453 | 2049 | 2 | 316 |
| swsr60 | reject_native | drb_6000 | {"tol": 0.5, "conf": "body"} | sym15u / both | 138 | 2419 | 2 | 356 | -367 | 2198 | 1 | 316 |
| swsr60 | retest | tick_3200 | {"M": 3, "tol": 0.5} | sym8u / both | 101 | 2504 | 211 | 38 | -77 | 818 | 2 | 316 |
| swsr60 | retest_native | time_m_1 | {"M": 3, "tol": 0.0} | sym15u / both | 172 | 2338 | -260 | -260 | 1015 | 2495 | 1 | 316 |
| stack | break | mom_20 | {"k": 3, "cw": 1.0} | sym15u / both | 158 | 4433 | -1105 | 219 | 562 | 4615 | 2 | 316 |
| stack | break_native | tib_400 | {"k": 3, "cw": 1.0} | sym15u / both | 265 | 4834 | 101 | 499 | 821 | 5224 | 1 | 316 |
| stack | reject | vnorm_400 | {"k": 2, "cw": 0.5} | sym15u / both | 228 | 3849 | -351 | -291 | -274 | 1905 | 1 | 316 |
| stack | reject_native | vnorm_80 | {"k": 3, "cw": 1.0} | sym15u / both | 266 | 3272 | -113 | -258 | -1952 | 383 | 1 | 316 |
| book_walls | break | time_s_45 | {"n": 1, "k": 0.0} | sym30u / both | 103 | 1859 | -200 | 208 | 718 | 1460 | 2 | 313 |
| book_walls | break_native | time_s_45 | {"n": 1, "k": 0.0} | sym30u / both | 103 | 1859 | -203 | 208 | 718 | 1460 | 2 | 313 |
| book_walls | false_break | dib_700 | {"M": 1, "k": 0.0} | sym15u / both | 54 | 1020 | -630 | -597 | -345 | 292 | 1 | 313 |
| book_walls | false_break_native | dib_700 | {"M": 1, "k": 0.0} | sym15u / both | 54 | 1020 | -630 | -597 | -345 | 292 | 1 | 313 |
| book_walls | reject | time_s_45 | {"tol": 1.0, "conf": "body"} | sym30u / both | 120 | 2180 | 330 | -195 | -753 | 2111 | 2 | 313 |
| book_walls | reject_native | time_s_45 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 150 | 2087 | -108 | -849 | -1399 | 2303 | 2 | 313 |
| book_walls | retest | time_s_20 | {"M": 3, "tol": 0.5} | sym30u / both | 125 | 1646 | -535 | 663 | 1320 | 2184 | 2 | 313 |
| book_walls | retest_native | time_s_10 | {"M": 3, "tol": 0.5} | sym30u / both | 142 | 1452 | -1160 | -124 | -1041 | 2053 | 2 | 313 |
| book_walls_loose | break | time_s_20 | {"n": 3, "k": 0.5} | sym30u / both | 238 | 3990 | -795 | -1389 | 1328 | 3703 | 2 | 315 |
| book_walls_loose | break_native | time_s_20 | {"n": 2, "k": 0.25} | sym30u / both | 236 | 3824 | -918 | -1217 | -251 | 3076 | 2 | 315 |
| book_walls_loose | false_break | vib_2000 | {"M": 3, "k": 0.5} | sym15u / both | 77 | 2023 | -1249 | -345 | -729 | 1888 | 1 | 315 |
| book_walls_loose | false_break_native | vib_2000 | {"M": 1, "k": 0.0} | sym15u / both | 70 | 1916 | -467 | -943 | 49 | 1098 | 1 | 315 |
| book_walls_loose | reject | vsess_450 | {"tol": 0.5, "conf": "close"} | sym30u / both | 199 | 3919 | 309 | -979 | -970 | 4391 | 2 | 315 |
| book_walls_loose | reject_native | vsess_450 | {"tol": 0.5, "conf": "close"} | sym30u / both | 212 | 3722 | 348 | -438 | -998 | 3566 | 2 | 315 |
| book_walls_loose | retest | time_s_15 | {"M": 6, "tol": 0.5} | asym15u/30u / both | 347 | 2857 | -1073 | -2456 | -2375 | 3612 | 2 | 315 |
| book_walls_loose | retest_native | time_s_15 | {"M": 6, "tol": 0.5} | sym30u / both | 268 | 2810 | 735 | -412 | -3504 | 3056 | 2 | 315 |
| channel | break | vsess_450 | {"n": 3, "k": 0.25} | sym15u / both | 378 | 5612 | -438 | -44 | 2099 | 7433 | 2 | 316 |
| channel | break_native | vsess_450 | {"n": 3, "k": 0.25} | sym15u / both | 376 | 7008 | -848 | -46 | -14 | 8343 | 2 | 316 |
| channel | false_break | vsess_120 | {"M": 2, "k": 0.5} | sym15u / both | 355 | 5457 | -533 | 462 | 2268 | 5288 | 2 | 316 |
| channel | false_break_native | vib_15000 | {"M": 1, "k": 0.0} | sym15u / both | 295 | 5084 | 318 | 92 | 513 | 5119 | 1 | 316 |
| channel | reject | vsess_600 | {"tol": 0.0, "conf": "close"} | asym15u/30u / both | 357 | 5310 | -323 | -934 | -2058 | 4288 | 2 | 316 |
| channel | reject_native | vsess_600 | {"tol": 0.0, "conf": "close"} | asym15u/30u / both | 357 | 5310 | -323 | -934 | -2058 | 4288 | 2 | 316 |
| channel | retest | vol_350 | {"M": 10, "tol": 0.5} | sym8u / both | 343 | 4297 | -202 | -15 | 1756 | 3940 | 2 | 316 |
| channel | retest_native | vsess_600 | {"M": 10, "tol": 0.5} | asym15u/30u / both | 357 | 4849 | -332 | -141 | 70 | 5483 | 2 | 316 |
| fvg15 | break | vsess_80 | {"n": 1, "k": 0.0} | asym10u/20u / both | 188 | 5209 | -228 | -231 | 1957 | 5375 | 2 | 316 |
| fvg15 | break_native | vsess_80 | {"n": 1, "k": 0.0} | asym10u/20u / both | 188 | 5209 | -228 | -231 | 1957 | 5375 | 2 | 316 |
| fvg15 | false_break | vsess_80 | {"M": 1, "k": 0.5} | sym15u / both | 175 | 5271 | 346 | -857 | 2386 | 5314 | 2 | 316 |
| fvg15 | false_break_native | vsess_80 | {"M": 2, "k": 0.5} | sym15u / both | 174 | 5186 | 122 | -301 | 2084 | 4374 | 2 | 316 |
| fvg15 | reject | vsess_600 | {"tol": 0.0, "conf": "body"} | sym15u / both | 208 | 3047 | -638 | -728 | 667 | 3182 | 2 | 316 |
| fvg15 | reject_native | mrenko_14 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 213 | 3723 | -565 | -32 | 392 | 4326 | 2 | 316 |
| fvg15 | retest | vrb_400 | {"M": 6, "tol": 0.5} | sym15u / both | 176 | 4311 | -153 | 822 | -98 | 4262 | 1 | 316 |
| fvg15 | retest_native | vrb_400 | {"M": 6, "tol": 0.5} | sym15u / both | 178 | 4081 | -555 | 1076 | -732 | 4005 | 1 | 316 |
| fvg5 | break | rng_14 | {"n": 1, "k": 0.25} | sym15u / both | 281 | 5292 | -198 | -519 | 914 | 8489 | 2 | 316 |
| fvg5 | break_native | dlt_70 | {"n": 1, "k": 0.0} | sym8u / both | 324 | 4647 | -366 | -441 | 1099 | 4257 | 2 | 316 |
| fvg5 | false_break | time_s_15 | {"M": 1, "k": 0.5} | sym15u / both | 470 | 4365 | -507 | 416 | -1974 | 3555 | 2 | 316 |
| fvg5 | false_break_native | renko_10 | {"M": 2, "k": 0.5} | asym20u/10u / both | 374 | 4168 | -514 | -760 | -2318 | 3297 | 2 | 316 |
| fvg5 | reject | mrenko_10 | {"tol": 1.0, "conf": "body"} | sym15u / both | 326 | 5293 | -657 | -3 | -1020 | 7490 | 1 | 316 |
| fvg5 | reject_native | mrenko_10 | {"tol": 1.0, "conf": "body"} | sym15u / both | 345 | 4619 | -963 | -126 | -1590 | 6845 | 1 | 316 |
| fvg5 | retest | rng_14 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 295 | 3786 | -310 | -1291 | -2350 | 3812 | 2 | 316 |
| fvg5 | retest_native | rng_14 | {"M": 3, "tol": 0.0} | asym20u/10u / both | 295 | 3786 | -310 | -1291 | -2350 | 3812 | 2 | 316 |
| gaps | break | rng_14 | {"n": 2, "k": 0.5} | sym30u / both | 203 | 4918 | 175 | 1622 | -134 | 4280 | 2 | 316 |
| gaps | break_native | rng_14 | {"n": 2, "k": 0.25} | sym30u / both | 204 | 4873 | -73 | 1174 | -1762 | 5112 | 2 | 316 |
| gaps | false_break | swing_atr_0.15 | {"M": 1, "k": 0.0} | plain60/60 / both | 427 | 4246 | -448 | -197 | 465 | 5311 | 2 | 316 |
| gaps | false_break_native | swing_atr_0.15 | {"M": 1, "k": 0.0} | plain60/60 / both | 427 | 4246 | -448 | -197 | 465 | 5311 | 2 | 316 |
| gaps | reject | renko_14 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 165 | 2926 | -291 | -70 | 673 | 2969 | 2 | 316 |
| gaps | reject_native | renko_14 | {"tol": 0.5, "conf": "body"} | asym20u/10u / both | 171 | 3622 | -453 | 303 | 1417 | 3943 | 2 | 316 |
| gaps | retest | rng_10 | {"M": 6, "tol": 0.5} | sym15u / both | 231 | 2841 | -237 | -914 | -2219 | 2400 | 2 | 316 |
| gaps | retest_native | dchg_14 | {"M": 6, "tol": 0.5} | plain60/60 / both | 377 | 2877 | 380 | -475 | 340 | 2584 | 1 | 316 |
| mmove | break | urenko_10 | {"n": 3, "k": 0.5} | asym20u/10u / both | 438 | 4962 | -313 | -3 | -1322 | 4980 | 2 | 316 |
| mmove | break_native | rng_10 | {"n": 2, "k": 0.25} | sym15u / both | 377 | 5162 | -997 | 528 | 750 | 4303 | 2 | 316 |
| mmove | false_break | tm780 | {"M": 1, "k": 0.0} | plain60/60 / both | 685 | 5305 | -588 | -1422 | 578 | 4075 | 1 | 316 |
| mmove | false_break_native | vrb_2000 | {"M": 3, "k": 0.5} | sym15u / both | 292 | 5632 | -129 | -106 | 297 | 3674 | 1 | 316 |
| mmove | reject | vsess_300 | {"tol": 0.5, "conf": "body"} | sym30u / both | 291 | 4824 | -856 | -1526 | -641 | 4689 | 2 | 316 |
| mmove | reject_native | vsess_600 | {"tol": 0.0, "conf": "body"} | sym30u / both | 271 | 4493 | -1188 | -913 | 4061 | 5600 | 2 | 316 |
| mmove | retest | pnf_7 | {"M": 10, "tol": 0.5} | sym8u / both | 280 | 4929 | 16 | 565 | 1548 | 5613 | 2 | 316 |
| mmove | retest_native | vsess_300 | {"M": 10, "tol": 0.0} | asym15u/30u / both | 275 | 4539 | -916 | -332 | 1649 | 4856 | 2 | 316 |
| ob15 | break | tick_500 | {"n": 1, "k": 0.25} | sym8u / both | 67 | 1479 | 248 | 613 | 1271 | 1510 | 2 | 316 |
| ob15 | break_native | mrenko_14 | {"n": 2, "k": 0.25} | plain60/60 / both | 91 | 1395 | 9 | -204 | 659 | 1133 | 2 | 316 |
| ob15 | false_break | cdr_250 | {"M": 1, "k": 0.0} | plain60/60 / both | 72 | 1334 | 214 | 103 | 325 | 1341 | 1 | 316 |
| ob15 | false_break_native | renko_10 | {"M": 1, "k": 0.5} | asym20u/10u / both | 76 | 1926 | 8 | 145 | -703 | 2058 | 2 | 316 |
| ob15 | reject | vsess_450 | {"tol": 0.5, "conf": "close"} | sym30u / both | 77 | 2019 | -196 | -820 | -161 | 1471 | 2 | 316 |
| ob15 | reject_native | vol_500 | {"tol": 1.0, "conf": "body"} | asym10u/20u / both | 80 | 2091 | -76 | -8 | 402 | 2181 | 2 | 316 |
| ob15 | retest | trb_2000 | {"M": 6, "tol": 0.5} | sym15u / both | 35 | 1683 | 45 | 174 | 651 | 1951 | 1 | 316 |
| ob15 | retest_native | renko_10 | {"M": 6, "tol": 0.5} | asym20u/10u / both | 55 | 1463 | -72 | 237 | -391 | 1011 | 2 | 316 |
| ob5 | break | swing_atr_0.1 | {"n": 1, "k": 0.5} | asym20u/10u / both | 175 | 3355 | -522 | -1036 | -412 | 4388 | 2 | 316 |
| ob5 | break_native | swing_atr_0.1 | {"n": 1, "k": 0.25} | asym20u/10u / both | 178 | 3367 | -697 | -1655 | 60 | 3837 | 2 | 316 |
| ob5 | false_break | lbrk_3_10 | {"M": 1, "k": 0.5} | asym20u/10u / both | 169 | 2782 | -155 | -395 | 376 | 2558 | 2 | 316 |
| ob5 | false_break_native | lbrk_3_10 | {"M": 1, "k": 0.5} | plain60/60 / both | 193 | 2283 | -258 | -394 | -88 | 3053 | 2 | 316 |
| ob5 | reject | tib_240 | {"tol": 1.0, "conf": "body"} | sym15u / both | 216 | 2886 | -141 | -719 | 234 | 3097 | 1 | 316 |
| ob5 | reject_native | drb_400 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 270 | 3122 | 14 | 500 | 913 | 3865 | 1 | 316 |
| ob5 | retest | renko_10 | {"M": 10, "tol": 0.0} | asym15u/30u / both | 98 | 2501 | 212 | 19 | 662 | 2760 | 2 | 316 |
| ob5 | retest_native | renko_10 | {"M": 10, "tol": 0.0} | asym15u/30u / both | 98 | 2501 | 212 | 19 | 662 | 2760 | 2 | 316 |
| open_range | break | frenko_112 | {"n": 2, "k": 0.25} | sym15u / both | 35 | 1363 | 224 | 154 | -39 | 1453 | 1 | 316 |
| open_range | break_native | urenko_56 | {"n": 1, "k": 0.5} | sym8u / both | 57 | 1340 | 201 | 827 | 559 | 1477 | 2 | 316 |
| open_range | false_break | dlt_600 | {"M": 1, "k": 0.0} | sym15u / both | 70 | 1010 | 198 | 258 | 592 | 798 | 1 | 316 |
| open_range | false_break_native | dlt_600 | {"M": 1, "k": 0.0} | sym15u / both | 70 | 1010 | 198 | 258 | 592 | 798 | 1 | 316 |
| open_range | reject | cusum_80 | {"tol": 1.0, "conf": "body"} | sym15u / both | 30 | 1749 | -167 | -524 | 629 | 1343 | 1 | 316 |
| open_range | reject_native | dol_4000 | {"tol": 1.0, "conf": "body"} | sym15u / both | 46 | 1842 | -333 | 343 | -407 | 1712 | 1 | 316 |
| open_range | retest | tib_40000 | {"M": 10, "tol": 0.5} | sym15u / both | 42 | 1729 | 78 | 85 | -517 | 1653 | 1 | 316 |
| open_range | retest_native | tib_40000 | {"M": 10, "tol": 0.5} | sym15u / both | 44 | 1630 | 90 | 126 | -312 | 1681 | 1 | 316 |
| opens | break | vsess_600 | {"n": 2, "k": 0.0} | sym8u / both | 362 | 3575 | -134 | 94 | -503 | 3879 | 2 | 316 |
| opens | break_native | vsess_600 | {"n": 2, "k": 0.0} | sym8u / both | 362 | 3575 | -134 | 94 | -503 | 3879 | 2 | 316 |
| opens | false_break | vsess_600 | {"M": 1, "k": 0.0} | asym20u/10u / both | 278 | 3529 | -496 | 901 | 173 | 3200 | 2 | 316 |
| opens | false_break_native | vsess_600 | {"M": 1, "k": 0.0} | asym20u/10u / both | 278 | 3529 | -496 | 901 | 173 | 3200 | 2 | 316 |
| opens | reject | rv_12_8 | {"tol": 0.5, "conf": "body"} | plain60/60 / both | 349 | 2922 | 367 | 168 | -977 | 3242 | 1 | 316 |
| opens | reject_native | dib_240 | {"tol": 0.5, "conf": "body"} | sym15u / both | 326 | 2567 | 351 | -48 | 259 | 2256 | 1 | 316 |
| opens | retest | time_s_10 | {"M": 3, "tol": 0.5} | sym15u / both | 441 | 3671 | -253 | -100 | -1031 | 4725 | 2 | 316 |
| opens | retest_native | tib_400 | {"M": 6, "tol": 0.5} | sym15u / both | 258 | 3460 | -259 | 680 | -1474 | 3879 | 1 | 316 |
| prior_day | break | time_s_15 | {"n": 1, "k": 0.0} | sym30u / both | 241 | 3779 | -42 | 445 | -273 | 3868 | 2 | 316 |
| prior_day | break_native | time_s_15 | {"n": 1, "k": 0.0} | sym30u / both | 241 | 3779 | -42 | 445 | -273 | 3868 | 2 | 316 |
| prior_day | false_break | vsess_300 | {"M": 1, "k": 0.5} | sym15u / both | 275 | 3934 | -685 | -752 | 196 | 4196 | 2 | 316 |
| prior_day | false_break_native | vsess_200 | {"M": 1, "k": 0.5} | sym8u / both | 313 | 3726 | -632 | -1514 | -2518 | 2479 | 2 | 316 |
| prior_day | reject | rng_10 | {"tol": 0.0, "conf": "body"} | sym30u / both | 196 | 2853 | 1004 | -338 | -174 | 2975 | 2 | 316 |
| prior_day | reject_native | time_s_20 | {"tol": 0.5, "conf": "body"} | asym10u/20u / both | 339 | 3195 | 212 | 105 | -860 | 2276 | 2 | 316 |
| prior_day | retest | vsess_450 | {"M": 10, "tol": 0.0} | asym20u/10u / both | 220 | 3144 | -200 | -218 | 1381 | 3783 | 2 | 316 |
| prior_day | retest_native | vsess_450 | {"M": 10, "tol": 0.0} | asym20u/10u / both | 220 | 3144 | -200 | -218 | 1381 | 3783 | 2 | 316 |
| profile_nodes | break | vol_350 | {"n": 2, "k": 0.25} | sym8u / both | 312 | 5604 | -351 | 1074 | -89 | 5675 | 2 | 316 |
| profile_nodes | break_native | vol_350 | {"n": 2, "k": 0.25} | sym8u / both | 315 | 6822 | -337 | 673 | 881 | 6105 | 2 | 316 |
| profile_nodes | false_break | vsess_300 | {"M": 1, "k": 0.5} | asym10u/20u / both | 329 | 4201 | -503 | -1129 | -328 | 5429 | 2 | 316 |
| profile_nodes | false_break_native | rng_28 | {"M": 2, "k": 0.5} | plain60/60 / both | 558 | 3484 | -740 | 546 | 962 | 4423 | 2 | 316 |
| profile_nodes | reject | vsess_600 | {"tol": 0.0, "conf": "body"} | asym10u/20u / both | 330 | 3914 | -616 | 124 | 44 | 3488 | 2 | 316 |
| profile_nodes | reject_native | renko_10 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 369 | 4029 | 332 | -911 | -262 | 3245 | 2 | 316 |
| profile_nodes | retest | mrenko_10 | {"M": 10, "tol": 0.5} | sym15u / both | 296 | 4628 | -315 | 325 | 906 | 5594 | 2 | 316 |
| profile_nodes | retest_native | mrenko_10 | {"M": 10, "tol": 0.5} | asym10u/20u / both | 312 | 4893 | -272 | -130 | 1463 | 6547 | 2 | 316 |
| profile_va | break | vsess_450 | {"n": 1, "k": 0.5} | asym10u/20u / both | 303 | 4101 | 344 | -93 | 1574 | 5036 | 2 | 316 |
| profile_va | break_native | rng_10 | {"n": 1, "k": 0.5} | sym15u / both | 295 | 4390 | 441 | 1089 | 434 | 4834 | 2 | 316 |
| profile_va | false_break | time_s_20 | {"M": 2, "k": 0.5} | sym15u / both | 406 | 4140 | -236 | 556 | 105 | 4352 | 2 | 316 |
| profile_va | false_break_native | time_s_20 | {"M": 2, "k": 0.5} | sym15u / both | 408 | 4355 | -797 | 1115 | 377 | 4710 | 2 | 316 |
| profile_va | reject | tm45 | {"tol": 0.0, "conf": "close"} | sym15u / both | 272 | 3560 | 36 | -985 | -1281 | 2925 | 1 | 316 |
| profile_va | reject_native | vnorm_1500 | {"tol": 1.0, "conf": "body"} | sym15u / both | 257 | 4574 | -103 | -656 | -1855 | 4146 | 1 | 316 |
| profile_va | retest | rng_10 | {"M": 6, "tol": 0.5} | sym15u / both | 278 | 3166 | -186 | 347 | -497 | 3338 | 2 | 316 |
| profile_va | retest_native | swing_pct_8 | {"M": 10, "tol": 0.5} | plain60/60 / both | 528 | 2876 | -589 | -641 | 945 | 3902 | 1 | 316 |
| round | break | urenko_10 | {"n": 1, "k": 0.5} | asym10u/20u / both | 482 | 5011 | -279 | 136 | 687 | 3865 | 2 | 316 |
| round | break_native | urenko_10 | {"n": 1, "k": 0.5} | asym10u/20u / both | 490 | 5483 | -287 | 563 | 338 | 4687 | 2 | 316 |
| round | false_break | vsess_600 | {"M": 3, "k": 0.5} | sym15u / both | 510 | 5082 | 49 | 1726 | 822 | 2815 | 2 | 316 |
| round | false_break_native | vsess_600 | {"M": 2, "k": 0.0} | sym15u / both | 512 | 4615 | 55 | 1226 | 1172 | 2100 | 2 | 316 |
| round | reject | rng_14 | {"tol": 1.0, "conf": "close"} | asym15u/30u / both | 357 | 5332 | -34 | -2185 | -928 | 2256 | 2 | 316 |
| round | reject_native | rng_14 | {"tol": 0.5, "conf": "close"} | asym15u/30u / both | 352 | 6253 | -388 | -1954 | -762 | 2373 | 2 | 316 |
| round | retest | trb_400 | {"M": 6, "tol": 0.5} | plain60/60 / both | 652 | 4376 | -446 | -203 | 687 | 3945 | 1 | 316 |
| round | retest_native | tib_2000 | {"M": 10, "tol": 0.5} | plain60/60 / both | 746 | 4186 | -64 | -517 | -1818 | 3708 | 1 | 316 |
| session_hl | break | mrenko_14 | {"n": 1, "k": 0.5} | asym20u/10u / both | 35 | 1223 | -91 | 74 | 143 | 1012 | 2 | 316 |
| session_hl | break_native | vib_70000 | {"n": 1, "k": 0.0} | sym15u / both | 51 | 1192 | 231 | 534 | 88 | 618 | 1 | 316 |
| session_hl | false_break | mom_112 | {"M": 2, "k": 0.5} | sym8u / both | 68 | 1379 | 345 | -101 | -707 | 1114 | 2 | 316 |
| session_hl | false_break_native | vib_70000 | {"M": 1, "k": 0.0} | sym15u / both | 50 | 1312 | 222 | 534 | 143 | 739 | 1 | 316 |
| session_hl | reject | swing_pct_20 | {"tol": 0.5, "conf": "close"} | sym8u / both | 32 | 1191 | 175 | 156 | 5 | 941 | 2 | 316 |
| session_hl | reject_native | tick_1300 | {"tol": 1.0, "conf": "close"} | sym8u / both | 33 | 1362 | -408 | 57 | -145 | 1310 | 2 | 316 |
| session_hl | retest | pnf_40 | {"M": 3, "tol": 0.5} | sym8u / both | 32 | 951 | 132 | -13 | -94 | 676 | 2 | 316 |
| session_hl | retest_native | mom_80 | {"M": 6, "tol": 0.5} | plain60/60 / both | 42 | 1071 | 10 | -357 | 55 | 691 | 2 | 316 |
| trendline | break | pnf_7 | {"n": 2, "k": 0.5} | sym8u / both | 281 | 5286 | -79 | 1093 | -1763 | 5618 | 2 | 316 |
| trendline | break_native | time_s_15 | {"n": 1, "k": 0.25} | sym30u / both | 386 | 5183 | 28 | -953 | -2002 | 5106 | 2 | 316 |
| trendline | false_break | vrb_1200 | {"M": 1, "k": 0.5} | sym8u / both | 322 | 5093 | -260 | 369 | 2446 | 4012 | 2 | 316 |
| trendline | false_break_native | vrb_1200 | {"M": 2, "k": 0.0} | sym8u / both | 334 | 4642 | -313 | 327 | 1910 | 3646 | 2 | 316 |
| trendline | reject | renko_10 | {"tol": 1.0, "conf": "body"} | asym15u/30u / both | 283 | 4025 | 323 | 845 | 800 | 4111 | 2 | 316 |
| trendline | reject_native | renko_40 | {"tol": 1.0, "conf": "body"} | sym8u / both | 189 | 3437 | 168 | 1008 | 331 | 2242 | 2 | 316 |
| trendline | retest | kagi_20 | {"M": 10, "tol": 0.0} | sym15u / both | 269 | 4489 | -68 | -1301 | 1266 | 3849 | 2 | 316 |
| trendline | retest_native | kagi_20 | {"M": 10, "tol": 0.0} | sym15u / both | 269 | 4489 | -68 | -1301 | 1266 | 3849 | 2 | 316 |
| uw_dp | break | rng_10 | {"n": 2, "k": 0.5} | asym10u/20u / both | 248 | 3109 | 0 | 0 | -194 | 4482 | 2 | 315 |
| uw_dp | break_native | rng_10 | {"n": 2, "k": 0.25} | plain60/60 / both | 321 | 3370 | 0 | 0 | -211 | 3635 | 2 | 315 |
| uw_dp | false_break | lbrk_3_20 | {"M": 1, "k": 0.0} | plain60/60 / both | 287 | 2541 | 0 | 0 | 860 | 3869 | 1 | 315 |
| uw_dp | false_break_native | lbrk_3_20 | {"M": 2, "k": 0.5} | plain60/60 / both | 284 | 2570 | 0 | 0 | 860 | 3898 | 1 | 315 |
| uw_dp | reject | rng_10 | {"tol": 1.0, "conf": "body"} | asym10u/20u / both | 241 | 3076 | 0 | 0 | -185 | 3668 | 2 | 315 |
| uw_dp | reject_native | cdr_160 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 365 | 2903 | 0 | 0 | 640 | 2809 | 2 | 315 |
| uw_dp | retest | dchg_28 | {"M": 3, "tol": 0.0} | sym15u / both | 152 | 3224 | 0 | 0 | 812 | 3434 | 1 | 315 |
| uw_dp | retest_native | dchg_14 | {"M": 10, "tol": 0.5} | plain60/60 / both | 342 | 3604 | 0 | 0 | 54 | 3859 | 1 | 315 |
| uw_ndx | break | mrenko_28 | {"n": 1, "k": 0.0} | sym15u / both | 186 | 3379 | 0 | 665 | -253 | 4991 | 1 | 316 |
| uw_ndx | break_native | mrenko_28 | {"n": 1, "k": 0.0} | sym15u / both | 186 | 3379 | 0 | 665 | -253 | 4991 | 1 | 316 |
| uw_ndx | false_break | vsess_120 | {"M": 1, "k": 0.5} | sym8u / both | 282 | 2880 | 0 | 798 | -20 | 2253 | 2 | 316 |
| uw_ndx | false_break_native | mrenko_28 | {"M": 3, "k": 0.5} | sym15u / both | 188 | 3056 | 0 | 475 | -173 | 5074 | 1 | 316 |
| uw_ndx | reject | cusum_28 | {"tol": 0.5, "conf": "body"} | sym8u / both | 181 | 4163 | 0 | -66 | -136 | 3957 | 2 | 316 |
| uw_ndx | reject_native | cusum_28 | {"tol": 0.0, "conf": "close"} | sym8u / both | 171 | 3370 | 0 | 192 | -935 | 3106 | 2 | 316 |
| uw_ndx | retest | vol_350 | {"M": 10, "tol": 0.5} | asym20u/10u / both | 186 | 3189 | 0 | 458 | -820 | 3576 | 2 | 316 |
| uw_ndx | retest_native | vol_350 | {"M": 10, "tol": 0.5} | asym20u/10u / both | 197 | 3129 | 0 | 455 | -1052 | 2716 | 2 | 316 |
| uw_qqq | break | rng_14 | {"n": 2, "k": 0.5} | asym20u/10u / both | 275 | 3874 | 0 | 230 | -203 | 2990 | 2 | 316 |
| uw_qqq | break_native | vsess_450 | {"n": 3, "k": 0.5} | asym15u/30u / both | 292 | 3982 | 0 | 217 | -205 | 5719 | 2 | 316 |
| uw_qqq | false_break | trb_240 | {"M": 2, "k": 0.5} | sym15u / both | 236 | 2834 | 0 | -144 | 3884 | 3559 | 1 | 316 |
| uw_qqq | false_break_native | frenko_20 | {"M": 3, "k": 0.5} | sym15u / both | 281 | 2637 | 0 | -833 | 1721 | 2795 | 1 | 316 |
| uw_qqq | reject | cusum_14 | {"tol": 0.5, "conf": "close"} | asym20u/10u / both | 250 | 4778 | 0 | -520 | 344 | 3854 | 2 | 316 |
| uw_qqq | reject_native | vsess_300 | {"tol": 1.0, "conf": "body"} | asym20u/10u / both | 321 | 4559 | 0 | -688 | -2555 | 3602 | 2 | 316 |
| uw_qqq | retest | rng_14 | {"M": 3, "tol": 0.5} | asym20u/10u / both | 257 | 2889 | 0 | -916 | -406 | 2594 | 2 | 316 |
| uw_qqq | retest_native | time_s_20 | {"M": 10, "tol": 0.0} | asym15u/30u / both | 272 | 2741 | 0 | -365 | 1680 | 2749 | 2 | 316 |
| vwap | break | vrb_240 | {"n": 2, "k": 0.25} | sym15u / both | 288 | 5309 | -171 | -93 | 2594 | 5153 | 1 | 316 |
| vwap | break_native | pasl_14 | {"n": 1, "k": 0.0} | sym8u / both | 276 | 4877 | -242 | 564 | 397 | 6808 | 2 | 316 |
| vwap | false_break | pasl_10 | {"M": 1, "k": 0.5} | sym8u / both | 285 | 4055 | -442 | -1768 | 1694 | 4612 | 2 | 316 |
| vwap | false_break_native | rng_14 | {"M": 1, "k": 0.5} | asym20u/10u / both | 279 | 4303 | -276 | -1895 | 2871 | 4541 | 2 | 316 |
| vwap | reject | cusum_14 | {"tol": 1.0, "conf": "body"} | asym15u/30u / both | 253 | 4824 | 391 | 1335 | -496 | 4063 | 2 | 316 |
| vwap | reject_native | cusum_14 | {"tol": 0.5, "conf": "body"} | asym15u/30u / both | 259 | 6125 | -66 | 51 | -560 | 6208 | 2 | 316 |
| vwap | retest | vsess_600 | {"M": 10, "tol": 0.5} | asym20u/10u / both | 324 | 4287 | -362 | -2245 | -41 | 4558 | 2 | 316 |
| vwap | retest_native | dlt_30 | {"M": 10, "tol": 0.0} | asym20u/10u / both | 288 | 3976 | 560 | -1057 | 1590 | 3989 | 2 | 316 |
| vwap_bands | break | urenko_10 | {"n": 1, "k": 0.25} | sym30u / both | 309 | 4419 | -2 | -186 | 1349 | 5407 | 2 | 316 |
| vwap_bands | break_native | urenko_10 | {"n": 1, "k": 0.25} | sym30u / both | 315 | 4835 | -165 | -253 | 521 | 6064 | 2 | 316 |
| vwap_bands | false_break | vsess_120 | {"M": 1, "k": 0.5} | sym30u / both | 286 | 3606 | -772 | 1263 | 588 | 3677 | 2 | 316 |
| vwap_bands | false_break_native | time_m_15 | {"M": 3, "k": 0.5} | sym15u / both | 282 | 3942 | 302 | -309 | -1313 | 5176 | 1 | 316 |
| vwap_bands | reject | mom_10 | {"tol": 0.5, "conf": "body"} | sym15u / both | 315 | 4433 | 431 | -493 | -3278 | 5352 | 1 | 316 |
| vwap_bands | reject_native | rng_80 | {"tol": 1.0, "conf": "body"} | plain60/60 / both | 627 | 4896 | 115 | 120 | 784 | 5405 | 2 | 316 |
| vwap_bands | retest | time_s_15 | {"M": 3, "tol": 0.5} | sym30u / both | 377 | 4108 | -527 | -1307 | -3860 | 4086 | 2 | 316 |
| vwap_bands | retest_native | vol_350 | {"M": 6, "tol": 0.5} | sym8u / both | 359 | 4296 | -30 | 774 | 891 | 2066 | 2 | 316 |
| week_month | break | frenko_28 | {"n": 2, "k": 0.25} | sym15u / both | 41 | 1357 | -472 | -345 | 67 | 873 | 1 | 316 |
| week_month | break_native | frenko_28 | {"n": 2, "k": 0.25} | sym15u / both | 41 | 1508 | -384 | -405 | 191 | 1025 | 1 | 316 |
| week_month | false_break | vsess_80 | {"M": 1, "k": 0.5} | sym15u / both | 52 | 2005 | -124 | 15 | 599 | 2905 | 2 | 316 |
| week_month | false_break_native | vsess_80 | {"M": 1, "k": 0.5} | sym15u / both | 47 | 2096 | -90 | 482 | 571 | 3252 | 2 | 316 |
| week_month | reject | vsess_50 | {"tol": 0.5, "conf": "close"} | sym30u / both | 36 | 1514 | 117 | 1001 | -347 | 1554 | 2 | 316 |
| week_month | reject_native | vsess_50 | {"tol": 0.0, "conf": "close"} | sym30u / both | 32 | 1301 | 103 | 817 | -659 | 1518 | 2 | 316 |
| week_month | retest | cusum_20 | {"M": 3, "tol": 0.0} | asym10u/20u / both | 32 | 1214 | -48 | -24 | 18 | 1531 | 2 | 316 |
| week_month | retest_native | cusum_20 | {"M": 3, "tol": 0.0} | asym10u/20u / both | 32 | 1214 | -48 | -24 | 18 | 1531 | 2 | 316 |
| zones | break | dlt_45 | {"n": 1, "k": 0.0} | asym10u/20u / both | 228 | 3547 | -395 | 968 | 471 | 3537 | 2 | 316 |
| zones | break_native | renko_10 | {"n": 1, "k": 0.5} | sym30u / both | 215 | 3602 | -167 | -1067 | -65 | 1949 | 2 | 316 |
| zones | false_break | renko_14 | {"M": 1, "k": 0.5} | sym8u / both | 294 | 3063 | -198 | 1130 | -84 | 3122 | 2 | 316 |
| zones | false_break_native | rng_20 | {"M": 1, "k": 0.5} | asym20u/10u / both | 177 | 2863 | -154 | 660 | -299 | 2423 | 2 | 316 |
| zones | reject | wrenko_10 | {"tol": 0.5, "conf": "close"} | sym8u / both | 253 | 3422 | -419 | -1262 | 1147 | 2966 | 2 | 316 |
| zones | reject_native | wrenko_10 | {"tol": 0.0, "conf": "body"} | asym20u/10u / both | 169 | 3358 | -83 | -823 | -460 | 2367 | 2 | 316 |
| zones | retest | rng_20 | {"M": 10, "tol": 0.5} | sym30u / both | 152 | 3234 | -701 | -310 | -373 | 2927 | 2 | 316 |
| zones | retest_native | urenko_14 | {"M": 3, "tol": 0.5} | sym30u / both | 138 | 3160 | -470 | -589 | -815 | 2282 | 2 | 316 |

## DATA-QUALITY NOTICE: the load-dependent "SLOW" acceptance check silently dropped 30 modules from the job lists (found 05:00Z, fixed 05:40Z)
Affected modules (pass-1 cells missing for them while rejected): bands_donchian, bands_envelope, bands_keltner, momentum_cci, momentum_mvote, momentum_willr, trend_heikin, trend_hma_turn, trend_supertrend, xmarket_commod, xmarket_es, xmarket_nkd, xmarket_rates, xmarket_rty, xmarket_tick, xmarket_leaders, levels_sd5, levels_sd15, levels_sd60, levels_fib5, levels_fib15, levels_fib60, levels_sdx3, levels_sdx5, levels_sdx15, levels_sdx30, levels_sdx60, levels_sdx_rng28, levels_sdx_vol1100, levels_sdx_renko28. All 146 modules are accepted again; their missing (row, module) pass-1 jobs are re-queued (stage b for level modules on time/volume/range rows, stage d for the rest). Missing pairs now: 0 of 14310 (modules x 477 bar rows); pass-1 result files written in the last hour: 255 (all modules); ETA for these at that rate if they were alone: 0.0 h, real ETA depends on stage order (b before d).
Their pass-1 tables above are therefore PARTIAL for those modules (bands: Keltner/Donchian/envelope; momentum: CCI/mvote/Williams %R; trend: Supertrend/HMA turn/Heikin-Ashi; xmarket: ES/RTY/NKD/rates/commodities/tick/leaders; levels: supply-demand sd5/15/60, sdx3/5/15/30/60 + rng/vol/renko variants, Fibonacci 5/15/60).

