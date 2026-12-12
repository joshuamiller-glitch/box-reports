# LEVEL NOTE (EX-NYPM, 12 Dec 15:1xZ, after Josh's 'why minute and not tick level?'): EVERY CROSS-MARKET AND INTERNALS READING IN THIS FILE IS A 1-MINUTE READING (the last COMPLETED 1-minute bar at the decision second); NQ's own delta30 is a tick-level reading (aggressor prints, last 30 s). The finding 'the other feeds add nothing beyond the trade's own open and best' holds AT 1-MINUTE; it is NOT a finding about 5-second or tick-level readings: that question is open (EX-GATE's 5-second columns x5_*, and the NQ 5-second readings in MANAGER_NY_5SEC_NQ.md when it lands). Internals (TICK, TICKQ, ADD, TRIN, TRINQ) exist on the box ONLY at 1-minute (RTH, 3 Jan 2023 - 27 Nov 2026): no sub-minute internals file exists.

# MANAGER_FEEDS_ADD_NY (EX-NYPM, 12 Dec 2026). Path (tape) NOT exact. For each NY book and decision second (120 s and 300 s): does a feed tell the STOPS from the WINS (class by the book's own bracket) BEYOND what the trade's own open and best already tell? Columns: ALONE = AUC of the feed alone to tell WIN from STOP (0.5 = nothing; below 0.5 = the feed moves the other way); ADD = the change in cross-validated AUC (logistic, 4 time blocks, STOP as the target) when the feed is added to [open, best] on the SAME rows; BAND = the 95th percentile of ADD when the feed column is shuffled (40 shuffles): a feed ADDS only if ADD is above BAND. n = STOP + WIN trades with the feed present (the internals have no history after 27 Nov 2026). Feeds are direction-signed readings at the last completed minute (ES, RTY, YM, ZN, ZB, 6J, CL: z-scored move since the entry minute; TICK level; TICKQ and ADD change since the entry minute; TRIN as -(TRIN-1) change; nqd30 = NQ signed volume share over the last 30 s). 'OWN' = AUC of open + best alone.

# READING (EX-NYPM)
1. WHERE THE OTHER FEEDS ADD NOTHING: NY-NODE, NY-OFI and konma04: in none of its 24 feed-second cells (12 feeds x 2 seconds) does any of the 12 feeds (NQ delta30, ES, RTY, YM, ZN, ZB, 6J, CL, TICK, TICKQ, ADD, TRIN) add to the trade's own open and best beyond its shuffle band; stacking all feeds does not raise the AUC beyond the second decimal (see the STACKED line of each block). NY-FIB: three cells of +0.005 to +0.007 (ZB, ZN, TRIN at 120 s), at the size of the shuffle band.
2. WHERE THEY DO ADD (the 21 cells at the bottom): konmc01 at 120 s: TRIN change (+0.051 AUC, n=135) and TICKQ change (+0.027); NP-DOW at 120 s TICKQ change (+0.025, n=253) and at 300 s TICK level (+0.016); NY-BOLL TRIN and ES (+0.014); NY-EMA TICK level (+0.013); NP-DELTA TICK level and ADD (+0.011, +0.008); KO-NK2 ADD and TRIN (+0.010); KO-NPA04 6J (+0.010). These are the books with the fewest trades (n 135-285): with 288 cells and a 95 percent band about 14 false positives are expected by chance; 21 were found: the excess is about 7 cells. THE ONLY CELLS WORTH A SHADOW LOOK: konmc01 TRIN / TICKQ at 120 s and NP-DOW TICKQ at 120 s (the sizes are 2.5 to 5 AUC points on one book each, n of one to two hundred, one decision second). Nothing for NY-NODE at a stop-out string (the string trades are in the NODE class counts; no feed cell adds on the NODE book).
3. WHAT 'NOTHING' MEANS: it is a statement about telling this book's STOPS from its WINS at 120 and 300 s with a linear score on [open, best] plus one feed: it does not say the feeds are useless for choosing ENTRIES, for the day type, or for a combination rule on a different target (the relay asked for internals and other instruments explicitly: they are in every profile as the turn-against legs with their path precision, and as logged inputs). Internals have no history after 27 Nov 2026 (the cells use the trades up to then).
4. METHOD: logistic regression with 4 time-block cross-validation; the ADD is the change in AUC when the feed is added to [open, best] on the same rows; BAND = 95th percentile of 40 shuffles of the feed column; ALONE is the Mann-Whitney AUC of the feed for WIN vs STOP (below 0.5 = the feed moves the other way, e.g. TRIN, CL, 6J inverse). Script EXNYPM_mgr_feeds.py (features EXNYPM_mgr_feat.py).

