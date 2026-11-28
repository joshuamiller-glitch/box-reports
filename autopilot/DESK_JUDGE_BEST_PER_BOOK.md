# DESK_JUDGE_BEST_PER_BOOK (generated 2026-11-28 19:14Z by code/th_algo/ar_judge.py, REWRITTEN per order 1849Z; research only)

th_algo/ar_judge.py (order 1849Z, REWRITTEN): the walk-forward JUDGE per BOOK on top of the BUILD's give-back keys.
BASE per book = the build's key for that book (SUNDAY_V40C_ROWS.md row C): NY AM FIB g75a30, VALUE g67a70, NODE g67a70, OFI g75a70; NY PM ZN g75a50, YM g67a70; London ZB tr50; Asia VWAPBRK tr100. Base series = the book on its bracket (fix_A) + (single-key set TL3_DX_<S>_<MF>_ls_<code>_M minus the live mix) = the book's key increment. Where no single-key set exists (London CRUDE: bracket with live keys; Asia NR7 tr100_kt and RSI g67a50_kt: _kt sets not built as single rows) the BASE is the book on its BRACKET (fix_A) and the page says so.
The manager designs (alone-bare _A rows) ran ON THE BRACKET, not on top of the key: they are compared AGAINST the key base (income vs the base, max DD, worst week, largest give-back vs the base), not stacked on it; stacked rows (R6_ sets) join when they exist.

RULE: eligible = design keeps >= X% of THAT BOOK's base income over the trailing window (X = 85 headline, 90 and 75 also shown); pick = shallowest trailing max DD among the eligible designs and the base, tie-break smallest largest-give-back; the base is always eligible (so a book keeps its key unless a design is smoother at >= X% of the income).
WALK-FORWARD (a) trailing 12 months -> next quarter, chained; (b) trailing 6 months -> next month, chained. In-sample whole-window pick shown and labelled. Session mix = live mix + sum over books of (chosen - bracket), reference = the BUILD mix = live + sum of (base - bracket) on the same days (a post-hoc additive sum; the exact build mix is in SUNDAY_V40C_ROWS.md).

Designs eligible: FOLD-ACCEPTED designs only (helps in fold A to 2025-03 AND fold B 2025-04 on).

The previous rule (shallowest DD among designs keeping >= 50% of income vs the bare bracket) is retired; its page is superseded (code kept as ar_judge_v1_50pct.py).

# NY AM: window 202410-202610 (24 months); BASE per book: MF1 = key g75a30 (single-key set); MF2 = key g67a70 (single-key set); MF4 = key g67a70 (single-key set); MF5 = key g75a70 (single-key set)

## NY AM, keep >= 85% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x2, v0.10 DK10 x1, v0.12 DK12 x1, v0.18 DK18 x1, v0.18b DK18B x1 | 509,690 (-47%) | -158,913 / -127,894 | -50,126 / -60,555 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.20 DK20 x3, C2 adverse-speed cut DKC2 x1, v0.14 DK14 x1, R1 K4 loss side + v0.12 DKRK4_L0 x1 | -83,989 (-30%) | -222,335 / -253,019 | -55,928 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | v0.20 DK20 x2, BASE x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, C2 adverse-speed cut DKC2 x1, D2 scale-in entry D2 x1 | 41,781 (-78%) | -245,658 / -235,109 | -41,859 / -67,508 | no (smooth) / no (smooth) / no (smooth) |
| MF5 | key g75a70 (single-key set) | v0.4-ceiling DK4REF x2, R1 W2 v0.12 arm at 2 units DKRW2 x2, BASE x1, R1 W1 v0.12 arm at 0.5 unit DKRW1 x1 | 87,464 (-58%) | -92,968 / -120,551 | -38,249 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 984,568 / 1,726,899 (-43%), max DD -182,155 / -156,331, worst week -58,391 / -106,414, weekly st.dev. 45,547 / 52,101; units where the walked mix is smoother 1, DD no deeper 0, income no lower 1, of 6.

