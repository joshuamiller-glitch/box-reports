# EX_V105_NYSETS (EX-NYPM, 4 Dec 2026, order 1545Z 3C): NY AM and NY PM replacement SETS judged on the last 6 months first

Method (code/nypm/sets_pool.py, sets_select.py, build_sets_exact.py). Pool = every exact 1-lot cell TL3_HF_* with 36 months landed whose entries are >= 70% in the session window: 169 NY AM cells (165 after dropping L2-named cells) and 72 NY PM cells (+ the current books NP-BOND, NP-DOW, NY-FIB as pseudo cells from the exact sets). This is the exact-landed part of the screened pool, not the whole 1,073: cells without 36 months of exact runs are not in it. Daily series end 2026-10-31 (the exact history; the forward weeks to 2 Dec are not in these series), Nov 2025 zeroed. Periods: H0 = 2026-05-01..10-31 (last 6 months), H1 = 2025-10-31..2026-04-30, H2 = 2025-05-01..10-30, H3 / H4 older. EQUAL RISK: every candidate set has the same gross risk per entry set as the current one: sum of lots x stop points x $20 (NY PM $26,000 for DOW 6 + BOND 4 + NPA02 4 + NPA10 2 lots; NY AM $26,400 for FIB 2 + NMC01 4 + NMA04 1 + NMA06 5 + NMD03 16), split equally over the n books of the set (NY PM n = 4, NY AM n = 5), each book at lots = share / (stop x $20). SELECTION = greedy forward on H0: add the cell that maximises the H0 income / DD of the equal-risk sum, pairwise H0 correlation <= 0.7. Series are linear sums of the 1-lot exact cell series (no layers); the best sets are then run exact (TL3_EXN_SETS_*).


### NY PM: equal-risk (gross risk per entry set = 26000$ = current set lots x stop x $20); pool 74 cells; picked on H0 = 2026-05-01..10-31
current set ['NPDOW', 'NPBOND', 'NPA02', 'NPA10']
best H0 set ['NPB06', 'NPD28', 'NPB07', 'NPDOW']  lots {'NPB06': 2.7, 'NPD28': 21.7, 'NPB07': 5.4, 'NPDOW': 4.1}
| set | H0 income / DD / ww | H1 income / DD | H2 income / DD | H3 / H4 income | full-history income / DD / ww (in-sample for the best set) |
|---|---|---|---|---|---|
| current | +217k / 46.1k / -20.7k | +178k / 54.8k | +187k / 46.0k | +190k / +189k | +1120k / 54.8k / -27.2k |
| best H0 set | +226k / 16.0k / -9.3k | +149k / 41.4k | +136k / 52.6k | +100k / +283k | +961k / 90.7k / -53.1k |
rank of each current book among the 74 pool cells by its own H0 score (1 = best): {'NPDOW': 7, 'NPBOND': 35, 'NPA02': 33, 'NPA10': 63}
BIWEEKLY RE-PICK (trailing 183 days, 14-day hold, 68 re-picks from 2024-04-01): walk +633k DD 92.4k ww -33.1k | current set fixed (equal-risk, same dates) +1004k DD 54.8k ww -27.2k
share of re-picks in which each current book is selected: {'NPDOW': '13%', 'NPBOND': '26%', 'NPA02': '0%', 'NPA10': '19%'}
most selected replacement cells (share of re-picks): {'NPBOND': '26%', 'NPA10': '19%', 'NPB06': '19%', 'G310': '16%', 'G345': '16%', 'NPDOW': '13%', 'NPD19': '13%', 'NPD28': '13%'}
last re-pick (2026-10-26): ['NPB06', 'NPD28', 'NPB07', 'NPC04']

