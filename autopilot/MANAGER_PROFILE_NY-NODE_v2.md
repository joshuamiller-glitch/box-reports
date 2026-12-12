# MANAGER PROFILE: NY-NODE (NY AM; id Le4fede95; stop 90 pts, target none (reference 30 pts = 0.33 R); plan lots / cap lots 5 at 10,000)
EX-NYPM, 12 Dec 2026, FIRST DRAFT (for autopilot/MANAGER_SPEC.md; W-OPS assembles). Research only. History DESCRIBES, it does not vote: nothing below was accepted or rejected by beating the bracket, random timing or income; the numbers sit where the PATHS SEPARATE and the path table is beside each. Path (tape) = per-second NQ paths of every entry of the book, 12 months (Dec 2025 - 9 Dec 2026), the raw price path run to the session bell with no manager; NOT exact; my dollars are about 2x the exact engine's lots (read ratios). R = the stop in points; T = the target (or the reference distance for no-target books). Open = the trade's profit at the decision second; best = its best open since the fill. Times in seconds after the fill; ET with Mountain (MST = ET - 2 h): 09:30 ET = 07:30 MST.

CLASSES used in the tables: STOP = the path touched -R before +T; WIN = touched +T first; BELL = neither before the bell. Trades: 1667 (WIN 1208, STOP 351, BELL 108).
NY-NODE ENTRY RULES (live pieces, unchanged by this profile): entries 09:30-10:00 ET only, at most 5 a session (relay question 23: not known to be in the live builds; both versions in NY_AM_WINDOW_BOTH_v2.md); the tables below use the window ON set (590 entries).

## 1. PROOF OF LIFE
RULE (exact numbers): at second 60 after the fill, if the best open so far is below 0.1 R (9 pts) AND the open is at or below -0.4 R (36 pts), CLOSE ALL; at second 120, if best below 0.1 R (9 pts) AND open at or below -0.3 R (27 pts), CLOSE ALL. Otherwise nothing: the trade keeps its stop (90 pts). (One test per decision second; both read the last print at or before the second.)
PATH TABLE (open/R and best/R quartiles q25 / q50 / q75 by class at the decision second):
  t= 30 s WIN  n=1208 | open/R -0.09 +0.02 +0.16 | best/R 0.04 0.12 0.23
  t= 30 s STOP n= 351 | open/R -0.23 -0.09 +0.01 | best/R 0.02 0.06 0.12
  t= 30 s BELL n= 103 | open/R -0.08 -0.02 +0.05 | best/R 0.02 0.05 0.09
  t= 60 s WIN  n=1208 | open/R -0.09 +0.06 +0.21 | best/R 0.08 0.17 0.32
  t= 60 s STOP n= 351 | open/R -0.36 -0.17 -0.02 | best/R 0.03 0.08 0.15
  t= 60 s BELL n= 102 | open/R -0.10 -0.03 +0.05 | best/R 0.03 0.06 0.12
  t=120 s WIN  n=1208 | open/R -0.09 +0.11 +0.32 | best/R 0.14 0.28 0.47
  t=120 s STOP n= 351 | open/R -0.51 -0.27 -0.11 | best/R 0.03 0.09 0.17
  t=120 s BELL n=  99 | open/R -0.15 -0.07 +0.00 | best/R 0.03 0.08 0.13
  t=300 s WIN  n=1204 | open/R -0.10 +0.17 +0.50 | best/R 0.26 0.47 0.73
  t=300 s STOP n= 350 | open/R -0.86 -0.54 -0.22 | best/R 0.05 0.11 0.19
  t=300 s BELL n=  90 | open/R -0.26 -0.11 +0.01 | best/R 0.05 0.09 0.14
