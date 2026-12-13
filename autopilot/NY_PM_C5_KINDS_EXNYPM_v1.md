# NY PM cut_two_thirds / tighten -0.25R / tighten -0.75R: remaining 1512Z C5 kinds against the monotone gate (EX-NYPM, 13 Dec 2026): exact K10 table sums per FIXED end 2025-12 / 2026-03 / 2026-06; all / last 13w / last 8w; chain; 43 causal inputs; 5 kinds x 3 actions x 3 ends x 2 dials = 90 cells; script newkinds2.py
Kinds: mono = the monotone gate (base); knn = 60-neighbour distance-weighted vote on a 12-axis PCA embedding of the standardised inputs; gp = RBF kernel (Nystroem 300) logistic, i.e. a kernel/GP-style small-set model; regime = 4-state diagonal Gaussian mixture on the desk/range inputs + time of day + T_over_R, its state probabilities added as inputs to the monotone gate (the hidden-state regime model, unsupervised, fitted on training months only); perbook = a monotone model per book, scored as percentile within its own book, against the pooled gate. All inputs are the audited causal 43 (no new input).
LOW dial, 8w by end (13w in brackets); base mono in the first row of each group:
| action | kind | 2025-12 | 2026-03 | 2026-06 |
|---|---|---|---|---|
| cut two thirds | mono | -0.6k (+18.0k) | +4.0k (+19.9k) | +9.0k (+24.2k) |
| | knn | -14.6k (-1.9k) | -12.0k (+0.4k) | -15.1k (-2.4k) |
| | gp | -14.4k (-6.7k) | -7.5k (-2.4k) | -8.7k (+2.4k) |
| | regime | -3.4k (+10.2k) | -5.2k (+8.7k) | +9.9k (+22.7k) |
| | perbook | -2.4k (+9.9k) | -5.2k (+4.9k) | -9.6k (+4.7k) |
| tighten -0.25R | mono | +7.0k (+23.2k) | +6.8k (+30.5k) | +14.5k (+33.8k) |
| | knn | -31.8k (-14.5k) | -30.9k (-12.9k) | -22.3k (+5.0k) |
| | gp | -25.0k (-16.9k) | -17.4k (-10.7k) | -15.4k (+6.0k) |
| | regime | +9.9k (+24.6k) | +8.4k (+27.7k) | +11.9k (+31.8k) |
| | perbook | -3.0k (+9.5k) | -6.7k (+13.3k) | -12.0k (+2.3k) |
| tighten -0.75R | mono | -2.5k (+6.3k) | +3.3k (+17.6k) | +2.3k (+13.3k) |
| | knn | -2.0k (-0.8k) | -2.8k (-3.4k) | -1.5k (-0.9k) |
| | gp | -2.5k (+3.9k) | -4.2k (-0.1k) | -1.9k (+8.9k) |
| | regime | -1.7k (+5.7k) | +3.6k (+13.0k) | +3.5k (+13.9k) |
| | perbook | +1.3k (+12.9k) | -2.1k (+11.3k) | +0.6k (+11.5k) |
Reading: nothing beats the monotone gate on both 13w and 8w in at least 2 of 3 ends, so no flag files. kNN and kernel models are negative over 8 weeks in every action at LOW. Per-book models lose to the pooled gate (8w negative in 2 of 3 ends for cut two thirds and tighten -0.25R). The regime-probability gate is the only near-tie: tighten -0.25R LOW is ahead of mono on 8w in 2 of 3 ends (+9.9k vs +7.0k, +8.4k vs +6.8k) but ahead on 13w in only 1 (+24.6k vs +23.2k); the differences are 1-3k, inside the noise of one table, and cut two thirds with regime is behind in 2 of 3 ends. Not offered. MEDIUM is negative over 8 weeks for nearly every kind, consistent with EX-GATE's K15 finding that MEDIUM fails.
Not yet run: the offline doubly-robust contextual bandit on the cut-fraction choice (none / third / half / two thirds).
