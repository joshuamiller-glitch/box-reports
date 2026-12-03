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
| LO joint J3 cap 21.6k | +4196k | 35.1k | 119.7 | 8/10 | 7/10 | 85% | 73% | 70% | 25% | 62% | 62% | 54% | 67 |
| LO joint J3 cap 21.6k + NMB02 | +4297k | 35.4k | 121.4 | 8/10 | 7/10 | 77% | 77% | 73% | 31% | 46% | 50% | 52% | 67 |
| CONTROL: d1 London, cap 14.4k, no add | +3925k | 38.2k | 102.8 | 0/10 | 10/10 | 0% | 4% | 13% | 13% | 8% | 4% | 10% | 67 |
| CONTROL: d1 London, cap 14.4k, no add + NMB02 | +4026k | 39.1k | 103.0 | 4/10 | 4/10 | 8% | 38% | 58% | 19% | 62% | 62% | 60% | 67 |
| JOINT London R21 + BOTH14 (15) | +4238k | 33.8k | 125.3 | 9/10 | 7/10 | 85% | 85% | 75% | 25% | 69% | 65% | 58% | 67 |
| JOINT London R21 + NMB02 + BOTH14 (15) | +4339k | 33.8k | 128.2 | 10/10 | 8/10 | 92% | 85% | 73% | 33% | 77% | 65% | 58% | 67 |
| JOINT London R21 + V3C18 (15) | +4365k | 34.4k | 126.8 | 9/10 | 8/10 | 92% | 85% | 76% | 27% | 69% | 69% | 61% | 67 |
| JOINT London R21 + NMB02 + V3C18 (15) | +4466k | 35.8k | 124.6 | 9/10 | 6/10 | 77% | 77% | 73% | 34% | 69% | 65% | 58% | 67 |
| Asia add V3C69 x4 | +4290k | 39.5k | 108.6 | 10/10 | 5/10 | 69% | 73% | 69% | 36% | 31% | 54% | 58% | 67 |
| Asia add V3C89 x2 | +4078k | 37.5k | 108.7 | 8/10 | 6/10 | 92% | 69% | 61% | 28% | 46% | 54% | 58% | 67 |
| Asia add OOS7_kagi_20 x3 | +3991k | 37.9k | 105.3 | 9/10 | 7/10 | 69% | 69% | 64% | 34% | 62% | 54% | 55% | 67 |
| Asia add OOS16_tick_300 x4 | +4002k | 36.0k | 111.2 | 10/10 | 9/10 | 92% | 81% | 73% | 33% | 77% | 73% | 66% | 67 |
| NYB14_renko_10 | +3986k | 38.1k | 104.7 | 6/10 | 7/10 | 92% | 81% | 63% | 31% | 62% | 65% | 54% | 67 |
| BOTH14 (15) | +3974k | 37.9k | 104.9 | 10/10 | 10/10 | 92% | 85% | 76% | 39% | 85% | 73% | 76% | 67 |
| BOTH14 (60) | +3939k | 37.9k | 104.0 | 9/10 | 9/10 | 92% | 85% | 75% | 36% | 85% | 69% | 73% | 67 |
| MX22 (15) | +3929k | 38.2k | 102.9 | 8/10 | 6/10 | 62% | 65% | 52% | 24% | 77% | 62% | 60% | 67 |
| V3C18 (15) | +4101k | 37.1k | 110.5 | 8/10 | 8/10 | 77% | 77% | 67% | 21% | 54% | 58% | 48% | 67 |
| V3C18 (60) | +4077k | 37.1k | 109.9 | 8/10 | 8/10 | 77% | 77% | 69% | 21% | 54% | 58% | 48% | 67 |
| Asia Friday half (linear replay, charged-fill trades) | +3860k | 35.7k | 108.2 | 4/10 | 8/10 | 38% | 31% | 45% | 24% | 38% | 38% | 40% | 67 |

V3B14: no v84 SN row exists (only the older M7 set TL3_EXF_M7_A_V3B14_3 on the pre-v84 Asia base); needs a rebuild on v84. Asia Friday half is a linear replay of closed trades (charged fills), label only.

## Rolling pick across all rows (a): trailing pick, scaled to the base trailing DD

