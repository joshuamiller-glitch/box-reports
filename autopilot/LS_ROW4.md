# LS_ROW4 (W-SUNDAY-LS): row 4 of the 1618Z order = row 2 (ALL + STAND-DOWN, W-SUNDAY-MX) + every book on its best tested loss-side rule

Exact engine, 42 months (Nov 2025 excluded), p484, layer dollar caps NOT re-fitted. Loss-side rules per book: autopilot/LOSS_SIDE_PER_BOOK.md; SUNDAY BUILD KEYS for row 4 at the end. Full stops = trades closed by Stop / EarlyCut at a loss >= 0.75 x that book's stop, ALL books of the mix. "Up >= 50% of the target at the peak, closed at a loss" uses the engine best print and exists only for sets run through the algo hook (live and chosen-as-sent rows with no manager: n/a). Sets with xi managers cover 2023-09 on only; compare sessions on the months noted in SUNDAY_V40B_ROWS.md. Row 4 differs from row 2 only by the loss-side rules.


## NY

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | full stops n / $ | up >= 50 pct of target then loss n / $ | largest give-back |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $3,498,291 | -$163,622 | -$110,130 | $49,796 | $506,856 / -$13,674 | $1,463,415 / -$35,029 | $1,353,473 | 2727 / $13,877,465 | n/a | n/a |
| chosen mix as sent (node) | $2,450,021 | -$125,817 | -$93,021 | $40,006 | $409,158 / -$14,546 | $1,015,384 / -$60,184 | $1,108,496 | 2788 / $14,139,305 | 1012 / -$4,093,600 | $28,645 |
| ROW 2 ALL + STAND-DOWN | $2,047,959 | -$195,198 | -$72,322 | $35,705 | $141,458 / -$40,954 | $747,585 / -$69,502 | $826,578 | 2868 / $15,059,625 | 390 / -$1,535,870 | $13,245 |
| ROW 4 = row 2 + best loss-side rule per book | $1,612,972 | -$184,322 | -$79,142 | $34,272 | $48,040 / -$57,010 | $667,791 / -$75,466 | $603,206 | 2527 / $12,875,370 | 409 / -$1,535,770 | $13,245 |

**Headline NY: row 4 CUTS FULL STOPS BUT IS NOT A CLEAN HELP (max DD or worst week gets worse) for these books at this price.** Row 4 vs row 2: full stops 2868 -> 2527 ($15,059,625 -> $12,875,370 lost), income -$434,987, max DD $10,876 (row 2 -$195,198 -> row 4 -$184,322), worst week -$6,820, weekly st.dev $35,705 -> $34,272. Row 2 vs the mix as sent: income -$402,062, max DD -$69,380, full stops 2788 -> 2868. (Rule: HELPS only if full stops fall AND max DD and worst week are not worse.)

| book | row 2: full stops n / $ | row 4: full stops n / $ | row 2: up>=50% then loss n, largest give-back | row 4: up>=50% then loss n, largest give-back | loss-side rule | trades |
|---|---|---|---|---|---|---|
| NY-FIB (MF1) | 501 / $4,671,845 | 367 / $3,353,770 | 0, $7,705 | 0, $7,705 | stk30 | 3719 |
| NY-VALUE (MF2) | 792 / $3,631,665 | 725 / $3,313,025 | 0, $3,070 | 0, $3,070 | cut15 | 2761 |
| NY-NODE (MF4) | 598 / $4,083,545 | 564 / $3,832,390 | 198, $13,245 | 215, $13,245 | cx40 | 4221 |
| NY-OFI (MF5) | 977 / $2,672,570 | 871 / $2,376,185 | 192, $6,085 | 194, $6,085 | cut15 | 3039 |

## AS

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | full stops n / $ | up >= 50 pct of target then loss n / $ | largest give-back |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $914,998 | -$67,617 | -$37,409 | $17,947 | $154,302 / -$19,755 | $462,565 / -$24,856 | $364,482 | 1582 / $4,626,435 | n/a | n/a |
| chosen mix as sent (vwap) | $1,157,521 | -$51,695 | -$36,691 | $18,915 | $161,182 / -$16,180 | $495,719 / -$16,180 | $446,272 | 1371 / $3,894,090 | 514 / -$625,023 | $12,000 |
| ROW 2 ALL + STAND-DOWN | $1,111,225 | -$64,959 | -$40,105 | $19,035 | $130,786 / -$21,519 | $513,155 / -$21,519 | $399,431 | 1312 / $3,687,600 | 368 / -$344,731 | $11,595 |
| ROW 4 = row 2 + best loss-side rule per book | $731,567 | -$112,608 | -$40,186 | $18,472 | $87,702 / -$19,730 | $351,687 / -$26,766 | $285,242 | 837 / $2,331,292 | 353 / -$317,913 | $8,065 |

