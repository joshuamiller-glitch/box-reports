# MANAGER PROFILE: konma04 (NY AM; id KO_NMA04; stop 60 pts, target 40; plan lots / cap lots 3 at 10,000)
EX-NYPM, 12 Dec 2026, FIRST DRAFT (for autopilot/MANAGER_SPEC.md; W-OPS assembles). Research only. History DESCRIBES, it does not vote: nothing below was accepted or rejected by beating the bracket, random timing or income; the numbers sit where the PATHS SEPARATE and the path table is beside each. Path (tape) = per-second NQ paths of every entry of the book, 12 months (Dec 2025 - 9 Dec 2026), the raw price path run to the session bell with no manager; NOT exact; my dollars are about 2x the exact engine's lots (read ratios). R = the stop in points; T = the target (or the reference distance for no-target books). Open = the trade's profit at the decision second; best = its best open since the fill. Times in seconds after the fill; ET with Mountain (MST = ET - 2 h): 09:30 ET = 07:30 MST.

CLASSES used in the tables: STOP = the path touched -R before +T; WIN = touched +T first; BELL = neither before the bell. Trades: 549 (WIN 340, STOP 165, BELL 44).

## 1. PROOF OF LIFE
RULE (exact numbers): at second 60 after the fill, if the best open so far is below 0.1 R (6 pts) AND the open is at or below -0.3 R (18 pts), CLOSE ALL; at second 120, if best below 0.1 R (6 pts) AND open at or below -0.2 R (12 pts), CLOSE ALL. Otherwise nothing: the trade keeps its stop (60 pts). (One test per decision second; both read the last print at or before the second.)
PATH TABLE (open/R and best/R quartiles q25 / q50 / q75 by class at the decision second):
  t= 30 s WIN  n= 340 | open/R -0.09 +0.04 +0.16 | best/R 0.06 0.15 0.28
  t= 30 s STOP n= 164 | open/R -0.23 -0.06 +0.05 | best/R 0.03 0.10 0.18
  t= 30 s BELL n=  44 | open/R -0.10 -0.03 +0.05 | best/R 0.01 0.05 0.12
  t= 60 s WIN  n= 340 | open/R -0.08 +0.08 +0.26 | best/R 0.11 0.23 0.40
  t= 60 s STOP n= 164 | open/R -0.28 -0.11 +0.04 | best/R 0.05 0.11 0.20
  t= 60 s BELL n=  44 | open/R -0.10 +0.02 +0.08 | best/R 0.03 0.09 0.17
  t=120 s WIN  n= 340 | open/R -0.09 +0.18 +0.47 | best/R 0.18 0.38 0.66
  t=120 s STOP n= 164 | open/R -0.53 -0.27 -0.03 | best/R 0.06 0.14 0.26
  t=120 s BELL n=  43 | open/R -0.22 -0.08 +0.05 | best/R 0.05 0.15 0.23
  t=300 s WIN  n= 338 | open/R +0.02 +0.35 +0.80 | best/R 0.40 0.71 1.09
  t=300 s STOP n= 162 | open/R -0.95 -0.49 -0.18 | best/R 0.09 0.19 0.31
  t=300 s BELL n=  33 | open/R -0.29 -0.11 +0.13 | best/R 0.07 0.20 0.35
WHERE THE PATHS SEPARATE (close at the second if best < b R and open <= -x R): touched | share that were STOP | share that were WIN | share of all STOPs caught:
  t=60 s, b=0.1 R: x=0.2 R: 64 touched, 58% STOP, 36% WIN, 23% of STOPs caught | x=0.3 R: 37 touched, 65% STOP, 32% WIN, 15% of STOPs caught | x=0.4 R: 23 touched, 78% STOP, 17% WIN, 11% of STOPs caught
  t=120 s, b=0.1 R: x=0.2 R: 69 touched, 62% STOP, 28% WIN, 26% of STOPs caught | x=0.3 R: 52 touched, 69% STOP, 23% WIN, 22% of STOPs caught | x=0.4 R: 34 touched, 79% STOP, 15% WIN, 16% of STOPs caught