----- THE TABLE

NY-NODE t=120 s: n=1559 (STOP 351, WIN 1208); OWN AUC 0.844; STACKED (all 12 feeds with data) own 0.841 -> 0.839 (-0.002), n=1352
   nqd30 alone 0.58 add -0.001 band +0.001  | ES alone 0.71 add -0.002 band +0.001  | RTY alone 0.63 add -0.001 band +0.001  | YM alone 0.61 add -0.001 band +0.001  | ZN alone 0.45 add +0.002 band +0.001  | ZB alone 0.46 add +0.001 band +0.002  | 6J alone 0.48 add +0.001 band +0.001  | CL alone 0.50 add -0.000 band +0.001  | TICK_lvl alone 0.61 add +0.001 band +0.001  | TICKQ_chg alone 0.63 add -0.001 band +0.000  | ADD_chg alone 0.58 add -0.001 band +0.000  | TRIN_chg alone 0.60 add +0.000 band +0.001 

NY-NODE t=300 s: n=1554 (STOP 350, WIN 1204); OWN AUC 0.916; STACKED (all 12 feeds with data) own 0.912 -> 0.907 (-0.005), n=1348
   nqd30 alone 0.57 add -0.001 band +0.000  | ES alone 0.82 add -0.001 band +0.000  | RTY alone 0.68 add -0.001 band +0.000  | YM alone 0.64 add -0.000 band +0.000  | ZN alone 0.47 add -0.001 band +0.000  | ZB alone 0.49 add -0.000 band +0.000  | 6J alone 0.50 add -0.001 band +0.000  | CL alone 0.48 add -0.000 band +0.000  | TICK_lvl alone 0.58 add +0.000 band +0.001  | TICKQ_chg alone 0.63 add -0.001 band +0.000  | ADD_chg alone 0.62 add -0.000 band +0.000  | TRIN_chg alone 0.62 add -0.000 band +0.000 

NY-OFI t=120 s: n=830 (STOP 398, WIN 432); OWN AUC 0.743; STACKED (all 12 feeds with data) own 0.743 -> 0.721 (-0.021), n=807
   nqd30 alone 0.59 add -0.004 band +0.002  | ES alone 0.66 add -0.000 band +0.001  | RTY alone 0.62 add -0.001 band +0.001  | YM alone 0.58 add -0.003 band +0.002  | ZN alone 0.51 add -0.002 band +0.001  | ZB alone 0.52 add -0.002 band +0.002  | 6J alone 0.53 add -0.001 band +0.001  | CL alone 0.47 add -0.002 band +0.002  | TICK_lvl alone 0.57 add +0.002 band +0.001  | TICKQ_chg alone 0.60 add -0.002 band +0.001  | ADD_chg alone 0.58 add +0.001 band +0.001  | TRIN_chg alone 0.54 add -0.002 band +0.003 

NY-OFI t=300 s: n=825 (STOP 394, WIN 431); OWN AUC 0.831; STACKED (all 12 feeds with data) own 0.828 -> 0.820 (-0.008), n=802
   nqd30 alone 0.55 add -0.002 band +0.001  | ES alone 0.78 add +0.000 band +0.002  | RTY alone 0.72 add +0.001 band +0.002  | YM alone 0.65 add -0.002 band +0.001  | ZN alone 0.54 add +0.003 band +0.001  | ZB alone 0.54 add -0.000 band +0.002  | 6J alone 0.58 add +0.001 band +0.001  | CL alone 0.43 add +0.000 band +0.002  | TICK_lvl alone 0.61 add +0.000 band +0.002  | TICKQ_chg alone 0.66 add +0.000 band +0.001  | ADD_chg alone 0.65 add +0.002 band +0.002  | TRIN_chg alone 0.56 add -0.000 band +0.001 

