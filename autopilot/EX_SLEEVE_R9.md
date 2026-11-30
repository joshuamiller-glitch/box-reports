# EX_SLEEVE_R9 (agent EX-SLEEVE, 30 Nov 2026 ~13:15Z; research only): sleeve stress (bootstrap), loss clustering vs the regular set, rebase on the v47 all-day row, mixed lots

Labels: EXACT engine, CAUSAL (+1 s), IN-SAMPLE, additive legs (each leg its own exact run). **Base row ids on every all-day number** (EX_JOINT.md "THE v47 ALL-DAY REGULAR ROW", p484 basis = gross - $4.84 x lots, exit day ET + 7 h, Mon-Sun weeks, windows from 2023-09): regular = NY AM `TL3_DX_NY_SBK4_K1T30` + Asia `TL3_DX_AS_LATE_off` + NY PM `TL3_DX_NP_SBK2_F2` + London **`TL3_DX_LO_EXJ_V47nonft`** (v47 without NFT; bit-identical to TB0, and to what my rounds 8 used) or **`TL3_DX_LO_EXJ_V47`** (with NFT=10/20, semantics unconfirmed by the relay). Sleeve v47 = `TL3_DX_NY_IRSVIRZN96150_swm5_5_05c300_A` (NY09 6/150 swing300 market) + `TL3_DX_NY_EXSNY06D_tgt5_A` (NY06-D 5/150) + `TL3_DX_AS_IRX_Z06_A` (AS02) + `TL3_DX_NP_IRZ_NP_6_150_A` (NP01) + `TL3_DX_AS_EXSF006_stp150_A` (F006 25/150), 2 lots, day cap $3,000 per book per day (post-hoc, closed P&L), Y03 / F005 / AS06 OFF. Note on EX_JOINT's remark that my F006 set is the open-time convention: `EXSF006_stp150` is built from the STORED 662 events (round 5); its $120.4k on the p484 basis against $123.9k on the engine-fee basis is the fee difference ($4.84 per lot vs $2.36 per 2-lot trade), not a convention difference. Scripts code/ex_sleeve/r9.py, r9lots.py.

## 1. The v47 sleeve's all-day contribution, rebased on the true row ids (income / max DD / worst week / weekly DD)
| window | `V47nonft` regular only | `V47nonft` + sleeve | `V47` (NFT) regular only | `V47` (NFT) + sleeve |
|---|---|---|---|---|
| ALL 2023-09..2026-10 | 4,589,502 / -98,342 / -56,445 / -65,438 | **4,888,139 / -96,894 / -57,141 / -57,141** | 4,491,600 / -100,713 / -66,999 / -66,999 | **4,790,236 / -99,266 / -67,695 / -67,695** |
| EARLIER ..2025-09 | 2,182,116 / -83,821 / -54,934 / -76,658 | 2,351,861 / -83,414 / -56,413 / -71,688 | 2,175,306 / -85,256 / -55,406 / -78,962 | 2,345,050 / -84,849 / -51,282 / -75,346 |
| LATER 2025-10.. | 2,407,386 / -98,342 / -56,445 / -65,438 | 2,536,278 / -96,894 / -57,141 / -57,141 | 2,316,294 / -100,713 / -66,999 / -66,999 | 2,445,186 / -99,266 / -67,695 / -67,695 |
| 2026 (Jan-Oct) | 1,978,700 / -98,342 / -56,445 / -65,438 | 2,095,267 / -96,894 / -57,141 / -57,141 | 1,914,477 / -100,713 / -66,999 / -66,999 | 2,031,044 / -99,266 / -67,695 / -67,695 |
| L6M 2026-05..10 | 1,731,194 / -53,509 / -31,517 / -31,517 | 1,784,912 / -52,297 / -30,305 / -30,305 | 1,684,679 / -52,418 / -28,004 / -28,004 | 1,738,397 / -51,205 / -26,664 / -26,664 |
| L3M 2026-08..10 | 565,387 / -53,509 / -31,517 / -31,517 | 586,757 / -52,297 / -30,305 / -30,305 | 518,203 / -52,418 / -27,877 / -27,877 | 539,573 / -51,205 / -26,664 / -26,664 |
**Contribution of the sleeve (plus minus regular):** `V47nonft`: ALL +$298,637 income (+6.5%), max DD +$1,448 shallower, worst week $696 DEEPER, weekly DD +$8,297 shallower; L6M +$53,718 / DD +$1,212 / worst week +$1,212 / weekly DD +$1,212; L3M +$21,370 / same $1.2k. `V47` (NFT): ALL +$298,636 / DD +$1,447 / worst week -$696 / weekly DD -$696; L6M +$53,718 / +$1,213 / +$1,340 / +$1,340. (The sleeve alone, p484 from 2023-09: +$298,636 / -$11,123 / -$6,786 / -$9,026.) **The ALL-months worst week is the same week in both bases (2-8 Feb 2026), where the sleeve adds a small loss (-$696: F006 -$2,079, AS02 -$194; NY09 +$1,382, NY06-D +$195).**

