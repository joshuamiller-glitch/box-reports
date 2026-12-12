# MANAGER PROFILE: KO-NPA04 (NY PM; id KO_NPA04; stop 25 pts, target 25; plan lots / cap lots 6 at 10,000)
EX-NYPM, 12 Dec 2026, FIRST DRAFT (for autopilot/MANAGER_SPEC.md; W-OPS assembles). Research only. History DESCRIBES, it does not vote: nothing below was accepted or rejected by beating the bracket, random timing or income; the numbers sit where the PATHS SEPARATE and the path table is beside each. Path (tape) = per-second NQ paths of every entry of the book, 12 months (Dec 2025 - 9 Dec 2026), the raw price path run to the session bell with no manager; NOT exact; my dollars are about 2x the exact engine's lots (read ratios). R = the stop in points; T = the target (or the reference distance for no-target books). Open = the trade's profit at the decision second; best = its best open since the fill. Times in seconds after the fill; ET with Mountain (MST = ET - 2 h): 09:30 ET = 07:30 MST.

CLASSES used in the tables: STOP = the path touched -R before +T; WIN = touched +T first; BELL = neither before the bell. Trades: 305 (WIN 157, STOP 129, BELL 19).

## 1. PROOF OF LIFE
RULE (exact numbers): at second 60 after the fill, if the best open so far is below 0.1 R (2 pts) AND the open is at or below -0.2 R (5 pts), CLOSE ALL; at second 120, if best below 0.1 R (2 pts) AND open at or below -0.2 R (5 pts), CLOSE ALL. Otherwise nothing: the trade keeps its stop (25 pts). (One test per decision second; both read the last print at or before the second.)
PATH TABLE (open/R and best/R quartiles q25 / q50 / q75 by class at the decision second):
  t= 30 s WIN  n= 157 | open/R -0.08 +0.05 +0.24 | best/R 0.07 0.17 0.36
  t= 30 s STOP n= 129 | open/R -0.19 -0.01 +0.10 | best/R 0.03 0.11 0.23
  t= 30 s BELL n=  19 | open/R -0.12 -0.04 +0.12 | best/R 0.04 0.13 0.26
  t= 60 s WIN  n= 157 | open/R -0.07 +0.12 +0.42 | best/R 0.12 0.30 0.61
  t= 60 s STOP n= 129 | open/R -0.34 -0.13 +0.13 | best/R 0.06 0.15 0.28
  t= 60 s BELL n=  19 | open/R -0.13 -0.07 +0.10 | best/R 0.05 0.13 0.32
  t=120 s WIN  n= 157 | open/R -0.07 +0.16 +0.57 | best/R 0.19 0.43 0.89
  t=120 s STOP n= 128 | open/R -0.44 -0.25 +0.02 | best/R 0.09 0.19 0.37
  t=120 s BELL n=  19 | open/R -0.05 +0.10 +0.25 | best/R 0.09 0.18 0.39
  t=300 s WIN  n= 156 | open/R -0.05 +0.29 +0.69 | best/R 0.35 0.74 1.24
  t=300 s STOP n= 124 | open/R -0.89 -0.49 +0.00 | best/R 0.11 0.28 0.54
  t=300 s BELL n=  18 | open/R -0.06 +0.08 +0.29 | best/R 0.21 0.30 0.46
WHERE THE PATHS SEPARATE (close at the second if best < b R and open <= -x R): touched | share that were STOP | share that were WIN | share of all STOPs caught:
  t=60 s, b=0.1 R: x=0.2 R: 44 touched, 68% STOP, 27% WIN, 23% of STOPs caught | x=0.3 R: 30 touched, 77% STOP, 20% WIN, 18% of STOPs caught | x=0.4 R: 25 touched, 76% STOP, 20% WIN, 15% of STOPs caught
  t=120 s, b=0.1 R: x=0.2 R: 41 touched, 73% STOP, 20% WIN, 23% of STOPs caught | x=0.3 R: 29 touched, 79% STOP, 14% WIN, 18% of STOPs caught | x=0.4 R: 22 touched, 77% STOP, 14% WIN, 13% of STOPs caught