NY-FIB t=120 s: n=659 (STOP 296, WIN 363); OWN AUC 0.690; STACKED (all 12 feeds with data) own 0.704 -> 0.697 (-0.007), n=601
   nqd30 alone 0.56 add -0.002 band +0.004  | ES alone 0.63 add +0.000 band +0.001  | RTY alone 0.58 add -0.002 band +0.002  | YM alone 0.56 add -0.002 band +0.002  | ZN alone 0.51 add +0.005 band +0.003 ADDS | ZB alone 0.54 add +0.007 band +0.005 ADDS | 6J alone 0.52 add -0.002 band +0.005  | CL alone 0.48 add -0.000 band +0.003  | TICK_lvl alone 0.56 add +0.004 band +0.004  | TICKQ_chg alone 0.54 add -0.002 band +0.006  | ADD_chg alone 0.52 add -0.003 band +0.004  | TRIN_chg alone 0.49 add +0.005 band +0.003 ADDS

NY-FIB t=300 s: n=659 (STOP 296, WIN 363); OWN AUC 0.755; STACKED (all 12 feeds with data) own 0.759 -> 0.758 (-0.002), n=601
   nqd30 alone 0.53 add -0.003 band +0.001  | ES alone 0.70 add -0.001 band +0.002  | RTY alone 0.62 add -0.001 band +0.001  | YM alone 0.58 add -0.001 band +0.002  | ZN alone 0.49 add -0.000 band +0.002  | ZB alone 0.49 add -0.000 band +0.003  | 6J alone 0.51 add +0.001 band +0.004  | CL alone 0.48 add -0.001 band +0.001  | TICK_lvl alone 0.59 add +0.005 band +0.002  | TICKQ_chg alone 0.58 add +0.000 band +0.003  | ADD_chg alone 0.55 add -0.001 band +0.003  | TRIN_chg alone 0.53 add +0.001 band +0.002 

konma04 t=120 s: n=504 (STOP 164, WIN 340); OWN AUC 0.817; STACKED (all 12 feeds with data) own 0.807 -> 0.775 (-0.032), n=476
   nqd30 alone 0.59 add -0.002 band +0.002  | ES alone 0.72 add -0.002 band +0.002  | RTY alone 0.60 add -0.006 band +0.002  | YM alone 0.61 add -0.002 band +0.003  | ZN alone 0.50 add -0.002 band +0.001  | ZB alone 0.51 add -0.001 band +0.001  | 6J alone 0.51 add -0.002 band +0.002  | CL alone 0.48 add -0.003 band +0.001  | TICK_lvl alone 0.60 add -0.002 band +0.001  | TICKQ_chg alone 0.61 add -0.000 band +0.000  | ADD_chg alone 0.56 add -0.004 band +0.003  | TRIN_chg alone 0.53 add -0.001 band +0.004 

konma04 t=300 s: n=500 (STOP 162, WIN 338); OWN AUC 0.919; STACKED (all 12 feeds with data) own 0.909 -> 0.897 (-0.012), n=472
   nqd30 alone 0.56 add -0.000 band +0.001  | ES alone 0.84 add -0.001 band +0.000  | RTY alone 0.67 add -0.001 band +0.000  | YM alone 0.65 add -0.001 band +0.000  | ZN alone 0.49 add -0.002 band +0.002  | ZB alone 0.52 add -0.002 band +0.001  | 6J alone 0.53 add -0.000 band +0.001  | CL alone 0.48 add -0.002 band +0.001  | TICK_lvl alone 0.59 add -0.001 band +0.001  | TICKQ_chg alone 0.63 add -0.000 band +0.001  | ADD_chg alone 0.59 add -0.001 band +0.001  | TRIN_chg alone 0.59 add -0.003 band +0.000 

