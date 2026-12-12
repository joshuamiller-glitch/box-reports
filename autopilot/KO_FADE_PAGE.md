*** STALE-CHECK BANNER (EX-LON, 12 Dec ~04:20Z): numbers and rules below are the OLD derivation and are SUPERSEDED where they differ from the final recipe in AL_BUILD_SPEC.md (top block) / AL_ONE_PAGE_FOR_JOSH.md: S3 (8k smaller next entry) is STRUCK; the first clip with floor is WITHDRAWN (exact engine: drawdown 1.5-2.4 x the flat cap); the AS-PNF base was stop-only (live is a take rule, arm ~24 / exit best-5, INFERRED); LO-BOND is 120/60 live; the clip definition (two completed 1-minute bars, > R/2, x0.5) is UNCONFIRMED vs live v157; the clip list is KO-FIB, KO-RVWB, AS-RSI, AS-FADE and the T1 list (-R/2) LO-BOND, KO-RVWB, AS-RSI, LO-CRUDE (not 'all books'); the CURRENT install bundle is bundle_v005b_small (20,390,827 bytes, 114 files, SHA-256 of SHA256SUMS 402e2e8b96a5969a1b1826caa8e0c392e1a8293a09d4e4b6845768372479c84d; v005 and the 03:34Z line are superseded), not bundle_v003 (46/42 inputs). ***

# KO-FADE BOOK PAGE (EX-LON, Sat 12 Dec; research only; tape / chain-level, not exact engine): KO-FADE (N0122 in my files; stop 60, target 120, table plan 6 lots; full stop 7.2k at 6 lots; target >= 2 x stop: the second runner-shaped book; NP-WICK (stop 26.5 / target 63, 4 lots, NY PM) has NO data in my chain: it belongs to EX-NYPM / W-OPS and I leave it out)

## 1. How it makes money (tape, Dec 2025 - Nov 2026, 210 trades)
- Outcomes: +120 target 46 (21.9%), -60 stop 74 (35.2%), other 90 (42.9%); 1 trade in 4.6 reaches the target; payoff 2 to 1 before costs. Best open profit (pts, percentiles 10 / 25 / 50 / 75 / 90): all 7 / 20 / 50 / 109 / 120; stops 4 / 7 / 19 / 37 / 61 (51% never reached 20 pts = T/6); runners: 120 / 120 / 120 / 120 / 121. Worst open profit: runners -47 / -34 / -13 / -6 / -3 (median 13 pts against first; 35% of the runners were more than 30 pts under water on the way: half the stop). Hold (min): all 18 / 37 / 86 / 236 / 324; runners 26 / 45 / 86 / 142 / 240.
- Dollars at the plan 6 lots: income +371k = runners +661k + stops -535k + others +245k; the 10 best trades are 39% of the income; worst day -42.2k; max drawdown 44k; longest losing run -43.4k; months negative 1 of 12 (25-12 +49 26-01 +39 26-02 +22 26-03 -2 26-04 +45 26-05 +14 26-06 +66 26-07 +35 26-08 +37 26-09 +1 26-10 +25 26-11 +42).

## 2. WHAT EACH PIECE DOES TO KO-FADE ALONE (KO-FADE-only runs; S3 / S4 states are its own closed trades; EQ = equal-income delta vs the lots ladder 1 ... 6 lots; + = better than simply trading fewer lots)
| piece | largest | full-stop$ | worst day | run | max DD | income | equal-income standard |
|---|---|---|---|---|---|---|---|
| LOTS 6 (full stop 7.2k) | -7.2k | -0.53M | -42.2k | -43.4k | 44k | +371k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M |
| LOTS 4 (full stop 4.8k) | -4.8k | -0.36M | -28.1k | -28.9k | 29k | +248k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M |
| LOTS 3 (full stop 3.6k) | -3.6k | -0.27M | -21.1k | -21.7k | 22k | +186k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M |
| LOTS 2 (full stop 2.4k) | -2.4k | -0.18M | -14.1k | -14.5k | 15k | +124k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M |
| S3 8k (loss half) | -7.2k | -0.53M | -42.2k | -43.4k | 44k | +371k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M |
| S4 +50k (day half) | -7.2k | -0.53M | -42.2k | -43.4k | 44k | +371k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M |
| T1 sell half at -R/3 (T3 off) | -4.9k | -0.36M | -29.7k | -29.7k | 30k | +286k | EQ worst day +2.8k, max DD +4.2k, fs +0.05M |
| T1 sell half at -R/2 (T3 off) | -5.5k | -0.40M | -33.9k | -33.9k | 34k | +258k | EQ worst day -4.6k, max DD -3.3k, fs -0.03M |
| M1 small d >= 0.3 close all | -7.2k | -0.53M | -42.2k | -43.4k | 52k | +344k | EQ worst day -3.1k, max DD -11.2k, fs -0.04M |
| M1 small d >= 0.3 sell half | -7.2k | -0.53M | -42.2k | -43.4k | 44k | +358k | EQ worst day -1.6k, max DD -2.0k, fs -0.02M |
| plain fast cut at 20 s (best < 1 pt, open <= -R/6) | -7.2k | -0.53M | -42.2k | -43.4k | 44k | +371k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M |
| plain fast-market clip (2-min range > R/2 -> half entry) | -7.2k | -0.51M | -42.2k | -43.4k | 44k | +372k | (income outside the lots ladder: above the 6-lot book) |
| R1-core on KO-FADE alone (S3 + S4, T1 off by T3) | -7.2k | -0.53M | -42.2k | -43.4k | 44k | +371k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M |

- Notes: the cap (10k) does nothing here (6 lots x 60 x 20 = 7.2k is under it); M1 at d >= 0.3 fires on 3 of the 210 KO-FADE entries (the model has seen few KO-FADE straight stops: 210 trades a year); in the whole-book run KO-FADE contributes -1k to +11k of net M1 effect: nothing.

## 3. THE PER-BOOK CALL (read off the table; the relay and Josh decide)
- KO-FADE is small: 6 lots, about 210 trades a year, +371k of income at plan lots, a 7.2k full stop; whatever is chosen for it moves the whole book by less than the KO-FIB choices. Its income is the 2-to-1 payoff of a book that wins about 1 trade in 7.
- KO-FADE ALONE: S3 and S4 never fire (S3 needs a closed loss of 8k and its own full stop is 7.2k; S4 needs +50k a day): they act on KO-FADE only through the other books' results in the whole-book run, where S3 gave KO-FADE +7.2k of worst day for +3k of income and S4 nothing. T1 at -R/3 is slightly ABOVE the lots frontier (+2.8k worst day, +4.2k max drawdown, +0.05M full-stop dollars at 286k income); T1 at -R/2 and every M1 form are below it; the plain fast cut and the fast-market clip do nothing. The cap does nothing (7.2k is under 10k).
- So for KO-FADE the whole-book numbers (line A vs C: T1 on KO-FADE at -R/3 = -7.2k worst day, +9k income in the whole-book run; here +2.8k vs the lots frontier) are within noise: the relay's a-priori line (no T1 on target >= 2 x stop books) costs KO-FADE nothing measurable, and so does line C: no per-book argument either way. The only dial is the lots (6 lots: the worst day -42k and 7.2k full stop; 3 lots halves both and half the income).
- NP-WICK (stop 26.5 / target 63 = 2.4 x, 4 lots, NY PM): no tape list in my chain; EX-NYPM / W-OPS hold it; the a-priori line exempts it from T1 by its bracket shape; I have nothing to add.