## 2. Sleeve stress: bootstrap of the weekly and daily P&L (v47 sleeve alone, and the regular with it)
167 Mon-Sun weeks from 2023-09: sleeve weekly mean +$1,788, sd $2,576, worst -$6,786; 1.2% of weeks below -$5k, 0% below -$7.5k. A week-level bootstrap cannot produce a week worse than the history (-$6,786), so the main stress uses the DAILY series (831 trading days; weekend P&L folded into the next weekday), 52-week paths, 20,000 draws, block = 1 / 3 / 5 days; weekly-block versions in the table for reference.
| sleeve alone, 52-week paths | worst week p50 / p5 / p1 | max DD (weekly equity) p50 / p5 / p1 | P(any week < -$5k / -$7.5k / -$10k) | 12-month P&L p5 |
|---|---|---|---|---|
| days iid | -5,476 / -9,491 / -11,608 | -6,870 / -13,617 / -17,778 | 60.6% / 17.8% / **3.5%** | +$59.9k |
| 3-day blocks | -5,005 / -8,561 / -10,861 | -6,339 / -12,182 / -15,888 | 50.1% / 11.9% / 1.7% | +$62.0k |
| 5-day blocks | -5,570 / -7,206 / -7,206 | -6,244 / -11,601 / -15,092 | 56.7% / 0 / 0 | +$61.8k |
| weeks iid / 4-week blocks | -4,171 / -6,786 / -6,786 | -5,181 / -10,235 (iid), -9,503 (blocks) / -13,541 | 0 for -$10k | +$62.1k (iid) / +$66.5k |
**P(sleeve week below -$10k within a year) is about 2-4% under day-level resampling and 0% in the history; the 12-month P&L 5th percentile is +$60-62k and no 12-month path in 20,000 is a loss.** Regular alone vs regular + sleeve (52-week paths, days iid / 3-day blocks):
| base row id | set | worst week p50 / p5 | max DD p50 / p5 / p1 | P(any week < -$60k / -$70k / -$80k) | 12-month P&L p5 |
|---|---|---|---|---|---|
| `V47nonft` | regular | -60,545 / -95,207 (iid); -62,749 / -101,639 (3-day) | -81,294 / -154,939 / -201,042 ; -83,115 / -160,997 / -211,021 | 51.3% / 30.1% / 16.0% ; 55.7% / 35.4% / 20.3% | +$937k ; +$924k |
| `V47nonft` | regular + sleeve | -59,223 / -93,510 ; -60,897 / -99,205 | -77,449 / -146,135 / -187,044 ; -78,857 / -150,263 / -195,165 | 48.3% / 28.1% / 14.1% ; 51.9% / 31.8% / 17.7% | +$1,030k ; +$1,019k |
| `V47` (NFT) | regular | -60,700 / -94,399 ; -61,697 / -102,098 | -82,610 / -156,840 / -204,280 ; -82,079 / -158,627 / -207,084 | 51.7% / 30.7% / 16.0% ; 53.8% / 33.7% / 19.5% | +$906k ; +$906k |
| `V47` (NFT) | regular + sleeve | -59,584 / -93,618 ; -60,143 / -99,254 | -78,667 / -147,823 / -193,561 ; -77,840 / -150,015 / -196,025 | 49.0% / 28.5% / 14.5% ; 50.2% / 31.0% / 17.3% | +$1,001k ; +$990k |
(Weekly-block bootstraps, which cannot exceed the observed worst week, agree on direction: regular + sleeve 52-week max DD p50 -$57.1k vs regular -$58.3k at 4-week blocks, p5 -$96.2k vs -$103.9k.) **Reading: the sleeve shifts the whole distribution up, it does not remove the tail: P(a week below -$70k within a year) falls from 30% to 28% (iid days) and the 1st-percentile max DD from -$201k to -$187k; worst-week p5 improves by about $1.7k; the 12-month P&L 5th percentile rises by $92k-$95k, i.e. the sleeve's value is income and a shallower typical drawdown, not tail insurance.** Caveat: day-level resampling destroys the weekly clustering of the strategies; block 3 recovers part of it.