HONEST READING: the first two minutes separate the books' stops from their winners only partly: the rule touches 2 to 8 percent of trades; at best 6 to 7 of 10 of the trades it closes would have gone to the stop, 2 to 4 of 10 would have won. It is a CUT OF THE WORST OPENS, not a detector of the stops. WHAT IT DOES ON A TRADE THAT IS NEARLY FLAT AT 60 / 120 s: nothing (that is the NODE 8 / 9 Dec case: -0.8 and +3.5 pts at the clear second; they fell later).

## 2. FIRST PROFIT
RULE: first partial = 1/4 of the lots (round half up, minimum 1, only if the position has 2 or more lots) at +0.5 T = +20 pts (0.33 R); at the cap lots 3 that is 1 lot(s). Second partial = 1/4 of the lots (minimum 1, only if 3 or more lots) at +1.0 T = +40 pts: 1 lot(s). The remaining 1 lot(s) are the runner (decision 4). Both partials are market orders at the next print after the level is touched (the 0.25 point slip of the path numbers). Lots scale: at 18 lots the partials are 5 and 5 lots; at 1 lot there is no partial (decision 3 applies to the whole).
PATH TABLE: after the trade has reached +x T (raw path, no manager), share that later (a) came back to entry, (b) went on to -R (full stop), (c) reached +T; median further best in T:
  +0.25 T (10 pts): n 505 | back to entry 88% | to -R 50% | reach +T 81% | median best 2.41 T
  +0.50 T (20 pts): n 456 | back to entry 79% | to -R 47% | reach +T 90% | median best 2.76 T
  +0.67 T (27 pts): n 435 | back to entry 74% | to -R 44% | reach +T 94% | median best 2.84 T
  +1.00 T (40 pts): n 409 | back to entry 67% | to -R 41% | reach +T 100% | median best 2.97 T
  +1.50 T (60 pts): n 352 | back to entry 54% | to -R 34% | reach +T 100% | median best 3.21 T
  +2.00 T (80 pts): n 289 | back to entry 46% | to -R 29% | reach +T 100% | median best 3.61 T

## 3. STOP AFTER FIRST PROFIT
RULE: after the first partial the stop on the rest moves to -0.25 R (-15 pts) from entry (never to entry on the first partial: the winners pull back that far before going on, table below); after the second partial the stop moves to ENTRY (0). STRUCTURE (the variant for the next draft, not tested here): the stop is the lower of that level and the lowest print of the last 120 s minus 2 pts for a long (mirror for a short); NOT in the tested numbers.
PATH TABLE: WINNERS (reached +T): the largest pullback from the running best before reaching +T, in R: q50 0.49, q75 0.77, q90 1.07; of the 339 winners that were at +0.5 T before +T, 30% went back to ENTRY on the way and 16% went back through -0.25 R (so a stop at entry after the first partial cuts those winners; the stop at -0.25 R cuts the second share)

## 4. RUNNER
RULE: the runner (the lots left after the two partials) has NO target order: the target is removed once the second partial is taken (the target of 40 pts was the reference; the runner is where the trend pays). The stop trails at 1.0 R (60 pts) behind the best price after the second partial (never below entry). TRAIL RULE (one rule for every NY book, from the path): 1.0 R where the winners median best reaches 2 T or more (NODE, OFI), 0.5 R where it does not (this book: median 3.1 T). If the session bell is within the trade, the runner closes at the bell (NY AM 12:00 ET = 10:00 MST; NY PM 16:00 ET = 14:00 MST) at the market. TREND DAY LIFT: nothing extra: the runner already has no target.
PATH TABLE: winners' best reached (T units) q25 / q50 / q75 / q90: 1.9 / 3.1 / 4.7 / 7.3 ; time to reach +T (s) q10 / q50 / q90: [  54.  260. 1167.]

