# DESK_JUDGE (generated 2026-11-28 19:01Z by code/th_algo/ar_judge.py, REWRITTEN per order 1849Z; research only)

th_algo/ar_judge.py (order 1849Z, REWRITTEN): the walk-forward JUDGE per BOOK on top of the BUILD's give-back keys.
BASE per book = the build's key for that book (SUNDAY_V40C_ROWS.md row C): NY AM FIB g75a30, VALUE g67a70, NODE g67a70, OFI g75a70; NY PM ZN g75a50, YM g67a70; London ZB tr50; Asia VWAPBRK tr100. Base series = the book on its bracket (fix_A) + (single-key set TL3_DX_<S>_<MF>_ls_<code>_M minus the live mix) = the book's key increment. Where no single-key set exists (London CRUDE: bracket with live keys; Asia NR7 tr100_kt and RSI g67a50_kt: _kt sets not built as single rows) the BASE is the book on its BRACKET (fix_A) and the page says so.
The manager designs (alone-bare _A rows) ran ON THE BRACKET, not on top of the key: they are compared AGAINST the key base (income vs the base, max DD, worst week, largest give-back vs the base), not stacked on it; stacked rows (R6_ sets) join when they exist.

RULE: eligible = design keeps >= X% of THAT BOOK's base income over the trailing window (X = 85 headline, 90 and 75 also shown); pick = shallowest trailing max DD among the eligible designs and the base, tie-break smallest largest-give-back; the base is always eligible (so a book keeps its key unless a design is smoother at >= X% of the income).
WALK-FORWARD (a) trailing 12 months -> next quarter, chained; (b) trailing 6 months -> next month, chained. In-sample whole-window pick shown and labelled. Session mix = live mix + sum over books of (chosen - bracket), reference = the BUILD mix = live + sum of (base - bracket) on the same days (a post-hoc additive sum; the exact build mix is in SUNDAY_V40C_ROWS.md).

Designs eligible: every registered design with all window months DONE (alone-bare _A rows).

The previous rule (shallowest DD among designs keeping >= 50% of income vs the bare bracket) is retired; its page is superseded (code kept as ar_judge_v1_50pct.py).

# NY AM: window 202410-202610 (24 months); BASE per book: MF1 = key g75a30 (single-key set); MF2 = key g67a70 (single-key set); MF4 = key g67a70 (single-key set); MF5 = key g75a70 (single-key set)

## NY AM, keep >= 85% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x2, D2 scale-in entry D2 x2, v0.10 DK10 x1, v0.18 DK18 x1 | 801,658 (-16%) | -158,913 / -127,894 | -50,126 / -60,555 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.20 DK20 x2, F2 volatility regime F2 x1, v0.14 DK14 x1, A2 structure stop at entry DKA2 x1, R1 W1 v0.12 arm at 0.5 unit DKRW1 x1 | -108,428 (-67%) | -235,964 / -253,019 | -60,300 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | v0.20 DK20 x2, BASE x1, v0.7 bracket + near-target guard DK7 x1, v0.5 bank half, run half DK5 x1, D2 scale-in entry D2 x1 | -42,781 (-122%) | -321,702 / -235,109 | -54,481 / -67,508 | no (smooth) / no (smooth) / no (smooth) |
| MF5 | key g75a70 (single-key set) | v0.4-ceiling DK4REF x2, R1 W2 v0.12 arm at 2 units DKRW2 x2, A1 volatility stop at entry DKA1 x1, R1 W1 v0.12 arm at 0.5 unit DKRW1 x1 | 64,323 (-69%) | -92,968 / -120,551 | -38,249 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 1,144,394 / 1,726,899 (-34%), max DD -208,516 / -156,331, worst week -66,990 / -106,414, weekly st.dev. 47,944 / 52,101; units where the walked mix is smoother 2, DD no deeper 0, income no lower 1, of 6.

