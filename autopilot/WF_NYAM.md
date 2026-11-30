# WF_NYAM: walk-forward of the SELECTION METHOD on the NY AM / Asia / NY PM factory cells (30 Nov 2026)

Research only. Every number is IN-SAMPLE causal (events +1 s, exact 1-s engine, 2 lots, fee 0.242 pt + stop slip as in the factory), a walk-forward of the pick rule through 2023-10 .. 2026-10-11 (data end 2026-10-16). Selection rules were fixed in code BEFORE the later data of each run were read (R0 on the first partial read; R1-R4 fixed on the 0806Z order, before any R1-R4 number was seen).

## ANSWER FIRST
- **The gate FAILS. No rule makes a NY AM sleeve that is profitable or has a worst week near the core. No FORWARD-SELECTED picks are named.**
- Gate = beats random K in >=58% of fortnights AND worst week better than the core (NY09 6/150 + NY06-D 4/150: +$93.6k to +$95.4k over the same periods, worst week -$6.1k, 82% positive fortnights). Several NY AM rows clear the 58% half (R1 / R2 / R3 at 6 months: 53-77%), but every NY AM sleeve has a worst week of -$28k or worse (best: R2, 6 m, K 5, -$28.2k) and only three (R1 K 5 +$10k, R3 K 5 +$122k, R3 K 10 +$41k, all 6 m) are net positive at all, with weekly drawdowns of -$350k to -$747k against the core's -$7.7k.
- The registry is net NEGATIVE as a whole: a random K sleeve loses -$0.4M (K 5) to -$3.3M (K 20) over 3 years. Beating that is easy and means little: Asia (control, expected no edge) beats random just as well (R2 6 m: 78% of fortnights, K 5/10/20) and NY PM R2 6 m reaches 62-64%. So the "beats random" signal is risk-sorting (rule R2 avoids books with big worst weeks), not an NY AM-specific forward edge.
- Best 6-month NY AM read: R1 (share of positive fortnights) K 5 net +$10k, 65% beats random, worst week -$83.7k; R3 (family) K 5 net +$122k, 64%, worst week -$126k, weekly DD -$359k; R1 falls to net negative at K 10 and R3 at K 20 (-$1.48M). Not stable across K, so treated as noise.
- Prior-years filter (R4, first refit 2024-01, 72 fortnights): WORSE than the unfiltered rank (NY 6 m K 10: -$1.06M, beats own-pool random 51%, 82% of random draws did better): cells positive in every earlier year are the overfit survivors, as in the AUD split-sample finding.
- 3-month windows: R0 NY 58% beats at K 5 but net -$505k; no rule above 61% (R2 K 20, net -$1.4M).
- Union (NY + Asia + NY PM, same K): sum of three negative sleeves, no better; not shown as a separate row. Per-session rows below; the nets add (same fortnights).