## 5. TURN-AGAINST EXIT (order flow / internals / other instruments, IN COMBINATION WITH THE MODEL SCORES)
INPUT DEFINITIONS (computed at the decision second as the strategy would: last print at or before the second; 1-minute series: the last COMPLETED minute): NQ DELTA30 = signed volume (buyer-aggressor prints minus seller-aggressor prints, in the trade's direction) over the last 30 s divided by the volume over the last 30 s; ES / RTY / YM AGAINST = direction-signed sum of the 1-minute log returns from the entry minute to the last completed minute, divided by (mean absolute 1-minute return of the 60 minutes before the entry minute x sqrt(minutes)): "against by 0.5" = at or below -0.5; TICKQ CHG = direction-signed (last completed TICKQ close minus the TICKQ close of the minute before the entry); "against by 100" = at or below -100 (TICK, ADD, TRIN the same way: TRIN is read as -(TRIN-1)).
HISTORY OF EACH FEED ON THE BOX: NQ prints with aggressor side 2 Apr 2023 - 11 Dec 2026 (tick tape); ES, RTY, YM, ZN, ZB, CL, 6J, 6E, GC 1-minute 2013 - 10 Dec 2026 20:49Z; NYSE TICK, Nasdaq TICKQ, ADD, TRIN, TRINQ 1-minute, US cash hours, 3 Jan 2023 - 27 Nov 2026 (NO history after 27 Nov: the 30 Nov - 11 Dec trades are tested without internals; any internals reading on those days is PLAYBOOK-ONLY); the sidecar scores NY_a_rest_worse and NY_b_stop_before_target (bundle_v007_small, frozen): scored here on the hold-out entries 1 Jul - 9 Dec 2026 (training rows) with the 12 NQ-only inputs. NO purchase.
PATH TABLE (decision seconds 60 / 120 / 300; STOP vs WIN): AUC of each reading to tell the STOPs from the WINs (0.5 = nothing): 
  t= 60: open 0.73 | best 0.70 | NQ delta30 0.58 | ES 0.64 | RTY 0.55 | YM 0.54 | TICKQ chg 0.59 | TICK level 0.58 | ADD chg 0.52 | TRIN 0.53
  t=120: open 0.81 | best 0.76 | NQ delta30 0.59 | ES 0.72 | RTY 0.60 | YM 0.61 | TICKQ chg 0.61 | TICK level 0.60 | ADD chg 0.56 | TRIN 0.53
  t=300: open 0.90 | best 0.87 | NQ delta30 0.56 | ES 0.84 | RTY 0.67 | YM 0.65 | TICKQ chg 0.63 | TICK level 0.59 | ADD chg 0.59 | TRIN 0.59
STACKED (logistic, 4 time blocks, AUC for STOP): the other feeds add NOTHING to the trade's own open and best (e.g. NY-NODE t=120: 0.841 NQ own, 0.838 with everything; NY-OFI 0.742 / 0.728; NY-FIB 0.701 / 0.694): the cross-market and internals readings are almost entirely the same information as NQ's own move.
COMBINATIONS (decision second 120; path):
  A: open <= -0.2 R AND best < 0.1 R   touched   69 |  62% STOP  28% WIN | catches  26% of STOPs, cuts   6% of WINs
  A AND NQ delta30 < -0.05             touched   38 |  50% STOP  32% WIN | catches  12% of STOPs, cuts   4% of WINs
  A AND ES against <= -0.5             touched   39 |  62% STOP  23% WIN | catches  15% of STOPs, cuts   3% of WINs
  A AND ES AND RTY against <= -0.5     touched   30 |  53% STOP  27% WIN | catches  10% of STOPs, cuts   2% of WINs
  A AND TICKQ chg <= -100              touched   33 |  61% STOP  27% WIN | catches  12% of STOPs, cuts   3% of WINs
MODEL SCORES (hold-out entries 1 Jul - 9 Dec, decision second 120; label y_b = the trade ends at its stop before its target): NY_b_stop_before_target >= 0.5: 14 rows, 71% were stops (base 31%); >= 0.7: 6 rows, 83%; NY_a_rest_worse does NOT separate on this book (AUC about 0.50): NOT USED. The NY_b score is a function of the same NQ inputs as the open / best (its AUC equals the open's AUC): it adds a calibrated number, not new information.
RULE (decision seconds 60, 120, 180, 240, 300, any one of them): CLOSE ALL if the open is at or below -0.2 R AND the best is below 0.1 R AND ES AND RTY are BOTH against by 0.5 or more (the best tested combination above: precision and cost in the line "A AND ES AND RTY against"). TWO ALTERNATIVE LEGS, each tested alone (same A, replace the ES AND RTY leg): TICKQ change at or below -100 (when the TICKQ minute exists); NQ delta30 below -0.05. THE SCORE LEG (shadow-log first: too few rows to tune): CLOSE ALL if NY_b_stop_before_target >= 0.70 AND the open is at or below -0.2 R AND at least one of the three legs above holds. NO combination of two or more legs was tested beyond what is printed: do not read more into the numbers.

## 6. GIVEBACK FLOOR
RULE: once the trade has been up +0.5 T (20 pts) it can no longer end at the full stop: the stop on the rest is -0.25 R (-15 pts) (decision 3); once up +1.0 T (40 pts) it can no longer end below ENTRY; once up +2.0 T (80 pts) the trail (decision 4: 1.0 R behind the best) is the floor. FLOOR in dollars at the cap lots: the first floor limits the loss on the remaining lots to 600 dollars (2 lots x 15 pts x 20), not the 3600 of the full stop.

## 7. NEVER
(a) NEVER ADD TO A LOSER: no order that increases the position while the open is below the entry. (b) NEVER A MOMENT WITHOUT A STOP ORDER: every partial and every stop move is sent as the new stop order BEFORE the old one is cancelled (modify, not cancel-then-place); after any partial the stop quantity equals the remaining lots; a trade whose stop order cannot be confirmed is closed at the market. (c) The cap (10,000 dollars of risk at entry) and the live guard (a book that goes straight to its stop stands down for the session and no NY AM book enters that side for 30 minutes) stay as the floor under this profile.

## EFFECT OF THE PROFILE (path tape; the four numbers Josh asked for; income shown, not a gate)
THREE ROWS: RAW = the book on its own bracket (stop 60, target 40), no manager; LIVE = the live keys and manager as modelled in my harness with the live pieces (guard, budget, entry rules), cap 10k; THIS PROFILE = this page on the same entries as RAW (the live guard is not in the profile run, so it takes more entries than LIVE).
  RAW own bracket (stop 60, target 40)                 12M n  549 | income   +202455 | worst day   -14460 | largest loss   -3615 | days below half of the day's peak 25.7% | +50%T -> full stop  8.7% | full stops 30.1%
  RAW own bracket (stop 60, target 40)                 13W n   91 | income    +59625 | worst day    -8460 | largest loss   -3615 | days below half of the day's peak 12.5% | +50%T -> full stop  8.8% | full stops 26.4%
  LIVE keys + manager (harness, cap 10k)               12M n  474 | income    +68914 | worst day    -9105 | largest loss   -3615 | days below half of the day's peak 22.9% | +50%T -> full stop  0.0% | full stops 10.5%
  LIVE keys + manager (harness, cap 10k)               13W n   84 | income    +24404 | worst day    -4054 | largest loss   -3615 | days below half of the day's peak 14.3% | +50%T -> full stop  0.0% | full stops  8.3%
  THIS PROFILE                                         12M n  549 | income    +87020 | worst day   -12320 | largest loss   -3615 | days below half of the day's peak 23.7% | +50%T -> full stop  0.0% | full stops 14.6%
  THIS PROFILE                                         13W n   91 | income    +53070 | worst day    -5245 | largest loss   -3615 | days below half of the day's peak  7.1% | +50%T -> full stop  0.0% | full stops 12.1%
SENSITIVITY (same entries, 12M; one change at a time): 
  no proof-of-life cut                       income   +129195 | worst day   -14735 | largest loss   -3615 | below half 22.2% | full stops 21.3%
  stop to ENTRY after the first partial      income    +76050 | worst day   -11720 | largest loss   -3615 | below half 24.8% | full stops 14.6%
  stop -0.5 R after the first partial        income   +102830 | worst day   -12920 | largest loss   -3615 | below half 25.2% | full stops 14.6%
  runner trail 0.5 R                         income    +90675 | worst day   -11170 | largest loss   -3615 | below half 21.4% | full stops 14.6%
  runner trail 1.5 R                         income    +78720 | worst day   -12320 | largest loss   -3615 | below half 26.7% | full stops 14.6%
