# EX_ADDS_SCORE_WF: every add / pair re-scored on SIZE-NEUTRAL v84 (0106Z item 1); walk-forward on the SCORE at equal DD

Base = v84 SN: Asia TL3_EXS_SN1_AS84 + London TL3_EXS_SN1_LO + NY AM TL3_EXS_SN1_NY + NY PM TL3_EXS_SN1_NP, sums of exact daily series, 2023-09..2026-10, engine numbers, in-sample row definitions. Base: income +3925k, whole-book max DD 38.2k, score (income per DD) 102.8.

Walk-forward = 14-day periods 2024-04..2026-10. (a) = income at equal DD budget (HEADLINE): the row is scaled linearly (size-neutral) so its trailing 183-day max DD equals the base trailing max DD (the DD-per-lot budget is therefore the base budget by construction); it wins a period if it earns more than the base. (a-strict) = also requires the realised period max DD of the scaled row <= the base period max DD (very hard over 14 days, shown as a stress). (b) = plain period income per DD above the base (unscaled; periods with no DD count only if more income). Held-out = choose 3 of 5 periods, read the other 2 (10 splits): score above base / DD <= base. OLD = the earlier EX-FIT window test (DD<=base and worst week >= base), kept as label 40-48%.

## Per row (recent windows first)

| row | income | max DD | score | held-out score>base | held-out DD<=base | (a) L13 | (a) L26 | (a) all | (a-strict) all | (b) L13 | (b) L26 | (b) all | periods |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LNC10 1 + LNG01 2 (R13_b) | +4015k | 35.4k | 113.4 | 8/10 | 8/10 | 69% | 62% | 61% | 24% | 54% | 65% | 52% | 67 |
| LNF09 x3 | +4026k | 36.9k | 109.1 | 9/10 | 9/10 | 62% | 69% | 63% | 24% | 62% | 62% | 52% | 67 |
| LND07 x1 | +4001k | 36.8k | 108.7 | 10/10 | 8/10 | 85% | 69% | 64% | 30% | 62% | 50% | 46% | 67 |
| NMB02 | +4026k | 39.1k | 103.0 | 4/10 | 4/10 | 8% | 38% | 58% | 19% | 62% | 62% | 60% | 67 |
| LND07 + NMB02 | +4102k | 34.9k | 117.6 | 9/10 | 8/10 | 62% | 65% | 69% | 30% | 54% | 46% | 51% | 67 |
| R13_b + NMB02 | +4116k | 39.0k | 105.4 | 5/10 | 3/10 | 38% | 46% | 57% | 24% | 62% | 65% | 55% | 67 |
| LNF09 + NMB02 | +4127k | 37.9k | 108.9 | 5/10 | 4/10 | 31% | 50% | 63% | 24% | 62% | 58% | 48% | 67 |
| NYB14_renko_10 | +3986k | 38.1k | 104.7 | 6/10 | 7/10 | 92% | 81% | 63% | 31% | 62% | 65% | 54% | 67 |
| Asia Friday half (linear replay, charged-fill trades) | +3860k | 35.7k | 108.2 | 4/10 | 8/10 | 38% | 31% | 45% | 24% | 38% | 38% | 40% | 67 |

Rows not ready (SN exact rows still running): LNB02 x2, LO joint R21 (EX-FIT, cap 14.4k), LO joint R21 (EX-FIT, cap 14.4k) + NMB02, LO joint R21 cap 21.6k, LO joint R21 cap 21.6k + NMB02, LO joint J3 (mine, cap 14.4k), LO joint J3 (mine, cap 14.4k) + NMB02, LO joint J3 cap 21.6k, LO joint J3 cap 21.6k + NMB02, CONTROL: d1 London, cap 14.4k, no add, CONTROL: d1 London, cap 14.4k, no add + NMB02, BOTH14 (15), BOTH14 (60), MX22 (15), V3C18 (15), V3C18 (60)

V3B14: no v84 SN row exists (only the older M7 set TL3_EXF_M7_A_V3B14_3 on the pre-v84 Asia base); needs a rebuild on v84. Asia Friday half is a linear replay of closed trades (charged fills), label only.

