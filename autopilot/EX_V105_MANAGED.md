# EX_V105_MANAGED - managed exits on the seven recurring books: descriptive table first, then a replay screen (EX-FIT, 2026-12-04; research only)

**FIRST LINE: nothing passes. The entry-time landscape carries no stable signal about which entries become the deepest losses (AUC 0.40-0.60, never above 0.65 in both halves); the in-trade state at +5 minutes does separate them, but mostly because the trade is already under water (open R, AUC 0.25-0.31) and the replay of a rule that exits at +5 minutes when the trade is under water costs 2-19% of a half-year's income without lowering the drawdown (best cell: k = 30 points, 75th-percentile tape speed: -51k / -37k per half, DD change 0.0 / -2.4k). No exact manager was built; no live spec.**
Data: the 7 books' in-sample trades from the exact v105 sets (MX16 in R182 Asia, NMC01 / NMA06 / NMD03 / NY-FIB in R437, NP-DOW / NP-BOND in R263; 6,908 trades 2023-09..2026-10), the box's 1-second feed /mnt/l2/l2vast/_dynexit/feeds/age_YYYY-MM.parquet (NQ mid, ES mid, ZN last, 6J, YM at 1 s; the 11-2026 file is incomplete so November is out). Code code/ex_fit/r492_landscape.py, r493_auc.py, r494_intrade.py, r495_replay.py.

## 1. Descriptive table: entry-time landscape of the deepest-loss entries (worst 10% by net per book vs all other entries)
AUC of each feature for separating the worst 10% (0.50 = no signal; first half 2023-09..2025-04-29 / second half / all); features signed so + = in the trade direction. nq_ret60 / nq_ret300 = NQ move in the last 60 / 300 s; es_div300, ym_div300 = (ES or YM % move minus NQ % move) in basis points over 300 s; zn_ret300, j6_ret300 = ZN and 6J % move in bp; range_so_far = NQ range since the session start (points); elapsed_min = minutes since the session start.
| book | trades | worst-10% cutoff | nq_ret60 | nq_ret300 | es_div300 | zn_ret300 | j6_ret300 | ym_div300 | range_so_far | elapsed |
|---|---|---|---|---|---|---|---|---|---|---|
| MX16 | 1151 | -1,819 | .65/.51/.57 | .65/.54/.59 | .38/.44/.41 | .44/.45/.45 | .43/.47/.45 | .38/.45/.42 | .71/.57/.63 | .51/.51/.51 |
| NMA06 | 572 | -3,589 | .50/.53/.51 | .67/.47/.57 | .34/.54/.44 | .39/.54/.46 | .51/.55/.53 | .38/.51/.44 | .55/.46/.49 | .32/.36/.34 |
| NMC01 | 564 | -4,692 | .58/.56/.57 | .51/.53/.52 | .48/.38/.43 | .48/.55/.51 | .57/.42/.50 | .50/.42/.46 | .48/.38/.44 | .45/.39/.42 |
| NMD03 | 454 | -4,419 | .36/.42/.39 | .46/.42/.44 | .53/.54/.54 | .57/.34/.48 | .57/.39/.49 | .51/.57/.54 | .49/.47/.48 | .50/.49/.49 |
| NP-BOND | 597 | -3,894 | .35/.47/.43 | .37/.49/.45 | .49/.53/.51 | .54/.52/.52 | .54/.53/.53 | .53/.53/.53 | .56/.56/.57 | .45/.44/.44 |
| NP-DOW | 1115 | -4,138 | .53/.37/.45 | .47/.38/.43 | .55/.55/.55 | .53/.57/.55 | .49/.58/.53 | .58/.56/.57 | .58/.59/.59 | .39/.43/.41 |
| NY-FIB | 2455 | -2,379 | .52/.55/.54 | .51/.57/.55 | .48/.42/.44 | .47/.51/.49 | .49/.50/.50 | .47/.43/.45 | .51/.53/.53 | .42/.46/.44 |
Reading: no feature is above 0.65 in BOTH halves; the nearest are MX16 nq_ret60 / nq_ret300 and range_so_far (0.65 / 0.65 / 0.71 first half, 0.51 / 0.54 / 0.57 second): a first-half pattern that disappears. The deepest-loss entries of the recurring books are not different from the others at entry: there is no entry signal at all (the book entries are already filtered by their own triggers). For the deepest-loss decile the NY-FIB / NMC01 / NMA06 entries came earlier in the session (mean elapsed 17-34 min against 31-56 for the rest, AUC 0.34-0.44) and MX16 / NP-BOND entries came with a bigger range so far (170 / 188 against 120 / 133 points).
Hold times (how long the deep losers last, so how much time a manager has): median hold of the worst 10% = MX16 20 min, NMA06 15, NMC01 31, NP-BOND 41, NP-DOW 43, NY-FIB 30, NMD03 1.7: share of the worst-10% net in trades that last > 5 minutes: 83 / 90 / 91 / 84 / 95 / 93 / 14%. Six of the seven books have a 15-40 minute window to act in; NMD03 has none (its stop is hit in under 2 minutes).

