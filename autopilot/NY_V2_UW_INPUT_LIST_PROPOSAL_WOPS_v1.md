# NY_V2_UW_INPUT_LIST_PROPOSAL_WOPS_v1 (W-OPS, 14 Dec 2026, box clock about 19:05Z; relay order 1850Z; research only; written from stored data and repo notes only; no endpoint called, no key or credential file read; no cores taken from V1 jobs: file listings and a few small JSON reads)

SCOPE (Josh, 18:46Z): V2 = the NY AM and NY PM committees (cut, take, protect) retrained with Unusual Whales inputs ADDED to their present 33 / 34 inputs. Nothing else is added (no market internals, no other families); Asia and London are not in V2. V1 comes first and is not displaced. Level 2 comes after V2. EX-NYPM reviews this page.

## 0. WHAT THE STORE HOLDS (checked by listing and reading small files)
Root /mnt/l2/l2vast/uw/<endpoint>/<TICKER>/<date>.json (one file per ticker per trading day; 553 trading days, 2024-10-01 to 2026-11-12). The history pull ENDS on 2026-11-12. The live recorder (outputs/autopilot/forward/uw_live/<date>/) holds days 2026-11-12 to 2026-11-29 (index gamma aggregates for SPX / NDX / QQQ / SPY, a market-tide channel, SPX by-strike, option trades); I found nothing for 2026-11-30 to 2026-12-14. So the UW inputs do not exist for about the last two weeks of the label windows ('last 8 weeks' from 2026-10-19 would have UW inputs only to 2026-11-12, plus the recorder days). THIS IS THE FIRST DECISION FOR V2: either the pull is resumed to today (one request per ticker per day per endpoint: a historical top-up, to be approved by Josh if it costs anything), or the V2 rows end on 2026-11-12 and are labelled so.

Tickers on disk: spot_1m (gamma / charm / vanna exposure per 1 percent move, 1-minute): NDX SPX QQQ SPY IWM DIA + megacaps and others; gex_levels_oi / gex_levels_vol (daily walls and flip): NDX SPX QQQ SPY IWM DIA + others; tide/_ (Market Tide, market-wide): one series; etf_tide: QQQ SPY XLK; gflow0 (delta / vega flow): NDX QQQ SPX SPY; net_prem_ticks: QQQ SPY IWM DIA + 7 megacaps; nprem: NDX SPX QQQ SPY + others; iv_term (one row per expiry per day): NDX SPX QQQ SPY IWM DIA; dp_levels (dark-pool price levels): QQQ SPY + 8 megacaps.

### Coverage by month (files = trading days with data; full month = every trading day)
| months | gex_levels (oi, vol) NDX / SPX / QQQ | spot_1m NDX / SPX / QQQ | tide/_ , etf_tide QQQ | net_prem_ticks QQQ, nprem NDX / QQQ | gflow0 NDX / QQQ | iv_term NDX / QQQ | dp_levels QQQ |
|---|---|---|---|---|---|---|---|
| 2024-10 to 2025-10 (13 months) | full | full | full | full | full | full | NONE |
| 2025-11 | full (20 of 20) | full | full | full | full | full | 11 days (from 2025-11-14) |
| 2025-12 | full (23) | full | etf_tide QQQ 22 of 23 (one day missing) | full | full | full | full |
| 2026-01 to 2026-10 (10 months) | full | full | full | full | full | full | full |
| 2026-11 | 9 days (to 11-12) | 9 | 9 | 9 | 9 | 9 | 9 |
| 2026-11-13 to 2026-12-14 | none in uw/ (recorder 11-12 to 11-29: aggregates and tide only) | none | none | none | none | none | none |
Totals: 553 files for each series above except dp_levels (260 files, 2025-11-14 onward). NY training rows start 2024-07, so every UW input is also missing for 2024-07 to 2024-09 (a quarter of the early rows), and the dark-pool input for everything before 2025-11-14.

