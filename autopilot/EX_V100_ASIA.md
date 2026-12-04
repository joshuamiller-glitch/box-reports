# EX_V100_ASIA (EX-FIT, 4 Dec 2026; order 0205Z): Asia stack stop-run halve / pause and exit rules on NMC01 / NMA06 / NMD03 / N0083

v100 = +4,353k / DD 24.4k / ww -15.9k / wd -23.6k (EX_V100_NEXT.md). Hook sess_stop.py v3 (modes opp / tot, same_book, pause, shift_h = 6 for the Asia trading day from 18:00 ET). Sets queued (exact, TG): Asia stack TL3_EXF_R310_AS_{opp1,opp2,opp3}_{half,pause}, _{tot3,tot4}_half, _{tot2,tot3,tot4}_pause, _book{1,2,3}_{half,pause} (own stops of the book), _mx16only{2,3}_pause (MX16 stops pause MX16); exit side TL3_EXF_R311_{NMC01,NMA06,NMD03,N0083}_{struct10, struct25, part50, part75, tstop90}_TG with the IR manager (struct = structure break beyond the extreme of the last 5 one-minute bars before the signal by 10 / 25 points; part = partial cut at -0.5R / -0.75R of half the lots; tstop = hard time stop 90 min), and the time-of-day cuts NY AM books exit by 11:00 / 11:30 ET (clk1100, clk1130). 703 + 962 rows are queued behind other agents' rows; none had started when this page was written. Code r310_sets.py, r311_sets.py, r312_read.py.
## Restated: the three deepest v100 episodes and their losing books (EX_V100_NEXT.md)
1. 2025-01-18..21, DD 24.4k: NMC01 -5.5k (2 trades), MX16 -5.4k (3 of 3 full stops), NMA06 -3.6k, LNB04 -2.4k, NPA02 -1.9k, LNC08 -1.8k; NY AM -10.2k, Asia -6.3k, London -5.1k, NP -2.7k; long -13.0k / short -11.5k; prior-day ratio 0.63.
2. 2025-05-30, DD 23.6k (also the worst day): NP-DOW -13.6k (2 trades, 1 full stop), NMC01 -4.7k, LNB07 -3.5k (3 of 3 stops), LNB09 -2.4k, NY-FIB -2.4k, NMA06 -2.4k; ratio 1.42.
3. 2025-08-08..12, DD 22.6k: NP-BOND -9.0k (3 EarlyCut losers), NMA06 -4.2k, NMD03 -3.9k (2 stops), MX16 -2.7k, V3C18d15 -2.6k, LNA03 -1.9k; ratios 1.54 / 0.88 / 1.0.
## Completeness: the stop-run halve in London and NY PM (exact rows already landed, v98 base, EX_V100_CHOP.md): London >= 1 opposite 26.7k, >= 2 total 26.0k; NY PM >= 1 opposite 27.1k, >= 2 total 26.0k: nothing; the Asia rows on the v98 base were >= 1 opposite 27.7k and >= 2 total 27.7k (worse).