## NY AM, keep >= 85% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x7, R1 K4 loss side + v0.12 DKRK4 x4, v0.18 DK18 x4, v0.3 DK3MAIN x1, v0.18b DK18B x1, v0.10 DK10 x1, BASE x1 | 942,270 (-14%) | -135,596 / -127,894 | -51,543 / -65,594 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.20 DK20 x6, C2 adverse-speed cut DKC2 x5, D2 scale-in entry D2 x2, R1 K4 loss side + v0.12 DKRK4_L0 x2, v0.3 DK3MAIN x1, v0.14 DK14 x1, R1 K4 loss side + v0.12 DKRK4 x1, C1 halve-and-hold DKC1 x1 | -41,602 (-131%) | -183,996 / -271,110 | -47,163 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | BASE x7, D2 scale-in entry D2 x4, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x3, E2 no same-direction re-entry 15 min aft E2 x2, C2 adverse-speed cut DKC2 x1, R1 K4 loss side + v0.12 DKRK4 x1, R1 PE v0.3 loss side alone DKRPE x1 | 250,629 (-19%) | -137,220 / -235,109 | -38,016 / -67,508 | no (smooth) / YES / YES |
| MF5 | key g75a70 (single-key set) | R1 W1 v0.12 arm at 0.5 unit DKRW1 x6, v0.4-ceiling DK4REF x4, BASE x4, R1 W2 v0.12 arm at 2 units DKRW2 x2, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, v0.7 bracket + near-target guard DK7 x1, R1 K3 loss side + v0.7 guard DKRK3 x1 | 254,548 (+5%) | -88,117 / -120,551 | -32,824 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 2,024,071 / 2,245,883 (-10%), max DD -161,620 / -156,331, worst week -55,924 / -106,414, weekly st.dev. 42,867 / 48,973; units where the walked mix is smoother 8, DD no deeper 6, income no lower 8, of 19.

## NY AM, keep >= 90% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x2, v0.10 DK10 x1, v0.12 DK12 x1, v0.18 DK18 x1, v0.18b DK18B x1 | 509,690 (-47%) | -158,913 / -127,894 | -50,126 / -60,555 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.20 DK20 x3, C2 adverse-speed cut DKC2 x1, v0.14 DK14 x1, R1 K4 loss side + v0.12 DKRK4_L0 x1 | -83,989 (-30%) | -222,335 / -253,019 | -55,928 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | v0.20 DK20 x2, BASE x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, C2 adverse-speed cut DKC2 x1, D2 scale-in entry D2 x1 | 41,781 (-78%) | -245,658 / -235,109 | -41,859 / -67,508 | no (smooth) / no (smooth) / no (smooth) |
| MF5 | key g75a70 (single-key set) | v0.4-ceiling DK4REF x2, BASE x2, R1 W2 v0.12 arm at 2 units DKRW2 x1, R1 W1 v0.12 arm at 0.5 unit DKRW1 x1 | 95,876 (-54%) | -101,398 / -120,551 | -50,444 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 992,979 / 1,726,899 (-42%), max DD -182,155 / -156,331, worst week -58,880 / -106,414, weekly st.dev. 45,830 / 52,101; units where the walked mix is smoother 1, DD no deeper 0, income no lower 1, of 6.

## NY AM, keep >= 90% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x6, R1 K4 loss side + v0.12 DKRK4 x4, v0.18 DK18 x4, v0.12 DK12 x2, v0.18b DK18B x1, v0.10 DK10 x1, BASE x1 | 893,841 (-18%) | -135,596 / -127,894 | -48,613 / -65,594 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.20 DK20 x7, C2 adverse-speed cut DKC2 x5, R1 K4 loss side + v0.12 DKRK4_L0 x2, D2 scale-in entry D2 x1, v0.3 DK3MAIN x1, v0.14 DK14 x1, R1 K4 loss side + v0.12 DKRK4 x1, C1 halve-and-hold DKC1 x1 | -37,757 (-109%) | -183,996 / -271,110 | -47,163 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | BASE x7, D2 scale-in entry D2 x4, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x3, E2 no same-direction re-entry 15 min aft E2 x2, C2 adverse-speed cut DKC2 x1, R1 K4 loss side + v0.12 DKRK4 x1, R1 PE v0.3 loss side alone DKRPE x1 | 250,629 (-19%) | -137,220 / -235,109 | -38,016 / -67,508 | no (smooth) / YES / YES |
| MF5 | key g75a70 (single-key set) | R1 W1 v0.12 arm at 0.5 unit DKRW1 x6, BASE x4, v0.4-ceiling DK4REF x3, R1 W2 v0.12 arm at 2 units DKRW2 x2, R1 W7 v0.14 first segment = first third  DKRW7 x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, v0.7 bracket + near-target guard DK7 x1, R1 K3 loss side + v0.7 guard DKRK3 x1 | 231,697 (-5%) | -88,117 / -120,551 | -32,824 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 1,956,636 / 2,245,883 (-13%), max DD -161,620 / -156,331, worst week -55,924 / -106,414, weekly st.dev. 41,009 / 48,973; units where the walked mix is smoother 9, DD no deeper 7, income no lower 8, of 19.