## NY AM, keep >= 85% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x7, R1 K4 loss side + v0.12 DKRK4 x4, v0.18 DK18 x3, v0.3 DK3MAIN x1, A4 EMA21 trail once up 1 unit DKA4 x1, v0.18b DK18B x1, v0.4-ceiling DK4REF x1, BASE x1 | 896,389 (-18%) | -149,751 / -127,894 | -51,543 / -65,594 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.2.2 DK22MAIN x6, v0.20 DK20 x3, A4 EMA21 trail once up 1 unit DKA4 x3, D2 scale-in entry D2 x2, C2 adverse-speed cut DKC2 x2, F2 volatility regime F2 x1, v0.3 DK3MAIN x1, E2 no same-direction re-entry 15 min aft E2 x1 | 56,745 (+414%) | -151,092 / -271,110 | -60,375 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | BASE x6, D2 scale-in entry D2 x3, R1 W3 v0.7 guard at 50% keeping 50% DKRW3 x2, E1 continuation re-entry after a ratchet E1 x1, v0.8 DK8 x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, F2 volatility regime F2 x1, R1 K1 loss side + ratchet, no target DKRK1 x1, v0.5 bank half, run half DK5 x1, R1 K4 loss side + v0.12 DKRK4 x1, R1 PE v0.3 loss side alone DKRPE x1 | 13,272 (-96%) | -306,022 / -235,109 | -91,802 / -67,508 | no / no / no |
| MF5 | key g75a70 (single-key set) | R1 W1 v0.12 arm at 0.5 unit DKRW1 x5, BASE x4, v0.4-ceiling DK4REF x3, R1 W2 v0.12 arm at 2 units DKRW2 x2, v0.2.2 DK22MAIN x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, v0.7 bracket + near-target guard DK7 x1, C2 adverse-speed cut DKC2 x1, v0.8 DK8 x1 | 162,478 (-33%) | -94,721 / -120,551 | -35,814 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 1,747,110 / 2,245,883 (-22%), max DD -205,381 / -156,331, worst week -131,484 / -106,414, weekly st.dev. 49,398 / 48,973; units where the walked mix is smoother 6, DD no deeper 5, income no lower 9, of 19.

## NY AM, keep >= 90% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x2, D2 scale-in entry D2 x2, v0.10 DK10 x1, v0.18 DK18 x1 | 801,658 (-16%) | -158,913 / -127,894 | -50,126 / -60,555 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.20 DK20 x2, F2 volatility regime F2 x1, v0.14 DK14 x1, A2 structure stop at entry DKA2 x1, R1 W1 v0.12 arm at 0.5 unit DKRW1 x1 | -108,428 (-67%) | -235,964 / -253,019 | -60,300 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | v0.20 DK20 x2, BASE x1, v0.7 bracket + near-target guard DK7 x1, v0.5 bank half, run half DK5 x1, D2 scale-in entry D2 x1 | -42,781 (-122%) | -321,702 / -235,109 | -54,481 / -67,508 | no (smooth) / no (smooth) / no (smooth) |
| MF5 | key g75a70 (single-key set) | v0.4-ceiling DK4REF x2, A1 volatility stop at entry DKA1 x2, R1 W2 v0.12 arm at 2 units DKRW2 x1, R1 W1 v0.12 arm at 0.5 unit DKRW1 x1 | 52,921 (-75%) | -94,072 / -120,551 | -45,470 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 1,132,992 / 1,726,899 (-34%), max DD -208,516 / -156,331, worst week -66,990 / -106,414, weekly st.dev. 47,559 / 52,101; units where the walked mix is smoother 2, DD no deeper 0, income no lower 1, of 6.

## NY AM, keep >= 90% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x6, R1 K4 loss side + v0.12 DKRK4 x4, v0.18 DK18 x3, v0.12 DK12 x2, A4 EMA21 trail once up 1 unit DKA4 x1, v0.18b DK18B x1, v0.4-ceiling DK4REF x1, BASE x1 | 847,960 (-22%) | -149,751 / -127,894 | -48,613 / -65,594 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.2.2 DK22MAIN x6, v0.20 DK20 x3, A4 EMA21 trail once up 1 unit DKA4 x3, C2 adverse-speed cut DKC2 x2, D2 scale-in entry D2 x1, A5 parabolic-SAR trail DKA5 x1, R1 W2 v0.12 arm at 2 units DKRW2 x1, v0.3 DK3MAIN x1, E2 no same-direction re-entry 15 min aft E2 x1 | 31,975 (+277%) | -182,355 / -271,110 | -60,375 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | BASE x6, D2 scale-in entry D2 x3, R1 W3 v0.7 guard at 50% keeping 50% DKRW3 x2, E1 continuation re-entry after a ratchet E1 x1, v0.8 DK8 x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, F2 volatility regime F2 x1, R1 K1 loss side + ratchet, no target DKRK1 x1, v0.5 bank half, run half DK5 x1, R1 K4 loss side + v0.12 DKRK4 x1, R1 PE v0.3 loss side alone DKRPE x1 | 13,272 (-96%) | -306,022 / -235,109 | -91,802 / -67,508 | no / no / no |
| MF5 | key g75a70 (single-key set) | R1 W1 v0.12 arm at 0.5 unit DKRW1 x5, BASE x4, v0.4-ceiling DK4REF x2, R1 W2 v0.12 arm at 2 units DKRW2 x2, R1 W7 v0.14 first segment = first third  DKRW7 x1, v0.2.2 DK22MAIN x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, v0.7 bracket + near-target guard DK7 x1, C2 adverse-speed cut DKC2 x1, v0.8 DK8 x1 | 139,627 (-43%) | -94,721 / -120,551 | -35,814 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 1,651,060 / 2,245,883 (-26%), max DD -205,381 / -156,331, worst week -96,612 / -106,414, weekly st.dev. 48,045 / 48,973; units where the walked mix is smoother 5, DD no deeper 6, income no lower 8, of 19.

