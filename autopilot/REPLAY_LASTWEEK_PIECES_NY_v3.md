# LAST WEEK WL05 REPLAY, HALF-BANKED vs WHOLE-LOT CONVENTION (EX-NYPM, v3, 12 Dec 2026; EXGATE_LIVEWEEK_LABELS v5, NODE / OFI / BOLL / DOW / DELTA trades that traded 0.5 T and then fell back to entry; HALF SOLD DETECTED from the fill: the live per-lot result is closer to (half x 0.5 T + rest x exit excursion) / lots than to the exit excursion alone; the detection is weak when the exit sits near 0.5 T; chain, signs only)

| day | book | trade | lots | half lots | live pts/lot | exit excursion | half sold? | WL05 whole-lot $ | WL05 half-banked $ |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-09 | NP-DOW | 97 | 12 | 6 | 17.0 | 21.2 | yes | -4130 | -1700 |
| 2026-12-10 | NY-NODE | 121 | 9 | 5 | 32.6 | 23.1 | no | -5909 | -5909 |
| 2026-12-10 | NY-BOLL | 122 | 3 | 2 | 59.9 | 75.2 | yes | -3610 | -2400 |
| 2026-12-10 | NY-NODE | 141 | 9 | 5 | -91.7 | -89.2 | no | +16465 | +16465 |
| 2026-12-10 | NY-NODE | 151 | 9 | 5 | 18.4 | 15.9 | no | -3364 | -3364 |
| 2026-12-10 | NY-NODE | 164 | 9 | 5 | 13.2 | 12.8 | no | -2430 | -2430 |
| 2026-12-10 | NY-NODE | 170 | 18 | 9 | -44.0 | -40.5 | no | +15750 | +15750 |
| 2026-12-10 | NP-DOW | 175 | 9 | 5 | 19.0 | 19.8 | no | -3465 | -3465 |
| 2026-12-10 | NP-DELTA | 176 | 9 | 5 | -1.6 | -3.1 | no | +236 | +236 |
| 2026-12-11 | NY-NODE | 224 | 9 | 5 | -5.8 | -12.1 | no | +1004 | +1004 |
| 2026-12-11 | NY-BOLL | 234 | 3 | 2 | -0.9 | 3.3 | no | +40 | +40 |
| 2026-12-11 | NY-BOLL | 238 | 3 | 2 | 20.1 | 20.1 | no | -1220 | -1220 |

TOTAL: whole-lot +9367, half-banked +13007. Half detected on 21 of 49 trades that traded 0.5 T (NODE 60% not detected: live NODE has no half); changes versus the v1 page: NP-DOW trade 97 (9 Dec) -4,130 -> -1,700 and NY-BOLL trade 122 (10 Dec) -3,610 -> -2,400 (half sold); all NODE rows and the 11 Dec rows are unchanged (no half in the fill): THE 11 DEC NY AM TABLE (WL05 -0.2k) AND THE 10 DEC NODE STRING (+20.5k) STAND; the week total WL05 on these books moves from +9.4k to +13.0k with the half-banked convention where a half was sold.
ZERO-HALF NODE LOGIC (added 18:00Z): live NODE has no half at 0.5 T (live per-lot result equals the exit excursion on 60 percent of NODE trades that traded 0.5 T; see LIVE_VS_ENGINE_NODE_EXNYPM.md): so the whole-lot convention is the right one for NODE and the NODE rows of this page stand; for OFI / BOLL / DOW / DELTA the half-banked convention applies where the engine sells the half.