WHERE THE PATHS SEPARATE (close at the second if best < b R and open <= -x R): touched | share that were STOP | share that were WIN | share of all STOPs caught:
  t=60 s, b=0.1 R: x=0.2 R: 234 touched, 51% STOP, 45% WIN, 34% of STOPs caught | x=0.3 R: 142 touched, 60% STOP, 39% WIN, 24% of STOPs caught | x=0.4 R: 86 touched, 67% STOP, 33% WIN, 17% of STOPs caught
  t=120 s, b=0.1 R: x=0.2 R: 266 touched, 53% STOP, 42% WIN, 40% of STOPs caught | x=0.3 R: 183 touched, 60% STOP, 37% WIN, 31% of STOPs caught | x=0.4 R: 120 touched, 70% STOP, 29% WIN, 24% of STOPs caught
HONEST READING: the first two minutes separate the books' stops from their winners only partly: the rule touches 2 to 8 percent of trades; at best 6 to 7 of 10 of the trades it closes would have gone to the stop, 2 to 4 of 10 would have won. It is a CUT OF THE WORST OPENS, not a detector of the stops. WHAT IT DOES ON A TRADE THAT IS NEARLY FLAT AT 60 / 120 s: nothing (that is the NODE 8 / 9 Dec case: -0.8 and +3.5 pts at the clear second; they fell later).

## 2. FIRST PROFIT
RULE: first partial = 1/4 of the lots (round half up, minimum 1, only if the position has 2 or more lots) at +0.5 T = +15 pts (0.17 R); at the cap lots 5 that is 1 lot(s). Second partial = 1/4 of the lots (minimum 1, only if 3 or more lots) at +1.0 T = +30 pts: 1 lot(s). The remaining 3 lot(s) are the runner (decision 4). Both partials are market orders at the next print after the level is touched (the 0.25 point slip of the path numbers). Lots scale: at 18 lots the partials are 5 and 5 lots; at 1 lot there is no partial (decision 3 applies to the whole).
PATH TABLE: after the trade has reached +x T (raw path, no manager), share that later (a) came back to entry, (b) went on to -R (full stop), (c) reached +T; median further best in T:
  +0.25 T (8 pts): n 1560 | back to entry 93% | to -R 47% | reach +T 85% | median best 3.28 T
  +0.50 T (15 pts): n 1477 | back to entry 88% | to -R 45% | reach +T 90% | median best 3.55 T
  +0.67 T (20 pts): n 1416 | back to entry 84% | to -R 43% | reach +T 94% | median best 3.72 T
  +1.00 T (30 pts): n 1331 | back to entry 78% | to -R 40% | reach +T 100% | median best 4.08 T
  +1.50 T (45 pts): n 1181 | back to entry 71% | to -R 36% | reach +T 100% | median best 4.57 T
  +2.00 T (60 pts): n 1041 | back to entry 62% | to -R 30% | reach +T 100% | median best 5.17 T

## 3. STOP AFTER FIRST PROFIT
RULE: after the first partial the stop on the rest moves to -0.25 R (-22 pts) from entry (never to entry on the first partial: the winners pull back that far before going on, table below); after the second partial the stop moves to ENTRY (0). STRUCTURE (the variant for the next draft, not tested here): the stop is the lower of that level and the lowest print of the last 120 s minus 2 pts for a long (mirror for a short); NOT in the tested numbers.
PATH TABLE: WINNERS (reached +T): the largest pullback from the running best before reaching +T, in R: q50 0.30, q75 0.53, q90 0.79; of the 1199 winners that were at +0.5 T before +T, 34% went back to ENTRY on the way and 16% went back through -0.25 R (so a stop at entry after the first partial cuts those winners; the stop at -0.25 R cuts the second share)

## 4. RUNNER
RULE: the runner (the lots left after the two partials) has NO target order: the target is removed once the second partial is taken (the target of none was the reference; the runner is where the trend pays). The stop trails at 1.0 R (90 pts) behind the best price after the second partial (never below entry). TRAIL RULE (one rule for every NY book, from the path): 1.0 R where the winners median best reaches 2 T or more (NODE, OFI), 0.5 R where it does not (this book: median 4.1 T). If the session bell is within the trade, the runner closes at the bell (NY AM 12:00 ET = 10:00 MST; NY PM 16:00 ET = 14:00 MST) at the market. TREND DAY LIFT: nothing extra: the runner already has no target.
PATH TABLE: winners' best reached (T units) q25 / q50 / q75 / q90: 2.2 / 4.1 / 7.1 / 11.3 ; time to reach +T (s) q10 / q50 / q90: [ 27. 152. 975.]

