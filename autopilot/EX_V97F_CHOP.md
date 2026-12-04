# EX_V97F_CHOP (EX-FIT, 4 Dec 2026): the limiting v97F episode (2025-01-17..21, chop) worked on intraday state and exits

v97F = +4,347k / DD 26.0k / ww -17.6k / wd -25.8k. Episode 2025-01-17..21: NMC01 -5.5k, MX16 -5.4k, NMA06 -3.6k, NY-FIB -2.6k (NY AM -11.8k; long -13.0k, short -13.0k). In the episode the NY AM entries had the chop signature (VWAP crossings in the last 60 bars up to 7-9, open-to-now directionality -0.4 .. -0.9 but reversing, range so far 0.4-1.0 of the prior-day range, and from the second trade on 1-3 opposite-side / same-session full stops already booked). Code code/ex_fit/r251_intraday.py (features from the 1-minute bars: cumulative-VWAP crossings, range so far, open-to-now directionality; same-session full stops from the trade lists), r252_rules.py (replay), r250_sets.py, r253_sets.py, r254_read.py (exact).
## 1 and 2. Intraday-state size dials and the session-level chop detector (REPLAY on the v97F exact trade lists, label: weight 0.5 / 0 on the trade's net; 174 variants over NMC01, NMA06, NY-FIB, the three together, all NY AM books and the NP books)
```
v97F base +4347k DD 26.0k ww -17.6k
23 of 174 variants lower DD at income >= 97%; gates (held-out s/d, luck, WF all/L26/L13):
NY NMC01+NMA06+NY-FIB | session full stops so far >= 2 | half | n 335 | +4322k (99.4%) | DD 24.8k | ww -15.8k | 9/10, 10/10 | luck 30 | WF 60/50/54
all NY AM books | opposite-side full stops by the session >= 1 | half | n 1177 | +4253k (97.8%) | DD 24.8k | ww -16.8k | 10/10, 10/10 | luck 30 | WF 67/65/92
all NY AM books | session full stops so far >= 2 | half | n 776 | +4268k (98.2%) | DD 25.0k | ww -15.8k | 6/10, 9/10 | luck 30 | WF 54/46/69
all NY AM books | session full stops so far >= 3 | skip | n 315 | +4255k (97.9%) | DD 25.4k | ww -18.6k | 5/10, 7/10 | luck 30 | WF 48/35/46
NY NMC01+NMA06+NY-FIB | opposite-side full stops by the session >= 1 | half | n 615 | +4317k (99.3%) | DD 25.5k | ww -16.8k | 10/10, 10/10 | luck 30 | WF 49/27/38
all NY AM books | session full stops so far >= 3 | half | n 315 | +4301k (98.9%) | DD 25.6k | ww -17.6k | 6/10, 9/10 | luck 30 | WF 57/50/77
NMC01 | |open-to-now directionality| <= 0.30 (after 10:00) | skip | n 59 | +4334k (99.7%) | DD 25.8k | ww -17.6k | 4/10, 9/10 | luck 30 | WF 27/12/8
NMC01 | |open-to-now directionality| <= 0.30 (after 10:00) | half | n 59 | +4341k (99.9%) | DD 25.8k | ww -17.6k | 6/10, 10/10 | luck 30 | WF 31/12/8
NMA06 | vwap crossings last 60 bars >= 3 | half | n 311 | +4282k (98.5%) | DD 25.8k | ww -19.4k | 7/10, 10/10 | luck 30 | WF 49/42/54
NY-FIB | range so far / prior-day range >= 1.0 | half | n 256 | +4336k (99.7%) | DD 25.8k | ww -18.0k | 4/10, 10/10 | luck 29 | WF 28/35/23
NY-FIB | opposite-side full stops by the session >= 1 | half | n 401 | +4329k (99.6%) | DD 25.8k | ww -16.8k | 5/10, 10/10 | luck 29 | WF 34/27/38
NY-FIB | session full stops so far >= 2 | skip | n 219 | +4334k (99.7%) | DD 25.8k | ww -16.6k | 4/10, 9/10 | luck 30 | WF 42/54/46
NY-FIB | session full stops so far >= 2 | half | n 219 | +4341k (99.8%) | DD 25.8k | ww -16.8k | 5/10, 9/10 | luck 30 | WF 46/54/46
NY-FIB | session full stops so far >= 3 | skip | n 50 | +4352k (100.1%) | DD 25.8k | ww -17.6k | 5/10, 9/10 | luck 29 | WF 28/12/8
NY-FIB | session full stops so far >= 3 | half | n 50 | +4350k (100.1%) | DD 25.8k | ww -17.6k | 5/10, 10/10 | luck 29 | WF 34/15/15
all NY AM books | |open-to-now directionality| <= 0.30 (after 10:00) | half | n 722 | +4333k (99.7%) | DD 25.8k | ww -19.1k | 6/10, 9/10 | luck 30 | WF 49/62/85
NY NMC01+NMA06+NY-FIB | vwap crossings last 60 bars >= 6 | half | n 578 | +4249k (97.7%) | DD 25.8k | ww -17.6k | 0/10, 7/10 | luck 29 | WF 24/23/31
NY NMC01+NMA06+NY-FIB | |open-to-now directionality| <= 0.30 (after 10:00) | half | n 352 | +4317k (99.3%) | DD 25.8k | ww -18.9k | 3/10, 10/10 | luck 30 | WF 45/54/77
NY NMC01+NMA06+NY-FIB | range so far / prior-day range >= 1.0 | skip | n 331 | +4242k (97.6%) | DD 25.8k | ww -18.8k | 0/10, 10/10 | luck 30 | WF 37/35/23
NY NMC01+NMA06+NY-FIB | range so far / prior-day range >= 1.0 | half | n 331 | +4295k (98.8%) | DD 25.8k | ww -17.9k | 0/10, 10/10 | luck 30 | WF 37/35/23
NY NMC01+NMA06+NY-FIB | session full stops so far >= 3 | skip | n 103 | +4325k (99.5%) | DD 25.8k | ww -17.6k | 6/10, 10/10 | luck 29 | WF 48/42/69
NY NMC01+NMA06+NY-FIB | session full stops so far >= 3 | half | n 103 | +4336k (99.7%) | DD 25.8k | ww -17.6k | 6/10, 10/10 | luck 29 | WF 48/42/69
NP books | |open-to-now directionality| <= 0.30 (after 10:00) | half | n 951 | +4240k (97.5%) | DD 25.8k | ww -19.0k | 6/10, 10/10 | luck 30 | WF 46/54/77
NESTED over 174 variants: picked 10/10; test DD<=v97F 7, income>=97% 10, mean test DD -1.1%
episode trades NY books: opp_full / cross60 / dir at entry:
          bk  side      net  cross60   dir  rng_rel  opp_full  any_full     mn
7034  NY-FIB    -1  1130.32      0.0 -0.61     0.42       0.0       0.0  575.0
7035  NY-FIB    -1  1380.32      0.0 -0.87     0.56       0.0       0.0  579.0
7036  NY-FIB    -1 -4789.68      0.0 -0.65     0.63       0.0       0.0  585.0
7037   NMA04     1 -1194.84      1.0 -0.48     0.66       0.0       0.0  606.0
7038   NMA04    -1 -1189.84      6.0 -0.92     0.68       1.0       1.0  627.0
7039   NMA04     1   515.16      7.0 -0.51     0.68       1.0       2.0  641.0
7049   NMA04    -1   575.16      3.0 -0.37      NaN       0.0       0.0  625.0
7050  NY-FIB    -1   595.16      1.0 -0.33      NaN       0.0       0.0  634.0
7051  NY-FIB    -1  -644.84      1.0 -0.40      NaN       0.0       0.0  647.0
7052   NMC01     1  -759.36      0.0 -0.16      NaN       0.0       0.0  685.0
7063   NMC01     1 -4739.68      1.0 -0.62     0.18       0.0       0.0  574.0
7064   NMA04    -1 -1199.84      3.0 -0.88     0.65       0.0       0.0  580.0
7065  NY-FIB    -1   595.16      3.0 -0.73     0.67       0.0       0.0  582.0
7066   NMA06    -1 -3599.52      3.0 -0.60     0.67       0.0       0.0  583.0
7067  NY-FIB    -1  1700.32      7.0 -0.61     0.76       1.0       3.0  595.0
7068  NY-FIB    -1 -4809.68      7.0 -0.76     1.01       1.0       3.0  616.0
7069   NMA04    -1   490.16      9.0 -0.39     1.01       1.0       3.0  633.0

```
PASSING (held-out >= 8/10 on both, equal-DD WF >= 58%, luck >= 27, income >= 97%), all session-level 'chop detector' forms that count FULL STOPS ALREADY BOOKED BY THE NY AM SESSION:
* **All NY AM books: HALVE the entry when the session has already booked >= 1 full stop on the OPPOSITE side** (1,177 entries): +4,253k (97.8%) / DD 24.8k (-1.2k, -4.6%) / ww -16.8k (+0.8k) / held-out 10/10, 10/10 / luck 30 / WF 67% / 65% / 92%. Cost vs plain: -2.2% income.
* **NMC01 + NMA06 + NY-FIB: halve the entry when the session has already booked >= 2 full stops (any side)** (335 entries): +4,322k (99.4%) / DD 24.8k (-1.2k) / ww -15.8k (+1.8k) / held-out 9/10, 10/10 / luck 30 / WF 60% / 50% / 54%. Cost -0.6% income. (Same rule on all five NY AM books: DD 25.0k, ww -15.8k, held-out 6/10, 9/10, WF 54%: weaker; skip forms are worse.)
* The state-only dials (VWAP crossings >= 3-6, |directionality| <= 0.15-0.30, range so far / prior-day range <= 0.25-0.6 or >= 1.0-1.3) do NOT pass: they lower DD by at most 0.2k (25.8k) with held-out 0-7/10 and WF 24-49%; the worst entries of the episode (NY-FIB 09:45 -4.8k with cross60 = 7 / opp_full = 1, NMC01 -4.7k at 09:34 with cross60 = 1 and no prior stop) are not separated by the price-state features, only the first by the booked-stop count.
* Nested over the 174 variants: picked 10/10, test DD <= v97F in 7/10, income >= 97% in 10/10, mean test DD -1.1% (the selection is unstable: the family cuts about 1.1% on test, the two rules above are the ones that hold on every gate individually).
* **LIVE SPEC / ENGINE STATUS:** these rules need a SESSION-level history across books (full stops booked by ANY NY AM book, side, before the entry, per ET session day). The existing c_gov governor keeps history PER BOOK (s._gH[b.tag]), so the cross-book form cannot be run exactly with it, and its 'half' action is not honoured by these dx books (see below). Spec for a new key: 'session chop stop-run halve': per ET session (NY AM 09:30-12:00), count the full stops (Stop exits with net < 0) booked by the listed books; when the count of OPPOSITE-side full stops >= 1 (or total full stops >= 2 for NMC01 / NMA06 / NY-FIB), new entries of the listed books are sized at 0.5 of their lots (min 1 lot, round half up) until the session ends; no skip. Not yet validated exactly: replay only, the exact version needs the engine hook.
## 3. Exit-side wide key grid for NMC01 / NMA06 / NY-FIB on the v97F base (EXACT: 30 sets TL3_EXF_R250_NY_<book>_<form>_TG: gb [arm, keep] 0.5 / 0.75, 0.5 / 0.9, 0.75 / 0.75, 0.75 / 0.9, 0.3 / 0.5, trail 0.5 / 1.0 and 0.75 / 1.0, cut at 15 / 0.5, 30 / 0.5, 15 / 0.75; existing keys replaced for the form's side, NMA06 starts plain) and the per-book session governor (6 sets TL3_EXF_R253_NY_gov_loss{1,2,3}_{half,skip}_TG: c_gov rule loss_ge k on the five NY AM books)
```
v97F base +4347k DD 26.0k ww -17.6k wd -25.8k L13 DD 21.9k L26 DD 21.9k
| row | income | %v97F | DD | ww | wd | L13 DD |
| NMA06 G75_75 | +4286k | 98.6% | 26.0k | -18.6k | -25.8k | 21.9k |
| NMA06 G75_90 | +4258k | 97.9% | 26.0k | -19.2k | -25.8k | 21.9k |
| NMA06 TR75_10 | +4335k | 99.7% | 26.0k | -17.6k | -25.8k | 21.9k |
| NMA06 C30_50 | +4344k | 99.9% | 26.0k | -17.6k | -25.8k | 21.9k |
| NMA06 C15_75 | +4338k | 99.8% | 26.0k | -17.6k | -25.8k | 21.9k |
| NMA06 G30_50 | +4157k | 95.6% | 26.4k | -19.7k | -25.8k | 20.3k |
| NMA06 G50_90 | +4153k | 95.5% | 27.7k | -20.9k | -25.8k | 21.9k |
| NMA06 G50_75 | +4186k | 96.3% | 28.1k | -19.2k | -25.8k | 21.9k |
| NMA06 C15_50 | +4319k | 99.3% | 32.8k | -23.6k | -25.8k | 21.9k |
| NMA06 TR50_10 | +4282k | 98.5% | 34.4k | -23.3k | -25.8k | 21.9k |
| NMC01 G75_75 | +4288k | 98.6% | 26.0k | -18.3k | -25.8k | 21.9k |
| NMC01 G75_90 | +4294k | 98.8% | 26.0k | -17.9k | -25.8k | 21.9k |
| NMC01 TR50_10 | +4322k | 99.4% | 26.0k | -17.6k | -25.8k | 22.5k |
| NMC01 TR75_10 | +4349k | 100.1% | 26.0k | -17.6k | -25.8k | 22.5k |
| NMC01 C15_50 | +4345k | 99.9% | 26.0k | -17.6k | -22.9k | 21.9k |
| NMC01 C30_50 | +4356k | 100.2% | 26.0k | -17.6k | -25.8k | 21.9k |
| NMC01 C15_75 | +4340k | 99.8% | 26.0k | -17.6k | -25.8k | 21.9k |
| NMC01 G30_50 | +4113k | 94.6% | 28.4k | -19.9k | -25.8k | 21.6k |
| NMC01 G50_90 | +4187k | 96.3% | 30.4k | -18.8k | -25.8k | 21.9k |
| NMC01 G50_75 | +4188k | 96.3% | 31.0k | -18.8k | -25.8k | 21.9k |
| NYFIB C30_50 | +4318k | 99.3% | 25.8k | -18.6k | -25.8k | 20.3k |
| NYFIB C15_75 | +4350k | 100.1% | 26.0k | -17.6k | -25.8k | 21.1k |
| NYFIB G75_75 | +4273k | 98.3% | 30.4k | -19.0k | -25.8k | 21.1k |
| NYFIB G30_50 | +4124k | 94.9% | 30.8k | -17.5k | -25.8k | 19.0k |
| NYFIB G50_75 | +4320k | 99.4% | 31.4k | -22.6k | -25.8k | 20.2k |
| NYFIB G75_90 | +4361k | 100.3% | 31.5k | -19.3k | -25.8k | 23.1k |
| NYFIB G50_90 | +4362k | 100.3% | 31.8k | -19.0k | -25.8k | 20.4k |
| NYFIB C15_50 | +4338k | 99.8% | 32.1k | -19.0k | -25.8k | 23.5k |
| NYFIB TR75_10 | +4284k | 98.6% | 34.8k | -19.0k | -25.8k | 23.4k |
| NYFIB TR50_10 | +4264k | 98.1% | 36.8k | -19.0k | -25.8k | 20.9k |
| gov book losers >= 1 half | +4347k | 100.0% | 26.0k | -17.6k | -25.8k | 21.9k |
| gov book losers >= 1 skip | +4219k | 97.1% | 26.5k | -17.5k | -25.8k | 21.0k |
| gov book losers >= 2 half | +4347k | 100.0% | 26.0k | -17.6k | -25.8k | 21.9k |
| gov book losers >= 2 skip | +4337k | 99.8% | 26.0k | -17.6k | -25.8k | 21.9k |
| gov book losers >= 3 half | +4347k | 100.0% | 26.0k | -17.6k | -25.8k | 21.9k |
| gov book losers >= 3 skip | +4349k | 100.0% | 26.0k | -17.6k | -25.8k | 21.9k |

```
RESULT: NOTHING passes in the exact rows at income >= 97%: DD stays 26.0k in 21 of the 36 rows; the one row that lowers DD, NY-FIB cut 30 min / 0.5R (25.8k, -0.2k), worsens the worst week to -18.6k and has held-out 3/10 (WF 66%); every give-back with arm 0.5 on NMC01 / NMA06 / NY-FIB RAISES DD (27.7k-31.8k) and loses 3.7-4.5% income below 97%; trail forms raise DD to 34-37k on NMA06 / NY-FIB; NMA06 plain is already near its best (G75 forms -1.4% income, ww -18.6k / -19.2k, DD 26.0k). The per-book governor (book losers >= k) is a no-op for 'half' (the action is not honoured by these books: identical rows) and 'skip' at k = 1 costs 2.9% income and raises DD to 26.5k; k = 2 / 3 identical.
## Conclusion
The Jan 2025 chop episode is the one the SESSION-level stop-run halve rule (replay: DD 24.8k, ww -16.8k / -15.8k, held-out 9-10/10, WF 60-67%) can touch; no exit-side key per book and no per-book governor moves it exactly. The next step is the engine hook for a cross-book session stop-run halve (spec above) and its exact row; until then it is a replay result only (selected from 174 variants).

