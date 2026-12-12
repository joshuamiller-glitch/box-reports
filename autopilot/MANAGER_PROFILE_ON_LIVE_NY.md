# MANAGER PROFILES ON TOP OF THE LIVE STACK, NY (EX-NYPM, 12 Dec 2026). Path tape NOT exact; dollars about 2x the exact set's lots. History DESCRIBES: no row below was accepted or rejected by beating the bracket, random timing or income; the four numbers are shown for each. LIVE = the live keys + manager + guard + budget + entry rules + cap 10k as modelled in my harness (the entries the live book takes, its exits). LIVE + PROFILE = the same entries and the same live exits, with the profile's rules added OVER them: the profile acts first on each trade (proof-of-life cut, the two partials, the stops after them, the runner trail): if the profile closes the trade (or the lots) before the live manager's exit, that exit is used; otherwise the lots left follow the live exit (approximation: the live manager's own partial is already in the live average points, so a profile partial after a live partial double-counts a little). Four numbers per book: income, worst day, largest loss, share of days ending below half of the day's peak, and the share of trades that went from +50 percent of target to a full stop (0.0 in the live column because the live manager's partial and locks already close that case in the harness).

## 1. THE GENERIC PROFILE (MANAGER_PROFILE_<BOOK>.md numbers) ADDED TO THE LIVE STACK, 12M and last 13 weeks
  NY-NODE   12M LIVE: n  557 inc  +141898 worst  -13933 maxloss  -9025 below 28.8% half->fs  0.0% | LIVE+PROFILE: inc   +28443 worst  -15400 maxloss  -9025 below 31.5% half->fs  0.0%
  NY-NODE   13W LIVE: n  127 inc   +20143 worst  -13550 maxloss  -9025 below 27.6% half->fs  0.0% | LIVE+PROFILE: inc   +10509 worst  -13417 maxloss  -9025 below 32.1% half->fs  0.0%
  NY-OFI    12M LIVE: n  714 inc  +216750 worst  -28480 maxloss  -9640 below 40.5% half->fs  0.0% | LIVE+PROFILE: inc   +75208 worst  -26000 maxloss  -9640 below 39.7% half->fs  0.0%
  NY-OFI    13W LIVE: n  128 inc   -32990 worst  -19480 maxloss  -9640 below 55.2% half->fs  0.0% | LIVE+PROFILE: inc   -59586 worst  -24160 maxloss  -9640 below 50.0% half->fs  0.0%
  NY-FIB    12M LIVE: n  879 inc  +361002 worst  -19240 maxloss  -9620 below 53.2% half->fs  0.0% | LIVE+PROFILE: inc  +413553 worst  -19240 maxloss  -9620 below 50.0% half->fs  0.0%
  NY-FIB    13W LIVE: n  182 inc   +33898 worst   -9620 maxloss  -9620 below 52.3% half->fs  0.0% | LIVE+PROFILE: inc   +38289 worst   -9620 maxloss  -9620 below 52.4% half->fs  0.0%
  konma04   12M LIVE: n  474 inc   +68914 worst   -9105 maxloss  -3615 below 22.9% half->fs  0.0% | LIVE+PROFILE: inc   +29320 worst   -7230 maxloss  -3615 below 24.6% half->fs  0.0%
  konma04   13W LIVE: n   84 inc   +24404 worst   -4054 maxloss  -3615 below 14.3% half->fs  0.0% | LIVE+PROFILE: inc   +21376 worst   -4118 maxloss  -3615 below 14.3% half->fs  0.0%
  NY-BOLL   12M LIVE: n  245 inc  +157690 worst  -10780 maxloss  -9620 below  9.6% half->fs  0.0% | LIVE+PROFILE: inc  +144538 worst  -10840 maxloss  -9620 below  9.8% half->fs  0.0%
  NY-BOLL   13W LIVE: n   42 inc   +35590 worst   -9620 maxloss  -9620 below 14.3% half->fs  0.0% | LIVE+PROFILE: inc   +35908 worst   -9620 maxloss  -9620 below 14.3% half->fs  0.0%
  NY-EMA    12M LIVE: n  290 inc   +69705 worst  -14520 maxloss  -9630 below 12.4% half->fs  0.0% | LIVE+PROFILE: inc   +42985 worst  -14460 maxloss  -9630 below 12.7% half->fs  0.0%
  NY-EMA    13W LIVE: n   67 inc   +11895 worst  -13020 maxloss  -9630 below 22.7% half->fs  0.0% | LIVE+PROFILE: inc   +10495 worst  -13020 maxloss  -9630 below 15.0% half->fs  0.0%
  konmc01   12M LIVE: n  183 inc  +154007 worst   -9620 maxloss  -9620 below  3.9% half->fs  0.0% | LIVE+PROFILE: inc  +120655 worst   -9620 maxloss  -9620 below  3.2% half->fs  0.0%
  konmc01   13W LIVE: n   40 inc   +12894 worst   -9620 maxloss  -9620 below  4.2% half->fs  0.0% | LIVE+PROFILE: inc    +6953 worst   -9620 maxloss  -9620 below  4.5% half->fs  0.0%
  KO-NK2    12M LIVE: n  177 inc   +76162 worst   -8400 maxloss  -7215 below  4.0% half->fs  0.0% | LIVE+PROFILE: inc   +69710 worst   -8400 maxloss  -7215 below  4.1% half->fs  0.0%
  KO-NK2    13W LIVE: n   44 inc   +19838 worst   -7215 maxloss  -7215 below  0.0% half->fs  0.0% | LIVE+PROFILE: inc   +20028 worst   -7215 maxloss  -7215 below  0.0% half->fs  0.0%
  NP-DELTA  12M LIVE: n  641 inc   +43220 worst  -28920 maxloss  -9640 below 32.5% half->fs  0.0% | LIVE+PROFILE: inc   -66450 worst  -24000 maxloss  -9640 below 30.7% half->fs  0.0%
  NP-DELTA  13W LIVE: n  169 inc   +89100 worst  -28920 maxloss  -9640 below 22.5% half->fs  0.0% | LIVE+PROFILE: inc   +42800 worst  -24000 maxloss  -9640 below 24.3% half->fs  0.0%
  NP-DOW    12M LIVE: n  287 inc   +78848 worst  -14460 maxloss  -9630 below 16.1% half->fs  0.0% | LIVE+PROFILE: inc   +77436 worst  -14460 maxloss  -9630 below 16.7% half->fs  0.0%
  NP-DOW    13W LIVE: n   45 inc   +11050 worst  -10845 maxloss  -9630 below 16.7% half->fs  0.0% | LIVE+PROFILE: inc    -4503 worst  -10460 maxloss  -9630 below 20.0% half->fs  0.0%
  NP-BOND   12M LIVE: n  212 inc  +204772 worst  -10768 maxloss  -7700 below 28.4% half->fs  0.0% | LIVE+PROFILE: inc  +206756 worst  -10731 maxloss  -7700 below 28.4% half->fs  0.0%
  NP-BOND   13W LIVE: n   29 inc   +78845 worst   -5140 maxloss  -7700 below 33.3% half->fs  0.0% | LIVE+PROFILE: inc   +80386 worst   -5140 maxloss  -7700 below 33.3% half->fs  0.0%
  KO-NPA04  12M LIVE: n  285 inc    +6525 worst   -4665 maxloss  -3030 below 11.9% half->fs  0.0% | LIVE+PROFILE: inc   +20300 worst   -4650 maxloss  -3030 below 14.3% half->fs  0.0%
  KO-NPA04  13W LIVE: n   70 inc    +5895 worst   -4665 maxloss  -3030 below 23.8% half->fs  0.0% | LIVE+PROFILE: inc    +5040 worst   -4440 maxloss  -3030 below 23.8% half->fs  0.0%

