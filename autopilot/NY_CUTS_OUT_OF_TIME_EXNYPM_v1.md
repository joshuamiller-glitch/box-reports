# Out-of-time check of three cuts (EX-NYPM, 15 Dec 2026)

One pre-registered test, not a search. Corrected persistence-60-s PAY fires (line 0.60, K = 60 s, state counted as one voter, LOW dial), outcome = EX-GATE pay_right (exit price counted). Split BY DATE: the cut is fixed, its fit window is the first ~60% of the fires by entry date and the test window the last ~40% (forward); the same two windows the other way round (first ~40% as test, last ~60% as fit) are the reverse rows. Per cut: fires and right share in the test window, a binomial 80% interval (Clopper-Pearson, two-sided 80%), the probability of that many rights or more if the true share were 0.80, and a NULL: 1,000 random subsets of the SAME size drawn from ALL fires of the same test window (how often a random cut of that size reaches the same right share). "Holds" = right share >= 0.80 AND null p < 0.10.

**LIMIT STATED PLAINLY: the three cuts were found on the full-sample anatomy page, so the data of the test windows had already been looked at when the cuts were chosen. This test is out-of-time only in the sense that the cut is fixed and not re-tuned on the fit window; it is NOT a clean pre-registered out-of-sample test. Treat a pass as a candidate only. The 0.80 bar and the no-new-line-search rule stand.**

| cut | split | split date | fit window: cut fires / right | test window: all fires / right | test window: cut fires | cut right | 80% interval | P(>= that many right if true 0.80) | null p (random same-size subset) | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| NY AM: drop NY-NODE and NY-OFI | forward | 2025-12-30 | 119 / 0.832 | 124 / 0.750 | 90 | 0.822 | 0.760 - 0.873 | 0.35 | 0.005 | HOLDS |
| NY AM: drop NY-NODE and NY-OFI | reverse | 2025-07-14 | 136 / 0.801 | 124 / 0.734 | 73 | 0.877 | 0.812 - 0.924 | 0.06 | 0.000 | HOLDS |
| NY AM: 11:00 ET hour only | forward | 2025-12-30 | 49 / 0.796 | 124 / 0.750 | 52 | 0.846 | 0.762 - 0.908 | 0.26 | 0.028 | HOLDS |
| NY AM: 11:00 ET hour only | reverse | 2025-07-14 | 69 / 0.797 | 124 / 0.734 | 32 | 0.875 | 0.766 - 0.944 | 0.20 | 0.031 | HOLDS |
| NY PM: progress to Target 25-50% at the fire | forward | 2025-09-24 | 26 / 0.885 | 53 / 0.642 | 10 | 0.600 | 0.354 - 0.812 | 0.97 | 0.777 | DOES NOT HOLD |
| NY PM: progress to Target 25-50% at the fire | reverse | 2025-05-06 | 16 / 0.688 | 51 / 0.824 | 20 | 0.900 | 0.755 - 0.973 | 0.21 | 0.223 | DOES NOT HOLD |

**Verdicts**
- NY AM "drop NY-NODE and NY-OFI": HOLDS in both directions (forward 0.822 on 90 fires, null p 0.005; reverse 0.877 on 73 fires, null p 0.000). Candidate only, for the relay and Josh. No pack by EX-NYPM.
- NY AM "11:00 ET hour only": HOLDS in both directions but on few fires (forward 0.846 on 52, null p 0.028; reverse 0.875 on 32, null p 0.031). Its fit-window share is just under 0.80 (0.796 / 0.797), so it is the weaker candidate.
- NY PM "progress to Target 25-50%": DOES NOT HOLD (forward 0.60 on 10 fires, null p 0.78; reverse 0.90 on 20, null p 0.22): the full-sample 0.82 was a chance cut, as expected for the contrast.

**Reading.** In NY AM the books NY-NODE and NY-OFI are the failing part of PAY in every window: without them the right share stays near 0.82 to 0.88 across both splits, and a random subset of the same size reaches that only about 0 to 3 times in 1,000. That is the one cut that survives. What it would mean as a pack is not decided here: it removes about a third of the fires (about 100 of 310) and is a book-level exclusion fixed after seeing all the data; the 0.80 pooled bar for the whole of NY AM PAY is still not met without it. Source: /tmp/rb/wb/cuts_oot.json, cuts_oot.py, anatomy_F_*.parquet.

## FIT-DERIVED CUTS (clean test, added 15 Dec 2026, NY AM only)