periods 67, a row beat the base trailing score in 67; of those, wins at equal DD budget (income) 58 = 87% (HEADLINE (a)); strict (income and realised period DD) 12 = 18%. Over all periods (no pick counts as no win): 87%.

Last 13 periods: picked 13, wins at equal DD budget 12, strict 4.
Last 26 periods: picked 26, wins at equal DD budget 23, strict 10.

Picks: JOINT London R21 + V3C18 (15) x24, R13_b + NMB02 x9, LNB02 x2 x9, JOINT London R21 + NMB02 + V3C18 (15) x8, JOINT London R21 + NMB02 + BOTH14 (15) x8, Asia add V3C69 x4 x6, LNF09 + NMB02 x2, LO joint R21 cap 21.6k + NMB02 x1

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
| LO joint J3 cap 21.6k | +4196k | 35.1k | -26.1k | -31.3k | +971k | 30.7k | +451k | 25.6k | 119.7 |
| LO joint J3 cap 21.6k + NMB02 | +4297k | 35.4k | -22.9k | -31.3k | +1007k | 33.6k | +467k | 29.7k | 121.4 |
| CONTROL: d1 London, cap 14.4k, no add | +3925k | 38.2k | -24.1k | -29.2k | +860k | 29.7k | +391k | 29.7k | 102.8 |
| CONTROL: d1 London, cap 14.4k, no add + NMB02 | +4026k | 39.1k | -24.2k | -29.2k | +895k | 35.4k | +407k | 33.8k | 103.0 |
| JOINT London R21 + BOTH14 (15) | +4238k | 33.8k | -22.3k | -31.5k | +998k | 32.6k | +463k | 23.2k | 125.3 |
| JOINT London R21 + NMB02 + BOTH14 (15) | +4339k | 33.8k | -19.1k | -31.6k | +1033k | 31.7k | +480k | 27.3k | 128.2 |
| JOINT London R21 + V3C18 (15) | +4365k | 34.4k | -18.7k | -31.8k | +1001k | 30.0k | +452k | 30.0k | 126.8 |
| JOINT London R21 + NMB02 + V3C18 (15) | +4466k | 35.8k | -20.3k | -31.9k | +1037k | 35.8k | +468k | 34.0k | 124.6 |
| Asia add V3C69 x4 | +4290k | 39.5k | -25.8k | -25.4k | +966k | 26.8k | +426k | 26.8k | 108.6 |
| Asia add V3C89 x2 | +4078k | 37.5k | -23.4k | -30.4k | +909k | 30.5k | +416k | 28.4k | 108.7 |
| Asia add OOS7_kagi_20 x3 | +3991k | 37.9k | -24.5k | -25.8k | +911k | 27.3k | +394k | 26.5k | 105.3 |
| Asia add OOS16_tick_300 x4 | +4002k | 36.0k | -25.8k | -28.3k | +881k | 29.9k | +401k | 29.9k | 111.2 |
| NYB14_renko_10 | +3986k | 38.1k | -25.0k | -28.4k | +901k | 31.2k | +407k | 31.2k | 104.7 |
| BOTH14 (15) | +3974k | 37.9k | -23.5k | -27.7k | +886k | 28.6k | +403k | 28.5k | 104.9 |
| BOTH14 (60) | +3939k | 37.9k | -23.5k | -27.7k | +877k | 29.6k | +400k | 29.6k | 104.0 |
| MX22 (15) | +3929k | 38.2k | -26.2k | -30.4k | +863k | 30.4k | +396k | 29.5k | 102.9 |
| V3C18 (15) | +4101k | 37.1k | -19.7k | -29.2k | +890k | 34.1k | +392k | 34.1k | 110.5 |
| V3C18 (60) | +4077k | 37.1k | -19.2k | -29.2k | +892k | 33.5k | +393k | 33.5k | 109.9 |
| Asia Friday half (linear replay, charged-fill trades) | +3860k | 35.7k | -25.8k | -27.4k | +837k | 29.7k | +381k | 29.7k | 108.2 |
## Build keys, single adds (exact set parameters; the London adds change the London stack cap)

