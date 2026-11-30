# SBK_FINAL_SET_JOINT_V2 (agent SBK, order 1226Z item 1) 29 Nov 12:31Z

ENTRY-TIMING BIAS CHECK (30 Nov, agent SBK; exact engine, in-sample): the SBK / build books use the same event-replay mechanism as the IR books (every trade has sig_ns on a whole second and the fill stamped sig + 1.000 s: 100% of 7,000+ trades in NY AM / Asia / NY PM / London), so the bias CAN exist in principle; it is absent in size because it needs a signal that fires on the move of its own second. Measured on 2023-09..2026-10 trades of the four build sets (NY AM 11,488, Asia 3,572, NY PM 1,756, London 6,922 trades; engine entry price vs the engine NQ book mid, signed in the trade direction, + = engine worse): the mid drifts only +0.06 pt (NY AM), -0.06 (Asia), -0.01 (NY PM), -0.01 (London) in the signal direction across the signal second, against 1.0-1.3 pt for the IR momentum books (IRX_ENGINE_VS_TAPE.md); the engine entry is +0.57 / +0.73 / +0.37 / +0.63 pt WORSE than the mid at the start of the signal second and +0.51 / +0.79 / +0.38 / +0.65 pt worse than the mid at its end (the stamped fill time), i.e. the same either way, so filling at the start of the second buys nothing, and the entry already pays the spread and book walk. Per book (MF1..): all 12 books show drift between -0.12 and +0.11 pt. The build books trade level / context / time signals (VWAP, value, node, FIB, NR7, RSI), not brick or bar-close momentum, so the causal +1 s re-run would change entry prices by under 0.1 pt on average: NOT needed; the SBK joint rows and V2 rows stand as exact-engine numbers. Caveat: this checks entry price only; the same-second exit / stop fill model is unchanged and is the one the live cuts were matched against (T-REPLICA: 92 of 92 cuts within 2 s).

VERDICT (exact engine; gaps = set minus build without loser keys, same months):
- Asia (a) relay set, all months: income -$15.6k, max DD +$1.9k, worst week $0; fold A -$10.7k / +$4.7k / +$0.4k; L6M -$12.1k / +$1.2k / +$1.3k; L3M -$11.3k / +$1.2k / +$1.3k. Passes every window on DD and worst week.
- Asia (b) xs OFF on AS-NR7 and AS-RSI: income +$3.9k all months (+$0.5k L6M, +$3.6k L3M), max DD +$1.0k, worst week $0, fold A +$1.5k / $0 / $0, fold B +$2.4k / +$1.0k / $0. Passes every window. The two xs screens cost $19.5k over all months and $12.6k in L6M (NR7 -$16.4k, RSI -$3.0k all months; RSI -$11.4k L6M) for +$0.9k of DD: the relay is right that Asia xs does not pay. Recommendation: Asia (b), VWAPBRK CUT=15/0.75 only (NR7 and RSI keep their live keys: lock 0.5/10, scratch 45/5; "no new key" on them).
- NY AM (a) relay set: income +$41.2k all months, DD +$11.0k, worst week +$13.2k; L6M +$3.1k / +$2.8k / +$2.3k; fold A worst week -$0.4k only.
- NY AM (c) xs OFF on NY-VALUE: income +$9.7k, DD +$2.3k, worst week +$2.1k all months; L6M -$2.6k / 0 / 0; but fold A worst week -$0.5k and fold B max DD -$1.0k (worse). The VALUE xs vote is what delivers most of the NY AM gain (+$31.5k income, +$8.7k DD over (c)); keep it.
- NY PM (a) and London rows: see the tables (unchanged from SBK_FINAL_SET_JOINT.md: NY PM +$17.4k / +$4.7k / +$1.6k all months; London row a2 = ZB 0.5/0.1).

Exact engine, joint per session, vs the build WITHOUT loser keys (NY TL3_DX_NY_V40C_C, Asia TL3_DX_AS_R6_BUILD_ONE with the one re-entry rule, NY PM TL3_DX_NP_V40C_C, London TL3_DX_LO_R6_Cpl60k50_Mtr50_Zg75a50), same months (2023-09..2026-10; Asia 2023-10..2026-10: 2023-09 of AS-NR7 xs fails in the engine). Cell = income / max DD / worst week / full stops per 100 trades (daily-cumulative basis of SUNDAY BUILD KEYS FINAL). Folds A 2023-09..2025-03, B 2025-04..2026-10.

Name mapping (relay -> engine book): AS-PNF = AS-VWAPBRK (MF3, the only Asia book whose key is a cut; AS-NR7 and AS-RSI carry the xs screens); NP-BOND = NP-ZN (MF2, the ZN book of NY PM; NP-YM = MF3 keeps XS=2.0). Keys: NY AM FIB TSP=120, VALUE XS=1.5 vote 2 of 3, NODE TSP=90, OFI STK=30/0.25 | Asia NR7 XS=2.0, RSI XS=2.0, PNF CUT=15/0.75 | NY PM BOND(ZN) CUT=15/0.75, YM XS=2.0 | London CRUDE live keys only, MF2 XS=1.5 persist 30 s, ZB SCRR=0.4/0.1 (row a) or 0.5/0.1 (row a2). Row a for NY AM / Asia / NY PM = sets SBK2_F2 of the earlier page, now complete (the Asia all-months row that was pending is filled).

## Joint per session

