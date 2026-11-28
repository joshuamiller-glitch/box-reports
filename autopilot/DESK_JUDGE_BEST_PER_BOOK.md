# DESK_JUDGE (generated 2026-11-28 18:59Z by code/th_algo/ar_judge.py; order 1418Z; research only)

LABELS: sections marked IN-SAMPLE choose with the whole window and then score on the same window (optimistic, fitting visible). Sections marked WALKED-FORWARD choose each book's design at every quarter start from the TRAILING 12 MONTHS ONLY and apply it to the next quarter; only that table can be used to decide what goes live. Rule (fixed before looking, same at floors 10 / 20 / 30%): among eligible designs whose income over the evaluation period is >= (1 - floor) x the bracket, take the shallowest max DD; the book's own bracket (fix_A) is always eligible, so with nothing clearing the floor the bracket is picked. Eligible designs = alone-bare _A rows of the registered designs (code/th_algo/desk_designs.json) that have every window month DONE for that book; designs with only in-mix _M rows (v0.7 sun_pl70k50, landscape codes) are NOT eligible here (no _A rows). Mix = live mix + sum over books of (chosen design - the book's own bracket), reference = live mix as run, same days. Windows: Asia / London 2023-09..2026-10, NY AM / NY PM 2024-10..2026-10, Nov 2025 out.

# Asia: window 202309-202610 (37 months); eligible designs: B2 exhaustion take DKB2, C1 halve-and-hold DKC1, C2 adverse-speed cut DKC2, D2 scale-in entry D2, E1 continuation re-entry after a ratchet stop-out in profit E1, E2 no same-direction re-entry 15 min after a full stop E2, F2 volatility regime F2, R1 K2 loss side + ratchet, target ceiling DKRK2_L0, R1 K2 loss side + ratchet, target ceiling; round-1 change 56 DKRK2, R1 K3 loss side + v0.7 guard DKRK3_L0, R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3, R1 K4 loss side + v0.12 DKRK4_L0, R1 K4 loss side + v0.12; round-1 change 58 DKRK4, R1 PA v0.4 part A alone; round-1 change 50 DKRPA, R1 PB v0.4 part B alone; round-1 change 51 DKRPB, R1 PC v0.4 part C alone; round-1 change 52 DKRPC, R1 PD v0.4 part D alone; round-1 change 53 DKRPD, R1 PE v0.3 loss side alone; round-1 change 54 DKRPE, R1 W3 v0.7 guard at 50% keeping 50%; round-1 change 45 DKRW3, R1 W4 v0.7 guard at 70% keeping two thirds; round-1 change 46 DKRW4, R1 W7 v0.14 first segment = first third of session; round-1 change 49 DKRW7, v0.10 DK10, v0.11 DK11, v0.12 DK12, v0.13 DK13, v0.14 DK14, v0.16 DK16, v0.17 DK17, v0.18 DK18, v0.3 DK3MAIN, v0.4 ratchet-only DK4MAIN, v0.4-ceiling DK4REF, v0.6 ratchet + ABORT DK6, v0.7 bracket + near-target guard DK7, v0.9 DK9; walkable quarters (trailing 12 months with >= 9 window months): 10 of 14 quarters (2024Q3, 2024Q4, 2025Q1, 2025Q2, 2025Q3, 2025Q4, 2026Q1, 2026Q2, 2026Q3, 2026Q4)

## Asia: per-book whole-window table, IN-SAMPLE (each eligible design alone vs the book's own bracket)

| book | design | income (vs bracket) | max DD managed / bracket | worst week managed / bracket | floors 10 / 20 / 30% |
|---|---|---|---|---|---|
| MF1 | v0.3 DK3MAIN | 460,151 (-48%) | -101,818 / -111,441 | -51,433 / -50,206 | no / no / no |
| MF1 | v0.4-ceiling DK4REF | 83,415 (-91%) | -106,582 / -111,441 | -33,340 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.7 bracket + near-target guard DK7 | 340,241 (-61%) | -90,967 / -111,441 | -41,917 / -50,206 | no / no / no |
| MF1 | v0.11 DK11 | 328,268 (-63%) | -115,176 / -111,441 | -47,153 / -50,206 | no / no / no |
| MF1 | v0.12 DK12 | 96,445 (-89%) | -107,382 / -111,441 | -38,073 / -50,206 | no / no / no |
| MF1 | v0.13 DK13 | 484,406 (-45%) | -109,591 / -111,441 | -47,153 / -50,206 | no / no / no |
| MF1 | C1 halve-and-hold DKC1 | 350,073 (-60%) | -99,403 / -111,441 | -36,433 / -50,206 | no / no / no |
| MF1 | v0.17 DK17 | 436,731 (-51%) | -91,980 / -111,441 | -39,472 / -50,206 | no / no / no |
| MF1 | v0.18 DK18 | 399,945 (-55%) | -112,861 / -111,441 | -47,153 / -50,206 | no / no / no |
| MF1 | R1 W3 v0.7 guard at 50% keeping 50%; round-1 change 45 DKRW3 | 341,369 (-61%) | -94,117 / -111,441 | -39,321 / -50,206 | no / no / no |
| MF1 | R1 W4 v0.7 guard at 70% keeping two thirds; round-1 change 46 DKRW4 | 247,560 (-72%) | -119,253 / -111,441 | -42,877 / -50,206 | no / no / no |
| MF1 | R1 PA v0.4 part A alone; round-1 change 50 DKRPA | 357,762 (-59%) | -93,286 / -111,441 | -32,163 / -50,206 | no / no / no |
| MF1 | R1 PB v0.4 part B alone; round-1 change 51 DKRPB | 148,550 (-83%) | -132,997 / -111,441 | -36,280 / -50,206 | no / no / no |
| MF1 | R1 PC v0.4 part C alone; round-1 change 52 DKRPC | 138,610 (-84%) | -89,605 / -111,441 | -30,501 / -50,206 | no / no / no |
| MF1 | R1 PD v0.4 part D alone; round-1 change 53 DKRPD | 519,699 (-41%) | -109,591 / -111,441 | -47,153 / -50,206 | no / no / no |
| MF1 | R1 PE v0.3 loss side alone; round-1 change 54 DKRPE | 465,233 (-47%) | -101,818 / -111,441 | -51,433 / -50,206 | no / no / no |
| MF1 | R1 K2 loss side + ratchet, target ceiling; round-1 change 56 DKRK2 | 48,160 (-95%) | -113,063 / -111,441 | -32,720 / -50,206 | no / no / no |
| MF1 | R1 K2 loss side + ratchet, target ceiling DKRK2_L0 | 46,041 (-95%) | -112,623 / -111,441 | -32,720 / -50,206 | no / no / no |
| MF1 | R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3 | 297,637 (-66%) | -84,022 / -111,441 | -37,992 / -50,206 | no / no / no |
| MF1 | R1 K3 loss side + v0.7 guard DKRK3_L0 | 268,009 (-70%) | -94,325 / -111,441 | -37,992 / -50,206 | no / no / no |
| MF1 | R1 K4 loss side + v0.12; round-1 change 58 DKRK4 | 106,523 (-88%) | -116,416 / -111,441 | -36,793 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | R1 K4 loss side + v0.12 DKRK4_L0 | 127,404 (-86%) | -103,343 / -111,441 | -36,793 / -50,206 | no / no / no |
| MF2 | v0.4 ratchet-only DK4MAIN | 237,506 (-42%) | -95,808 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.4-ceiling DK4REF | 281,152 (-31%) | -83,578 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.6 ratchet + ABORT DK6 | 234,166 (-43%) | -95,808 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.7 bracket + near-target guard DK7 | 236,523 (-42%) | -122,965 / -92,225 | -30,404 / -30,707 | no / no / no |
| MF2 | v0.9 DK9 | 316,749 (-23%) | -122,840 / -92,225 | -27,333 / -30,707 | no / no / no |
| MF2 | v0.10 DK10 | 247,083 (-40%) | -88,777 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.12 DK12 | 100,295 (-76%) | -125,644 / -92,225 | -26,493 / -30,707 | no / no / no |
| MF2 | v0.14 DK14 | 274,267 (-33%) | -80,671 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | B2 exhaustion take DKB2 | 207,658 (-49%) | -97,244 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | C1 halve-and-hold DKC1 | 256,672 (-37%) | -86,390 / -92,225 | -24,349 / -30,707 | no / no / no |
| MF2 | D2 scale-in entry D2 | 302,526 (-26%) | -78,013 / -92,225 | -20,249 / -30,707 | no / no / no |
| MF2 | E1 continuation re-entry after a ratchet stop-out in profit E1 | 281,509 (-31%) | -90,790 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.16 DK16 | 238,306 (-42%) | -102,260 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | R1 W7 v0.14 first segment = first third of session; round-1 change 49 DKRW7 | 301,702 (-26%) | -90,931 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | R1 K2 loss side + ratchet, target ceiling; round-1 change 56 DKRK2 | 227,574 (-44%) | -81,741 / -92,225 | -22,054 / -30,707 | no / no / no |
| MF2 | R1 K2 loss side + ratchet, target ceiling DKRK2_L0 | 232,117 (-43%) | -82,194 / -92,225 | -22,690 / -30,707 | no / no / no |
| MF2 | R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3 | 202,676 (-51%) | -105,108 / -92,225 | -29,889 / -30,707 | no / no / no |
| MF2 | R1 K3 loss side + v0.7 guard DKRK3_L0 | 208,988 (-49%) | -102,111 / -92,225 | -29,889 / -30,707 | no / no / no |
| MF2 | R1 K4 loss side + v0.12; round-1 change 58 DKRK4 | 59,505 (-85%) | -122,731 / -92,225 | -23,708 / -30,707 | no / no / no |
| MF2 | R1 K4 loss side + v0.12 DKRK4_L0 | 65,967 (-84%) | -125,625 / -92,225 | -23,708 / -30,707 | no / no / no |
| MF3 | v0.3 DK3MAIN | 332,919 (-48%) | -115,728 / -103,232 | -37,207 / -39,659 | no / no / no |
| MF3 | v0.4-ceiling DK4REF | 400,477 (-37%) | -101,338 / -103,232 | -48,974 / -39,659 | no / no / no |
| MF3 | v0.7 bracket + near-target guard DK7 | 476,015 (-25%) | -94,930 / -103,232 | -46,561 / -39,659 | no / no / no |
| MF3 | v0.11 DK11 | 672,362 (+6%) | -77,426 / -103,232 | -35,657 / -39,659 | no / no / no |
| MF3 | v0.13 DK13 | 648,634 (+2%) | -89,611 / -103,232 | -36,171 / -39,659 | no / no / no |
| MF3 | C1 halve-and-hold DKC1 | 427,065 (-33%) | -72,399 / -103,232 | -28,446 / -39,659 | no / no / no |
| MF3 | C2 adverse-speed cut DKC2 | 423,171 (-33%) | -99,171 / -103,232 | -40,869 / -39,659 | no / no / no |
| MF3 | E2 no same-direction re-entry 15 min after a full stop E2 | 656,027 (+3%) | -108,328 / -103,232 | -32,985 / -39,659 | no / no / no |
| MF3 | F2 volatility regime F2 | 616,829 (-3%) | -91,608 / -103,232 | -55,780 / -39,659 | no / no / no |
| MF3 | v0.17 DK17 | 572,604 (-10%) | -80,255 / -103,232 | -37,442 / -39,659 | no / no / no |
| MF3 | v0.18 DK18 | 575,574 (-9%) | -88,154 / -103,232 | -36,171 / -39,659 | no / no / no |
| MF3 | R1 PA v0.4 part A alone; round-1 change 50 DKRPA | 457,480 (-28%) | -72,208 / -103,232 | -49,530 / -39,659 | no / no / no |
| MF3 | R1 PB v0.4 part B alone; round-1 change 51 DKRPB | 454,832 (-28%) | -70,763 / -103,232 | -51,694 / -39,659 | no / no / no |
| MF3 | R1 PC v0.4 part C alone; round-1 change 52 DKRPC | 416,698 (-34%) | -85,924 / -103,232 | -50,054 / -39,659 | no / no / no |
| MF3 | R1 PD v0.4 part D alone; round-1 change 53 DKRPD | 636,790 (+0%) | -94,018 / -103,232 | -42,983 / -39,659 | no / no / no |
| MF3 | R1 PE v0.3 loss side alone; round-1 change 54 DKRPE | 440,478 (-31%) | -103,399 / -103,232 | -33,392 / -39,659 | no / no / no |
| MF3 | R1 K2 loss side + ratchet, target ceiling; round-1 change 56 DKRK2 | 262,334 (-59%) | -89,812 / -103,232 | -37,573 / -39,659 | no / no / no |
| MF3 | R1 K2 loss side + ratchet, target ceiling DKRK2_L0 | 229,008 (-64%) | -84,522 / -103,232 | -50,752 / -39,659 | no / no / no |
| MF3 | R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3 | 287,769 (-55%) | -120,643 / -103,232 | -33,936 / -39,659 | no / no / no |

## Asia, floor 50%: WALKED-FORWARD session mix (trailing-12-month picks) vs live mix as run, on the 10 walked quarters (202407-202610 (27 months))

| view | income managed / live (change) | max DD managed / live | worst week managed / live | weekly st.dev. managed / live | largest single give-back (picked designs / bracket books) | quarters better: smoother / shallower DD / more income (of 10) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|
| **WALKED-FORWARD** | -133,478 / 728,364 (-118%) | -269,693 / -67,941 | -59,905 / -37,409 | 21,628 / 21,253 | 15,529 / 15,529 | 1 / 1 / 1 | no / no / no |
| IN-SAMPLE best-per-book (same days) | 127,669 / 728,364 (-82%) | -215,504 / -67,941 | -62,545 / -37,409 | 24,272 / 21,253 | not computed | not computed | no / no / no |

Picks per book (walked, quarters picked): MF1: BRACKET x3, R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3 x2, R1 PA v0.4 part A alone; round-1 change 50 DKRPA x2, R1 PD v0.4 part D alone; round-1 change 53 DKRPD x1, C1 halve-and-hold DKC1 x1, v0.17 DK17 x1; MF2: v0.9 DK9 x3, D2 scale-in entry D2 x3, B2 exhaustion take DKB2 x2, BRACKET x2; MF3: C1 halve-and-hold DKC1 x6, R1 PC v0.4 part C alone; round-1 change 52 DKRPC x2, R1 PE v0.3 loss side alone; round-1 change 54 DKRPE x1, R1 PB v0.4 part B alone; round-1 change 51 DKRPB x1
IN-SAMPLE whole-window picks: MF1: v0.17 DK17, MF2: D2 scale-in entry D2, MF3: R1 PB v0.4 part B alone; round-1 change 51 DKRPB

# NY AM: window 202410-202610 (24 months); eligible designs: A2 structure stop at entry DKA2, C1 halve-and-hold DKC1, C2 adverse-speed cut DKC2, D2 scale-in entry D2, E2 no same-direction re-entry 15 min after a full stop E2, R1 K2 loss side + ratchet, target ceiling DKRK2_L0, R1 K2 loss side + ratchet, target ceiling; round-1 change 56 DKRK2, R1 K3 loss side + v0.7 guard DKRK3_L0, R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3, R1 K4 loss side + v0.12 DKRK4_L0, R1 K4 loss side + v0.12; round-1 change 58 DKRK4, R1 PA v0.4 part A alone; round-1 change 50 DKRPA, R1 PB v0.4 part B alone; round-1 change 51 DKRPB, R1 PC v0.4 part C alone; round-1 change 52 DKRPC, R1 PD v0.4 part D alone; round-1 change 53 DKRPD, R1 PE v0.3 loss side alone; round-1 change 54 DKRPE, R1 W1 v0.12 arm at 0.5 unit; round-1 change 43 DKRW1, R1 W2 v0.12 arm at 2 units; round-1 change 44 DKRW2, R1 W3 v0.7 guard at 50% keeping 50%; round-1 change 45 DKRW3, R1 W4 v0.7 guard at 70% keeping two thirds; round-1 change 46 DKRW4, R1 W7 v0.14 first segment = first third of session; round-1 change 49 DKRW7, v0.10 DK10, v0.12 DK12, v0.14 DK14, v0.17 DK17, v0.18 DK18, v0.18b DK18B, v0.19 DK19, v0.2.2 DK22MAIN, v0.20 DK20, v0.3 DK3MAIN, v0.4-ceiling DK4REF, v0.7 bracket + near-target guard DK7; walkable quarters (trailing 12 months with >= 9 window months): 6 of 9 quarters (2025Q3, 2025Q4, 2026Q1, 2026Q2, 2026Q3, 2026Q4)

## NY AM: per-book whole-window table, IN-SAMPLE (each eligible design alone vs the book's own bracket)

| book | design | income (vs bracket) | max DD managed / bracket | worst week managed / bracket | floors 10 / 20 / 30% |
|---|---|---|---|---|---|
| MF1 | v0.2.2 DK22MAIN | 622,071 (-51%) | -113,982 / -158,282 | -46,763 / -81,412 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.3 DK3MAIN | 758,672 (-40%) | -136,263 / -158,282 | -64,062 / -81,412 | no / no / no |
| MF1 | v0.10 DK10 | 1,182,449 (-6%) | -150,937 / -158,282 | -50,126 / -81,412 | YES / YES / YES |
| MF1 | v0.12 DK12 | 945,582 (-25%) | -156,817 / -158,282 | -67,899 / -81,412 | no / no / no |
| MF1 | C1 halve-and-hold DKC1 | 960,088 (-24%) | -120,375 / -158,282 | -71,261 / -81,412 | no / no / no |
| MF1 | v0.17 DK17 | 1,317,345 (+4%) | -134,650 / -158,282 | -58,461 / -81,412 | no / no / no |
| MF1 | v0.18 DK18 | 1,170,382 (-7%) | -127,403 / -158,282 | -70,306 / -81,412 | no / no / no |
| MF1 | v0.18b DK18B | 1,125,961 (-11%) | -127,403 / -158,282 | -70,306 / -81,412 | no / no / no |
| MF1 | v0.19 DK19 | 1,126,171 (-11%) | -161,015 / -158,282 | -58,461 / -81,412 | no / no / no |
| MF1 | v0.20 DK20 | 1,202,249 (-5%) | -131,148 / -158,282 | -70,306 / -81,412 | no / no / no |
| MF1 | R1 PA v0.4 part A alone; round-1 change 50 DKRPA | 1,177,698 (-7%) | -133,937 / -158,282 | -71,445 / -81,412 | no / no / no |
| MF1 | R1 PC v0.4 part C alone; round-1 change 52 DKRPC | 938,067 (-26%) | -138,165 / -158,282 | -78,219 / -81,412 | no / no / no |
| MF1 | R1 PD v0.4 part D alone; round-1 change 53 DKRPD | 1,258,948 (-0%) | -128,787 / -158,282 | -70,347 / -81,412 | no / no / no |
| MF1 | R1 PE v0.3 loss side alone; round-1 change 54 DKRPE | 684,281 (-46%) | -152,221 / -158,282 | -70,636 / -81,412 | no / no / no |
| MF1 | R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3 | 416,822 (-67%) | -208,032 / -158,282 | -63,061 / -81,412 | no / no / no |
| MF1 | R1 K3 loss side + v0.7 guard DKRK3_L0 | 408,338 (-68%) | -208,032 / -158,282 | -63,061 / -81,412 | no / no / no |
| MF1 | R1 K4 loss side + v0.12; round-1 change 58 DKRK4 | 404,601 (-68%) | -212,698 / -158,282 | -60,797 / -81,412 | no / no / no |
| MF1 | R1 K4 loss side + v0.12 DKRK4_L0 | 454,212 (-64%) | -220,422 / -158,282 | -75,081 / -81,412 | no / no / no |
| MF2 | v0.3 DK3MAIN | 6,153 (-96%) | -252,359 / -263,422 | -49,914 / -59,825 | no / no / no |
| MF2 | v0.14 DK14 | -131,579 (-177%) | -212,851 / -263,422 | -62,712 / -59,825 | no / no / no |
| MF2 | C1 halve-and-hold DKC1 | -16,895 (-110%) | -258,133 / -263,422 | -44,045 / -59,825 | no / no / no |
| MF2 | C2 adverse-speed cut DKC2 | 74,254 (-56%) | -168,932 / -263,422 | -35,857 / -59,825 | no / no / no |
| MF2 | D2 scale-in entry D2 | 161,969 (-5%) | -226,468 / -263,422 | -56,404 / -59,825 | no / no / no |
| MF2 | v0.20 DK20 | 255,079 (+50%) | -151,863 / -263,422 | -55,928 / -59,825 | no / no / no |
| MF2 | R1 PE v0.3 loss side alone; round-1 change 54 DKRPE | 85,889 (-49%) | -244,204 / -263,422 | -50,559 / -59,825 | no / no / no |
| MF2 | R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3 | -7,052 (-104%) | -291,639 / -263,422 | -55,582 / -59,825 | no / no / no |
| MF2 | R1 K3 loss side + v0.7 guard DKRK3_L0 | -17,529 (-110%) | -301,657 / -263,422 | -55,582 / -59,825 | no / no / no |
| MF2 | R1 K4 loss side + v0.12; round-1 change 58 DKRK4 | 56,989 (-66%) | -171,770 / -263,422 | -47,163 / -59,825 | no / no / no |
| MF2 | R1 K4 loss side + v0.12 DKRK4_L0 | 58,363 (-66%) | -188,759 / -263,422 | -54,156 / -59,825 | no / no / no |
| MF4 | v0.3 DK3MAIN | 204,524 (-53%) | -202,867 / -199,315 | -62,974 / -73,124 | no / no / no |
| MF4 | v0.12 DK12 | 472,623 (+9%) | -158,060 / -199,315 | -64,940 / -73,124 | no / no / no |
| MF4 | C1 halve-and-hold DKC1 | 211,854 (-51%) | -233,913 / -199,315 | -61,507 / -73,124 | no / no / no |
| MF4 | C2 adverse-speed cut DKC2 | 255,516 (-41%) | -189,562 / -199,315 | -46,372 / -73,124 | no / no / no |
| MF4 | D2 scale-in entry D2 | 305,175 (-29%) | -108,214 / -199,315 | -56,694 / -73,124 | no (smooth) / no (smooth) / YES |
| MF4 | E2 no same-direction re-entry 15 min after a full stop E2 | 519,310 (+20%) | -130,437 / -199,315 | -73,124 / -73,124 | no / no / no |
| MF4 | v0.17 DK17 | 374,812 (-13%) | -192,333 / -199,315 | -65,315 / -73,124 | no / no / no |
| MF4 | v0.18 DK18 | 406,356 (-6%) | -193,341 / -199,315 | -70,645 / -73,124 | no / no / no |
| MF4 | v0.18b DK18B | 408,961 (-6%) | -193,341 / -199,315 | -70,645 / -73,124 | no / no / no |
| MF4 | v0.20 DK20 | 535,245 (+24%) | -100,175 / -199,315 | -64,297 / -73,124 | no / no / no |
| MF4 | R1 W1 v0.12 arm at 0.5 unit; round-1 change 43 DKRW1 | 313,585 (-28%) | -186,999 / -199,315 | -65,837 / -73,124 | no / no / no |
| MF4 | R1 W2 v0.12 arm at 2 units; round-1 change 44 DKRW2 | 408,961 (-6%) | -193,341 / -199,315 | -70,645 / -73,124 | no / no / no |
| MF4 | R1 W4 v0.7 guard at 70% keeping two thirds; round-1 change 46 DKRW4 | 497,554 (+15%) | -122,852 / -199,315 | -61,697 / -73,124 | no / no / no |
| MF4 | R1 PA v0.4 part A alone; round-1 change 50 DKRPA | 408,961 (-6%) | -193,341 / -199,315 | -70,645 / -73,124 | no / no / no |
| MF4 | R1 PB v0.4 part B alone; round-1 change 51 DKRPB | 408,961 (-6%) | -193,341 / -199,315 | -70,645 / -73,124 | no / no / no |
| MF4 | R1 PC v0.4 part C alone; round-1 change 52 DKRPC | 408,961 (-6%) | -193,341 / -199,315 | -70,645 / -73,124 | no / no / no |
| MF4 | R1 PE v0.3 loss side alone; round-1 change 54 DKRPE | 284,715 (-34%) | -206,233 / -199,315 | -62,974 / -73,124 | no / no / no |
| MF4 | R1 K2 loss side + ratchet, target ceiling; round-1 change 56 DKRK2 | 190,659 (-56%) | -189,430 / -199,315 | -62,974 / -73,124 | no / no / no |
| MF4 | R1 K2 loss side + ratchet, target ceiling DKRK2_L0 | 139,185 (-68%) | -209,954 / -199,315 | -62,974 / -73,124 | no / no / no |
| MF4 | R1 K4 loss side + v0.12; round-1 change 58 DKRK4 | 299,487 (-31%) | -197,832 / -199,315 | -65,052 / -73,124 | no / no / no |
| MF4 | R1 K4 loss side + v0.12 DKRK4_L0 | 221,892 (-49%) | -239,348 / -199,315 | -65,052 / -73,124 | no / no / no |
| MF5 | v0.4-ceiling DK4REF | 218,871 (-15%) | -143,969 / -103,673 | -41,523 / -50,861 | no / no / no |
| MF5 | v0.7 bracket + near-target guard DK7 | 297,756 (+16%) | -102,212 / -103,673 | -47,174 / -50,861 | no / no / no |
| MF5 | v0.12 DK12 | 219,390 (-14%) | -79,320 / -103,673 | -32,824 / -50,861 | no / no / no |
| MF5 | v0.14 DK14 | 234,251 (-9%) | -99,209 / -103,673 | -39,106 / -50,861 | no / no / no |
| MF5 | A2 structure stop at entry DKA2 | 176,239 (-31%) | -122,389 / -103,673 | -32,380 / -50,861 | no / no / no |
| MF5 | C1 halve-and-hold DKC1 | 123,218 (-52%) | -105,707 / -103,673 | -38,556 / -50,861 | no / no / no |
| MF5 | D2 scale-in entry D2 | 209,007 (-18%) | -87,054 / -103,673 | -43,832 / -50,861 | no / no / no |
| MF5 | E2 no same-direction re-entry 15 min after a full stop E2 | 59,018 (-77%) | -93,410 / -103,673 | -53,981 / -50,861 | no / no / no |
| MF5 | v0.18 DK18 | 244,687 (-4%) | -97,138 / -103,673 | -48,456 / -50,861 | no / no / no |
| MF5 | v0.18b DK18B | 239,271 (-7%) | -100,328 / -103,673 | -50,861 / -50,861 | no / no / no |
| MF5 | v0.19 DK19 | 306,491 (+20%) | -80,463 / -103,673 | -37,671 / -50,861 | no / no / no |
| MF5 | v0.20 DK20 | 182,590 (-29%) | -56,894 / -103,673 | -28,556 / -50,861 | no (smooth) / no (smooth) / YES |
| MF5 | R1 W1 v0.12 arm at 0.5 unit; round-1 change 43 DKRW1 | 211,252 (-18%) | -56,763 / -103,673 | -32,824 / -50,861 | no / no / no |
| MF5 | R1 W2 v0.12 arm at 2 units; round-1 change 44 DKRW2 | 280,012 (+9%) | -92,968 / -103,673 | -38,249 / -50,861 | no / no / no |
| MF5 | R1 W3 v0.7 guard at 50% keeping 50%; round-1 change 45 DKRW3 | 227,118 (-11%) | -136,265 / -103,673 | -41,703 / -50,861 | no / no / no |
| MF5 | R1 W4 v0.7 guard at 70% keeping two thirds; round-1 change 46 DKRW4 | 287,818 (+12%) | -113,340 / -103,673 | -45,009 / -50,861 | no / no / no |
| MF5 | R1 W7 v0.14 first segment = first third of session; round-1 change 49 DKRW7 | 204,236 (-20%) | -120,493 / -103,673 | -48,652 / -50,861 | no / no / no |
| MF5 | R1 K2 loss side + ratchet, target ceiling; round-1 change 56 DKRK2 | 116,273 (-55%) | -148,574 / -103,673 | -35,593 / -50,861 | no (smooth) / no (smooth) / no (smooth) |
| MF5 | R1 K2 loss side + ratchet, target ceiling DKRK2_L0 | 140,399 (-45%) | -147,364 / -103,673 | -35,593 / -50,861 | no (smooth) / no (smooth) / no (smooth) |
| MF5 | R1 K3 loss side + v0.7 guard; round-1 change 57 DKRK3 | 221,136 (-14%) | -105,577 / -103,673 | -37,914 / -50,861 | no / no / no |
| MF5 | R1 K3 loss side + v0.7 guard DKRK3_L0 | 226,838 (-11%) | -105,577 / -103,673 | -37,914 / -50,861 | no / no / no |
| MF5 | R1 K4 loss side + v0.12; round-1 change 58 DKRK4 | 181,717 (-29%) | -88,003 / -103,673 | -28,714 / -50,861 | no / no / no |
| MF5 | R1 K4 loss side + v0.12 DKRK4_L0 | 141,950 (-45%) | -103,236 / -103,673 | -28,428 / -50,861 | no / no / no |

## NY AM, floor 50%: WALKED-FORWARD session mix (trailing-12-month picks) vs live mix as run, on the 6 walked quarters (202507-202610 (15 months))

| view | income managed / live (change) | max DD managed / live | worst week managed / live | weekly st.dev. managed / live | largest single give-back (picked designs / bracket books) | quarters better: smoother / shallower DD / more income (of 6) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|
| **WALKED-FORWARD** | 843,914 / 1,959,030 (-57%) | -159,911 / -163,622 | -54,739 / -97,182 | 43,814 / 57,307 | 27,404 / 28,899 | 3 / 1 / 2 | no / no / no |
| IN-SAMPLE best-per-book (same days) | 1,812,283 / 1,959,030 (-7%) | -110,660 / -163,622 | -83,954 / -97,182 | 51,185 / 57,307 | not computed | not computed | no / no / no |

Picks per book (walked, quarters picked): MF1: R1 PA v0.4 part A alone; round-1 change 50 DKRPA x2, v0.12 DK12 x2, v0.10 DK10 x1, v0.18 DK18 x1; MF2: v0.20 DK20 x3, C2 adverse-speed cut DKC2 x1, v0.14 DK14 x1, R1 K4 loss side + v0.12 DKRK4_L0 x1; MF4: D2 scale-in entry D2 x2, v0.20 DK20 x2, C2 adverse-speed cut DKC2 x2; MF5: R1 W1 v0.12 arm at 0.5 unit; round-1 change 43 DKRW1 x2, R1 W3 v0.7 guard at 50% keeping 50%; round-1 change 45 DKRW3 x1, v0.4-ceiling DK4REF x1, R1 K4 loss side + v0.12; round-1 change 58 DKRK4 x1, v0.20 DK20 x1
IN-SAMPLE whole-window picks: MF1: C1 halve-and-hold DKC1, MF2: v0.20 DK20, MF4: v0.20 DK20, MF5: v0.20 DK20

# London: window 202309-202610 (37 months); eligible designs: v0.12 DK12, v0.14 DK14, v0.3 DK3MAIN, v0.4-ceiling DK4REF, v0.7 bracket + near-target guard DK7; walkable quarters (trailing 12 months with >= 9 window months): 10 of 14 quarters (2024Q3, 2024Q4, 2025Q1, 2025Q2, 2025Q3, 2025Q4, 2026Q1, 2026Q2, 2026Q3, 2026Q4)

## London: per-book whole-window table, IN-SAMPLE (each eligible design alone vs the book's own bracket)

| book | design | income (vs bracket) | max DD managed / bracket | worst week managed / bracket | floors 10 / 20 / 30% |
|---|---|---|---|---|---|
| MF1 | v0.3 DK3MAIN | 222,264 (-56%) | -156,679 / -107,192 | -36,382 / -52,798 | no / no / no |
| MF1 | v0.4-ceiling DK4REF | 505,442 (-1%) | -103,322 / -107,192 | -46,887 / -52,798 | no / no / no |
| MF1 | v0.7 bracket + near-target guard DK7 | 350,922 (-31%) | -176,966 / -107,192 | -51,855 / -52,798 | no / no / no |
| MF1 | v0.12 DK12 | 339,522 (-34%) | -202,708 / -107,192 | -50,764 / -52,798 | no / no / no |
| MF1 | v0.14 DK14 | 279,477 (-45%) | -258,626 / -107,192 | -52,193 / -52,798 | no / no / no |
| MF3 | v0.3 DK3MAIN | 41,819 (-77%) | -47,513 / -47,177 | -16,070 / -23,120 | no / no / no |

## London, floor 50%: WALKED-FORWARD session mix (trailing-12-month picks) vs live mix as run, on the 10 walked quarters (202407-202610 (27 months))

| view | income managed / live (change) | max DD managed / live | worst week managed / live | weekly st.dev. managed / live | largest single give-back (picked designs / bracket books) | quarters better: smoother / shallower DD / more income (of 10) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|
| **WALKED-FORWARD** | 344,004 / 586,760 (-41%) | -305,709 / -224,333 | -122,687 / -107,350 | 26,121 / 26,066 | 19,414 / 19,919 | 2 / 3 / 3 | no / no / no |
| IN-SAMPLE best-per-book (same days) | 595,751 / 586,760 (+2%) | -226,508 / -224,333 | -102,647 / -107,350 | 25,904 / 26,066 | not computed | not computed | no / no / no |

Picks per book (walked, quarters picked): MF1: v0.3 DK3MAIN x3, BRACKET x2, v0.14 DK14 x2, v0.4-ceiling DK4REF x2, v0.12 DK12 x1; MF3: BRACKET x7, v0.3 DK3MAIN x3
IN-SAMPLE whole-window picks: MF1: v0.4-ceiling DK4REF, MF3: BRACKET

# NY PM: window 202410-202610 (24 months); eligible designs: v0.19 DK19, v0.2.2 DK22MAIN, v0.20 DK20, v0.3 DK3MAIN, v0.4-ceiling DK4REF, v0.5 bank half, run half DK5, v0.7 bracket + near-target guard DK7; walkable quarters (trailing 12 months with >= 9 window months): 6 of 9 quarters (2025Q3, 2025Q4, 2026Q1, 2026Q2, 2026Q3, 2026Q4)

## NY PM: per-book whole-window table, IN-SAMPLE (each eligible design alone vs the book's own bracket)

| book | design | income (vs bracket) | max DD managed / bracket | worst week managed / bracket | floors 10 / 20 / 30% |
|---|---|---|---|---|---|
| MF2 | v0.2.2 DK22MAIN | -36,355 (-115%) | -113,521 / -165,629 | -23,729 / -41,926 | no (smooth) / no (smooth) / no (smooth) |
| MF2 | v0.4-ceiling DK4REF | 274,861 (+17%) | -156,572 / -165,629 | -43,148 / -41,926 | no / no / no |
| MF2 | v0.5 bank half, run half DK5 | 353,325 (+50%) | -140,869 / -165,629 | -43,148 / -41,926 | no / no / no |
| MF2 | v0.19 DK19 | 158,253 (-33%) | -172,034 / -165,629 | -41,926 / -41,926 | no (smooth) / no (smooth) / no (smooth) |
| MF2 | v0.20 DK20 | 119,644 (-49%) | -128,781 / -165,629 | -39,272 / -41,926 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | v0.3 DK3MAIN | 221,462 (-47%) | -70,389 / -75,125 | -29,739 / -28,888 | no / no / no |
| MF3 | v0.4-ceiling DK4REF | 412,114 (-1%) | -67,280 / -75,125 | -30,263 / -28,888 | no / no / no |
| MF3 | v0.7 bracket + near-target guard DK7 | 364,881 (-12%) | -67,969 / -75,125 | -30,263 / -28,888 | no / no / no |
| MF3 | v0.20 DK20 | 282,668 (-32%) | -50,123 / -75,125 | -28,825 / -28,888 | no / no / no |

## NY PM, floor 50%: WALKED-FORWARD session mix (trailing-12-month picks) vs live mix as run, on the 6 walked quarters (202507-202610 (15 months))

| view | income managed / live (change) | max DD managed / live | worst week managed / live | weekly st.dev. managed / live | largest single give-back (picked designs / bracket books) | quarters better: smoother / shallower DD / more income (of 6) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|
| **WALKED-FORWARD** | 444,649 / 429,095 (+4%) | -76,707 / -88,173 | -57,323 / -44,139 | 21,282 / 18,237 | 27,814 / 27,954 | 1 / 2 / 3 | no / no / no |
| IN-SAMPLE best-per-book (same days) | 338,424 / 429,095 (-21%) | -154,551 / -88,173 | -62,618 / -44,139 | 18,206 / 18,237 | not computed | not computed | no / no / no |

Picks per book (walked, quarters picked): MF2: v0.5 bank half, run half DK5 x3, v0.4-ceiling DK4REF x1, v0.2.2 DK22MAIN x1, v0.20 DK20 x1; MF3: v0.20 DK20 x5, v0.4-ceiling DK4REF x1
IN-SAMPLE whole-window picks: MF2: v0.20 DK20, MF3: v0.20 DK20