## 5. TURN-AGAINST EXIT (order flow / internals / other instruments, IN COMBINATION WITH THE MODEL SCORES)
INPUT DEFINITIONS (computed at the decision second as the strategy would: last print at or before the second; 1-minute series: the last COMPLETED minute): NQ DELTA30 = signed volume (buyer-aggressor prints minus seller-aggressor prints, in the trade's direction) over the last 30 s divided by the volume over the last 30 s; ES / RTY / YM AGAINST = direction-signed sum of the 1-minute log returns from the entry minute to the last completed minute, divided by (mean absolute 1-minute return of the 60 minutes before the entry minute x sqrt(minutes)): "against by 0.5" = at or below -0.5; TICKQ CHG = direction-signed (last completed TICKQ close minus the TICKQ close of the minute before the entry); "against by 100" = at or below -100 (TICK, ADD, TRIN the same way: TRIN is read as -(TRIN-1)).
HISTORY OF EACH FEED ON THE BOX: NQ prints with aggressor side 2 Apr 2023 - 11 Dec 2026 (tick tape); ES, RTY, YM, ZN, ZB, CL, 6J, 6E, GC 1-minute 2013 - 10 Dec 2026 20:49Z; NYSE TICK, Nasdaq TICKQ, ADD, TRIN, TRINQ 1-minute, US cash hours, 3 Jan 2023 - 27 Nov 2026 (NO history after 27 Nov: the 30 Nov - 11 Dec trades are tested without internals; any internals reading on those days is PLAYBOOK-ONLY); the sidecar scores NY_a_rest_worse and NY_b_stop_before_target (bundle_v007_small, frozen): scored here on the hold-out entries 1 Jul - 9 Dec 2026 (training rows) with the 12 NQ-only inputs. NO purchase.
PATH TABLE (decision seconds 60 / 120 / 300; STOP vs WIN): AUC of each reading to tell the STOPs from the WINs (0.5 = nothing): 
  t= 60: open 0.78 | best 0.72 | NQ delta30 0.63 | ES 0.62 | RTY 0.56 | YM 0.57 | TICKQ chg 0.58 | TICK level 0.57 | ADD chg 0.53 | TRIN 0.57
  t=120: open 0.83 | best 0.80 | NQ delta30 0.58 | ES 0.71 | RTY 0.63 | YM 0.61 | TICKQ chg 0.63 | TICK level 0.61 | ADD chg 0.58 | TRIN 0.60
  t=300: open 0.87 | best 0.88 | NQ delta30 0.57 | ES 0.82 | RTY 0.68 | YM 0.64 | TICKQ chg 0.63 | TICK level 0.58 | ADD chg 0.62 | TRIN 0.62
STACKED (logistic, 4 time blocks, AUC for STOP): the other feeds add NOTHING to the trade's own open and best (e.g. NY-NODE t=120: 0.841 NQ own, 0.838 with everything; NY-OFI 0.742 / 0.728; NY-FIB 0.701 / 0.694): the cross-market and internals readings are almost entirely the same information as NQ's own move.
COMBINATIONS (decision second 120; path):
  A: open <= -0.2 R AND best < 0.1 R   touched  266 |  53% STOP  42% WIN | catches  40% of STOPs, cuts   9% of WINs
  A AND NQ delta30 < -0.05             touched  130 |  51% STOP  43% WIN | catches  19% of STOPs, cuts   5% of WINs
  A AND ES against <= -0.5             touched  205 |  54% STOP  40% WIN | catches  32% of STOPs, cuts   7% of WINs
  A AND ES AND RTY against <= -0.5     touched  149 |  60% STOP  34% WIN | catches  25% of STOPs, cuts   4% of WINs
  A AND TICKQ chg <= -100              touched  139 |  55% STOP  37% WIN | catches  22% of STOPs, cuts   4% of WINs
MODEL SCORES (hold-out entries 1 Jul - 9 Dec, decision second 120; label y_b = the trade ends at its stop before its target): NY_b_stop_before_target >= 0.5: 29 rows, 55% were stops (base 25%); >= 0.7: 14 rows, 71%; NY_a_rest_worse does NOT separate on this book (AUC about 0.50): NOT USED. The NY_b score is a function of the same NQ inputs as the open / best (its AUC equals the open's AUC): it adds a calibrated number, not new information.
RULE (decision seconds 60, 120, 180, 240, 300, any one of them): CLOSE ALL if the open is at or below -0.2 R AND the best is below 0.1 R AND ES AND RTY are BOTH against by 0.5 or more (the best tested combination above: precision and cost in the line "A AND ES AND RTY against"). TWO ALTERNATIVE LEGS, each tested alone (same A, replace the ES AND RTY leg): TICKQ change at or below -100 (when the TICKQ minute exists); NQ delta30 below -0.05. THE SCORE LEG (shadow-log first: too few rows to tune): CLOSE ALL if NY_b_stop_before_target >= 0.70 AND the open is at or below -0.2 R AND at least one of the three legs above holds. NO combination of two or more legs was tested beyond what is printed: do not read more into the numbers.

## 6. GIVEBACK FLOOR
RULE: once the trade has been up +0.5 T (15 pts) it can no longer end at the full stop: the stop on the rest is -0.25 R (-22 pts) (decision 3); once up +1.0 T (30 pts) it can no longer end below ENTRY; once up +2.0 T (60 pts) the trail (decision 4: 1.0 R behind the best) is the floor. FLOOR in dollars at the cap lots: the first floor limits the loss on the remaining lots to 1800 dollars (4 lots x 22 pts x 20), not the 9000 of the full stop.

## 7. NEVER
(a) NEVER ADD TO A LOSER: no order that increases the position while the open is below the entry. (b) NEVER A MOMENT WITHOUT A STOP ORDER: every partial and every stop move is sent as the new stop order BEFORE the old one is cancelled (modify, not cancel-then-place); after any partial the stop quantity equals the remaining lots; a trade whose stop order cannot be confirmed is closed at the market. (c) The cap (10,000 dollars of risk at entry) and the live guard (a book that goes straight to its stop stands down for the session and no NY AM book enters that side for 30 minutes) stay as the floor under this profile.

## EFFECT OF THE PROFILE (path tape; the four numbers Josh asked for; income shown, not a gate)
THREE ROWS: RAW = the book on its own bracket (stop 90, no target), no manager; LIVE = the live keys and manager as modelled in my harness with the live pieces (guard, budget, entry rules), cap 10k; THIS PROFILE = this page on the same entries as RAW (the live guard is not in the profile run, so it takes more entries than LIVE).
  RAW own bracket (stop 90, no target)                 12M n  590 | income   +533475 | worst day   -45125 | largest loss   -9025 | days below half of the day's peak  1.4% | +50%T -> full stop 46.3% | full stops 58.8%
  RAW own bracket (stop 90, no target)                 13W n  134 | income   +330525 | worst day   -45125 | largest loss   -9025 | days below half of the day's peak  0.0% | +50%T -> full stop 42.5% | full stops 57.5%
  LIVE keys + manager (harness, cap 10k)               12M n  554 | income   +135237 | worst day   -13933 | largest loss   -9025 | days below half of the day's peak 29.5% | +50%T -> full stop  0.0% | full stops  8.5%
  LIVE keys + manager (harness, cap 10k)               13W n  127 | income    +20143 | worst day   -13550 | largest loss   -9025 | days below half of the day's peak 27.6% | +50%T -> full stop  0.0% | full stops 11.0%
  THIS PROFILE                                         12M n  590 | income   +245880 | worst day   -16340 | largest loss   -9025 | days below half of the day's peak 27.0% | +50%T -> full stop  0.0% | full stops  6.4%
  THIS PROFILE                                         13W n  134 | income   +116355 | worst day   -16075 | largest loss   -9025 | days below half of the day's peak 25.0% | +50%T -> full stop  0.0% | full stops  6.7%
SENSITIVITY (same entries, 12M; one change at a time): 
  no proof-of-life cut                       income   +309595 | worst day   -17825 | largest loss   -9025 | below half 27.8% | full stops 12.5%
  stop to ENTRY after the first partial      income   +239670 | worst day   -16075 | largest loss   -9025 | below half 27.4% | full stops  6.4%
  stop -0.5 R after the first partial        income   +260045 | worst day   -18500 | largest loss   -9025 | below half 36.4% | full stops  6.4%
  runner trail 0.5 R                         income   +128565 | worst day   -16085 | largest loss   -9025 | below half 37.9% | full stops  6.4%
  runner trail 1.5 R                         income   +342585 | worst day   -16075 | largest loss   -9025 | below half 28.6% | full stops  6.4%

## THE 10 AND 11 DEC NODE STRING (LIVE entries rebuilt from the tick tape; path reconstruction from the prints, NOT exact; the profile run at the CAP lots 5 on every entry, the live trades at their live lots 9 / 18)
10 Dec ET (29 entries): live (live lots) +13322 dollars; the same entries at 5 lots on the live exits +8366; this profile at 5 lots +52018; live full stops 4 (-65320 at live lots); profile trades ending at or below -0.9 R: 1; profile trades cut by the proof-of-life rule (exit in 59-120 s at a loss): 8; profile winners it closed early or cut: see the table.
11 Dec ET (7 entries): live (live lots) -12965 dollars; the same entries at 5 lots on the live exits -3821; this profile at 5 lots -25892; live full stops 1 (-16304 at live lots); profile trades ending at or below -0.9 R: 2; profile trades cut by the proof-of-life rule (exit in 59-120 s at a loss): 4; profile winners it closed early or cut: see the table.
TRADE BY TRADE (ET entry | side | live lots | live pts per lot | best | PROFILE pts per lot | exit second | legs): the six live full stops are the rows with live pts about -90:
  27 Nov 09:30:47 S  3 lots | live  +30.00 | best  32.8 | profile   +70.55 | exit   369 s | legs [(1, 14.8), (1, 29.8), (3, 102.8)]
  27 Nov 09:35:06 S  6 lots | live  +30.08 | best  30.1 | profile    +8.75 | exit    72 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  27 Nov 10:40:37 L  3 lots | live  +30.00 | best  30.0 | profile   -15.25 | exit    97 s | legs [(1, 14.8), (4, -22.8)]
  27 Nov 11:20:51 S  6 lots | live  -90.83 | best  21.6 | profile   -15.25 | exit   290 s | legs [(1, 14.8), (4, -22.8)]
  02 Dec 09:41:03 S  3 lots | live  +14.50 | best  22.2 | profile   -15.25 | exit   196 s | legs [(1, 14.8), (4, -22.8)]
  02 Dec 09:53:06 L  3 lots | live  +16.83 | best  25.6 | profile    +8.75 | exit   310 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  02 Dec 10:02:26 S  3 lots | live  +24.25 | best  37.2 | profile    +8.75 | exit   352 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  02 Dec 10:19:55 S  3 lots | live  +28.50 | best  43.6 | profile   +17.05 | exit   938 s | legs [(1, 14.8), (1, 29.8), (3, 13.6)]
  02 Dec 11:00:26 L  3 lots | live  +16.17 | best  24.8 | profile    +8.75 | exit   231 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  02 Dec 11:08:19 S  3 lots | live  +32.92 | best  49.4 | profile    +8.75 | exit  2268 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  02 Dec 11:28:11 S  3 lots | live  -53.83 | best  15.5 | profile   -15.25 | exit   206 s | legs [(1, 14.8), (4, -22.8)]
  10 Dec 09:30:47 L  9 lots | live  +17.28 | best  22.5 | profile  +152.28 | exit   815 s | legs [(1, 14.8), (1, 29.8), (3, 239.0)]
  10 Dec 09:31:34 L  9 lots | live  +16.97 | best  26.5 | profile  +126.35 | exit   768 s | legs [(1, 14.8), (1, 29.8), (3, 195.8)]
  10 Dec 09:32:54 L  9 lots | live  +33.14 | best  52.1 | profile    +8.75 | exit    68 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  10 Dec 09:33:15 L  9 lots | live  +13.50 | best  21.8 | profile   -15.25 | exit    46 s | legs [(1, 14.8), (4, -22.8)]
  10 Dec 09:33:53 L  9 lots | live  +14.94 | best  27.6 | profile   +91.59 | exit   629 s | legs [(1, 14.8), (1, 29.8), (3, 137.8)]
  10 Dec 09:35:44 L  9 lots | live  +31.50 | best  48.9 | profile   +86.25 | exit   518 s | legs [(1, 14.8), (1, 29.8), (3, 128.9)]
  10 Dec 09:36:13 L  9 lots | live  +18.56 | best  29.2 | profile   +70.80 | exit   489 s | legs [(1, 14.8), (1, 29.8), (3, 103.2)]
  10 Dec 10:02:28 S  5 lots | live  +38.40 | best  58.1 | profile   +52.16 | exit   453 s | legs [(1, 14.8), (1, 29.8), (3, 72.1)]
  10 Dec 10:03:07 S  5 lots | live  +20.10 | best  32.5 | profile   +36.02 | exit   414 s | legs [(1, 14.8), (1, 29.8), (3, 45.2)]
  10 Dec 10:04:43 S  9 lots | live  +15.97 | best  25.2 | profile    +8.75 | exit    43 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  10 Dec 10:05:39 L  9 lots | live  -91.22 | best  18.0 | profile   -15.25 | exit    86 s | legs [(1, 14.8), (4, -22.8)]
  10 Dec 10:09:18 S  9 lots | live  +33.78 | best  50.5 | profile    +8.75 | exit   139 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  10 Dec 10:11:12 S  9 lots | live  -90.00 | best  12.9 | profile   -90.25 | exit    89 s | legs [(5, -90.2)]
  10 Dec 10:13:44 L  9 lots | live  -91.00 | best   9.0 | profile   -72.22 | exit    59 s | legs [(5, -72.2)]
  10 Dec 10:16:39 S  9 lots | live  +15.39 | best  27.5 | profile   +69.07 | exit   781 s | legs [(1, 14.8), (1, 29.8), (3, 100.3)]
  10 Dec 10:19:09 S  9 lots | live  +18.39 | best  31.2 | profile    +8.75 | exit   110 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  10 Dec 10:25:34 S  9 lots | live  +19.00 | best  29.7 | profile   -15.25 | exit   111 s | legs [(1, 14.8), (4, -22.8)]
  10 Dec 10:31:53 S  9 lots | live  +15.75 | best  24.5 | profile   -15.25 | exit   232 s | legs [(1, 14.8), (4, -22.8)]
  10 Dec 10:34:13 L  9 lots | live  +12.92 | best  21.9 | profile   +58.21 | exit  1249 s | legs [(1, 14.8), (1, 29.8), (3, 82.2)]
  10 Dec 10:36:19 L  9 lots | live  +17.19 | best  27.4 | profile   +51.13 | exit  1123 s | legs [(1, 14.8), (1, 29.8), (3, 70.4)]
  10 Dec 10:39:08 S  9 lots | live  -90.67 | best   0.0 | profile   -49.89 | exit   119 s | legs [(5, -49.9)]
  10 Dec 11:00:21 S  9 lots | live  +18.44 | best  21.6 | profile   -15.25 | exit    78 s | legs [(1, 14.8), (4, -22.8)]
  10 Dec 11:02:02 L  9 lots | live  +15.00 | best  27.8 | profile   -15.25 | exit   210 s | legs [(1, 14.8), (4, -22.8)]
  10 Dec 11:04:29 L  9 lots | live  +15.53 | best  24.7 | profile   +10.80 | exit  1892 s | legs [(1, 14.8), (1, 29.8), (3, 3.2)]
  10 Dec 11:07:57 L  9 lots | live  +14.81 | best  23.4 | profile    +8.75 | exit   951 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  10 Dec 11:10:26 S  9 lots | live  +13.64 | best  21.8 | profile   -43.00 | exit    59 s | legs [(5, -43.0)]
  10 Dec 11:33:45 S 18 lots | live  +37.35 | best  57.5 | profile   +25.12 | exit  1225 s | legs [(1, 14.8), (1, 29.8), (3, 27.0)]
  10 Dec 11:37:22 S 18 lots | live  +22.15 | best  35.2 | profile    +8.75 | exit   397 s | legs [(1, 14.8), (1, 29.8), (3, -0.2)]
  10 Dec 11:56:59 L 18 lots | live  -43.15 | best  20.2 | profile   -15.25 | exit    77 s | legs [(1, 14.8), (4, -22.8)]
  11 Dec 09:30:24 S  9 lots | live  +27.94 | best  27.4 | profile   -50.33 | exit    59 s | legs [(5, -50.3)]
  11 Dec 09:34:39 L  9 lots | live  -90.58 | best   1.6 | profile   -90.25 | exit    49 s | legs [(5, -90.2)]
  11 Dec 09:35:50 S  5 lots | live  +19.75 | best  31.9 | profile   +17.66 | exit   458 s | legs [(1, 14.8), (1, 29.8), (3, 14.6)]
  11 Dec 09:38:21 S  5 lots | live  +14.65 | best  21.1 | profile   -15.25 | exit    45 s | legs [(1, 14.8), (4, -22.8)]
  11 Dec 09:39:55 L  9 lots | live   +8.56 | best  21.8 | profile   -15.25 | exit    66 s | legs [(1, 14.8), (4, -22.8)]
  11 Dec 11:35:01 L 18 lots | live  -35.28 | best   5.9 | profile   -90.25 | exit   470 s | legs [(5, -90.2)]
  11 Dec 11:50:10 S 18 lots | live  +16.75 | best  29.0 | profile   -15.25 | exit   117 s | legs [(1, 14.8), (4, -22.8)]
READING (the NODE book had 5 live full stops on 10-11 Dec: 10 Dec 10:05, 10:11, 10:13, 10:39 and 11 Dec 09:34; the relay's 6 stops are the whole NY AM): the profile turns the 10:05 trade into first-partial-then-stop-at-minus-0.25-R (15 pts of profit on 1 lot first, then -15 pts on 4 lots: about -1,500 at 5 lots instead of -16,400 at 9 lots), cuts the 10:13 and 10:39 trades at 59 s and 119 s at -72 and -50 pts (instead of -91 and -91), and does NOT help the 10:11 trade (-90 at 89 s: it had a best of +12.9 pts, above the 0.1 R test, and fell through in 30 seconds) or the 11 Dec 09:34 trade (-90 at 49 s, before the first test second). It makes ONE trade worse than live: 11 Dec 11:35 (live closed it at -35 pts through a live key; the profile has no such key and rides to -90 at 470 s: its open was above -0.3 R at 120 s). It cuts two live WINNERS: 10 Dec 11:10 (live +13.6 pts, profile -43 at 59 s) and 11 Dec 09:30 (live +27.9, profile -50 at 59 s): the price of the proof-of-life rule on this string. The 10 Dec trend carries the runner leg: the +52k at 5 lots comes from the runner trail (up to 240 pts), not from the cuts; on 11 Dec the profile is -25.9k at 5 lots against -3.8k on the live exits at 5 lots (the live keys exit the 11 Dec trades earlier; the profile has no such key): THE PROFILE DOES NOT SOLVE 11 DEC. Combine with the live keys (they stay as the floor): see the open items.