## NY AM, keep >= 75% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x2, D2 scale-in entry D2 x2, v0.10 DK10 x1, v0.18 DK18 x1 | 801,658 (-16%) | -158,913 / -127,894 | -50,126 / -60,555 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.20 DK20 x2, F2 volatility regime F2 x1, v0.14 DK14 x1, A2 structure stop at entry DKA2 x1, R1 W1 v0.12 arm at 0.5 unit DKRW1 x1 | -108,428 (-67%) | -235,964 / -253,019 | -60,300 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | v0.20 DK20 x2, BASE x1, C2 adverse-speed cut DKC2 x1, v0.5 bank half, run half DK5 x1, D2 scale-in entry D2 x1 | 44,477 (-77%) | -234,445 / -235,109 | -54,481 / -67,508 | no (smooth) / no (smooth) / no (smooth) |
| MF5 | key g75a70 (single-key set) | v0.4-ceiling DK4REF x2, R1 W1 v0.12 arm at 0.5 unit DKRW1 x2, v0.12 DK12 x1, R1 W2 v0.12 arm at 2 units DKRW2 x1 | 68,008 (-68%) | -100,634 / -120,551 | -38,249 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 1,235,336 / 1,726,899 (-28%), max DD -126,662 / -156,331, worst week -57,442 / -106,414, weekly st.dev. 46,740 / 52,101; units where the walked mix is smoother 3, DD no deeper 1, income no lower 2, of 6.

## NY AM, keep >= 75% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x7, R1 K4 loss side + v0.12 DKRK4 x4, v0.18 DK18 x3, v0.3 DK3MAIN x1, A4 EMA21 trail once up 1 unit DKA4 x1, v0.10 DK10 x1, v0.4-ceiling DK4REF x1, BASE x1 | 904,909 (-17%) | -149,751 / -127,894 | -51,543 / -65,594 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.2.2 DK22MAIN x6, v0.20 DK20 x3, A4 EMA21 trail once up 1 unit DKA4 x3, D2 scale-in entry D2 x2, C2 adverse-speed cut DKC2 x2, F2 volatility regime F2 x1, v0.3 DK3MAIN x1, E2 no same-direction re-entry 15 min aft E2 x1 | 56,745 (+414%) | -151,092 / -271,110 | -60,375 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | BASE x6, D2 scale-in entry D2 x3, R1 W3 v0.7 guard at 50% keeping 50% DKRW3 x2, E1 continuation re-entry after a ratchet E1 x1, v0.8 DK8 x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, F2 volatility regime F2 x1, R1 K1 loss side + ratchet, no target DKRK1 x1, v0.5 bank half, run half DK5 x1, R1 K4 loss side + v0.12 DKRK4 x1, C1 halve-and-hold DKC1 x1 | 4,762 (-98%) | -306,022 / -235,109 | -91,802 / -67,508 | no / no / no |
| MF5 | key g75a70 (single-key set) | R1 W1 v0.12 arm at 0.5 unit DKRW1 x6, BASE x4, v0.4-ceiling DK4REF x2, R1 W2 v0.12 arm at 2 units DKRW2 x2, R1 W3 v0.7 guard at 50% keeping 50% DKRW3 x1, v0.2.2 DK22MAIN x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, v0.7 bracket + near-target guard DK7 x1, C2 adverse-speed cut DKC2 x1 | 139,639 (-43%) | -94,721 / -120,551 | -35,814 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 1,724,281 / 2,245,883 (-23%), max DD -205,381 / -156,331, worst week -132,244 / -106,414, weekly st.dev. 49,225 / 48,973; units where the walked mix is smoother 6, DD no deeper 5, income no lower 9, of 19.

IN-SAMPLE (whole window, 85%) pick per book, labelled in-sample: MF1: v0.18 DK18; MF2: v0.20 DK20; MF4: v0.20 DK20; MF5: v0.19 DK19

