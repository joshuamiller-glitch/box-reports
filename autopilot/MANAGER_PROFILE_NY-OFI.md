# MANAGER PROFILE: NY-OFI (NY AM; id Lf0346d55; stop 60 pts, target none (reference 60 pts = 1.00 R); plan lots / cap lots 8 at 10,000)
EX-NYPM, 12 Dec 2026, FIRST DRAFT (for autopilot/MANAGER_SPEC.md; W-OPS assembles). Research only. History DESCRIBES, it does not vote: nothing below was accepted or rejected by beating the bracket, random timing or income; the numbers sit where the PATHS SEPARATE and the path table is beside each. Path (tape) = per-second NQ paths of every entry of the book, 12 months (Dec 2025 - 9 Dec 2026), the raw price path run to the session bell with no manager; NOT exact; my dollars are about 2x the exact engine's lots (read ratios). R = the stop in points; T = the target (or the reference distance for no-target books). Open = the trade's profit at the decision second; best = its best open since the fill. Times in seconds after the fill; ET with Mountain (MST = ET - 2 h): 09:30 ET = 07:30 MST.

CLASSES used in the tables: STOP = the path touched -R before +T; WIN = touched +T first; BELL = neither before the bell. Trades: 982 (WIN 432, STOP 399, BELL 151).

## 1. PROOF OF LIFE
RULE (exact numbers): at second 60 after the fill, if the best open so far is below 0.1 R (6 pts) AND the open is at or below -0.3 R (18 pts), CLOSE ALL; at second 120, if best below 0.1 R (6 pts) AND open at or below -0.2 R (12 pts), CLOSE ALL. Otherwise nothing: the trade keeps its stop (60 pts). (One test per decision second; both tests read the last print at or before the second.) The 5-minute second test is not used: by 300 s the open and best of the stops are already below the winners (table) but the stops are at -0.5 R and the loss is not small.
PATH TABLE (open/R and best/R quartiles q25 / q50 / q75 by class at the decision second):
  t= 30 s WIN  n= 432 | open/R -0.08 +0.04 +0.18 | best/R 0.05 0.13 0.26
  t= 30 s STOP n= 399 | open/R -0.17 -0.06 +0.08 | best/R 0.03 0.09 0.20
  t= 30 s BELL n= 151 | open/R -0.07 -0.01 +0.08 | best/R 0.02 0.08 0.14
  t= 60 s WIN  n= 432 | open/R -0.11 +0.08 +0.28 | best/R 0.10 0.23 0.39
  t= 60 s STOP n= 399 | open/R -0.30 -0.09 +0.07 | best/R 0.05 0.12 0.25
  t= 60 s BELL n= 150 | open/R -0.10 +0.00 +0.09 | best/R 0.04 0.10 0.18
  t=120 s WIN  n= 432 | open/R -0.05 +0.17 +0.44 | best/R 0.18 0.36 0.63
  t=120 s STOP n= 398 | open/R -0.45 -0.13 +0.09 | best/R 0.07 0.18 0.34
  t=120 s BELL n= 143 | open/R -0.09 +0.03 +0.15 | best/R 0.08 0.15 0.26
  t=300 s WIN  n= 431 | open/R -0.03 +0.32 +0.73 | best/R 0.37 0.65 1.03
  t=300 s STOP n= 394 | open/R -0.76 -0.31 -0.00 | best/R 0.10 0.26 0.47
  t=300 s BELL n= 131 | open/R -0.14 +0.02 +0.25 | best/R 0.14 0.25 0.43
WHERE THE PATHS SEPARATE (close at the second if best < b R and open <= -x R): touched | share that were STOP | share that were WIN | share of all STOPs caught:
  t=60 s, b=0.1 R: x=0.2 R: 136 touched, 65% STOP, 26% WIN, 22% of STOPs caught | x=0.3 R: 95 touched, 71% STOP, 24% WIN, 17% of STOPs caught | x=0.4 R: 60 touched, 77% STOP, 22% WIN, 12% of STOPs caught
  t=120 s, b=0.1 R: x=0.2 R: 139 touched, 70% STOP, 19% WIN, 24% of STOPs caught | x=0.3 R: 107 touched, 74% STOP, 18% WIN, 20% of STOPs caught | x=0.4 R: 81 touched, 78% STOP, 16% WIN, 16% of STOPs caught