NY-BOLL t=120 s: n=182 (STOP 40, WIN 142); OWN AUC 0.685; STACKED (all 12 feeds with data) own 0.687 -> 0.619 (-0.067), n=176
   nqd30 alone 0.56 add -0.023 band +0.016  | ES alone 0.74 add +0.014 band +0.013 ADDS | RTY alone 0.60 add -0.002 band +0.013  | YM alone 0.63 add +0.011 band +0.019  | ZN alone 0.53 add -0.004 band +0.012  | ZB alone 0.53 add -0.017 band +0.012  | 6J alone 0.50 add -0.011 band +0.026  | CL alone 0.45 add -0.011 band +0.010  | TICK_lvl alone 0.52 add -0.005 band +0.025  | TICKQ_chg alone 0.59 add -0.002 band +0.026  | ADD_chg alone 0.57 add +0.001 band +0.011  | TRIN_chg alone 0.52 add -0.004 band +0.024 

NY-BOLL t=300 s: n=182 (STOP 40, WIN 142); OWN AUC 0.815; STACKED (all 12 feeds with data) own 0.806 -> 0.765 (-0.041), n=176
   nqd30 alone 0.49 add +0.001 band +0.002  | ES alone 0.82 add -0.000 band +0.009  | RTY alone 0.61 add -0.006 band +0.008  | YM alone 0.69 add +0.007 band +0.011  | ZN alone 0.56 add -0.010 band +0.007  | ZB alone 0.60 add -0.006 band +0.012  | 6J alone 0.50 add -0.009 band +0.004  | CL alone 0.43 add -0.004 band +0.007  | TICK_lvl alone 0.55 add -0.004 band +0.004  | TICKQ_chg alone 0.59 add -0.021 band +0.010  | ADD_chg alone 0.61 add +0.003 band +0.005  | TRIN_chg alone 0.49 add +0.014 band +0.009 ADDS

NY-EMA t=120 s: n=283 (STOP 84, WIN 199); OWN AUC 0.773; STACKED (all 12 feeds with data) own 0.784 -> 0.750 (-0.033), n=264
   nqd30 alone 0.60 add -0.015 band +0.007  | ES alone 0.67 add +0.000 band +0.011  | RTY alone 0.65 add -0.008 band +0.006  | YM alone 0.60 add -0.001 band +0.009  | ZN alone 0.50 add +0.000 band +0.003  | ZB alone 0.52 add +0.003 band +0.004  | 6J alone 0.60 add -0.008 band +0.008  | CL alone 0.47 add -0.005 band +0.004  | TICK_lvl alone 0.60 add +0.013 band +0.011 ADDS | TICKQ_chg alone 0.62 add -0.004 band +0.011  | ADD_chg alone 0.58 add -0.005 band +0.004  | TRIN_chg alone 0.61 add +0.007 band +0.008 

NY-EMA t=300 s: n=283 (STOP 84, WIN 199); OWN AUC 0.878; STACKED (all 12 feeds with data) own 0.883 -> 0.853 (-0.030), n=264
   nqd30 alone 0.54 add -0.002 band +0.003  | ES alone 0.80 add -0.003 band +0.004  | RTY alone 0.65 add +0.008 band +0.004 ADDS | YM alone 0.61 add +0.001 band +0.003  | ZN alone 0.51 add +0.002 band +0.003  | ZB alone 0.53 add -0.001 band +0.004  | 6J alone 0.53 add -0.004 band +0.005  | CL alone 0.47 add -0.003 band +0.002  | TICK_lvl alone 0.54 add -0.004 band +0.002  | TICKQ_chg alone 0.61 add +0.002 band +0.002  | ADD_chg alone 0.59 add -0.002 band +0.004  | TRIN_chg alone 0.61 add -0.003 band +0.005 