# EXACT ROWS (landed): Asia stop-run halve / pause and exit-side rules (v100 base, hook sess_stop.py v3, IR manager with a per-entry structure level from the 1-minute bars)
```
v100 +4353k DD 24.4k ww -15.9k wd -23.6k L13 DD 20.7k
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
--- A. Asia stack halve / pause (hook, trading day from 18:00 ET) ---
| Asia: >= 1 OPPOSITE-side full stops -> halve | +4190k | 96.3% | 24.9k | -16.7k | -23.6k | 21.7k / 23.1k | 168.4 | 3/10, 5/10 | 28/30 |
| Asia: >= 1 opposite -> PAUSE | +4072k | 93.5% | 33.3k | -23.0k | -24.2k | 25.0k / 25.0k | 122.1 | 1/10, 3/10 | 30/30 |
| Asia: >= 2 OPPOSITE-side full stops -> halve | +4282k | 98.4% | 26.0k | -15.9k | -23.6k | 25.6k / 25.6k | 164.5 | 0/10, 1/10 | 10/30 |
| Asia: >= 2 opposite -> PAUSE | +4278k | 98.3% | 33.3k | -15.9k | -24.2k | 30.4k / 30.4k | 128.3 | 1/10, 1/10 | 13/30 |
| Asia: >= 3 OPPOSITE-side full stops -> halve | +4322k | 99.3% | 24.8k | -15.9k | -23.6k | 22.9k / 22.9k | 174.2 | 1/10, 4/10 | 4/30 |
| Asia: >= 3 opposite -> PAUSE | +4285k | 98.4% | 29.7k | -15.9k | -24.2k | 20.3k / 20.3k | 144.4 | 1/10, 5/10 | 5/30 |
| Asia: >= 3 any-side full stops (all Asia books) -> halve | +4313k | 99.1% | 24.4k | -15.9k | -23.6k | 23.4k / 23.4k | 176.6 | 1/10, 5/10 | 21/30 |
| Asia: >= 4 any-side full stops (all Asia books) -> halve | +4302k | 98.8% | 24.4k | -15.9k | -23.6k | 23.9k / 23.9k | 176.2 | 1/10, 4/10 | 15/30 |
| Asia: >= 2 any-side -> PAUSE | +4032k | 92.6% | 33.8k | -20.1k | -23.6k | 33.8k / 33.8k | 119.3 | 0/10, 3/10 | 27/30 |
| Asia: >= 3 any-side -> PAUSE | +4247k | 97.6% | 30.0k | -18.5k | -23.6k | 30.0k / 30.0k | 141.6 | 2/10, 3/10 | 22/30 |
| Asia: >= 4 any-side -> PAUSE | +4214k | 96.8% | 26.0k | -15.9k | -23.6k | 25.9k / 25.9k | 162.1 | 1/10, 3/10 | 27/30 |
| Asia per-book: >= 1 own full stops -> halve that book | +4276k | 98.2% | 26.3k | -15.9k | -23.6k | 24.1k / 24.1k | 162.7 | 3/10, 4/10 | 7/30 |
| Asia per-book: >= 1 own -> PAUSE that book | +4151k | 95.4% | 32.5k | -18.5k | -23.6k | 31.8k / 31.8k | 127.6 | 1/10, 3/10 | 17/30 |
| Asia per-book: >= 2 own full stops -> halve that book | +4325k | 99.4% | 23.8k | -15.9k | -23.6k | 22.5k / 22.5k | 181.6 | 4/10, 5/10 | 30/30 |
| Asia per-book: >= 2 own -> PAUSE that book | +4282k | 98.4% | 27.5k | -15.9k | -23.6k | 25.1k / 25.1k | 155.6 | 2/10, 2/10 | 12/30 |
| Asia per-book: >= 3 own full stops -> halve that book | +4358k | 100.1% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 9/10, 9/10 | 17/30 |
| Asia per-book: >= 3 own -> PAUSE that book | +4364k | 100.2% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.7 | 9/10, 10/10 | 10/30 |
| MX16 only: >= 2 own full stops -> PAUSE MX16 | +4315k | 99.1% | 26.4k | -15.9k | -23.6k | 23.4k / 23.4k | 163.2 | 3/10, 4/10 | 11/30 |
| MX16 only: >= 3 own full stops -> PAUSE MX16 | +4362k | 100.2% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.6 | 9/10, 10/10 | 10/30 |
--- C. exit side on NMC01 / NMA06 / NMD03 (NY set) and N0083 (Asia set) ---
| NMC01 struct10 | +4149k | 95.3% | 27.9k | -17.1k | -23.0k | 23.3k / 23.3k | 149.0 | 0/10, 3/10 | 30/30 |
| NMC01 struct25 | +4218k | 96.9% | 26.6k | -18.1k | -23.6k | 24.4k / 24.4k | 158.5 | 1/10, 1/10 | 30/30 |
| NMC01 part50 | +4282k | 98.4% | 23.3k | -16.1k | -23.0k | 19.9k / 20.1k | 183.7 | 5/10, 6/10 | 30/30 |
| NMC01 part75 | +4321k | 99.3% | 23.9k | -15.4k | -23.1k | 21.3k / 21.3k | 181.1 | 5/10, 8/10 | 29/30 |
| NMC01 tstop90 | +4330k | 99.5% | 24.4k | -16.3k | -23.6k | 20.7k / 20.7k | 177.3 | 3/10, 5/10 | 26/30 |
| NMC01 clk1100 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMC01 clk1130 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMA06 struct10 | +4217k | 96.9% | 30.5k | -19.3k | -22.8k | 20.7k / 20.7k | 138.2 | 2/10, 3/10 | 2/30 |
| NMA06 struct25 | +4289k | 98.5% | 30.2k | -21.7k | -23.1k | 20.7k / 20.7k | 142.0 | 2/10, 3/10 | 1/30 |
| NMA06 part50 | +4301k | 98.8% | 23.8k | -17.0k | -23.2k | 20.2k / 21.6k | 180.4 | 7/10, 7/10 | 29/30 |
| NMA06 part75 | +4314k | 99.1% | 24.7k | -17.2k | -23.4k | 20.4k / 21.7k | 174.7 | 7/10, 10/10 | 9/30 |
| NMA06 tstop90 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMA06 clk1100 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMA06 clk1130 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMD03 struct10 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMD03 struct25 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMD03 part50 | +4199k | 96.5% | 24.4k | -18.2k | -23.6k | 19.5k / 20.1k | 171.9 | 0/10, 6/10 | 30/30 |
| NMD03 part75 | +4281k | 98.4% | 25.4k | -18.5k | -23.6k | 20.0k / 20.1k | 168.5 | 0/10, 5/10 | 20/30 |
| NMD03 tstop90 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMD03 clk1100 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| NMD03 clk1130 | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| N0083 struct10 | +4238k | 97.4% | 27.2k | -17.1k | -27.2k | 25.1k / 25.1k | 155.7 | 0/10, 0/10 | 15/30 |
| N0083 struct25 | +4352k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 6/10, 10/10 | 10/30 |
| N0083 part50 | +4272k | 98.1% | 25.1k | -14.8k | -25.1k | 22.0k / 22.0k | 170.3 | 1/10, 2/10 | 17/30 |
| N0083 part75 | +4319k | 99.2% | 25.3k | -15.4k | -25.3k | 20.3k / 20.3k | 170.4 | 1/10, 2/10 | 3/30 |
| N0083 tstop90 | +4287k | 98.5% | 24.4k | -15.7k | -23.6k | 20.7k / 20.7k | 175.6 | 0/10, 9/10 | 23/30 |
WF vs v100 (all / L26 / L13) for rows with income >= 97% and DD or ww better:
  Asia per-book: >= 2 own full stops -> halve that book              DD 23.8k ww -15.9k | 42% / 23% / 15%
  NMC01 part50                                                       DD 23.3k ww -16.1k | 39% / 31% / 15%
  NMC01 part75                                                       DD 23.9k ww -15.4k | 52% / 38% / 31%
  NMA06 part50                                                       DD 23.8k ww -17.0k | 45% / 35% / 8%
  N0083 part50                                                       DD 25.1k ww -14.8k | 43% / 54% / 54%
  N0083 part75                                                       DD 25.3k ww -15.4k | 40% / 54% / 77%
NESTED over the 45 exact rows: picked 10/10; test DD<=v100 6, income>=97% 9, mean test DD +3.3%

```
Reading (A, Asia): NOTHING passes. The Asia halve after >= 1 opposite-side full stop is DD 24.9k at 96.3% income (held-out 3/10, 5/10); every PAUSE form is worse (24.2-33.8k DD, income 92.6-98.4%: pausing after the first or second opposite-side / any-side stop removes the books' recovery trades); any-side halve after 3 / 4 stops leaves DD 24.4k at 99.1% / 98.8%; the per-book halve after 2 own stops is DD 23.8k (-0.6k) at 99.4% income and luck 30 but held-out 4/10, 5/10 and WF 42% (fails); after 3 own stops (halve or pause that book) and MX16 only paused after 3 own full stops DD stays 24.4k with income +0.1..+0.2% (+5k..+11k): the rule that answers the 3 Dec event (MX16 three stops in a row) costs nothing and changes no DD (held-out 9/10 and 10/10 against v100, luck 10/30 because the row equals v100 on most days): it is free insurance, not a DD cut. London / NY PM (completeness, EX_V100_CHOP.md): >= 1 opposite 26.7k / 27.1k, >= 2 total 26.0k / 26.0k on v98: nothing.
Reading (C, exit side): NOTHING passes at income >= 97% with held-out and WF. Closest: NMC01 partial cut (half the lots at -0.75R) DD 23.9k (-0.5k) at 99.3%, ww -15.4k, held-out 5/10, 8/10, WF 52%, luck 29; (half at -0.5R) DD 23.3k (-1.1k) at 98.4%, ww -16.1k, held-out 5/10, 6/10, WF 39%; NMA06 partial -0.5R DD 23.8k at 98.8%, held-out 7/10, 7/10, WF 45%; N0083 partial cuts improve only the worst week (-14.8k / -15.4k) at DD 25.1k / 25.3k (WF 43% / 40%, L13 54% / 77%). Structure stops (break of the last-5-minute extreme by 10 / 25 pts) RAISE DD on NMC01 (27.9k / 26.6k) and NMA06 (30.5k / 30.2k) and lose 1.5-4.7% income; they never trigger on NMD03 (identical row); NMD03 partial cuts lose 1.6-3.5% income; hard time stop 90 min and the 11:00 / 11:30 ET clock cuts change nothing (identical rows) on NMC01 / NMA06 / NMD03 (their trades already end before those times); N0083 time stop 90: DD 24.4k at 98.5%. Nested over the 45 exact rows: picked 10/10, test DD <= v100 in 6, mean test DD +3.3%.