### NY AM: equal-risk (gross risk per entry set = 26400$ = current set lots x stop x $20); pool 165 cells; picked on H0 = 2026-05-01..10-31
current set ['NYFIBcorr', 'NMC01', 'NMA04', 'NMA06', 'NMD03']
best H0 set ['NYC20', 'NYC13', 'NMC06', 'NYQ6_L3_renko_14', 'PCD03_x']  lots {'NYC20': 1.8, 'NYC13': 1.8, 'NMC06': 17.6, 'NYQ6_L3_renko_14': 2.2, 'PCD03_x': 17.6}
| set | H0 income / DD / ww | H1 income / DD | H2 income / DD | H3 / H4 income | full-history income / DD / ww (in-sample for the best set) |
|---|---|---|---|---|---|
| current | +544k / 31.6k / -13.9k | +367k / 41.2k | +419k / 44.3k | +257k / +296k | +2080k / 93.7k / -31.1k |
| best H0 set | +653k / 17.7k / -17.7k | +362k / 50.0k | +292k / 53.9k | +234k / +186k | +1619k / 189.9k / -48.6k |
rank of each current book among the 165 pool cells by its own H0 score (1 = best): {'NYFIBcorr': 130, 'NMC01': 26, 'NMA04': 13, 'NMA06': 2, 'NMD03': 19}
BIWEEKLY RE-PICK (trailing 183 days, 14-day hold, 68 re-picks from 2024-04-01): walk +1131k DD 81.6k ww -35.2k | current set fixed (equal-risk, same dates) +1945k DD 93.7k ww -31.1k
share of re-picks in which each current book is selected: {'NYFIBcorr': '16%', 'NMC01': '19%', 'NMA04': '0%', 'NMA06': '14%', 'NMD03': '0%'}
most selected replacement cells (share of re-picks): {'OFX90': '51%', 'NMC01': '19%', 'NK2': '17%', 'NMB09': '16%', 'NYFIBcorr': '16%', 'NMA09': '16%', 'NMB08': '14%', 'NMA06': '14%'}
last re-pick (2026-10-26): ['NYC20', 'NYC13', 'NYC2', 'PCA04_m1', 'G344']

## Reading (first pass, linear equal-risk; exact whole-book rows below when the sets land)
- NY PM: the best H0 set (NPB06 x3 + NPD28 x22 + NPB07 x5 + NP-DOW) earns +226k in H0 against +217k for the current set with a 16.0k DD against 46.1k and a ww of -9.3k against -20.7k, and then fails the two prior periods: H1 +149k / DD 41.4k vs +178k, H2 +136k / DD 52.6k vs +187k / DD 46.0k, full history +961k / DD 90.7k vs +1,120k / 54.8k. Josh's discipline (pick on 6 months, check the two before) rejects it: a set picked on H0 does not carry back. NPD28 has a 15-point stop (target 15), so equal risk needs 22 lots; NPB06 120 / 60 and NPB07 60 / 40: the set mixes tight-stop books at many lots with wide-stop books. NY AM best set: NMC06 and PCD03_x have 15-point stops (18 lots each), NYC20 / NYC13 150-point stops with a 12-point target (2 lots), NYQ6_L3 120 / 60.
- NY AM: the best H0 set (NYC20 + NYC13 + NMC06 x18 + NYQ6_L3_renko_14 + PCD03_x x18) earns +653k vs +544k in H0 with DD 17.7k vs 31.6k and ww -17.7k vs -13.9k; H1 +362k vs +367k (DD 50.0k vs 41.2k), H2 +292k vs +419k (DD 53.9k vs 44.3k), full history +1,619k / DD 189.9k vs +2,080k / 93.7k. The same: wins the pick window, loses both prior ones.
- BIWEEKLY RE-PICK (greedy on the trailing 183 days every 14 days, 68 re-picks from 2024-04-01), discrete SET version: NY PM walk +633k / DD 92.4k / ww -33.1k vs the current set fixed +1,004k / DD 54.8k / ww -27.2k; NY AM walk +1,131k / DD 81.6k / ww -35.2k vs fixed +1,945k / DD 93.7k / ww -31.1k (walk DD 12.9k lower but income 42% lower, ww worse). Discrete re-picking does NOT beat the fixed current sets on NY PM, and on NY AM it trades 42% of the income for 13% lower DD: the re-pick is noisy (set membership changes by 3 to 5 of 5 books per re-pick).
- Which current books fail the recent-window selection: NY PM: NPA10 (rank 63 of 74 on its own H0 score; selected in 19% of re-picks), NP-BOND (35th; 26%), NPA02 (33rd; 0% of re-picks), NP-DOW (7th; 13%). NY AM: NY-FIBcorr (rank 130 of 165; selected 16%), NMA04 (13th on H0 but 0% of re-picks), NMD03 (19th; 0%), NMC01 (26th; 19%), NMA06 (2nd; 14%). What replaced them most often: NY PM: NPB06 (19%), G310 / G345 (16% each), NPD19 and NPD28 (13%); NY AM: OFX90 (51% of re-picks), NK2 (17%), NMB09 / NMA09 (16%), NMB08 (14%). Last re-pick (2026-10-26): NY PM NPB06 + NPD28 + NPB07 + NPC04; NY AM NYC20 + NYC13 + NYC2 + PCA04_m1 + G344.

