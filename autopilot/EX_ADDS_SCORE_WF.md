# EX_ADDS_SCORE_WF: every add / pair re-scored on SIZE-NEUTRAL v84 (0106Z item 1); walk-forward on the SCORE at equal DD

Base = v84 SN: Asia TL3_EXS_SN1_AS84 + London TL3_EXS_SN1_LO + NY AM TL3_EXS_SN1_NY + NY PM TL3_EXS_SN1_NP, sums of exact daily series, 2023-09..2026-10, engine numbers, in-sample row definitions. Base: income +3925k, whole-book max DD 38.2k, score (income per DD) 102.8.

Walk-forward = 14-day periods 2024-04..2026-10. (a) = income at equal DD budget (HEADLINE): the row is scaled linearly (size-neutral) so its trailing 183-day max DD equals the base trailing max DD (the DD-per-lot budget is therefore the base budget by construction); it wins a period if it earns more than the base. (a-strict) = also requires the realised period max DD of the scaled row <= the base period max DD (very hard over 14 days, shown as a stress). (b) = plain period income per DD above the base (unscaled; periods with no DD count only if more income). Held-out = choose 3 of 5 periods, read the other 2 (10 splits): score above base / DD <= base. OLD = the earlier EX-FIT window test (DD<=base and worst week >= base), kept as label 40-48%.

## Per row (recent windows first)