## NY AM, keep >= 75% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x2, v0.10 DK10 x1, v0.12 DK12 x1, v0.18 DK18 x1, v0.18b DK18B x1 | 509,690 (-47%) | -158,913 / -127,894 | -50,126 / -60,555 | no / no / no |
| MF2 | key g67a70 (single-key set) | v0.20 DK20 x3, C2 adverse-speed cut DKC2 x1, v0.14 DK14 x1, R1 K4 loss side + v0.12 DKRK4_L0 x1 | -83,989 (-30%) | -222,335 / -253,019 | -55,928 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | v0.20 DK20 x2, C2 adverse-speed cut DKC2 x2, BASE x1, D2 scale-in entry D2 x1 | 67,691 (-65%) | -219,748 / -235,109 | -41,859 / -67,508 | no (smooth) / no (smooth) / no (smooth) |
| MF5 | key g75a70 (single-key set) | v0.4-ceiling DK4REF x2, R1 W1 v0.12 arm at 0.5 unit DKRW1 x2, v0.12 DK12 x1, R1 W2 v0.12 arm at 2 units DKRW2 x1 | 68,008 (-68%) | -100,634 / -120,551 | -38,249 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 991,022 / 1,726,899 (-43%), max DD -133,740 / -156,331, worst week -48,061 / -106,414, weekly st.dev. 44,023 / 52,101; units where the walked mix is smoother 1, DD no deeper 1, income no lower 2, of 6.

## NY AM, keep >= 75% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | key g75a30 (single-key set) | R1 PA v0.4 part A alone DKRPA x7, R1 K4 loss side + v0.12 DKRK4 x4, v0.18 DK18 x4, v0.10 DK10 x2, v0.3 DK3MAIN x1, BASE x1 | 950,791 (-13%) | -135,596 / -127,894 | -51,543 / -65,594 | no / no / no |
| MF2 | key g67a70 (single-key set) | C2 adverse-speed cut DKC2 x5, v0.20 DK20 x5, D2 scale-in entry D2 x2, C1 halve-and-hold DKC1 x2, R1 K4 loss side + v0.12 DKRK4_L0 x2, v0.3 DK3MAIN x1, v0.14 DK14 x1, R1 K4 loss side + v0.12 DKRK4 x1 | -38,519 (-113%) | -180,913 / -271,110 | -47,163 / -80,391 | no / no / no |
| MF4 | key g67a70 (single-key set) | BASE x7, D2 scale-in entry D2 x4, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x3, E2 no same-direction re-entry 15 min aft E2 x2, C2 adverse-speed cut DKC2 x1, R1 K4 loss side + v0.12 DKRK4 x1, C1 halve-and-hold DKC1 x1 | 242,119 (-22%) | -137,220 / -235,109 | -38,016 / -67,508 | no (smooth) / no (smooth) / YES |
| MF5 | key g75a70 (single-key set) | R1 W1 v0.12 arm at 0.5 unit DKRW1 x7, BASE x4, v0.4-ceiling DK4REF x3, R1 W2 v0.12 arm at 2 units DKRW2 x2, R1 W3 v0.7 guard at 50% keeping 50% DKRW3 x1, R1 W4 v0.7 guard at 70% keeping two thir DKRW4 x1, v0.7 bracket + near-target guard DK7 x1 | 235,190 (-3%) | -88,117 / -120,551 | -32,824 / -50,444 | no / no / no |

