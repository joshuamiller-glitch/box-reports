# EX-LON layer-membership audit, Asia / London / NY PM, base v111 (= v110 + NFA out of chop (a) lots list)

Exact rows (R900 sets, one session set replaced inside the whole-book sum Asia + London + NY AM (R830 A) + NY PM; 37 months each; x1 / x2 / x3 / x5 session ladder sets; in-sample; layers not re-run). Base DD / worst day / worst week at x1 / x2 / x3 / x5: 23.25 / -22.24 / -16.21k; 46.50 / -43.78 / -31.88k; 69.03 / -66.57 / -48.34k; 114.76 / -110.36 / -80.23k. Code: code/ex_fit/r900_build.py, r902_build.py, r901_read.py; table r901_*.csv.

| rule (session) | membership tested | rows | DD / worst day / worst week change |
|---|---|---|---|
| stack cap loss (Asia, London), stack profit cap (NY PM) | each book out of the list | 19 x 4 | 0.000 / 0.000 / 0.000 |
| 3 consecutive full stops halt (Asia, London) | each book out | 14 x 4 | 0.000 / 0.000 / 0.000 |
| per-book loss halt X 3R (NY PM) | each book out | 5 x 4 | 0.000 / 0.000 / 0.000 |
| stack loss halt Y 6,000 x base_qty (NY PM) | each book out | 5 x 4 | DD 0.000; worst day -0.25k (worse) at x1 for MF3 / MF30 only |
| each book out of ALL of the above | 19 books | 19 x 4 | same: 0.000, worst day -0.25k at x1 for NY PM MF3 / MF30 |
| zone Half (NY PM MF2 / MF3), shave MF2 | each out | 4 x 4 | MF2, shave: 0.000; MF3 out: DD +4.3 / +6.3 / +11.4k worse at x2 / x3 / x5 |
| ER sizer thr 0.4 lo 0.5 (all three) | each book out of the sizer | 19 x 4 | mostly DD WORSE (up to +50k at x5), see below |
| ER sizer OFF for the whole session | session | 3 x 4 | DD +5.8..+70.6k worse, worst day worse, income up (+0.4M..+3.6M, more lots on low-ER days) |

Reading. The shared budgets that bit NFA (chop halving budget, governor, session stop) do not exist in Asia, London or NY PM. The stack caps, the 3-stop halt and the NY PM halts have no effect on DD or worst day at any scale for any membership. The ER sizer (halves lots at ER < 0.4, floor(0.5 x lots + 0.5), inert at 1 lot) is the one lots-dependent rule that matters, and it HELPS the DD: taking a whole session out of it raises DD by 5.8..70.6k.
One-book-out sizer cases with lower DD and better worst day: NY PM MF31 (MF31 out of the sizer): DD -0.52 / +0.63 / -0.50 / -0.70k, worst day +0.54 / +1.01 / +2.45 / +3.46k, worst week +0.05 / -1.15 / -0.46 / -1.61k, income +58 / +130 / +182 / +272k at x1 / x2 / x3 / x5. Not consistent across sizes (x2 DD worse, ww worse at x2 / x3 / x5), best of 19 books x 4 sizes, no gates run: NOT a validated fix, listed for the relay.
