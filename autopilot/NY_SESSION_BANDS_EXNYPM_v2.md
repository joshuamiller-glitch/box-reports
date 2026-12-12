# NY SESSION BANDS v2 (EX-NYPM, 12 Dec 2026): re-based on the cap-first (exact order) lots; WL05 on NODE + OFI only
NY AM = EXACT: EXGATE_NYAM_K10_item2_ON_trades.csv (7,896 trades, 607 days, cap 10k, cap-first order; net income 1,387,574 = the v4 ladder row; the file carries no WL05). Session day net P/L, dollars:
| window | days | p10 | p25 | median | p75 | p90 | worst | best | losing days | trades per day |
|---|---|---|---|---|---|---|---|---|---|---|
| all history | 607 | -10,729 | -5,689 | +207 | +9,123 | +18,235 | -29,825 | +47,629 | 48.6% | 13.0 (p10 6, median 12, p90 22) |
| last 60 days (13 weeks) | 60 | -10,122 | -5,904 | +976 | +6,065 | +13,582 | | | | |
| last 25 days | 25 | -5,036 | -4,204 | +943 | +4,373 | +10,868 | -10,115 | +27,445 | 44% | 11.8 |
Replaces the path bands of v1 (last 25: p10 -11.4k, p90 +13.0k at relay-order lots: too wide on the loss side). Exact weekly and max drawdown (history): worst day -29,826, biggest loss -9,759, max drawdown 134,998, 53% of days below half the day's peak.
NY PM = path (tape), NOT exact (no exact NP K10 trade file on disk; requested from EX-GATE): exact-order cap lots, 155 sessions of the 32 weeks: p10 -7,676, p25 -3,589, median +208, p75 +4,978, p90 +9,958, worst -18,017, best +21,930, 46% losing, 5.3 trades a day; last 25 sessions: p10 -4,860, p25 -2,330, median +208, p75 +9,046, p90 +12,271, worst -7,060, best +21,930, 44% losing, 3.7 trades. Exact history: worst day -25,716, biggest loss -9,689, 34% of days below half, income +594 a day.
Classify Monday: NY AM GOOD at or above +4.4k (last-25 p75; history +9.1k), BAD at or below -5.0k (last-25 p10; history -10.7k); NY PM GOOD at or above +9.0k, BAD at or below -4.9k. A classification of the session, not a verdict on a rule.


SUPERSEDED/CORRECTED NOTE (EX-NYPM 19:08Z): NY PM numbers here are path and are replaced by the exact NP K10 file: see NY_PM_MONDAY_ONE_PAGE_EXNYPM_v2.md, DAY_LOSS_LIMIT_VARIANTS_EXNYPM_v3.md, NYNP_WORST_DAYS_CATALOGUE_EXNYPM_v3.md. The NY AM first hour is 09:30-10:30 ET = 9.4 entries a day (not 6.5): NY_AM_FIRST_HOUR_BANDS_EXNYPM.md.