konmc01 t=120 s: n=174 (STOP 42, WIN 132); OWN AUC 0.814; STACKED (all 9 feeds with data) own 0.810 -> 0.769 (-0.041), n=167
   nqd30 alone 0.59 add -0.007 band +0.008  | ES alone 0.65 add +0.002 band +0.008  | RTY alone 0.53 add -0.003 band +0.011  | YM alone 0.49 add +0.003 band +0.012  | ZN alone 0.45 add -0.004 band +0.013  | ZB alone 0.45 add -0.001 band +0.004  | 6J alone 0.44 add -0.025 band +0.004  | CL alone 0.49 add -0.010 band +0.006  | TICK_lvl alone 0.55 add +0.001 band +0.005  | TICKQ_chg alone 0.48 add +0.027 band +0.014 ADDS | ADD_chg alone 0.52 add +0.001 band +0.015  | TRIN_chg alone 0.39 add +0.051 band +0.009 ADDS

konmc01 t=300 s: n=174 (STOP 42, WIN 132); OWN AUC 0.862; STACKED (all 9 feeds with data) own 0.859 -> 0.829 (-0.030), n=167
   nqd30 alone 0.59 add -0.008 band +0.003  | ES alone 0.76 add +0.000 band +0.005  | RTY alone 0.56 add -0.003 band +0.003  | YM alone 0.47 add +0.003 band +0.004  | ZN alone 0.47 add -0.007 band +0.003  | ZB alone 0.47 add -0.008 band +0.001  | 6J alone 0.47 add -0.009 band +0.005  | CL alone 0.50 add -0.007 band +0.004  | TICK_lvl alone 0.55 add -0.008 band +0.004  | TICKQ_chg alone 0.52 add -0.007 band +0.011  | ADD_chg alone 0.47 add -0.000 band +0.015  | TRIN_chg alone 0.45 add +0.009 band +0.011 

KO-NK2 t=120 s: n=185 (STOP 34, WIN 151); OWN AUC 0.743; STACKED (all 12 feeds with data) own 0.743 -> 0.732 (-0.011), n=172
   nqd30 alone 0.61 add +0.008 band +0.010  | ES alone 0.69 add -0.007 band +0.006  | RTY alone 0.60 add -0.020 band +0.011  | YM alone 0.54 add -0.015 band +0.010  | ZN alone 0.56 add -0.006 band +0.015  | ZB alone 0.56 add -0.004 band +0.013  | 6J alone 0.51 add -0.008 band +0.011  | CL alone 0.58 add -0.018 band +0.007  | TICK_lvl alone 0.58 add +0.007 band +0.008  | TICKQ_chg alone 0.62 add +0.000 band +0.007  | ADD_chg alone 0.44 add +0.010 band +0.007 ADDS | TRIN_chg alone 0.60 add -0.025 band +0.001 

KO-NK2 t=300 s: n=185 (STOP 34, WIN 151); OWN AUC 0.858; STACKED (all 12 feeds with data) own 0.848 -> 0.829 (-0.019), n=172
   nqd30 alone 0.54 add -0.001 band +0.007  | ES alone 0.80 add +0.001 band +0.010  | RTY alone 0.69 add -0.002 band +0.004  | YM alone 0.65 add -0.003 band +0.005  | ZN alone 0.58 add -0.004 band +0.007  | ZB alone 0.59 add -0.002 band +0.004  | 6J alone 0.48 add +0.007 band +0.006 ADDS | CL alone 0.51 add -0.002 band +0.010  | TICK_lvl alone 0.56 add -0.002 band +0.007  | TICKQ_chg alone 0.63 add +0.002 band +0.005  | ADD_chg alone 0.52 add -0.000 band +0.008  | TRIN_chg alone 0.67 add +0.010 band +0.007 ADDS

