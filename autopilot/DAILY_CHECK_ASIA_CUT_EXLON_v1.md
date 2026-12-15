# Daily check of the Asia early-cut pack on live trades (EX-LON v1)

Template: DAILY_FORWARD_CHECK_EXGATE_v1. Pack: AS_cut3_h300s (shipped lines.json / lines_vote.json) and, as an option, the rate-targeted lines (lines_rate_targeted.json, FORWARD_TEST_ASIA_CUT_EXLON_v4.md). Research only; the first never-seen Asia trades are live trades from 2026-12-10.

## What the live fires file must hold (one row per fire, once per trade per dial)
trade id (book, entry time), session = Asia, dial LOW / MEDIUM / HIGH, fire second since entry (first second where the vote is above both member lines for 5 seconds in a row), lots sold at the fire, price at the fire. Plus the public trades log for exits: exit time, exit reason, points per lot, best / worst points. The denominator is ALL Asia trades entered in the day, whether or not they fire.

## Each day compute (per dial, for the shipped lines AND for the rate-targeted lines if the relay logs them)
1. n = Asia trades entered that day.
2. Cuts per 100 = trades that fired at the dial / n x 100. Read the 5-day rolling figure; a single day is noise (one standard deviation of a 55 per 100 rate on 15 trades is about 13 points).
3. Right = share of fired trades that end at or below the cut price (exit counted, EX-GATE cut_right). Needs the trade to be closed.
4. Target touched = fired trades that later reached the target / target trades of the day.
5. Median fire second and share of full-stop trades cut before the stop by minute 1 / 2 / 5 / 10 (full stops = trades that exit by the stop).
6. v1b-type sets, if the relay runs them: the same table with the v1b lines; the finding is that they idle (0-3 per 100 in Nov weeks).

## Reference values to compare with (all Asia trades as denominator)
| dial | training rate, out-of-fold (manifest, scored trades) | out-of-fold on all trades since July | final-fit replay since 07-01 (all trades) | final-fit replay last 60 days | on the 310 trades never in training | rate-targeted lines |
|---|---|---|---|---|---|---|
| LOW | 33.7 | 38.4 | 55.1 | 62.9 | 67.1 | 12 / 8 / 4 per 100 by construction |
| MEDIUM | 17.5 | 21.6 | 28.7 | 33.4 | 38.7 | |
| HIGH | 6.0 | 8.1 | 13.7 | 19.5 | 18.7 | |
Right at LOW: 0.70 (labelled fires, replay); MEDIUM 0.86; HIGH 0.94. Median fire second: LOW about 120-300 s. Full stops cut before the stop by minute 10: LOW about 40 %.

## Reading the first weeks
- If the live LOW rate runs near 55-63 per 100: the replay was right, the manifest's 33.7 was an out-of-fold artefact of the labelled seconds; the dial is looser than the training figures; choose between the shipped LOW and the rate-targeted lines (12 / 8 / 4 per 100).
- If it runs near 34-38: the out-of-fold figure was right and the replay overstates (the replay covers seconds the out-of-fold set leaves out).
- Flags: 5-day LOW rate above 70 or below 25; right under 0.60 over 40 or more fires; target touched above 2 per 100 trades.
- Rate-targeted lines: if used, read the achieved cuts per 100 against 12 / 8 / 4 over at least 5 days (about 75 Asia trades a week gives 9 / 6 / 3 fires, so give it two weeks before judging).

## Worked layout (fill per day)
| date | Asia trades | fired LOW | LOW per 100 | right | fired MEDIUM | MEDIUM per 100 | fired HIGH | HIGH per 100 | target touched |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-10 | | | | | | | | | |
(5-day rolling row under each week.)
