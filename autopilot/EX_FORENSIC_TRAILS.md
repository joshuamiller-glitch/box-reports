
## LEAD TO JOSH (EX-LON, trail / give-back keys on my books, order of 20:45Z) - posted 19:31Z box clock
VERDICT: give-back / trail keys DEAD on every armed trade I can test: LNG03 trail (1 of 1), N0122 trail (1 of 1), V2pnf give-back (1 of 1), LNB09 give-back (5 of 5); LNC08 give-back never armed; MX02 loss cut never triggered; LNA03 / LNH07 / LNB07 / LNB04 / NMA06 / NMD03 / N0083 carry no profit key in the tested spec. (b) LIVE CODE DIFFERS FROM THE TESTED SPEC on the give-back / trail family: the live csv has no 'GiveBack' exit on any KO book in 394 trades, while 'ExitRatchet' fires on NFA / NMA04 / NY-FIB (ratchet alive).
Method: each live trade since 1 Dec from the d8-trades csv, walked on the print tape (to 9 Dec 09:59Z) from the live fill with the spec key of the v116 exact sets (arm level = key x rr x R): best excursion during the live hold, the spec's exit, live's exit.
| book | key (spec) | arm level | live trades armed / total | result |
|---|---|---|---|---|
| LNG03 | trail [0.5, 1.0], rr 2.0, stop 30 | +30 pts, trail 30 | 1 / 4 (12-08 10:00 short, best +58) | DEAD: spec exits +18.0 at 10:07:51, live stayed on the original stop and lost -31.0 at 11:36:30 |
| N0122 | trail [0.5, 1.0], rr 2.0, stop 60 | +60 pts, trail 60 | 1 / 4 (12-08 02:24 long, best +117) | DEAD: spec trail exits +45.2 at 02:45:08; live rode to the target +119.9 at 05:01:20 (2 h 16 min later) |
| V2pnf | give-back [0.5, 0.75], rr 1.0, stop 120 | +60 pts, keep 75% of peak | 1 / 1 (12-04 04:33 short, best +119) | DEAD: spec exits +76.9 at 05:01:47 (peak 102.9); live held to the target +119.9 at 05:20:30 |
| LNB09 | give-back [0.9, 0.85], rr 0.667, stop 60 | +36 pts, keep 85% | 5 / 8 (12-03 09:52, 11:00, 12:02; 12-04 07:20; 12-08 09:00 / 11:12: best +37.6 to +41.9) | DEAD in every case: spec give-back exit at +31.5 to +33.0 each time; live took the +40 target: 12-04 07:20 spec exit 07:22:21 vs live target 07:44:46 (22 min later), 12-08 09:00 spec 09:03:17 vs live 09:06:08 (3 min later), the others 6-33 s later |
| LNC08 | give-back [0.6, 0.67], rr 1.0, stop 120 | +72 pts | 0 / 3 (best +58.6 on 12-08) | never armed |
| MX02 | loss cut at 30 min, 0.5 R (30 pts) | - | 0 / 13 (no trade was 30 points down at the 30-minute mark) | never triggered |
| LNA03, LNH07, LNB07, LNB04, NMA06, NMD03, N0083 | plain bracket only | - | - | nothing to check |
Effects in the cases above: the dead keys cost nothing when the price then ran to the target (LNB09 5 times, N0122, V2pnf: live earned MORE than the spec by 7-75 points) and cost -49 points when it did not (LNG03). So the keys' tested value is not being earned and not being paid; the live book is the plain 40 / 60 / 120 bracket. One caveat: for the give-back books I read 'keep' as the fraction of the peak profit kept (exit when profit <= keep x peak, after the arm level); the spec text for 'peaklock' is in th_ls/ls_mgr.py (arm_R = gb[0] x rr, keep = gb[1]).
TONIGHT: same fix as LNG03: have the relay check that the live manager applies the 'gb' (give-back) and 'tr' (trail) keys of KO_LNB09, KO_V2PNF, KO_N0122, KO_LNG03 (and tell me what live's key table says: if live has NO key on those books, the v116 numbers include a key that live does not run: EX-GATE row 'those four keys off' decides the restated headline).

## Extension 20:00Z: per-trade replay with the keys ACTING (order 19:40Z item 2), 1-9 Dec live trades, from the live fill, spec key of the v116 sets, tape to 9 Dec 09:59Z (gross USD at live lots, before fees; file: replay_keys_trades.csv)
| book | key | trades tested | live USD | spec (keys acting) USD | spec minus live | trades with a changed path |
|---|---|---|---|---|---|---|
| LNA03 | none (60-min time stop) | 2 (+1 after the tape) | -24250 | -24090 | +160 | 0 |
| LNB04 | none | 5 (+1 after the tape) | -10205 | -10125 | +80 | 0 |
| LNB07 | none | 13 (+1 after the tape) | +4320 | +4807 | +487 | 0 |
| LNB09 | give-back [arm +36, keep 85%] | 8 (+1 after the tape) | +7185 | +5470 | -1715 | 5 |
| LNC08 | give-back [arm +72, keep 67%] | 3 | -7015 | -6730 | +285 | 1 |
| LNG03 | trail [arm +30, dist 30] | 4 (+1 after the tape) | -9930 | -5940 | +3990 | 1 |
| LNH07 | none | 9 (+1 after the tape) | -6900 | -6365 | +535 | 1 |
| NMA06 | none (60-min time stop) | 5 (+1 after the tape) | -42335 | -41681 | +654 | 0 |
| MX02 | cut 30 min / 0.5 R | 13 | -7760 | -7615 | +145 | 0 |
| MX16 | give-back [arm +60, keep 85%] + cut 15 min | 24 | +45385 | +4784 | -40601 | 10 |
| N0083 | none | 4 | -27520 | -26668 | +852 | 0 |
| N0122 | trail [arm +60, dist 60] + cut 15 min | 4 | -1375 | -7260 | -5885 | 1 |
| V2PNF | give-back [arm +60, keep 75%] + cut 15 min | 1 | +4795 | +3075 | -1720 | 1 |
| V3B16 | give-back [arm +30, keep 75%] + cut 15 min | 2 | +4125 | +7244 | +3119 | 2 |
| V3C18 | give-back [arm +60, keep 67%] | 6 | +1345 | -3094 | -4439 | 1 |
| TOTAL | | 103 | -70135 | -114188 | -44053 | 23 |

Reading: with the keys acting, the 1-9 Dec trades would have made 44k LESS than live did (spec -114k against live -70k on 103 tested trades): the keys give up upside on the winners that ran to target and protect on the losers, and in these nine days the winners dominated. By book: MX16 -40.6k (nine target trades cut at +52 to +63 by the 85% keep, the 24-lot winner of 7 Dec +57.7k live vs +25.0k; two losing trades turned into +4.6k / +13.2k), N0122 -5.9k (the +119.9 target replaced by the +45.2 trail exit), V3C18 -4.4k, V2pnf -1.7k, LNB09 -1.7k (five +40 targets replaced by +31.5 to +33 give-backs); in the other direction LNG03 +4.0k (the 12-08 short +18 instead of -31), V3B16 +3.1k, LNB07 +0.5k, LNH07 +0.5k, N0083 +0.9k, LNC08 +0.3k (fills, bell exits). Books with no profit key (LNA03, LNB04, LNB07, LNH07, NMA06, N0083) differ only by fill / bell noise. This is NOT a verdict on the keys: they are in the v116 numbers because over 37 months they lower drawdown; these 9 days were winner-heavy. The 7 untested trades end after the tape (9 Dec 09:59Z).