| row | income | max DD | score | held-out score>base | held-out DD<=base | (a) L13 | (a) L26 | (a) all | (a-strict) all | (b) L13 | (b) L26 | (b) all | periods |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LNC10 1 + LNG01 2 (R13_b) | +4015k | 35.4k | 113.4 | 8/10 | 8/10 | 69% | 62% | 61% | 24% | 54% | 65% | 52% | 67 |
| LNF09 x3 | +4026k | 36.9k | 109.1 | 9/10 | 9/10 | 62% | 69% | 63% | 24% | 62% | 62% | 52% | 67 |
| LND07 x1 | +4001k | 36.8k | 108.7 | 10/10 | 8/10 | 85% | 69% | 64% | 30% | 62% | 50% | 46% | 67 |
| LNB02 x2 | +3977k | 37.4k | 106.4 | 8/10 | 8/10 | 54% | 50% | 61% | 25% | 54% | 58% | 58% | 67 |
| NMB02 | +4026k | 39.1k | 103.0 | 4/10 | 4/10 | 8% | 38% | 58% | 19% | 62% | 62% | 60% | 67 |
| LND07 + NMB02 | +4102k | 34.9k | 117.6 | 9/10 | 8/10 | 62% | 65% | 69% | 30% | 54% | 46% | 51% | 67 |
| R13_b + NMB02 | +4116k | 39.0k | 105.4 | 5/10 | 3/10 | 38% | 46% | 57% | 24% | 62% | 65% | 55% | 67 |
| LNF09 + NMB02 | +4127k | 37.9k | 108.9 | 5/10 | 4/10 | 31% | 50% | 63% | 24% | 62% | 58% | 48% | 67 |
| LO joint R21 (EX-FIT, cap 14.4k) | +4189k | 35.1k | 119.5 | 8/10 | 7/10 | 85% | 73% | 70% | 25% | 62% | 62% | 54% | 67 |
| LO joint R21 (EX-FIT, cap 14.4k) + NMB02 | +4290k | 35.4k | 121.2 | 8/10 | 7/10 | 77% | 77% | 73% | 31% | 46% | 50% | 51% | 67 |
| LO joint R21 cap 21.6k | +4196k | 35.1k | 119.7 | 8/10 | 7/10 | 85% | 73% | 70% | 25% | 62% | 62% | 54% | 67 |
| LO joint R21 cap 21.6k + NMB02 | +4297k | 35.4k | 121.4 | 8/10 | 7/10 | 77% | 77% | 73% | 31% | 46% | 50% | 52% | 67 |
| LO joint J3 (mine, cap 14.4k) | +4189k | 35.1k | 119.5 | 8/10 | 7/10 | 85% | 73% | 70% | 25% | 62% | 62% | 54% | 67 |
| LO joint J3 (mine, cap 14.4k) + NMB02 | +4290k | 35.4k | 121.2 | 8/10 | 7/10 | 77% | 77% | 73% | 31% | 46% | 50% | 51% | 67 |
| LO joint J3 cap 21.6k | +4172k | 35.1k | 119.0 | 8/10 | 7/10 | 85% | 73% | 70% | 25% | 62% | 62% | 54% | 67 |
| LO joint J3 cap 21.6k + NMB02 | +4273k | 35.4k | 120.7 | 8/10 | 7/10 | 77% | 77% | 73% | 31% | 46% | 50% | 52% | 67 |
| CONTROL: d1 London, cap 14.4k, no add | +3925k | 38.2k | 102.8 | 0/10 | 10/10 | 0% | 4% | 13% | 13% | 8% | 4% | 10% | 67 |
| CONTROL: d1 London, cap 14.4k, no add + NMB02 | +4026k | 39.1k | 103.0 | 4/10 | 4/10 | 8% | 38% | 58% | 19% | 62% | 62% | 60% | 67 |
| JOINT London R21 + BOTH14 (15) | +4238k | 33.8k | 125.3 | 9/10 | 7/10 | 85% | 85% | 75% | 25% | 69% | 65% | 58% | 67 |
| JOINT London R21 + NMB02 + BOTH14 (15) | +4339k | 33.8k | 128.2 | 10/10 | 8/10 | 92% | 85% | 73% | 33% | 77% | 65% | 58% | 67 |
| JOINT London R21 + V3C18 (15) | +4365k | 34.4k | 126.8 | 9/10 | 8/10 | 92% | 85% | 76% | 27% | 69% | 69% | 61% | 67 |
| JOINT London R21 + NMB02 + V3C18 (15) | +4466k | 35.8k | 124.6 | 9/10 | 6/10 | 77% | 77% | 73% | 34% | 69% | 65% | 58% | 67 |
| NYB14_renko_10 | +3986k | 38.1k | 104.7 | 6/10 | 7/10 | 92% | 81% | 63% | 31% | 62% | 65% | 54% | 67 |
| BOTH14 (15) | +3974k | 37.9k | 104.9 | 10/10 | 10/10 | 92% | 85% | 76% | 39% | 85% | 73% | 76% | 67 |
| BOTH14 (60) | +3939k | 37.9k | 104.0 | 9/10 | 9/10 | 92% | 85% | 75% | 36% | 85% | 69% | 73% | 67 |
| MX22 (15) | +3929k | 38.2k | 102.9 | 8/10 | 6/10 | 62% | 65% | 52% | 24% | 77% | 62% | 60% | 67 |
| V3C18 (15) | +4101k | 37.1k | 110.5 | 8/10 | 8/10 | 77% | 77% | 67% | 21% | 54% | 58% | 48% | 67 |
| V3C18 (60) | +4077k | 37.1k | 109.9 | 8/10 | 8/10 | 77% | 77% | 69% | 21% | 54% | 58% | 48% | 67 |
| Asia Friday half (linear replay, charged-fill trades) | +3860k | 35.7k | 108.2 | 4/10 | 8/10 | 38% | 31% | 45% | 24% | 38% | 38% | 40% | 67 |

V3B14: no v84 SN row exists (only the older M7 set TL3_EXF_M7_A_V3B14_3 on the pre-v84 Asia base); needs a rebuild on v84. Asia Friday half is a linear replay of closed trades (charged fills), label only.

## Rolling pick across all rows (a): trailing pick, scaled to the base trailing DD

periods 67, a row beat the base trailing score in 67; of those, wins at equal DD budget (income) 57 = 85% (HEADLINE (a)); strict (income and realised period DD) 12 = 18%. Over all periods (no pick counts as no win): 85%.

Last 13 periods: picked 13, wins at equal DD budget 12, strict 4.
Last 26 periods: picked 26, wins at equal DD budget 23, strict 10.