## 1. THE CAUSAL RULE FOR EVERY INPUT (one rule, stated once)
- Minute series (spot_1m, Market Tide, etf_tide, net_prem_ticks, nprem, gflow0): a row stamped with minute start s covers [s, s+60 s). It is USABLE at second t only if t >= s + 60 s + L with L = 120 s: the conservative lag of UW_INTRADAY_HISTORY.md (measured live delivery: aggregates 160 ms median, Market Tide 2.7 s median and 3.2 s p99, plus recorder reconnect gaps of a few minutes; the earlier M11 panel used +180 s). So a row is usable from s + 180 s. Between updates the last usable row is HELD (like the cross-market minute bars). A stress run at L = 0 / 180 / 600 s must give the same sign of effect or the input is rejected.
- Daily series (gex_levels_oi / vol, iv_term, dp_levels): the file for day D is an END-OF-DAY snapshot (gex_levels time 20:14Z in summer / 21:14Z in winter = 16:14 ET; iv_term has no time, one row per expiry per day; dp_levels is the day's complete list). For a trade on day D use the file of the PREVIOUS trading day D-1 (usable from 16:14 ET + 120 s on D-1, so also in the pre-open of D). The file of day D itself is never used on day D. (A past-date by-strike file such as spot_strike / spot_exp_strike / oi_strike is ONE end-of-day snapshot too: static, prior-day only; not proposed.)
- Normalisation constants (the scale of each exposure series) are computed from days BEFORE the trade day only (trailing 60 trading days, median absolute value), so no future information enters the scale.
- Missing: the value is held at the last usable row; before the first usable row of the day (for example the first 3 minutes after 09:30 for Tide) the input is 0 with its '_ok' flag = 0 (one flag per family). Days without data (see section 0) set the flag to 0 for the whole day. Trees receive NaN there; the logistic anchor and the distance / look-alike members receive 0 (the same convention as the other inputs).

## 2. THE CANDIDATE INPUTS (names, exact arithmetic, update, hours, the live fetch)
R = the book's stop in points (the same R as the existing inputs); P(t) = NQ price at second t; side = +1 / -1. Distances are in stops and signed with the position: positive = the level is in the profit direction.

### A. DEALER GAMMA LEVELS, DAILY (gex_levels_oi and gex_levels_vol, tickers NDX first; QQQ and SPX as a second choice)
Fields per day: call_wall, put_wall, gamma_flip, gamma_magnet, nearby_flips (5 values), source (oi or vol), time.
Mapping to NQ points (the file is in NDX / SPX / QQQ points): with C = the NDX close of day D-1 (the last spot_1m NDX price of D-1, 16:00 ET) and Q = the NQ close of D-1 at 16:00 ET, level_NQ = Q x level / C (a percentage mapping: the distance in percent from the close is preserved; the basis between NQ and NDX is carried by Q / C). Inputs:
- uw_flip_dR_oi = side x (level_NQ(gamma_flip_oi) - P(t)) / R, clipped to +-10; uw_flip_dR_vol the same on the vol file.
- uw_callwall_dR_oi, uw_putwall_dR_oi, uw_magnet_dR_oi: the same distance to call_wall, put_wall, gamma_magnet (oi); the vol versions are optional (second pass).
- uw_walls_gap_R = (level_NQ(call_wall) - level_NQ(put_wall)) / R (positive, clipped 0..30): how wide the dealer corridor is.
- uw_above_flip = +1 if P(t) > level_NQ(gamma_flip_oi) else -1.
'Change over 1 / 5 / 15 / 60 minutes' does not exist for these (one snapshot a day): they are static within the day; their intraday change comes only through P(t).
Update: once a day. Before 09:30 ET: available (prior-day). After 16:00 ET: not needed for NY entries. Live fetch: 3 requests per day (NDX, QQQ, SPX gex-levels) before the open: far under one a minute. Coverage: full 2024-10-01 to 2026-11-12.

### B. DEALER GAMMA, CHARM AND VANNA EXPOSURE, INTRADAY (spot_1m, 1-minute, ticker NDX first; QQQ and SPX second)
Fields per minute: gamma_per_one_percent_move_{oi,vol,dir}, charm_per_one_percent_move_{oi,vol,dir}, vanna_per_one_percent_move_{oi,vol,dir}, price (the ATM strike), time (vendor stamp to the millisecond), start_time. These are AGGREGATE exposures per 1 percent move (not per strike).
- uw_gex_oi = clip(gamma_oi / S_g, -5, 5) and uw_gex_vol = clip(gamma_vol / S_g, -5, 5), with S_g = trailing 60-day median |gamma_oi| of the prior days (section 1).
- uw_gex_oi_chg1 / 5 / 15 / 60 = uw_gex_oi(t) - uw_gex_oi(t - 60 / 300 / 900 / 3600 s) using usable rows only (the row usable at t minus the row usable at t - lag; before 06:30 ET + lag: 0 and flag); the same for the vol version (8 inputs).
- uw_charm_oi = clip(charm_oi / S_c, -5, 5) and uw_vanna_oi = clip(vanna_oi / S_v, -5, 5); changes over 15 and 60 minutes for each (4 inputs).
Update: 1 per minute in the history (about 380 to 570 rows per day); the live stream sends about one aggregate per 2 s (delivery 160 ms median). Hours: the series starts in the pre-market (first row about 06:30 to 06:35 ET) and ends at 16:00 ET (last row about 16:00:58 ET): so a pre-09:30 value exists (06:30 on), and nothing after 16:00 ET. Coverage: full. Live fetch: ONE request a minute per ticker (the latest aggregate row); NDX alone is one a minute.

### C. MARKET TIDE (tide/_ market-wide; etf_tide for QQQ, SPY, XLK)
Fields per minute: net_call_premium, net_put_premium, net_volume (etf_tide adds underlying_price). tide/_ rows: 09:30 to 16:14 ET (about 405 per day); etf_tide rows: 09:30 to 15:59 ET (390 per day).
- cum_net(t) = net_call_premium - net_put_premium accumulated since 09:30 (the file's values are per-minute premiums; check that the field is per minute and not already cumulative: the first row of the day should be the smallest in absolute value if cumulative; W-OPS has NOT yet verified this and the first job of V2 is a one-hour check of the field meaning on three days).
- uw_tide_net = clip(cum_net / S_t, -5, 5) with S_t = trailing 60-day median |end-of-day cum_net| of the prior days; uw_tide_cp = (cum net_call_premium - |cum net_put_premium|) / (|cum net_call_premium| + |cum net_put_premium|), in [-1, 1] (calls against puts: +1 = all call premium, -1 = all put premium); changes of uw_tide_net over 1 / 5 / 15 / 60 minutes (4 inputs); etf_tide QQQ versions (uw_qtide_net, uw_qtide_cp, chg5, chg15) as a second pass.
Update: 1 per minute. Hours: nothing before 09:30 ET (the inputs are 0 with flag = 0 until the first row is usable, 09:33 ET at L = 180 s); ends 16:14 ET (tide) or 15:59 (etf_tide). Coverage: full (etf_tide QQQ misses one day in 2025-12). Live fetch: one request a minute for the market-wide series (and the live 'market_tide' channel has a 2.7 s median delay).

### D. NET PREMIUM AND DELTA FLOW (net_prem_ticks QQQ; nprem NDX / QQQ; gflow0 NDX / QQQ)
net_prem_ticks / nprem fields per minute: call / put volume split by ask / bid side, net_call_premium, net_put_premium, net_delta, tape_time (09:30 to 16:14 ET). gflow0: total_delta_flow, dir_delta_flow, total_vega_flow, otm_*, per minute for the 0DTE expiry (the file's expiry field).
- uw_np_net = clip((cum net_call_premium - cum net_put_premium since 09:30) / S_n, -5, 5); uw_np_delta = clip(cum net_delta / S_d, -5, 5); changes over 5 and 15 minutes (QQQ; NDX if the same fields exist for NDX); uw_gf_delta = clip(cum total_delta_flow / S_f, -5, 5) and its 5 / 15-minute changes (gflow0 NDX).
Update 1 per minute; hours 09:30 to 16:14 ET; nothing pre-open. Live fetch: one request a minute per series. These three overlap with Market Tide (all net-premium flow): the first pass keeps only ONE of tide / net_prem / gflow0 per family to avoid duplicates, chosen by the with / without test of section 4.

### E. IMPLIED VOLATILITY LEVEL AND CHANGE (iv_term; NDX, QQQ, SPX; DAILY ONLY)
One row per expiry per day: volatility, implied_move_perc, dte. NO intraday IV in the store.
- uw_iv_front = volatility of the nearest expiry with dte >= 1 (prior day D-1); uw_iv_slope = volatility(expiry nearest 30 dte) - uw_iv_front; uw_iv_chg_1d = uw_iv_front(D-1) - uw_iv_front(D-2); uw_implied_move_R = P x implied_move_perc(front) / R (the front expiry's one-day implied move in stops, NQ price times the percentage).
Update daily; pre-09:30 available (prior-day); live fetch 1 request a day per ticker. 'IV change over 1 / 5 / 15 / 60 minutes' is NOT available historically (daily only); it would need a new intraday source and is NOT proposed for V2.

### F. DARK-POOL PRICE LEVELS NEAR THE ENTRY (dp_levels QQQ, SPY; DAILY, HISTORY ONLY FROM 2025-11-14)
Per day: a list of price levels with dark_pool_volume and regular_volume (for example 17 levels). Prior-day file only (the list is the day's complete tally).
- uw_dp_near_R = side x (nearest_level_NQ - P(t)) / R over the top 5 levels by dark_pool_volume of D-1, mapped to NQ by the same percentage mapping through the QQQ close; uw_dp_near_share = that level's share of the day's dark-pool volume.
Coverage: only 260 days (2025-11-14 onward): about 12 of the 28 months of NY history: a member trained with it sees 0 / flag = 0 for the earlier rows: PROPOSED AS A SECOND-PASS INPUT, not in the first V2 run. Live fetch: 1 request a day.

## 3. WHICH CAN THE LIVE SIDE FETCH AT ONE REQUEST A MINUTE OR LESS
| input family | endpoint series | live rate | note |
|---|---|---|---|
| A dealer gamma levels (flip, walls, magnet) | gex levels (oi, vol), NDX / QQQ / SPX | 1 to 3 a day | before the open, held all day |
| B gamma / charm / vanna exposure, 1-minute | spot exposures NDX (QQQ, SPX second) | 1 a minute per ticker | NDX alone first |
| C Market Tide (and etf tide QQQ) | market tide | 1 a minute | live channel delay 2.7 s |
| D net premium, net delta, delta flow | net premium ticks QQQ, greek flow NDX | 1 a minute per series | take one per family |
| E IV level and slope | iv term NDX / QQQ / SPX | 1 a day | prior-day values |
| F dark-pool levels | dark pool levels QQQ | 1 a day | only 260 days of history |
All of them are within one request a minute per series. The total per minute for the first pass (B on NDX, C, one of D) is three requests a minute; the live side must confirm the vendor's per-minute allowance (not read here). If only one request a minute in total is allowed: B on NDX first (it carries gamma, charm, vanna and the price), C second.

## 4. FIRST-PASS INPUT LIST FOR V2 (about 24 inputs) AND THE PLAN TO SHOW WHAT THEY ADD
FIRST PASS: A: uw_flip_dR_oi, uw_flip_dR_vol, uw_callwall_dR_oi, uw_putwall_dR_oi, uw_magnet_dR_oi, uw_walls_gap_R, uw_above_flip (7); B: uw_gex_oi, uw_gex_vol, their 1 / 5 / 15 / 60-minute changes (8), uw_charm_oi, uw_vanna_oi and their 15-minute changes (4) = 14; C: uw_tide_net, uw_tide_cp and the changes over 1 / 5 / 15 / 60 minutes (4) = 6; E: uw_iv_front, uw_iv_slope, uw_iv_chg_1d, uw_implied_move_R (4); family flags uw_A_ok, uw_B_ok, uw_C_ok, uw_E_ok (4). About 35 inputs in all (the 33 / 34 existing plus these). SECOND PASS (only if the first pass adds something): D (net premium / delta flow), F (dark pool), QQQ and SPX versions of A to C, the vol versions of the walls.
PLAN (labels, not gates; one run, pre-specified here):
1. SAME members, SAME folds (the five month-blocked folds of the V1 packs), SAME rows: members refit with and without the UW inputs on the rows that have UW coverage (2024-10-01 to 2026-11-12; the rows outside it are dropped from BOTH runs, so the comparison is on identical rows). Same lines rule (dial rates), same K, same vote.
2. Rows in the standing form for each of NY PM / NY AM and cut / take / protect: 2026, last 8 weeks (to 2026-11-12 with the coverage limit, said on the page), worst day, then all months; exact K15 by EX-GATE; the without-UW row beside the with-UW row; out of fold; luck bands; the AUC against the label for both.
3. WHICH INPUTS THE MEMBERS USED: tree gain share and split counts per UW input (trees), standardised coefficients (logistic anchor); the share of total gain that is UW. For the distance and look-alike members: the change of their AUC when the UW columns are zeroed at scoring time.
4. CONTROLS: (a) a shuffled-day control: replace each day's UW inputs by another day's (the same members refit): the effect must vanish; (b) the lag stress L = 0 / 180 / 600 s; (c) a with-only-A, with-only-B, with-only-C split to show which family carries any effect. Any control that chooses trades with later information goes in a block labelled 'hindsight ceiling, not causal'.
5. Nothing ships on a label: the V2 packs follow the same package form, verifier, parity file and row-set rules as V1, with a UW parity file (the minute rows and prior-day files in, the inputs out at 17 digits, six whole trades) and a UW recipes page, BEFORE each pack (as for the NY inputs).

## 5. OPEN POINTS FOR EX-NYPM AND THE LEAD
1. The history pull stops on 2026-11-12: top up to today (a purchase or approval question for Josh if it costs anything) or end the V2 rows on 2026-11-12.
2. Check the meaning of the Market Tide premium fields (per minute or cumulative) on three days before the arithmetic of section 2C is final.
3. The mapping of NDX / QQQ / SPX levels to NQ: percentage mapping through the prior-day closes is proposed; EX-NYPM to confirm that NQ and NDX closes of D-1 are available to the live side.
4. Dark pool covers only 260 days: second pass.
5. IV is daily only: no intraday IV change is available from the store.
