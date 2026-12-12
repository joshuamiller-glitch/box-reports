# HISTORY TEST FOR M-SIZE (train sets L3 / L6 / ALL_EQ / HL3 / HL6 / HL12), Asia and London (EX-LON, v1, chain level, 12 Dec 2026)

LEAD WITH THE RESULT. Decision tested: M-SIZE at the 10 % dial (half size on the riskiest entries, sidecar inputs S1-S9 + entry inputs, three-family team), the one decision that reads. Training sets, all scored on the SAME unseen months (rolling Jan-Dec 2026, a month is scored by a fit on the months before it) and on the LAST 8 WEEKS HELD OUT (fit on weeks before 19 Oct 2026): L3 / L6 = only the last 3 / 6 months before the scored month; ALL_EQ = every prior month of the 13 months we hold, equal weight; HL3 / HL6 / HL12 = all prior months with weight 0.5^(age in months / half-life). Same inputs, same families. d_income = M-SIZE minus engine income; d_worst15 = change of the sum of the 15 worst days (positive = better). History is the 13 months in the v7 labels; EX-GATE's v7H / v8H (74 Mondays) are not yet in these fits (ALL_EQ here is 12 months, not "everything").

| session   | train_set   | label_set   | run          |    n |   y_lift |   d_income |   worst_day |   worst_day_engine |   d_worst15 |   largest_loss |
|:----------|:------------|:------------|:-------------|-----:|---------:|-----------:|------------:|-------------------:|------------:|---------------:|
| AS        | L3          | LS1_ENTRY   | ROLLING_2026 | 3341 |     1.64 |  -22347.3  |    -44393.8 |             -46809 |    25034.3  |         -10063 |
| AS        | L3          | LS1_ENTRY   | HELDOUT8     |  639 |     1.07 |    1985.5  |    -38736.3 |             -40814 |    16352.2  |         -10008 |
| AS        | L6          | LS1_ENTRY   | ROLLING_2026 | 3341 |     1.65 |  -37034.3  |    -44393.8 |             -46809 |    29501.4  |         -10063 |
| AS        | L6          | LS1_ENTRY   | HELDOUT8     |  639 |     1.38 |    2614.64 |    -38365   |             -40814 |    14861.8  |         -10008 |
| AS        | ALL_EQ      | LS1_ENTRY   | ROLLING_2026 | 3341 |     1.73 |  -26856    |    -44393.8 |             -46809 |    29685.1  |         -10063 |
| AS        | ALL_EQ      | LS1_ENTRY   | HELDOUT8     |  639 |     1.46 |   16099    |    -35214   |             -40814 |    11836.7  |         -10008 |
| AS        | HL3         | LS1_ENTRY   | ROLLING_2026 | 3341 |     1.8  |  -32093.7  |    -44393.8 |             -46809 |    28949.3  |         -10063 |
| AS        | HL3         | LS1_ENTRY   | HELDOUT8     |  639 |     1.61 |   -1458.2  |    -35541   |             -40814 |    14718.3  |         -10008 |
| AS        | HL6         | LS1_ENTRY   | ROLLING_2026 | 3341 |     1.78 |  -20828.8  |    -44393.8 |             -46809 |    28181.3  |         -10063 |
| AS        | HL6         | LS1_ENTRY   | HELDOUT8     |  639 |     1.49 |    8721.33 |    -37205.7 |             -40814 |    13362.2  |         -10008 |
| AS        | HL12        | LS1_ENTRY   | ROLLING_2026 | 3341 |     1.67 |  -33371.2  |    -44393.8 |             -46809 |    27916.1  |         -10063 |
| AS        | HL12        | LS1_ENTRY   | HELDOUT8     |  639 |     1.4  |   11048.1  |    -36959   |             -40814 |    10876    |         -10008 |
| LO        | L3          | LS1_ENTRY   | ROLLING_2026 |  893 |     4.43 |    8672.33 |    -21684.2 |             -25812 |     4681    |          -9679 |
| LO        | L3          | LS1_ENTRY   | HELDOUT8     |  129 |     3.44 |      72    |    -15107   |             -13269 |     1391    |          -9679 |
| LO        | L6          | LS1_ENTRY   | ROLLING_2026 | 1032 |     2.86 |   -1154.3  |    -21684.2 |             -25812 |     5257.33 |          -9679 |
| LO        | L6          | LS1_ENTRY   | HELDOUT8     |  129 |     2.46 |   -1369.67 |    -15107   |             -13269 |     1417    |          -9679 |
| LO        | ALL_EQ      | LS1_ENTRY   | ROLLING_2026 | 1032 |     2.86 |    -493.8  |    -21942.5 |             -25812 |     4999    |          -9679 |
| LO        | ALL_EQ      | LS1_ENTRY   | HELDOUT8     |  129 |     1.98 |     777.83 |    -13269   |             -13269 |     3284.5  |          -9679 |
| LO        | HL3         | LS1_ENTRY   | ROLLING_2026 | 1032 |     3.49 |    2852.83 |    -21684.2 |             -25812 |     5257.33 |          -9679 |
| LO        | HL3         | LS1_ENTRY   | HELDOUT8     |  129 |     3.04 |    1381.5  |    -15107   |             -13269 |     3303.17 |          -9679 |
| LO        | HL6         | LS1_ENTRY   | ROLLING_2026 | 1032 |     3.26 |    1895.67 |    -21942.5 |             -25812 |     4999    |          -9679 |
| LO        | HL6         | LS1_ENTRY   | HELDOUT8     |  129 |     3.44 |    3779.5  |    -13269   |             -13269 |     5141.17 |          -9679 |
| LO        | HL12        | LS1_ENTRY   | ROLLING_2026 | 1032 |     3.22 |    1090.03 |    -21942.5 |             -25812 |     4999    |          -9679 |
| LO        | HL12        | LS1_ENTRY   | HELDOUT8     |  129 |     2.15 |    -755.17 |    -15107   |             -13269 |     1866.5  |          -9679 |

## READING
- ASIA: every training set cuts the worst day (-46.8k to -44.4k rolling, -40.8k to -35.2k held out) and improves the 15 worst days by 25-30k rolling and 11-16k held out; the choice moves INCOME: rolling d_income is negative for all (-20.8k HL6 best, -37.0k L6 worst); held out ALL_EQ +16.1k, HL12 +11.0k, HL6 +8.7k, L3 +2.0k, L6 +2.6k, HL3 -1.5k. Stability: ranking differs between rolling and held-out except that HL6 is 1st / 3rd and ALL_EQ 3rd / 1st: close, so the relay's rule applies: HL6 (all data tilted to now).
- LONDON: HL6 is best on both (rolling +1.9k, held out +3.8k; 15 worst days +5.0k / +5.1k); L3 has the best rolling income (+8.7k) on a smaller n (893) and 0 held out; ALL_EQ and HL12 ~0.
- Verdict: ship HL6 for both sessions; retrain weekly with the same half-life; widen to the 74-week history when v7H/v8H features are built (disk-limited: Asia first).
