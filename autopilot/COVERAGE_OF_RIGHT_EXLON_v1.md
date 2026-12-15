# Coverage of the right share: asked fires against fires with a defined right (EX-LON v1)

Origin: EX-NYPM's replication of my Asia pseudo-forward found that my right shares are computed only on fires whose trade has a result in EX-GATE's helper / V2B tables; the other fires were dropped without being reported (Asia head: 50 of 73 asked, live set 54 of 73, random second 53 of 73). Here is the audit of my other pages. "Asked" = the first fires the rate-matched line asks for (target first-fire rate x test trades, or the exact count where my script saved it); "defined" = fires with a defined right (cut_right / take_right / protect_right); dropped share = 1 - defined / asked. Where a share is above 10 % the row carries the coverage figure. From now on every row I post carries "fires asked / fires with a defined right".

## 1. Committee families page (COMMITTEE_FAMILIES_COVERAGE_ASIA_LONDON_EXLON_v4.md), split s1 cells

Asked = target first-fire rate x 1,817 (Asia) or 608 (London) test trades; the fires in the table are the ones that were evaluated.

| question | session | cells | median coverage (defined / asked) | min | max | cells under 0.90 |
|---|---|---|---|---|---|---|
| cut3 | AS | 39 | 0.77 | 0.52 | 1.02 | 37 |
| cut3 | LO | 39 | 0.95 | 0.80 | 1.15 | 1 |
| giveback | AS | 39 | 0.98 | 0.88 | 1.19 | 3 |
| giveback | LO | 39 | 0.98 | 0.83 | 1.01 | 4 |
| giveback_hi | AS | 27 | 0.98 | 0.96 | 1.01 | 0 |
| giveback_hi | LO | 27 | 0.99 | 0.94 | 1.02 | 0 |

Reading: where median coverage is below 0.90 the right shares of that question / session are measured on a subset of the asked fires; the per-cell list is in /mnt/l2/l2vast/_work_exlon/COVERAGE_CQ_FAMILIES.csv (family, cell, asked, fires, coverage). The winner flags of v4 for early cut are on cells with the coverage shown in the stop-300 row below.

## 2. Early-cut pages (rows per page, Asia and London)