Picks: JOINT London R21 + V3C18 (15) x27, R13_b + NMB02 x9, LNB02 x2 x9, JOINT London R21 + NMB02 + V3C18 (15) x8, JOINT London R21 + NMB02 + BOTH14 (15) x8, LND07 x1 x2, LNF09 + NMB02 x2, LND07 + NMB02 x1, LO joint R21 cap 21.6k + NMB02 x1

## Weekly / L13 / L26 numbers (size-neutral, exact)

| row | income | max DD | worst week | worst day | L26 weeks | L26 DD | L13 weeks | L13 DD | score |
|---|---|---|---|---|---|---|---|---|---|
| v84 base | +3925k | 38.2k | -24.1k | -29.2k | +860k | 29.7k | +391k | 29.7k | 102.8 |
| LNC10 1 + LNG01 2 (R13_b) | +4015k | 35.4k | -25.5k | -28.0k | +902k | 28.3k | +413k | 26.8k | 113.4 |
| LNF09 x3 | +4026k | 36.9k | -23.9k | -29.2k | +891k | 31.2k | +406k | 30.7k | 109.1 |
| LND07 x1 | +4001k | 36.8k | -23.4k | -28.9k | +898k | 28.7k | +413k | 27.5k | 108.7 |
| LNB02 x2 | +3977k | 37.4k | -23.0k | -34.0k | +872k | 34.0k | +395k | 30.9k | 106.4 |
| NMB02 | +4026k | 39.1k | -24.2k | -29.2k | +895k | 35.4k | +407k | 33.8k | 103.0 |
| LND07 + NMB02 | +4102k | 34.9k | -21.9k | -29.0k | +934k | 32.8k | +430k | 31.6k | 117.6 |
| R13_b + NMB02 | +4116k | 39.0k | -22.3k | -28.0k | +938k | 34.2k | +429k | 30.9k | 105.4 |
| LNF09 + NMB02 | +4127k | 37.9k | -24.0k | -29.2k | +926k | 37.1k | +423k | 34.7k | 108.9 |
| LO joint R21 (EX-FIT, cap 14.4k) | +4189k | 35.1k | -26.1k | -31.3k | +971k | 30.7k | +451k | 25.6k | 119.5 |
| LO joint R21 (EX-FIT, cap 14.4k) + NMB02 | +4290k | 35.4k | -22.9k | -31.3k | +1007k | 33.6k | +467k | 29.7k | 121.2 |
| LO joint R21 cap 21.6k | +4196k | 35.1k | -26.1k | -31.3k | +971k | 30.7k | +451k | 25.6k | 119.7 |
| LO joint R21 cap 21.6k + NMB02 | +4297k | 35.4k | -22.9k | -31.3k | +1007k | 33.6k | +467k | 29.7k | 121.4 |
| LO joint J3 (mine, cap 14.4k) | +4189k | 35.1k | -26.1k | -31.3k | +971k | 30.7k | +451k | 25.6k | 119.5 |
| LO joint J3 (mine, cap 14.4k) + NMB02 | +4290k | 35.4k | -22.9k | -31.3k | +1007k | 33.6k | +467k | 29.7k | 121.2 |
| LO joint J3 cap 21.6k | +4172k | 35.1k | -26.1k | -31.3k | +971k | 30.7k | +451k | 25.6k | 119.0 |
| LO joint J3 cap 21.6k + NMB02 | +4273k | 35.4k | -22.9k | -31.3k | +1007k | 33.6k | +467k | 29.7k | 120.7 |
| CONTROL: d1 London, cap 14.4k, no add | +3925k | 38.2k | -24.1k | -29.2k | +860k | 29.7k | +391k | 29.7k | 102.8 |
| CONTROL: d1 London, cap 14.4k, no add + NMB02 | +4026k | 39.1k | -24.2k | -29.2k | +895k | 35.4k | +407k | 33.8k | 103.0 |
| JOINT London R21 + BOTH14 (15) | +4238k | 33.8k | -22.3k | -31.5k | +998k | 32.6k | +463k | 23.2k | 125.3 |
| JOINT London R21 + NMB02 + BOTH14 (15) | +4339k | 33.8k | -19.1k | -31.6k | +1033k | 31.7k | +480k | 27.3k | 128.2 |
| JOINT London R21 + V3C18 (15) | +4365k | 34.4k | -18.7k | -31.8k | +1001k | 30.0k | +452k | 30.0k | 126.8 |
| JOINT London R21 + NMB02 + V3C18 (15) | +4466k | 35.8k | -20.3k | -31.9k | +1037k | 35.8k | +468k | 34.0k | 124.6 |
| NYB14_renko_10 | +3986k | 38.1k | -25.0k | -28.4k | +901k | 31.2k | +407k | 31.2k | 104.7 |
| BOTH14 (15) | +3974k | 37.9k | -23.5k | -27.7k | +886k | 28.6k | +403k | 28.5k | 104.9 |
| BOTH14 (60) | +3939k | 37.9k | -23.5k | -27.7k | +877k | 29.6k | +400k | 29.6k | 104.0 |
| MX22 (15) | +3929k | 38.2k | -26.2k | -30.4k | +863k | 30.4k | +396k | 29.5k | 102.9 |
| V3C18 (15) | +4101k | 37.1k | -19.7k | -29.2k | +890k | 34.1k | +392k | 34.1k | 110.5 |
| V3C18 (60) | +4077k | 37.1k | -19.2k | -29.2k | +892k | 33.5k | +393k | 33.5k | 109.9 |
| Asia Friday half (linear replay, charged-fill trades) | +3860k | 35.7k | -25.8k | -27.4k | +837k | 29.7k | +381k | 29.7k | 108.2 |
## Read of the landed rows (added after the SN Asia / LNB02 / joint London rows finished)