| session | row | window | base | set | gap income / max DD / worst week | verdict |
|---|---|---|---|---|---|---|
| NY AM | a: relay current set | all months | $2,171,971 / -$124,011 / -$70,496 / 21.2 | $2,213,123 / -$113,020 / -$57,330 / 18.1 | $41,151 / $10,991 / $13,166 | DD and worst week not worse |
| NY AM | a: relay current set | fold A | $845,497 / -$124,011 / -$56,882 / 19.8 | $837,597 / -$109,382 / -$57,330 / 16.6 | -$7,900 / $14,629 / -$448 | worse on worst week |
| NY AM | a: relay current set | fold B | $1,326,474 / -$120,672 / -$70,496 / 22.2 | $1,375,526 / -$113,020 / -$53,947 / 19.1 | $49,052 / $7,651 / $16,549 | DD and worst week not worse |
| NY AM | a: relay current set | L6M | $840,514 / -$81,522 / -$44,883 / 21.7 | $843,582 / -$78,756 / -$42,625 / 19.4 | $3,068 / $2,766 / $2,259 | DD and worst week not worse |
| NY AM | a: relay current set | L3M | $232,825 / -$81,522 / -$44,883 / 21.7 | $200,536 / -$78,756 / -$42,577 / 19.0 | -$32,289 / $2,766 / $2,306 | DD and worst week not worse |
| NY AM | c: same, xs OFF on NY-VALUE (VALUE carries no key) | all months | $2,171,971 / -$124,011 / -$70,496 / 21.2 | $2,181,629 / -$121,683 / -$68,366 / 20.5 | $9,658 / $2,328 / $2,130 | DD and worst week not worse |
| NY AM | c: same, xs OFF on NY-VALUE (VALUE carries no key) | fold A | $845,497 / -$124,011 / -$56,882 / 19.8 | $844,869 / -$121,510 / -$57,390 / 18.7 | -$629 / $2,501 / -$508 | worse on worst week |
| NY AM | c: same, xs OFF on NY-VALUE (VALUE carries no key) | fold B | $1,326,474 / -$120,672 / -$70,496 / 22.2 | $1,336,760 / -$121,683 / -$68,366 / 21.7 | $10,286 / -$1,011 / $2,130 | worse on max DD |
| NY AM | c: same, xs OFF on NY-VALUE (VALUE carries no key) | L6M | $840,514 / -$81,522 / -$44,883 / 21.7 | $837,962 / -$81,522 / -$44,883 / 21.5 | -$2,552 / $0 / $0 | DD and worst week not worse |
| NY AM | c: same, xs OFF on NY-VALUE (VALUE carries no key) | L3M | $232,825 / -$81,522 / -$44,883 / 21.7 | $229,702 / -$81,522 / -$44,883 / 21.3 | -$3,123 / $0 / $0 | DD and worst week not worse |
| Asia | a: relay current set | all months | $1,069,786 / -$51,104 / -$36,512 / 27.4 | $1,054,232 / -$49,249 / -$36,512 / 26.1 | -$15,554 / $1,854 / $0 | DD and worst week not worse |
| Asia | a: relay current set | fold A | $284,132 / -$48,323 / -$30,665 / 23.0 | $273,392 / -$43,590 / -$30,246 / 21.4 | -$10,740 / $4,733 / $419 | DD and worst week not worse |
| Asia | a: relay current set | fold B | $785,654 / -$51,104 / -$36,512 / 29.9 | $780,840 / -$49,249 / -$36,512 / 28.8 | -$4,814 / $1,854 / $0 | DD and worst week not worse |
| Asia | a: relay current set | L6M | $442,923 / -$31,290 / -$14,177 / 30.6 | $430,801 / -$30,079 / -$12,867 / 29.6 | -$12,122 / $1,212 / $1,310 | DD and worst week not worse |
| Asia | a: relay current set | L3M | $78,826 / -$31,290 / -$14,177 / 32.1 | $67,498 / -$30,079 / -$12,867 / 31.0 | -$11,328 / $1,212 / $1,310 | DD and worst week not worse |
| Asia | b: same, xs OFF on AS-NR7 and AS-RSI (only VWAPBRK CUT=15/0.75) | all months | $1,069,786 / -$51,104 / -$36,512 / 27.4 | $1,073,686 / -$50,104 / -$36,512 / 27.1 | $3,900 / $1,000 / $0 | DD and worst week not worse |
| Asia | b: same, xs OFF on AS-NR7 and AS-RSI (only VWAPBRK CUT=15/0.75) | fold A | $284,132 / -$48,323 / -$30,665 / 23.0 | $285,642 / -$48,323 / -$30,665 / 22.8 | $1,510 / $0 / $0 | DD and worst week not worse |
| Asia | b: same, xs OFF on AS-NR7 and AS-RSI (only VWAPBRK CUT=15/0.75) | fold B | $785,654 / -$51,104 / -$36,512 / 29.9 | $788,044 / -$50,104 / -$36,512 / 29.7 | $2,390 / $1,000 / $0 | DD and worst week not worse |
| Asia | b: same, xs OFF on AS-NR7 and AS-RSI (only VWAPBRK CUT=15/0.75) | L6M | $442,923 / -$31,290 / -$14,177 / 30.6 | $443,443 / -$31,290 / -$14,177 / 30.2 | $520 / $0 / $0 | DD and worst week not worse |
| Asia | b: same, xs OFF on AS-NR7 and AS-RSI (only VWAPBRK CUT=15/0.75) | L3M | $78,826 / -$31,290 / -$14,177 / 32.1 | $82,420 / -$31,290 / -$14,177 / 31.3 | $3,595 / $0 / $0 | DD and worst week not worse |
| NY PM | a: relay current set | all months | $829,494 / -$59,225 / -$32,738 / 9.6 | $846,898 / -$54,560 / -$31,153 / 8.1 | $17,404 / $4,665 / $1,585 | DD and worst week not worse |
| NY PM | a: relay current set | fold A | $469,156 / -$38,450 / -$16,986 / 9.8 | $494,334 / -$38,450 / -$15,763 / 8.1 | $25,177 / $0 / $1,224 | DD and worst week not worse |
| NY PM | a: relay current set | fold B | $360,338 / -$59,225 / -$32,738 / 9.3 | $352,564 / -$54,560 / -$31,153 / 8.1 | -$7,774 / $4,665 / $1,585 | DD and worst week not worse |
| NY PM | a: relay current set | L6M | $195,869 / -$51,740 / -$13,717 / 8.9 | $197,765 / -$51,740 / -$13,717 / 7.3 | $1,896 / $0 / $0 | DD and worst week not worse |
| NY PM | a: relay current set | L3M | $145,814 / -$10,961 / -$3,204 / 7.6 | $146,120 / -$10,961 / -$3,204 / 4.5 | $306 / $0 / $0 | DD and worst week not worse |
| London | a: relay set (ZB SCRR=0.4/0.1) | all months | $476,210 / -$107,869 / -$76,503 / 17.4 | $538,993 / -$86,497 / -$77,693 / 13.1 | $62,783 / $21,372 / -$1,189 | worse on worst week |
| London | a: relay set (ZB SCRR=0.4/0.1) | fold A | $168,463 / -$83,442 / -$30,333 / 15.6 | $161,329 / -$81,418 / -$34,223 / 11.2 | -$7,135 / $2,024 / -$3,890 | worse on worst week |
| London | a: relay set (ZB SCRR=0.4/0.1) | fold B | $307,747 / -$77,254 / -$76,503 / 18.6 | $377,664 / -$78,124 / -$77,693 / 14.3 | $69,917 / -$870 / -$1,189 | worse on max DD and worst week |
| London | a: relay set (ZB SCRR=0.4/0.1) | L6M | $213,853 / -$40,886 / -$20,316 / 18.5 | $257,860 / -$42,638 / -$19,807 / 14.3 | $44,006 / -$1,752 / $509 | worse on max DD |
| London | a: relay set (ZB SCRR=0.4/0.1) | L3M | $149,084 / -$37,943 / -$19,158 / 18.6 | $169,084 / -$42,638 / -$19,807 / 14.2 | $19,999 / -$4,695 / -$649 | worse on max DD and worst week |
| London | a2: with ZB SCRR=0.5/0.1 (SBK recommendation) | all months | $476,210 / -$107,869 / -$76,503 / 17.4 | $548,451 / -$86,796 / -$77,693 / 13.5 | $72,241 / $21,073 / -$1,189 | worse on worst week |
| London | a2: with ZB SCRR=0.5/0.1 (SBK recommendation) | fold A | $168,463 / -$83,442 / -$30,333 / 15.6 | $178,695 / -$77,835 / -$30,768 / 11.4 | $10,232 / $5,606 / -$435 | worse on worst week |
| London | a2: with ZB SCRR=0.5/0.1 (SBK recommendation) | fold B | $307,747 / -$77,254 / -$76,503 / 18.6 | $369,756 / -$78,124 / -$77,693 / 14.8 | $62,009 / -$870 / -$1,189 | worse on max DD and worst week |
| London | a2: with ZB SCRR=0.5/0.1 (SBK recommendation) | L6M | $213,853 / -$40,886 / -$20,316 / 18.5 | $245,282 / -$41,648 / -$20,442 / 15.0 | $31,428 / -$763 / -$127 | worse on max DD and worst week |
| London | a2: with ZB SCRR=0.5/0.1 (SBK recommendation) | L3M | $149,084 / -$37,943 / -$19,158 / 18.6 | $163,220 / -$41,648 / -$18,732 / 14.8 | $14,136 / -$3,705 / $426 | worse on max DD |

