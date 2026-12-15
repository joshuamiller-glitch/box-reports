# PACK_CHECK_ASIA_EXGATE_v1 (EX-GATE; order 1415Z; same method and status as PACK_CHECK_LONDON_EXGATE_v1.md: the r6 folder is not on disk yet)
## (1) Dial cells (mine on EX-LON's PACK60R5G_FIRES_AW, exit counted, roll days out; pooled / last six months)
| dial | rung, line | mine: fires, right pooled (last six months), per 100 trades | EX-LON |
|---|---|---|---|
| LOW | PAY 0.65 | 1,353, 0.706 (0.701 on 251), 19.1 | 70.6% |
| MEDIUM | PAY 0.80 | 261, 0.831 (0.781 on 64), 3.7 | 82.6% (264 fires; the 3 extra are roll-day fires) |
| HIGH | PAY | silent | silent |
| LOW | PROTECT_ALT 0.70 | 3,477, 0.706 (0.660 on 726), 49.0 | 70.4% |
| MEDIUM | PROTECT_ALT 0.85 | 863, 0.812 (0.799 on 174), 12.2 | 80.8% |
| HIGH | PROTECT_ALT | silent | silent |
All cells reproduce (differences up to 0.005 pooled, from roll-day fires). NOTE for the manifest: the Asia MEDIUM PAY 0.80 cell is 0.831 pooled but 0.781 in the last six months (64 fires); PROTECT_ALT LOW at 0.70 acts on 49 of 100 trades and is 0.660 right in the last six months.
## (2) TAKE (the AND of the two tests for 60 s, green, no veto), from OOF_CALIBRATED_ODDS_AW_r6 by my plain loops
| dial pair | my count | EX-LON's | on trades that later reached the Target |
|---|---|---|---|
| LOW (0.65, 0.70) | 1,258 = 17.7 per 100 trades (last six months 241) | 1,249 = 17.6 | 97 of 1,258 (7.7%) |
| MEDIUM (0.80, 0.85) | 239 = 3.4 per 100 (last six months 57) | 238 = 3.3 | 5 of 239 (2.1%) |
Counts reproduce within 1%. The cost as a number: the LOW pair closes 97 trades that later reach the Target (1.4 per 100 trades), the MEDIUM pair 5 (0.07 per 100). TAKE has no right-share measurement of its own.
## (3) JSON-only scorer on the pack's test vectors
Pending the r6 folder.