## 2. In-trade state at +5 minutes (trades still open at +5.5 min; AUC first / second / all)
| book | open at +5 | deep losers | open R after 5 min | ES-NQ divergence since entry | ZN | 6J | YM-NQ divergence | tape speed (std of 1-s NQ changes) |
|---|---|---|---|---|---|---|---|---|
| MX16 | 1037 | 114 | .49/.39/.42 | .51/.59/.56 | .49/.50/.50 | .49/.43/.45 | .54/.56/.55 | .67/.53/.60 |
| NMA06 | 447 | 53 | .33/.25/.29 | .64/.62/.63 | .41/.47/.43 | .30/.45/.36 | .63/.58/.61 | .72/.60/.65 |
| NMC01 | 478 | 55 | .33/.17/.25 | .68/.83/.75 | .49/.59/.53 | .50/.48/.49 | .68/.71/.69 | .60/.70/.63 |
| NP-BOND | 560 | 55 | .43/.41/.42 | .56/.58/.58 | .38/.46/.43 | .44/.43/.43 | .51/.55/.54 | .59/.63/.64 |
| NP-DOW | 930 | 103 | .30/.32/.31 | .65/.72/.68 | .35/.49/.41 | .46/.51/.49 | .61/.68/.64 | .67/.66/.66 |
| NY-FIB | 1730 | 229 | .29/.24/.26 | .65/.69/.67 | .53/.48/.51 | .53/.46/.49 | .66/.67/.67 | .66/.66/.68 |
Reading: after 5 minutes the state does separate the deep losers, in both halves, for NMC01 / NP-DOW / NY-FIB / NMA06: (a) open R (AUC 0.25-0.31: the trade is already against), (b) ES (and YM) moving more with the trade than NQ (AUC 0.63-0.75: NQ lags the other index while the trade is open), (c) faster tape (0.60-0.68). ZN and 6J carry nothing (0.35-0.55). Features (a) and (b) are largely the same information (NQ going the wrong way), so the real incremental signal is the tape speed and the ES / YM divergence.

## 3. Replay screen of a rule-based manager (not an exact engine row)
Rule: for every trade of the six books (NMD03 excluded) still open at +5 minutes, exit at the NQ 1-second mid at +5 minutes (0.5 point slippage, $4.84 fee) if open R <= -k points and the 5-minute tape speed is above its q-th percentile; replace the trade's P&L; the whole-book series is the v102c series plus the difference (day = exit date; stack caps, chop and halts are not re-simulated).
| k points | speed percentile | trades hit first / second half | delta income first / second half (k) | delta DD first / second (k) |
|---|---|---|---|---|
| 5 | none | 985 / 1,020 | -372 / -365 | +7.3 / +6.0 |
| 10 | none | 688 / 782 | -332 / -302 | +15.1 / +0.5 |
| 15 | 50 | 390 / 512 | -177 / -175 | +3.4 / -0.3 |
| 20 | 75 | 171 / 326 | -96 / -99 | 0.0 / -0.3 |
| 30 | none | 187 / 282 | -63 / -79 | 0.0 / -2.4 |
| 30 | 75 | 110 / 229 | -51 / -37 | 0.0 / -2.4 |
Every cell loses income (-37k to -372k per half-year; the books earn about 2.1M per half) and none lowers the DD in both halves: exiting a trade that is under water at +5 minutes gives up more in trades that recover than it saves in trades that run to the stop. First-half fit (k and q chosen on the first half by smallest income loss at no DD increase) = k 30, speed 75th percentile; judged on the second half: income -37k (-1.8%), DD -2.4k, no other gate passed (held-out / nested not run: the income cost of 1.8% for a DD of 2.4k in one half is the price tag).

## 4. What remains and a live spec
No exact manager copy (research class as ls_mgr_td) was built: the replay screen is negative in every cell on income and the best cell (k 30, speed above the 75th percentile) saves 2.4k of DD in one half for 1.8% of income, which is a candidate for an exact row only if Josh accepts a 2-point-of-income price; exact rows would need a per-second hook with the ES / YM / tape-speed feed (the box has the 1-second NQ / ES / YM feed to 2026-10-31, the November file is incomplete). If it is built, the relay would have to code, per print: open R since entry, the 5-minute standard deviation of 1-second NQ changes against a stored 75th-percentile per book, and a market exit at +5 minutes when open R <= -30 points and the speed is above the threshold (a rule that exists on no book today).
