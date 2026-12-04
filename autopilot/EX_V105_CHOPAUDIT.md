# EX_V105_CHOPAUDIT - chop (a) list audit on v105: who is counted, who is halved (EX-FIT, 2026-12-04 18:54Z; research only)

**FIRST LINE: no list change is a validated DD move. The best DD gain is 0.8k (NMA06 counted-but-not-halved, or exempt from both: DD 26.03k -> 25.23k at income 99.8%) and it fails the walk-forward (43 / 62 / 54%, 36 / 62 / 54%) and the knock-out; the biggest income gain is NY-FIB NOT counted but still halved (+57k, +1.3%, DD unchanged, held-out 10 / 8) and it fails luck (23) and the walk-forward (42 / 35 / 38%). On v105 chop (a) itself is worth almost nothing in drawdown: switching it off changes DD by +0.4k (26.43k) and ww by -0.6k at +53k income.**
Rows exact, NY AM session replaced on v105 (+4,296k / DD 26.03k / ww -18.03k / wd -23.64k; sizer 0.30, governor skip 2, chop (a) cap 3, threshold 1; NFA not in the set); sets TL3_EXF_R440_chop_<book>_<form>_TG (16 sets), cap 2 / 4, chop OFF; code r550_chop.py, r551_chopaudit.py. Forms: counted = the book's full stops feed the chop counter (count list); halved = its opposite-side entries are halved (lots list). Default = both. "c0l1" = not counted but halved; "c1l0" = counted but not halved; "c0l0" = exempt from both.
| NY AM chop (a) variant | income vs v105 | DD | ww | wd | held-out | luck | WF | knock-out of the delta (05-01 / 04-30) |
|---|---|---|---|---|---|---|---|---|
| v105: all five counted and halved, cap 3, threshold 1 | = | 26.03k | -18.03k | -23.64k | | | | |
| NY-FIB not counted, halved | +57k (+1.3%) | 26.03k | -18.03k | -23.64k | 10 / 8 | 23 | 42 / 35 / 38 | FAIL / FAIL |
| NY-FIB counted, not halved | -6k | 26.03k | -17.13k | -23.64k | 3 / 7 | 9 | 45 / 46 / 46 | FAIL / FAIL |
| NY-FIB exempt from both | +41k | 26.03k | -18.03k | -23.64k | 6 / 5 | 14 | 48 / 46 / 54 | FAIL / FAIL |
| NMC01 not counted, halved | -8k | 26.03k | -18.03k | -23.64k | 0 / 6 | 5 | 12 / 19 / 15 | FAIL / FAIL |
| NMC01 counted, not halved | +10k | 26.03k | -18.03k | -23.81k | 6 / 7 | 16 | 43 / 50 / 54 | FAIL / FAIL |
| NMC01 exempt from both | +2k | 26.03k | -18.03k | -23.81k | 4 / 4 | 18 | 30 / 38 / 46 | FAIL / FAIL |
| NMA04 not counted, halved | -10k | 26.03k | -18.65k | -23.64k | 3 / 9 | 9 | 27 / 27 / 23 | FAIL / FAIL |
| NMA04 counted, not halved | +0k | 26.03k | -18.03k | -23.64k | 0 / 10 | 0 | 1 / 4 / 0 | FAIL / FAIL |
| NMA04 exempt from both | -10k | 26.03k | -18.65k | -23.64k | 3 / 9 | 9 | 27 / 27 / 23 | FAIL / FAIL |
| NMA06 not counted, halved | -2k | 26.03k | -15.91k | -23.64k | 6 / 9 | 1 | 13 / 15 / 8 | FAIL / FAIL |
| NMA06 counted, not halved | -11k (99.8%) | 25.23k | -18.03k | -24.83k | 5 / 7 | 29 | 43 / 62 / 54 | FAIL / FAIL |
| NMA06 exempt from both | -9k (99.8%) | 25.23k | -17.49k | -24.83k | 4 / 6 | 28 | 36 / 62 / 54 | FAIL / FAIL |
| NMD03 not counted, halved | +7k | 26.43k | -18.03k | -23.64k | 5 / 4 | 5 | 22 / 27 / 38 | FAIL / FAIL |
| NMD03 counted, not halved | +39k | 27.22k | -18.03k | -23.64k | 5 / 4 | 3 | 28 / 19 / 23 | PASS / PASS |
| NMD03 exempt from both | +48k (+1.1%) | 26.43k | -18.03k | -23.64k | 5 / 2 | 12 | 31 / 35 / 31 | PASS / PASS |
| cap 2 | +19k | 26.03k | -18.03k | -23.64k | 9 / 8 | 12 | 27 / 31 / 15 | FAIL / FAIL |
| cap 4 | -21k | 26.03k | -15.91k | -23.64k | 2 / 10 | 19 | 34 / 19 / 23 | FAIL / FAIL |
| threshold 2 stops (cap 3) | +50k (+1.2%) | 26.43k | -18.65k | -23.64k | 3 / 0 | 12 | 31 / 42 / 54 | FAIL / FAIL |
| chop (a) OFF | +53k (+1.2%) | 26.43k | -18.65k | -24.83k | 4 / 0 | 13 | 33 / 46 / 46 | FAIL / FAIL |
Reading. (1) On the v105 composition the chop rule is worth very little DD: every list change leaves the DD at 26.03k except NMA06 out of the halved list (25.23k, -0.8k; the NMA06 stops are the days that trigger the worst weeks) and NMD03 (+0.4k to +1.2k worse); it is an income rule: chop OFF is +53k and threshold 2 is +50k at +0.4k DD and ww -0.6k. (2) The NFA lesson does not repeat: no existing book carries an 80k list effect. NY-FIB counted-but-not-halved is the most informative row: not counting NY-FIB's stops gives +57k (more NY AM entries are kept at full size on the 2,455 NY-FIB-triggered days) with no DD cost, so NY-FIB's own stops over-halve the other books by about 57k (1.3% of the book); held-out 10 / 8 is the best of the table but luck 23 and WF 42 / 35 / 38 fail. (3) The DD move at income >= 97%: NMA06 counted-not-halved or exempt: DD -0.8k (25.23k), wd 1.2k worse (-24.83k), held-out 5 / 7 and 4 / 6, luck 29 / 28, WF 43 / 62 / 54 and 36 / 62 / 54: FAILS held-out and WF. No relay one-line change qualifies on the gates; if one is wanted for income, NY-FIB out of the count list (+57k) is the largest and has no DD cost, with the caveats above. Forward rows (EX-GATE, 17 sets TL3_FW2_R550_*) are running; the forward column is appended when they land. Combination of the best single changes not queued: the single changes do not clear the gates, so a combination would be a fit on the same 38 months.