HONEST READING: the first two minutes separate the books' stops from their winners only partly: the rule touches 2 to 8 percent of trades; at best 6 to 7 of 10 of the trades it closes would have gone to the stop, 2 to 4 of 10 would have won. It is a CUT OF THE WORST OPENS, not a detector of the stops. WHAT IT DOES ON A TRADE THAT IS NEARLY FLAT AT 60 / 120 s: nothing (that is the NODE 8 / 9 Dec case: -0.8 and +3.5 pts at the clear second; they fell later).

## 2. FIRST PROFIT
RULE: first partial = 1/4 of the lots (round half up, minimum 1, only if the position has 2 or more lots) at +0.5 T = +30 pts (0.50 R); at the cap lots 8 that is 2 lot(s). Second partial = 1/4 of the lots (minimum 1, only if 3 or more lots) at +1.0 T = +60 pts: 2 lot(s). The remaining 4 lot(s) are the runner (decision 4). Both partials are market orders at the next print after the level is touched (the 0.25 point slip of the path numbers). Lots scale: at 18 lots the partials are 5 and 5 lots; at 1 lot there is no partial (decision 3 applies to the whole).
PATH TABLE: after the trade has reached +x T (raw path, no manager), share that later (a) came back to entry, (b) went on to -R (full stop), (c) reached +T; median further best in T:
  +0.25 T (15 pts): n 842 | back to entry 84% | to -R 47% | reach +T 66% | median best 1.40 T
  +0.50 T (30 pts): n 734 | back to entry 72% | to -R 40% | reach +T 76% | median best 1.60 T
  +0.67 T (40 pts): n 666 | back to entry 64% | to -R 35% | reach +T 84% | median best 1.78 T
  +1.00 T (60 pts): n 557 | back to entry 53% | to -R 30% | reach +T 100% | median best 2.07 T
  +1.50 T (90 pts): n 394 | back to entry 37% | to -R 20% | reach +T 100% | median best 2.52 T
  +2.00 T (120 pts): n 292 | back to entry 27% | to -R 15% | reach +T 100% | median best 3.01 T

## 3. STOP AFTER FIRST PROFIT
RULE: after the first partial the stop on the rest moves to -0.50 R (-30 pts) from entry (never to entry on the first partial: the winners pull back that far before going on, table below); after the second partial the stop moves to ENTRY (0). STRUCTURE (the variant for the next draft, not tested here): the stop is the lower of that level and the lowest print of the last 120 s minus 2 pts for a long (mirror for a short); NOT in the tested numbers.
PATH TABLE: WINNERS (reached +T): the largest pullback from the running best before reaching +T, in R: q50 0.67, q75 0.92, q90 1.21; of the 432 winners that were at +0.5 T before +T, 25% went back to ENTRY on the way and 8% went back through -0.50 R (so a stop at entry after the first partial cuts those winners; the stop at -0.50 R cuts the second share)

## 4. RUNNER
RULE: the runner (the lots left after the two partials) has NO target order: the target is removed once the second partial is taken (the target of none was the reference; the runner is where the trend pays). The stop trails at 1.0 R (60 pts) behind the best price after the second partial (never below entry). If the session bell is within the trade, the runner closes at the bell (NY AM 12:00 ET = 10:00 MST; NY PM 16:00 ET = 14:00 MST) at the market. TREND DAY LIFT: nothing extra: the runner already has no target.
PATH TABLE: winners' best reached (T units) q25 / q50 / q75 / q90: 1.4 / 2.1 / 3.0 / 4.5 ; time to reach +T (s) q10 / q50 / q90: [ 143.  574. 2240.]

