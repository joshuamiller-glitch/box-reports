# Questions for the relay, lead, 16 Dec ~14:55Z (v18; research only)
EX-NYPM's port of rules 1,2,3,4,6 (pace 20) lowered exit agreement within 60 s (NY AM 59->53 of 115; NY PM 21->13 of 42); live NP-ATR shows only Stop and Target labels on its 12 trades; NP-DOW exits median 865 s from the engine's.
1. Count of live exit labels per book for 11-23..12-09 (Take, MomFade, Cut, ReadsOut, ReadsTake, Trail, Scratch, NeverWorked, ExitTimeStop, Stop, Target): is the trade file label column available for the 680 trades (LIVE_TRADES_WITH_EXITS_RELAY_0630Z.csv has exit price/time; does it hold labels)?
2. Are NP-ATR, NP-DOW (and the other NP books) exempt from the manager (MC=0, PX=0, CK=0, WL=0)? Their key strings from the per-build table would answer this.
3. Is the pace for NY books MP minutes (which values) or 20? EX-NYPM used 20.