| page | session | row | asked (target x trades; exact where saved) | defined right | coverage |
|---|---|---|---|---|---|
| EARLY_CUT_ASIA_LONDON v1 (s1) | ASIA | A_fixed | 287.1 | 241.0 | 0.84 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | ASIA | B_halflife90d | 287.1 | 235.0 | 0.82 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | ASIA | C_last6m_only | 287.1 | 229.0 | 0.80 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | ASIA | H_stop300_fixed | 287.1 | 218.0 | 0.76 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | ASIA | H_stop300_halflife90d | 287.1 | 221.0 | 0.77 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | ASIA | live_oof | 287.1 | 235.0 | 0.82 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | ASIA | state_only | 287.1 | 292.0 | 1.02 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | LONDON | A_fixed | 96.1 | 91.0 | 0.95 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | LONDON | B_halflife90d | 96.1 | 90.0 | 0.94 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | LONDON | C_last6m_only | 96.1 | 90.0 | 0.94 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | LONDON | H_stop300_fixed | 96.1 | 91.0 | 0.95 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | LONDON | H_stop300_halflife90d | 96.1 | 92.0 | 0.96 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | LONDON | live_oof | 96.1 | 94.0 | 0.98 |
| EARLY_CUT_ASIA_LONDON v1 (s1) | LONDON | state_only | 96.1 | 63.0 | 0.66 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | ASIA | A_fixed | 73.5 | 55.0 | 0.75 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | ASIA | B_halflife90d | 73.5 | 51.0 | 0.69 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | ASIA | C_last6m_only | 73.5 | 54.0 | 0.73 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | ASIA | H_stop300_fixed | 73.5 | 50.0 | 0.68 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | ASIA | H_stop300_halflife90d | 73.5 | 49.0 | 0.67 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | ASIA | live_oof | 73.5 | 54.0 | 0.73 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | ASIA | state_only | 73.5 | 3.0 | 0.04 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | LONDON | A_fixed | 9.5 | 8.0 | 0.84 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | LONDON | B_halflife90d | 9.5 | 8.0 | 0.84 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | LONDON | C_last6m_only | 9.5 | 9.0 | 0.95 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | LONDON | H_stop300_fixed | 9.5 | 8.0 | 0.84 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | LONDON | H_stop300_halflife90d | 9.5 | 8.0 | 0.84 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | LONDON | live_oof | 9.5 | 9.0 | 0.95 |
| EARLY_CUT_ASIA_LONDON v1 (s2) | LONDON | state_only | 9.5 | 8.0 | 0.84 |
| PSEUDO_FORWARD (half-life 60) | ASIA | A_fixed | 73.5 | 53.0 | 0.72 |
| PSEUDO_FORWARD (half-life 60) | ASIA | B_halflife90d | 73.5 | 53.0 | 0.72 |
| PSEUDO_FORWARD (half-life 60) | ASIA | C_last6m_only | 73.5 | 56.0 | 0.76 |
| PSEUDO_FORWARD (half-life 60) | ASIA | H_stop300_fixed | 73.5 | 50.0 | 0.68 |
| PSEUDO_FORWARD (half-life 60) | ASIA | H_stop300_halflife90d | 73.5 | 50.0 | 0.68 |
| PSEUDO_FORWARD (half-life 60) | ASIA | live_oof | 73.5 | 54.0 | 0.73 |
| PSEUDO_FORWARD (half-life 60) | ASIA | state_only | 73.5 | 100.0 | 1.36 |
| PSEUDO_FORWARD (half-life 60) | LONDON | A_fixed | 9.4 | 8.0 | 0.85 |
| PSEUDO_FORWARD (half-life 60) | LONDON | B_halflife90d | 9.4 | 8.0 | 0.85 |
| PSEUDO_FORWARD (half-life 60) | LONDON | C_last6m_only | 9.4 | 9.0 | 0.96 |
| PSEUDO_FORWARD (half-life 60) | LONDON | H_stop300_fixed | 9.4 | 9.0 | 0.96 |
| PSEUDO_FORWARD (half-life 60) | LONDON | H_stop300_halflife90d | 9.4 | 8.0 | 0.85 |
| PSEUDO_FORWARD (half-life 60) | LONDON | live_oof | 9.4 | 9.0 | 0.96 |
| PSEUDO_FORWARD (half-life 60) | LONDON | state_only | 9.4 | 11.0 | 1.18 |
| PSEUDO_FORWARD random-second runs (seed 0) | ASIA | H_stop300_fixed | 73.0 | 50.0 | 0.68 |
| PSEUDO_FORWARD random-second runs (seed 0) | ASIA | live_oof | 73.0 | 54.0 | 0.74 |
| PSEUDO_FORWARD random-second runs (seed 0) | ASIA | rand | 73.0 | 53.0 | 0.73 |
| PSEUDO_FORWARD random-second runs (seed 0) | ASIA | state_only | 173.0 | 100.0 | 0.58 |
| PSEUDO_FORWARD random-second runs (seed 0) | LONDON | H_stop300_fixed | 10.0 | 9.0 | 0.90 |
| PSEUDO_FORWARD random-second runs (seed 0) | LONDON | live_oof | 10.0 | 9.0 | 0.90 |
| PSEUDO_FORWARD random-second runs (seed 0) | LONDON | rand | 10.0 | 9.0 | 0.90 |
| PSEUDO_FORWARD random-second runs (seed 0) | LONDON | state_only | 11.0 | 11.0 | 1.00 |
| STOP300_LONDON cut 0219 (seed 0) | LONDON | H_stop300_fixed | 195.0 | 187.0 | 0.96 |
| STOP300_LONDON cut 0219 (seed 0) | LONDON | live_oof | 195.0 | 189.0 | 0.97 |
| STOP300_LONDON cut 0219 (seed 0) | LONDON | rand | 197.0 | 190.0 | 0.96 |
| STOP300_LONDON cut 0219 (seed 0) | LONDON | state_only | 111.0 | 110.0 | 0.99 |
| STOP300_LONDON cut 0615 (seed 0) | LONDON | H_stop300_fixed | 106.0 | 101.0 | 0.95 |
| STOP300_LONDON cut 0615 (seed 0) | LONDON | live_oof | 107.0 | 103.0 | 0.96 |
| STOP300_LONDON cut 0615 (seed 0) | LONDON | rand | 107.0 | 103.0 | 0.96 |
| STOP300_LONDON cut 0615 (seed 0) | LONDON | state_only | 66.0 | 66.0 | 1.00 |
| STOP300_LONDON_CAPPED cut 0219 (seed 0) | LONDON | H_stop300_fixed | 100.0 | 96.0 | 0.96 |
| STOP300_LONDON_CAPPED cut 0219 (seed 0) | LONDON | live_oof | 195.0 | 189.0 | 0.97 |
| STOP300_LONDON_CAPPED cut 0219 (seed 0) | LONDON | rand | 101.0 | 98.0 | 0.97 |
| STOP300_LONDON_CAPPED cut 0615 (seed 0) | LONDON | H_stop300_fixed | 96.0 | 91.0 | 0.95 |
| STOP300_LONDON_CAPPED cut 0615 (seed 0) | LONDON | live_oof | 107.0 | 103.0 | 0.96 |
| STOP300_LONDON_CAPPED cut 0615 (seed 0) | LONDON | rand | 95.0 | 91.0 | 0.96 |