# Asia: window 202309-202610 (37 months); BASE per book: MF1 = BRACKET (no single-key set: build key not built as a single-book row); MF2 = BRACKET (no single-key set: build key not built as a single-book row); MF3 = key tr100 (single-key set)

## Asia, keep >= 85% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | D2 scale-in entry D2 x5, F1 calendar-aware F1 x4, v0.3 DK3MAIN x1 | 750,777 (-1%) | -101,818 / -111,441 | -51,433 / -50,206 | no / no / no |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x2, E2 no same-direction re-entry 15 min aft E2 x2, F1 calendar-aware F1 x2, A2 structure stop at entry DKA2 x1, A3 chandelier trail DKA3 x1, B2 exhaustion take DKB2 x1, B3 VWAP-band take DKB3 x1 | 249,940 (-31%) | -144,927 / -92,225 | -37,873 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | A3 chandelier trail DKA3 x3, v0.10 DK10 x3, BASE x2, v0.5 bank half, run half DK5 x1, E1 continuation re-entry after a ratchet E1 x1 | 536,008 (-25%) | -164,941 / -94,598 | -53,735 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 599,967 / 893,556 (-33%), max DD -171,194 / -63,287, worst week -60,558 / -39,372, weekly st.dev. 25,328 / 22,437; units where the walked mix is smoother 1, DD no deeper 1, income no lower 2, of 10.

## Asia, keep >= 85% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | D2 scale-in entry D2 x10, F1 calendar-aware F1 x5, E2 no same-direction re-entry 15 min aft E2 x4, A3 chandelier trail DKA3 x3, A2 structure stop at entry DKA2 x2, A1 volatility stop at entry DKA1 x2, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, v0.11 DK11 x1, v0.3 DK3MAIN x1, C1 halve-and-hold DKC1 x1, R1 PA v0.4 part A alone DKRPA x1, C2 adverse-speed cut DKC2 x1 | 611,493 (-21%) | -107,710 / -111,441 | -41,612 / -50,206 | no / no / no |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x8, B3 VWAP-band take DKB3 x7, A3 chandelier trail DKA3 x5, D2 scale-in entry D2 x4, E2 no same-direction re-entry 15 min aft E2 x2, A5 parabolic-SAR trail DKA5 x1, A2 structure stop at entry DKA2 x1, B2 exhaustion take DKB2 x1, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, v0.15 DK15 x1, R1 W7 v0.14 first segment = first third  DKRW7 x1 | 200,772 (-52%) | -176,323 / -92,225 | -27,939 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x8, E2 no same-direction re-entry 15 min aft E2 x5, v0.8 DK8 x5, v0.11 DK11 x4, A3 chandelier trail DKA3 x3, F2 volatility regime F2 x1, v0.2.2 DK22MAIN x1, D2 scale-in entry D2 x1, v0.18 DK18 x1, E1 continuation re-entry after a ratchet E1 x1, A2 structure stop at entry DKA2 x1, F1 calendar-aware F1 x1 | 547,895 (-27%) | -105,015 / -94,598 | -49,322 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 405,748 / 988,380 (-59%), max DD -192,044 / -63,287, worst week -63,251 / -39,372, weekly st.dev. 22,936 / 21,211; units where the walked mix is smoother 11, DD no deeper 16, income no lower 11, of 32.

## Asia, keep >= 90% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | F1 calendar-aware F1 x5, D2 scale-in entry D2 x5 | 763,701 (+1%) | -116,346 / -111,441 | -46,234 / -50,206 | no / no / no |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x2, E2 no same-direction re-entry 15 min aft E2 x2, F1 calendar-aware F1 x2, A2 structure stop at entry DKA2 x1, A3 chandelier trail DKA3 x1, B2 exhaustion take DKB2 x1, B3 VWAP-band take DKB3 x1 | 249,940 (-31%) | -144,927 / -92,225 | -37,873 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x4, A3 chandelier trail DKA3 x2, v0.10 DK10 x2, v0.5 bank half, run half DK5 x1, E1 continuation re-entry after a ratchet E1 x1 | 555,935 (-22%) | -164,941 / -94,598 | -53,735 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 632,819 / 893,556 (-29%), max DD -152,882 / -63,287, worst week -60,558 / -39,372, weekly st.dev. 24,706 / 22,437; units where the walked mix is smoother 0, DD no deeper 2, income no lower 3, of 10.

