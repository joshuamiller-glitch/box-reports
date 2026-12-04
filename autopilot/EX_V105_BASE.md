# EX_V105_BASE - the build as live: v105 = v102c with V3B16 key G50 / 75 + cut15 R0.5 (EX-FIT, 2026-12-04; research only)

**FIRST LINE - the v105 row (exact, 38 months, NY AM R437 corrected NY-FIB + chop (a) cap 3 + sizer 0.30; Asia R182 with V3B16 G50 / 75 + cut 15 min R0.5; London SN1_LO; NY PM R263 = NPA10 plain, NP-BOND 15:00 skip ON, NP-DOW 0.75 dial ON, NPA04 OFF): income +4,296k, DD 26.03k, ww -18.03k, wd -23.64k, L13 +447k, L26 +899k (half-years H0..H4 = 902 / 764 / 733 / 738 / 605k, DD first / second half 24.4 / 26.0k).** Versus v102c (+4,308k / 27.82k / -19.20k / -23.64k / L13 +456k / L26 +894k): delta income -12.3k (-0.3%), DD -1.79k, ww +1.17k, wd 0.0, L13 -9k, L26 +5k. Gates of the key change as reported in EX_V106_BEST24.md: alone it fails held-out (4 / 10) and WF (49%) and its DD gain is the one day 2026-03-25; luck 30 of 30; KO of V3B16 own series passes both boundaries.

## Ladder rows (exact, all four sessions scaled with their ladder sets; AS = R490 with the V3B16 key) and planning drawdown
| ladder | income | DD | ww | wd | L13 | L26 |
|---|---|---|---|---|---|---|
| x1 (v105) | +4,296k | 26.03k | -18.03k | -23.64k | +447k | +899k |
| x2 | +8,271k | 50.12k | -39.31k | -44.39k | +853k | +1,706k |
| x3 | +12,588k | 75.57k | -58.34k | -66.26k | +1,282k | +2,602k |
| x5 | +20,830k | 123.75k | -97.64k | -110.65k | +2,103k | +4,289k |
(v102c ladders: DD 58.1 / 85.0 / 143.1k: the key change lowers the ladder DD by 8.0 / 9.4 / 19.4k.)
Bootstrap planning DD (k; week-block resampling of the in-sample weeks, 2,000 draws, Nov 2025 absent), median / p90 / p99:
| ladder | 6 months | 12 months | 24 months |
|---|---|---|---|
| x1 | 26.7 / 38.2 / 49.4 | 31.4 / 41.9 / 52.4 | 35.7 / 45.3 / 56.4 |
| x2 | 52.4 / 74.5 / 98.2 | 61.2 / 82.7 / 105.6 | 70.4 / 89.0 / 111.4 |
| x3 | 78.5 / 112.4 / 143.8 | 92.1 / 125.2 / 157.8 | 105.5 / 134.2 / 168.2 |
| x5 | 130.7 / 186.8 / 241.8 | 153.1 / 207.2 / 264.2 | 175.7 / 222.8 / 280.2 |

## Forward weeks (EX-GATE extended store, $4.84 per lot, trading day = exit date + 6 h; partial composition: NP-BOND / NP-DOW not built forward, V2_pnf_7_1 not modelled)
| set | window 11-05..12-02 | weeks (11-02 / 11-09 / 11-16 / 11-23 / 11-30) | 11-16..12-02 | DD | worst day |
|---|---|---|---|---|---|
| v102c (R450) | +61.4k | +15.3 / +53.6 / -3.1 / +14.2 / -18.6k | -7.5k | 19.5k | -16.9k |
| v105 (AS key G50 / 75 + cut15) | +65.2k | +15.3 / +54.3 / +2.9 / +13.1 / -20.4k | -4.4k | 20.7k | -16.9k |
Forward delta v105 - v102c: +3.1k over 11-16..12-02, DD +1.2k (the key change helps on the 12-01 spike days less than on 11-16..11-20). 300 trades in both rows.

## v105 + LNG03 x2 (London fade add; sets R460C plain, R490 ext15tr50 and cut5r25; London session replaced, others v105; exact)
| form | income | vs v105 | DD | ww | wd | L13 / L26 | held-out | luck | WF | forward 11-16..12-02 (15 trades, vs London base) |
|---|---|---|---|---|---|---|---|---|---|---|
| plain x2 | +4,340k | +44k | 25.00k | -18.71k | -22.84k | +458 / +910k | 9 / 8 | 29 | 64 / 73 / 69 | -1,112 |
| ext15tr50 x2 | +4,349k | +53k | 25.12k | -17.39k | -23.19k | +455 / +906k | 9 / 8 | 28 | 66 / 85 / 77 | +1,188 |
| cut5r25 x2 | +4,332k | +36k | 25.00k | -17.84k | -22.84k | +455 / +909k | 9 / 8 | 29 | 61 / 73 / 77 | -3,312 |
| plain x1 | +4,327k | +31k | 25.00k | -18.11k | -22.84k | +456 / +908k | 9 / 8 | 29 | 67 / 73 / 77 | n/a |
(v105 for reference: 26.03k / -18.03k / -23.64k.) Ladders of the London fade add (exact), DD / ww:
| ladder | plain x2 | ext15tr50 x2 |
|---|---|---|
| x2 | +8,387k, 47.71k / -40.65k | +8,405k, 46.37k / -38.00k |
| x3 | +12,719k, 72.51k / -60.38k | +12,747k, 72.85k / -56.41k |
| x5 | +21,048k, 118.65k / -101.03k | +21,094k, 119.22k / -94.41k |
Reading: the add lowers v105 DD by 0.9-1.0k at x1 and by 3.4 / 4.6k at x2 / x3 / x5 on the ladder (ext15tr50 x2: 46.4k against 50.1k at x2), improves wd by 0.5-0.8k and adds +36-53k income; it passes held-out (9 / 8), luck (28-29) and the equal-DD walk-forward (61-67%) in all three forms; the forward 15 trades of 11-16..12-02 are -1.1k / +1.2k / -3.3k (plain / ext15tr50 / cut5r25): inconclusive, the ext15tr50 form is the only one positive forward and also has the best ww and WF in-sample. (Note: the 'ext15tr50' form is the LEAD's recommended one; the placebo and episode-breadth screens of EX_V105_NYAM / best-of-24 style are labels, not gates, under Josh's ruling.)