**NY AM mix walked vs the BUILD mix (same days)**: income 2,007,806 / 2,245,883 (-11%), max DD -161,620 / -156,331, worst week -60,581 / -106,414, weekly st.dev. 43,277 / 48,973; units where the walked mix is smoother 8, DD no deeper 5, income no lower 8, of 19.

IN-SAMPLE (whole window, 85%) pick per book, labelled in-sample: MF1: v0.18 DK18; MF2: v0.20 DK20; MF4: v0.20 DK20; MF5: v0.19 DK19

# Asia: window 202309-202610 (37 months); BASE per book: MF1 = BRACKET (no single-key set: build key not built as a single-book row); MF2 = BRACKET (no single-key set: build key not built as a single-book row); MF3 = key tr100 (single-key set)

## Asia, keep >= 85% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | BASE x9, v0.3 DK3MAIN x1 | 722,339 (-4%) | -101,818 / -111,441 | -51,433 / -50,206 | YES / YES / YES |
| MF2 | BRACKET (no single-key set: build key not built as a single- | BASE x4, v0.9 DK9 x3, B2 exhaustion take DKB2 x2, C1 halve-and-hold DKC1 x1 | 256,196 (-30%) | -145,837 / -92,225 | -30,707 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x6, R1 PB v0.4 part B alone DKRPB x2, F2 volatility regime F2 x1, v0.17 DK17 x1 | 595,303 (-16%) | -110,350 / -94,598 | -51,694 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 637,080 / 893,556 (-29%), max DD -99,157 / -63,287, worst week -59,905 / -39,372, weekly st.dev. 22,546 / 22,437; units where the walked mix is smoother 5, DD no deeper 4, income no lower 3, of 10.

## Asia, keep >= 85% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | BASE x23, v0.3 DK3MAIN x4, C1 halve-and-hold DKC1 x2, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, v0.11 DK11 x1, R1 PA v0.4 part A alone DKRPA x1 | 550,200 (-29%) | -136,451 / -111,441 | -50,206 / -50,206 | no (smooth) / no (smooth) / YES |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x17, D2 scale-in entry D2 x5, BASE x3, B2 exhaustion take DKB2 x2, R1 K2 loss side + ratchet, target ceilin DKRK2 x2, R1 K3 loss side + v0.7 guard DKRK3 x1, v0.4-ceiling DK4REF x1, R1 W7 v0.14 first segment = first third  DKRW7 x1 | 258,810 (-38%) | -146,923 / -92,225 | -25,749 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x10, E2 no same-direction re-entry 15 min aft E2 x6, R1 PB v0.4 part B alone DKRPB x5, v0.11 DK11 x4, C1 halve-and-hold DKC1 x2, R1 PD v0.4 part D alone DKRPD x2, F2 volatility regime F2 x1, v0.13 DK13 x1, v0.18 DK18 x1 | 565,093 (-25%) | -116,135 / -94,598 | -51,694 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 419,689 / 988,380 (-58%), max DD -156,670 / -63,287, worst week -59,905 / -39,372, weekly st.dev. 20,309 / 21,211; units where the walked mix is smoother 10, DD no deeper 15, income no lower 8, of 32.

## Asia, keep >= 90% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | BASE x10 | 755,426 (+0%) | -111,441 / -111,441 | -50,206 / -50,206 | YES / YES / YES |
| MF2 | BRACKET (no single-key set: build key not built as a single- | BASE x4, v0.9 DK9 x3, B2 exhaustion take DKB2 x2, C1 halve-and-hold DKC1 x1 | 256,196 (-30%) | -145,837 / -92,225 | -30,707 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x7, F2 volatility regime F2 x1, R1 PB v0.4 part B alone DKRPB x1, v0.17 DK17 x1 | 613,618 (-14%) | -110,350 / -94,598 | -49,322 / -49,322 | no (smooth) / YES / YES |

**Asia mix walked vs the BUILD mix (same days)**: income 688,482 / 893,556 (-23%), max DD -82,042 / -63,287, worst week -37,127 / -39,372, weekly st.dev. 21,373 / 22,437; units where the walked mix is smoother 7, DD no deeper 5, income no lower 6, of 10.

## Asia, keep >= 90% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | BASE x25, v0.3 DK3MAIN x3, C1 halve-and-hold DKC1 x2, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, R1 PA v0.4 part A alone DKRPA x1 | 617,455 (-20%) | -136,451 / -111,441 | -50,206 / -50,206 | no (smooth) / YES / YES |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x18, BASE x4, D2 scale-in entry D2 x4, B2 exhaustion take DKB2 x2, R1 K2 loss side + ratchet, target ceilin DKRK2 x2, v0.7 bracket + near-target guard DK7 x1, v0.4-ceiling DK4REF x1 | 237,513 (-43%) | -157,988 / -92,225 | -25,749 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x14, E2 no same-direction re-entry 15 min aft E2 x6, R1 PB v0.4 part B alone DKRPB x5, v0.11 DK11 x3, C1 halve-and-hold DKC1 x2, v0.17 DK17 x1, R1 PD v0.4 part D alone DKRPD x1 | 617,024 (-18%) | -84,154 / -94,598 | -51,694 / -49,322 | no (smooth) / YES / YES |

**Asia mix walked vs the BUILD mix (same days)**: income 517,579 / 988,380 (-48%), max DD -162,751 / -63,287, worst week -59,905 / -39,372, weekly st.dev. 21,880 / 21,211; units where the walked mix is smoother 12, DD no deeper 15, income no lower 10, of 32.

## Asia, keep >= 75% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | BASE x8, v0.3 DK3MAIN x2 | 616,535 (-18%) | -101,818 / -111,441 | -51,433 / -50,206 | no (smooth) / YES / YES |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x3, BASE x3, D2 scale-in entry D2 x2, B2 exhaustion take DKB2 x2 | 223,714 (-39%) | -153,950 / -92,225 | -30,707 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x4, R1 PC v0.4 part C alone DKRPC x2, C1 halve-and-hold DKC1 x1, R1 PB v0.4 part B alone DKRPB x1, v0.17 DK17 x1, E2 no same-direction re-entry 15 min aft E2 x1 | 536,351 (-25%) | -97,004 / -94,598 | -51,694 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 439,841 / 893,556 (-51%), max DD -116,446 / -63,287, worst week -59,905 / -39,372, weekly st.dev. 23,019 / 22,437; units where the walked mix is smoother 2, DD no deeper 2, income no lower 1, of 10.

## Asia, keep >= 75% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: build key not built as a single- | BASE x19, v0.3 DK3MAIN x5, C1 halve-and-hold DKC1 x4, R1 K3 loss side + v0.7 guard DKRK3 x1, R1 K2 loss side + ratchet, target ceilin DKRK2 x1, v0.11 DK11 x1, R1 PB v0.4 part B alone DKRPB x1 | 513,577 (-33%) | -101,818 / -111,441 | -51,433 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF2 | BRACKET (no single-key set: build key not built as a single- | v0.9 DK9 x16, D2 scale-in entry D2 x6, BASE x3, R1 K2 loss side + ratchet, target ceilin DKRK2 x2, B2 exhaustion take DKB2 x2, R1 K3 loss side + v0.7 guard DKRK3 x1, v0.12 DK12 x1, R1 W7 v0.14 first segment = first third  DKRW7 x1 | 191,030 (-54%) | -148,514 / -92,225 | -25,749 / -30,707 | no / no / no |
| MF3 | key tr100 (single-key set) | BASE x9, E2 no same-direction re-entry 15 min aft E2 x6, R1 PB v0.4 part B alone DKRPB x5, v0.11 DK11 x4, F2 volatility regime F2 x2, C1 halve-and-hold DKC1 x2, v0.18 DK18 x2, R1 PE v0.3 loss side alone DKRPE x1, R1 PD v0.4 part D alone DKRPD x1 | 478,570 (-37%) | -118,318 / -94,598 | -51,694 / -49,322 | no / no / no |

**Asia mix walked vs the BUILD mix (same days)**: income 228,763 / 988,380 (-77%), max DD -219,023 / -63,287, worst week -59,905 / -39,372, weekly st.dev. 19,653 / 21,211; units where the walked mix is smoother 9, DD no deeper 16, income no lower 6, of 32.

IN-SAMPLE (whole window, 85%) pick per book, labelled in-sample: MF1: BASE; MF2: BASE; MF3: BASE

# London: window 202309-202610 (37 months); BASE per book: MF1 = BRACKET (no single-key set: London CRUDE live keys LK/TK sit on the bracket); MF3 = key tr50 (single-key set)

## London, keep >= 85% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.4-ceiling DK4REF x5, BASE x3, v0.14 DK14 x2 | 259,534 (-15%) | -132,757 / -107,192 | -52,798 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | BASE x5, v0.3 DK3MAIN x5 | 7,866 (-88%) | -105,021 / -119,732 | -29,509 / -29,509 | no (smooth) / no (smooth) / no (smooth) |

**London mix walked vs the BUILD mix (same days)**: income 409,990 / 513,913 (-20%), max DD -206,397 / -174,548, worst week -74,705 / -73,689, weekly st.dev. 24,447 / 24,067; units where the walked mix is smoother 1, DD no deeper 5, income no lower 4, of 10.

## London, keep >= 85% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.4-ceiling DK4REF x11, BASE x10, v0.3 DK3MAIN x8, v0.14 DK14 x2, v0.12 DK12 x1 | 291,705 (-23%) | -117,141 / -107,192 | -52,798 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | BASE x18, v0.3 DK3MAIN x14 | 16,464 (-73%) | -108,597 / -119,732 | -29,509 / -29,509 | no (smooth) / no (smooth) / no (smooth) |

**London mix walked vs the BUILD mix (same days)**: income 472,949 / 606,408 (-22%), max DD -192,186 / -174,548, worst week -73,689 / -73,689, weekly st.dev. 21,661 / 22,732; units where the walked mix is smoother 20, DD no deeper 24, income no lower 18, of 32.

## London, keep >= 90% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.4-ceiling DK4REF x5, BASE x3, v0.14 DK14 x2 | 259,534 (-15%) | -132,757 / -107,192 | -52,798 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | BASE x5, v0.3 DK3MAIN x5 | 7,866 (-88%) | -105,021 / -119,732 | -29,509 / -29,509 | no (smooth) / no (smooth) / no (smooth) |

**London mix walked vs the BUILD mix (same days)**: income 409,990 / 513,913 (-20%), max DD -206,397 / -174,548, worst week -74,705 / -73,689, weekly st.dev. 24,447 / 24,067; units where the walked mix is smoother 1, DD no deeper 5, income no lower 4, of 10.

## London, keep >= 90% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | BASE x13, v0.4-ceiling DK4REF x9, v0.3 DK3MAIN x6, v0.14 DK14 x3, v0.12 DK12 x1 | 281,347 (-26%) | -142,324 / -107,192 | -52,798 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | BASE x18, v0.3 DK3MAIN x14 | 16,464 (-73%) | -108,597 / -119,732 | -29,509 / -29,509 | no (smooth) / no (smooth) / no (smooth) |

**London mix walked vs the BUILD mix (same days)**: income 462,592 / 606,408 (-24%), max DD -211,458 / -174,548, worst week -73,689 / -73,689, weekly st.dev. 21,954 / 22,732; units where the walked mix is smoother 20, DD no deeper 22, income no lower 18, of 32.

## London, keep >= 75% of the book's base income, WALKED-FORWARD 12m->quarter (10 quarters walked, 202407-202610 (27 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | BASE x3, v0.14 DK14 x2, v0.3 DK3MAIN x2, v0.4-ceiling DK4REF x2, v0.12 DK12 x1 | 159,638 (-48%) | -243,059 / -107,192 | -52,798 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | BASE x5, v0.3 DK3MAIN x5 | 7,866 (-88%) | -105,021 / -119,732 | -29,509 / -29,509 | no (smooth) / no (smooth) / no (smooth) |

**London mix walked vs the BUILD mix (same days)**: income 310,094 / 513,913 (-40%), max DD -279,533 / -174,548, worst week -90,030 / -73,689, weekly st.dev. 24,945 / 24,067; units where the walked mix is smoother 2, DD no deeper 4, income no lower 3, of 10.

## London, keep >= 75% of the book's base income, WALKED-FORWARD 6m->month (32 months walked, 202402-202610 (32 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF1 | BRACKET (no single-key set: London CRUDE live keys LK/TK sit | v0.4-ceiling DK4REF x10, BASE x9, v0.3 DK3MAIN x9, v0.14 DK14 x3, v0.7 bracket + near-target guard DK7 x1 | 289,046 (-24%) | -115,596 / -107,192 | -52,798 / -52,798 | no / no / no |
| MF3 | key tr50 (single-key set) | BASE x18, v0.3 DK3MAIN x14 | 16,464 (-73%) | -108,597 / -119,732 | -29,509 / -29,509 | no (smooth) / no (smooth) / no (smooth) |

**London mix walked vs the BUILD mix (same days)**: income 470,291 / 606,408 (-22%), max DD -187,484 / -174,548, worst week -68,986 / -73,689, weekly st.dev. 21,600 / 22,732; units where the walked mix is smoother 19, DD no deeper 23, income no lower 18, of 32.

IN-SAMPLE (whole window, 85%) pick per book, labelled in-sample: MF1: v0.4-ceiling DK4REF; MF3: BASE

# NY PM: window 202410-202610 (24 months); BASE per book: MF2 = key g75a50 (single-key set); MF3 = key g67a70 (single-key set)

## NY PM, keep >= 85% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.4-ceiling DK4REF x2, v0.2.2 DK22MAIN x2, v0.5 bank half, run half DK5 x1, v0.19 DK19 x1 | 86,985 (-13%) | -96,947 / -155,460 | -41,926 / -45,601 | no (smooth) / YES / YES |
| MF3 | key g67a70 (single-key set) | v0.7 bracket + near-target guard DK7 x2, v0.4-ceiling DK4REF x2, v0.20 DK20 x2 | 180,351 (+10%) | -67,280 / -76,633 | -27,293 / -25,278 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 380,360 / 376,160 (+1%), max DD -65,910 / -70,867, worst week -58,230 / -47,044, weekly st.dev. 22,046 / 18,567; units where the walked mix is smoother 0, DD no deeper 1, income no lower 3, of 6.

## NY PM, keep >= 85% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.20 DK20 x6, BASE x4, v0.5 bank half, run half DK5 x4, v0.4-ceiling DK4REF x3, v0.2.2 DK22MAIN x1, v0.19 DK19 x1 | 17,957 (-75%) | -172,189 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | key g67a70 (single-key set) | v0.4-ceiling DK4REF x8, v0.3 DK3MAIN x5, v0.20 DK20 x5, BASE x1 | 241,278 (-23%) | -72,893 / -76,633 | -29,739 / -29,132 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 452,279 / 576,809 (-22%), max DD -127,537 / -70,867, worst week -86,294 / -47,044, weekly st.dev. 22,442 / 19,686; units where the walked mix is smoother 6, DD no deeper 10, income no lower 9, of 19.

## NY PM, keep >= 90% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.4-ceiling DK4REF x2, v0.2.2 DK22MAIN x2, v0.5 bank half, run half DK5 x1, v0.19 DK19 x1 | 86,985 (-13%) | -96,947 / -155,460 | -41,926 / -45,601 | no (smooth) / YES / YES |
| MF3 | key g67a70 (single-key set) | v0.7 bracket + near-target guard DK7 x2, v0.4-ceiling DK4REF x2, v0.20 DK20 x2 | 180,351 (+10%) | -67,280 / -76,633 | -27,293 / -25,278 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 380,360 / 376,160 (+1%), max DD -65,910 / -70,867, worst week -58,230 / -47,044, weekly st.dev. 22,046 / 18,567; units where the walked mix is smoother 0, DD no deeper 1, income no lower 3, of 6.

## NY PM, keep >= 90% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.20 DK20 x6, BASE x4, v0.5 bank half, run half DK5 x4, v0.4-ceiling DK4REF x3, v0.2.2 DK22MAIN x1, v0.19 DK19 x1 | 17,957 (-75%) | -172,189 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | key g67a70 (single-key set) | v0.4-ceiling DK4REF x8, v0.3 DK3MAIN x5, v0.20 DK20 x5, BASE x1 | 241,278 (-23%) | -72,893 / -76,633 | -29,739 / -29,132 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 452,279 / 576,809 (-22%), max DD -127,537 / -70,867, worst week -86,294 / -47,044, weekly st.dev. 22,442 / 19,686; units where the walked mix is smoother 6, DD no deeper 10, income no lower 9, of 19.

## NY PM, keep >= 75% of the book's base income, WALKED-FORWARD 12m->quarter (6 quarters walked, 202507-202610 (15 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.5 bank half, run half DK5 x2, v0.2.2 DK22MAIN x2, v0.4-ceiling DK4REF x1, v0.20 DK20 x1 | 63,827 (-36%) | -102,503 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | key g67a70 (single-key set) | v0.7 bracket + near-target guard DK7 x2, v0.4-ceiling DK4REF x2, v0.20 DK20 x2 | 180,351 (+10%) | -67,280 / -76,633 | -27,293 / -25,278 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 357,202 / 376,160 (-5%), max DD -65,910 / -70,867, worst week -60,135 / -47,044, weekly st.dev. 22,089 / 18,567; units where the walked mix is smoother 0, DD no deeper 1, income no lower 3, of 6.

## NY PM, keep >= 75% of the book's base income, WALKED-FORWARD 6m->month (19 months walked, 202503-202610 (19 months))

| book | base | picks (how often) | walked income vs base | max DD walked / base | worst week walked / base | floors vs base 10/20/30 |
|---|---|---|---|---|---|---|
| MF2 | key g75a50 (single-key set) | v0.20 DK20 x6, v0.5 bank half, run half DK5 x4, BASE x3, v0.4-ceiling DK4REF x3, v0.19 DK19 x2, v0.2.2 DK22MAIN x1 | 35,443 (-51%) | -164,393 / -155,460 | -41,926 / -45,601 | no (smooth) / no (smooth) / no (smooth) |
| MF3 | key g67a70 (single-key set) | v0.20 DK20 x7, v0.4-ceiling DK4REF x6, v0.3 DK3MAIN x5, BASE x1 | 227,604 (-27%) | -72,893 / -76,633 | -29,739 / -29,132 | no / no / no |

**NY PM mix walked vs the BUILD mix (same days)**: income 456,092 / 576,809 (-21%), max DD -141,386 / -70,867, worst week -86,294 / -47,044, weekly st.dev. 22,314 / 19,686; units where the walked mix is smoother 6, DD no deeper 10, income no lower 9, of 19.

IN-SAMPLE (whole window, 85%) pick per book, labelled in-sample: MF2: v0.5 bank half, run half DK5; MF3: v0.4-ceiling DK4REF

## SUMMARY (walked mix vs build mix; 85% level)

| session | mode | walked / build income | max DD walked / build | worst week | units |
|---|---|---|---|---|---|
| NY AM | 12m->quarter | 984,568 / 1,726,899 (-43%) | -182,155 / -156,331 | -58,391 / -106,414 | 6 |
| NY AM | 6m->month | 2,024,071 / 2,245,883 (-10%) | -161,620 / -156,331 | -55,924 / -106,414 | 19 |
| Asia | 12m->quarter | 637,080 / 893,556 (-29%) | -99,157 / -63,287 | -59,905 / -39,372 | 10 |
| Asia | 6m->month | 419,689 / 988,380 (-58%) | -156,670 / -63,287 | -59,905 / -39,372 | 32 |
| London | 12m->quarter | 409,990 / 513,913 (-20%) | -206,397 / -174,548 | -74,705 / -73,689 | 10 |
| London | 6m->month | 472,949 / 606,408 (-22%) | -192,186 / -174,548 | -73,689 / -73,689 | 32 |
| NY PM | 12m->quarter | 380,360 / 376,160 (+1%) | -65,910 / -70,867 | -58,230 / -47,044 | 6 |
| NY PM | 6m->month | 452,279 / 576,809 (-22%) | -127,537 / -70,867 | -86,294 / -47,044 | 19 |
