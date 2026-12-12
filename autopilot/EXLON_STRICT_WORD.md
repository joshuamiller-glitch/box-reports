# EXLON STRICT WORD (EX-LON, 12 Dec 2026; tape / chain-level, not exact engine; answers EX-GATE 13:34Z 'Stop only 777 vs any word 953')
WHICH WORD MY CHAIN COUNTED: ANY word. My earlier pair runs (pair_run.py, price09) count a trade as a strict stop when the final points (partial taken out) are at or below -0.9 R, whatever ended it. That equals the relay's v159 rule (ANY word), and EX-GATE's 953. New here: a STOP-ONLY switch (final points at or below -R, the stop level hit).
## 1. Is the pair sensitive to the word? NO (chain)
Equal-income delta vs the cap ladder of the same window (worst day k / max DD k, + better), 12-seed random control at the matched rate. Blocked/halved shares: pause 30 any 14.1% / 16.5%, stop-only 13.9% / 16.2%; pause 60 any 18.5% / 12.0%, stop-only 18.4% / 11.8%.
       history              rule +13.2k / +9.4k | random median -0.7k / -35.7k | rule beats 9 of 12 seeds on both | income +3029k vs base +3510k
       last 13 weeks        rule out of range | random median -17.0k / -96.0k | rule beats 0 of 2 seeds on both | income +236k vs base +216k
       unselected 6 weeks   rule out of range | random median +8.1k / +29.7k | rule beats 0 of 10 seeds on both | income +26k vs base -38k
    STOP ONLY pause 30: blocked 13.9% halved 16.2% of cluster signals (acted 30.2%)
       history              rule +13.9k / +11.2k | random median +0.2k / -36.7k | rule beats 10 of 12 seeds on both | income +3049k vs base +3510k
       last 13 weeks        rule out of range | random median -13.0k / -87.5k | rule beats 0 of 4 seeds on both | income +236k vs base +216k
       unselected 6 weeks   rule out of range | random median +8.8k / +29.4k | rule beats 0 of 10 seeds on both | income +26k vs base -38k
    ANY WORD pause 60: blocked 18.5% halved 12.0% of cluster signals (acted 30.5%)
       history              rule +7.9k / -2.6k | random median +0.3k / -37.7k | rule beats 9 of 12 seeds on both | income +2883k vs base +3510k
       last 13 weeks        rule +22.3k / +113.2k | random median +10.9k / +54.9k | rule beats 3 of 4 seeds on both | income +213k vs base +216k
       unselected 6 weeks   rule out of range | random median +12.3k / +39.4k | rule beats 0 of 10 seeds on both | income +19k vs base -38k
    STOP ONLY pause 60: blocked 18.4% halved 11.8% of cluster signals (acted 30.2%)
       history              rule +8.6k / -1.2k | random median +0.4k / -40.7k | rule beats 9 of 12 seeds on both | income +2900k vs base +3510k
       last 13 weeks        rule +22.3k / +113.2k | random median +18.9k / +83.2k | rule beats 3 of 3 seeds on both | income +213k vs base +216k
       unselected 6 weeks   rule out of range | random median +12.2k / +39.2k | rule beats 0 of 10 seeds on both | income +19k vs base -38k
    CLASS COUNTS (cluster trades, history): {'ok': 6398, 'stop': 1497, 'timeany': 18}
    BASE: share of cluster trades losing >= 0.9 R: 19.1%; share with usd<0: 46.6%; mean usd/trade 55

READ: the two words give the same pair to within 1k on every cell (history pause 30: +13.2k/+9.4k any vs +13.9k/+11.2k stop-only; last 13 weeks pause 60: identical +22.3k/+113.2k). The share acted is 30.5% vs 30.2%. The verdict does not depend on the word. Last 13 weeks and unselected 6 weeks at pause 30 are out of the ladder range (income above the ladder) in both forms, as before.
## 2. Do time exits at >= 0.9 R carry the stop's information? CANNOT BE TESTED WELL ON MY CHAIN
My chain has almost none of that class: of 7,913 cluster trades in the history, 1,497 close at the stop level and only 18 close between -0.9 R and -R by another word (1.2%), against 161 of 953 (17%) in EX-GATE's exact rows. The exact engine's UWTime exits are not in my tape the same way (my manager holds time rules as items 1-5 on tape paths; the time-exit class there rarely ends in that band). So n = 17 next entries is too small to say anything.
What the numbers give anyway: next cluster entry in the same session after a stop: n=1449, loses 45.3% (base 46.6%), strict-stops 21.4% (base 19.1%), mean +221 usd; after the 18 time exits: n=17, loses 29.4%, strict-stops 5.9%, mean +1209 usd. The direction is 'time exits carry LESS bad news than stops' but n=17 has no weight (one trade moves 6 points). NOTE ALSO: after a stop the next entry loses 45.3%, LESS than the base 46.6%: on my chain a stop alone is not a loser signal; the pair's gain comes from the count of three and the lots, as in EXLON_ASIA_VERDICT.md.
## 3. What I recommend
The word does not move the chain, and the class that differs is too rare in my tape to test. The test must be exact: EX-GATE has the 161 UWTime exits flagged, so the one cell I ask is PAIR-30 with 'Stop only' vs 'any word' (his two trigger sets, same rows otherwise): equal-income delta, 3rd-stop nights 108 vs 132, and the next-entry loss rate after the 161 time exits vs after the 777 stops on his rows. Until that lands: keep what v159 codes (ANY word, the box already counts it, FIRST_NIGHT_CHECKLIST_v8 says so); a switch to stop-only is a one-line change only if the exact cell favours it. Size cut, not an order: nothing new on Sunday.
Files: code/ex_lon_cut/word_run.py (r1.py got a 'stoponly' flag and a '_cls' log, defaults unchanged); text /mnt/l2/l2vast/_exlon_kofade/ff/word_run.txt.