- LND07 x1 (London, tag MF21, events HF_LND07, 1 lot, 6,218 signals): ls_mgr rr 1.0, sess LO; joins the London stack-cap tags and the DLC consec N=3 group. The add sets carry the London stack loss cap 14,400 (6R median rule falls from 21,600 once small books are added): CONFOUND CHECKED, see below.
- NMB02 (NY AM, tag MF22, events HF_NMB02, 1 lot, 883 signals): ls_mgr rr 0.5, sess NY; NY AM stack loss cap 28,800 (v85 form: 6R = 36,000 at d1 lots).
- No-entry windows: none (daypart benching not adopted).

## Read of the landed rows (SN Asia / LNB02 / joint London rows finished)

- CONFOUND CLOSED: TL3_EXF_J3_LO_ctrl144_SN (d1 London, stack cap 14,400, no add) = exactly the base (+3,925k / DD 38.2k / ww -24.1k): the tighter London stack cap never binds; London gains come from the books. R21 at 14,400 and at 21,600 differ by 7k income only.
- Joint London R21 (LNC10 1 + LNG01 2 + LNF09 3 + LND07 1): +4,189k / DD 35.1k / score 119.5, ww -26.1k, L26 +971k, L13 +451k; (a) 85 / 73 / 70% (L13 / L26 / all), held-out score 8/10, DD<=base 7/10. With NMB02: +4,290k / 35.4k / 121.2.
- Asia: BOTH14 (15 min) +3,974k / 37.9k / 104.9, held-out 10/10 and 10/10, (a) 92 / 85 / 76%; BOTH14 (60) 9/10; V3C18 (15) +4,101k / 37.1k / 110.5, ww -19.7k, 8/10, (a) 77 / 77 / 67%; MX22 does not pass; LNB02 x2 106.4, 8/10, 61% (marginal).
- Exact joint sums (independent sessions): R21 + NMB02 + BOTH14 (15): +4,339k / DD 33.8k / ww -19.1k / L26 +1,033k / L13 +480k / score 128.2, held-out score 10/10, DD<=base 8/10, (a) 92 / 85 / 73%. R21 + V3C18 (15): +4,365k / 34.4k / 126.8, 9/10 and 8/10. NMB02 + V3C18 does not stack.
- Caveat: all rows in-sample on the same 37 months; the base max DD is one 8-day episode (Mar 2025), part of every lift is an episode effect.

<!-- JOINT_FOLLOWUP -->
## FOLLOW-UP 1: joint J* = London R21 (LNC10 1 + LNG01 2 + LNF09 3 + LND07 1 on d1 London) + NY AM NMB02 + Asia BOTH14 (15 min), size-neutral v84

J*: income +4339k / max DD 33.8k / score 128.2 vs base +3925k / 38.2k / 102.8 (exact sums of independent sessions: TL3_EXF_V84_BOTH14_15_SN + TL3_EXF_R21_LO_joint_SN + TL3_EXF_R16_NY_NMB02_SN + EXS_SN1_NP).

### (1) Full build keys, lots-scaled (every dollar threshold = value at x1 lots x k, per-lot items stay per lot)

**ASIA (v84 Asia + BOTH14 15 min)** = set `TL3_EXF_V84_BOTH14_15_SN` (size-neutral hook dx_sizeneutral on)

| tag | events file | lots (x1) | signals | stop pts median | R = stop x $20 x lots | manager (rr / keys) |
|---|---|---|---|---|---|---|
| MF1 | V84_V84_BOTH14_15_MF1.parquet | 4 | 1256 | 60.0 | 4800 | {"rr": 0.6666666666666666, "cutat": [30, 0.5]} |
| MF2 | V84_V84_BOTH14_15_MF2.parquet | 3 | 1537 | 30.0 | 1800 | {"rr": 4.0, "gb": [0.5, 0.85], "cutat": [15, 0.5]} |
| MF3 | V84_V84_BOTH14_15_MF3.parquet | 4 | 503 | 60.0 | 4800 | {"rr": 2.0, "tr": [0.5, 1.0], "cutat": [15, 0.5]} |
| MF4 | V84_V84_BOTH14_15_MF4.parquet | 8 | 824 | 30.0 | 4800 | {"rr": 0.6666666666666666} |
| MF5 | V84_V84_BOTH14_15_MF5.parquet | 3 | 1371 | 150.0 | 9000 | {"rr": 0.05333333333333334} |

