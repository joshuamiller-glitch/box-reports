# AUD_NYAM_BOOKS: NY AM books on the v47 row, per book (agent AUD, 30 Nov 2026)

Source: existing exact trade files of TL3_DX_NY_SBK4_K1T30 (NY-FIB G=75/30;KT=1;TSP=120, NY-VA G=67/70;XS=1.5 vote 2, NY-NODE G=67/70;TSP=90, NY-OFI G=75/70;STK=30/0.25), 37 months 2023-09..2026-10 (the XS key needs the ES / RTY / YM feed), the build's lots (FIB / VA / NODE 3 or 6, OFI 2 or 3), p484 fees ($4.84 per lot), P&L on the exit trading day (ET + 7 h), weeks = Monday blocks, "weeks positive" = share of weeks with at least one trade. In-sample, no new runs.

**Cross-check:** the four books sum to ALL $2,280,660 / max DD -$113,020 / worst week -$57,330, L6M $865,164 / -$78,756 / -$42,625, L3M $209,442: identical to the EX_JOINT "SBK final set with FIB G=75/30;KT=1;TSP=120" NY AM row. NY-VA ALL $218,857 on 2,542 trades equals the SBK page row "NY-VALUE vote 2".

## Per book (income / trades / win rate / avg win / avg loss / book-alone max DD / worst week / weeks positive)

| window | NY-FIB | NY-VA | NY-NODE | NY-OFI |
|---|---|---|---|---|
| L3M (2026-08..10) | $40,474 / 311 / 73% / $2,858 / -$7,123 / -$89,559 / -$36,611 / 46% | $18,381 / 227 / 52% / $3,008 / -$3,033 / -$32,966 / -$20,892 / 54% | $131,619 / 352 / 81% / $1,729 / -$5,286 / -$22,057 / -$6,987 / 77% | $18,967 / 235 / 58% / $1,785 / -$2,302 / -$19,168 / -$10,643 / 54% |
| L6M (2026-05..10) | $321,222 / 812 / 75% / $2,913 / -$7,309 / -$89,559 / -$36,611 / 59% | $125,957 / 524 / 56% / $2,913 / -$3,123 / -$44,429 / -$20,892 / 62% | $352,686 / 1,046 / 82% / $1,685 / -$5,698 / -$40,389 / -$39,796 / 69% | $65,300 / 524 / 61% / $1,797 / -$2,478 / -$24,207 / -$12,938 / 59% |
| 2026 (Jan-Oct) | $448,423 / 1,269 / 75% / $2,858 / -$7,200 / -$89,559 / -$36,611 / 55% | $107,202 / 879 / 53% / $2,977 / -$3,070 / -$109,856 / -$53,642 / 57% | $283,977 / 1,595 / 80% / $1,679 / -$5,756 / -$106,615 / -$39,796 / 59% | $23,565 / 940 / 58% / $1,801 / -$2,469 / -$95,524 / -$40,636 / 55% |
| ALL (2023-09..2026-10) | **$1,098,211** / 3,496 / 73% / $2,773 / -$6,267 / -$112,106 / -$48,539 / 57% | **$218,857** / 2,542 / 48% / $3,129 / -$2,700 / -$109,856 / -$53,642 / 52% | **$591,954** / 4,011 / 78% / $1,658 / -$5,181 / -$139,739 / -$39,796 / 59% | **$371,636** / 2,860 / 59% / $1,799 / -$2,239 / -$95,524 / -$40,636 / 59% |

Session (four books): L3M $209,442 / DD -$78,756 / worst week -$42,577; L6M $865,164 / -$78,756 / -$42,625; 2026 $863,167 / -$101,819 / -$53,947; ALL $2,280,660 / -$113,020 / -$57,330.

## The session's 20 worst days (ALL; they total -$672,257) and daily correlations

| | NY-FIB | NY-VA | NY-NODE | NY-OFI |
|---|---|---|---|---|
| P&L on the 20 worst session days | -$325,170 (negative on 18) | -$71,049 (11) | -$224,226 (19) | -$51,812 (15) |
| same, last 6 months only (20 worst, -$470,309) | -$282,428 | -$47,808 | -$103,922 | -$36,152 |
| daily correlation with FIB / VA / NODE / OFI | 1 / 0.03 / 0.15 / 0.07 | 0.03 / 1 / 0.09 / -0.01 | 0.15 / 0.09 / 1 / 0.04 | 0.07 / -0.01 / 0.04 / 1 |

## What each book adds to the session drawdown (session max DD with the book vs without it; ALL)

- **NY-FIB:** earns the most per trade (+$1.10M; 73% winners, avg loss 2.3x avg win) and is the largest source of the worst days (-$325k of -$672k, 18 of 20 negative; -$282k of the last-6-month worst 20); removing it makes the session max DD $45.1k DEEPER (-$158.1k vs -$113.0k): it pays for its risk, but its own L3M is only +$40k with a book-alone drawdown of -$89.6k and a -$36.6k week.
- **NY-VA:** the weakest income ($219k, 48% winners, avg win just above avg loss) and the worst book-alone worst week among the quiet books (-$53.6k); removing it makes the session DD $45.5k deeper (-$158.5k) and the worst week $6.5k deeper, so it is a diversifier (daily correlation 0.03-0.09), not a profit book; recents better (L6M +$126k, 62% weeks positive).
- **NY-NODE:** second most income ($592k), the best recent run (L3M +$131.6k, 77% weeks positive), and the only book whose removal makes the session DD SHALLOWER by $7.0k (-$106.1k) and the worst week $14.9k shallower (-$42.4k vs -$57.3k): it is the second-largest source of worst-day losses (-$224k, 19 of 20), correlation 0.15 with FIB (highest pair).
- **NY-OFI:** $372k, small trades (avg win $1.8k / loss -$2.2k), smallest losses on the worst days (-$52k); removing it makes the session DD $10.8k deeper and the worst week $3.7k deeper: a small stabiliser.

**Answer to "is NY FIB a better setup than NY VA?":** historically yes on income ($1,098k vs $219k, 3,496 vs 2,542 trades, 73% vs 48% winners) and per trade ($314 vs $86), and in all four windows; in the last 3 months by $22k only ($40.5k vs $18.4k). FIB also carries the larger losses (avg loss -$6.3k vs -$2.7k) and 4.6x VA's loss on the session's worst days; both add about the same $45k to the session drawdown if removed (the session without either is worse), so both are drawdown-useful.
