# Asia early-cut candidate: minimum seconds since the fill and four trail readings (EX-LON v1, job 1 c, research only)

Question (order 0042Z, job 1 c): does a head with the four trail readings (with / against at 1, 3, 5 and 15 minutes) and a minimum-seconds-since-fill guard beat the h300s head on trades it has never seen? Design: members retrained on the trades before the cut, tested on the window (never-seen trades), same fire rule and the same first-fire rate 0.158 for every row (K = 5, once per trade; both members above their own line); guard = the dial may not fire before 60 s after the fill (0 = no guard). seconds-since-fill (age_s) is already one of the 35 inputs. Right = EX-GATE cut_right on the fires that have it; every row carries "fires asked / fires with a defined right". Seed 0. "Trail unknown" (no reading at the fill, 44 % of trades in the lab table) enters as 0 with a known-flag 0.

## Window: train before 2026-06-15, test from 2026-07-01 (1,817 trades)

| row | guard | fires asked / defined | right | median fire second |
|---|---|---|---|---|
| stop-300 head (35 inputs, the h300s family) | 0 s | 287 / 218 | 0.876 | 292 |
| head + four trail readings (with / against at 1, 3, 5, 15 min, known flags, 3-min distance in stops) | 0 s | 287 / 211 | 0.863 | 354 |
| live set (stored out-of-fold) | 0 s | 288 / 235 | 0.766 | 1101 |
| random second | 0 s | 288 / 248 | 0.536 | 895 |
| stop-300 head (35 inputs, the h300s family) | 60 s | 288 / 219 | 0.877 | 313 |
| head + four trail readings (with / against at 1, 3, 5, 15 min, known flags, 3-min distance in stops) | 60 s | 288 / 213 | 0.864 | 378 |
| live set (stored out-of-fold) | 60 s | 288 / 235 | 0.766 | 1141 |
| random second | 60 s | 288 / 250 | 0.528 | 1002 |

## Window: train before 2026-10-20, test from 2026-11-01 (465 trades)

| row | guard | fires asked / defined | right | median fire second |
|---|---|---|---|---|
| stop-300 head (35 inputs, the h300s family) | 0 s | 74 / 50 | 0.920 | 251 |
| head + four trail readings (with / against at 1, 3, 5, 15 min, known flags, 3-min distance in stops) | 0 s | 73 / 46 | 0.935 | 274 |
| live set (stored out-of-fold) | 0 s | 73 / 54 | 0.815 | 457 |
| random second | 0 s | 73 / 53 | 0.566 | 316 |
| stop-300 head (35 inputs, the h300s family) | 60 s | 73 / 50 | 0.940 | 287 |
| head + four trail readings (with / against at 1, 3, 5, 15 min, known flags, 3-min distance in stops) | 60 s | 74 / 47 | 0.936 | 275 |
| live set (stored out-of-fold) | 60 s | 73 / 54 | 0.815 | 457 |
| random second | 60 s | 74 / 54 | 0.630 | 446 |

## Window: train before 2026-11-05, test 2026-11-05..12-09 (465 trades; same fires as s2)

| row | guard | fires asked / defined | right | median fire second |
|---|---|---|---|---|
| stop-300 head (35 inputs, the h300s family) | 0 s | 73 / 50 | 0.920 | 266 |
| head + four trail readings (with / against at 1, 3, 5, 15 min, known flags, 3-min distance in stops) | 0 s | 74 / 49 | 0.939 | 275 |
| live set (stored out-of-fold) | 0 s | 73 / 54 | 0.815 | 457 |
| random second | 0 s | 73 / 53 | 0.566 | 316 |
| stop-300 head (35 inputs, the h300s family) | 60 s | 74 / 52 | 0.942 | 287 |
| head + four trail readings (with / against at 1, 3, 5, 15 min, known flags, 3-min distance in stops) | 60 s | 73 / 50 | 0.940 | 275 |
| live set (stored out-of-fold) | 60 s | 73 / 54 | 0.815 | 457 |
| random second | 60 s | 74 / 54 | 0.630 | 446 |

## Reading

- The four trail readings do not help: head + trail minus head = -0.013 (s1), +0.015 (s2), +0.019 (s3) at no guard, -0.013, -0.004, -0.002 at the 60-s guard; the fires number 46 to 52 in the 465-trade windows, one standard error is about 0.05: no difference.
- The 60-second guard costs nothing in the lab: the head with the guard reads 0.877 / 0.940 / 0.942 against 0.876 / 0.920 / 0.920 without, and the median first-fire second moves from 251-292 to 287-313 s. It is free for this head; it does not change the picture (the head was already firing at a median of about 250 to 300 s).
- Compared with the live set, the head (with or without the guard) is +0.11 (s1), +0.10 to +0.13 (s2, s3) above on the labelled fires, as before; the independent build by EX-NYPM does not reproduce that gap (see PSEUDO_FORWARD_RECONCILED_EXLON_ADDENDUM_v1.md).
- NO replacement pack is delivered: no candidate beats the h300s head on never-seen trades beyond the noise. The guard is a free option; the trail readings are not worth their risk (the live trail needs a long gap-free mid history; 44 % of lab trades have none).
- Not done: lines set per time bucket so that the dial meets its right share inside each bucket; momentum inputs; the same for the other sessions. The lab says the early-time bucket is not the problem (ASIA_CUT_FAST_FIRES_EXLON_v2.md), which is why I did not build bucket lines first.

Files: /mnt/l2/l2vast/_work_exlon/EARLYCUTX_AS_cut3_tg{0,60}_s{1,2,3}.json; script early_cut_trail.py.