stack loss cap 28800 (= tested, scales x k; 6 x median R = 28800); total lots 22 (cap per lot 1309); sizer thr 0.4 / lo 0.5; DLC {"N": 3, "pause": 0}; zone null; per-stream day caps [3000000000000.0, 3000000000000.0].

**LONDON (R21)** = set `TL3_EXF_R21_LO_joint_SN` (size-neutral hook dx_sizeneutral on)

| tag | events file | lots (x1) | signals | stop pts median | R = stop x $20 x lots | manager (rr / keys) |
|---|---|---|---|---|---|---|
| MF5 | HF_LNC08_x2.parquet | 2 | 562 | 120.0 | 4800 | {"rr": 1.0, "gb": [0.6, 0.67]} |
| MF7 | HF_LNB09_x2.parquet | 2 | 1018 | 60.0 | 2400 | {"rr": 0.6666666666666666, "gb": [0.9, 0.85]} |
| MF9 | HF_LNB07_x3.parquet | 3 | 1317 | 30.0 | 1800 | {"rr": 2.0} |
| MF11 | HF_LNA03_x4.parquet | 4 | 893 | 120.0 | 9600 | {"rr": 1.0} |
| MF13 | HF_LNB04_x2.parquet | 2 | 696 | 120.0 | 4800 | {"rr": 0.5} |
| MF14 | HF_LNH07.parquet | 1 | 1155 | 60.0 | 1200 | {"rr": 1.0} |
| MF6 | HF_LNC10.parquet | 1 | 640 | 60.0 | 1200 | {"rr": 2.0} |
| MF15 | HF_LNG01_x2.parquet | 2 | 912 | 60.0 | 2400 | {"rr": 1.0} |
| MF20 | HF_LNF09_x3.parquet | 3 | 727 | 30.0 | 1800 | {"rr": 2.0} |
| MF21 | HF_LND07.parquet | 1 | 6218 | 120.0 | 2400 | {"rr": 1.0} |

stack loss cap 14400 (= tested, scales x k; 6 x median R = 14400); total lots 21 (cap per lot 686); sizer thr 0.4 / lo 0.5; DLC {"N": 3, "pause": 0}; zone {"MF2": {"dist": 50.0, "act": "Half"}}; per-stream day caps [3000000000000.0, 3000000000000.0].

**NY AM (v85 base + NMB02)** = set `TL3_EXF_R16_NY_NMB02_SN` (size-neutral hook dx_sizeneutral on)

| tag | events file | lots (x1) | signals | stop pts median | R = stop x $20 x lots | manager (rr / keys) |
|---|---|---|---|---|---|---|
| MF1 | FIB_lots4.parquet | 4 | 25009 | 120.0 | 9600 | {"rr": 1.0, "lvf": "/mnt/l2/l2vast/_dynexit/ls/LS_NY_MF1_lv.parquet", "gb": [0.3, 0.75], "ir": {"tstop": [120]}} |
| MF6 | HF_NMC01_x4.parquet | 4 | 676 | 120.0 | 9600 | {"rr": 0.5, "gb": [0.8, 0.3]} |
| MF7 | HF_NMA04.parquet | 1 | 1540 | 60.0 | 1200 | {"rr": 0.6666666666666666, "gb": [0.7, 0.85]} |
| MF8 | HF_NMA06_x5.parquet | 5 | 649 | 60.0 | 6000 | {"rr": 0.6666666666666666} |
| MF11 | HF_NMD03_x8.parquet | 8 | 524 | 15.0 | 2400 | {"rr": 2.6666666666666665} |
| MF22 | HF_NMB02.parquet | 1 | 883 | 120.0 | 2400 | {"rr": 0.5} |

stack loss cap 28800 (= tested, scales x k; 6 x median R = 25200); total lots 23 (cap per lot 1252); sizer thr 0.3 / lo 0.5; DLC none; zone null; per-stream day caps [72000.0, 21600.0].

Lots at ladder k: every stream lots x k (round half up, min 1); stack loss caps and stream day caps x k; NY PM taken unchanged (EX-STOP TL3_EXS_SN{k}_NP). No-entry windows: none. Asia BOTH14 entry delay: signals with entry in [18:00, 18:15) ET dropped (other Asia streams as v84: MX16 15 min, N0122 60 min, MX02 / V3A21 none after v83 rule as in R10 set); fills size-neutral (1-lot touch price).