READING: added over the live stack the generic profile improves the WORST DAY on konma04 (-9.1k -> -7.2k at 12M), NP-DELTA (-28.9k -> -24.0k) and NY-OFI at 12M (-28.5k -> -26.0k; 13 weeks worse: -19.5k -> -24.2k), leaves it unchanged (within 0.1k) on 7 books (NY-FIB, NY-BOLL, NY-EMA, konmc01, KO-NK2, NP-BOND, NP-DOW 12M) and makes it slightly worse on NY-NODE (-13.9k -> -15.4k). Days below half of the day's peak move by 1 to 5 points either way (better on NY-FIB, NY-EMA 13W, NY-OFI; worse on NY-NODE, KO-NPA04). Largest loss: unchanged on every book (the stop and the cap fix it). Income falls on 8 of 12 books (NY-NODE 142k -> 28k, NY-OFI 217k -> 75k, NP-DELTA 43k -> -66k, konma04 69k -> 29k, NY-EMA 70k -> 43k, konmc01 154k -> 121k) and rises on NY-FIB (+361k -> +414k), KO-NPA04 and NP-BOND. THE GENERIC PROFILE ON TOP OF THE LIVE KEYS IS NOT AN IMPROVEMENT ON THE FOUR NUMBERS FOR MOST BOOKS: the live manager already does what the partials and stops of the profile do; the extra the profile adds is the proof-of-life cut and (on NY-OFI, NP-DELTA, konma04) the cut of the worst opens.

