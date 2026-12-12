# STOP TO ENTRY ON A RUNNER, ASIA AND LONDON, ALL BOOKS, NO MODEL (EX-LON, v1, chain level, 12 Dec 2026)
CAPTURE FIRST. Rule: once the engine's half is banked (best >= 0.5 T), the stop on the rest moves to entry (exit the rest at the next print minus one tick when price is back at entry); no model gate. 12 months, EX-GATE v7 labels, Sunday cap lots, per-lot chain approximation (about 0.2-0.7 of exact dollars). Test of EX-NYPM's NY AM finding.

| session / book | CAPTURE | dollars vs engine (12 mo) | perfect gap | worst day (whole session) | largest loss | days below half | +50% then full stop | trades acted / week |
|---|---|---|---|---|---|---|---|---|
| ASIA all books | -0.4 % | -39,020 | 10.28M | -46,450 | -10,063 | 94 | 0 | 5.1 |
| AS-FADE | +0.1 % | +2,226 | 1.58M | -14,095 | -2,940 | 92 | 0 | 2.4 |
| AS-PNF | -1.3 % | -35,275 | 2.70M | -23,849 | -10,063 | 37 | 0 | 1.1 |
| KO-RVWB | -0.3 % | -5,971 | 2.19M | -21,555 | -9,839 | 59 | 0 | 1.6 |
| KO-FIB, AS-RSI, KO-FADE, KO-V3B16 | 0 | 0 | | | | | | 0 (their engine lock is already at or above entry) |
| LONDON all books | +0.4 % | +9,609 | 2.32M | -27,573 | -9,899 | 92 | 0 | 3.5 |
| LO-BOND | +0.5 % | +5,829 | 1.28M | -14,457 | -9,899 | 59 | 0 | 1.4 |
| kolnb09 | +0.8 % | +4,287 | 0.54M | -9,298 | -7,319 | 25 | 0 | 0.8 |
| LO-CRUDE | -0.1 % | -507 | 0.50M | -8,899 | -9,074 | 32 | 0 | 1.3 |

Reading: the rule only changes books whose engine stop after the half sits BELOW entry (AS-FADE, KO-RVWB, AS-PNF, kolnb09, LO-CRUDE, LO-BOND); the four books with the lock at or above entry do not move (0 acts, a consistency check). On Asia it LOSES (-39k): AS-PNF -35k (a runner there needs the room below entry), AS-FADE +2k, KO-RVWB -6k. On London it gains +9.6k (LO-BOND +5.8k, kolnb09 +4.3k), positive in 8 of 13 months. Monthly Asia capture ranges -2.5 % to +2.4 %; London -4.0 % to +4.8 % (months with a gap under 1,000 dollars are blank in the CSV). Verdict: stop to entry is NOT an Asia action; London LO-BOND and kolnb09 only, small (LEAD, not CONFIRMED: positive on the 12-month sum, not carried in a held-out test). Files: stop_to_entry_allbooks.csv, stop_to_entry_monthly.csv in /mnt/l2/l2vast/_exlon_kofade/ff/wb[_LO]/.