### (2a) Nested held-out: the pick is made INSIDE the 3 training periods only (per session, independently: the option whose whole-book training score is best and above the base; else the base), then read on the 2 other periods

| training periods | pick (Asia / London / NY AM) | train score pick vs base | TEST score pick | TEST score base | test score above base | test DD <= base | test income - base |
|---|---|---|---|---|---|---|---|
| P012 | BOTH14 15 / R21 joint / NYB14_renko_10 | 71.1 vs 60.1 | 37.2 | 34.2 | YES | YES | +75k |
| P013 | V3C18 15 / R21 joint / NYB14_renko_10 | 78.1 vs 60.7 | 34.1 | 35.4 | no | no | +123k |
| P014 | BOTH14 15 / LND07 / NYB14_renko_10 | 65.5 vs 58.5 | 40.4 | 35.7 | YES | YES | +71k |
| P023 | V3C18 15 / R21 joint / NMB02 | 69.1 vs 56.5 | 42.7 | 36.3 | YES | YES | +213k |
| P024 | MX22 15 / LNF09 / base | 56.7 vs 60.3 | 44.0 | 40.0 | YES | YES | +46k |
| P034 | V3C18 15 / R21 joint / NMB02 | 67.2 vs 55.0 | 53.2 | 37.9 | YES | YES | +222k |
| P123 | V3C18 15 / R21 joint / NYB14_renko_10 | 70.0 vs 55.5 | 41.6 | 44.8 | no | no | +200k |
| P124 | V3C18 15 / LND07 / NYB14_renko_10 | 60.2 vs 52.9 | 50.6 | 40.9 | YES | YES | +128k |
| P134 | V3C18 15 / R21 joint / NYB14_renko_10 | 62.9 vs 54.0 | 50.9 | 43.5 | YES | no | +242k |
| P234 | V3C18 15 / R21 joint / NMB02 | 60.6 vs 49.8 | 51.5 | 43.5 | YES | no | +299k |

Nested held-out: test score above base in 8 / 10 splits, test DD <= base in 6 / 10. Pick frequencies: AS=BOTH14 15 x2, AS=MX22 15 x1, AS=V3C18 15 x7, LO=LND07 x2, LO=LNF09 x1, LO=R21 joint x7, NY=NMB02 x3, NY=NYB14_renko_10 x6, NY=base x1. (The fixed joint J* itself reads 10 / 10 and 8 / 10 non-nested.)

### (2b) Perturbation gate on J* (one change at a time, exact SN sets; gate = score stays above the base 102.8 and DD <= base DD 38.2k, and the change in score is small versus J*)

J* = 128.2; base = 102.8.

| change | income | max DD | worst week | score | score vs J* | passes (score > base and DD <= base DD) |
|---|---|---|---|---|---|---|
| Asia BOTH14 delay 10 min | +4345k | 33.7k | -18.6k | 129.1 | +0.9 | YES |
| Asia BOTH14 delay 20 min | +4336k | 33.8k | -19.1k | 128.1 | -0.1 | YES |
| Asia BOTH14 lots 2 (was 3) | +4323k | 34.6k | -20.9k | 124.9 | -3.3 | YES |
| Asia BOTH14 lots 4 | +4348k | 33.8k | -18.8k | 128.5 | +0.3 | YES |
| London LNC10 lots 2 (was 1) | +4336k | 35.3k | -19.1k | 122.8 | -5.4 | YES |
| London LNG01 lots 1 (was 2) | +4337k | 34.2k | -18.1k | 126.9 | -1.3 | YES |
| London LNG01 lots 3 | +4357k | 35.2k | -19.8k | 123.8 | -4.4 | YES |
| London LNF09 lots 2 (was 3) | +4297k | 33.2k | -19.3k | 129.4 | +1.2 | YES |
| London LNF09 lots 4 | +4356k | 34.6k | -19.1k | 125.8 | -2.4 | YES |
| London LND07 lots 2 (was 1) | +4361k | 34.8k | -18.8k | 125.3 | -2.9 | YES |
| NY AM NMB02 lots 2 (was 1) | +4354k | 38.8k | -19.0k | 112.1 | -16.1 | no |