NP-DELTA t=120 s: n=586 (STOP 281, WIN 305); OWN AUC 0.692; STACKED (all 12 feeds with data) own 0.688 -> 0.664 (-0.023), n=540
   nqd30 alone 0.57 add -0.001 band +0.003  | ES alone 0.62 add -0.009 band +0.002  | RTY alone 0.58 add -0.006 band +0.004  | YM alone 0.58 add -0.006 band +0.003  | ZN alone 0.50 add -0.011 band +0.002  | ZB alone 0.48 add -0.008 band +0.002  | 6J alone 0.53 add -0.004 band +0.003  | CL alone 0.50 add -0.000 band +0.001  | TICK_lvl alone 0.52 add +0.011 band +0.002 ADDS | TICKQ_chg alone 0.57 add -0.007 band +0.003  | ADD_chg alone 0.49 add +0.008 band +0.001 ADDS | TRIN_chg alone 0.54 add -0.005 band +0.004 

NP-DELTA t=300 s: n=583 (STOP 279, WIN 304); OWN AUC 0.769; STACKED (all 12 feeds with data) own 0.776 -> 0.764 (-0.012), n=539
   nqd30 alone 0.55 add -0.003 band +0.003  | ES alone 0.75 add +0.001 band +0.002  | RTY alone 0.69 add -0.004 band +0.001  | YM alone 0.70 add +0.004 band +0.003  | ZN alone 0.52 add -0.002 band +0.002  | ZB alone 0.52 add -0.002 band +0.002  | 6J alone 0.52 add -0.002 band +0.001  | CL alone 0.47 add +0.001 band +0.002  | TICK_lvl alone 0.64 add +0.002 band +0.002  | TICKQ_chg alone 0.67 add -0.002 band +0.001  | ADD_chg alone 0.61 add -0.004 band +0.001  | TRIN_chg alone 0.61 add +0.001 band +0.002 

NP-DOW t=120 s: n=253 (STOP 72, WIN 181); OWN AUC 0.713; STACKED (all 12 feeds with data) own 0.721 -> 0.736 (+0.015), n=250
   nqd30 alone 0.54 add -0.006 band +0.003  | ES alone 0.66 add +0.010 band +0.008 ADDS | RTY alone 0.65 add -0.002 band +0.009  | YM alone 0.60 add +0.011 band +0.012  | ZN alone 0.51 add -0.007 band +0.003  | ZB alone 0.56 add -0.005 band +0.006  | 6J alone 0.58 add +0.007 band +0.009  | CL alone 0.48 add -0.006 band +0.009  | TICK_lvl alone 0.58 add -0.009 band +0.004  | TICKQ_chg alone 0.57 add +0.025 band +0.010 ADDS | ADD_chg alone 0.61 add -0.004 band +0.006  | TRIN_chg alone 0.57 add -0.003 band +0.016 

NP-DOW t=300 s: n=252 (STOP 71, WIN 181); OWN AUC 0.759; STACKED (all 12 feeds with data) own 0.764 -> 0.761 (-0.002), n=249
   nqd30 alone 0.48 add +0.005 band +0.012  | ES alone 0.69 add +0.010 band +0.004 ADDS | RTY alone 0.66 add -0.002 band +0.009  | YM alone 0.62 add +0.009 band +0.010  | ZN alone 0.54 add -0.011 band +0.003  | ZB alone 0.56 add -0.003 band +0.018  | 6J alone 0.59 add -0.002 band +0.008  | CL alone 0.49 add -0.006 band +0.008  | TICK_lvl alone 0.52 add +0.016 band +0.010 ADDS | TICKQ_chg alone 0.59 add +0.006 band +0.012  | ADD_chg alone 0.62 add -0.001 band +0.007  | TRIN_chg alone 0.58 add +0.001 band +0.010 
NP-BOND t=120: n=118 too few
NP-BOND t=300: n=118 too few

