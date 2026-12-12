# WHOLE-BOOK JOSH FOUR NUMBERS v2: ASIA + LONDON + NY AM + NY PM (EX-NYPM, 12 Dec 2026; adds EXGATE_LONDON_K10_trades_v1.csv, 3,000 trades, net 224,385 = the v4 ladder London 10k history row)
Files: Asia base EXGATE_KC10_BASE_TRADES_69N_v1.csv; Asia with pair EXGATE_PAIR60KCV_TRADES_69N_v1.csv; London EXGATE_LONDON_K10_trades_v1.csv; NY AM EXGATE_NYAM_K10_item2_ON_trades.csv; NY PM EXGATE_NYPM_K10_trades_v1.csv. London carries no pair in either column (London is never paused or halved). Same rules as v1: trading day D = Asia night_label D (session from 18:00 ET the evening before) + London entries on ET date D (02:00-08:30 ET) + NY AM and NY PM on ET date D; day net = sum of net_usd; days below half and drawdown from closed trades (drawdown = peak to trough of the cumulative daily net); +50%-to-full-stop: NY and London lists carry best_pts, Asia does not. 58 trading days (14 Sep - 8 Dec 2026; London days with no trade count as 0); last 25 = 29 Oct - 8 Dec.
| 58 days | income | per day | worst day | best day | largest loss | days below half | max drawdown (daily) | day p10 / median / p90 | losing days |
|---|---|---|---|---|---|---|---|---|---|
| Asia, no pair | +108,046 | +1,862 | -35,879 | +56,055 | -10,008 | 31% | 96,381 | -26,580 / +2,031 / +29,359 | 48% |
| Asia, with pair | +132,979 | +2,292 | -34,573 | +56,055 | -10,008 | 31% | 93,824 | -17,893 / -3,058 / +29,359 | 53% |
| London | +22,945 | +395 | -13,260 | +14,166 | -8,974 | 31% | 44,326 | -4,156 / 0 / +5,190 | 40% |
| NY AM | +42,886 | +739 | -21,989 | +27,742 | -9,638 | 57% | 50,026 | -10,136 / +1,096 / +14,011 | 47% |
| NY PM | +112,724 | +1,943 | -13,131 | +18,640 | -9,569 | 36% | 20,367 | -6,961 / +427 / +11,942 | 43% |
| WHOLE BOOK, no pair (Asia + London + NY) | +286,602 | +4,941 | -38,754 | +64,732 | -10,008 | 41% | 93,747 | -26,379 / -437 / +41,230 | 53% |
| WHOLE BOOK, with pair | +311,535 | +5,371 | -37,839 | +54,233 | -10,008 | 40% | 77,147 | -20,397 / +228 / +41,230 | 48% |
| London + NY only (no Asia) | +178,556 | +3,078 | -26,784 | +44,219 | -9,638 | 53% | 53,196 | -11,348 / +2,539 / +17,071 | 41% |
| Last 25 days | income | per day | worst day | largest loss | days below half | max drawdown (daily) | day p10 / median / p90 | losing days |
| Asia, no pair | -20,301 | -812 | -35,879 | -10,008 | 36% | 83,151 | -23,866 / +1,864 / +21,218 | 48% |
| Asia, with pair | +5,097 | +203 | -21,962 | -10,008 | 40% | 48,509 | -15,201 / -3,677 / +22,992 | 60% |
| London | +2,626 | +105 | -8,430 | -8,974 | 20% | 21,225 | -2,637 / 0 / +3,651 | 36% |
| WHOLE BOOK, no pair | +45,461 | +1,818 | -36,386 | -10,008 | 48% | 67,849 | -23,186 / -66 / +29,424 | 56% |
| WHOLE BOOK, with pair | +70,859 | +2,834 | -19,085 | -10,008 | 44% | 40,741 | -18,216 / +135 / +26,564 | 48% |
| London + NY only | +65,762 | +2,630 | -12,579 | -9,599 | 56% | 18,084 | -8,388 / -507 / +16,934 | 52% |
READ: adding London changes little (+22.9k over 58 days, +395 a day; worst day -13.3k): London is a small steady contributor, 40% losing days. The whole book with the pair earned +311.5k over 58 days (+5.4k a day), worst day -37.8k, daily drawdown 77.1k; without the pair +286.6k, worst day -38.8k, drawdown 93.7k. Last 25 days: with pair +70.9k, worst day -19.1k, drawdown 40.7k; without the pair +45.5k, worst -36.4k, drawdown 67.8k. Asia is the swing: its day p10 / p90 is -26.6k / +29.4k against NY's -11.8k / +19.5k, and in the last 25 days Asia without the pair lost 20.3k. +50% to full stop: NY AM / PM 0; London (T from ENGINE_LOCK_AFTER_HALF: CRUDE 30, BOND 60, kolnb09 40; full history): 0 of 611 CRUDE, 0 of 793 BOND, 0 of 497 kolnb09 half-reachers end at a full stop (49 CRUDE and 47 kolnb09 end below zero after the half: -65.0k and -36.6k; BOND 13, -1.0k).