Perturbation: 10 of 11 completed rows pass.

### (3) Ladder of J* (size-neutral exact; all three sessions rebuilt at lots x k, caps x k; NY PM from EX-STOP TL3_EXS_SN{k}_NP)

| k | income | max DD | worst week | score | income at DD 38.2k (linear in size) | v84 base ladder income (EX-STOP SN, same k) | base income at DD 38.2k |
|---|---|---|---|---|---|---|---|
| 1 | +4339k | 33.8k | -19.1k | 128.2 | +4897k | +3925k | +3925k |
| 2 | +8154k | 73.7k | -38.6k | 110.6 | +4225k | +7637k (DD 77.8k) | +3752k |
| 3 | +12305k | 98.0k | -57.7k | 125.5 | +4795k | +11314k (DD 115.2k) | +3750k |
| 5 | +20008k | 185.2k | -96.4k | 108.0 | +4127k | +18585k (DD 192.3k) | +3692k |

Income at DD 38.2k = income x 38.2k / row max DD (DD is linear in lots when size-neutral, the ladder shows how close to linear it is): J* x1 gives +4897k at DD 38.2k against the base +3925k, i.e. +24.8%.

### (4) Weekly P&L, last 26 weeks: J* vs v84 base (size-neutral exact, k)

| week ending | v84 | J* | J* - v84 |
|---|---|---|---|
| 2026-11-01 | -7.0 | +8.2 | +15.1 |
| 2026-10-25 | +48.2 | +42.4 | -5.8 |
| 2026-10-18 | -5.5 | -0.9 | +4.6 |
| 2026-10-11 | +38.4 | +35.4 | -3.1 |
| 2026-10-04 | +30.2 | +41.8 | +11.5 |
| 2026-09-27 | +61.0 | +83.1 | +22.1 |
| 2026-09-20 | +38.8 | +60.7 | +21.9 |
| 2026-09-13 | -11.1 | -4.9 | +6.2 |
| 2026-09-06 | +47.4 | +41.7 | -5.6 |
| 2026-08-30 | +38.7 | +38.3 | -0.4 |
| 2026-08-23 | +35.9 | +40.8 | +4.9 |
| 2026-08-16 | +31.3 | +35.7 | +4.4 |
| 2026-08-09 | +44.2 | +57.7 | +13.5 |
| 2026-08-02 | +63.3 | +75.0 | +11.6 |
| 2026-07-26 | +33.9 | +42.1 | +8.3 |
| 2026-07-19 | +21.3 | +34.4 | +13.1 |
| 2026-07-12 | +57.7 | +56.9 | -0.8 |
| 2026-07-05 | +12.0 | +0.2 | -11.8 |
| 2026-06-28 | -12.2 | +4.6 | +16.8 |
| 2026-06-21 | +30.9 | +38.8 | +8.0 |
| 2026-06-14 | +18.6 | +13.6 | -5.0 |
| 2026-06-07 | +37.2 | +46.0 | +8.8 |
| 2026-05-31 | +45.9 | +52.7 | +6.8 |
| 2026-05-24 | +54.6 | +69.6 | +15.0 |
| 2026-05-17 | +58.0 | +55.4 | -2.6 |
| 2026-05-10 | +48.0 | +64.1 | +16.1 |

Last 26 weeks: v84 +860k, J* +1033k; J* better in 18 of 26 weeks; worst of last 26: v84 -12.2k, J* -4.9k; last 13: v84 +391k, J* +480k.
## FOLLOW-UP 2: FINAL ROW F = Asia v84 + BOTH14 (15 min) + London R21 + NY AM R22 joint (NME03 x2 + NMC10 x2 + NYC27 x3) + NY PM d1, size-neutral exact

F: income +4899k / max DD 37.6k / worst week -24.2k / score 130.4 vs v84 base +3925k / 38.2k / -24.1k / 102.8.

### Perturbation gate on F (one change at a time; the perturbed session set is swapped into F; the J* London / Asia perturbation sets are valid here because those sessions are identical; keys: BOTH14 target one step, the other new books carry no G keep / arm keys; each pass = score > base and DD <= base DD)

