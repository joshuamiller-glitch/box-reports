# WHAT THE OUT-OF-SAMPLE TABLES MEAN FOR CODING (EX-NYPM, 12 Dec 2026; one page; sources: NYNP_LEADS_OOS_TABLE_EXNYPM.md (halves, sets), EXGATE_LB0_rows_v1.csv / EXGATE_BE_OFFICIAL_ROWS_v1.csv (exact windows), WL05_PAIR_BOOTSTRAP_EXNYPM.md (how sure))
## PIECES THAT SURVIVE HALVES, SETS AND WINDOWS (exact where marked)
1. WL05 on NY-NODE: exact +30.8k (32 weeks); halves +10.3k / +21.7k; sets recent +23.1k / random +8.8k; windows history +53.6k, 13 weeks +27.7k, 6 weeks +11.2k (LB0 = WL05); bootstrap 90% interval of the 32-week sum +4.5k to +59.5k, P(sum > 0) 0.97. CODE.
2. WL05 on NY-OFI: exact +25.8k; halves +15.2k / +12.2k; sets +8.9k / +18.5k; windows history +39.5k, 13 weeks +9.8k, 6 weeks +0.5k; bootstrap +7.7k to +48.3k, P(sum > 0) 0.99. CODE (the 6-week window is small).
3. THE CAP (path and exact ladder): worst day and largest loss fall at every cap level in every window (exact ladder rows NY / NP at 8 / 10 / 12 / 15k): structural, income for risk with no free level: the level is the relay's choice (not a lead question).
4. KO-FIB half-cut HC60 (EX-GATE exact; not mine): positive in history +7.3k, 13 weeks +2.3k, 6 weeks +4.9k, 32 weeks +17.8k. CODE (per the spec).
## PIECES THAT SURVIVE WINDOWS BUT NOT THE HALVES (on or leaning ON but with a caveat)
5. WL05 on NY-BOLL: windows all positive (history +10.6k, 13 weeks +11.6k, 6 weeks +0.3k), 32 weeks +12.1k, bootstrap +0.4k to +26.5k (P 0.96); but the halves of the 32 sampled weeks disagree (first half -0.7k, last half +13.2k; sets recent +10.9k / random +1.6k). ON, small, 85 trades: low confidence.
6. WL05 on NP-DOW: windows positive (history +4.5k, 13 weeks +10.7k, 6 weeks +0.1k); halves -0.7k / +12.0k; bootstrap -6.6k to +31.2k (P 0.84, interval straddles zero). ON only at low confidence.
7. WL05 on NP-DELTA: windows positive (history +12.8k, 13 weeks +5.4k, 6 weeks +1.1k); halves +7.1k / -0.6k; bootstrap -13.4k to +26.0k (P 0.71, straddles zero): inside the sizing noise: marginal.
## NOT LEADS (sign flips between halves, sets or windows): do not code
- HC120 on the NY books (OFI, DELTA, DOW, konmc01, BOLL): all five change sign between windows. 
- NP-DELTA sizer threshold (ER >= 0.45 / 0.50) and 18 -> 12 lots: all flip.
- 'WL05 gain concentrated in HIGH-size trades' (LOW-size trades flip).
- L2 / L2c (no NP entries after a bad NY AM): flips; the day-level loss limit is description only (relay question 39).
- Step-in (consistently negative): rejected. Cut-half 30 s quarter on DOW / DELTA: same sign but weak (+8.7k path, +0.9k in the last half).
- The pair (EX-GATE nights): +46.5k over 69 nights, bootstrap -39.3k to +143.4k, P(sum > 0) 0.79: the sign is not established at 90% from these nights alone; 20 of 69 nights positive; the largest night is 47% of the sum.
## HOW SURE (bootstrap, 32 weekly exact values, block of 4 weeks): NODE 0.97, OFI 0.99, BOLL 0.96, DOW 0.84, DELTA 0.71 probability that the 32-week sum is positive; the intervals describe week-to-week variation only (no regime change, no model error; the exact rows also carry the +/-10k sizing noise).
