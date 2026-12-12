# RUNNER BASELINES PER BOOK: what 'stop to entry right after the half' (BE0) does, by book (W-OPS ~16:30Z 12 Dec; code code/wops_runner_sim.py; labels EXGATE_WEEKS_*_RUNNER_LABELS_v2; 32 weeks, 3,108 runner legs; MECHANICAL, CHAIN LEVEL, runner legs priced with the ns-exact first-return flag, stop fills at entry less a tick, fee 4.84 a lot; EXACT PENDING: TL3_V157BE_<session>_{BE0,BE10,BE25}). Engine stop after the half from EXGATE_ENGINE_LOCK_AFTER_HALF_v2.csv. d = policy minus live runner result, dollars over 32 weeks (live-uncapped lots in the label files: signs and ranks only).

| book | session | engine stop after half (pts vs entry) | runner legs | BE0 income change | BE0 on legs that lost | BE0 on legs that won (given back) | take-now change |
|---|---|---|---|---|---|---|---|
| AS-PNF | Asia | -22.0 | 171 | -29440 | +29591 | -59031 | +17877 |
| NP-DELTA | NY PM | -30.0 | 192 | -24654 | +39073 | -63728 | -72272 |
| LO-BOND | London | -30.0 | 220 | -20622 | +9239 | -29860 | -31387 |
| KO-NK2 | NY AM | -40.0 | 91 | -12446 | +2736 | -15181 | -8421 |
| KO-RVWB | Asia | -30.0 | 238 | -10288 | +55231 | -65519 | +70051 |
| konmc01 | NY AM | -60.0 | 71 | -9619 | +23179 | -32798 | -19209 |
| NY-EMA | NY AM | -40.0 | 87 | -7911 | +4531 | -12442 | -11968 |
| AS-FADE | Asia | -22.0 | 341 | -4678 | +10139 | -14817 | +1578 |
| konma04 | NY AM | -30.0 | 145 | -920 | +7282 | -8202 | -11180 |
| NY-OFI | NY AM | -30.0 | 172 | -310 | +19361 | -19671 | +25226 |
| KO-NPA04 | NY PM | 0.0 | 91 | +0 | +0 | +0 | -7394 |
| KO-V3B16 | Asia | 22.0 | 52 | +0 | +0 | +0 | -7360 |
| NP-BOND | NY PM | 20.0 | 65 | +0 | +0 | +0 | -37117 |
| KO-FIB | Asia | 51.0 | 82 | +0 | +0 | +0 | +1837 |
| AS-RSI | Asia | 20.0 | 89 | +0 | +0 | +0 | +1738 |
| KO-FADE | Asia | 0.0 | 41 | +0 | +0 | +0 | -12121 |
| NY-FIB | NY AM | 45.0 | 43 | +0 | +0 | +0 | -4529 |
| LO-CRUDE | London | 20.0 | 166 | +14331 | +83811 | -69480 | +39588 |
| NY-BOLL | NY AM | -60.0 | 56 | +15184 | +15573 | -389 | +16056 |
| kolnb09 | London | -30.0 | 114 | +15754 | +20301 | -4548 | +11011 |
| NP-DOW | NY PM | -40.0 | 119 | +25694 | +62404 | -36711 | -2749 |
| NY-NODE | NY AM | -45.0 | 462 | +59265 | +195979 | -136714 | +26712 |

TOTALS: the 14 books whose engine stop is BELOW entry after the half (13 named by EX-GATE plus kolnb09 in his list): BE0 -5.0k net = +494.6k on legs that would have lost, -499.6k given back on legs that won (2,479 legs); nothing on the 8 books at/above entry EXCEPT LO-CRUDE (+14.3k = +83.8k / -69.5k): for LO-CRUDE the engine stop (+20 pts) is ABOVE entry, so 'stop to entry' would LOOSEN it: the +14.3k is an artefact of pricing entry as the stop where the live trades' stop differs (arm levels per trade): ignore LO-CRUDE; BE0 changes nothing where the engine stop is at/above entry (KO-FIB, KO-V3B16, AS-RSI, NY-FIB, NP-BOND, KO-FADE, KO-NPA04 show 0).

READING (BE0, per book): the Asia -44.4k comes from AS-PNF (-29.4k) and KO-RVWB (-10.3k) and AS-FADE (-4.7k); London's worst-day gain is LO-BOND / kolnb09 mix (LO-BOND -20.6k income, kolnb09 +15.8k); NY AM's +43k comes from NY-NODE (+59.3k) with NY-BOLL +15.2k; NP-DOW +25.7k (NY PM); BE0 HURTS NP-DELTA -24.7k, KO-NK2 -12.4k, konmc01 -9.6k, NY-EMA -7.9k. On EVERY book it trades the same two things: it removes the loss on the legs that come back to entry and gives away the legs that touch entry and then run. Per-book sign = SPEC TAG: BE0 CHAIN-LEAD on NY-NODE, NP-DOW, NY-BOLL, kolnb09 (positive); AGAINST on AS-PNF, NP-DELTA, LO-BOND, KO-NK2, KO-RVWB, konmc01, NY-EMA, AS-FADE; ~0 on konma04, NY-OFI. EXACT PENDING for all.