## EXACT whole-book rows with the sets swapped (v102c rest; sets TL3_EXN_SETS_NP_best_TG / TL3_EXN_SETS_NY_best_TG, 37 of 37 months; integer lots rounded from the equal-risk lots; the NY PM swap keeps NP-DOW at its own 6 lots, so its risk is above equal)
| whole book (exact) | income | DD | ww | wd | H0 income / DD (2026-05-01..10-31) | H1 income / DD | H2 income / DD | held-out score, DD vs v102c | luck |
|---|---|---|---|---|---|---|---|---|---|
| v102c (current NY AM + NY PM sets) | +4308k | 27.8k | -19.2k | -23.6k | +897k / 20.7k | +772k / 27.8k | +735k / 23.6k | -, - | - |
| NY PM swapped: best H0 set (NPB06 x3 + NPD28 x22 + NPB07 x5 + DOW 6) | +4290k | 67.1k | -40.5k | -27.0k | +894k / 24.0k | +795k / 40.5k | +757k / 27.0k | 0, 0 | 8 |
| NY AM swapped: best H0 set (NYC20 x2 + NYC13 x2 + NMC06 x18 + NYQ6_L3 x2 + PCD03_x x18) | +4257k | 58.7k | -39.3k | -28.2k | +1052k / 30.1k | +917k / 43.1k | +662k / 56.1k | 0, 0 | 30 |
NY PM best H0 set (session only): +812k DD 60.9k ww -31.2k wd -17.8k; H0 +164k / DD 16.1k
NY PM current (session only): +830k DD 41.4k ww -23.1k wd -22.3k; H0 +167k / DD 25.5k
NY AM best H0 set (session only): +1543k DD 143.7k ww -44.1k wd -22.3k; H0 +510k / DD 27.0k
NY AM current (session only): +1595k DD 41.6k ww -21.8k wd -15.9k; H0 +354k / DD 20.2k

VERDICT (3C, discrete set version, equal risk). (1) Picked on the last 6 months, both best sets win the pick window (exact whole-book H0: NY AM swap +1,052k vs +897k; NY PM swap +894k vs +897k) and lose everything before and in the whole-book risk: whole-book DD 58.7k (NY AM swap) and 67.1k (NY PM swap) against 27.8k, ww -39.3k / -40.5k against -19.2k, H1 DD 43.1k / 40.5k vs 27.8k, H2 DD 56.1k / 27.0k vs 23.6k; held-out 0/10 and 0/10. No replacement SET passes Josh's check of the two prior 6-month periods. (2) The biweekly re-pick of whole sets (discrete) is worse than the fixed current sets on NY PM (walk DD 92.4k vs 54.8k, income 633k vs 1,004k) and trades 42% of income for 13% lower DD on NY AM (81.6k vs 93.7k, ww -35.2k vs -31.1k): the EX-FIT linear walk (NY AM DD 41.7k vs 28.3k fixed) is confirmed in direction by the discrete version. (3) Current books failing the recent-window pick: NY PM NPA10 (63rd of 74), NPA02 (33rd; 0% of re-picks), NP-BOND (35th); NY AM NY-FIBcorr (130th of 165), NMD03 / NMA04 (0% of re-picks); NMA06 ranks 2nd and NP-DOW 7th (they pass). The single cells that would have replaced them most often are listed above (OFX90 51% of NY AM re-picks; NPB06 19% of NY PM re-picks), but as sets they do not hold. (4) Caveats: pool = the exact-landed cells, not all 1,073; series end 2026-10-31; selection by greedy forward search, not exhaustive; NYQ6_L3_renko_14 and PCD03_x have no definition checked here (L2 status unknown).