- CONFOUND CLOSED: TL3_EXF_J3_LO_ctrl144_SN (d1 London, stack cap 14,400, no add) = exactly the base (+3,925k / DD 38.2k / ww -24.1k): the tighter London stack cap never binds; the London gains come from the books. EX-FIT's R21 joint at 14,400 and at 21,600 differ by 7k income only.
- Joint London R21 (LNC10 1 + LNG01 2 + LNF09 3 + LND07 1 on the d1 London lots): +4,189k / DD 35.1k / score 119.5, worst week -26.1k, L26 +971k, L13 +451k; (a) 85% / 73% / 70% (L13 / L26 / all), held-out score 8/10, DD<=base 7/10. With NMB02: +4,290k / 35.4k / 121.2 (a 77/77/73%, 8/10).
- Asia: BOTH14 (15 min) +3,974k / 37.9k / 104.9, held-out 10/10 and 10/10, (a) 92/85/76%, (b) 85/73/76%: small but the cleanest pass; BOTH14 (60) 9/10; V3C18 (15) +4,101k / 37.1k / 110.5, ww -19.7k, 8/10, (a) 77/77/67%; MX22 does not pass (52%, DD held-out 6/10); LNB02 x2 106.4, 8/10, 61% (marginal).
- Joint exact sums (independent sessions): R21 + NMB02 + BOTH14 (15): +4,339k / DD 33.8k / ww -19.1k / L26 +1,033k / L13 +480k / score 128.2 (+24.7% on 102.8), held-out score 10/10, DD<=base 8/10, (a) 92/85/73%. R21 + V3C18 (15): +4,365k / 34.4k / 126.8, ww -18.7k, 9/10 and 8/10. NMB02 + V3C18 does not stack (DD 35.8k, held-out DD 6/10).
- Rolling pick over every row: 85% of 67 periods at equal DD budget (L13 11/13, L26 21/26); strict realised-DD version 18%.
- Caveat: all rows in-sample on the same 37 months; held-out reads are not independent of the row choice; each add set has other layers (zone/day caps) as its builder gave them. Walk-forward 58% bar on (a) is passed by every row listed above except MX22, NMB02 alone, R13_b+NMB02 and Asia Friday half.
