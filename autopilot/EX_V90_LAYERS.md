# EX_V90_LAYERS (EX-FIT, 3 Dec 2026; order of 16:20Z; research only)

Method and label: the four sessions are independent exact engine runs, so a rule that crosses sessions cannot be run inside the engine; it is a REPLAY on the exact size-neutral (fills AND target) v90 trade list (17,034 trades, TG x1: Asia AS84_F2 + London d1 + NY AM v88b + NY PM), taken in entry order, each candidate entry blocked (weight 0) or halved (weight 0.5, net x 0.5) by the state of the trades already taken and exited earlier the same trading day (18:00 ET roll). Blocking a trade does not feed back into the engine's own layers (sizer, stack stops, governor) of that session; so the numbers are a replay, not an engine run. v90 TG x1 = +4,034k / DD 29.9k / ww -21.4k / wd -24.7k / L26 DD 29.9k / L13 DD 14.2k / score 135.1. Thresholds in dollars at x1 (lots-scaled: x k at scale k); N is a count.
| rule | threshold | mode | income (% of v90) | DD | ww | L13 DD | score |
|---|---|---|---|---|---|---|---|
| (1) whole-book day stop: no new entries after the day's booked loss >= T | 8k | block | 89.9% | 34.1k | -26.0k | 20.4k | 106.3 |
| | 12k | block | 96.9% | 31.7k | -22.3k | 28.4k | 123.5 |
| | 12k | half | 99.1% | 29.7k | -21.4k | 14.2k | 134.7 |
| | 16k | block | 98.1% | 29.7k | -21.4k | 20.0k | 133.4 |
| | 20k | block | 99.7% | 29.7k | -21.4k | 14.2k | 135.6 |
| (2) N full stops in OTHER sessions earlier today: block / halve | N = 3 | halve | 81.1% | 28.8k | -20.4k | 13.9k | 113.4 |
| | N = 4 | halve | 85.5% | 28.4k | -21.6k | 13.8k | 121.6 |
| | N = 6 | halve | 91.6% | 28.9k | -21.4k | 13.5k | 127.8 |
| | N = 8 | halve | 96.9% | 28.4k | -21.4k | 14.1k | 137.7 |
| | N = 8 | block | 93.9% | 31.8k | -21.4k | 19.3k | 119.0 |
| | N = 3 | block | 62.2% | 39.2k | -24.1k | 26.1k | 64.0 |
| (3) same-side crowding: >= N same-side full stops today and no opposite entry since: block / halve | N = 2 | block | 85.1% | 41.7k | -25.4k | 17.9k | 82.3 |
| | N = 2 | halve | 93.2% | 31.5k | -23.4k | 16.6k | 119.5 |
| | N = 4 | halve | 96.9% | 35.0k | -21.4k | 16.6k | 111.7 |
READ: no layer rule lowers the whole-book DD by more than 1.5k at income >= 97%: the best rows are N = 8 stops halve (+3,910k = 96.9% / DD 28.4k / score 137.7: plain held-out DD <= v90 in 10/10 splits, score > v90 in 6/10) and the day stop at 12k halve (+3,997k / DD 29.7k): both sit inside the noise of v90's own episodes. Blocking (weight 0) makes DD WORSE in almost every cell (the blocked trades are on average winners in a book whose DD comes from the entries that DO stop out); crowding rules (3) raise DD to 31.5k-41.7k. NESTED over rule x threshold x mode (candidates 3 rules x 4 thresholds x block / half, picked on 3 training blocks by score with income >= 97% and DD below the training base, read on the 2 test blocks): the picks are unstable (nstops 10 block / half 3 + 3, daystop 16k half 2, others 2) and on the splits with a training pick the test DD is at or below v90 in 4 of 10 splits, mean test DD +5.0%: FAILS. Ladder x2 / x3 / x5 of the best rule: not run (the nested test fails). 
(4) MX16 range-day filter on Asia: NOT run here. It needs EX-NYPM's day-type definition (trend day vs range day) on a basis known BEFORE the Asia entry (the day-type proxies I have use the whole day's range and are not causal). Requested via MORNING.md.
VERDICT: whole-book layer rules do not lower v90's DD; its coincident multi-session stop days are not cut by 'after N stops' or 'after booked loss' rules (the days are bad from the first entries, when the booked state is still flat).
