# EX_V105_JOINT - joint rows with NFA on v105 (NFA UNVERIFIED: its 2025-11..2026-10 events cannot be reproduced yet) (EX-FIT, 2026-12-04 18:20Z)

Base v105 = +4,296k / DD 26.03k / ww -18.03k / wd -23.64k (exact). Rows exact, sessions composed. Label for every row below: **NFA unverified**.
| row | income vs v105 | DD | ww | wd | episodes b / w / s | P(DD lower) | held-out | luck | WF | knock-out of the delta (H0..H4; 05-01 / 04-30) |
|---|---|---|---|---|---|---|---|---|---|---|
| (1) v105 + NFA x1 gA50K90 | +9k (100.2%) | 24.44k | -18.19k | -22.51k | 7 / 3 / 0 | 58% | 8 / 8 | 30 | 63 / 73 / 77 | 4 / 7 / 16 / -3 / -25: PASS / PASS (3 / 9 / 17 / -4 / -24) |
| (2) v105 + NFA + LNG03 x2 ext15tr50 + NPA04 plain | +111k (102.6%) | 23.75k | -16.80k | -22.50k | 7 / 3 / 0 | 62% | 9 / 9 | 30 | 66 / 77 / 77 | 23 / 39 / 27 / 23 / -15: PASS / PASS (22 / 41 / 27 / 21 / -13) |
Ladders (exact; income / DD / ww / wd): x2 v105 +8,271k / 50.1k / -39.3k / -44.4k; (1) +8,291k / 46.8k / -34.5k / -43.3k; (2) +8,513k / 46.4k / -31.2k / -43.6k. x3 v105 +12,588k / 75.6k / -58.3k / -66.3k; (1) +12,618k / 72.4k / -51.3k / -64.0k; (2) +12,923k / 70.5k / -46.3k / -65.7k. x5 v105 +20,830k / 123.8k / -97.6k / -110.7k; (1) +20,880k / 119.0k / -85.8k / -107.3k; (2) +21,370k / 116.9k / -77.5k / -109.3k.
Bootstrap planning DD (k, p50 / p90 / p99; week-block resampling, 2,000 draws):
| horizon | ladder | v105 | (1) NFA | (2) joint |
|---|---|---|---|---|
| 6 months | x1 | 26.7 / 38.2 / 49.4 | 26.3 / 37.3 / 47.0 | 25.9 / 36.6 / 46.1 |
| 6 months | x2 | 52.4 / 74.5 / 98.2 | 51.4 / 73.1 / 95.3 | 50.5 / 71.8 / 91.3 |
| 6 months | x3 | 78.5 / 112.4 / 143.8 | 77.1 / 109.2 / 143.2 | 76.1 / 107.7 / 136.7 |
| 12 months | x1 | 31.4 / 41.9 / 52.4 | 30.9 / 41.0 / 53.2 | 30.3 / 40.2 / 50.4 |
| 12 months | x2 | 61.2 / 82.7 / 105.6 | 60.2 / 81.3 / 104.0 | 59.0 / 78.8 / 97.9 |
| 12 months | x3 | 92.1 / 125.2 / 157.8 | 90.4 / 122.1 / 156.1 | 88.7 / 119.2 / 147.6 |
| 24 months | x1 | 35.7 / 45.3 / 56.4 | 34.7 / 44.9 / 56.4 | 34.6 / 44.5 / 55.0 |
| 24 months | x2 | 70.4 / 89.0 / 111.4 | 69.2 / 87.5 / 108.4 | 67.8 / 86.3 / 106.4 |
| 24 months | x3 | 105.5 / 134.2 / 168.2 | 103.1 / 132.3 / 163.9 | 101.9 / 130.9 / 161.5 |
Reading: both rows pass held-out (8 / 8 and 9 / 9), luck (30 / 30), WF (63-66% against the 58% bar) and the knock-out of the delta on both boundaries; the joint row has the lowest DD of any v105 row so far (23.75k, -2.3k) and the best worst week among the DD-lowering rows (-16.80k); the planning DD falls by 1.1-3.0k at p50 / p99 over 12 months at x1 and by 7.6 / 10.2k at p99 at x2 / x3. The NFA delta is negative in the oldest half-year (-25k, -15k in the joint row): its in-sample value is in the last 2.5 years; forward (13 days): NFA x1 gA50K90 is +9.2k on the whole book (v105 -4.4k). All rows are labelled NFA unverified until EX-GATE rebuilds the 2025-11..2026-10 events on the corrected renko scale.

## 18:35Z: verification status of NFA and a layer note
EX-GATE reports NFA VERIFIED: the corrected-scale renko bars (frenko_28 on stats_day_fix2) were rebuilt from the tape and the NFA events reproduce 1,056 of 1,056 stored events in the 09:30-10:29:59 ET window, 0 missing, forward events unchanged (23), pack autopilot/KO_PACK_NFAx1.md. Per the relay's rule I keep the label "NFA unverified" on every row until the relay releases it. LAYER NOTE for the relay: in the exact NY AM sets (R437, KG6 NFA sets) NFA is OUTSIDE the c_gov governor and the chop (a) hook (their lists hold only NY-FIB, NMC01, NMA04, NMA06, NMD03) and INSIDE the stack cap; every NFA row in this page and in EX_V105_FADES.md therefore assumes NFA is exempt from chop (a) and the governor; if the live build puts NFA under chop (a) / the governor, the rows do not describe it (an exact row with NFA inside both is not yet run).