## Method (fixed rule)
Cells: all 7124 cells with an event file in the factory2 chunks (the random registry sample c01..c15, 7,124 cells with >=300 events; the 526k-cell quick-sim registry of IRX is NOT used here, this is the exact engine on this sample), x session {NY AM = code 2, Asia 0, NY PM 3} x with/fade x 24 brackets (T 4,6,8,10,12,15,20,25 x stop 90,120,150), ~1.1M books. No gate survivors only: every cell is a candidate at every date (no look-ahead on counts besides the 300-event floor). Entry fills at signal second + 1 s (library events), one position per book, trades attributed to the fortnight of entry (ET + 6 h, Mon-Sun weeks). Engine reproduces the factory s3 numbers exactly (checked: n and net identical on a test cell).
- Refit every 2 weeks; trailing window W = 13 (3 m) or 26 (6 m) weeks strictly before the block; eligible = trailing trades >= 20 / 40; ONE combo per cell (the cell's best by the rule); top K = 5, 10, 20 cells; trade the next 2 weeks.
- R0 trailing net. R1 share of positive fortnights in the window (tie: net). R2 trailing net / max(|worst trailing week|, $500). R3 family = trigger module x row type; family score = median over its eligible cells of the cell's trailing net; top-K families (>=3 eligible cells), best cell of each. R4 combos positive in every calendar year before the refit year, then R0.
- Random K: 200 draws per fortnight, K distinct eligible cells (R4: the filtered set) with a random eligible combo each; "beats random" = selected fortnight net above the median of the 200 draws. "draws >= real" = share of the 200 full-history random sleeves with net at least the real sleeve's.
- Core and random are over the SAME fortnights. Positive fortnights of the selected sleeve are 31-54% in every row (core 82%).

## Concurrent exposure (selected sleeves, 6 m, books run at 2 lots)
| session | rule | K | max books open together | max lots | share of in-market time with 2+ books open | mean trades per fortnight |
|---|---|---|---|---|---|---|
| NY AM | R0 | 10 | 10 | 20 | 99.9% | 1,127 |
| NY AM | R1 | 10 | 10 | 20 | 80.7% | 389 |
| NY AM | R2 | 10 | 7 | 14 | 43.9% | 119 |
| NY AM | R2 | 5 | 4 | 8 | 27.3% | 61 |
| Asia | R0 / R1 / R2 | 10 | 10 / 10 / 8 | 20 / 20 / 16 | 99% / 68% / 59% | 472 / 134 / 93 |
R0 picks book the high-frequency small-target cells (about 1,100 trades a fortnight), which is where its losses come from. NY PM not run for exposure.

## Table 1: NY AM, all rules (full table incl. Asia and NY PM controls: autopilot/WF_NYAM_table2.csv)
| session | rule | W wk | K | periods | net | worst week | weekly DD | pos fortnights | beats random median | random-K net (median) | random worst wk (median) | draws >= real | core net / worst wk (same periods) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NY | R0 | 13 | 5 | 85 | $-504,633 | $-198,718 | $-705,883 | 46% | 58% | $-840,274 | $-67,851 | 0.04 | $95,430 / $-6,114 |
| NY | R1 | 13 | 5 | 85 | $-7,688 | $-118,657 | $-485,797 | 47% | 54% | $-840,274 | $-67,851 | 0.00 | $95,430 / $-6,114 |
| NY | R2 | 13 | 5 | 85 | $-633,380 | $-84,893 | $-706,464 | 40% | 51% | $-840,274 | $-67,851 | 0.15 | $95,430 / $-6,114 |
| NY | R3 | 13 | 5 | 85 | $-807,532 | $-75,942 | $-807,532 | 36% | 47% | $-840,274 | $-67,851 | 0.46 | $95,430 / $-6,114 |
| NY | R4 | 13 | 5 | 72 | $-186,518 | $-116,874 | $-528,676 | 43% | 49% | $-427,565 | $-59,638 | 0.15 | $82,913 / $-6,114 |
| NY | R0 | 13 | 10 | 85 | $-1,101,475 | $-436,067 | $-1,211,735 | 40% | 53% | $-1,656,322 | $-108,117 | 0.01 | $95,430 / $-6,114 |
| NY | R1 | 13 | 10 | 85 | $-690,154 | $-151,658 | $-1,073,188 | 46% | 56% | $-1,656,322 | $-108,117 | 0.00 | $95,430 / $-6,114 |
| NY | R2 | 13 | 10 | 85 | $-1,110,308 | $-195,562 | $-1,123,620 | 40% | 53% | $-1,656,322 | $-108,117 | 0.01 | $95,430 / $-6,114 |
| NY | R3 | 13 | 10 | 85 | $-1,731,404 | $-187,845 | $-1,731,404 | 31% | 51% | $-1,656,322 | $-108,117 | 0.61 | $95,430 / $-6,114 |
| NY | R4 | 13 | 10 | 72 | $-441,291 | $-237,364 | $-965,551 | 42% | 46% | $-857,318 | $-91,649 | 0.11 | $82,913 / $-6,114 |
| NY | R0 | 13 | 20 | 85 | $-2,502,794 | $-609,933 | $-2,627,710 | 46% | 53% | $-3,329,514 | $-182,256 | 0.02 | $95,430 / $-6,114 |
| NY | R1 | 13 | 20 | 85 | $-1,796,521 | $-318,481 | $-2,311,235 | 38% | 52% | $-3,329,514 | $-182,256 | 0.00 | $95,430 / $-6,114 |
| NY | R2 | 13 | 20 | 85 | $-1,414,184 | $-160,708 | $-1,509,764 | 36% | 61% | $-3,329,514 | $-182,256 | 0.00 | $95,430 / $-6,114 |
| NY | R3 | 13 | 20 | 85 | $-2,806,344 | $-373,477 | $-2,842,557 | 41% | 53% | $-3,329,514 | $-182,256 | 0.08 | $95,430 / $-6,114 |
| NY | R4 | 13 | 20 | 72 | $-1,895,372 | $-432,040 | $-1,958,936 | 42% | 46% | $-1,535,166 | $-140,260 | 0.85 | $82,913 / $-6,114 |
| NY | R0 | 26 | 5 | 78 | $-48,727 | $-94,970 | $-751,138 | 44% | 49% | $-777,800 | $-69,836 | 0.01 | $93,650 / $-6,114 |
| NY | R1 | 26 | 5 | 78 | $10,116 | $-83,650 | $-350,195 | 47% | 65% | $-777,800 | $-69,836 | 0.00 | $93,650 / $-6,114 |
| NY | R2 | 26 | 5 | 78 | $-90,666 | $-28,223 | $-112,712 | 45% | 69% | $-777,800 | $-69,836 | 0.01 | $93,650 / $-6,114 |
| NY | R3 | 26 | 5 | 78 | $122,152 | $-126,231 | $-358,930 | 53% | 64% | $-777,800 | $-69,836 | 0.00 | $93,650 / $-6,114 |
| NY | R4 | 26 | 5 | 72 | $-567,698 | $-117,904 | $-649,708 | 39% | 44% | $-410,562 | $-59,210 | 0.79 | $82,913 / $-6,114 |
| NY | R0 | 26 | 10 | 78 | $-311,127 | $-182,664 | $-1,127,343 | 45% | 55% | $-1,475,642 | $-107,166 | 0.00 | $93,650 / $-6,114 |
| NY | R1 | 26 | 10 | 78 | $-94,931 | $-91,926 | $-460,799 | 46% | 65% | $-1,475,642 | $-107,166 | 0.00 | $93,650 / $-6,114 |
| NY | R2 | 26 | 10 | 78 | $-106,084 | $-41,794 | $-225,748 | 49% | 72% | $-1,475,642 | $-107,166 | 0.00 | $93,650 / $-6,114 |
| NY | R3 | 26 | 10 | 78 | $40,673 | $-243,637 | $-747,276 | 49% | 53% | $-1,475,642 | $-107,166 | 0.00 | $93,650 / $-6,114 |
| NY | R4 | 26 | 10 | 72 | $-1,056,146 | $-285,463 | $-1,176,978 | 39% | 51% | $-803,466 | $-89,333 | 0.81 | $82,913 / $-6,114 |
| NY | R0 | 26 | 20 | 78 | $-1,419,001 | $-294,289 | $-2,172,080 | 44% | 55% | $-3,063,118 | $-179,582 | 0.00 | $93,650 / $-6,114 |
| NY | R1 | 26 | 20 | 78 | $-202,805 | $-89,683 | $-526,144 | 42% | 74% | $-3,063,118 | $-179,582 | 0.00 | $93,650 / $-6,114 |
| NY | R2 | 26 | 20 | 78 | $-175,363 | $-45,604 | $-277,212 | 44% | 77% | $-3,063,118 | $-179,582 | 0.00 | $93,650 / $-6,114 |
| NY | R3 | 26 | 20 | 78 | $-1,476,387 | $-385,558 | $-1,970,888 | 45% | 55% | $-3,063,118 | $-179,582 | 0.00 | $93,650 / $-6,114 |
| NY | R4 | 26 | 20 | 72 | $-1,217,867 | $-538,443 | $-1,685,924 | 39% | 47% | $-1,590,404 | $-145,355 | 0.17 | $82,913 / $-6,114 |

## Table 2: controls, 6-month window, K 10
| session | rule | W wk | K | periods | net | worst week | weekly DD | pos fortnights | beats random median | random-K net (median) | random worst wk (median) | draws >= real | core net / worst wk (same periods) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AS | R0 | 26 | 10 | 78 | $-642,236 | $-180,234 | $-1,047,704 | 44% | 59% | $-1,203,171 | $-93,793 | 0.01 | $93,650 / $-6,114 |
| AS | R1 | 26 | 10 | 78 | $-201,106 | $-46,012 | $-325,444 | 45% | 68% | $-1,203,171 | $-93,793 | 0.00 | $93,650 / $-6,114 |
| AS | R2 | 26 | 10 | 78 | $-43,878 | $-38,313 | $-134,506 | 47% | 79% | $-1,203,171 | $-93,793 | 0.00 | $93,650 / $-6,114 |
| AS | R3 | 26 | 10 | 78 | $-599,550 | $-134,485 | $-902,982 | 40% | 55% | $-1,203,171 | $-93,793 | 0.00 | $93,650 / $-6,114 |
| AS | R4 | 26 | 10 | 72 | $-373,947 | $-109,051 | $-811,069 | 44% | 53% | $-585,523 | $-69,102 | 0.10 | $82,913 / $-6,114 |
| NP | R0 | 26 | 10 | 78 | $-1,255,300 | $-243,157 | $-1,259,080 | 33% | 44% | $-807,652 | $-98,632 | 0.96 | $93,650 / $-6,114 |
| NP | R1 | 26 | 10 | 78 | $-833,372 | $-69,856 | $-853,161 | 36% | 47% | $-807,652 | $-98,632 | 0.55 | $93,650 / $-6,114 |
| NP | R2 | 26 | 10 | 78 | $-254,602 | $-43,568 | $-290,207 | 50% | 62% | $-807,652 | $-98,632 | 0.00 | $93,650 / $-6,114 |
| NP | R3 | 26 | 10 | 78 | $-2,108,034 | $-244,352 | $-2,251,158 | 44% | 44% | $-807,652 | $-98,632 | 1.00 | $93,650 / $-6,114 |
| NP | R4 | 26 | 10 | 72 | $-705,301 | $-223,307 | $-849,893 | 46% | 47% | $-523,975 | $-96,635 | 0.79 | $82,913 / $-6,114 |

## Reading
1. Rank by trailing net (R0) cannot be trusted: NY AM K 10 loses -$311k to -$1.1M and beats random in 53-55%.
2. The risk-aware ranks (R1, R2) reduce the loss a lot and beat random in 65-77% of fortnights at 6 m, but the same happens in Asia and NY PM, and the sleeves are still net negative with worst weeks (-$42k to -$92k at K 10) many times the core's. They avoid damage; they do not find edge.
3. Family persistence (R3) gave the only large positive NY AM net (+$122k at K 5, 6 m), but not at K 10/20 or 3 m, and its Asia / NY PM versions are strongly negative: noise.
4. Prior-year filtering does not help; survivors of a 585k-combination search do not carry into the next fortnights, consistent with AUD_TOP10.
5. Caveats: sample of 7,124 of the cells (about 1.4% of IRX's 526k-cell registry; IRX's quick-sim fortnight table at irx/fac2/nyam/res on servers C and D was not needed); no IRX per-cell exact list was requested because no pick passes. One selection family per cell; fixed K; no stacking with the other D7 books.

## Files
code/wfnyam/wf_gen.py (all-cell weekly nets, output /mnt/l2/wf_nyam/w*.npz, about 1 GB), wf_an2.py (rules R0-R4), wf_expo.py / ex_run.py (exposure); autopilot/WF_NYAM_table2.csv (all 180 rows); first partial table autopilot/WF_NYAM_table.csv (R0 only, 935 cells, superseded).

---
# ADDENDUM (order 0847Z item 4): rotation test on the SMALL hand-built pool, and how to run the gate again

## Answer first
**Rotation does not help. Holding the whole pool beats every top-K rotation on net and on worst week, and the drawdown is no better except for small, low-income R1 rows.** In-sample / causal labels apply: the pool is itself 26 books chosen because they were positive in both halves (survivors), so every row is flattering; the comparison between rules is still fair because all rules share it.
- Pool = 26 exact causal weekly series (events +1 s, 2 lots, runs_rf sets): all ACCEPT-CAUSAL books of IR_BOOK_FACTORY rounds 1-3 (Z01-Z24 and Y01-Y25 as listed, 23 sets) + NY09 6/150 (IRZ_N9_6_150), NY06-D 4/150 (IRZ_N6_4_150), NP01 6/150 (IRZ_NP_6_150); the core six (NY09 6/150, NY06-D 4/150, AS02 6/150 = Z06, NP01 6/150, F006 25/120 = Z05, Y03 10/120) are inside it. Weeks 2023-04 to 2026-10-11 (185 weeks). Not included: factory2 Y7xxx / Y2xx rows (not rounds 1-3).
- Hold all 26: net $1.70M to $1.78M, worst week -$37.1k, weekly DD -$40.4k to -$40.6k (the core six alone: $295k-$315k, worst -$14.7k DD -$14.7k). Windows used 13 / 26 weeks, 85 / 79 fortnights, K 3, 5, 8.
- Best rotation by drawdown: R1 (share of positive fortnights), 6 months, K 3: net $125k, worst week -$6.7k, DD -$15.4k, but beats random K in only 32% of fortnights (random K median net $188k, DD -$29k) and earns 7% of the hold-all net. K 5: $285k, DD -$19.0k; K 8: $444k, DD -$22.4k, worst -$18.3k. All below hold-all net by 3-14x for a DD cut of about half; per dollar of DD (net/DD) hold-all is 44, R1 K 8 is 20, the core six 20, R0 K 8 15.
- Beats random K of the pool in >=58% of fortnights: R0 6 m K 3 (65%) and K 5 (63%) only; R1 never (32-46%); R2 3 months K 3 reaches 77% in the last 6 months only (13 fortnights). Earlier / later split (2025-07 cut): R1 and R2 beat random in 27-52% of LATER fortnights, R0 36-48%. No rule is stable.
- Last 6 months (13 fortnights): R2 3 m K 3 +$55.6k, worst -$5.8k, DD -$13.0k vs hold-all +$155k DD -$37.9k vs core +$69k DD -$8.1k. Thin sample, K 3 only; not repeated at 6 m (+$4k).
- Verdict: do not rotate. Keep the pool books held; drawdown reduction is cheaper through sizing / the existing cut rules than through ranking. Full rows (ALL / EARLIER / LATER / L6M): autopilot/WF_NYAM_pool_rotation.csv.

## How to run the standing gate (audit kit + walk-forward harness)
1. Weekly nets for a candidate pool: exact causal sets under /mnt/l2/l2vast/_th_sz/ijk/exact/runs_rf/<set>/*/trades.parquet; `code/wfnyam/pool_rot.py` loads them with IRX_hlib.load into a weekly (W-SUN) table (edit the set-name list, output pool_weekly.csv). Rotation test: `code/wfnyam/pool_rot2.py` (rules R0 net, R1 share of positive fortnights, R2 net/worst week; fixed fortnight refits, windows 13 / 26 weeks, eligibility 5 / 8 active weeks, K 3/5/8, 200 random-K draws, hold-all and core columns, ALL / EARLIER / LATER / L6M). Pass criteria: beats random K in >=58% of fortnights AND worst week and weekly DD better than hold-all or the core, in both halves.
2. For a whole new registry (cells with event files): `code/wfnyam/wf_gen.py WORKER NWORKERS` makes per-cell weekly nets with the exact 1-s race (same semantics as ir2/IRX_s3, checked identical), then `code/wfnyam/wf_an2.py NY|AS|NP` runs R0-R4 with random controls; results in /mnt/l2/wf_nyam (about 1 GB; do not rerun below 25 GB free). Exposure: `wf_expo.py` / `ex_run.py`.
3. Audit kit (IRX_): event reproduction, prefix invariance, tape re-score, matched null, independent re-implementation (IRX_indep.py, IRX_null.py, AUD_TOP10.md, IRX_TOP10_INDEP.md). A book enters a pack only after the rotation / walk-forward gate above AND the audit kit AND a forward register.
