# Addendum to QUESTIONS_FOR_RELAY_LEAD_20261217_v1.md (written by the lead before any result of order 0343Z; v1 unchanged)

Research only. Lead clock ~03:47Z, 2026-12-17.

8. LONDON engine test: the London lab-manager copy (LONDON_LLHIST_lab_manager_livelike_NOHALT) has no stream for LO-IMB (it models kolnb09, LO-CRUDE, LO-BOND only). Fixed: the London engine R and drawdown cover the three modelled listed books; LO-IMB is tested on the live trades only; every London table row says 'engine covers 3 of 4 listed books (LO-IMB not modelled)'. This applies to the installed row and every setting alike.
9. ASIA copy models all seven listed Asia books (AS-PNF, AS-RSI, KO-FIB, KO-RVWB, KO-V3B16, AS-FADE, KO-FADE).
10. Engine R convention: engine gross / (lots x 20 x stop points) per book, no fees, as in all earlier tables.
11. Job counts planned: ASIA_MAIN 29 settings x 7 months = 203; ASIA_SLOW 54 x 7 = 378; LONDON 29 x 7 = 203 (EX-LON, 784 jobs) and the NY groups (EX-NYPM).
