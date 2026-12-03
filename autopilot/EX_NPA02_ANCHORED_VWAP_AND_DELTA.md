# EX-NYPM: anchored VWAP helper (bandlib_wgrida.anchored_vwap) and the NPA02 delta check (order 2235Z)

## Confirm / correct the relay's anchored-VWAP coding
The relay's description is right except for the bar count and one detail:
- ANCHOR: sums restart at the FIRST bar of each trading day whose session code is >= 3 (code = sess_id % 10; 3 = NY AM 09:30-12:00, 4 = NY PM 12:00-16:00, 5 = 16:00-18:00; trading date = sess_id // 10 = ET + 6 h). Bars with code < 3 (Asia 0, London 1, pre-market 2) are inactive (NaN). The anchor bar is the first 10-minute bar of NY AM (09:30 to about 09:40).
- PRICE: per BAR typical price tp = (high + low + close) / 3 of the bar, weight = the bar's volume (contracts); VWAP w = sum(tp x v) / sum(v) over the active bars since the anchor, INCLUDING the current bar.
- SD: volume-weighted POPULATION standard deviation of the bar typical prices around that VWAP: sd = sqrt(max(sum(tp^2 x v) / sum(v) - w^2, 0)) (no n-1 correction; bar-level tp, not tick prices).
- BANDS: up = w + k x sd, lo = w - k x sd with k = 1.0 for NPA02 (clk 3, k 1.0); for the 'native' time rows no floor is applied (the price-bar floor only applies to range / renko style rows).
- 3-BAR RULE: cnt = number of active bars since the anchor, counting the ANCHOR BAR AS 1 (not 0). Bands exist where cnt >= mb with mb = max(clk_to_len(clk = 3 min, median seconds per bar) // 2, 3): for 10-minute bars clk_to_len = clip(round(3 x 60 / 600), 3, 600) = 3, 3 // 2 = 1, so mb = 3. So the first bar with bands is the THIRD bar of the day (09:50-10:00, closing 10:00 ET), i.e. two bars after the anchor bar; the relay's wording 'bar count 0 at the anchor bar, no signal before 3 bars since the anchor' would put the first band at the fourth bar (10:10): use cnt >= 3 with the anchor bar counted as 1.
- Signal (fade): after a bar closes outside a band, the first later close back inside gives short after an upper excursion and long after a lower one (bandlib events kind fade; verbatim in the pack).

## Helper, verbatim (code/th_grid/bandlib_wgrida.py lines 89-104)
```
def anchored_vwap(b, anchor_code):
    """VWAP/volume-weighted sd anchored at the first bar of the day's session code `anchor_code` (2 = 08:30 ET, 3 = 09:30 ET), running to the end of that trading day (codes >= anchor_code).
    anchor_code=None -> anchored at the first bar of every sess_id (== session VWAP). Returns vwap, sd, bars_since_anchor (NaN/0 where inactive)."""
    sid = b['sess_id']; code = sid % 10; day = sid // 10; n = len(sid)
    if anchor_code is None: act = np.ones(n, bool); key = sid
    else: act = code >= anchor_code; key = day
    start = act & ~np.r_[False, act[:-1] & (key[1:] == key[:-1])]
    g = np.cumsum(start); tp = (b['h'] + b['l'] + b['c']) / 3.0; v = np.where(act, np.maximum(np.asarray(b['v'], float), 0.0), 0.0)
    def gcs(x):
        x = np.where(act, x, 0.0); cs = np.cumsum(x); base = np.zeros(g.max() + 2); 
        # cumulative value just before each group start
        st = np.flatnonzero(start); base[g[st]] = cs[st] - x[st]; return cs - base[g]
    sv = gcs(v); s1 = gcs(tp * v); s2 = gcs(tp * tp * v); cnt = gcs(np.ones(n))
    sv = np.where(sv > 0, sv, np.nan); w = s1 / sv; sd = np.sqrt(np.maximum(s2 / sv - w * w, 0))
    w = np.where(act, w, np.nan); sd = np.where(act, sd, np.nan); cnt = np.where(act, cnt, 0)
    return w, sd, cnt
```

## The 9 Nov 14:10 bar delta: -167 here vs -164 in the relay's build
The other three bars agree (628, -472, 138). For the 14:00-14:10 ET bar on 20261109 (NY PM bar 127243): the trade store gives 3,310 prints, 4,473 contracts, 1,751 sell prints and 1,559 buy prints, bar delta = sum(side x size) = -167. Checked: (a) the bar boundary does not matter: the store bar runs from the session's first print (12:00:00.003) + 2 h = 14:00:00.003 to 14:10:00.003; a clean clock bar 14:00:00.000-14:10:00.000 gives the same -167 (no print within +-3 ms of either edge; the nearest prints are 2 s before / after); (b) all prints are one instrument id (261401) and none has side 0, so there is no instrument mix or unclassified print; (c) no simple de-duplication gives +3 (41 exact duplicate prints = -11; 50 duplicates by ts / px / side = -17). A +3 difference therefore is a print-level difference between the two tick feeds (a print or prints totalling 3 contracts of net sell missing / classified differently in the relay's tick file, which starts 9 Nov): compare print by print with autopilot/session_proc/NPA02_20261109_1400_1410_prints.csv (3,310 rows: ET time to the ms, price in points, size, side +1 buy aggressor / -1 sell aggressor). The signal and PASS / BLOCK are the same either way (delta < 0 for the short): the 3-contract difference does not change the trade.