HONEST READING: the first two minutes separate the books' stops from their winners only partly: the rule touches 2 to 8 percent of trades; at best 6 to 7 of 10 of the trades it closes would have gone to the stop, 2 to 4 of 10 would have won. It is a CUT OF THE WORST OPENS, not a detector of the stops. WHAT IT DOES ON A TRADE THAT IS NEARLY FLAT AT 60 / 120 s: nothing (that is the NODE 8 / 9 Dec case: -0.8 and +3.5 pts at the clear second; they fell later).

## 2. FIRST PROFIT
RULE: first partial = 1/4 of the lots (round half up, minimum 1, only if the position has 2 or more lots) at +0.5 T = +12 pts (0.50 R); at the cap lots 6 that is 2 lot(s). Second partial = 1/4 of the lots (minimum 1, only if 3 or more lots) at +1.0 T = +25 pts: 2 lot(s). The remaining 2 lot(s) are the runner (decision 4). Both partials are market orders at the next print after the level is touched (the 0.25 point slip of the path numbers). Lots scale: at 18 lots the partials are 5 and 5 lots; at 1 lot there is no partial (decision 3 applies to the whole).
PATH TABLE: after the trade has reached +x T (raw path, no manager), share that later (a) came back to entry, (b) went on to -R (full stop), (c) reached +T; median further best in T:
  +0.25 T (6 pts): n 279 | back to entry 90% | to -R 58% | reach +T 73% | median best 2.14 T
  +0.50 T (12 pts): n 258 | back to entry 81% | to -R 54% | reach +T 79% | median best 2.34 T
  +0.67 T (17 pts): n 242 | back to entry 75% | to -R 50% | reach +T 84% | median best 2.59 T
  +1.00 T (25 pts): n 204 | back to entry 64% | to -R 46% | reach +T 100% | median best 3.07 T
  +1.50 T (38 pts): n 177 | back to entry 53% | to -R 39% | reach +T 100% | median best 3.46 T
  +2.00 T (50 pts): n 150 | back to entry 44% | to -R 34% | reach +T 100% | median best 4.05 T

## 3. STOP AFTER FIRST PROFIT
RULE: after the first partial the stop on the rest moves to -0.25 R (-6 pts) from entry (never to entry on the first partial: the winners pull back that far before going on, table below); after the second partial the stop moves to ENTRY (0). STRUCTURE (the variant for the next draft, not tested here): the stop is the lower of that level and the lowest print of the last 120 s minus 2 pts for a long (mirror for a short); NOT in the tested numbers.
PATH TABLE: WINNERS (reached +T): the largest pullback from the running best before reaching +T, in R: q50 0.72, q75 0.98, q90 1.28; of the 155 winners that were at +0.5 T before +T, 35% went back to ENTRY on the way and 24% went back through -0.25 R (so a stop at entry after the first partial cuts those winners; the stop at -0.25 R cuts the second share)

## 4. RUNNER
RULE: the runner (the lots left after the two partials) has NO target order: the target is removed once the second partial is taken (the target of 25 pts was the reference; the runner is where the trend pays). The stop trails at 1.0 R (25 pts) behind the best price after the second partial (never below entry). TRAIL RULE (one rule for every NY book, from the path): 1.0 R where the winners median best reaches 2 T or more (NODE, OFI), 0.5 R where it does not (this book: median 3.0 T). If the session bell is within the trade, the runner closes at the bell (NY AM 12:00 ET = 10:00 MST; NY PM 16:00 ET = 14:00 MST) at the market. TREND DAY LIFT: nothing extra: the runner already has no target.
PATH TABLE: winners' best reached (T units) q25 / q50 / q75 / q90: 1.8 / 3.0 / 4.8 / 7.8 ; time to reach +T (s) q10 / q50 / q90: [  60.  484. 1817.]