**Headline AS: row 4 CUTS FULL STOPS BUT IS NOT A CLEAN HELP (max DD or worst week gets worse) for these books at this price.** Row 4 vs row 2: full stops 1312 -> 837 ($3,687,600 -> $2,331,292 lost), income -$379,658, max DD -$47,649 (row 2 -$64,959 -> row 4 -$112,608), worst week -$81, weekly st.dev $19,035 -> $18,472. Row 2 vs the mix as sent: income -$46,296, max DD -$13,264, full stops 1371 -> 1312. (Rule: HELPS only if full stops fall AND max DD and worst week are not worse.)

| book | row 2: full stops n / $ | row 4: full stops n / $ | row 2: up>=50% then loss n, largest give-back | row 4: up>=50% then loss n, largest give-back | loss-side rule | trades |
|---|---|---|---|---|---|---|
| AS-NR7 (MF1) | 724 / $1,803,950 | 490 / $1,257,117 | 2, $5,130 | 2, $5,130 | cx60 | 2082 |
| AS-RSI (MF2) | 107 / $403,195 | 0 / $0 | 34, $11,595 | 37, $8,031 | cu40 | 655 |
| AS-VWAPBRK (MF3) | 481 / $1,480,455 | 347 / $1,074,175 | 332, $8,065 | 314, $8,065 | stk30 | 1944 |

## NP

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | full stops n / $ | up >= 50 pct of target then loss n / $ | largest give-back |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $1,129,115 | -$126,828 | -$44,139 | $17,888 | $199,258 / -$18,119 | $386,078 / -$23,047 | $537,676 | 319 / $1,930,409 | n/a | n/a |
| chosen mix as sent (late50) | $894,829 | -$37,868 | -$31,009 | $11,398 | $130,192 / -$2,249 | $251,457 / -$11,370 | $465,413 | 351 / $2,012,588 | 214 / -$692,553 | $24,126 |
| ROW 2 ALL + STAND-DOWN | $853,012 | -$46,644 | -$32,738 | $11,577 | $145,814 / -$3,204 | $195,869 / -$46,644 | $406,401 | 328 / $1,909,862 | 91 / -$272,430 | $12,645 |
| ROW 4 = row 2 + best loss-side rule per book | $658,546 | -$53,067 | -$28,128 | $10,137 | $130,358 / -$2,920 | $196,944 / -$34,014 | $284,198 | 202 / $1,179,217 | 97 / -$166,815 | $12,220 |

**Headline NP: row 4 CUTS FULL STOPS BUT IS NOT A CLEAN HELP (max DD or worst week gets worse) for these books at this price.** Row 4 vs row 2: full stops 328 -> 202 ($1,909,862 -> $1,179,217 lost), income -$194,465, max DD -$6,423 (row 2 -$46,644 -> row 4 -$53,067), worst week $4,610, weekly st.dev $11,577 -> $10,137. Row 2 vs the mix as sent: income -$41,817, max DD -$8,776, full stops 351 -> 328. (Rule: HELPS only if full stops fall AND max DD and worst week are not worse.)

| book | row 2: full stops n / $ | row 4: full stops n / $ | row 2: up>=50% then loss n, largest give-back | row 4: up>=50% then loss n, largest give-back | loss-side rule | trades |
|---|---|---|---|---|---|---|
| NP-ZN (MF2) | 135 / $864,957 | 122 / $776,535 | 0, $8,425 | 0, $8,425 | cut15 | 821 |
| NP-YM (MF3) | 193 / $1,044,905 | 80 / $402,682 | 91, $12,645 | 97, $12,220 | nf20 | 1253 |

## LO

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | full stops n / $ | up >= 50 pct of target then loss n / $ | largest give-back |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $913,621 | -$213,180 | -$107,350 | $22,916 | $234,166 / -$20,172 | $528,187 / -$20,695 | -$94,553 | 1536 / $6,936,975 | n/a | n/a |
| chosen mix as sent (late75) | $727,063 | -$112,116 | -$59,316 | $17,071 | $191,895 / -$22,815 | $419,327 / -$22,815 | $162,533 | 1535 / $3,350,730 | 757 / -$1,500,790 | $19,140 |
| ROW 2 ALL + STAND-DOWN | $485,598 | -$112,627 | -$71,619 | $16,201 | $155,215 / -$16,328 | $266,018 / -$16,328 | $79,364 | 1523 / $3,169,175 | 489 / -$736,845 | $17,785 |
| ROW 4 = row 2 + best loss-side rule per book | $331,242 | -$119,819 | -$44,858 | $13,891 | $59,553 / -$59,526 | $109,079 / -$59,526 | -$50,222 | 1316 / $2,175,953 | 523 / -$670,850 | $17,785 |