# ADDENDUM (EX-FIT, 4 Dec 2026): EXACT rows of the cross-book session stop-run halve (research hook code/ex_fit/sess_stop.py, no live edit)
Hook: per ET session day, full stops of the counted books = closed positions with exit name 'Stop' and negative P&L; opposite-side form counts stops of the opposite side to the entry being sized, total form any side; when the count reaches n the new entry of the listed books is sized at max(1, floor(lots x 0.5 + 0.5)) (half-up, a 1-lot trade stays 1 lot); it acts in ntz_check, i.e. BEFORE the ER sizer sees the lots (both multiply: 4 -> 2 -> 1 on a weak-sizer entry); counts reset at the ET date change; the count window is the NY AM set only (the Asia / London sets are separate engine runs and cannot be seen: the 'NY AM + Asia / London same ET day' window cannot be run exactly, label). 'Half' IS honoured (lots are cut in the trade list, e.g. 335 vs 332 lots in 2023-09). Sets TL3_EXF_R260_NY_{all,three}_{opp,tot}{n}_TG, ladder TL3_EXF_R262_NY_all_opp1_L{2,3,5}_TG. Code r260_sets.py, r261_read.py.
```
v97F base +4347k DD 26.0k ww -17.6k wd -25.8k L13 DD 21.9k
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| (a) all NY AM books, >= 1 OPPOSITE-side full stop | +4299k | 98.9% | 24.7k | -16.4k | -24.7k | 19.8k / 20.1k | 174.3 | 10/10, 10/10 | 30/30 |
|    all NY AM books, >= 2 opposite | +4341k | 99.9% | 26.0k | -17.0k | -24.7k | 20.8k / 21.6k | 167.1 | 7/10, 9/10 | 19/30 |
|    all NY AM books, >= 1 total | +4213k | 96.9% | 29.7k | -16.4k | -24.7k | 20.2k / 20.2k | 142.0 | 5/10, 6/10 | 21/30 |
|    all NY AM books, >= 2 total | +4297k | 98.9% | 24.7k | -15.8k | -24.7k | 20.8k / 20.8k | 174.3 | 9/10, 10/10 | 30/30 |
|    all NY AM books, >= 3 total | +4326k | 99.5% | 25.8k | -17.6k | -25.8k | 20.8k / 21.6k | 167.4 | 6/10, 10/10 | 30/30 |
|    NMC01+NMA06+NY-FIB, >= 1 total | +4303k | 99.0% | 32.0k | -16.4k | -24.7k | 20.3k / 20.3k | 134.7 | 3/10, 6/10 | 0/30 |
| (b) NMC01+NMA06+NY-FIB, >= 2 total | +4328k | 99.6% | 25.0k | -15.8k | -24.7k | 21.9k / 21.9k | 173.4 | 9/10, 10/10 | 30/30 |
|    NMC01+NMA06+NY-FIB, >= 3 total | +4341k | 99.9% | 25.8k | -17.6k | -25.8k | 21.9k / 21.9k | 168.0 | 6/10, 10/10 | 29/30 |
WF(a) equal-DD all / L26 / L13:
  (a) all NY AM books, >= 1 OPPOSITE-side full stop    67% / 69% / 92%
     all NY AM books, >= 2 opposite                    48% / 35% / 54%
     all NY AM books, >= 1 total                       45% / 62% / 85%
     all NY AM books, >= 2 total                       55% / 54% / 77%
     all NY AM books, >= 3 total                       54% / 54% / 92%
     NMC01+NMA06+NY-FIB, >= 1 total                    43% / 58% / 54%
  (b) NMC01+NMA06+NY-FIB, >= 2 total                   55% / 46% / 62%
     NMC01+NMA06+NY-FIB, >= 3 total                    48% / 38% / 69%
NESTED over the 8 exact rows: picked 10/10; test DD<=v97F 10, income>=97% 10, mean test DD -5.4%; picks ['(a) all NY AM books, >= 1 OP', '(a) all NY AM books, >= 1 OP', '(a) all NY AM books, >= 1 OP', '(a) all NY AM books, >= 1 OP', '(a) all NY AM books, >= 1 OP', 'all NY AM books, >= 2 total', '(a) all NY AM books, >= 1 OP', '(a) all NY AM books, >= 1 OP', '(a) all NY AM books, >= 1 OP', '(a) all NY AM books, >= 1 OP']
KNOCK-OUT view (delta of the rule row vs v97F by half-year newest first (k$), DD v97F -> rule per period):
  (a) all NY AM books, >= 1 OPPOSITE-side full stop [np.float64(-21.0), np.float64(-21.1), np.float64(-3.9), np.float64(-3.0), np.float64(-10.9)] ['21.9->20.1', '25.4->23.7', '25.8->24.7', '26.0->24.4', '24.2->23.1']
  (b) NMC01+NMA06+NY-FIB, >= 2 total [np.float64(-11.3), np.float64(-5.4), np.float64(-8.9), np.float64(5.9), np.float64(-3.5)] ['21.9->21.9', '25.4->25.0', '25.8->24.7', '26.0->24.6', '24.2->24.2']

```
## Ladder of rule (a) on v97F (all sessions x k; NP ladder = DOW-rule ladder R221)
```
LADDER of chop rule (a) [all NY AM books halve after >= 1 opposite-side full stop] on v97F (NP DOW75 + BOND half = DOW ladder sets R221)
x1 +4299k DD 24.7k (x1.00) ww -16.4k wd -24.7k score 174.3
x2 +8268k DD 49.9k (x2.02) ww -32.4k wd -47.0k score 165.8
x3 +12587k DD 75.0k (x3.04) ww -48.9k wd -70.7k score 167.9
x5 +20890k DD 124.1k (x5.03) ww -81.3k wd -117.7k score 168.3

```
## Reading (exact)
* (a) ALL NY AM books, halve after >= 1 OPPOSITE-side full stop: +4,299k (98.9% of v97F: better than the replay 97.8%, the hook runs before the sizer) / DD 24.7k (-1.3k, -5.0%) / ww -16.4k (+1.2k) / wd -24.7k / L13 DD 19.8k / L26 DD 20.1k / score 174.3; held-out 10/10 and 10/10; luck 30/30; WF 67% / 69% / 92%; nested over the 8 exact rows: picked 10/10, test DD <= v97F 10/10, income >= 97% 10/10, mean test DD -5.4%; ladder DD x2.02 / x3.04 / x5.03, scores 166-168. Knock-out view (rule row minus v97F by half-year, newest first): income delta -21.0k / -21.1k / -3.9k / -3.0k / -10.9k (a cost in every period, -60k in total) while the DD in each of the five periods falls: 21.9 -> 20.1k, 25.4 -> 23.7k, 25.8 -> 24.7k, 26.0 -> 24.4k, 24.2 -> 23.1k: the cut is consistent, the cost is income.
* (a-neighbours): >= 2 opposite: DD 26.0k, held-out 7/10, 9/10, luck 19 (nothing); >= 1 total: 29.7k at 96.9% (hurts); >= 2 total (all NY AM books): +4,297k (98.9%) / DD 24.7k / ww -15.8k / held-out 9/10, 10/10 / luck 30 / WF 55% / 54% / 77% (WF below 58%); >= 3 total: 25.8k.
* (b) NMC01 + NMA06 + NY-FIB halved after >= 2 total full stops (counted over all five NY AM books): +4,328k (99.6%) / DD 25.0k (-1.0k) / ww -15.8k / held-out 9/10, 10/10 / luck 30 / WF 55% / 46% / 62% (below 58%: fails the WF gate); >= 1 total: 32.0k (hurts); >= 3 total: 25.8k.
* Only (a) passes every gate exactly. Its cost is -1.1% income (98.9% of v97F) and income falls in all five half-years; its benefit is DD -1.3k and ww -1.2k in all five periods.
## LIVE SPEC (rule a)
* Full stop = a position closed by its stop with a negative P&L (exit name 'Stop' and net < 0; trailing / give-back stops that close positive and cuts / time exits do not count).
* Counted books: all five NY AM books (NY-FIB, NMC01, NMA04, NMA06, NMD03); halved books: the same five.
* Opposite-side: a counted full stop whose position side is opposite to the side of the new entry (a stop of a long counts against a new SHORT entry and vice versa).
* Session and reset: the ET calendar day (the NY AM set 09:30-12:00 ET); the count resets at the ET date change; stops from the Asia / London sessions of the same ET day are NOT counted (separate runs).
* Action: when the count of opposite-side full stops already booked in the session is >= 1, every new entry of the five books is sized at half: lots' = max(1, floor(lots x 0.5 + 0.5)) (half-up; 1-lot trades stay 1 lot; 2 -> 1, 3 -> 2, 4 -> 2, 5 -> 3, 16 -> 8); applied BEFORE the ER sizer (which may then halve again: 4 -> 2 -> 1). No skip. Until the end of the session, no recovery inside the day.