## 2. WHICH PIECE CAUSES WHAT, AND THE VARIANT THAT KEEPS THE WORST DAY AT OR BELOW LIVE (per book: variants of the profile ADDED TO THE LIVE STACK; the 'keep' test = worst day (12M and 13 weeks) no worse than LIVE and days below half within 1 point of LIVE; top three by income shown; 'NO VARIANT' where none passes): pieces varied: proof-of-life cut on/off, the two partials on/off, the stop after the first partial (-0.5 R / -0.25 R / entry), the runner trail (none / 0.5 R / 1.0 R). THE PIECE THAT HURTS THE WORST DAY IN THE STANDALONE RUN (10 of 12 books) IS THE ABSENCE OF THE LIVE GUARD AND ENTRY RULES, not a piece of the profile: on top of the live stack the worst day no longer gets worse except NY-NODE. Income is shown, not a gate.
  
  NY-NODE LIVE 12M inc +141898 worst -13933 below 28.8% | 13W inc +20143 worst -13550 below 27.6%
    variant poc True partials True stop-after-p1 +0.00R trail 0.5 R | 12M inc +70523 worst -13417 maxloss -9025 below 29.7% | 13W inc +12680 worst -13417 below 31.0%
    variant poc True partials True stop-after-p1 +0.00R trail None R | 12M inc +56457 worst -13417 maxloss -9025 below 29.7% | 13W inc +8838 worst -13417 below 31.0%
    variant poc True partials True stop-after-p1 +0.00R trail 1.0 R | 12M inc +56457 worst -13417 maxloss -9025 below 29.7% | 13W inc +8838 worst -13417 below 31.0%
  
  NY-OFI LIVE 12M inc +216750 worst -28480 below 40.5% | 13W inc -32990 worst -19480 below 55.2%
    variant poc True partials False stop-after-p1 -0.25R trail None R | 12M inc +242560 worst -23440 maxloss -9640 below 40.1% | 13W inc -24910 worst -19260 below 53.6%
  
  NY-FIB LIVE 12M inc +361002 worst -19240 below 53.2% | 13W inc +33898 worst -9620 below 52.3%
    variant poc True partials False stop-after-p1 -0.25R trail None R | 12M inc +417728 worst -19240 maxloss -9620 below 50.0% | 13W inc +39345 worst -9620 below 52.4%
    variant poc True partials True stop-after-p1 -0.50R trail None R | 12M inc +413553 worst -19240 maxloss -9620 below 50.0% | 13W inc +38289 worst -9620 below 52.4%
    variant poc True partials True stop-after-p1 -0.50R trail 0.5 R | 12M inc +413553 worst -19240 maxloss -9620 below 50.0% | 13W inc +38289 worst -9620 below 52.4%
  
  konma04 LIVE 12M inc +68914 worst -9105 below 22.9% | 13W inc +24404 worst -4054 below 14.3%
    NO VARIANT keeps worst day (12M and 13W) at or below LIVE with days-below-half within 1 point; least-bad worst day: poc True p1 True sa1 -0.25 trail None: 12M worst -7230 inc +29320 below 24.6%
  
  NY-BOLL LIVE 12M inc +157690 worst -10780 below 9.6% | 13W inc +35590 worst -9620 below 14.3%
    variant poc True partials False stop-after-p1 -0.25R trail None R | 12M inc +157690 worst -10780 maxloss -9620 below 9.6% | 13W inc +35590 worst -9620 below 14.3%
    variant poc True partials True stop-after-p1 +0.00R trail None R | 12M inc +137222 worst -9620 maxloss -9620 below 9.6% | 13W inc +39125 worst -9620 below 12.0%
    variant poc True partials True stop-after-p1 +0.00R trail 0.5 R | 12M inc +137222 worst -9620 maxloss -9620 below 9.6% | 13W inc +39125 worst -9620 below 12.0%
  
  NY-EMA LIVE 12M inc +69705 worst -14520 below 12.4% | 13W inc +11895 worst -13020 below 22.7%
    variant poc False partials True stop-after-p1 -0.25R trail None R | 12M inc +55750 worst -14520 maxloss -9630 below 10.1% | 13W inc +10630 worst -13020 below 19.0%
    variant poc False partials True stop-after-p1 -0.25R trail 0.5 R | 12M inc +55750 worst -14520 maxloss -9630 below 10.1% | 13W inc +10630 worst -13020 below 19.0%
    variant poc False partials True stop-after-p1 -0.25R trail 1.0 R | 12M inc +55750 worst -14520 maxloss -9630 below 10.1% | 13W inc +10630 worst -13020 below 19.0%
  
  konmc01 LIVE 12M inc +154007 worst -9620 below 3.9% | 13W inc +12894 worst -9620 below 4.2%
    variant poc True partials False stop-after-p1 -0.25R trail None R | 12M inc +154007 worst -9620 maxloss -9620 below 3.9% | 13W inc +12894 worst -9620 below 4.2%
    variant poc True partials True stop-after-p1 -0.50R trail None R | 12M inc +141573 worst -9620 maxloss -9620 below 3.9% | 13W inc +9553 worst -9620 below 4.2%
    variant poc True partials True stop-after-p1 -0.50R trail 0.5 R | 12M inc +141573 worst -9620 maxloss -9620 below 3.9% | 13W inc +9553 worst -9620 below 4.2%
  
  KO-NK2 LIVE 12M inc +76162 worst -8400 below 4.0% | 13W inc +19838 worst -7215 below 0.0%
    variant poc True partials True stop-after-p1 -0.50R trail None R | 12M inc +83018 worst -8400 maxloss -7215 below 4.6% | 13W inc +21952 worst -7215 below 0.0%
    variant poc True partials True stop-after-p1 -0.50R trail 0.5 R | 12M inc +83018 worst -8400 maxloss -7215 below 4.6% | 13W inc +21952 worst -7215 below 0.0%
    variant poc True partials True stop-after-p1 -0.50R trail 1.0 R | 12M inc +83018 worst -8400 maxloss -7215 below 4.6% | 13W inc +21952 worst -7215 below 0.0%
  
  NP-DELTA LIVE 12M inc +43220 worst -28920 below 32.5% | 13W inc +89100 worst -28920 below 22.5%
    variant poc True partials False stop-after-p1 -0.25R trail None R | 12M inc +19360 worst -24000 maxloss -9640 below 29.4% | 13W inc +69560 worst -24000 below 23.1%
    variant poc False partials True stop-after-p1 -0.50R trail None R | 12M inc -9315 worst -28920 maxloss -9640 below 33.3% | 13W inc +73785 worst -28920 below 26.3%
    variant poc False partials True stop-after-p1 -0.50R trail 0.5 R | 12M inc -9315 worst -28920 maxloss -9640 below 33.3% | 13W inc +73785 worst -28920 below 26.3%
  
  NP-DOW LIVE 12M inc +78848 worst -14460 below 16.1% | 13W inc +11050 worst -10845 below 16.7%
    variant poc True partials False stop-after-p1 -0.25R trail None R | 12M inc +111012 worst -14460 maxloss -9630 below 16.2% | 13W inc +5594 worst -10845 below 17.6%
    variant poc True partials True stop-after-p1 +0.00R trail 0.5 R | 12M inc +90316 worst -14460 maxloss -9630 below 15.3% | 13W inc +9036 worst -9630 below 19.0%
    variant poc True partials True stop-after-p1 +0.00R trail 1.0 R | 12M inc +86396 worst -14460 maxloss -9630 below 16.0% | 13W inc +8119 worst -9630 below 19.0%
  
  NP-BOND LIVE 12M inc +204772 worst -10768 below 28.4% | 13W inc +78845 worst -5140 below 33.3%
    variant poc True partials True stop-after-p1 -0.50R trail 0.5 R | 12M inc +206756 worst -10731 maxloss -7700 below 28.4% | 13W inc +80386 worst -5140 below 33.3%
    variant poc True partials True stop-after-p1 -0.25R trail 0.5 R | 12M inc +206756 worst -10731 maxloss -7700 below 28.4% | 13W inc +80386 worst -5140 below 33.3%
    variant poc True partials True stop-after-p1 +0.00R trail 0.5 R | 12M inc +206756 worst -10731 maxloss -7700 below 28.4% | 13W inc +80386 worst -5140 below 33.3%
  
  KO-NPA04 LIVE 12M inc +6525 worst -4665 below 11.9% | 13W inc +5895 worst -4665 below 23.8%
    variant poc False partials True stop-after-p1 -0.25R trail None R | 12M inc +18405 worst -4650 maxloss -3030 below 12.0% | 13W inc +8245 worst -4440 below 23.8%
    variant poc False partials True stop-after-p1 -0.25R trail 0.5 R | 12M inc +18405 worst -4650 maxloss -3030 below 12.0% | 13W inc +8245 worst -4440 below 23.8%
    variant poc False partials True stop-after-p1 -0.25R trail 1.0 R | 12M inc +18405 worst -4650 maxloss -3030 below 12.0% | 13W inc +8245 worst -4440 below 23.8%

