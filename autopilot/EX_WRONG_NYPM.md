# EX_WRONG_NYPM (EX-NYPM, 9 Dec 2026, orders 18:45Z / 18:55Z / 19:05Z / 19:25Z): the NY PM books against the live trades of 1-9 Dec (research only; live csv = /mnt/l2/l2vast/_wrong/trades_NQ_20261209_1847Z.csv)

STATUS at 18:50Z box clock: partial; exact rows for the NPA02 bracket variants (TL3_EXN_NPA02B_PACK_TG, TL3_EXN_NPA02B_PLAIN15_TG) are running at the queue head and will be added.

## 1. KO_NPA02 (item C): engine vs live, trade by trade (exact engine = EX-GATE's FW3 NPx4_P forward run of the stored NPA02 events, 8 lots = x4; live csv)
| date / time ET | live fill -> exit (result $) | engine fill -> exit (result $) | gap |
|---|---|---|---|
| 12-04 12:10:01 short | 27073.25 -> 27098.50 stop (live 2 lots, build v106) | 27072.25 -> 27094.50 stop (-3,560 at 8 lots) | entry 1.0 better in the engine; both stop |
| 12-04 12:50:01 long | 26982.50 -> 26979.75 (stop, 2 lots) | 26982.25 -> 26984.00 stop (+280) | same fate (small stop) |
| 12-04 13:30:01 long | 26970.00 -> 27007.50 target 37.5 (7 s) | 26968.50 -> 27006.00 target (+6,000) | MATCH (live 27007.50 vs 27006.00) |
| 12-04 15:45 / 15:50 | live NPA02 none (live shows NPA04 at 15:45:01) | engine 15:50:02 long 26954.25 -> 26949.75 stop (-720) | engine trade the live book did not take |
| 12-07 13:20:01 long | 26468.81 -> 26470.50 stop after best +27.4 (+305) | 26469.00 -> 26471.50 stop (+400) | MATCH (entry 0.2, exit 1.0) |
| 12-07 13:40:01 long | 26506.06 -> 26480.00 stop (-4,115) | 26505.00 -> 26482.00 stop (-3,680) | MATCH (entry 1.1, exit 2.0) |
| 12-07 14:10:01 long | 26478.63 -> 26453.00 stop (-4,075) | 26478.75 -> 26453.50 stop (-4,040) | MATCH (entry 0.1, exit 0.5) |
| 12-07 15:20:01 long | 26451.00 -> 26425.50 stop (-25.5 pts, 8 lots) | NO TRADE: the event exists, the engine took none | LAYER difference: the NY PM set halts a book after 3 consecutive full stops (dl_hooks book X = 3, close, rest of session): the 13:20 / 13:40 / 14:10 exits were all Stop; the live KO_NPA02 took the 4th entry (EX-GATE: not verified from a log). The halt SAVED -4.1k in the engine |
| 12-02 13:40 short, 14:00 short, 12-03 13:20 short, 12-01 12:10 short | live NPA02 not traded before 12-04 (build v106 first NPA02 trade on 12-04) | engine took -3,800 / -3,840 / -40 / +120 | not comparable (live book not yet in the build) |
Result: on 7 Dec the engine reproduces the live NPA02 to within about 1 point of entry and 2 points of exit on every trade the engine took (3 of 4); the loss of KO_NPA02 is NOT a fidelity gap: the exact engine loses the same days (12-07 engine +400 / -3,680 / -4,040 vs live +305 / -4,115 / -4,075; since 1 Dec the engine's 12 NPA02 trades net about -12.9k, the 9 live ones -16.2k; the difference is the 4th 7 Dec long). The three trades "up 23-27 points and closed near zero": live 7 Dec 13:20 best +27.4 -> exit +1.7; 12-04 12:50 best +23.75 -> exit -2.75 (a 2-lot stop at +/- small); live 12-07 14:10 best +9.4 -> -25.6; the engine has the same path (13:20 stop +2.5 points after the same excursion) because the trail rule (arm after +18.75 points, then 25 points behind the best) is in the engine key: tr [0.5, 1.0] with rr 1.5 (target 37.5, stop 25, cut at 15 min if open R <= -0.75).

## 2. Bracket: pack 25 / 25 vs the live 37.5 + trail key (last 6 months, June to 8 Dec)
(tape simulation from the engine's NPA02 signals, 173 trades, no slippage, per lot and x8 = the live 8 lots; the exact-engine rows follow.)
| bracket | trades | win | net per lot | x8 | DD per lot | worst week per lot |
|---|---|---|---|---|---|---|
| PACK 25 / 25 + 35 min exit | 173 | 52% | +3,493 | +27,941 | 4,116 | -2,048 |
| LIVE KEY: 37.5 target, trail 25 behind after +18.75, cut at 15 min -0.75R, 35 min exit | 173 | 46% | -4,367 | -34,939 | 6,070 | -2,194 |
| same without the cut | 173 | 46% | -3,857 | -30,859 | 5,560 | -2,284 |
| same to 16:00 (no time exit) | 173 | 45% | -4,672 | -37,379 | 6,375 | -2,194 |
By month (per lot, pack vs key): Jun -2,176 / -1,521; Jul +325 / -1,810; Aug +555 / -730; Sep +5,074 / +1,199; Oct +1,869 / +749; Nov -97 / +158; Dec -2,058 / -2,413. CAUTION: the simulation updates the trail on every print; the engine / live manager decides every 15 s and exits at market after the decision: the simulated key is harsher than the engine's real key (the exact engine's own series for the key is positive in the history: own H0 +7.4k at 4 lots). The exact-engine rows PACK / PLAIN15 / as built decide: see section 6.

## 3. KO_NPA10 'close' (item D)
NPA10's bars are price-action swing-leg bars (row pasl_56): a bar is one completed swing leg, its OPEN is the leg start and its CLOSE is the leg EXTREME (the pivot level), and the bar is only KNOWN at the print that confirms the pivot: price has moved th ticks beyond the extreme, th = max(thmin, 0.5 x the previous leg), thmin = max(2, round(56 x s_rng)) ticks. So the signal-line 'close' is a LEVEL (the pivot extreme), not the last price; the fill is the confirming print about th away. The 57.75-point gap on 8 Dec (signal 17:33:43.545Z short, close 26,575.25, fill 26,633.00) is 231 ticks = round(56 x 4.125): exactly thmin for s_rng 4.125 (the 8 Dec value): the gap is the reversal threshold by construction, it is not a fill slippage. Read the NPA10 'close' as 'pivot extreme' and the gap as th: nothing is wrong. (Its short won 0 of 1: live 8 Dec 12:33:44 short 4 lots 26,633.00, time exit after 60 minutes at 26,654.25, -21.25 points, best +9.75, worst -97.25.)

## 4. The NY PM books since 1 Dec: live vs engine, clock vs event (addendum 19:25Z)
| book | entry tag | live trades since 1 Dec | live result | engine match |
|---|---|---|---|---|
| KO_NPA02 | CLOCK (10-minute time bar close, anchored VWAP fade) | 9 (2 wins) | -16.2k | matched on 7 Dec (3 of 4, section 1); the 4th: halted in the engine |
| KO_NPA04 | CLOCK (180-second epoch bar close) | 2 (12-04 15:45:01 long 1 lot +25.0, 12-07 13:09:01 long 4 lots +25.4) | +2.5k | MATCHED both (chain: 12-04 15:45 long target +25; 12-07 13:09 long target +25 at 13:13:30) |
| NP-DOW | CLOCK (30-minute time bar close + YM 1-minute z) | 8 (7 wins; all LONG; 12-01, 12-02 x2, 12-03, 12-08 x2, 12-09 are 12:00 / 13:00 / 14:00 / 15:00 bar closes) | +9.1k | no engine events after 11-11 (stored stream ends): the signal rebuilt from the 1-minute bars reproduces 12-03 13:00 LONG at lag 0 and lag 1 and shows NO signal on 12-04, 12-07 (live: none); lag 1 adds a SHORT on 12-04 12:00 that live did not take: lag 0 (bar known at the minute end) is the live convention |
| KO_NPA10 | EVENT (swing-leg confirm) | 1 (12-08 12:33:44 short, -1.7k) | -1.7k | engine took NPA10 on 12-02 (long +4,800 target, long -5,700 UWTime), 12-03 (+1,060), 12-07 14:09 short (+4,800): live had NO NPA10 trade before 12-08 (first live NPA10 trade in the csv is v114): not comparable |
| NP-BOND | EVENT (anchored volume bar + ZN 1-minute edge) | 2 (12-03 15:02:17 long, 15:33:50 short; build v92: before the 15:00-18:00 window rule) | +2.5k | no engine events after 11-03 (stored stream ends); live skips entries 15:00-18:00 since v97 |
| NY-FIB (L43f0cbfb) | EVENT (P&F column) | NY AM book (not NY PM) | | reproduced to the second on 7 Dec (section: EX_NYPM_FIDELITY 12-14) |
NP-DOW exception: +9.1k at a time-bar close: it trades the bar close, but the entry is not a market order into a fast bar: the book enters on a 30-minute time-bar close (12:00:02 etc.) with a stop 80 / target 40 bracket after a SLOW cross-market confirmation (the YM-relative-strength edge builds over 5 one-minute bars): the NP-DOW signal moments are not the moments of volatility expansion at the boundary (the close of a 30-minute bar at 12:00 / 13:00 / 14:00 / 15:00 on a rates-style cross-market trigger). 7 of 8 wins with 3 / 6 lots and F80_40 (stop 80, target 40) bracket: a high-win-rate shape (8 trades is a small sample: P(7+ wins of 8 at the book's engine win rate 70-75%) is about 25-35%: it does not need luck, but it does not prove structure either). The engine's own NP-DOW record has the same win rate (70-75%): consistent with structure, not luck.
