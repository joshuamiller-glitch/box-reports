# EX_V97_NEXT (EX-FIT, 4 Dec 2026): entry-state anatomy and skip / size rules for NP-DOW, MX16, NP-BOND on v97

v97 = v96 + keys (V3B16 key, NPA02 key): +4,365k / DD 27.9k / ww -17.2k / wd -25.5k. Trades from the exact TG sets (TL3_EXF_R182_AS_B16_EXG_TG, TL3_EXS_SN1_LO_TG, TL3_EXF_R90_NY_f2d16n0_SN_TG, TL3_EXF_R182_NP_NPA02_EXG_TG). LABEL: the rule rows are closed-trade REPLAYS (skip = weight 0, half = weight 0.5 on the trade's exact net; stack caps / halts / other books are not re-run), prior-day range / gap come from the traded prices only (all books' entry and exit prices per day), prior-day range is relative to the 20-day median of the same series; 132 rule variants were screened (so the best rows carry selection). 'BAD' = the worst 15% of the book's trades by net (net < 0): for NP-DOW the full stops / screens cuts, for MX16 the full stops, for NP-BOND the EarlyCut exits (NP-BOND has no losing 'Stop'). Code code/ex_fit/r210_next.py, r211_rules.py.
## 1. Anatomy of the BAD trades at entry
```
BAD = the worst 15% of the book's trades by net (all with net < 0): DOW = full stops / screens cuts, MX16 = full stops + cutat, BOND = EarlyCut

NP NP-DOW: 1123 trades, BAD 169 (net <= -3207 $), bad loss -884k, rest +1291k; bad exit names: {'Stop': 135, 'ExAlgoAll_screens': 21, 'UWTime': 12}
  entry minute ET                      BAD    798.11 | others    812.17
  prior-day range / 20d median         BAD      1.11 | others      1.14
  overnight gap pts                    BAD     17.57 | others     -0.74
  with the gap (+1) mean               BAD     -0.01 | others     -0.05
  with prior-day direction mean        BAD     -0.16 | others     -0.04
  book day P&L before entry $          BAD    595.13 | others    314.19
  book full stops before today         BAD      0.09 | others      0.08
  whole-book day P&L before entry $    BAD   7555.39 | others   5342.61
  BAD rate: long 16% short 15% | by whole-book day P&L before entry <0: 11% vs >=0: 17% | by book day P&L before entry <0: 15% vs >=0: 15%
  BAD rate by prior-day range quartile ['15%', '19%', '16%', '11%']
  BAD rate by entry time quartile      ['17%', '15%', '19%', '8%']
  BAD rate by gap quartile             ['14%', '12%', '16%', '18%']
  withgap: with-gap trades BAD 16% (n=534) vs against 14% (n=581)

AS MX16: 1154 trades, BAD 217 (net <= -1815 $), bad loss -518k, rest +909k; bad exit names: {'Stop': 202, 'ExAlgoAll_cutat': 9, 'UWTime': 6}
  entry minute ET                      BAD   1111.64 | others   1071.67
  prior-day range / 20d median         BAD      1.26 | others      1.22
  overnight gap pts                    BAD    -17.19 | others    -10.09
  with the gap (+1) mean               BAD      0.18 | others      0.13
  with prior-day direction mean        BAD      0.06 | others      0.02
  book day P&L before entry $          BAD     80.21 | others   -424.15
  book full stops before today         BAD      0.50 | others      0.44
  whole-book day P&L before entry $    BAD    553.41 | others    -89.44
  BAD rate: long 18% short 19% | by whole-book day P&L before entry <0: 19% vs >=0: 19% | by book day P&L before entry <0: 18% vs >=0: 19%
  BAD rate by prior-day range quartile ['22%', '16%', '18%', '20%']
  BAD rate by entry time quartile      ['16%', '20%', '20%', '20%']
  BAD rate by gap quartile             ['23%', '15%', '16%', '21%']
  withgap: with-gap trades BAD 19% (n=655) vs against 18% (n=494)

NP NP-BOND: 802 trades, BAD 121 (net <= -2388 $), bad loss -551k, rest +843k; bad exit names: {'EarlyCut': 107, 'UWTime': 13, 'ExAlgoAll_cutat': 1}
  entry minute ET                      BAD    784.36 | others    833.95
  prior-day range / 20d median         BAD      1.17 | others      1.13
  overnight gap pts                    BAD     -9.21 | others      4.96
  with the gap (+1) mean               BAD      0.13 | others     -0.03
  with prior-day direction mean        BAD     -0.09 | others     -0.02
  book day P&L before entry $          BAD    466.89 | others    691.15
  book full stops before today         BAD      0.00 | others      0.00
  whole-book day P&L before entry $    BAD   6898.24 | others   6532.35
  BAD rate: long 15% short 16% | by whole-book day P&L before entry <0: 16% vs >=0: 15% | by book day P&L before entry <0: 14% vs >=0: 15%
  BAD rate by prior-day range quartile ['12%', '18%', '13%', '16%']
  BAD rate by entry time quartile      ['22%', '24%', '11%', '3%']
  BAD rate by gap quartile             ['18%', '16%', '14%', '13%']
  withgap: with-gap trades BAD 17% (n=396) vs against 13% (n=400)

```
Reading: the BAD trades are NOT predictable from the day state: BAD rates are flat across prior-day range, gap, side and same-day P&L (NP-DOW 15-16% with / without book P&L; MX16 18-19% everywhere). The structure is mild and book-specific: (a) NP-BOND: the BAD rate falls from 22-24% for entries before about 13:35 ET to 11% (13:35-15:00) and 3% for entries after about 15:00 ET (the EarlyCut losers are early entries; late entries are cheap winners); (b) NP-DOW: BAD 8% for entries after 14:30 ET vs 15-19% before, BAD 11% when the whole-book day P&L before entry is < 0 vs 17% when >= 0 (the books lose when everyone else is already up), BAD 15-19% after a low prior-day range (<= 0.75 of the 20d median) vs 11% after the top quartile; (c) MX16: BAD 23% / 21% for the extreme gap quartiles vs 15-16% in the middle, 22% and 20% for the lowest and highest prior-day range quartiles, with-gap entries 19% vs 18%: nothing usable; the full stops of MX16 are a 41% base rate (476 of 1,154) with no state edge. Prior stops of the book the same day do NOT raise the next entry's BAD rate except NP-DOW after 2 stops (33%, small n).
## 2. Entry-side rules, size-by-state, per-book skip after a stop (132 variants; replay on v97; only rows with DD below v97 at income >= 97%)
```
v97 base: +4365k DD 27.9k ww -17.2k wd -25.5k
| book | rule | thr | action | affected | income | %% v97 | DD | ww | wd | held-out s/d | luck | WF all/L26/L13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NP-DOW | prng_lo | 0.25 | half | 279 | +4331k | 99.2% | 26.0k | -17.2k | -25.5k | 10/10, 10/10 | 30/30 | 76% / 65% / 92% |
| NP-DOW | allday_neg | 5000 | half | 167 | +4322k | 99.0% | 26.0k | -18.0k | -25.5k | 9/10, 10/10 | 30/30 | 66% / 62% / 77% |
| NP-DOW | allday_neg | 10000 | half | 61 | +4355k | 99.8% | 27.1k | -17.2k | -25.5k | 7/10, 10/10 | 30/30 | 57% / 58% / 77% |
| NP-DOW | withgap | 1 | half | 534 | +4297k | 98.4% | 27.1k | -19.1k | -25.5k | 7/10, 10/10 | 30/30 | 60% / 77% / 85% |
| NP-BOND | time_ge | 900 | skip | 200 | +4361k | 99.9% | 27.1k | -17.6k | -24.8k | 8/10, 10/10 | 30/30 | 66% / 77% / 100% |
| NP-BOND | time_ge | 840 | half | 334 | +4346k | 99.6% | 27.3k | -17.4k | -24.8k | 8/10, 10/10 | 30/30 | 46% / 58% / 77% |
| NP-BOND | time_ge | 870 | half | 264 | +4358k | 99.8% | 27.3k | -17.4k | -24.8k | 8/10, 10/10 | 30/30 | 60% / 62% / 85% |
| NP-BOND | time_ge | 900 | half | 200 | +4363k | 100.0% | 27.3k | -17.4k | -24.8k | 8/10, 10/10 | 30/30 | 66% / 77% / 100% |
| NP-BOND | prng_lo | 0.25 | half | 203 | +4317k | 98.9% | 27.3k | -18.4k | -25.5k | 5/10, 7/10 | 30/30 | 42% / 50% / 62% |
| NP-BOND | allday_neg | 10000 | half | 48 | +4357k | 99.8% | 27.3k | -17.2k | -24.8k | 8/10, 8/10 | 30/30 | 46% / 62% / 100% |
| NP-DOW | prng_lo | 0.25 | skip | 279 | +4298k | 98.5% | 27.4k | -17.7k | -25.5k | 7/10, 8/10 | 30/30 | 58% / 62% / 85% |
| MX16 | withgap | 1 | half | 655 | +4248k | 97.3% | 27.7k | -18.9k | -24.8k | 7/10, 10/10 | 30/30 | 51% / 85% / 85% |
| NP-BOND | allday_neg | 5000 | half | 121 | +4329k | 99.2% | 27.7k | -19.8k | -24.8k | 7/10, 7/10 | 29/30 | 43% / 54% / 85% |
| NP-DOW | prng_lo | 0.1 | skip | 114 | +4321k | 99.0% | 27.7k | -17.2k | -25.5k | 7/10, 10/10 | 30/30 | 54% / 15% / 8% |
| NP-DOW | prng_lo | 0.1 | half | 114 | +4343k | 99.5% | 27.7k | -17.2k | -25.5k | 7/10, 10/10 | 29/30 | 54% / 15% / 8% |
| MX16 | prng_lo | 0.1 | skip | 115 | +4299k | 98.5% | 27.7k | -17.0k | -25.5k | 5/10, 10/10 | 30/30 | 37% / 19% / 23% |
| MX16 | prng_lo | 0.1 | half | 115 | +4332k | 99.2% | 27.7k | -17.1k | -25.5k | 5/10, 10/10 | 30/30 | 37% / 19% / 23% |
| NP-BOND | prng_lo | 0.1 | half | 81 | +4337k | 99.3% | 27.7k | -18.4k | -25.5k | 3/10, 7/10 | 30/30 | 27% / 8% / 8% |
| NP-BOND | withgap | 1 | half | 396 | +4325k | 99.1% | 27.7k | -18.1k | -25.5k | 5/10, 8/10 | 30/30 | 42% / 27% / 23% |
| NP-BOND | time_lt | 810 | half | 382 | +4252k | 97.4% | 27.7k | -21.4k | -24.8k | 1/10, 8/10 | 30/30 | 34% / 31% / 23% |
| NP-BOND | time_lt | 840 | half | 468 | +4238k | 97.1% | 27.7k | -21.4k | -24.8k | 1/10, 8/10 | 30/30 | 31% / 31% / 31% |

21 of 132 rule variants lower DD at income >= 97%
NESTED over 132 variants: picked 10/10; test DD<=v97 6, income>=97% 7, mean test DD +0.7%
[('NP-DOW', 'prng_lo', 0.25, 'skip'), ('NP-DOW', 'gap_ext', 0.2, 'skip'), ('MX16', 'withgap', 1, 'half'), ('NP-DOW', 'time_lt', 780, 'half'), ('NP-DOW', 'time_lt', 810, 'half'), ('MX16', 'gap_ext', 0.2, 'half'), ('NP-DOW', 'prng_lo', 0.25, 'skip'), ('NP-DOW', 'prng_lo', 0.25, 'half'), ('NP-DOW', 'gap_ext', 0.25, 'half'), ('NP-DOW', 'time_lt', 810, 'half')]

```
## 3. What passes (held-out >= 8/10 on both, equal-DD WF >= 58%, shift luck >= 27/30)
```
--- combination of the passing rules (replay) ---
NP-DOW prior-day-range P25 (rel to 20d median) = 0.750 ; P10 0.550
DOW prng_lo .25 half                     +4331k (99.2%) DD 26.0k ww -17.2k wd -25.5k L13 DD 21.9k L26 DD 25.5k score 166.3 | held-out 10/10, 10/10 | luck 30/30 | WF 76% / 65% / 92%
BOND late>=15:00 half                    +4363k (100.0%) DD 27.3k ww -17.4k wd -24.8k L13 DD 21.9k L26 DD 23.6k score 159.7 | held-out 8/10, 10/10 | luck 30/30 | WF 66% / 77% / 100%
both                                     +4329k (99.2%) DD 26.0k ww -17.4k wd -24.8k L13 DD 21.9k L26 DD 23.6k score 166.2 | held-out 10/10, 10/10 | luck 30/30 | WF 76% / 73% / 92%
DOW prng_lo + allday_neg + BOND late     +4292k (98.3%) DD 26.0k ww -18.2k wd -23.6k L13 DD 22.8k L26 DD 23.6k score 164.8 | held-out 10/10, 10/10 | luck 30/30 | WF 66% / 69% / 92%

```
* NP-DOW: HALVE entries when the prior-day range is in its lowest quartile (<= 0.75 x the 20-day median; 279 of 1,123 entries): DD 26.0k (-1.9k, -6.8%) at 99.2% income (-0.8%), ww unchanged -17.2k, held-out 10/10 and 10/10, luck 30/30, WF 76% / 65% / 92%. Skip instead of half: 27.4k, 7/10, 58% (worse). Variant: halve NP-DOW when the whole-book day P&L before entry <= -5,000: DD 26.0k at 99.0%, ww -18.0k (worse), 9/10, 10/10, WF 66%.
* NP-BOND: HALVE (or skip) entries from 15:00 ET (200 of 802): DD 27.3k / 27.1k, income 100.0% / 99.9%, held-out 8/10, 10/10, WF 66% / 77% / 100%: costs nothing.
* BOTH (DOW low-range half + BOND late half): +4,329k (99.2%) / DD 26.0k / ww -17.4k / wd -24.8k / L13 DD 21.9k / L26 DD 23.6k / score 166.2; held-out 10/10, 10/10; luck 30/30; WF 76% / 73% / 92%.
* Fail: every MX16 rule (gap, prior-day range, with / against gap, after-a-stop) fails held-out or WF (with-gap half 27.7k at 97.3% income, held-out 7/10, WF 51%); NP-DOW and NP-BOND skip-after-a-stop rules lower nothing; NP-BOND early-entry skips raise the worst week to -21.4k.
* CAVEATS: replay (not exact); selected from 132 variants (21 lower DD at income >= 97%); NESTED over all 132 variants: picked 10/10 splits, test DD <= v97 in 6, mean test DD +0.7% (the pick inside training scatters across rules: the family does not validate as a selection procedure; the two rules above are the ones that hold individually on every gate). The prior-day-range rule needs a day-state input (prior-day high-low vs the 20-day median of the day range) the live build would have to compute; the BOND rule is a time-of-day rule (no entries / half size from 15:00 ET). Next step if wanted: exact engine re-run of the two rules as set-level entry filters (the entry events can be thinned / halved in the event file: DOW lots 6 -> 3 on the low-range days, BOND lots 4 -> 2 from 15:00).
