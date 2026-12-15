# EARLYCUT_LONDON_CHECK_EXGATE_v1 (EX-GATE independent check of EX-LON's London early-cut files, 1740Z; same method as EARLYCUT_ASIA_CHECK_EXGATE_v1.md; tables EC_CHECK_{SPLITS,BOOKS}_LO_EXGATE_v1.csv)
TOP LINE: right shares reproduce exactly (agreement 1.000); NO gain for London: the stop-300 member does not beat the live set on right share (s1 0.549 against 0.553; s2 0.875 against 0.778 on 8 and 9 fires); it fires EARLIER but at a right share near 0.55, far below the 0.70 floor. Leak check as in the Asia page (same inputs and split dates): confirmed. Not a pack candidate.
| split | set | fires | per 100 (his trades 608 / 60) | right (mine = his) | median fire s | shrunk k = 25 (to the state-only share) | fired before the stop by minute 5 (% of my 63 / 14 full-stop trades) |
|---|---|---|---|---|---|---|---|
| s1 | live cut3 | 94 | 15.5 | 0.553 | 1,954 | 0.484 | 0.0% |
| s1 | stop-300 | 91 | 15.0 | 0.549 | 535 | 0.479 | 23.8% |
| s1 | stop-300, 90-day half-life | 92 | 15.1 | 0.587 | 495 | 0.509 | 22.2% |
| s1 | fixed fit on the cut label | 91 | 15.0 | 0.505 | 1,988 | 0.444 | 0.0% |
| s1 | state-only | 63 | 10.4 | 0.222 | 503 | 0.222 | 7.9% |
| s2 | live / stop-300 | 9 / 8 | 15.0 / 13.3 | 0.778 / 0.875 | 327 / 605 | 0.39 / 0.40 | 14.3% / 14.3% |
By book (s1; fires, right): kolnb09 live 23, 0.696 against stop-300 56, 0.571; LO-BOND live 54, 0.537 against stop-300 18, 0.667; LO-CRUDE 17, 0.412 against 17, 0.353. Counts differ from mine as in Asia: his test trades 608 / 60 against my 578 / 52, his full-stop trades 257 / 35 against my -1 R full stops 63 / 14 (London's full-stop base rate is only 0.08-0.13, so the 'Stop' exit word he counts is much broader). READ: the stop-300 member's advantage in Asia (a high-stop-rate market, base 0.35-0.43) does not carry to London, where few trades stop out and the cut mostly cuts trades that would not have been stopped. s2 has 8-9 fires and says nothing.
