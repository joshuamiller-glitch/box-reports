# RULE_GATING_SLOT_EFFECT_EXNYPM_v1: what the gating rule does to the single-trade slot (EX-NYPM, 16 Dec 2026; JOB 3 of order 0042Z; PARTIAL: the extra entries need an engine run I do not have)

## What I can and cannot measure now
- CAN: among the entries the bare engine TOOK in the last six months, the ones the rule would have blocked (against the 3-minute trail at the signal; for the fade books the 15-minute trail: with_trail_15 = -1), their outcome (full-stop share, target share, bare R) next to the entries the rule keeps. Table below.
- CANNOT: the EXTRA entries (signals the book dropped because it already held a trade, that a free slot would have taken). V2_TRADE_OUTCOMES and the tables hold only entries taken; the files I looked at (/mnt/l2/l2vast/_bare/ev/*.parquet: ts, side, stop_pts, tgt_pts, lots, exit_ts; V2_LABELS_BARE_*_TRADES: taken trades with an in_v2_labels flag) carry no dropped signals and no reason code. EX-GATE does not own the engine and cannot rerun it. I did not rebuild the engine.
- NEEDED from the engine owner or the lead: (1) the engine's SIGNAL-LEVEL log per book: every signal (book, side, signal second, stop / target distances) with a flag taken / dropped (slot busy) and the second the slot became free; (2) or one single-slot rerun per book with the rule gate on (3-minute trail: with_trail_3 of the signal minute as in TRAIL3M_RECIPE_EXGATE_v1; 15-minute for the fades) next to the existing trade list. With either I report per session and book: entries blocked, extra entries taken, how many extras were with the trail, and full-stop share / target share / R of blocked vs extra entries, last six months first. The bare outcome of a dropped signal comes from the same bare replay (same entry second, original stop and target).

## Blocked entries that WERE taken (last six months; bare engine entries, R = bare result in multiples of the stop)

| session | book | fade | taken | blocked by the rule | share blocked | blocked: full-stop share / target share / R | kept: full-stop share / target share / R |
|---|---|---|---|---|---|---|---|
| NY AM | KO-NK2 | no | 75 | 14 | 0.19 | 0.21 / 0.71 / +0.02 | 0.16 / 0.69 / +0.02 |
| NY AM | NY-BOLL | yes | 97 | 21 | 0.22 | 0.05 / 0.43 / +0.09 | 0.13 / 0.54 / +0.09 |
| NY AM | NY-EMA | no | 105 | 16 | 0.15 | 0.19 / 0.81 / +0.22 | 0.26 / 0.65 / +0.04 |
| NY AM | NY-FIB | yes | 163 | 50 | 0.31 | 0.38 / 0.42 / +0.10 | 0.30 / 0.42 / +0.15 |
| NY AM | NY-NODE | yes | 76 | 30 | 0.40 | 0.63 / 0.00 / -0.09 | 0.52 / 0.00 / +0.23 |
| NY AM | NY-OFI | no | 93 | 41 | 0.44 | 0.68 / 0.00 / -0.29 | 0.58 / 0.00 / +0.23 |
| NY AM | konma04 | no | 201 | 60 | 0.30 | 0.32 / 0.60 / +0.07 | 0.33 / 0.55 / +0.01 |
| NY AM | konmc01 | no | 71 | 32 | 0.45 | 0.22 / 0.62 / +0.07 | 0.26 / 0.59 / +0.02 |
| NY PM | KO-NPA04 | no | 139 | 64 | 0.46 | 0.33 / 0.55 / +0.18 | 0.41 / 0.53 / +0.15 |
| NY PM | NP-BOND | no | 54 | 30 | 0.56 | 0.00 / 0.00 / +0.03 | 0.00 / 0.00 / +0.30 |
| NY PM | NP-DELTA | yes | 172 | 87 | 0.51 | 0.37 / 0.45 / +0.05 | 0.31 / 0.43 / +0.07 |
| NY PM | NP-DOW | no | 92 | 64 | 0.70 | 0.31 / 0.00 / +0.07 | 0.14 / 0.00 / +0.04 |
| Asia | AS-FADE | yes | 494 | 242 | 0.49 | 0.25 / 0.20 / +0.15 | 0.31 / 0.17 / +0.01 |
| Asia | AS-PNF | yes | 206 | 85 | 0.41 | 0.43 / 0.00 / +0.19 | 0.40 / 0.00 / -0.02 |
| Asia | AS-RSI | yes | 98 | 12 | 0.12 | 0.17 / 0.25 / +0.29 | 0.17 / 0.12 / +0.11 |
| Asia | KO-FADE | yes | 77 | 18 | 0.23 | 0.39 / 0.22 / +0.29 | 0.36 / 0.17 / +0.17 |
| Asia | KO-FIB | yes | 228 | 80 | 0.35 | 0.82 / 0.10 / -0.35 | 0.66 / 0.14 / +0.12 |
| Asia | KO-RVWB | yes | 282 | 72 | 0.26 | 0.12 / 0.42 / +0.11 | 0.08 / 0.27 / +0.04 |
| Asia | KO-V3B16 | no | 61 | 11 | 0.18 | 0.27 / 0.36 / -0.01 | 0.28 / 0.38 / +0.16 |
| London | LO-BOND | no | 289 | 119 | 0.41 | 0.03 / 0.00 / +0.04 | 0.04 / 0.00 / +0.03 |
| London | LO-CRUDE | no | 174 | 40 | 0.23 | 0.07 / 0.20 / +0.04 | 0.04 / 0.36 / +0.09 |
| London | kolnb09 | no | 131 | 42 | 0.32 | 0.24 / 0.64 / +0.17 | 0.32 / 0.53 / +0.01 |

Targets are 0 by construction for books without a target (NY-OFI, NY-NODE, NP-BOND, NP-DOW, AS-PNF, NY AM etc.). Reading: the rule blocks 12-70% of the taken entries; the blocked ones are worse than the kept ones in NY-OFI (full-stop share 0.68 vs 0.58, R -0.29 vs +0.24), NY-NODE (0.63 vs 0.52), KO-FIB (0.83 vs 0.66, R -0.35 vs +0.12) and flat or mixed elsewhere (KO-NPA04 0.33 vs 0.41: blocked entries stop LESS often; AS-FADE 0.25 vs 0.31). That is the part of the effect the table can show. The slot effect (entries the free slot would add) can only go the other way on Josh's live example: a short blocked at the start of an up-trail and the same book shorting 13 minutes later 29 points lower and winning: it is exactly an extra entry, and it is not in any of my tables.

Definition used (EX-GATE): with_trail_3 = 1 when the side equals the trail direction of the last finished 3-minute bar before the signal minute; NaN when the last finished bar ended more than bar + 900 s before the signal minute (no reading: counted as not blocked). Source: ENTRY_MODEL_TABLE_*_v2 (to 2026-11-05) and V2_TRADE_OUTCOMES; the last six months are the last six months of those tables, not to 12-09.
