# MANAGER PROFILE: NY-BOLL (NY AM; id L4407508c; stop 120 pts, target 60; plan lots / cap lots 4 at 10,000)
EX-NYPM, 12 Dec 2026, FIRST DRAFT (for autopilot/MANAGER_SPEC.md; W-OPS assembles). Research only. History DESCRIBES, it does not vote: nothing below was accepted or rejected by beating the bracket, random timing or income; the numbers sit where the PATHS SEPARATE and the path table is beside each. Path (tape) = per-second NQ paths of every entry of the book, 12 months (Dec 2025 - 9 Dec 2026), the raw price path run to the session bell with no manager; NOT exact; my dollars are about 2x the exact engine's lots (read ratios). R = the stop in points; T = the target (or the reference distance for no-target books). Open = the trade's profit at the decision second; best = its best open since the fill. Times in seconds after the fill; ET with Mountain (MST = ET - 2 h): 09:30 ET = 07:30 MST.

CLASSES used in the tables: STOP = the path touched -R before +T; WIN = touched +T first; BELL = neither before the bell. Trades: 264 (WIN 142, BELL 82, STOP 40).

## 1. PROOF OF LIFE
RULE: NO proof-of-life cut. On this book the first two minutes do NOT separate the stops from the winners at any of 0.2 / 0.3 / 0.4 R (the tested cuts close fewer than 15 trades or fewer than 6 in 10 of the closed trades were stops, or more than 35 percent were winners): the trade keeps its stop (120 pts) and goes to decision 2. (Not a verdict on the idea: the numbers are where the paths separate, and here they do not.)
PATH TABLE (open/R and best/R quartiles q25 / q50 / q75 by class at the decision second):
  t= 30 s WIN  n= 142 | open/R -0.06 +0.01 +0.08 | best/R 0.02 0.06 0.13
  t= 30 s STOP n=  40 | open/R -0.13 -0.01 +0.05 | best/R 0.01 0.04 0.08
  t= 30 s BELL n=  82 | open/R -0.04 -0.01 +0.03 | best/R 0.01 0.03 0.05
  t= 60 s WIN  n= 142 | open/R -0.05 +0.04 +0.13 | best/R 0.04 0.11 0.18
  t= 60 s STOP n=  40 | open/R -0.07 -0.03 +0.04 | best/R 0.02 0.05 0.10
  t= 60 s BELL n=  82 | open/R -0.06 -0.00 +0.05 | best/R 0.02 0.04 0.08
  t=120 s WIN  n= 142 | open/R -0.04 +0.05 +0.20 | best/R 0.07 0.16 0.26
  t=120 s STOP n=  40 | open/R -0.20 -0.08 +0.07 | best/R 0.03 0.07 0.13
  t=120 s BELL n=  82 | open/R -0.06 -0.00 +0.05 | best/R 0.03 0.06 0.10
  t=300 s WIN  n= 142 | open/R -0.07 +0.13 +0.30 | best/R 0.13 0.26 0.41
  t=300 s STOP n=  40 | open/R -0.37 -0.23 -0.08 | best/R 0.04 0.09 0.17
  t=300 s BELL n=  80 | open/R -0.05 +0.01 +0.09 | best/R 0.05 0.10 0.18
WHERE THE PATHS SEPARATE (close at the second if best < b R and open <= -x R): touched | share that were STOP | share that were WIN | share of all STOPs caught:
  t=60 s, b=0.1 R: x=0.2 R: 12 touched, 42% STOP, 25% WIN, 12% of STOPs caught | x=0.3 R: 3 touched, 33% STOP, 67% WIN, 2% of STOPs caught | x=0.4 R: 2 touched, 50% STOP, 50% WIN, 2% of STOPs caught
  t=120 s, b=0.1 R: x=0.2 R: 16 touched, 56% STOP, 38% WIN, 22% of STOPs caught | x=0.3 R: 11 touched, 64% STOP, 27% WIN, 18% of STOPs caught | x=0.4 R: 6 touched, 67% STOP, 17% WIN, 10% of STOPs caught
