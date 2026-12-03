# EX_ASIA_BRAKE_CHECKS (MX16 N = 1 brake; replay on the exact MX16 trade list, plus exact perturbation rows read in reads_brake_checks)

## (5) Which MX16 trades are lost to N = 1 (replay)

MX16 trades 1247; kept 847; dropped 400 (32%). Dropped trades: net +112k, win rate 44%, average +280 per trade, of which at the Stop 68%, at target 0%; kept trades net +325k. First-stop trades themselves are kept. The dropped trades are the ones entered after the day's first full stop: they earn +112k gross in total (the income cost of the brake, replay), against the exact income cost -103k (97.4% of base).

Replay validation vs the exact set TL3_EXS_SN1_AS_B_m16_c1: replay Asia income +827k vs exact +833k (base +936k); whole-book DD replay 26.4k vs exact 26.4k vs base 29.9k.

Dropped trades by entry hour ET: 00:00 44 trades +3k, 01:00 60 trades -5k, 18:00 5 trades +6k, 19:00 33 trades -5k, 20:00 90 trades +74k, 21:00 67 trades +39k, 22:00 54 trades +2k, 23:00 47 trades -2k

## (2, replay) Brake variants on the same trade list (replay; exact rows for lots / delay are in the next section)

| variant | MX16 income | whole-book income | % of base | max DD | worst week | score |
|---|---|---|---|---|---|---|
| no brake (v90) | +411k | +3979k | 100.0% | 29.9k | -21.4k | 133.2 |
| first full stop of the trading day, N = 1 | +301k | +3869k | 97.2% | 26.4k | -20.1k | 146.3 |
| N = 2 | +371k | +3939k | 99.0% | 28.5k | -21.4k | 138.2 |
| N = 3 | +420k | +3988k | 100.2% | 29.9k | -21.4k | 133.6 |
| first full stop counted 18:00-24:00 ET only, N = 1 (later stops do not halt) | +301k | +3869k | 97.2% | 26.4k | -20.1k | 146.3 |
| stops counted 00:00-02:00 ET only, N = 1 | +415k | +3983k | 100.1% | 29.9k | -21.4k | 133.4 |

## (1) Shift-robustness of the brake (replay): the MX16 trade series (with and without the brake) shifted +-3..31 days (30 shifts, zero-fill) against the unchanged rest of v90

Real: brake gain in score +13.1, DD reduction 3.4k. Shifted copies: score gain mean +3.4 (min -18.1, max +19.2), DD reduction mean 1.8k (min -2.7k, max 7.1k). The real brake beats the shifted gain in score in 25 of 30 shifts and in DD reduction in 21 of 30.

Reading: a shifted MX16 keeps its own stops (so it still loses less after a halt) but its drawdown days no longer coincide with the rest of the book, so the shifted gain is the part of the benefit that does not depend on alignment; the excess of the real gain over the shifted gains is the alignment-specific part.
## EXACT CHECKS of the MX16 N = 1 brake (base = v90 Asia on TG: +3979k / DD 29.9k / worst week -21.4k / worst day -24.7k / score 133.2)

### (2) Perturbation: MX16 lots and open delay with the N = 1 brake

| row | L13 | L26 | income | % of base | max DD | worst week | worst day | score | held-out score / DD | WF |
|---|---|---|---|---|---|---|---|---|---|---|
| v90 as is (no brake) | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% |
| brake N = 1, MX16 x6, 15-min delay (the candidate) | +452k | +918k | +3875k | 97.4% | 26.4k | -20.1k | -23.5k | 146.8 | 9 / 10 | 55% |
| brake N = 1, MX16 x5 | running | | | | | | | | | |
| brake N = 1, MX16 x7 | running | | | | | | | | | |
| brake N = 1, open delay 10 min | running | | | | | | | | | |
| brake N = 1, open delay 20 min | running | | | | | | | | | |

### (3) Ladder x1 / x2 / x3 / x5 (all lots x k, caps x k; other sessions at the same k: London SN k, NY AM v88b x k TG, NY PM SN k)

| k | Asia | income | max DD | worst week | worst day | score | DD ratio vs x1 |
|---|---|---|---|---|---|---|---|
| 1 | no brake | +3979k | 29.9k | -21.4k | -24.7k | 133.2 | 1.00 |
| 1 | brake N = 1 | +3875k | 26.4k | -20.1k | -23.5k | 146.8 | 1.00 |
| 2 | no brake | +7815k | 60.6k | -36.4k | -47.3k | 128.9 | 2.03 |
| 2 | brake N = 1 | running | | | | | |
| 3 | no brake | +11787k | 89.8k | -60.4k | -73.0k | 131.3 | 3.01 |
| 3 | brake N = 1 | running | | | | | |
| 5 | no brake | +19473k | 149.7k | -98.4k | -121.4k | 130.1 | 5.01 |
| 5 | brake N = 1 | running | | | | | |

### (4) Stacks

| row | L13 | L26 | income | % of base | max DD | worst week | worst day | score | held-out score / DD | WF |
|---|---|---|---|---|---|---|---|---|---|---|
| v90 as is | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% |
| J1 (MX02 + MX16 give-back keep 75% arm 50%) | +464k | +945k | +3914k | 98.4% | 27.9k | -21.9k | -24.5k | 140.4 | 9 / 9 | 55% |
| brake MX16 N = 1 alone | +452k | +918k | +3875k | 97.4% | 26.4k | -20.1k | -23.5k | 146.8 | 9 / 10 | 55% |
| JB1 = J1 + MX16 N = 1 | running | | | | | | | | | |
| JB2 = J1 + MX16 day cap 1 R | running | | | | | | | | | |
| JB3 = J1 + MX16 N = 2 | running | | | | | | | | | |
| brake N = 1 + NY PM BOND x0.75 | +448k | +919k | +3865k | 97.1% | 25.6k | -21.1k | -23.5k | 150.9 | 9 / 10 | 58% |
| JB1 + NY PM BOND x0.75 | running | | | | | | | | | |