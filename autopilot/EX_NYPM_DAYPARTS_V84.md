# EX_NYPM DAYPARTS (v84): named dayparts x action, v84 base (exact trades, engine numbers, no slippage, 37 months)

Base: income +3803k, whole-book max DD 38.8k. Actions: no entry (drop trades whose ET entry minute is in the window), half size (net x0.5, linear replay; ignores open-trade MTM). TIGHTER EXIT KEY (earlier arm / time exit inside the block) is NOT linear: needs exact set re-runs, not done here. Scope ALL = every session at that ET clock.
Columns: trades in block; income and DD change vs base; recent = P0+P1 DD change; prior = no disaster P2-P4; nbrs = adjacent equal windows do not raise DD >2%; HO = held-out wins/splits where train rule fired (in-sample selection partly, 10 splits); ROBUST = income>=97%, DD lower, recent lower, prior ok, nbrs ok.

## ROBUST candidates (smooth picks, even if small)

| daypart (ET) | scope | action | trades | d income | d DD | recent d DD | HO |
|---|---|---|---|---|---|---|---|
| Friday | ASIA | half | 688 | -65.0k | -2.2k | -1.0k | 7/9 |
| Europe pre-open 01:00-02:00 | ASIA | no entry | 242 | -39.2k | -0.5k | -2.2k | 6/9 |
| Europe pre-open 01:00-02:00 | ASIA | half | 242 | -19.6k | -0.3k | -1.6k | 6/9 |

## ALL candidates (sorted by d DD)