## 3. ONE LINE PER BOOK (what to put in the manager spec)
NY-NODE: the profile's partials cost income (-50 to -80 percent over 12 months on the live stack) without improving the worst day (-13.9k -> -13.4k at best, 0.5k); the proof-of-life cut alone did not pass the test: KEEP LIVE (the NODE problem is the entries, relay question 23, and the cap).
NY-OFI: proof-of-life cut + stop -0.25 R after the first profit (no extra partials): worst day -28.5k -> -23.4k at 12M, income +243k vs +217k, 13 weeks -19.3k vs -19.5k, days below half 40.1 vs 40.5 percent.
NY-FIB: proof-of-life cut only (60 / 120 s, 0.3 R): income +418k vs +361k, worst day unchanged (-19.2k), days below half 50.0 vs 53.2 percent.
konma04: NO VARIANT keeps the worst day at or below live over both windows (the cut improves 12M (-7.2k vs -9.1k) and is flat over 13 weeks, but days below half rise 1.7 points and income halves): keep live.
NY-BOLL, konmc01, KO-NK2, NP-BOND: no cut was found (paths do not separate) and the partials do nothing for the worst day: keep live (KO-NK2: the cut with partials and stop -0.5 R gives +9 percent income at the same worst day).
NY-EMA: partials with stop -0.25 R, no cut: days below half 12.4 -> 10.1 percent, worst day equal, income -20 percent: marginal.
NP-DELTA: THE GENERIC PROFILE IS NEGATIVE ON INCOME (12M -66k on the live stack, -91k standalone) because its target at +1 T is removed and the runner trails 0.5 R: the variant that does not hurt is the proof-of-life cut ALONE (60 s: best below 0.1 R and open at or below -0.3 R; 120 s: -0.2 R), no partials, no target change: worst day -28.9k -> -24.0k, income +19k (12M) / +70k (13W) against live +43k / +89k, days below half 29.4 vs 32.5 percent. Otherwise 'no profile for NP-DELTA: keep live'.
NP-DOW: proof-of-life cut at 120 s only (-0.3 R): income +111k vs +79k at 12M (13 weeks +5.6k vs +11.1k), worst day unchanged.
KO-NPA04: the two partials with stop -0.25 R, no cut: income +18k vs +6.5k (12M), worst day -4.65k vs -4.67k.
NP-WICK: no path file: MANAGER_PROFILE_NP-WICK.md ('cap = plan; live manager unchanged').
SUMMARY: over the whole NY book the worst-day-keeping variants are small: the proof-of-life cut on NY-OFI, NY-FIB, NP-DELTA, NP-DOW (and the partial-and-stop pair on KO-NPA04, NY-EMA, KO-NK2); the other eight books need nothing the live stack does not already do.