## 3. Loss clustering: do the sleeve's bad weeks coincide with the regular's? (weekly P&L, 167 weeks from 2023-09)
| base row id | Pearson / Spearman, weekly sleeve vs regular | worst 5 / 10 / 20 regular weeks: sleeve mean (overall mean +$1,788) | sleeve negative in | P(sleeve in bottom q \| regular in bottom q) for q = 5% / 10% / 20% (independence 5 / 10 / 20) |
|---|---|---|---|---|
| `V47nonft` | +0.010 / +0.059 | +$823 / +$1,175 / +$2,032 | 2 of 5 / 3 of 10 / 5 of 20 | 11% / 12% / 21% |
| `V47` (NFT) | +0.018 / +0.051 | +$1,109 / +$1,175 / +$1,060 | 2 of 5 / 3 of 10 / 6 of 20 | 11% / 12% / 21% |
Correlation of the sleeve with each session's weekly P&L (`V47nonft`): NY AM -0.05, Asia +0.13 (Spearman +0.15), NY PM -0.06, London +0.04; by book: NY09 +0.03, NY06-D +0.04, AS02 +0.13 (Spearman +0.26, the only book with a visible link: Asia), NP01 -0.06, F006 -0.05. **The regular set's five worst weeks (`V47nonft`): 2-8 Feb 2026 regular -$56,445 sleeve -$696; 12-18 May 2025 -$54,934 / +$4,125; 16-22 Sep 2024 -$53,731 / -$2,682 (F006 -$4,064); 16-22 Mar 2026 -$48,438 / +$892; 27 Oct-2 Nov 2025 -$45,367 / +$2,478: the sleeve is positive in 3 of 5, and its sum over the five weeks is +$4,117; the sleeve's own five worst weeks (5-11 Oct 2026 -$6,786 AS02 + F006; 2-8 Oct 2023 -$5,181; 10-16 Feb 2025 -$4,171; 2-8 Jun 2025 -$3,450; 16-22 Sep 2024 -$2,682) coincide with a regular-set loss in 3 of the 5 (the regular was -$6.2k, -$30.8k and -$53.7k in those weeks and +$74k in the worst sleeve week, 5-11 Oct 2026).** Tail dependence is weak (11% vs 5% at the 5% tail is one week of nine: 16-22 Sep 2024, driven by F006). **The claim "the sleeve diversifies the regular set" holds: weekly correlation about 0, no meaningful tail dependence, positive in 3 of the regular's 5 worst weeks; the one shared bad week is 16-22 Sep 2024 (F006 -$4.1k).** Limits: 8-10 weeks in the tails; additive legs; one history.