## 19:11Z: forward column (EX-GATE, 11-16..12-02, R450 NY forward base 88 trades, net -12,863, DD 24.9k, worst day -8.2k; sets TL3_FW2_R550_<book>_<form>_TG; one regime, 13 days)
| book / form | forward net | DD | worst day | delta vs base |
|---|---|---|---|---|
| NY-FIB exempt from both (c0l0) | -8,443 | 21.3k | -6.2k | +4.4k |
| NY-FIB counted, not halved (c1l0) | -9,238 | 21.3k | -6.2k | +3.6k |
| NY-FIB not counted, halved (c0l1) | -12,068 | 24.9k | -8.2k | +0.8k |
| NMD03 c0l0 / c0l1 | -11,548 | 23.6k | -6.9k | +1.3k |
| NMD03 c1l0 | -12,863 | 24.9k | -8.2k | 0 |
| NMA06 c0l0 / c1l0 | -11,273 | 24.1k | -8.2k | +1.6k |
| NMA06 c0l1 | -12,863 | 24.9k | -8.2k | 0 |
| threshold 2 stops | -10,752 | 23.6k | -6.9k | +2.1k |
NMA04 and NMC01 are unchanged for every form. Reading: forward, the gain comes from NY-FIB not being halved (c0l0 / c1l0: +4.4k / +3.6k, DD -3.6k) and from the 2-stop threshold (+2.1k), the opposite of the in-sample NY-FIB result (not counted, halved: +57k, no DD change) and of the threshold-2 row (+50k income, DD +0.4k): in-sample none of these passes the gates and forward they help by a few thousand over 13 days: not enough to change the verdict that chop (a) lists stay as built.

Correction of the reading by form (19:11Z): NY-FIB and NMA06 gain from NOT HALVING their own lots (c0l0 / c1l0), NMD03 from NOT COUNTING it (c0l0 / c0l1); NMA04 and NMC01 unchanged.