**Headline LO: row 4 CUTS FULL STOPS BUT IS NOT A CLEAN HELP (max DD or worst week gets worse) for these books at this price.** Row 4 vs row 2: full stops 1523 -> 1316 ($3,169,175 -> $2,175,953 lost), income -$154,356, max DD -$7,192 (row 2 -$112,627 -> row 4 -$119,819), worst week $26,761, weekly st.dev $16,201 -> $13,891. Row 2 vs the mix as sent: income -$241,465, max DD -$511, full stops 1535 -> 1523. (Rule: HELPS only if full stops fall AND max DD and worst week are not worse.)

| book | row 2: full stops n / $ | row 4: full stops n / $ | row 2: up>=50% then loss n, largest give-back | row 4: up>=50% then loss n, largest give-back | loss-side rule | trades |
|---|---|---|---|---|---|---|
| LO-CRUDE (MF1) | 104 / $1,366,290 | 36 / $435,180 | 55, $17,785 | 90, $17,785 | stk30 | 1217 |
| LO-IMB (MF2) | 1182 / $1,038,180 | 1003 / $880,565 | 431, $1,800 | 430, $1,800 | stk30 | 3119 |
| LO-ZB (MF3) | 237 / $764,705 | 277 / $860,208 | 3, $1,785 | 3, $1,785 | cx80 | 2835 |

## SUNDAY BUILD KEYS for row 4 (exact strings)

- NY: set TL3_DX_NY_LS_ROW4_M = TL3_DX_NY_GB_ALLSD + NY-FIB `stk30` {"rec": {"stuck": [30, 0.25]}}; NY-VALUE `cut15` {"rec": {"cutat": [15, 0.5]}}; NY-NODE `cx40` {"rules": [{"kind": "flat", "p": {"d": 36.0}, "ctx": ["fresh"]}]}; NY-OFI `cut15` {"rec": {"cutat": [15, 0.5]}}. stuck / cutat are keys of the LS algo manager (param stuck [30, 0.25] = 30 min in, best open profit < 0.25 R and under water -> leave at market; cutat [15, 0.5] = one check 15 min in, open <= -0.5 R -> leave at market); rules[] are ec_hooks flat / nft rules (flat d = pts from entry, ctx fresh = only on a fresh entry) that REPLACE the book's own loss rule.
- AS: set TL3_DX_AS_LS_ROW4_M = TL3_DX_AS_GB_ALLSD + AS-NR7 `cx60` {"rules": [{"kind": "flat", "p": {"d": 24.0}, "ctx": ["fresh"]}]}; AS-RSI `cu40` {"rules": [{"kind": "flat", "p": {"d": 24.0}}]}; AS-VWAPBRK `stk30` {"rec": {"stuck": [30, 0.25]}}. stuck / cutat are keys of the LS algo manager (param stuck [30, 0.25] = 30 min in, best open profit < 0.25 R and under water -> leave at market; cutat [15, 0.5] = one check 15 min in, open <= -0.5 R -> leave at market); rules[] are ec_hooks flat / nft rules (flat d = pts from entry, ctx fresh = only on a fresh entry) that REPLACE the book's own loss rule.
- NP: set TL3_DX_NP_LS_ROW4_M = TL3_DX_NP_GB_ALLSD + NP-ZN `cut15` {"rec": {"cutat": [15, 0.5]}}; NP-YM `nf20` {"rules": [{"kind": "nft", "p": {"X": 8.0, "N": 20}}]}. stuck / cutat are keys of the LS algo manager (param stuck [30, 0.25] = 30 min in, best open profit < 0.25 R and under water -> leave at market; cutat [15, 0.5] = one check 15 min in, open <= -0.5 R -> leave at market); rules[] are ec_hooks flat / nft rules (flat d = pts from entry, ctx fresh = only on a fresh entry) that REPLACE the book's own loss rule.
- LO: set TL3_DX_LO_LS_ROW4_M = TL3_DX_LO_GB_ALLSD + LO-CRUDE `stk30` {"rec": {"stuck": [30, 0.25]}}; LO-IMB `stk30` {"rec": {"stuck": [30, 0.25]}}; LO-ZB `cx80` {"rules": [{"kind": "flat", "p": {"d": 96.0}, "ctx": ["fresh"]}]}. stuck / cutat are keys of the LS algo manager (param stuck [30, 0.25] = 30 min in, best open profit < 0.25 R and under water -> leave at market; cutat [15, 0.5] = one check 15 min in, open <= -0.5 R -> leave at market); rules[] are ec_hooks flat / nft rules (flat d = pts from entry, ctx fresh = only on a fresh entry) that REPLACE the book's own loss rule.