## Rolling pick across all rows (a): trailing pick, scaled to the base trailing DD

periods 67, a row beat the base trailing score in 67; of those, wins at equal DD budget (income) 53 = 79% (HEADLINE (a)); strict (income and realised period DD) 12 = 18%. Over all periods (no pick counts as no win): 79%.

Last 13 periods: picked 13, wins at equal DD budget 10, strict 3.
Last 26 periods: picked 26, wins at equal DD budget 20, strict 7.

Picks: LND07 + NMB02 x15, R13_b + NMB02 x13, LND07 x1 x12, LNF09 + NMB02 x11, LNC10 1 + LNG01 2 (R13_b) x8, NYB14_renko_10 x5, NMB02 x2, LNF09 x3 x1

## Weekly / L13 / L26 numbers (size-neutral, exact)

| row | income | max DD | worst week | worst day | L26 weeks | L26 DD | L13 weeks | L13 DD | score |
|---|---|---|---|---|---|---|---|---|---|
| v84 base | +3925k | 38.2k | -24.1k | -29.2k | +860k | 29.7k | +391k | 29.7k | 102.8 |
| LNC10 1 + LNG01 2 (R13_b) | +4015k | 35.4k | -25.5k | -28.0k | +902k | 28.3k | +413k | 26.8k | 113.4 |
| LNF09 x3 | +4026k | 36.9k | -23.9k | -29.2k | +891k | 31.2k | +406k | 30.7k | 109.1 |
| LND07 x1 | +4001k | 36.8k | -23.4k | -28.9k | +898k | 28.7k | +413k | 27.5k | 108.7 |
| NMB02 | +4026k | 39.1k | -24.2k | -29.2k | +895k | 35.4k | +407k | 33.8k | 103.0 |
| LND07 + NMB02 | +4102k | 34.9k | -21.9k | -29.0k | +934k | 32.8k | +430k | 31.6k | 117.6 |
| R13_b + NMB02 | +4116k | 39.0k | -22.3k | -28.0k | +938k | 34.2k | +429k | 30.9k | 105.4 |
| LNF09 + NMB02 | +4127k | 37.9k | -24.0k | -29.2k | +926k | 37.1k | +423k | 34.7k | 108.9 |
| NYB14_renko_10 | +3986k | 38.1k | -25.0k | -28.4k | +901k | 31.2k | +407k | 31.2k | 104.7 |
| Asia Friday half (linear replay, charged-fill trades) | +3860k | 35.7k | -25.8k | -27.4k | +837k | 29.7k | +381k | 29.7k | 108.2 |
## Build keys (exact set parameters; the London adds change the London stack cap)

- LND07 x1 (London, tag MF21, events HF_LND07, 1 lot, 6,218 signals): ls_mgr rr 1.0, sess LO, range forecast uw_range_forecast; joins the London stack-cap tags and the DLC consec N=3 group. The add sets carry the London stack loss cap 14,400 (the 6R median rule dropped from 21,600 once small books were added): a CONFOUND, a tighter cap rides along with every London add. Controls queued: TL3_EXF_J3_LO_ctrl144_SN (d1 London + cap 14,400, no add) and TL3_EXF_J3_LO_c216_SN / TL3_EXF_R21_LO_jointc_SN (adds at cap 21,600) separate the cap from the books.
- NMB02 (NY AM, tag MF22, events HF_NMB02, 1 lot, 883 signals): ls_mgr rr 0.5, sess NY; NY AM stack loss cap stays 28,800 (v85 form: 6R = 36,000 at d1 lots).
- No-entry windows: none (daypart benching not adopted).
- Joint London sets: TL3_EXF_R21_LO_joint_SN / jointc_SN (EX-FIT) and TL3_EXF_J3_LO_c144_SN / c216_SN (mine, R13_b + LNF09 x3 + LND07 x1), each also summed with TL3_EXF_R16_NY_NMB02_SN; rows appear in the tables above when DONE.
