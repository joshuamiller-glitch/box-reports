# SWEEPS_LIVE_VERSION_EXNYPM_v1: what the two sweep inputs are, and whether a live version can be built from NinjaTrader prints (EX-NYPM, 15 Dec 2026; relay request 2240Z; research only)

## Answer in four lines
1. The trained input is reproduced EXACTLY: a "sweep" is a set of trade records with the SAME exchange timestamp (nanosecond) and the SAME aggressor side that touch at least TWO different prices (one aggressive order that took several price levels). The per-second counter swp_n_buy / swp_n_sell of the training table = the number of such sets whose timestamp falls in the second (label = ceil of the time), by aggressor (buy = buyer aggressor). Tested on all 22 replay cases, 3,600 seconds each (raw Databento trades with price): 21 cases 100.0% of seconds equal, 1 case (c30) 99.97%; the 300-second sums used by the inputs are identical in all 22 cases.
2. The two inputs: tape300_sweep_adv = number of sweep sets in the last 300 labels (up to sig_s - 1) whose aggressor is AGAINST the entry (for a long entry: seller-aggressor sweeps); tape300_sweep_fav = the same for sweeps WITH the entry (long: buyer-aggressor sweeps).
3. A live version is exact only if the live feed delivers the exchange timestamp of each print at nanosecond / microsecond resolution and keeps the prints of one order together (same timestamp): with timestamps truncated to MICROSECONDS 99.4% of seconds are exact and the 300 s sums are off by 0-7 sweeps (of 16-420); truncated to MILLISECONDS only 71% of seconds are exact and the sums are 50-300 sweeps too high (several separate orders merge into one millisecond); to 10 ms: 60%. A "same millisecond and monotone prices" rule does not repair it (70% exact, 50% too many).
4. So: if NinjaTrader gives sub-millisecond print timestamps (test below), build the exact version; if it gives milliseconds, DO NOT build it and feed NaN (feeding 0 shifts the odds: LOW flags 15.6 -> 8.2 per 100; NaN: 13.5; the input is skippable in a retrained pack).

## How to build the exact version (pseudo-code, the same on every print)
```
on print(ts, price, size, aggressor):         # ts at the finest resolution the feed gives
    if aggressor == 0: ignore
    if group_open and ts == group_ts and aggressor == group_aggr:
        group_prices.add(price)
    else:
        close_group()                          # if len(group_prices) >= 2: sweep[aggressor][label(group_ts)] += 1
        group_open = True; group_ts = ts; group_aggr = aggressor; group_prices = {price}
close_group() is also called when a print with a later timestamp arrives (never wait for the next print of the same side).
label(ts) = ceil(ts in seconds);  input = sum over labels sig_s - 300 .. sig_s - 1
```

EX-GATE's twin (live_input_calc.py) uses "consecutive same-aggressor prints within 1 ms touching >= 2 prices": that is the millisecond version and misses the trained value (c01: 84 / 45 sweeps off in the twin run); change it to the identical-timestamp grouping above (its tests then reproduce the table when the replay timestamps are exact).

## Test the relay can run in five minutes: is the NinjaTrader print timestamp finer than a millisecond?
Log 200,000 NQ prints (time as delivered, price, size, aggressor) in a busy RTH minute and count (a) the share of timestamps that are exact multiples of 1 ms, (b) the number of distinct timestamps per second, (c) in the same minute the share of prints that share a timestamp with the previous print at the same side. If (a) is near 100% the feed is millisecond-resolution: NaN. If the timestamps carry microseconds, run the pseudo-code and compare the per-second counts with the Databento counts for the same minute (the Databento counts are the training definition).

## Candidate definitions tested (22 cases x 3,600 s; share of seconds with BOTH counters equal)

| definition | seconds exact | 300 s sums vs the table (adverse / favourable) |
|---|---|---|
| same exchange timestamp (ns) + same aggressor, >= 2 prices (the trained one) | 1.0000 | 0 / 0 in all 22 cases |
| same timestamp truncated to the microsecond | 0.9938 | 0 to 7 off |
| same timestamp truncated to the millisecond | 0.7060 | +2 to +344 too high |
| same timestamp truncated to 10 ms | 0.5952 | +3 to +640 too high |
| same ms, price monotone with the aggressor direction, >= 2 prices | about 0.70 | about +50% |
| >= 3 prices (npx >= 3) or >= 4 prices | 0.86 / 0.83 | far too low (only 25% / 11% of the counts) |

Per case table (exact / microsecond / millisecond share of seconds, adverse and favourable sums; csv /mnt/l2/l2vast/_exnypm_box1/sweeps_candidates_check.csv): c01_NYOFI: 1.0000 / 0.9956 / 0.603, adv 105, fav 123; c03_NYOFI: 1.0000 / 0.9956 / 0.763, adv 230, fav 301; c04_NYOFI: 1.0000 / 0.9964 / 0.752, adv 302, fav 350; c06_NYEMA: 1.0000 / 0.9950 / 0.850, adv 388, fav 422; c07_NYEMA: 1.0000 / 0.9939 / 0.751, adv 275, fav 279; c08_NYEMA: 1.0000 / 0.9975 / 0.882, adv 128, fav 146; c09_NYEMA: 1.0000 / 0.9936 / 0.807, adv 302, fav 290; c10_NYEMA: 1.0000 / 0.9892 / 0.346, adv 220, fav 264; c13_KONK2: 1.0000 / 0.9908 / 0.624, adv 371, fav 392; c17_konma04: 1.0000 / 0.9953 / 0.703, adv 226, fav 268; c18_konma04: 1.0000 / 0.9892 / 0.640, adv 244, fav 243; c20_konma04: 1.0000 / 0.9931 / 0.536, adv 138, fav 121; c22_konmc01: 1.0000 / 0.9947 / 0.700, adv 242, fav 254; c24_konmc01: 1.0000 / 0.9975 / 0.854, adv 167, fav 161; c25_konmc01: 1.0000 / 0.9889 / 0.389, adv 215, fav 253; c28_konma04: 1.0000 / 0.9858 / 0.513, adv 134, fav 136; c30_NYEMA: 0.9997 / 0.9831 / 0.498, adv 361, fav 408; c31_NYEMA: 1.0000 / 0.9992 / 0.963, adv 32, fav 16; c32_konma04: 1.0000 / 0.9992 / 0.962, adv 16, fav 18; c33_konma04: 1.0000 / 0.9961 / 0.718, adv 107, fav 139; c34_konma04: 1.0000 / 0.9942 / 0.736, adv 154, fav 205; c37_konma04: 1.0000 / 0.9994 / 0.944, adv 22, fav 34

## What it costs if the version is wrong (shipped NY AM pack, 2,697 entries, LOW dial 15.6 flags per 100 stored)

NaN: odds change 0.028, 13.5 flags per 100, 82 flips of the LOW flag; zero: 0.063, 8.2, 200 flips; exact: 0. The forward test (EX-GATE) fed zeros after 2026-11-05 because the replica has no sweep counter: that alone cuts the NY AM flag rate by half. A retrained pack without the two inputs loses nothing measurable (GROUP_DROP_TEMPORAL_EXGATE_v1).

Caveat: Databento trades records are "derived from L2" (one record per resting order filled); NinjaTrader prints may already be aggregated per price level or per order depending on the feed, which changes the number of records but not the grouping by timestamp; the test above settles it on real data.