## Asia, keep >= 90% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | D2 scale-in entry D2 x11, F1 calendar-aware F1 x6, E2 no same-direction re-entry 15 min aft E2 x4, A3 chandelier trail DKA3 x3, A2 structure stop at entry DKA2 x2, A1 volatility stop at entry DKA1 x2, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, v0.3 DK3MAIN x1, C1 halve-and-hold DKC1 x1, R1 PA v0.4 part A alone DKRPA x1 | 672,597 (-13%) | -107,710 / -111,441 | -41,612 / -50,206 | no / no / no |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x9, B3 VWAP-band take DKB3 x7, A3 chandelier trail DKA3 x5, D2 scale-in entry D2 x3, A2 structure stop at entry DKA2 x2, E2 no same-direction re-entry 15 min aft E2 x2, A5 parabolic-SAR trail DKA5 x1, B2 exhaustion take DKB2 x1, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, v0.15 DK15 x1 | 188,047 (-55%) | -176,323 / -92,225 | -27,939 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x9, E2 no same-direction re-entry 15 min aft E2 x5, v0.8 DK8 x5, A3 chandelier trail DKA3 x4, v0.11 DK11 x3, E1 continuation re-entry after a ratchet E1 x2, v0.2.2 DK22MAIN x1, D2 scale-in entry D2 x1, A2 structure stop at entry DKA2 x1, R1 PD v0.4 part D alone DKRPD x1 | 510,944 (-32%) | -102,129 / -94,598 | -49,322 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 417,176 / 988,380 (-58%), max DD -192,044 / -63,287, worst week -63,251 / -39,372, weekly st.dev. 23,724 / 21,211; units where the walked mix is smoother 12, DD no deeper 16, income no lower 11, of 32.

## Asia, keep >= 75% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | D2 scale-in entry D2 x6, C2 adverse-speed cut DKC2 x2, v0.3 DK3MAIN x1, F1 calendar-aware F1 x1 | 573,702 (-24%) | -119,321 / -111,441 | -51,433 / -50,206 | no / no / no |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x2, E2 no same-direction re-entry 15 min aft E2 x2, A2 structure stop at entry DKA2 x1, A3 chandelier trail DKA3 x1, B2 exhaustion take DKB2 x1, B3 VWAP-band take DKB3 x1, F1 calendar-aware F1 x1, D2 scale-in entry D2 x1 | 225,571 (-38%) | -144,927 / -92,225 | -37,873 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | v0.10 DK10 x3, A3 chandelier trail DKA3 x2, BASE x1, v0.5 bank half, run half DK5 x1, D2 scale-in entry D2 x1, E1 continuation re-entry after a ratchet E1 x1, E2 no same-direction re-entry 15 min aft E2 x1 | 340,287 (-52%) | -164,941 / -94,598 | -53,735 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 202,802 / 893,556 (-77%), max DD -189,304 / -63,287, worst week -60,558 / -39,372, weekly st.dev. 25,362 / 22,437; units where the walked mix is smoother 1, DD no deeper 0, income no lower 1, of 10.