HONEST READING: the first two minutes separate the books' stops from their winners only partly: the rule touches 2 to 8 percent of trades; at best 6 to 7 of 10 of the trades it closes would have gone to the stop, 2 to 4 of 10 would have won. It is a CUT OF THE WORST OPENS, not a detector of the stops. WHAT IT DOES ON A TRADE THAT IS NEARLY FLAT AT 60 / 120 s: nothing (that is the NODE 8 / 9 Dec case: -0.8 and +3.5 pts at the clear second; they fell later).

## 2. FIRST PROFIT
RULE: first partial = 1/4 of the lots (round half up, minimum 1, only if the position has 2 or more lots) at +0.5 T = +30 pts (0.25 R); at the cap lots 4 that is 1 lot(s). Second partial = 1/4 of the lots (minimum 1, only if 3 or more lots) at +1.0 T = +60 pts: 1 lot(s). The remaining 2 lot(s) are the runner (decision 4). Both partials are market orders at the next print after the level is touched (the 0.25 point slip of the path numbers). Lots scale: at 18 lots the partials are 5 and 5 lots; at 1 lot there is no partial (decision 3 applies to the whole).
PATH TABLE: after the trade has reached +x T (raw path, no manager), share that later (a) came back to entry, (b) went on to -R (full stop), (c) reached +T; median further best in T:
  +0.25 T (15 pts): n 226 | back to entry 77% | to -R 21% | reach +T 67% | median best 1.35 T
  +0.50 T (30 pts): n 202 | back to entry 62% | to -R 20% | reach +T 75% | median best 1.52 T
  +0.67 T (40 pts): n 183 | back to entry 54% | to -R 20% | reach +T 83% | median best 1.72 T
  +1.00 T (60 pts): n 151 | back to entry 47% | to -R 19% | reach +T 100% | median best 1.91 T
  +1.50 T (90 pts): n 104 | back to entry 33% | to -R 12% | reach +T 100% | median best 2.53 T
  +2.00 T (120 pts): n 73 | back to entry 22% | to -R 10% | reach +T 100% | median best 2.89 T

## 3. STOP AFTER FIRST PROFIT
RULE: after the first partial the stop on the rest moves to -0.25 R (-30 pts) from entry (never to entry on the first partial: the winners pull back that far before going on, table below); after the second partial the stop moves to ENTRY (0). STRUCTURE (the variant for the next draft, not tested here): the stop is the lower of that level and the lowest print of the last 120 s minus 2 pts for a long (mirror for a short); NOT in the tested numbers.
PATH TABLE: WINNERS (reached +T): the largest pullback from the running best before reaching +T, in R: q50 0.33, q75 0.53, q90 0.88; of the 142 winners that were at +0.5 T before +T, 26% went back to ENTRY on the way and 13% went back through -0.25 R (so a stop at entry after the first partial cuts those winners; the stop at -0.25 R cuts the second share)

## 4. RUNNER
RULE: the runner (the lots left after the two partials) has NO target order: the target is removed once the second partial is taken (the target of 60 pts was the reference; the runner is where the trend pays). The stop trails at 0.5 R (60 pts) behind the best price after the second partial (never below entry). TRAIL RULE (one rule for every NY book, from the path): 1.0 R where the winners median best reaches 2 T or more (NODE, OFI), 0.5 R where it does not (this book: median 1.9 T). If the session bell is within the trade, the runner closes at the bell (NY AM 12:00 ET = 10:00 MST; NY PM 16:00 ET = 14:00 MST) at the market. TREND DAY LIFT: nothing extra: the runner already has no target.
PATH TABLE: winners' best reached (T units) q25 / q50 / q75 / q90: 1.3 / 1.9 / 2.9 / 3.8 ; time to reach +T (s) q10 / q50 / q90: [ 152.  840. 3464.]