| change | income | max DD | worst week | score | score vs F | passes |
|---|---|---|---|---|---|---|
| Asia BOTH14 delay 10 min | +4906k | 37.6k | -24.2k | 130.6 | +0.2 | YES |
| Asia BOTH14 delay 20 min | +4896k | 37.6k | -24.2k | 130.3 | -0.1 | YES |
| Asia BOTH14 target 6 pt (key one step down) | +4882k | 38.1k | -24.4k | 128.2 | -2.2 | YES |
| Asia BOTH14 target 10 pt (one step up) | +4890k | 38.8k | -24.1k | 126.1 | -4.3 | no |
| Asia BOTH14 lots 2 | +4883k | 37.4k | -24.4k | 130.6 | +0.2 | YES |
| Asia BOTH14 lots 4 | +4909k | 37.4k | -24.2k | 131.2 | +0.8 | YES |
| London LNC10 lots 2 | +4897k | 38.1k | -23.6k | 128.6 | -1.8 | YES |
| London LNG01 lots 1 | +4898k | 36.9k | -24.4k | 132.6 | +2.2 | YES |
| London LNG01 lots 3 | +4918k | 38.0k | -27.1k | 129.5 | -0.9 | YES |
| London LNF09 lots 2 | +4858k | 37.0k | -24.6k | 131.4 | +1.0 | YES |
| London LNF09 lots 4 | +4916k | 37.6k | -24.2k | 130.9 | +0.5 | YES |
| London LND07 lots 2 | +4922k | 36.8k | -23.9k | 133.6 | +3.2 | YES |
| NY AM NME03 lots 1 | +4846k | 37.6k | -24.3k | 129.0 | -1.4 | YES |
| NY AM NME03 lots 3 | +5118k | 46.2k | -29.3k | 110.9 | -19.6 | no |
| NY AM NMC10 lots 1 | +4868k | 37.6k | -25.1k | 129.6 | -0.8 | YES |
| NY AM NMC10 lots 3 | +5047k | 38.5k | -27.1k | 131.0 | +0.6 | no |
| NY AM NYC27 lots 2 | +4804k | 39.8k | -22.5k | 120.6 | -9.8 | no |
| NY AM NYC27 lots 4 | +4938k | 40.8k | -26.7k | 120.9 | -9.5 | no |

Perturbation: 13 of 18 completed rows pass.

### Ladder of F (sessions rebuilt at lots x k, caps x k; NY PM EX-STOP TL3_EXS_SN{k}_NP)

| k | income | max DD | worst week | score | income at DD 38.2k | v84 base ladder income at DD 38.2k |
|---|---|---|---|---|---|---|
| 1 | +4899k | 37.6k | -24.2k | 130.4 | +4982k | +3925k |
| 2 | +9300k | 79.3k | -46.4k | 117.3 | +4483k | +3752k |
| 3 | +14003k | 110.2k | -69.6k | 127.1 | +4855k | +3750k |
| 5 | +22720k | 183.9k | -116.0k | 123.6 | +4721k | +3692k |

### Episode check: the gain is not only the Mar 2025 / Apr 2024 episodes

Largest drawdown episodes of the v84 base (peak day -> trough day, depth): 2025-03-18 -> 2025-03-26 38.2k; 2024-03-17 -> 2024-04-01 36.6k; 2026-03-10 -> 2026-03-25 35.6k. Same for F: 2026-06-30 -> 2026-07-06 37.6k; 2024-06-05 -> 2024-06-27 36.6k; 2023-10-02 -> 2023-10-10 35.1k.

| windows removed (P&L set to 0 on those days in the row AND the base) | base score | F score | F / base | base DD | F DD |
|---|---|---|---|---|---|
| none | 102.8 | 130.4 | +26.9% | 38.2k | 37.6k |
| Mar 2025 (2025-03-10..2025-03-31) | 104.0 | 126.6 | +21.8% | 36.6k | 37.6k |
| Apr 2024 (2024-04-01..2024-04-30) | 100.4 | 128.4 | +27.9% | 38.2k | 37.6k |
| both Mar 2025 and Apr 2024 | 104.3 | 124.5 | +19.4% | 35.6k | 37.6k |
## FOLLOW-UP 3: perturbation gate on EX-FIT final rows (size-neutral exact; one change at a time; pass = score above base 102.8, DD <= base 38.2k, and score within 10% of the row; London adds carry no G keys on the INCOME-FIRST row; keys one step = BOTH14 target 6 / 10 pt, the other new books have no keep / arm key)