## Asia, keep >= 75% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | D2 scale-in entry D2 x8, A2 structure stop at entry DKA2 x5, E2 no same-direction re-entry 15 min aft E2 x4, F1 calendar-aware F1 x4, A3 chandelier trail DKA3 x3, v0.3 DK3MAIN x2, R1 K3 loss side + v0.7 guard DKRK3 x1, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, v0.11 DK11 x1, A1 volatility stop at entry DKA1 x1, C1 halve-and-hold DKC1 x1, R1 PB v0.4 part B alone DKRPB x1 | 482,680 (-37%) | -107,710 / -111,441 | -41,612 / -50,206 | no / no / no |
| MF2 | BRACKET (no single-key set: build key not built as a single- | B3 VWAP-band take DKB3 x8, v0.9 DK9 x7, A3 chandelier trail DKA3 x5, D2 scale-in entry D2 x5, A5 parabolic-SAR trail DKA5 x1, A2 structure stop at entry DKA2 x1, v0.12 DK12 x1, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, v0.8 DK8 x1, E2 no same-direction re-entry 15 min aft E2 x1, R1 W7 v0.14 first segment = first third  DKRW7 x1 | 143,120 (-66%) | -167,786 / -92,225 | -27,939 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x7, v0.8 DK8 x6, E2 no same-direction re-entry 15 min aft E2 x3, A3 chandelier trail DKA3 x3, v0.11 DK11 x3, D2 scale-in entry D2 x2, v0.18 DK18 x2, F2 volatility regime F2 x1, R1 K1 loss side + ratchet, no target DKRK1 x1, A2 structure stop at entry DKA2 x1, R1 PE v0.3 loss side alone DKRPE x1, v0.14 DK14 x1, F1 calendar-aware F1 x1 | 422,498 (-44%) | -118,318 / -94,598 | -49,322 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 93,885 / 988,380 (-91%), max DD -217,172 / -63,287, worst week -63,251 / -39,372, weekly st.dev. 20,409 / 21,211; units where the walked mix is smoother 11, DD no deeper 15, income no lower 9, of 32.

IN-SAMPLE (whole window, 85%) pick per book, labelled in-sample: MF1: F1 calendar-aware F1; MF2: E2 no same-direction re-entry 15 min aft E2; MF3: BASE

# London: window 202309-202610 (37 months); BASE per book: MF1 = BRACKET (no single-key set: London CRUDE live keys LK/TK sit on the bracket); MF3 = key tr50 (single-key set)

## London, keep >= 85% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.11 DK11 x2, v0.14 DK14 x2, v0.4-ceiling DK4REF x2, v0.8 DK8 x1, v0.5 bank half, run half DK5 x1, v0.9 DK9 x1, v0.2.2 DK22MAIN x1 | 111,406 (-64%) | -182,882 / -107,192 | -56,292 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | v0.4-ceiling DK4REF x4, v0.3 DK3MAIN x3, BASE x2, v0.7 bracket + near-target guard DK7 x1 | 4,912 (-92%) | -117,062 / -119,732 | -29,509 / -29,509 | no / no / no |

**London mix walked vs the BUILD mix (same days)**: income 258,909 / 513,913 (-50%), max DD -317,107 / -174,548, worst week -111,917 / -73,689, weekly st.dev. 26,120 / 24,067; units where the walked mix is smoother 2, DD no deeper 4, income no lower 2, of 10.

## London, keep >= 85% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.4-ceiling DK4REF x9, v0.11 DK11 x7, v0.2.2 DK22MAIN x6, v0.8 DK8 x5, v0.9 DK9 x3, v0.3 DK3MAIN x2 | 207,654 (-45%) | -182,286 / -107,192 | -59,243 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | v0.3 DK3MAIN x8, v0.7 bracket + near-target guard DK7 x7, BASE x7, v0.4-ceiling DK4REF x6, v0.5 bank half, run half DK5 x4 | 111,443 (+84%) | -65,756 / -119,732 | -27,395 / -29,509 | no / no / no |

**London mix walked vs the BUILD mix (same days)**: income 483,878 / 606,408 (-20%), max DD -221,976 / -174,548, worst week -87,129 / -73,689, weekly st.dev. 21,834 / 22,732; units where the walked mix is smoother 15, DD no deeper 20, income no lower 16, of 32.

## London, keep >= 90% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.4-ceiling DK4REF x3, v0.11 DK11 x2, v0.14 DK14 x2, v0.5 bank half, run half DK5 x1, v0.9 DK9 x1, v0.2.2 DK22MAIN x1 | 161,687 (-47%) | -132,757 / -107,192 | -52,798 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | v0.4-ceiling DK4REF x4, v0.3 DK3MAIN x3, BASE x2, v0.7 bracket + near-target guard DK7 x1 | 4,912 (-92%) | -117,062 / -119,732 | -29,509 / -29,509 | no / no / no |

**London mix walked vs the BUILD mix (same days)**: income 309,190 / 513,913 (-40%), max DD -266,826 / -174,548, worst week -115,351 / -73,689, weekly st.dev. 25,947 / 24,067; units where the walked mix is smoother 2, DD no deeper 4, income no lower 2, of 10.

## London, keep >= 90% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.11 DK11 x10, v0.4-ceiling DK4REF x7, v0.2.2 DK22MAIN x6, v0.8 DK8 x5, v0.9 DK9 x2, v0.5 bank half, run half DK5 x1, v0.3 DK3MAIN x1 | 183,756 (-52%) | -215,097 / -107,192 | -59,243 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | v0.3 DK3MAIN x8, v0.4-ceiling DK4REF x7, BASE x7, v0.7 bracket + near-target guard DK7 x6, v0.5 bank half, run half DK5 x4 | 112,917 (+86%) | -65,756 / -119,732 | -27,395 / -29,509 | no / no / no |

**London mix walked vs the BUILD mix (same days)**: income 461,454 / 606,408 (-24%), max DD -250,237 / -174,548, worst week -87,129 / -73,689, weekly st.dev. 22,156 / 22,732; units where the walked mix is smoother 13, DD no deeper 18, income no lower 16, of 32.

## London, keep >= 75% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.11 DK11 x2, v0.14 DK14 x2, v0.8 DK8 x2, v0.3 DK3MAIN x1, v0.4-ceiling DK4REF x1, v0.5 bank half, run half DK5 x1, v0.2.2 DK22MAIN x1 | -21,549 (-107%) | -240,138 / -107,192 | -56,292 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | v0.4-ceiling DK4REF x4, v0.3 DK3MAIN x3, BASE x2, v0.7 bracket + near-target guard DK7 x1 | 4,912 (-92%) | -117,062 / -119,732 | -29,509 / -29,509 | no / no / no |

**London mix walked vs the BUILD mix (same days)**: income 125,953 / 513,913 (-75%), max DD -340,247 / -174,548, worst week -111,917 / -73,689, weekly st.dev. 25,226 / 24,067; units where the walked mix is smoother 2, DD no deeper 4, income no lower 2, of 10.

## London, keep >= 75% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.4-ceiling DK4REF x7, v0.8 DK8 x6, v0.2.2 DK22MAIN x6, v0.11 DK11 x5, v0.9 DK9 x4, v0.3 DK3MAIN x3, v0.7 bracket + near-target guard DK7 x1 | 235,446 (-38%) | -160,822 / -107,192 | -59,243 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | v0.3 DK3MAIN x8, v0.7 bracket + near-target guard DK7 x7, BASE x7, v0.4-ceiling DK4REF x6, v0.5 bank half, run half DK5 x4 | 111,443 (+84%) | -65,756 / -119,732 | -27,395 / -29,509 | no / no / no |

**London mix walked vs the BUILD mix (same days)**: income 511,670 / 606,408 (-16%), max DD -224,498 / -174,548, worst week -87,129 / -73,689, weekly st.dev. 21,814 / 22,732; units where the walked mix is smoother 16, DD no deeper 21, income no lower 16, of 32.

IN-SAMPLE (whole window, 85%) pick per book, labelled in-sample: MF1: v0.4-ceiling DK4REF; MF3: v0.4-ceiling DK4REF

# NY PM: window 202410-202610 (24 months); BASE per book: MF2 = key g75a50 (single-key set); MF3 = key g67a70 (single-key set)

## NY PM, keep >= 85% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.4-ceiling DK4REF x2, v0.5 bank half, run half DK5 x1, v0.3 DK3MAIN x1, v0.2.2 DK22MAIN x1, v0.18b DK18B x1 | 78,867 (-21%) | -112,235 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / YES |
| MF3 | key g67a70 (single-key set) | v0.7 bracket + near-target guard DK7 x2, v0.4-ceiling DK4REF x2, v0.20 DK20 x2 | 180,351 (+10%) | -67,280 / -76,633 | -27,293 / -25,278 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 372,243 / 376,160 (-1%), max DD -65,910 / -70,867, worst week -58,230 / -47,044, weekly st.dev. 21,975 / 18,567; units where the walked mix is smoother 1, DD no deeper 1, income no lower 2, of 6.

## NY PM, keep >= 85% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.20 DK20 x6, BASE x4, v0.4-ceiling DK4REF x3, v0.5 bank half, run half DK5 x3, v0.4 ratchet-only DK4MAIN x1, v0.2.2 DK22MAIN x1, v0.19 DK19 x1 | 17,152 (-76%) | -172,994 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | key g67a70 (single-key set) | v0.3 DK3MAIN x5, v0.5 bank half, run half DK5 x3, v0.2.2 DK22MAIN x3, v0.20 DK20 x3, v0.4-ceiling DK4REF x2, BASE x1, v0.19 DK19 x1, v0.18b DK18B x1 | 168,386 (-46%) | -67,698 / -76,633 | -29,739 / -29,132 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 378,582 / 576,809 (-34%), max DD -128,342 / -70,867, worst week -86,294 / -47,044, weekly st.dev. 22,483 / 19,686; units where the walked mix is smoother 4, DD no deeper 8, income no lower 10, of 19.

## NY PM, keep >= 90% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.4-ceiling DK4REF x2, v0.5 bank half, run half DK5 x1, v0.3 DK3MAIN x1, v0.2.2 DK22MAIN x1, v0.18b DK18B x1 | 78,867 (-21%) | -112,235 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / YES |
| MF3 | key g67a70 (single-key set) | v0.7 bracket + near-target guard DK7 x2, v0.4-ceiling DK4REF x2, v0.20 DK20 x2 | 180,351 (+10%) | -67,280 / -76,633 | -27,293 / -25,278 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 372,243 / 376,160 (-1%), max DD -65,910 / -70,867, worst week -58,230 / -47,044, weekly st.dev. 21,975 / 18,567; units where the walked mix is smoother 1, DD no deeper 1, income no lower 2, of 6.

## NY PM, keep >= 90% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.20 DK20 x6, BASE x4, v0.4-ceiling DK4REF x3, v0.5 bank half, run half DK5 x3, v0.4 ratchet-only DK4MAIN x1, v0.2.2 DK22MAIN x1, v0.19 DK19 x1 | 17,152 (-76%) | -172,994 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | key g67a70 (single-key set) | v0.3 DK3MAIN x5, v0.5 bank half, run half DK5 x3, v0.2.2 DK22MAIN x3, v0.20 DK20 x3, v0.4-ceiling DK4REF x2, BASE x1, v0.19 DK19 x1, v0.18b DK18B x1 | 168,386 (-46%) | -67,698 / -76,633 | -29,739 / -29,132 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 378,582 / 576,809 (-34%), max DD -128,342 / -70,867, worst week -86,294 / -47,044, weekly st.dev. 22,483 / 19,686; units where the walked mix is smoother 4, DD no deeper 8, income no lower 10, of 19.

## NY PM, keep >= 75% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.5 bank half, run half DK5 x2, v0.4-ceiling DK4REF x1, v0.3 DK3MAIN x1, v0.2.2 DK22MAIN x1, v0.20 DK20 x1 | 48,538 (-51%) | -117,791 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | key g67a70 (single-key set) | v0.7 bracket + near-target guard DK7 x2, v0.4-ceiling DK4REF x2, v0.20 DK20 x2 | 180,351 (+10%) | -67,280 / -76,633 | -27,293 / -25,278 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 341,914 / 376,160 (-9%), max DD -65,910 / -70,867, worst week -60,135 / -47,044, weekly st.dev. 21,829 / 18,567; units where the walked mix is smoother 1, DD no deeper 1, income no lower 2, of 6.

## NY PM, keep >= 75% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.20 DK20 x6, BASE x3, v0.4-ceiling DK4REF x3, v0.5 bank half, run half DK5 x3, v0.19 DK19 x2, v0.4 ratchet-only DK4MAIN x1, v0.2.2 DK22MAIN x1 | 34,638 (-52%) | -165,198 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | key g67a70 (single-key set) | v0.3 DK3MAIN x5, v0.20 DK20 x5, v0.2.2 DK22MAIN x3, v0.5 bank half, run half DK5 x2, v0.4-ceiling DK4REF x2, BASE x1, v0.19 DK19 x1 | 170,368 (-45%) | -67,698 / -76,633 | -29,739 / -29,132 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 398,050 / 576,809 (-31%), max DD -144,566 / -70,867, worst week -86,294 / -47,044, weekly st.dev. 22,521 / 19,686; units where the walked mix is smoother 4, DD no deeper 8, income no lower 10, of 19.

IN-SAMPLE (whole window, 85%) pick per book, labelled in-sample: MF2: v0.18b DK18B; MF3: v0.5 bank half, run half DK5

## SUMMARY (walked mix vs build mix; 85% level)

| session | mode | walked / build income | max DD walked / build | worst week | units |
|---|---|---|---|---|---|
| NY AM | 12m->quarter | 1,144,394 / 1,726,899 (-34%) | -208,516 / -156,331 | -66,990 / -106,414 | 6 |
| NY AM | 6m->month | 1,747,110 / 2,245,883 (-22%) | -205,381 / -156,331 | -131,484 / -106,414 | 19 |
| Asia | 12m->quarter | 599,967 / 893,556 (-33%) | -171,194 / -63,287 | -60,558 / -39,372 | 10 |
| Asia | 6m->month | 405,748 / 988,380 (-59%) | -192,044 / -63,287 | -63,251 / -39,372 | 32 |
| London | 12m->quarter | 258,909 / 513,913 (-50%) | -317,107 / -174,548 | -111,917 / -73,689 | 10 |
| London | 6m->month | 483,878 / 606,408 (-20%) | -221,976 / -174,548 | -87,129 / -73,689 | 32 |
| NY PM | 12m->quarter | 372,243 / 376,160 (-1%) | -65,910 / -70,867 | -58,230 / -47,044 | 6 |
| NY PM | 6m->month | 378,582 / 576,809 (-34%) | -128,342 / -70,867 | -86,294 / -47,044 | 19 |
