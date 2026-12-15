# Forward test of the Asia early-cut pack, v4 (EX-LON; replaces v3, which stays as posted)

**FIRST, THE CORRECTION.** The "38 per 100 at LOW" in v2 and v3 is an OUT-OF-FOLD rate measured on 82 % of the trades (the 18 % without a stop-300 label have no out-of-fold row) and on only the seconds that carry a label (about 70 % of the seconds of a trade). The shipped h300s final fit, replayed on EVERY second of EVERY Asia trade since 2026-07-01 (only seconds up to the trade's exit; plain vote at the frozen lines_vote.json lines, K = 5, first fire), acts on **55.1 per 100 trades at LOW** (62.9 in the last 60 days from 10-10), MEDIUM 28.7 and HIGH 13.7 (last 60 days 33.4 and 19.5). On the 310 trades since July that were never in its training (the 201 since 09-01 are part of them) it acts on 67.1 per 100 at LOW. Until shown otherwise on live fires, treat about 55 to 63 per 100 as the rate the shipped LOW dial will have, not 38. (In the first draft of this correction, which counted seconds after the exit, I had 59.5; 55.1 is the corrected figure.)

**Why it is not overfit.** On exactly the same rows the out-of-fold scores and the final-fit scores give the same rate: 46.3 against 46.6 per 100 on the trained trades, and the share of rows above the LOW vote lines is 7.1 % (out-of-fold) against 6.7 % (final fit); score quantiles are equal up to the 95th percentile (trees 0.168 against 0.184; the 99th percentile is higher in the final fit, 0.53 against 0.40; anchor 0.154 against 0.156). The gap to 38 is COVERAGE: the out-of-fold set holds only the labelled seconds, and 35 % of the first fires of the replay fall on seconds outside it (later in the trade: median 0.72 of the trade life against 0.41 for the labelled seconds). The live pack scores every second.

**What is live.** I cannot see the relay's install (the lead is asking the relay). Until answered every row gives BOTH sets: the v1b early-cut committee (my V1 read-out pick) and the shipped h300s.

## 1. Rate per 100 trades by month, ALL Asia trades of the month (LOW dial)

| month | trades | v1b (out-of-fold) acts per 100 | v1b right | h300s out-of-fold (v2/v3 number) | h300s final fit, all trades | final fit, trades inside its training | final fit, 201+ trades never in it | right at LOW (final fit, labelled fires) |
|---|---|---|---|---|---|---|---|---|
| 2026-07 | 439 | 6.2 | 0.889 | 40.8 | 60.8 | 58.6 | 70.9 (n 79) | 0.735 |
| 2026-08 | 288 | 10.1 | 0.586 | 34.4 | 46.5 | 42.6 | 80.0 (n 30) | 0.655 |
| 2026-09 | 289 | 12.8 | 0.838 | 35.6 | 39.4 | 38.5 | 52.6 (n 19) | 0.702 |
| 2026-10 | 336 | 7.1 | 0.833 | 39.9 | 50.3 | 51.0 | 45.2 (n 42) | 0.727 |
| 2026-11 | 347 | 1.7 | 0.667 | 39.2 | 70.0 | 68.8 | 72.9 (n 107) | 0.685 |
| 2026-12 | 118 | 8.5 | 1.000 | 39.0 | 63.6 | 63.5 | 63.6 (n 33) | 0.685 |
| **2026-07..12** | 1817 | 7.3 | 0.797 | 38.4 | **55.1** | 52.7 | **67.1** (n 310) | 0.704 |
| **last 60 days (from 10-10)** | 709 | - | - | - | **62.9** | 61.3 | **67.8** (n 171) | 0.697 |

Reading: the "trained" column is inflated by overfit only where the trade rows were in the fit (the scores are the same as out-of-fold on matched rows, so the overfit is small); the "never in training" column (trades with no label, never in the fit) is the honest read of how the final fit behaves on unseen trades: 67 per 100 at LOW since July. v1b is the out-of-fold committee of the older set: 7.3 per 100 since July, 14.2 over the whole history, idle in Nov (finding below).

## 2. MEDIUM and HIGH, final fit (plain vote)

| window | MEDIUM all | MEDIUM never in training | HIGH all | HIGH never in training | right MEDIUM | right HIGH |
|---|---|---|---|---|---|---|
| 2026-07..12 | 28.7 | 38.7 | 13.7 | 18.7 | 0.855 | 0.942 |
| last 60 days | 33.4 | 40.4 | 19.5 | 21.1 | 0.857 | 0.971 |

Training-time rates (manifest, out-of-fold): LOW 33.7, MEDIUM 17.5, HIGH 6.0 per 100 scored trades. Right shares are read on fires whose trade has a label (the trades never in training have none: "-").

## 3. Rate-targeted lines (option, not a change; the shipped lines.json stays)

Lines that give 12 / 8 / 4 first fires per 100 trades, K = 5, from the FINAL FIT's score distribution, set two ways: on the 201 trades never in the fit since 09-01, and on all 709 trades of the last 60 days. File: lines_rate_targeted.json (new folder, see below). Committee line = stacked committee probability line; vote lines = member lines moved together (trees, anchor).

| target per 100 | set on | committee line | vote line trees | vote line anchor | achieved committee / vote | fires | right share, labelled fires (committee / vote, n) |
|---|---|---|---|---|---|---|---|
| 12 | 201 never-trained trades | 0.696 | 0.530 | 0.690 | 11.9 / 12.4 | 24 / 25 | - / - (0 / 0) |
| 8 | 201 never-trained trades | 0.758 | 0.552 | 0.749 | 8.0 / 8.0 | 16 / 16 | - / - (0 / 0) |
| 4 | 201 never-trained trades | 0.821 | 0.592 | 0.870 | 4.0 / 4.5 | 8 / 9 | - / - (0 / 0) |
| 12 | last 60 days (709 trades) | 0.675 | 0.552 | 0.543 | 12.0 / 12.1 | 85 / 86 | 0.983 / 1.000 (59 / 66) |
| 8 | last 60 days (709 trades) | 0.730 | 0.584 | 0.649 | 7.9 / 8.0 | 56 / 57 | 1.000 / 1.000 (36 / 40) |
| 4 | last 60 days (709 trades) | 0.789 | 0.611 | 0.755 | 3.9 / 3.9 | 28 / 28 | 1.000 / 1.000 (15 / 19) |

For comparison the shipped lines (lines_vote.json): LOW 0.1007 / 0.0792, MEDIUM 0.2898 / 0.2794, HIGH about 0.533 / 0.726 (trees / anchor); committee lines 0.122 / 0.370 / 0.610. The rate-targeted lines are much higher: a 12-per-100 line is close to the shipped HIGH line (0.53 / 0.73). Right shares at those lines are 0.98-1.0 on 15-66 labelled fires of the last 60 days; the 201 never-trained trades have no labels, so the rate lines set on them have no right share.

## 4. Score distribution, out-of-fold against final fit (same rows: trained trades since 09-01, 1.31 M rows)

| quantile | trees OOF | trees final | anchor OOF | anchor final | committee OOF | committee final |
|---|---|---|---|---|---|---|
| 0.50 | 0.0041 | 0.0041 | 0.0042 | 0.0051 | 0.0032 | 0.0035 |
| 0.75 | 0.0198 | 0.0190 | 0.0182 | 0.0185 | 0.0166 | 0.0171 |
| 0.90 | 0.0854 | 0.0818 | 0.0789 | 0.0793 | 0.0810 | 0.0814 |
| 0.95 | 0.1677 | 0.1835 | 0.1539 | 0.1556 | 0.1731 | 0.1795 |
| 0.99 | 0.3999 | 0.5278 | 0.3883 | 0.3931 | 0.4169 | 0.4707 |

Share of rows above the LOW vote lines: out-of-fold 0.0714, final fit 0.0673. The distributions are the same up to the 95th percentile; only the extreme tail of the trees member is higher in the final fit. So the final fit is not "hotter" than the out-of-fold scores: the higher act rate comes from the unlabelled seconds and trades the out-of-fold set leaves out.

## 5. v1b: the committee idles since late October (finding)

The v1b Asia early-cut committee (both members above their lines for 5 s) fires on 0 to 3.3 trades per 100 in the weeks from 2026-11-02 to 11-23 (1.7 per 100 over November, 8.5 in December on 118 trades), against 6 to 13 per 100 in July to October. Nothing is missing: all 1,090 Asia trades since 09-01 have per-second inputs, paths and scores. The trees member scores higher in the first 300 s from the week of 10-19 (median peak 0.065 before, 0.12-0.19 in November) while the linear member does not move (0.052-0.061), so the two no longer agree for 5 seconds. The inputs that moved over seconds 60-300 (September-October against November-December, in units of the earlier spread): N12_rng60R +1.0, N1_pbR +0.7, gbT +0.7, wR +0.6, pkR +0.6, pkT +0.6, life_left -0.4; cross-market inputs move little. See EARLY_CUT_ACTS_NOVDEC_DIAGNOSIS_EXLON_v1.md. If the relay runs v1b, the committee idles; if it runs h300s, the risk is the opposite.

## How to use the rate lines (note for the relay)

lines_rate_targeted.json sits in a new folder next to the shipped bundle and does NOT replace lines.json / lines_vote.json. To use it: pick the target (12 / 8 / 4 per 100) and the set it was fitted on (last 60 days is the recent-market read; the 201 never-trained trades the unseen-trade read); put the member lines into the vote exactly as lines_vote.json is used, or the committee line into the committee rule; K = 5, first fire. These are lines on the final fit's calibrated member probabilities; re-fit them if the pack is refitted. The daily live check (FORWARD_TEST_ASIA_CUT_EXLON_v3.md recipe) tells which target the live rate corresponds to.

Caveats: the replay is my own replay of the shipped final models (trees + logistic, isotonic calibration, vote lines), not the live pack; rates on the 310 / 201 never-trained trades have no labels; the last-60-day set is 709 trades; right shares at the rate lines rest on 15-66 fires.

Files: /mnt/l2/l2vast/_work_exlon/FINALFIT_RATES_AS_h300s_alive.csv, RATE_TARGETED_AS_h300s_raw_alive.json, QUANT_OOF_VS_FINAL_AS_h300s_alive.csv, scripts diag3b.py, diag4.py, diag5.py.