KO-NPA04 t=120 s: n=285 (STOP 128, WIN 157); OWN AUC 0.778; STACKED (all 12 feeds with data) own 0.778 -> 0.785 (+0.007), n=278
   nqd30 alone 0.52 add -0.004 band +0.006  | ES alone 0.77 add +0.001 band +0.006  | RTY alone 0.71 add +0.001 band +0.003  | YM alone 0.69 add -0.002 band +0.004  | ZN alone 0.56 add -0.002 band +0.003  | ZB alone 0.51 add -0.001 band +0.006  | 6J alone 0.61 add +0.010 band +0.004 ADDS | CL alone 0.39 add +0.006 band +0.006 ADDS | TICK_lvl alone 0.62 add -0.006 band +0.007  | TICKQ_chg alone 0.66 add -0.001 band +0.003  | ADD_chg alone 0.62 add -0.004 band +0.006  | TRIN_chg alone 0.53 add +0.003 band +0.004 

KO-NPA04 t=300 s: n=280 (STOP 124, WIN 156); OWN AUC 0.824; STACKED (all 12 feeds with data) own 0.814 -> 0.794 (-0.020), n=273
   nqd30 alone 0.60 add -0.002 band +0.005  | ES alone 0.79 add -0.007 band +0.002  | RTY alone 0.69 add -0.003 band +0.003  | YM alone 0.70 add -0.010 band +0.004  | ZN alone 0.56 add -0.001 band +0.004  | ZB alone 0.54 add -0.001 band +0.006  | 6J alone 0.61 add -0.000 band +0.005  | CL alone 0.40 add +0.003 band +0.003  | TICK_lvl alone 0.55 add +0.006 band +0.004 ADDS | TICKQ_chg alone 0.63 add +0.001 band +0.002  | ADD_chg alone 0.62 add -0.009 band +0.001  | TRIN_chg alone 0.52 add +0.004 band +0.002 

## WHERE A FEED ADDS (ADD above its shuffle band and above +0.005 AUC): 21 of 288 feed-book-second cells
  konmc01 t=120 TRIN_chg: ADD +0.051 (band +0.009), alone 0.39, n=135
  konmc01 t=120 TICKQ_chg: ADD +0.027 (band +0.014), alone 0.48, n=135
  NP-DOW t=120 TICKQ_chg: ADD +0.025 (band +0.010), alone 0.57, n=253
  NP-DOW t=300 TICK_lvl: ADD +0.016 (band +0.010), alone 0.52, n=252
  NY-BOLL t=300 TRIN_chg: ADD +0.014 (band +0.009), alone 0.49, n=182
  NY-BOLL t=120 ES: ADD +0.014 (band +0.013), alone 0.74, n=180
  NY-EMA t=120 TICK_lvl: ADD +0.013 (band +0.011), alone 0.60, n=282
  NP-DELTA t=120 TICK_lvl: ADD +0.011 (band +0.002), alone 0.52, n=556
  KO-NK2 t=120 ADD_chg: ADD +0.010 (band +0.007), alone 0.44, n=175
  KO-NK2 t=300 TRIN_chg: ADD +0.010 (band +0.007), alone 0.67, n=175
  NP-DOW t=300 ES: ADD +0.010 (band +0.004), alone 0.69, n=250
  NP-DOW t=120 ES: ADD +0.010 (band +0.008), alone 0.66, n=251
  KO-NPA04 t=120 6J: ADD +0.010 (band +0.004), alone 0.61, n=280
  NY-EMA t=300 RTY: ADD +0.008 (band +0.004), alone 0.65, n=281
  NP-DELTA t=120 ADD_chg: ADD +0.008 (band +0.001), alone 0.49, n=556
  NY-FIB t=120 ZB: ADD +0.007 (band +0.005), alone 0.54, n=652
  KO-NK2 t=300 6J: ADD +0.007 (band +0.006), alone 0.48, n=183
  KO-NPA04 t=120 CL: ADD +0.006 (band +0.006), alone 0.39, n=285
  KO-NPA04 t=300 TICK_lvl: ADD +0.006 (band +0.004), alone 0.55, n=279
  NY-FIB t=120 ZN: ADD +0.005 (band +0.003), alone 0.51, n=652
  NY-FIB t=120 TRIN_chg: ADD +0.005 (band +0.003), alone 0.49, n=610