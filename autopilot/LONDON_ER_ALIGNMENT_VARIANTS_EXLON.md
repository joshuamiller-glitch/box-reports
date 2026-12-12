# LONDON ER ALIGNMENT VARIANTS (EX-LON, 12 Dec 2026; London books LO-CRUDE, LO-BOND, kolnb09, 32 weeks tape lots, 780 trades; HIGH = the larger lot size; agreement of (ER >= threshold) with HIGH; variants: ER on bar closes vs bar mid, 5-minute bars labelled by open (left) or close (right), window 10 / 14 / 20 bars, lag 0 / 5 / 10 min before the entry minute (the last bar used is the one at or before entry minute minus lag); Asia shown for comparison)

## London: top 8 variants by best agreement (best threshold in the next column) and the agreement AT 0.30
| ER on | label | window | lag min | best agreement | at threshold | agreement at 0.30 |
|---|---|---|---|---|---|---|
| close | left | 20 | 5 | 99.5% | 0.40 | 84.6% |
| close | right | 20 | 0 | 94.2% | 0.40 | 82.8% |
| mid | right | 20 | 0 | 93.5% | 0.47 | 72.8% |
| mid | left | 20 | 5 | 92.6% | 0.48 | 74.6% |
| close | left | 20 | 10 | 91.8% | 0.38 | 86.5% |
| mid | left | 20 | 0 | 91.4% | 0.49 | 72.9% |
| close | left | 20 | 0 | 91.0% | 0.45 | 77.7% |
| close | right | 20 | 5 | 90.4% | 0.40 | 83.5% |
BEST AT 0.30: close left window 20 lag 10 -> 86.5%

## Asia: top 8 variants by best agreement (best threshold in the next column) and the agreement AT 0.30
| ER on | label | window | lag min | best agreement | at threshold | agreement at 0.30 |
|---|---|---|---|---|---|---|
| close | left | 20 | 5 | 99.5% | 0.40 | 83.9% |
| mid | right | 20 | 0 | 91.5% | 0.49 | 74.4% |
| close | left | 20 | 10 | 91.3% | 0.40 | 83.1% |
| mid | left | 20 | 5 | 91.3% | 0.50 | 76.8% |
| close | right | 20 | 5 | 90.4% | 0.40 | 83.5% |
| close | right | 20 | 0 | 90.3% | 0.42 | 82.3% |
| mid | left | 20 | 0 | 90.1% | 0.52 | 73.3% |
| mid | right | 20 | 5 | 89.7% | 0.50 | 76.3% |
BEST AT 0.30: close left window 20 lag 5 -> 83.9%

VERDICT: NO variant reproduces 0.30 on London (best at 0.30 is 86.5%); the tape fit stays at 0.40 (99.5%, left-labelled closes, window 20, lag 5).