| daypart | scope | action | trades | d income | d DD | recent d DD | prior ok | nbrs ok | HO | robust |
|---|---|---|---|---|---|---|---|---|---|---|
| NY lunch 11:30-13:30 | NYPM | half | 902 | -236.3k | -2.7k | -1.0k | False | True | - |  |
| Monday | ASIA | no entry | 639 | -230.7k | -2.3k | -0.6k | False | True | - |  |
| Friday | ASIA | half | 688 | -65.0k | -2.2k | -1.0k | True | True | 7/9 | YES |
| Friday | ASIA | no entry | 688 | -130.0k | -1.5k | -1.0k | False | True | 0/2 |  |
| Monday | ASIA | half | 639 | -115.3k | -1.2k | -0.3k | False | True | 0/1 |  |
| hand-off 07:00-08:30 | LONDON | no entry | 881 | -39.2k | -1.1k | -2.2k | False | False | 6/9 |  |
| hand-off 07:00-08:30 | ALL | no entry | 881 | -39.2k | -1.1k | -2.2k | False | False | 6/9 |  |
| last hour 15:00-16:00 | ALL | half | 419 | -30.6k | -1.1k | -2.3k | True | False | 7/9 |  |
| last hour 15:00-16:00 | NYPM | half | 419 | -30.6k | -1.1k | -2.3k | True | False | 7/9 |  |
| Tokyo open 19:00-20:00 | ASIA | half | 1162 | -235.5k | -0.9k | -1.9k | False | False | - |  |
| Tokyo open 19:00-20:00 | ALL | half | 1162 | -235.5k | -0.9k | -1.9k | False | False | - |  |
| last hour 15:00-16:00 | NYPM | no entry | 419 | -61.2k | -0.9k | -3.5k | False | False | 5/9 |  |
| last hour 15:00-16:00 | ALL | no entry | 419 | -61.2k | -0.9k | -3.5k | False | False | 5/9 |  |
| Friday | NYPM | half | 351 | -76.2k | -0.6k | -1.0k | False | True | 6/10 |  |
| hand-off 07:00-08:30 | ALL | half | 881 | -19.6k | -0.5k | -1.6k | True | False | 7/9 |  |
| hand-off 07:00-08:30 | LONDON | half | 881 | -19.6k | -0.5k | -1.6k | True | False | 7/9 |  |
| Europe pre-open 01:00-02:00 | ALL | no entry | 242 | -39.2k | -0.5k | -2.2k | True | False | 6/9 |  |
| Europe pre-open 01:00-02:00 | ASIA | no entry | 242 | -39.2k | -0.5k | -2.2k | True | True | 6/9 | YES |
| Asia lunch 21:00-23:00 | ALL | half | 732 | -77.5k | -0.4k | +0.6k | True | False | 0/6 |  |
| Asia lunch 21:00-23:00 | ASIA | half | 732 | -77.5k | -0.4k | +0.6k | True | False | 0/6 |  |
| Asia open hr 18:00-19:00 | ASIA | half | 198 | -10.3k | -0.3k | +1.5k | False | True | 4/7 |  |
| Asia open hr 18:00-19:00 | ALL | half | 198 | -10.3k | -0.3k | +1.5k | False | True | 4/7 |  |
| Europe pre-open 01:00-02:00 | ALL | half | 242 | -19.6k | -0.3k | -1.6k | True | False | 6/9 |  |
| Europe pre-open 01:00-02:00 | ASIA | half | 242 | -19.6k | -0.3k | -1.6k | True | True | 6/9 | YES |
| Friday | NYPM | no entry | 351 | -152.5k | -0.0k | -1.0k | False | True | 0/4 |  |
| close 15:50-16:00 | ALL | no entry | 59 | +2.7k | +0.0k | -1.0k | True | True | 3/3 |  |
| close 15:50-16:00 | NYPM | no entry | 59 | +2.7k | +0.0k | -1.0k | True | True | 3/3 |  |
| close 15:50-16:00 | NYPM | half | 59 | +1.3k | +0.0k | -1.0k | True | True | 3/3 |  |
| close 15:50-16:00 | ALL | half | 59 | +1.3k | +0.0k | -1.0k | True | True | 3/3 |  |
| 14:00 14:00-14:10 | ALL | no entry | 132 | -66.9k | +0.0k | -1.0k | False | True | 0/3 |  |
| 14:00 14:00-14:10 | NYPM | no entry | 132 | -66.9k | +0.0k | -1.0k | False | True | 0/3 |  |
| 14:00 14:00-14:10 | NYPM | half | 132 | -33.4k | +0.0k | -1.0k | False | True | 0/3 |  |
| month-end (dom>=27) | ASIA | no entry | 496 | -175.1k | +0.0k | +0.0k | False | True | - |  |
| month-end (dom>=27) | ASIA | half | 496 | -87.5k | +0.0k | +0.0k | False | True | - |  |
| month-end (dom>=27) | LONDON | half | 678 | -54.6k | +0.0k | +0.0k | False | True | - |  |
| month-end (dom>=27) | NYAM | half | 787 | -69.6k | +0.0k | +0.0k | False | True | 0/1 |  |
| 14:00 14:00-14:10 | ALL | half | 132 | -33.4k | +0.0k | -1.0k | False | True | 0/3 |  |
| month-end (dom>=27) | NYPM | half | 313 | -63.4k | +0.0k | +0.0k | False | True | - |  |
| Tokyo open 19:00-20:00 | ASIA | no entry | 1162 | -471.0k | +0.3k | -3.8k | False | False | - |  |
| Tokyo open 19:00-20:00 | ALL | no entry | 1162 | -471.0k | +0.3k | -3.8k | False | False | - |  |
| Monday | NYPM | half | 340 | -46.7k | +0.6k | +2.2k | False | True | 0/1 |  |
| Asia lunch 21:00-23:00 | ASIA | no entry | 732 | -155.1k | +0.7k | +2.2k | False | False | 0/3 |  |
| Asia lunch 21:00-23:00 | ALL | no entry | 732 | -155.1k | +0.7k | +2.2k | False | False | 0/3 |  |
| Asia open hr 18:00-19:00 | ASIA | no entry | 198 | -20.6k | +1.2k | +3.0k | False | True | 0/4 |  |
| Asia open hr 18:00-19:00 | ALL | no entry | 198 | -20.6k | +1.2k | +3.0k | False | True | 0/4 |  |
| month-end (dom>=27) | NYPM | no entry | 313 | -126.8k | +1.2k | +0.0k | False | True | - |  |
| Asia late 23:00-01:00 | ALL | half | 254 | -35.3k | +1.3k | -1.5k | True | True | 0/4 |  |
| Asia late 23:00-01:00 | ASIA | half | 254 | -35.3k | +1.3k | -1.5k | True | True | 0/4 |  |
| month-end (dom>=27) | ALL | half | 2274 | -275.1k | +1.4k | +3.2k | False | True | - |  |
| NY lunch 11:30-13:30 | ALL | half | 1343 | -260.4k | +1.5k | +3.3k | False | True | - |  |
| month-end (dom>=27) | LONDON | no entry | 678 | -109.3k | +1.8k | +2.2k | False | True | - |  |
| 10:00 data 10:00-10:10 | ALL | half | 498 | -47.9k | +1.9k | +0.0k | False | False | - |  |
| 10:00 data 10:00-10:10 | NYAM | half | 498 | -47.9k | +1.9k | +0.0k | False | False | - |  |
| Asia late 23:00-01:00 | ALL | no entry | 254 | -70.6k | +2.6k | -3.0k | False | True | 0/3 |  |
| Asia late 23:00-01:00 | ASIA | no entry | 254 | -70.6k | +2.6k | -3.0k | False | True | 0/3 |  |
| Monday | NYPM | no entry | 340 | -93.3k | +2.6k | +4.4k | False | True | - |  |
| NY lunch 11:30-13:30 | NYAM | half | 441 | -24.1k | +2.6k | +4.4k | True | True | 0/1 |  |
| 09:30 open 09:30-09:45 | ALL | half | 1894 | -385.7k | +3.1k | +4.9k | False | False | - |  |
| 09:30 open 09:30-09:45 | NYAM | half | 1894 | -385.7k | +3.1k | +4.9k | False | False | - |  |
| NY lunch 11:30-13:30 | NYPM | no entry | 902 | -472.7k | +3.4k | -1.0k | False | True | - |  |
| London mid 03:00-07:00 | ALL | half | 2773 | -127.8k | +3.6k | +5.5k | False | False | - |  |
| London mid 03:00-07:00 | LONDON | half | 2773 | -127.8k | +3.6k | +5.5k | False | False | - |  |
| 10:00 data 10:00-10:10 | ALL | no entry | 498 | -95.9k | +3.7k | +0.0k | False | False | - |  |
| 10:00 data 10:00-10:10 | NYAM | no entry | 498 | -95.9k | +3.7k | +0.0k | False | False | - |  |
| Friday | NYAM | half | 1069 | -203.1k | +4.0k | +5.8k | False | True | - |  |
| Monday | NYAM | half | 1056 | -176.0k | +4.2k | +6.0k | False | True | - |  |
| Friday | LONDON | half | 926 | -56.4k | +4.2k | +6.0k | True | True | 0/3 |  |
| Monday | LONDON | half | 1024 | -81.4k | +4.6k | +2.6k | False | True | 0/1 |  |
| NY lunch 11:30-13:30 | ALL | no entry | 1343 | -520.9k | +4.7k | +6.5k | False | False | - |  |
| London open 02:00-03:00 | ALL | half | 1200 | -110.8k | +4.8k | +6.6k | False | True | - |  |
| London open 02:00-03:00 | LONDON | half | 1200 | -110.8k | +4.8k | +6.6k | False | True | - |  |
| Friday | ALL | half | 3034 | -400.7k | +4.8k | +6.6k | False | True | - |  |
| month-end (dom>=27) | NYAM | no entry | 787 | -139.1k | +5.2k | +7.1k | False | True | - |  |
| NY lunch 11:30-13:30 | NYAM | no entry | 441 | -48.2k | +7.1k | +8.9k | False | False | 0/1 |  |
| 09:30 open 09:30-09:45 | ALL | no entry | 1894 | -771.4k | +8.1k | +9.9k | False | False | - |  |
| 09:30 open 09:30-09:45 | NYAM | no entry | 1894 | -771.4k | +8.1k | +9.9k | False | False | - |  |
| Monday | ALL | half | 3059 | -419.4k | +8.7k | +10.6k | False | True | - |  |
| Monday | LONDON | no entry | 1024 | -162.7k | +9.1k | +5.3k | False | True | 0/1 |  |
| Friday | NYAM | no entry | 1069 | -406.1k | +9.8k | +11.6k | False | True | - |  |
| Monday | NYAM | no entry | 1056 | -352.0k | +10.2k | +12.0k | False | True | - |  |
| Friday | LONDON | no entry | 926 | -112.8k | +10.2k | +12.1k | False | True | - |  |
| Friday | ALL | no entry | 3034 | -801.4k | +11.4k | +13.2k | False | True | - |  |
| London open 02:00-03:00 | LONDON | no entry | 1200 | -221.6k | +12.4k | +14.2k | False | False | - |  |
| London open 02:00-03:00 | ALL | no entry | 1200 | -221.6k | +12.4k | +14.2k | False | False | - |  |
| London mid 03:00-07:00 | LONDON | no entry | 2773 | -255.7k | +16.3k | +18.1k | False | False | - |  |
| London mid 03:00-07:00 | ALL | no entry | 2773 | -255.7k | +16.3k | +18.1k | False | False | - |  |
| Monday | ALL | no entry | 3059 | -838.8k | +19.3k | +21.1k | False | True | - |  |
| month-end (dom>=27) | ALL | no entry | 2274 | -550.3k | +19.5k | +21.3k | False | True | - |  |

## Walk-forward (14-day windows 2024-04..2026-10, rule = robust list refit on prior data, average of fired replacements; ties on DD count only with higher net)

beats base in 16 / 68 = 24% (bar 58%). In-sample robust list uses all data for the flags, so this WF is optimistic.