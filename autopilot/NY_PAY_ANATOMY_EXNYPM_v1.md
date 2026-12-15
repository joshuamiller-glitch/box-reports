# Where NY PAY fails (EX-NYPM, 15 Dec 2026)

DESCRIPTIVE ONLY. The fires are the corrected persistence-60-s PAY fires (line 0.60, K = 60 wall seconds, state counted as one voter, LOW dial); the outcome is EX-GATE pay_right (exit price counted; no new best by more than 0.1 R after the fire) at the carried decision row. No line search, no tuning, no pack. Subsets below are post-hoc cuts of 128 / 310 fires: with this many cuts some will clear 0.80 by chance, none is a pack.

## NY PM: 128 fires, right share 0.734 pooled; last six months 0.524 on 21 fires

**by how the bare trade ended**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| EarlyCut | 1 | 1.000 | 0 |  |
| Stop | 22 | 0.818 | 5 | 0.600 |
| Target | 25 | 0.520 | 6 | 0.333 |
| time limit | 80 | 0.775 | 10 | 0.600 |

**by minutes into the trade at the fire**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| <10 | 4 | 1.000 | 2 | 1.000 |
| 10-20 | 23 | 0.565 | 3 | 0.333 |
| 20-30 | 38 | 0.789 | 7 | 0.571 |
| 30-45 | 32 | 0.750 | 4 | 0.250 |
| 45-60 | 31 | 0.742 | 5 | 0.600 |

**by progress to the Target at the fire (open result / Target)**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| <25% | 45 | 0.733 | 10 | 0.700 |
| 25-50% | 34 | 0.824 | 2 | 1.000 |
| 50-75% | 25 | 0.640 | 5 | 0.200 |
| >75% | 24 | 0.708 | 4 | 0.250 |

**by day of week (0 = Monday, ET entry date)**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| 0 | 28 | 0.643 | 7 | 0.429 |
| 1 | 22 | 0.864 | 6 | 0.833 |
| 2 | 26 | 0.731 | 3 | 0.333 |
| 3 | 27 | 0.630 | 5 | 0.400 |
| 4 | 25 | 0.840 | 0 |  |

**by hour of day at the fire (ET; news hours 08:30, 10:00, 14:00 are in 8, 10, 14)**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| 12 | 19 | 0.684 | 1 | 1.000 |
| 13 | 34 | 0.559 | 9 | 0.222 |
| 14 | 27 | 0.889 | 3 | 0.667 |
| 15 | 44 | 0.795 | 7 | 0.714 |
| 16 | 4 | 0.750 | 1 | 1.000 |

**by book**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| KO-NPA04 | 26 | 0.808 | 3 | 0.667 |
| NP-BOND | 5 | 0.400 | 1 | 0.000 |
| NP-DELTA | 44 | 0.818 | 7 | 0.571 |
| NP-DOW | 53 | 0.660 | 10 | 0.500 |

**by side**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| -1 | 53 | 0.736 | 11 | 0.455 |
| 1 | 75 | 0.733 | 10 | 0.600 |

**Clustering of failures**: 34 failed fires on 34 different days (top five days hold 15% of the failures: no clustering in a few days); top three books hold 91% of the failures out of 4 books: {'NP-DOW': 18, 'NP-DELTA': 8, 'KO-NPA04': 5, 'NP-BOND': 3}.

**What a 0.80 cell would need (descriptive subset, not a pack; single cuts with at least 15 fires and pooled right share >= 0.80)**

| cut | bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|---|
| progress_to_target | 25-50% | 34 | 0.824 | 2 | 1.000 |
| day_of_week | 1 | 22 | 0.864 | 6 | 0.833 |
| day_of_week | 4 | 25 | 0.840 | 0 |  |
| hour_ET | 14 | 27 | 0.889 | 3 | 0.667 |
| book | KO-NPA04 | 26 | 0.808 | 3 | 0.667 |
| book | NP-DELTA | 44 | 0.818 | 7 | 0.571 |