Procedure: on the FIT window only, rank the books by pay_right (only books with at least 15 fit fires are eligible), take the worst two (rule A) and, separately, all eligible books below 0.65 (rule B); apply that exclusion to the TEST window. Same for the hour: the fit window alone picks the best hour (at least 15 fit fires) and that hour is applied to the test window. Test statistics as above (80% binomial interval; null = 1,000 random same-size subsets of the same test-window fires). No pack, no new line search.

### forward split (split date 2025-12-30; fit window 186 fires)

Fit-window books (fires / right): NY-BOLL 1 / 0.00, NY-OFI 27 / 0.44, NY-NODE 40 / 0.60, konma04 22 / 0.73, konmc01 36 / 0.81, NY-FIB 38 / 0.89, KO-NK2 21 / 0.90, NY-EMA 1 / 1.00

Fit-window hours ET (fires / right): 9 19 / 0.68, 10 118 / 0.70, 11 49 / 0.80

Rule A worst two (fit only): ['NY-OFI', 'NY-NODE']; rule B below 0.65: ['NY-OFI', 'NY-NODE']. Equals {NY-NODE, NY-OFI}: rule A True, rule B True. Best hour on the fit window: 11 (is the 11:00 hour: True).

| fit-derived cut applied to the test window | test fires (of all) | right share | 80% interval | P(>= that many rights if true 0.80) | null p |
|---|---|---|---|---|---|
| exclude the fit-derived worst two books | 90 of 124 (all-fire right 0.750) | 0.822 | 0.760 - 0.873 | 0.35 | 0.003 |
| exclude the fit-derived books below 0.65 | 90 of 124 (all-fire right 0.750) | 0.822 | 0.760 - 0.873 | 0.35 | 0.004 |
| only the fit-chosen hour (11:00 ET) | 52 of 124 (all-fire right 0.750) | 0.846 | 0.762 - 0.908 | 0.26 | 0.037 |

### reverse split (split date 2025-07-14; fit window 186 fires)

Fit-window books (fires / right): NY-NODE 23 / 0.52, konma04 11 / 0.55, NY-OFI 27 / 0.59, NY-FIB 40 / 0.75, konmc01 27 / 0.78, NY-BOLL 35 / 0.83, NY-EMA 7 / 1.00, KO-NK2 16 / 1.00

Fit-window hours ET (fires / right): 9 18 / 0.83, 10 98 / 0.67, 11 69 / 0.80, 12 1 / 1.00

Rule A worst two (fit only): ['NY-NODE', 'NY-OFI']; rule B below 0.65: ['NY-NODE', 'NY-OFI']. Equals {NY-NODE, NY-OFI}: rule A True, rule B True. Best hour on the fit window: 9 (is the 11:00 hour: False).

| fit-derived cut applied to the test window | test fires (of all) | right share | 80% interval | P(>= that many rights if true 0.80) | null p |
|---|---|---|---|---|---|
| exclude the fit-derived worst two books | 73 of 124 (all-fire right 0.734) | 0.877 | 0.812 - 0.924 | 0.06 | 0.000 |
| exclude the fit-derived books below 0.65 | 73 of 124 (all-fire right 0.734) | 0.877 | 0.812 - 0.924 | 0.06 | 0.000 |
| only the fit-chosen hour (9:00 ET) | 10 of 124 (all-fire right 0.734) | 0.600 | 0.354 - 0.812 | 0.97 | 0.923 |

**Verdicts**
- NY AM "drop NY-NODE and NY-OFI": SELECTION HOLDS OUT OF TIME. The fit window alone picks exactly {NY-OFI, NY-NODE} as the two worst books and as the only books below 0.65, in BOTH splits (forward and reverse); applied to the test window the right share is 0.822 on 90 fires (null p 0.003) forward and 0.877 on 73 fires (null p 0.000) reverse. Candidate only (for the relay / Josh); no pack by EX-NYPM.
- NY AM "11:00 ET hour only": THE LIST IS NOT STABLE. The forward fit window picks the 11:00 hour (0.80 on 49 fires) and the test gives 0.846 on 52 fires (null p 0.037), but the reverse fit window picks the 9:00 hour (0.83 on 18 fires; 11:00 is 0.80 on 69) and that hour gives 0.60 on 10 test fires (null p 0.92). The hour selection is not reproducible; not a candidate.

The live forward record stays the real out-of-sample. Source: /tmp/rb/wb/cuts_fit.json, cuts_fit.py.