## 5. TURN-AGAINST EXIT (order flow / internals / other instruments, IN COMBINATION WITH THE MODEL SCORES)
INPUT DEFINITIONS (computed at the decision second as the strategy would: last print at or before the second; 1-minute series: the last COMPLETED minute): NQ DELTA30 = signed volume (buyer-aggressor prints minus seller-aggressor prints, in the trade's direction) over the last 30 s divided by the volume over the last 30 s; ES / RTY / YM AGAINST = direction-signed sum of the 1-minute log returns from the entry minute to the last completed minute, divided by (mean absolute 1-minute return of the 60 minutes before the entry minute x sqrt(minutes)): "against by 0.5" = at or below -0.5; TICKQ CHG = direction-signed (last completed TICKQ close minus the TICKQ close of the minute before the entry); "against by 100" = at or below -100 (TICK, ADD, TRIN the same way: TRIN is read as -(TRIN-1)).
HISTORY OF EACH FEED ON THE BOX: NQ prints with aggressor side 2 Apr 2023 - 11 Dec 2026 (tick tape); ES, RTY, YM, ZN, ZB, CL, 6J, 6E, GC 1-minute 2013 - 10 Dec 2026 20:49Z; NYSE TICK, Nasdaq TICKQ, ADD, TRIN, TRINQ 1-minute, US cash hours, 3 Jan 2023 - 27 Nov 2026 (NO history after 27 Nov: the 30 Nov - 11 Dec trades are tested without internals; any internals reading on those days is PLAYBOOK-ONLY); the sidecar scores NY_a_rest_worse and NY_b_stop_before_target (bundle_v007_small, frozen): scored here on the hold-out entries 1 Jul - 9 Dec 2026 (training rows) with the 12 NQ-only inputs. NO purchase.
PATH TABLE (decision seconds 60 / 120 / 300; STOP vs WIN): AUC of each reading to tell the STOPs from the WINs (0.5 = nothing): 
  t= 60: open 0.73 | best 0.67 | NQ delta30 0.63 | ES 0.71 | RTY 0.64 | YM 0.63 | TICKQ chg 0.62 | TICK level 0.54 | ADD chg 0.56 | TRIN 0.54
  t=120: open 0.78 | best 0.71 | NQ delta30 0.52 | ES 0.77 | RTY 0.71 | YM 0.69 | TICKQ chg 0.66 | TICK level 0.62 | ADD chg 0.62 | TRIN 0.53
  t=300: open 0.82 | best 0.77 | NQ delta30 0.60 | ES 0.79 | RTY 0.69 | YM 0.70 | TICKQ chg 0.63 | TICK level 0.55 | ADD chg 0.62 | TRIN 0.52
STACKED (logistic, 4 time blocks, AUC for STOP): the other feeds add NOTHING to the trade's own open and best (e.g. NY-NODE t=120: 0.841 NQ own, 0.838 with everything; NY-OFI 0.742 / 0.728; NY-FIB 0.701 / 0.694): the cross-market and internals readings are almost entirely the same information as NQ's own move.
COMBINATIONS (decision second 120; path):
  A: open <= -0.2 R AND best < 0.1 R   touched   41 |  73% STOP  20% WIN | catches  23% of STOPs, cuts   5% of WINs
  A AND NQ delta30 < -0.05             touched   13 |  77% STOP  15% WIN | catches   8% of STOPs, cuts   1% of WINs
  A AND ES against <= -0.5             touched   32 |  75% STOP  16% WIN | catches  19% of STOPs, cuts   3% of WINs
  A AND ES AND RTY against <= -0.5     touched   26 |  88% STOP   8% WIN | catches  18% of STOPs, cuts   1% of WINs
  A AND TICKQ chg <= -100              touched   30 |  80% STOP  17% WIN | catches  19% of STOPs, cuts   3% of WINs
MODEL SCORES (hold-out entries 1 Jul - 9 Dec, decision second 120; label y_b = the trade ends at its stop before its target): NY_b_stop_before_target >= 0.5: 3 rows, 67% were stops (base 44%); >= 0.7: 2 rows, 100%; NY_a_rest_worse does NOT separate on this book (AUC about 0.50): NOT USED. The NY_b score is a function of the same NQ inputs as the open / best (its AUC equals the open's AUC): it adds a calibrated number, not new information.
RULE (decision seconds 60, 120, 180, 240, 300, any one of them): CLOSE ALL if the open is at or below -0.2 R AND the best is below 0.1 R AND ES AND RTY are BOTH against by 0.5 or more (the best tested combination above: precision and cost in the line "A AND ES AND RTY against"). TWO ALTERNATIVE LEGS, each tested alone (same A, replace the ES AND RTY leg): TICKQ change at or below -100 (when the TICKQ minute exists); NQ delta30 below -0.05. THE SCORE LEG (shadow-log first: too few rows to tune): CLOSE ALL if NY_b_stop_before_target >= 0.70 AND the open is at or below -0.2 R AND at least one of the three legs above holds. NO combination of two or more legs was tested beyond what is printed: do not read more into the numbers.

## 6. GIVEBACK FLOOR
RULE: once the trade has been up +0.5 T (12 pts) it can no longer end at the full stop: the stop on the rest is -0.25 R (-6 pts) (decision 3); once up +1.0 T (25 pts) it can no longer end below ENTRY; once up +2.0 T (50 pts) the trail (decision 4: 1.0 R behind the best) is the floor. FLOOR in dollars at the cap lots: the first floor limits the loss on the remaining lots to 500 dollars (4 lots x 6 pts x 20), not the 3000 of the full stop.

## 7. NEVER
(a) NEVER ADD TO A LOSER: no order that increases the position while the open is below the entry. (b) NEVER A MOMENT WITHOUT A STOP ORDER: every partial and every stop move is sent as the new stop order BEFORE the old one is cancelled (modify, not cancel-then-place); after any partial the stop quantity equals the remaining lots; a trade whose stop order cannot be confirmed is closed at the market. (c) The cap (10,000 dollars of risk at entry) and the live guard (a book that goes straight to its stop stands down for the session and no NY AM book enters that side for 30 minutes) stay as the floor under this profile.

## EFFECT OF THE PROFILE (path tape; the four numbers Josh asked for; income shown, not a gate)
THREE ROWS: RAW = the book on its own bracket (stop 25, target 25), no manager; LIVE = the live keys and manager as modelled in my harness with the live pieces (guard, budget, entry rules), cap 10k; THIS PROFILE = this page on the same entries as RAW (the live guard is not in the profile run, so it takes more entries than LIVE).
  RAW own bracket (stop 25, target 25)                 12M n  305 | income    +71340 | worst day   -18180 | largest loss   -3030 | days below half of the day's peak 24.5% | +50%T -> full stop 14.1% | full stops 42.3%
  RAW own bracket (stop 25, target 25)                 13W n   71 | income     +4260 | worst day    -6120 | largest loss   -3030 | days below half of the day's peak 38.1% | +50%T -> full stop 12.7% | full stops 46.5%
  LIVE keys + manager (harness, cap 10k)               12M n  285 | income     +6525 | worst day    -4665 | largest loss   -3030 | days below half of the day's peak 11.9% | +50%T -> full stop  0.0% | full stops 18.2%
  LIVE keys + manager (harness, cap 10k)               13W n   70 | income     +5895 | worst day    -4665 | largest loss   -3030 | days below half of the day's peak 23.8% | +50%T -> full stop  0.0% | full stops 15.7%
  THIS PROFILE                                         12M n  305 | income    +34250 | worst day    -9120 | largest loss   -3030 | days below half of the day's peak 12.5% | +50%T -> full stop  0.0% | full stops 20.0%
  THIS PROFILE                                         13W n   71 | income     -2680 | worst day    -9120 | largest loss   -3030 | days below half of the day's peak 21.1% | +50%T -> full stop  0.0% | full stops 26.8%
SENSITIVITY (same entries, 12M; one change at a time): 
  no proof-of-life cut                       income    +43200 | worst day    -9180 | largest loss   -3030 | below half 13.8% | full stops 28.2%
  stop to ENTRY after the first partial      income    +40070 | worst day    -8620 | largest loss   -3030 | below half 18.7% | full stops 20.0%
  stop -0.5 R after the first partial        income    +60970 | worst day    -9620 | largest loss   -3030 | below half 13.0% | full stops 20.0%
  runner trail 0.5 R                         income    +32470 | worst day    -9120 | largest loss   -3030 | below half 14.3% | full stops 20.0%
  runner trail 1.5 R                         income    +46790 | worst day    -9120 | largest loss   -3030 | below half 13.6% | full stops 20.0%
