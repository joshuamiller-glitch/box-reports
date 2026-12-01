# KO_SCALE_AND_PRINT_COUNT: stats_day rng rule, s_rng vs the live 5.0927, line-store check, print-count conventions (EX-PACKS, answers to DIRECTIVE_20261201_0358Z items 1-3; research only, no addresses)

## A. The stored range scale (items 2 and 3 of the order)
Rule as coded (code/th_bars/stats.py, rebuilt and verified 2026-12-01 against the stored table for every date 20260915..20261113 and for the 60 reference dates 20230403..20230623: identical to the cent):
- Trade store: one parquet per UTC calendar day (file YYYYMMDD holds every print with 00:00:00.000 <= UTC time < 24:00:00; the 11-13 file stops 21:59:59 UTC, the data cap; there are no files for 11-02..11-04 and no Saturday file). A trading date td = ET date + 6 h (18:00 ET the evening before to 17:00 ET), so each td is split across TWO files: the part before 00:00 UTC (18:00/19:00 ET to 19:00/20:00 ET, EST/EDT) and the rest.
- Per (td, contract id): piece range = (max px - min px) over the prints of that td in ONE file, in TICKS; stored rng(td) = max over all (file, contract) pieces / 4.0 = POINTS. On these dates only one contract (the Dec-26 NQ, front) traded; when two contracts trade the larger piece wins, whichever contract it is (no front-month test).
- So stored rng is the range of the LARGER UTC-file piece, which is the post-00:00 UTC piece in practice, i.e. it ignores the first 1-2 hours of the Asia session. It is therefore <= the full trading-date range (equal on 6 of the 10 dates below, 0.76 at worst).
- s_rng(td) = median of stored rng over the 20 stats_day rows BEFORE td (rows with value > 0; needs >= 5 such rows else the constant) / R0, R0 = median of the first 60 stats_day rows (td 20230403..20230623) = 191.5 pts (the same 191.5 under the full-range rule). Brick/leg ticks = max(2, round(10 * s_rng)).
- Reproducing from NinjaTrader: take the NQ front contract's daily high-low in points for each trading date (NT daily bar on the US index futures template 18:00-17:00 ET = the FULL column below, not the stored column), take the median of the previous 20 loaded days, divide by 191.5. The stored scale used the smaller stored column, so an NT-based s_rng is up to ~8% larger on these dates (table below); to reproduce OUR numbers exactly use the piece rule.

stored vs full range, td 20261028..20261113 (points):
```
td | stored stats_day.rng (pts) | rng of the LARGER UTC-file piece (same number, recomputed) | full trading-date range, same contract (pts) | stored / full
20261028 | 503.75 | 503.75 | 503.75 | 1.000
20261029 | 657.50 | 657.50 | 683.25 | 0.962
20261030 | 898.25 | 898.25 | 947.25 | 0.948
20261105 | 788.00 | 788.00 | 788.00 | 1.000
20261106 | 803.75 | 803.75 | 1058.50 | 0.759
20261109 | 1378.00 | 1378.00 | 1378.00 | 1.000
20261110 | 593.00 | 593.00 | 593.00 | 1.000
20261111 | 779.00 | 779.00 | 849.25 | 0.917
20261112 | 638.50 | 638.50 | 638.50 | 1.000
20261113 | 897.75 | 897.75 | 912.50 | 0.984
```
s_rng for the dates the packs use (median of the 20 prior rows / 191.5): stored rule 11-11 3.0477, 11-12 3.0973, 11-13 3.2161 (brick 30, 31, 32 ticks as in the stored bars); full-range rule 3.0973, 3.3329, 3.4510 (brick 31, 33, 35). Dates 11-05..11-10: stored rule 2.651, 2.766, 2.930, 3.048; full rule 2.766, 2.930, 3.048, 3.309.

Versus the live 5.0927 on 30 Nov: 5.0927 x 191.5 = 975 pts as the median daily range of the 20 loaded days. On identical dates (the 20 stats_day rows to 11-13) the median is 616 (stored rule) or 661 (full rule), s_rng 3.22 / 3.45; the largest daily range in the last 20 is 1378 and only 2 of the 20 exceed 975 under the full rule. The difference therefore cannot come from the piece rule (at most 8%); a live median of 975 needs at least 10 of its 20 days above 975, so most of the days after the data cap (11-16..11-30, which this store does not have: no NQ trade file after 20261113) must have ranges above 975, OR the NinjaTrader daily high-low is on a different basis (units, session template, a different contract). To settle it on identical dates the relay should print the NT daily high-low for 11-05, 11-06, 11-09..11-13 and compare with the 'full' column (788.00, 1058.50, 1378.00, 593.00, 849.25, 638.50, 912.50): equal = same basis (the 5.09 is then the later dates, as the volatility rose); about 1.6x larger = a basis mismatch to fix before porting. Not confirmable from here. No s_rng can be given for dates after the cap: the daily top-up of the trade store has not resumed (last file 20261113).

## B. Is the 1-minute line store VWAP +-1/+-2 sd (18:00 ET anchor) what the live Asia PNF book reads? (item 3)
Same store, same anchor, same read time, but not the same lines. Book L9c2622b0 (AS-PNF = AS-VWAPBRK, pnf_7) is trig_levels_vwap break n 3, k 0.5, plain u = 5 pt with LINES = VWAP0__V, RVWAP0__V, LVWAP0__V, YVWAP__V, AVPDH__V, AVPDL__V, WVWAP__V, MVWAP__V (code/th_grid/triggers_d/lv_vwap.py): it reads the VWAP MEAN (VWAP0, anchored 18:00 ET of the trading date) and not the +-sd lines. KO_PACK_1's trigger (levels_vwap_bands) reads VWAP1__U/D and VWAP2__U/D from the same fd_levels.py build: same call vwap_anchored(st_day) (typical price (h+l+c)/3 x 1-minute volume, cumulative from 18:00 ET, value at minute i uses minutes < i, valid from 18:30 ET with cumulative volume > 2000; sd = sqrt(max(sum(tp^2 v)/sum v - vwap^2, 0)), band = vwap +- k sd), and the same read rule (fd_common.decision_s: T0 = previous bar's known time in whole seconds; line index = last minute start <= T0, stale limit 120 s). So the live store for the PNF book already holds VWAP0 and the same vw / sg arrays; the relay adds sd = sqrt(max(E[tp^2] - vw^2, 0)) of the same cumulative sums, nothing else. One detail: the lines are computed on back-adjusted minute prices and converted to raw at minute i (raw = adj - off[i]); inside one trading date without a roll that equals the raw computation.