## 5. TURN-AGAINST EXIT (order flow / internals / other instruments, IN COMBINATION WITH THE MODEL SCORES)
INPUT DEFINITIONS (computed at the decision second as the strategy would: last print at or before the second; 1-minute series: the last COMPLETED minute): NQ DELTA30 = signed volume (buyer-aggressor prints minus seller-aggressor prints, in the trade's direction) over the last 30 s divided by the volume over the last 30 s; ES / RTY / YM AGAINST = direction-signed sum of the 1-minute log returns from the entry minute to the last completed minute, divided by (mean absolute 1-minute return of the 60 minutes before the entry minute x sqrt(minutes)): "against by 0.5" = at or below -0.5; TICKQ CHG = direction-signed (last completed TICKQ close minus the TICKQ close of the minute before the entry); "against by 100" = at or below -100 (TICK, ADD, TRIN the same way: TRIN is read as -(TRIN-1)).
HISTORY OF EACH FEED ON THE BOX: NQ prints with aggressor side 2 Apr 2023 - 11 Dec 2026 (tick tape); ES, RTY, YM, ZN, ZB, CL, 6J, 6E, GC 1-minute 2013 - 10 Dec 2026 20:49Z; NYSE TICK, Nasdaq TICKQ, ADD, TRIN, TRINQ 1-minute, US cash hours, 3 Jan 2023 - 27 Nov 2026 (NO history after 27 Nov: the 30 Nov - 11 Dec trades are tested without internals; any internals reading on those days is PLAYBOOK-ONLY); the sidecar scores NY_a_rest_worse and NY_b_stop_before_target (bundle_v007_small, frozen): scored here on the hold-out entries 1 Jul - 9 Dec 2026 (training rows) with the 12 NQ-only inputs. NO purchase.
PATH TABLE (decision seconds 60 / 120 / 300; STOP vs WIN): AUC of each reading to tell the STOPs from the WINs (0.5 = nothing): 
  t= 60: open 0.69 | best 0.63 | NQ delta30 0.61 | ES 0.61 | RTY 0.58 | YM 0.55 | TICKQ chg 0.56 | TICK level 0.54 | ADD chg 0.54 | TRIN 0.50
  t=120: open 0.75 | best 0.69 | NQ delta30 0.59 | ES 0.66 | RTY 0.62 | YM 0.58 | TICKQ chg 0.60 | TICK level 0.57 | ADD chg 0.58 | TRIN 0.54
  t=300: open 0.82 | best 0.78 | NQ delta30 0.55 | ES 0.78 | RTY 0.72 | YM 0.65 | TICKQ chg 0.66 | TICK level 0.61 | ADD chg 0.65 | TRIN 0.56
STACKED (logistic, 4 time blocks, AUC for STOP): the other feeds add NOTHING to the trade's own open and best (e.g. NY-NODE t=120: 0.841 NQ own, 0.838 with everything; NY-OFI 0.742 / 0.728; NY-FIB 0.701 / 0.694): the cross-market and internals readings are almost entirely the same information as NQ's own move.
COMBINATIONS (decision second 120; path):
  A: open <= -0.2 R AND best < 0.1 R   touched  139 |  70% STOP  19% WIN | catches  24% of STOPs, cuts   6% of WINs
  A AND NQ delta30 < -0.05             touched   69 |  72% STOP  17% WIN | catches  13% of STOPs, cuts   3% of WINs
  A AND ES against <= -0.5             touched   82 |  71% STOP  21% WIN | catches  15% of STOPs, cuts   4% of WINs
  A AND ES AND RTY against <= -0.5     touched   50 |  76% STOP  14% WIN | catches  10% of STOPs, cuts   2% of WINs
  A AND TICKQ chg <= -100              touched   55 |  75% STOP  15% WIN | catches  10% of STOPs, cuts   2% of WINs
MODEL SCORES (hold-out entries 1 Jul - 9 Dec, decision second 120; label y_b = the trade ends at its stop before its target): NY_b_stop_before_target >= 0.5: 13 rows, 62% were stops (base 33%); >= 0.7: 5 rows, 80%; NY_a_rest_worse does NOT separate on this book (AUC about 0.50): NOT USED. The NY_b score is a function of the same NQ inputs as the open / best (its AUC equals the open's AUC): it adds a calibrated number, not new information.
RULE (decision seconds 60, 120, 180, 240, 300, any one of them): CLOSE ALL if the open is at or below -0.2 R AND the best is below 0.1 R AND ES AND RTY are BOTH against by 0.5 or more (the best tested combination above: precision and cost in the line "A AND ES AND RTY against"). TWO ALTERNATIVE LEGS, each tested alone (same A, replace the ES AND RTY leg): TICKQ change at or below -100 (when the TICKQ minute exists); NQ delta30 below -0.05. THE SCORE LEG (shadow-log first: too few rows to tune): CLOSE ALL if NY_b_stop_before_target >= 0.70 AND the open is at or below -0.2 R AND at least one of the three legs above holds. NO combination of two or more legs was tested beyond what is printed: do not read more into the numbers.

## 6. GIVEBACK FLOOR
RULE: once the trade has been up +0.5 T (30 pts) it can no longer end at the full stop: the stop on the rest is -0.50 R (-30 pts) (decision 3); once up +1.0 T (60 pts) it can no longer end below ENTRY; once up +2.0 T (120 pts) the trail (decision 4: 1.0 R behind the best) is the floor. FLOOR in dollars at the cap lots: the first floor limits the loss on the remaining lots to 3600 dollars (6 lots x 30 pts x 20), not the 9600 of the full stop.

## 7. NEVER
(a) NEVER ADD TO A LOSER: no order that increases the position while the open is below the entry. (b) NEVER A MOMENT WITHOUT A STOP ORDER: every partial and every stop move is sent as the new stop order BEFORE the old one is cancelled (modify, not cancel-then-place); after any partial the stop quantity equals the remaining lots; a trade whose stop order cannot be confirmed is closed at the market. (c) The cap (10,000 dollars of risk at entry) and the live guard (a book that goes straight to its stop stands down for the session and no NY AM book enters that side for 30 minutes) stay as the floor under this profile.

## EFFECT OF THE PROFILE (path tape; the four numbers Josh asked for; income shown, not a gate)
THREE ROWS: RAW = the book on its own bracket (stop 60, no target), no manager; LIVE = the live keys and manager as modelled in my harness with the live pieces (guard, budget, entry rules), cap 10k; THIS PROFILE = this page on the same entries as RAW (the live guard is not in the profile run, so it takes more entries than LIVE).
  RAW own bracket (stop 60, target 60)                 12M n  982 | income   +386800 | worst day   -57920 | largest loss   -9640 | days below half of the day's peak 30.3% | +50%T -> full stop 12.3% | full stops 40.6%
  RAW own bracket (stop 60, target 60)                 13W n  180 | income    +51640 | worst day   -52000 | largest loss   -9640 | days below half of the day's peak 36.7% | +50%T -> full stop 10.6% | full stops 38.9%
  LIVE keys + manager (harness, cap 10k)               12M n  714 | income   +216750 | worst day   -28480 | largest loss   -9640 | days below half of the day's peak 40.5% | +50%T -> full stop  0.0% | full stops 15.8%
  LIVE keys + manager (harness, cap 10k)               13W n  128 | income    -32990 | worst day   -19480 | largest loss   -9640 | days below half of the day's peak 55.2% | +50%T -> full stop  0.0% | full stops 18.0%
  THIS PROFILE                                         12M n  982 | income   +408760 | worst day   -43040 | largest loss   -9640 | days below half of the day's peak 26.9% | +50%T -> full stop  0.0% | full stops 18.6%
  THIS PROFILE                                         13W n  180 | income    +63530 | worst day   -34200 | largest loss   -9640 | days below half of the day's peak 30.8% | +50%T -> full stop  0.0% | full stops 18.3%
SENSITIVITY (same entries, 12M; one change at a time): 
  no proof-of-life cut                       income   +451870 | worst day   -57840 | largest loss   -9640 | below half 28.4% | full stops 28.3%
  stop to ENTRY after the first partial      income   +431560 | worst day   -40400 | largest loss   -9640 | below half 30.1% | full stops 18.6%
  stop -0.5 R after the first partial        income   +408760 | worst day   -43040 | largest loss   -9640 | below half 26.9% | full stops 18.6%
  runner trail 0.5 R                         income   +341440 | worst day   -43040 | largest loss   -9640 | below half 28.9% | full stops 18.6%
  runner trail 1.5 R                         income   +278740 | worst day   -44120 | largest loss   -9640 | below half 20.7% | full stops 18.6%