## Per book (book alone: trades of that book in the set vs the same book in the base; income / max DD / worst week of the book itself, daily-cumulative; full stops per 100 trades of the book)

| session | row | book | key | window | book base: income / max DD / worst week / fs100 | book in set | gap |
|---|---|---|---|---|---|---|---|
| NY AM | a | NY-FIB | relay current set | all months | $1,028,391 / -$119,220 / -$49,584 / 14.1 | $1,030,674 / -$115,647 / -$48,539 / 13.7 | $2,284 / $3,573 / $1,045 |
| NY AM | a | NY-FIB | relay current set | fold A | $321,345 / -$119,220 / -$43,001 / 12.1 | $343,914 / -$115,647 / -$42,511 / 11.4 | $22,569 / $3,573 / $490 |
| NY AM | a | NY-FIB | relay current set | fold B | $707,046 / -$85,722 / -$49,584 / 15.4 | $686,760 / -$89,559 / -$48,539 / 15.3 | -$20,285 / -$3,837 / $1,045 |
| NY AM | a | NY-FIB | relay current set | L6M | $303,958 / -$84,295 / -$36,611 / 17.5 | $299,640 / -$89,559 / -$36,611 / 17.4 | -$4,319 / -$5,264 / $0 |
| NY AM | a | NY-FIB | relay current set | L3M | $35,887 / -$84,295 / -$36,611 / 16.2 | $31,569 / -$89,559 / -$36,611 / 16.1 | -$4,319 / -$5,264 / $0 |
| NY AM | a | NY-VALUE | relay current set | all months | $212,677 / -$145,274 / -$46,511 / 34.3 | $218,857 / -$109,856 / -$53,642 / 19.2 | $6,180 / $35,417 / -$7,130 |
| NY AM | a | NY-VALUE | relay current set | fold A | $128,457 / -$94,153 / -$42,375 / 31.7 | $104,099 / -$67,980 / -$27,652 / 17.9 | -$24,358 / $26,173 / $14,724 |
| NY AM | a | NY-VALUE | relay current set | fold B | $84,220 / -$145,274 / -$46,511 / 36.0 | $114,758 / -$109,856 / -$53,642 / 20.2 | $30,538 / $35,417 / -$7,130 |
| NY AM | a | NY-VALUE | relay current set | L6M | $125,377 / -$32,910 / -$22,230 / 35.6 | $125,957 / -$44,429 / -$20,892 / 23.1 | $580 / -$11,518 / $1,337 |
| NY AM | a | NY-VALUE | relay current set | L3M | $52,588 / -$31,778 / -$22,230 / 35.2 | $18,381 / -$32,966 / -$20,892 / 24.2 | -$34,207 / -$1,188 / $1,337 |
| NY AM | a | NY-NODE | relay current set | all months | $572,921 / -$145,924 / -$39,796 / 14.2 | $591,954 / -$139,739 / -$39,796 / 13.8 | $19,034 / $6,185 / $0 |
| NY AM | a | NY-NODE | relay current set | fold A | $235,900 / -$58,556 / -$29,676 / 12.8 | $230,713 / -$56,440 / -$27,285 / 12.1 | -$5,188 / $2,115 / $2,390 |
| NY AM | a | NY-NODE | relay current set | fold B | $337,021 / -$145,924 / -$39,796 / 15.2 | $361,242 / -$139,739 / -$39,796 / 15.0 | $24,221 / $6,185 / $0 |
| NY AM | a | NY-NODE | relay current set | L6M | $350,341 / -$40,389 / -$39,796 / 14.2 | $352,686 / -$40,389 / -$39,796 / 14.1 | $2,345 / $0 / $0 |
| NY AM | a | NY-NODE | relay current set | L3M | $129,815 / -$27,437 / -$10,710 / 11.9 | $131,619 / -$22,057 / -$6,987 / 11.6 | $1,804 / $5,380 / $3,723 |
| NY AM | a | NY-OFI | relay current set | all months | $357,982 / -$96,960 / -$40,636 / 32.3 | $371,636 / -$95,524 / -$40,636 / 29.8 | $13,654 / $1,435 / $0 |
| NY AM | a | NY-OFI | relay current set | fold A | $159,795 / -$56,515 / -$19,285 / 30.7 | $158,871 / -$61,546 / -$20,340 / 27.7 | -$924 / -$5,031 / -$1,055 |
| NY AM | a | NY-OFI | relay current set | fold B | $198,188 / -$96,960 / -$40,636 / 33.5 | $212,766 / -$95,524 / -$40,636 / 31.5 | $14,578 / $1,435 / $0 |
| NY AM | a | NY-OFI | relay current set | L6M | $60,838 / -$25,583 / -$12,938 / 33.5 | $65,300 / -$24,207 / -$12,938 / 31.9 | $4,462 / $1,376 / $0 |
| NY AM | a | NY-OFI | relay current set | L3M | $14,536 / -$20,517 / -$10,238 / 33.8 | $18,967 / -$19,168 / -$10,643 / 30.6 | $4,432 / $1,349 / -$405 |
| NY AM | c | NY-FIB | same, xs OFF on NY-VALUE (VA | all months | $1,028,391 / -$119,220 / -$49,584 / 14.1 | $1,034,611 / -$115,647 / -$48,539 / 13.7 | $6,220 / $3,573 / $1,045 |
| NY AM | c | NY-FIB | same, xs OFF on NY-VALUE (VA | fold A | $321,345 / -$119,220 / -$43,001 / 12.1 | $329,239 / -$115,647 / -$42,511 / 11.6 | $7,894 / $3,573 / $490 |
| NY AM | c | NY-FIB | same, xs OFF on NY-VALUE (VA | fold B | $707,046 / -$85,722 / -$49,584 / 15.4 | $705,372 / -$86,282 / -$48,539 / 15.2 | -$1,673 / -$561 / $1,045 |
| NY AM | c | NY-FIB | same, xs OFF on NY-VALUE (VA | L6M | $303,958 / -$84,295 / -$36,611 / 17.5 | $302,929 / -$86,270 / -$36,611 / 17.4 | -$1,030 / -$1,975 / $0 |
| NY AM | c | NY-FIB | same, xs OFF on NY-VALUE (VA | L3M | $35,887 / -$84,295 / -$36,611 / 16.2 | $34,858 / -$86,270 / -$36,611 / 16.1 | -$1,030 / -$1,975 / $0 |
| NY AM | c | NY-VALUE | same, xs OFF on NY-VALUE (VA | all months | $212,677 / -$145,274 / -$46,511 / 34.3 | $212,677 / -$145,274 / -$46,511 / 34.3 | $0 / $0 / $0 |
| NY AM | c | NY-VALUE | same, xs OFF on NY-VALUE (VA | fold A | $128,457 / -$94,153 / -$42,375 / 31.7 | $128,457 / -$94,153 / -$42,375 / 31.7 | $0 / $0 / $0 |
| NY AM | c | NY-VALUE | same, xs OFF on NY-VALUE (VA | fold B | $84,220 / -$145,274 / -$46,511 / 36.0 | $84,220 / -$145,274 / -$46,511 / 36.0 | $0 / $0 / $0 |
| NY AM | c | NY-VALUE | same, xs OFF on NY-VALUE (VA | L6M | $125,377 / -$32,910 / -$22,230 / 35.6 | $125,377 / -$32,910 / -$22,230 / 35.6 | $0 / $0 / $0 |
| NY AM | c | NY-VALUE | same, xs OFF on NY-VALUE (VA | L3M | $52,588 / -$31,778 / -$22,230 / 35.2 | $52,588 / -$31,778 / -$22,230 / 35.2 | $0 / $0 / $0 |
| NY AM | c | NY-NODE | same, xs OFF on NY-VALUE (VA | all months | $572,921 / -$145,924 / -$39,796 / 14.2 | $569,599 / -$144,988 / -$39,796 / 13.9 | -$3,321 / $936 / $0 |
| NY AM | c | NY-NODE | same, xs OFF on NY-VALUE (VA | fold A | $235,900 / -$58,556 / -$29,676 / 12.8 | $228,702 / -$56,440 / -$29,676 / 12.1 | -$7,199 / $2,115 / $0 |
| NY AM | c | NY-NODE | same, xs OFF on NY-VALUE (VA | fold B | $337,021 / -$145,924 / -$39,796 / 15.2 | $340,898 / -$144,988 / -$39,796 / 15.1 | $3,877 / $936 / $0 |
| NY AM | c | NY-NODE | same, xs OFF on NY-VALUE (VA | L6M | $350,341 / -$40,389 / -$39,796 / 14.2 | $349,472 / -$40,389 / -$39,796 / 14.1 | -$869 / $0 / $0 |
| NY AM | c | NY-NODE | same, xs OFF on NY-VALUE (VA | L3M | $129,815 / -$27,437 / -$10,710 / 11.9 | $128,405 / -$27,437 / -$10,710 / 11.8 | -$1,410 / $0 / $0 |
| NY AM | c | NY-OFI | same, xs OFF on NY-VALUE (VA | all months | $357,982 / -$96,960 / -$40,636 / 32.3 | $364,741 / -$96,308 / -$40,636 / 29.9 | $6,759 / $651 / $0 |
| NY AM | c | NY-OFI | same, xs OFF on NY-VALUE (VA | fold A | $159,795 / -$56,515 / -$19,285 / 30.7 | $158,471 / -$61,546 / -$19,285 / 27.7 | -$1,323 / -$5,031 / $0 |
| NY AM | c | NY-OFI | same, xs OFF on NY-VALUE (VA | fold B | $198,188 / -$96,960 / -$40,636 / 33.5 | $206,270 / -$96,308 / -$40,636 / 31.7 | $8,082 / $651 / $0 |
| NY AM | c | NY-OFI | same, xs OFF on NY-VALUE (VA | L6M | $60,838 / -$25,583 / -$12,938 / 33.5 | $60,184 / -$24,207 / -$13,473 / 32.3 | -$654 / $1,376 / -$535 |
| NY AM | c | NY-OFI | same, xs OFF on NY-VALUE (VA | L3M | $14,536 / -$20,517 / -$10,238 / 33.8 | $13,852 / -$21,998 / -$13,473 / 31.6 | -$684 / -$1,481 / -$3,235 |
| Asia | a | AS-NR7 | relay current set | all months | $403,205 / -$61,703 / -$21,251 / 35.6 | $386,770 / -$62,843 / -$21,251 / 33.8 | -$16,436 / -$1,140 / $0 |
| Asia | a | AS-NR7 | relay current set | fold A | $158,901 / -$22,588 / -$12,897 / 27.5 | $143,288 / -$22,075 / -$20,936 / 25.1 | -$15,613 / $513 / -$8,039 |
| Asia | a | AS-NR7 | relay current set | fold B | $244,304 / -$61,703 / -$21,251 / 40.4 | $243,482 / -$62,843 / -$21,251 / 39.1 | -$822 / -$1,140 / $0 |
| Asia | a | AS-NR7 | relay current set | L6M | $207,254 / -$39,379 / -$21,251 / 41.3 | $205,985 / -$41,578 / -$21,251 / 40.5 | -$1,269 / -$2,199 / $0 |
| Asia | a | AS-NR7 | relay current set | L3M | -$7,415 / -$39,379 / -$21,251 / 46.0 | -$10,574 / -$41,578 / -$21,251 / 46.0 | -$3,159 / -$2,199 / $0 |
| Asia | a | AS-RSI | relay current set | all months | $194,046 / -$39,477 / -$12,202 / 16.1 | $191,028 / -$31,044 / -$11,216 / 13.4 | -$3,019 / $8,433 / $986 |
| Asia | a | AS-RSI | relay current set | fold A | $40,813 / -$37,606 / -$10,673 / 13.8 | $44,176 / -$27,780 / -$8,588 / 10.3 | $3,363 / $9,826 / $2,085 |
| Asia | a | AS-RSI | relay current set | fold B | $153,233 / -$25,416 / -$12,202 / 17.4 | $146,851 / -$21,321 / -$11,216 / 15.2 | -$6,382 / $4,095 / $986 |
| Asia | a | AS-RSI | relay current set | L6M | $122,238 / -$9,868 / -$6,634 / 13.4 | $110,865 / -$9,868 / -$7,781 / 11.7 | -$11,373 / $0 / -$1,147 |
| Asia | a | AS-RSI | relay current set | L3M | $56,750 / -$9,868 / -$6,634 / 12.9 | $44,987 / -$9,868 / -$7,781 / 11.1 | -$11,763 / $0 / -$1,147 |
| Asia | a | AS-VWAPBRK | relay current set | all months | $472,535 / -$44,663 / -$20,728 / 24.6 | $476,435 / -$43,793 / -$20,728 / 23.7 | $3,900 / $870 / $0 |
| Asia | a | AS-VWAPBRK | relay current set | fold A | $84,418 / -$44,663 / -$15,376 / 21.9 | $85,928 / -$43,793 / -$15,376 / 21.2 | $1,510 / $870 / $0 |
| Asia | a | AS-VWAPBRK | relay current set | fold B | $388,117 / -$29,670 / -$20,728 / 26.2 | $390,507 / -$29,670 / -$20,728 / 25.2 | $2,390 / $0 / $0 |
| Asia | a | AS-VWAPBRK | relay current set | L6M | $113,431 / -$29,670 / -$19,063 / 28.1 | $113,951 / -$29,670 / -$19,063 / 26.9 | $520 / $0 / $0 |
| Asia | a | AS-VWAPBRK | relay current set | L3M | $29,491 / -$28,794 / -$19,063 / 28.4 | $33,085 / -$28,159 / -$19,063 / 25.7 | $3,595 / $635 / $0 |
| Asia | b | AS-NR7 | same, xs OFF on AS-NR7 and A | all months | $403,205 / -$61,703 / -$21,251 / 35.6 | $403,205 / -$61,703 / -$21,251 / 35.6 | $0 / $0 / $0 |
| Asia | b | AS-NR7 | same, xs OFF on AS-NR7 and A | fold A | $158,901 / -$22,588 / -$12,897 / 27.5 | $158,901 / -$22,588 / -$12,897 / 27.5 | $0 / $0 / $0 |
| Asia | b | AS-NR7 | same, xs OFF on AS-NR7 and A | fold B | $244,304 / -$61,703 / -$21,251 / 40.4 | $244,304 / -$61,703 / -$21,251 / 40.4 | $0 / $0 / $0 |
| Asia | b | AS-NR7 | same, xs OFF on AS-NR7 and A | L6M | $207,254 / -$39,379 / -$21,251 / 41.3 | $207,254 / -$39,379 / -$21,251 / 41.3 | $0 / $0 / $0 |
| Asia | b | AS-NR7 | same, xs OFF on AS-NR7 and A | L3M | -$7,415 / -$39,379 / -$21,251 / 46.0 | -$7,415 / -$39,379 / -$21,251 / 46.0 | $0 / $0 / $0 |
| Asia | b | AS-RSI | same, xs OFF on AS-NR7 and A | all months | $194,046 / -$39,477 / -$12,202 / 16.1 | $194,046 / -$39,477 / -$12,202 / 16.1 | $0 / $0 / $0 |
| Asia | b | AS-RSI | same, xs OFF on AS-NR7 and A | fold A | $40,813 / -$37,606 / -$10,673 / 13.8 | $40,813 / -$37,606 / -$10,673 / 13.8 | $0 / $0 / $0 |
| Asia | b | AS-RSI | same, xs OFF on AS-NR7 and A | fold B | $153,233 / -$25,416 / -$12,202 / 17.4 | $153,233 / -$25,416 / -$12,202 / 17.4 | $0 / $0 / $0 |
| Asia | b | AS-RSI | same, xs OFF on AS-NR7 and A | L6M | $122,238 / -$9,868 / -$6,634 / 13.4 | $122,238 / -$9,868 / -$6,634 / 13.4 | $0 / $0 / $0 |
| Asia | b | AS-RSI | same, xs OFF on AS-NR7 and A | L3M | $56,750 / -$9,868 / -$6,634 / 12.9 | $56,750 / -$9,868 / -$6,634 / 12.9 | $0 / $0 / $0 |
| Asia | b | AS-VWAPBRK | same, xs OFF on AS-NR7 and A | all months | $472,535 / -$44,663 / -$20,728 / 24.6 | $476,435 / -$43,793 / -$20,728 / 23.7 | $3,900 / $870 / $0 |
| Asia | b | AS-VWAPBRK | same, xs OFF on AS-NR7 and A | fold A | $84,418 / -$44,663 / -$15,376 / 21.9 | $85,928 / -$43,793 / -$15,376 / 21.2 | $1,510 / $870 / $0 |
| Asia | b | AS-VWAPBRK | same, xs OFF on AS-NR7 and A | fold B | $388,117 / -$29,670 / -$20,728 / 26.2 | $390,507 / -$29,670 / -$20,728 / 25.2 | $2,390 / $0 / $0 |
| Asia | b | AS-VWAPBRK | same, xs OFF on AS-NR7 and A | L6M | $113,431 / -$29,670 / -$19,063 / 28.1 | $113,951 / -$29,670 / -$19,063 / 26.9 | $520 / $0 / $0 |
| Asia | b | AS-VWAPBRK | same, xs OFF on AS-NR7 and A | L3M | $29,491 / -$28,794 / -$19,063 / 28.4 | $33,085 / -$28,159 / -$19,063 / 25.7 | $3,595 / $635 / $0 |
| NY PM | a | NP-ZN | relay current set | all months | $427,694 / -$65,507 / -$25,780 / 17.1 | $432,969 / -$65,507 / -$25,780 / 17.0 | $5,276 / $0 / $0 |
| NY PM | a | NP-ZN | relay current set | fold A | $232,001 / -$33,312 / -$12,941 / 12.4 | $232,001 / -$33,312 / -$12,941 / 12.4 | $0 / $0 / $0 |
| NY PM | a | NP-ZN | relay current set | fold B | $195,693 / -$65,507 / -$25,780 / 20.6 | $200,969 / -$65,507 / -$25,780 / 20.5 | $5,276 / $0 / $0 |
| NY PM | a | NP-ZN | relay current set | L6M | $120,361 / -$65,507 / -$25,780 / 20.9 | $125,637 / -$65,507 / -$25,780 / 20.6 | $5,276 / $0 / $0 |
| NY PM | a | NP-ZN | relay current set | L3M | $113,475 / -$8,037 / -$4,961 / 12.3 | $118,750 / -$8,037 / -$4,961 / 11.9 | $5,276 / $0 / $0 |
| NY PM | a | NP-YM | relay current set | all months | $401,800 / -$29,932 / -$20,061 / 15.7 | $413,928 / -$23,086 / -$20,061 / 12.9 | $12,128 / $6,846 / $0 |
| NY PM | a | NP-YM | relay current set | fold A | $237,156 / -$29,932 / -$16,982 / 15.1 | $262,333 / -$21,644 / -$9,286 / 12.2 | $25,177 / $8,288 / $7,696 |
| NY PM | a | NP-YM | relay current set | fold B | $164,645 / -$23,160 / -$20,061 / 16.4 | $151,595 / -$23,086 / -$20,061 / 13.8 | -$13,050 / $75 / $0 |
| NY PM | a | NP-YM | relay current set | L6M | $75,508 / -$17,603 / -$12,320 / 15.7 | $72,128 / -$16,013 / -$12,320 / 12.2 | -$3,380 / $1,590 / $0 |
| NY PM | a | NP-YM | relay current set | L3M | $32,339 / -$12,152 / -$5,991 / 13.5 | $27,369 / -$13,437 / -$4,941 / 6.8 | -$4,970 / -$1,285 / $1,050 |
| London | a | LO-CRUDE | relay set (ZB SCRR=0.4/0.1) | all months | $321,797 / -$109,130 / -$55,970 / 8.2 | $321,797 / -$109,130 / -$55,970 / 8.2 | $0 / $0 / $0 |
| London | a | LO-CRUDE | relay set (ZB SCRR=0.4/0.1) | fold A | $107,029 / -$81,445 / -$33,131 / 5.8 | $107,029 / -$81,445 / -$33,131 / 5.8 | $0 / $0 / $0 |
| London | a | LO-CRUDE | relay set (ZB SCRR=0.4/0.1) | fold B | $214,769 / -$81,655 / -$55,970 / 9.9 | $214,769 / -$81,655 / -$55,970 / 9.9 | $0 / $0 / $0 |
| London | a | LO-CRUDE | relay set (ZB SCRR=0.4/0.1) | L6M | $157,804 / -$36,116 / -$26,917 / 10.0 | $157,804 / -$36,116 / -$26,917 / 10.0 | $0 / $0 / $0 |
| London | a | LO-CRUDE | relay set (ZB SCRR=0.4/0.1) | L3M | $111,261 / -$36,074 / -$14,599 / 10.1 | $111,261 / -$36,074 / -$14,599 / 10.1 | $0 / $0 / $0 |
| London | a | LO-IMB | relay set (ZB SCRR=0.4/0.1) | all months | $46,838 / -$32,553 / -$12,792 / 28.4 | $52,217 / -$26,101 / -$10,127 / 20.8 | $5,379 / $6,452 / $2,665 |
| London | a | LO-IMB | relay set (ZB SCRR=0.4/0.1) | fold A | $3,293 / -$19,760 / -$7,589 / 27.0 | $10,181 / -$16,596 / -$7,688 / 18.1 | $6,889 / $3,165 / -$99 |
| London | a | LO-IMB | relay set (ZB SCRR=0.4/0.1) | fold B | $43,545 / -$13,266 / -$14,209 / 29.4 | $42,036 / -$14,537 / -$11,544 / 22.7 | -$1,510 / -$1,271 / $2,665 |
| London | a | LO-IMB | relay set (ZB SCRR=0.4/0.1) | L6M | $28,465 / -$7,209 / -$3,816 / 29.5 | $27,227 / -$7,096 / -$4,816 / 23.7 | -$1,237 / $112 / -$1,000 |
| London | a | LO-IMB | relay set (ZB SCRR=0.4/0.1) | L3M | $3,396 / -$7,209 / -$3,151 / 30.0 | $1,973 / -$7,096 / -$4,816 / 23.4 | -$1,423 / $112 / -$1,665 |
| London | a | LO-ZB | relay set (ZB SCRR=0.4/0.1) | all months | $107,575 / -$62,575 / -$19,866 / 8.9 | $164,978 / -$39,024 / -$20,286 / 6.6 | $57,403 / $23,551 / -$420 |
| London | a | LO-ZB | relay set (ZB SCRR=0.4/0.1) | fold A | $58,142 / -$36,085 / -$7,659 / 5.4 | $44,118 / -$36,615 / -$9,549 / 4.3 | -$14,024 / -$530 / -$1,890 |
| London | a | LO-ZB | relay set (ZB SCRR=0.4/0.1) | fold B | $49,433 / -$62,575 / -$19,866 / 11.0 | $120,860 / -$39,024 / -$20,286 / 7.9 | $71,427 / $23,551 / -$420 |
| London | a | LO-ZB | relay set (ZB SCRR=0.4/0.1) | L6M | $27,585 / -$29,756 / -$13,251 / 12.2 | $72,829 / -$26,206 / -$9,899 / 8.2 | $45,244 / $3,550 / $3,352 |
| London | a | LO-ZB | relay set (ZB SCRR=0.4/0.1) | L3M | $34,427 / -$28,094 / -$13,251 / 11.2 | $55,849 / -$26,206 / -$9,652 / 7.8 | $21,423 / $1,888 / $3,599 |
| London | a2 | LO-CRUDE | with ZB SCRR=0.5/0.1 (SBK re | all months | $321,797 / -$109,130 / -$55,970 / 8.2 | $321,797 / -$109,130 / -$55,970 / 8.2 | $0 / $0 / $0 |
| London | a2 | LO-CRUDE | with ZB SCRR=0.5/0.1 (SBK re | fold A | $107,029 / -$81,445 / -$33,131 / 5.8 | $107,029 / -$81,445 / -$33,131 / 5.8 | $0 / $0 / $0 |
| London | a2 | LO-CRUDE | with ZB SCRR=0.5/0.1 (SBK re | fold B | $214,769 / -$81,655 / -$55,970 / 9.9 | $214,769 / -$81,655 / -$55,970 / 9.9 | $0 / $0 / $0 |
| London | a2 | LO-CRUDE | with ZB SCRR=0.5/0.1 (SBK re | L6M | $157,804 / -$36,116 / -$26,917 / 10.0 | $157,804 / -$36,116 / -$26,917 / 10.0 | $0 / $0 / $0 |
| London | a2 | LO-CRUDE | with ZB SCRR=0.5/0.1 (SBK re | L3M | $111,261 / -$36,074 / -$14,599 / 10.1 | $111,261 / -$36,074 / -$14,599 / 10.1 | $0 / $0 / $0 |
| London | a2 | LO-IMB | with ZB SCRR=0.5/0.1 (SBK re | all months | $46,838 / -$32,553 / -$12,792 / 28.4 | $52,217 / -$26,101 / -$10,127 / 20.8 | $5,379 / $6,452 / $2,665 |
| London | a2 | LO-IMB | with ZB SCRR=0.5/0.1 (SBK re | fold A | $3,293 / -$19,760 / -$7,589 / 27.0 | $10,181 / -$16,596 / -$7,688 / 18.1 | $6,889 / $3,165 / -$99 |
| London | a2 | LO-IMB | with ZB SCRR=0.5/0.1 (SBK re | fold B | $43,545 / -$13,266 / -$14,209 / 29.4 | $42,036 / -$14,537 / -$11,544 / 22.7 | -$1,510 / -$1,271 / $2,665 |
| London | a2 | LO-IMB | with ZB SCRR=0.5/0.1 (SBK re | L6M | $28,465 / -$7,209 / -$3,816 / 29.5 | $27,227 / -$7,096 / -$4,816 / 23.7 | -$1,237 / $112 / -$1,000 |
| London | a2 | LO-IMB | with ZB SCRR=0.5/0.1 (SBK re | L3M | $3,396 / -$7,209 / -$3,151 / 30.0 | $1,973 / -$7,096 / -$4,816 / 23.4 | -$1,423 / $112 / -$1,665 |
| London | a2 | LO-ZB | with ZB SCRR=0.5/0.1 (SBK re | all months | $107,575 / -$62,575 / -$19,866 / 8.9 | $174,436 / -$42,149 / -$20,286 / 7.3 | $66,862 / $20,426 / -$420 |
| London | a2 | LO-ZB | with ZB SCRR=0.5/0.1 (SBK re | fold A | $58,142 / -$36,085 / -$7,659 / 5.4 | $61,485 / -$30,820 / -$9,979 / 4.5 | $3,343 / $5,266 / -$2,320 |
| London | a2 | LO-ZB | with ZB SCRR=0.5/0.1 (SBK re | fold B | $49,433 / -$62,575 / -$19,866 / 11.0 | $112,951 / -$42,149 / -$20,286 / 8.9 | $63,519 / $20,426 / -$420 |
| London | a2 | LO-ZB | with ZB SCRR=0.5/0.1 (SBK re | L6M | $27,585 / -$29,756 / -$13,251 / 12.2 | $60,251 / -$24,937 / -$9,652 / 9.5 | $32,666 / $4,819 / $3,599 |
| London | a2 | LO-ZB | with ZB SCRR=0.5/0.1 (SBK re | L3M | $34,427 / -$28,094 / -$13,251 / 11.2 | $49,985 / -$24,937 / -$9,652 / 8.8 | $15,559 / $3,157 / $3,599 |