## 4. Mixed IR lots at market entry on the true base rows (2 / 4 / 6 per book; day cap scaled 0.5 x 150 x lots x $20 per book; all-day income / max DD / worst week / weekly DD, ALL 2023-09..)
Rows used: NY09 `..._swm5_5_05c300_A` (2) / `EXSNY09S_l4,l6`; NY06-D `EXSNY06D_tgt5_A` (2) / `EXSNY06D5_l4,l6`; AS02 `IRX_Z06_A` / `EXSAS02_l4,l6`; NP01 `IRZ_NP_6_150_A` / `EXSNP01_l4,l6`; F006 `EXSF006_stp150_A` / `EXSF0065_l4,l6` (events with lots 4 and 6, same engine book walk).
**Single-book steps from the 2-lot sleeve (change in income / max DD / worst week / weekly DD; + = shallower):**
| step | `V47nonft` | `V47` (NFT) |
|---|---|---|
| NY09 4 lots | +$68,237 / +$456 / +$969 / +$969 | +$68,237 / +$456 / +$1,377 / +$1,377 |
| NY09 6 lots | +$136,884 / +$921 / +$1,189 / +$1,189 | +$136,884 / +$921 / +$2,779 / +$2,779 |
| NY06-D 4 / 6 | +$43,580 / +$180 / +$180 / +$180 ; +$86,828 / +$381 / +$381 / +$381 | same |
| AS02 4 / 6 | +$15,651 / -$219 / -$219 / -$1,906 ; +$21,341 / -$458 / -$458 / -$5,675 | +$15,651 / -$219 ; +$21,341 / -$458 |
| NP01 4 / 6 | +$27,666 ; +$54,482 / no change in any drawdown | same |
| F006 4 lots | +$117,381 / +$990 / **-$3,375** / -$3,375 | +$117,381 / +$990 / -$2,099 / -$2,099 |
| F006 6 lots | +$226,843 / +$1,986 / **-$7,494** / -$7,494 | +$226,843 / +$1,986 / -$4,204 / -$4,204 |
(Reading: NY09, NY06-D and NP01 can be sized up for free on every drawdown number; AS02 gives income at a slightly deeper DD; **F006 is the only book that deepens the all-day worst week with lots (its 2-8 Feb 2026 loss scales: -$2,079 at 2 lots), while helping max DD.**)
**Combos (lots in the order NY09, NY06-D, AS02, NP01, F006):**
| lots | `V47nonft` ALL | L6M | L3M | 2026 | `V47` (NFT) ALL |
|---|---|---|---|---|---|
| 2, 2, 2, 2, 2 (as coded) | 4,888,139 / -96,894 / -57,141 / -57,141 | 1,784,912 / -52,297 / -30,305 | 586,757 / -52,297 / -30,305 | 2,095,267 / -96,894 / -57,141 | 4,790,236 / -99,266 / -67,695 / -67,695 |
| **6, 6, 2, 6, 2** | **5,166,333 / -95,592 / -54,576 / -54,576** | | | | 5,068,430 / -97,964 / -64,535 / -64,535 |
| 6, 6, 2, 4, 2 | 5,139,517 / -95,592 / -55,276 | | | | 5,041,615 / -97,964 / -64,535 |
| 4, 4, 2, 4, 4 | 5,145,002 / -95,268 / -59,601 / -59,601 | 1,835,049 / -50,285 / -28,293 | 607,565 / -50,285 / -28,293 | 2,200,172 / -95,268 / -57,683 | 5,047,100 / -97,640 / -68,237 |
| 6, 6, 2, 4, 4 | 5,256,898 / -94,602 / -59,380 / -59,380 | 1,857,470 / -49,297 / -27,216 | 619,335 / -49,297 / -27,216 | 2,240,312 / -94,602 / -56,081 | 5,158,996 / -96,974 / -66,635 |
| 4, 4, 4, 4, 4 | 5,160,654 / -95,487 / -59,140 / -59,140 | 1,838,099 / -51,139 / -29,147 | 607,902 / -51,139 / -29,147 | 2,197,503 / -95,487 / -57,902 | 5,062,751 / -97,859 / -68,456 |
| 6, 6, 2, 6, 6 (best max DD) | 5,393,175 / -93,607 / -62,798 / -62,798 | | | | 5,295,273 / -95,978 / -68,739 |
**Drawdown first (the sleeve all-day on the true row): NY09 6, NY06-D 6, NP01 6, AS02 2, F006 2 is the best on weekly DD and worst week and still +$278k of income over the 2-lot sleeve: `V47nonft` $5,166,333 / max DD -$95,592 / worst week -$54,576 (the 2-lot sleeve is -$57,141 and the regular alone -$56,445) / weekly DD -$54,576; `V47` (NFT) $5,068,430 / -$97,964 / -$64,535 / -$64,535 (2-lot sleeve -$67,695).** F006 at 4 or 6 lots buys $117-227k of income and $1-2k of max DD at a $2-8k deeper worst week: the choice depends on whether the worst week or the max DD leads; max DD is best at F006 6 lots (-$93.6k) but the worst week is then -$62.8k. AS02 stays at 2 lots (book-walk cost, round 1). All numbers additive legs; sleeve alone at the 6-6-2-6-2 lots is about 2.2x the 2-lot sleeve in risk (worst sleeve week about -$14k, see round 1 linearity).
