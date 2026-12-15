# London early cut: stop-300 head with a COST-CAPPED line (EX-LON v1)

Research only, no profit tables. Follow-up to EARLY_CUT_STOP300_LONDON_EXLON_v1.md, requested by EX-GATE for the lead.

**Set-up.** Same as the first page: London cut3 v1b, train before the cut, test from the cut, cuts 2026-02-19 and 2026-06-15, 5 seeds each, K = 5, once per trade, right = cut_right. **Line choice:** for each seed the head is scanned over first-fire rates 1, 2, ... 10, 12, 14 and 15.6 per 100 trades and the LOOSEST line is taken whose target-trade touches (fires on trades that later reach the target) stay at or under 4, i.e. twice the live London set's 2.0 (of 140 target trades on the 02-19 cut, of 73 on the 06-15 cut). The cap is counted on asked fires (before the helper join). The firing floor is 5 per 100 trades. Random-second is run at the same rate as the head and is the shrink base (shrunk right = (right x n + base x 25) / (n + 25)). Values are means over 5 seeds with the min-max in brackets where it varies. The line is chosen on the test trades themselves (as asked): it is a cost-capped read, not an out-of-sample line.

## Cut 2026-02-19 (test trades 1253; target trades 140; full-stop trades 487)

| row | fires per 100 | asked fires | right | shrunk right (k = 25) | median fire s | target touched / target trades | share of full-stop trades fired before the stop: min 1 / 2 / 5 / 10 |
|---|---|---|---|---|---|---|---|
| live set (own LOW rate 0.156) | 15.1 | 195 | 0.550 | 0.543 (0.535-0.548) | 2104 | 2.0 / 140 | 0.0 / 0.0 / 0.0 / 0.2 % |
| stop-300 head, cost-capped line | 6.7 (4.8-7.7) | 88 (62-100) | 0.657 (0.635-0.677) | 0.618 (0.601-0.647) | 644 (516-818) | 4.0 / 140 | 1.6 / 1.9 / 3.5 / 5.3 % |
| random-second, same rate as the head | 6.8 (4.8-7.8) | 88 (63-101) | 0.487 (0.423-0.533) | 0.487 (0.423-0.533) | 1062 (894-1182) | 4.6 (1.0-9.0) / 140 | 0.3 / 0.4 / 1.2 / 2.3 % |

Cap and floor: floor missed on some seeds (head fires per 100 6.7, range 4.8-7.7 against the floor 5).

## Cut 2026-06-15 (test trades 684; target trades 73; full-stop trades 273)

| row | fires per 100 | asked fires | right | shrunk right (k = 25) | median fire s | target touched / target trades | share of full-stop trades fired before the stop: min 1 / 2 / 5 / 10 |
|---|---|---|---|---|---|---|---|
| live set (own LOW rate 0.156) | 15.1 | 107 | 0.553 | 0.537 (0.525-0.549) | 1994 | 2.0 / 73 | 0.0 / 0.0 / 0.0 / 0.0 % |
| stop-300 head, cost-capped line | 13.2 (11.3-14.9) | 95 (82-107) | 0.601 (0.578-0.623) | 0.572 (0.545-0.601) | 639 (558-696) | 3.8 (3.0-4.0) / 73 | 2.5 / 3.9 / 6.3 / 10.3 % |
| random-second, same rate as the head | 13.4 (11.8-14.6) | 95 (82-107) | 0.468 (0.410-0.531) | 0.468 (0.410-0.531) | 943 (694-1105) | 4.0 (2.0-5.0) / 73 | 0.5 / 1.2 / 2.9 / 4.8 % |

Cap and floor: both hold on all 5 seeds (head fires per 100 13.2, range 11.3-14.9 against the floor 5).

## What this shows

- Cap and floor: on the 06-15 cut both hold on all 5 seeds (13.2 fires per 100, 11.3-14.9). On the 02-19 cut the cap leaves 6.7 fires per 100 on average, but one seed is at 4.8, below the floor of 5 (the scan grid is coarse, so this is the cap binding, not a bug): the cap and the floor hold together on the average but not on every seed there.
- Right share under the cap: head 0.657 against random-second 0.487 (+0.17) on 02-19 and 0.601 against 0.468 (+0.13) on 06-15; shrunk 0.618 and 0.572. The live set reads 0.550 / 0.553 at its own, much higher rate (15.1 per 100) and a median fire of about 2,000 s, so it is a different operating point, not a like-for-like row. The head fires before the stop on 5.3 / 10.3 % of full-stop trades by minute 10 against 0.0-0.2 % for the live set, with median fire at 640 s.
- Target touches are at the cap by construction (4.0 and 3.8 of 140 and 73, against 2.0 for the live set); random-second at the same rate touches 4.6 and 4.0.
- Not measurable here: the cap line is picked on the test trades (selection on test), touches are small counts (4 of 140 and 4 of 73, so a swing of one or two trades moves the rate), and the 06-15 cut has 684 test trades. No profit table, no fill timing.

Files: /mnt/l2/l2vast/_work_exlon/EARLY_CUT_STOP300_LONDON_CAPPED_EXLON_v1.csv (per seed), EARLYCUTC_LO_cut3_c<cut>_seed<n>.json (includes the rate scan); script early_cut_cap.py.