Reading: a cell at 0.80 would need a subset that keeps ~20 to 60 of the fires; the cuts that reach it do not hold in the last six months (few fires there) and are of the size expected by chance among the many cuts above.

## NY AM: 310 fires, right share 0.735 pooled; last six months 0.742 on 62 fires

**by how the bare trade ended**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| Stop | 34 | 0.882 | 7 | 1.000 |
| Target | 104 | 0.721 | 21 | 0.762 |
| time limit | 172 | 0.715 | 34 | 0.676 |

**by minutes into the trade at the fire**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| <10 | 4 | 0.500 | 0 |  |
| 10-20 | 56 | 0.821 | 20 | 0.750 |
| 20-30 | 73 | 0.795 | 14 | 0.929 |
| 30-45 | 68 | 0.721 | 11 | 0.636 |
| 45-60 | 109 | 0.670 | 17 | 0.647 |

**by progress to the Target at the fire (open result / Target)**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| <25% | 138 | 0.725 | 25 | 0.760 |
| 25-50% | 94 | 0.798 | 19 | 0.789 |
| 50-75% | 52 | 0.750 | 13 | 0.692 |
| >75% | 26 | 0.538 | 5 | 0.600 |

**by day of week (0 = Monday, ET entry date)**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| 0 | 75 | 0.720 | 17 | 0.706 |
| 1 | 58 | 0.759 | 15 | 0.800 |
| 2 | 64 | 0.750 | 9 | 0.556 |
| 3 | 58 | 0.741 | 8 | 0.750 |
| 4 | 55 | 0.709 | 13 | 0.846 |

**by hour of day at the fire (ET; news hours 08:30, 10:00, 14:00 are in 8, 10, 14)**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| 9 | 28 | 0.750 | 6 | 1.000 |
| 10 | 180 | 0.683 | 33 | 0.636 |
| 11 | 101 | 0.822 | 23 | 0.826 |
| 12 | 1 | 1.000 | 0 |  |

**by book**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| KO-NK2 | 28 | 0.929 | 4 | 1.000 |
| NY-BOLL | 35 | 0.829 | 13 | 0.769 |
| NY-EMA | 7 | 1.000 | 4 | 1.000 |
| NY-FIB | 67 | 0.821 | 16 | 0.812 |
| NY-NODE | 54 | 0.574 | 8 | 0.375 |
| NY-OFI | 47 | 0.511 | 11 | 0.636 |
| konma04 | 25 | 0.720 | 2 | 1.000 |
| konmc01 | 47 | 0.809 | 4 | 0.750 |

**by side**

| bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|
| -1 | 149 | 0.711 | 29 | 0.690 |
| 1 | 161 | 0.758 | 33 | 0.788 |

**Clustering of failures**: 82 failed fires on 78 different days (top five days hold 11% of the failures: no clustering in a few days); top three books hold 71% of the failures out of 7 books: {'NY-NODE': 23, 'NY-OFI': 23, 'NY-FIB': 12, 'konmc01': 9, 'konma04': 7}.

**What a 0.80 cell would need (descriptive subset, not a pack; single cuts with at least 15 fires and pooled right share >= 0.80)**

| cut | bin | fires | right (pooled) | fires, last six months | right (last six months) |
|---|---|---|---|---|---|
| minutes_into_trade | 10-20 | 56 | 0.821 | 20 | 0.750 |
| hour_ET | 11 | 101 | 0.822 | 23 | 0.826 |
| book | KO-NK2 | 28 | 0.929 | 4 | 1.000 |
| book | NY-BOLL | 35 | 0.829 | 13 | 0.769 |
| book | NY-FIB | 67 | 0.821 | 16 | 0.812 |
| book | konmc01 | 47 | 0.809 | 4 | 0.750 |

Reading: a cell at 0.80 would need a subset that keeps ~20 to 60 of the fires; the cuts that reach it do not hold in the last six months (few fires there) and are of the size expected by chance among the many cuts above.

