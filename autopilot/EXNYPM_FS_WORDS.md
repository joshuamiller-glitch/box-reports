EX-NYPM NY FULL-STOP DEFINITION BY EXIT WORD (path tape NOT exact). My path counts a full stop as pts <= -0.9 R on the trade average: it has NO exit words, so it counts ANY exit (stop, time rule, fast cut, bell, other) that closes at -0.9 R or worse. A STOP-WORD exit fills at the stop level (about -R - 0.25 slip): pts <= -R + 0.5 is the 'Stop only' proxy; the rest of the strict count are non-stop exits closing between -0.9 R and the stop level.
12 MONTHS NY AM: entries 3519 | strict any-word 408 | Stop-only proxy 401 | non-stop closes between -0.9R and the stop 7 (1.7% of the any-word count)
12 MONTHS NY PM: entries 1425 | strict any-word 169 | Stop-only proxy 167 | non-stop closes between -0.9R and the stop 2 (1.2% of the any-word count)
LAST 13 WEEKS NY AM: entries 714 | strict any-word 90 | Stop-only proxy 90 | non-stop closes between -0.9R and the stop 0 (0.0% of the any-word count)
LAST 13 WEEKS NY PM: entries 313 | strict any-word 38 | Stop-only proxy 38 | non-stop closes between -0.9R and the stop 0 (0.0% of the any-word count)
NY AM by book (12 months): KO-NK2 any 6 stop-only 4 | NY-BOLL any 12 stop-only 11 | NY-EMA any 18 stop-only 18 | NY-FIB any 155 stop-only 155 | NY-NODE any 47 stop-only 47 | NY-OFI any 113 stop-only 111 | konma04 any 50 stop-only 48 | konmc01 any 7 stop-only 7

RULES ON BOTH DEFINITIONS (window ON, guard ON = live config; worst day / DD vs the AM ladder k at equal income; 12M | 13W | 6W; the guard trigger itself keeps its own best<T/6 flag on both). ANY-WORD = my default (pts <= -0.9 R); STOP-ONLY = pts <= -R + 0.5.
  NM7 Rule A (same-side 30 min after any stop)   ANY-WORD  acting days (12M)  77 | +9.0/+22.4 | +16.3/+29.8 | +24.4/+46.5
  NM7 Rule A (same-side 30 min after any stop)   STOP-ONLY acting days (12M)  76 | +8.9/+21.8 | +16.3/+29.8 | +24.4/+46.5
  NMS1 only-unstopped after the 2nd              ANY-WORD  acting days (12M)  53 | +0.3/+27.5 | +2.0/+11.7 | +10.0/+14.2
  NMS1 only-unstopped after the 2nd              STOP-ONLY acting days (12M)  54 | -0.0/+25.8 | +2.0/+11.7 | +10.0/+14.2
  NMS2 pause 30 after the 3rd                    ANY-WORD  acting days (12M)  39 | -0.7/+19.9 | -11.3/-31.8 | +0.6/+2.2
  NMS2 pause 30 after the 3rd                    STOP-ONLY acting days (12M)  40 | -0.9/+18.9 | -11.3/-31.8 | +0.6/+2.2
  NMS3 half after the 2nd                        ANY-WORD  acting days (12M) 112 | +4.9/+14.6 | +4.1/+2.2 | +5.2/-0.1
  NMS3 half after the 2nd                        STOP-ONLY acting days (12M) 111 | +4.8/+12.2 | +4.1/+2.2 | +5.2/-0.1
# READING
- My path counts ANY exit word that closes at -0.9 R or worse (it has no words). In the path, 98.3% of the NY AM strict stops (12M) are stop-level fills; only 7 of 408 (1.7%) are non-stop closes between -0.9 R and the stop level, 0 of 90 in the last 13 weeks. So the path is essentially a stop-word count and CANNOT show the exact book's extra non-stop closes (EX-GATE: on the Asia cluster 953 any-word vs 777 Stop-only: the 161-176 extra are time exits that close at a large loss; my path's time rules exit at smaller losses, so the path under-represents them). The NY AM extra count in the exact book is NOT measured (EX-GATE can count it from the K10 closes: any-word minus Stop-only by NY AM book).
- Rules on both definitions (path): the differences are within 0.7k on worst day and 1.7k on drawdown (NM7 12M DD +22.4k vs +21.8k; NMS1 +27.5k vs +25.8k; NMS2 and NMS3 +-0.0 to 2.4k); recent windows identical. On the path the any-word / Stop-only choice does not change a verdict; on the exact book it could (more stops arm the rules earlier): ask for NM7 on the relay's any-word form and on the Stop-only form from the same K10 closes.