### SCORE-FIRST (London d1): income +4635k / DD 33.6k / worst week -24.0k / score 138.1

| change | income | max DD | worst week | score | vs row | passes |
|---|---|---|---|---|---|---|
| Asia BOTH14 delay 10 min | +4642k | 33.6k | -24.0k | 138.2 | +0.2 | YES |
| Asia BOTH14 delay 20 min | +4632k | 33.6k | -24.0k | 138.0 | -0.1 | YES |
| Asia BOTH14 target 6 pt (key one step down) | +4618k | 34.1k | -24.1k | 135.4 | -2.6 | YES |
| Asia BOTH14 target 10 pt (one step up) | +4626k | 35.9k | -24.7k | 128.7 | -9.4 | YES |
| Asia BOTH14 lots 2 | +4619k | 32.5k | -24.1k | 142.0 | +3.9 | YES |
| Asia BOTH14 lots 4 | +4644k | 33.4k | -24.0k | 139.0 | +0.9 | YES |
| NY AM NME03 lots 1 | +4582k | 33.6k | -24.1k | 136.5 | -1.6 | YES |
| NY AM NME03 lots 3 | +4854k | 42.2k | -28.5k | 115.1 | -23.0 | no |
| NY AM NMC10 lots 1 | +4604k | 33.6k | -24.3k | 137.1 | -0.9 | YES |
| NY AM NMC10 lots 3 | +4783k | 35.0k | -26.8k | 136.5 | -1.5 | YES |
| NY AM NYC27 lots 2 | +4540k | 34.5k | -23.9k | 131.7 | -6.4 | YES |
| NY AM NYC27 lots 4 | +4674k | 33.8k | -25.9k | 138.3 | +0.3 | YES |

SCORE-FIRST (London d1): 11 of 12 completed perturbations pass.

### INCOME-FIRST (London R28 noG): income +4872k / DD 36.5k / worst week -21.6k / score 133.4

| change | income | max DD | worst week | score | vs row | passes |
|---|---|---|---|---|---|---|
| Asia BOTH14 delay 10 min | +4878k | 36.5k | -21.6k | 133.6 | +0.2 | YES |
| Asia BOTH14 delay 20 min | +4869k | 36.5k | -21.6k | 133.4 | -0.1 | YES |
| Asia BOTH14 target 6 pt (key one step down) | +4854k | 37.0k | -22.8k | 131.1 | -2.3 | YES |
| Asia BOTH14 target 10 pt (one step up) | +4862k | 37.7k | -21.4k | 128.9 | -4.6 | YES |
| Asia BOTH14 lots 2 | +4856k | 36.3k | -21.7k | 133.6 | +0.2 | YES |
| Asia BOTH14 lots 4 | +4881k | 36.4k | -21.6k | 134.3 | +0.8 | YES |
| NY AM NME03 lots 1 | +4818k | 36.5k | -21.7k | 132.0 | -1.5 | YES |
| NY AM NME03 lots 3 | +5091k | 45.1k | -26.0k | 112.8 | -20.6 | no |
| NY AM NMC10 lots 1 | +4840k | 36.5k | -21.8k | 132.6 | -0.9 | YES |
| NY AM NMC10 lots 3 | +5019k | 37.5k | -24.4k | 133.9 | +0.5 | YES |
| NY AM NYC27 lots 2 | +4776k | 38.8k | -19.9k | 123.1 | -10.3 | no |
| NY AM NYC27 lots 4 | +4910k | 36.8k | -23.4k | 133.3 | -0.1 | YES |
| London LNC10 lots 2 | +4869k | 37.0k | -21.9k | 131.4 | -2.0 | YES |
| London LNF09 lots 2 | +4836k | 35.9k | -21.9k | 134.7 | +1.2 | YES |
| London LNF09 lots 4 | +4888k | 36.5k | -21.6k | 133.9 | +0.5 | YES |
| London LND07 lots 2 | +4896k | 35.8k | -23.5k | 136.8 | +3.4 | YES |

INCOME-FIRST (London R28 noG): 14 of 16 completed perturbations pass.