Coverage below 0.90 means more than 10 % of the asked fires carry no defined right. Rows of all seeds / half-lives are in /mnt/l2/l2vast/_work_exlon/COVERAGE_EARLYCUT_PAGES.csv.

## 3. FORWARD_TEST_LIVE_SETS_ASIA_LONDON_EXLON_v1.md

The V1FIRES files behind that page already hold only the fires that have a defined right, so the monthly "acts per 100" there are counted on defined fires: they understate the true act rate where fires were dropped. Dropped fires are known only over the whole history, from the V1 read-out files: raw fires against fires with a helper value: Asia early cut v1b 1,088 raw / 978 with a helper (10.1 % dropped, so its acts per 100 are about 10 % low); London early cut v1b 474 / 468 (1 %); Asia take v1h 633 / 628 (1 %); Asia protect v1 62 / 60 (2 not applicable); the per-month dropped counts were not saved. 

## Where it matters (more than 10 % of the asked fires carry no defined right)
- Asia early cut, every pseudo-forward / v1 / v2 row: coverage 0.67 to 0.84 (median 0.77 over the 39 family cells; 37 of 39 cells under 0.90). This hits the head, the live set and random second alike (73 asked fires: head 50, live 54, random 53), so ranking between rows is less affected than the level, but the 0.920 / 0.815 / 0.566 are shares of the labelled fires. On all 73 asked fires EX-NYPM measured with his proxy (my fires): head 0.870 (defined on 54), live 0.768, random 0.491: the head stays about +0.10 above the live set.
- London early cut: coverage 0.84 to 0.98 (v1 and pseudo-forward rows), 0.95-0.97 on the stop-300 pages; the London pseudo-forward window has only 9-10 asked fires.
- Give-back (family cells): median coverage 0.98-0.99; a few cells under 0.90 (Asia 3 cells, London 4; list in the csv). Take and protect family cells did not appear in my audit table (their result files carry no s1 fires rows in the form I read); I did NOT audit their coverage, and the V1 read-out gives 633 raw / 628 defined for Asia take and 62 / 60 for Asia protect.
- State-only rows are not comparable by coverage: state-only is matched at its own, different rate (0.58 to 1.36 of the asked count).

## From now on
Every row I post carries "fires asked / fires with a defined right" (and the dropped share where it exceeds 10 %). Files: /mnt/l2/l2vast/_work_exlon/COVERAGE_CQ_FAMILIES.csv, COVERAGE_EARLYCUT_PAGES.csv, COVERAGE_LIVE_SETS.csv (the last one only shows defined fires, see section 3).