## 5. TURN-AGAINST EXIT (order flow / internals / other instruments, IN COMBINATION WITH THE MODEL SCORES)
INPUT DEFINITIONS (computed at the decision second as the strategy would: last print at or before the second; 1-minute series: the last COMPLETED minute): NQ DELTA30 = signed volume (buyer-aggressor prints minus seller-aggressor prints, in the trade's direction) over the last 30 s divided by the volume over the last 30 s; ES / RTY / YM AGAINST = direction-signed sum of the 1-minute log returns from the entry minute to the last completed minute, divided by (mean absolute 1-minute return of the 60 minutes before the entry minute x sqrt(minutes)): "against by 0.5" = at or below -0.5; TICKQ CHG = direction-signed (last completed TICKQ close minus the TICKQ close of the minute before the entry); "against by 100" = at or below -100 (TICK, ADD, TRIN the same way: TRIN is read as -(TRIN-1)).
HISTORY OF EACH FEED ON THE BOX: NQ prints with aggressor side 2 Apr 2023 - 11 Dec 2026 (tick tape); ES, RTY, YM, ZN, ZB, CL, 6J, 6E, GC 1-minute 2013 - 10 Dec 2026 20:49Z; NYSE TICK, Nasdaq TICKQ, ADD, TRIN, TRINQ 1-minute, US cash hours, 3 Jan 2023 - 27 Nov 2026 (NO history after 27 Nov: the 30 Nov - 11 Dec trades are tested without internals; any internals reading on those days is PLAYBOOK-ONLY); the sidecar scores NY_a_rest_worse and NY_b_stop_before_target (bundle_v007_small, frozen): scored here on the hold-out entries 1 Jul - 9 Dec 2026 (training rows) with the 12 NQ-only inputs. NO purchase.
PATH TABLE (decision seconds 60 / 120 / 300; STOP vs WIN): AUC of each reading to tell the STOPs from the WINs (0.5 = nothing): 
  t= 60: open 0.65 | best 0.65 | NQ delta30 0.56 | ES 0.65 | RTY 0.57 | YM 0.58 | TICKQ chg 0.54 | TICK level 0.50 | ADD chg 0.52 | TRIN 0.48
  t=120: open 0.72 | best 0.68 | NQ delta30 0.56 | ES 0.74 | RTY 0.60 | YM 0.63 | TICKQ chg 0.59 | TICK level 0.52 | ADD chg 0.57 | TRIN 0.52
  t=300: open 0.83 | best 0.78 | NQ delta30 0.49 | ES 0.82 | RTY 0.61 | YM 0.69 | TICKQ chg 0.59 | TICK level 0.55 | ADD chg 0.61 | TRIN 0.49
STACKED (logistic, 4 time blocks, AUC for STOP): the other feeds add NOTHING to the trade's own open and best (e.g. NY-NODE t=120: 0.841 NQ own, 0.838 with everything; NY-OFI 0.742 / 0.728; NY-FIB 0.701 / 0.694): the cross-market and internals readings are almost entirely the same information as NQ's own move.
COMBINATIONS (decision second 120; path):
  A: open <= -0.2 R AND best < 0.1 R   touched   16 |  56% STOP  38% WIN | catches  22% of STOPs, cuts   4% of WINs
  A AND NQ delta30 < -0.05             touched    8 |  62% STOP  25% WIN | catches  12% of STOPs, cuts   1% of WINs
  A AND ES against <= -0.5             touched   16 |  56% STOP  38% WIN | catches  22% of STOPs, cuts   4% of WINs
  A AND ES AND RTY against <= -0.5     touched   12 |  50% STOP  42% WIN | catches  15% of STOPs, cuts   4% of WINs
  A AND TICKQ chg <= -100              touched   11 |  55% STOP  36% WIN | catches  15% of STOPs, cuts   3% of WINs
MODEL SCORES (hold-out entries 1 Jul - 9 Dec, decision second 120; label y_b = the trade ends at its stop before its target): NY_b_stop_before_target >= 0.5: 0 rows, nan% were stops (base 8%); >= 0.7: 0 rows, nan%; NY_a_rest_worse does NOT separate on this book (AUC about 0.50): NOT USED. The NY_b score is a function of the same NQ inputs as the open / best (its AUC equals the open's AUC): it adds a calibrated number, not new information.
RULE (decision seconds 60, 120, 180, 240, 300, any one of them): CLOSE ALL if the open is at or below -0.2 R AND the best is below 0.1 R AND ES AND RTY are BOTH against by 0.5 or more (the best tested combination above: precision and cost in the line "A AND ES AND RTY against"). TWO ALTERNATIVE LEGS, each tested alone (same A, replace the ES AND RTY leg): TICKQ change at or below -100 (when the TICKQ minute exists); NQ delta30 below -0.05. THE SCORE LEG (shadow-log first: too few rows to tune): CLOSE ALL if NY_b_stop_before_target >= 0.70 AND the open is at or below -0.2 R AND at least one of the three legs above holds. NO combination of two or more legs was tested beyond what is printed: do not read more into the numbers.

## 6. GIVEBACK FLOOR
RULE: once the trade has been up +0.5 T (30 pts) it can no longer end at the full stop: the stop on the rest is -0.25 R (-30 pts) (decision 3); once up +1.0 T (60 pts) it can no longer end below ENTRY; once up +2.0 T (120 pts) the trail (decision 4: 0.5 R behind the best) is the floor. FLOOR in dollars at the cap lots: the first floor limits the loss on the remaining lots to 1800 dollars (3 lots x 30 pts x 20), not the 9600 of the full stop.

## 7. NEVER
(a) NEVER ADD TO A LOSER: no order that increases the position while the open is below the entry. (b) NEVER A MOMENT WITHOUT A STOP ORDER: every partial and every stop move is sent as the new stop order BEFORE the old one is cancelled (modify, not cancel-then-place); after any partial the stop quantity equals the remaining lots; a trade whose stop order cannot be confirmed is closed at the market. (c) The cap (10,000 dollars of risk at entry) and the live guard (a book that goes straight to its stop stands down for the session and no NY AM book enters that side for 30 minutes) stay as the floor under this profile.

## EFFECT OF THE PROFILE (path tape; the four numbers Josh asked for; income shown, not a gate)
THREE ROWS: RAW = the book on its own bracket (stop 120, target 60), no manager; LIVE = the live keys and manager as modelled in my harness with the live pieces (guard, budget, entry rules), cap 10k; THIS PROFILE = this page on the same entries as RAW (the live guard is not in the profile run, so it takes more entries than LIVE).
  RAW own bracket (stop 120, target 60)                12M n  264 | income   +240460 | worst day   -19300 | largest loss   -9620 | days below half of the day's peak  9.7% | +50%T -> full stop  4.2% | full stops 15.2%
  RAW own bracket (stop 120, target 60)                13W n   48 | income    +76460 | worst day    -9620 | largest loss   -9620 | days below half of the day's peak  8.0% | +50%T -> full stop  2.1% | full stops  8.3%
  LIVE keys + manager (harness, cap 10k)               12M n  245 | income   +157690 | worst day   -10780 | largest loss   -9620 | days below half of the day's peak  9.6% | +50%T -> full stop  0.0% | full stops  4.9%
  LIVE keys + manager (harness, cap 10k)               13W n   42 | income    +35590 | worst day    -9620 | largest loss   -9620 | days below half of the day's peak 14.3% | +50%T -> full stop  0.0% | full stops  2.4%
  THIS PROFILE                                         12M n  264 | income   +192660 | worst day   -23240 | largest loss   -9620 | days below half of the day's peak 10.5% | +50%T -> full stop  0.0% | full stops 11.0%
  THIS PROFILE                                         13W n   48 | income    +81405 | worst day    -9620 | largest loss   -9620 | days below half of the day's peak 13.0% | +50%T -> full stop  0.0% | full stops  6.2%
SENSITIVITY (same entries, 12M; one change at a time): 
  no proof-of-life cut                       income   +192660 | worst day   -23240 | largest loss   -9620 | below half 10.5% | full stops 11.0%
  stop to ENTRY after the first partial      income   +221990 | worst day   -24900 | largest loss   -9620 | below half 10.1% | full stops 11.0%
  stop -0.5 R after the first partial        income   +162560 | worst day   -23240 | largest loss   -9620 | below half 15.3% | full stops 11.0%
  runner trail 0.5 R                         income   +192660 | worst day   -23240 | largest loss   -9620 | below half 10.5% | full stops 11.0%
  runner trail 1.5 R                         income   +197740 | worst day   -25300 | largest loss   -9620 | below half  9.0% | full stops 11.0%
