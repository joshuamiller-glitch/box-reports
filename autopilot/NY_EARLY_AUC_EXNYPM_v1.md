# NY_EARLY_AUC_EXNYPM_v1 (EX-NYPM, 14 Dec 2026): causal early AUC of the NY cut3_v0b committees and fire-time statistics
How the earlier AUCs were computed: PER-SECOND, out-of-fold, over all rows of all trades against the forward label h300 (the open result reaches -1 R within the next 300 s, from the prints). Not a trade-level mean/max, so not look-ahead of the EX-LON kind. They are weighted to long trades and later seconds. CAUTION: h300 is easy to rank when the open result is already near -1 R (the open result is an input), so a high AUC here is largely 'how close to the stop is it now'; it does not show that the committee knows early which trade will fail.
## Per-second AUC against h300, by trade age (out of fold; committee stack and members)
### NY PM
| rows | n | base rate | committee | trees h300 | anchor | Mahalanobis | kNN |
|---|---|---|---|---|---|---|---|
| all rows | 3050201 | 0.03 | 0.9299 | 0.9139 | 0.9264 | 0.9052 | 0.9018 |
| t<=60 | 202905 | 0.051 | 0.907 | 0.8745 | 0.8955 | 0.9018 | 0.8707 |
| t<=120 | 387490 | 0.048 | 0.9128 | 0.8798 | 0.9044 | 0.9025 | 0.8792 |
| t<=300 | 864095 | 0.045 | 0.9202 | 0.8952 | 0.9137 | 0.9032 | 0.8867 |
| t in 300..1800 | 2186106 | 0.025 | 0.9315 | 0.9215 | 0.93 | 0.9051 | 0.9063 |
| 2026 t<=300 | 315741 | 0.058 | 0.9127 | | | | |
| one row per trade at t=30 | 3378 | 0.051 | 0.908 | | | | |
| one row per trade at t=60 | 3221 | 0.046 | 0.9101 | | | | |
| one row per trade at t=120 | 2961 | 0.045 | 0.9296 | | | | |
| one row per trade at t=300 | 2400 | 0.041 | 0.9349 | | | | |
### NY AM
| rows | n | base rate | committee | trees h300 | anchor | Mahalanobis | kNN |
|---|---|---|---|---|---|---|---|
| all rows | 4187839 | 0.052 | 0.9206 | 0.9083 | 0.9168 | 0.8845 | 0.9006 |
| t<=60 | 440262 | 0.055 | 0.8667 | 0.8463 | 0.8611 | 0.845 | 0.8351 |
| t<=120 | 801980 | 0.057 | 0.8842 | 0.8661 | 0.8788 | 0.8599 | 0.8572 |
| t<=300 | 1623196 | 0.059 | 0.9032 | 0.8898 | 0.8986 | 0.8747 | 0.878 |
| t in 300..1800 | 2564643 | 0.048 | 0.9313 | 0.9198 | 0.9288 | 0.8958 | 0.9144 |
| 2026 t<=300 | 648472 | 0.087 | 0.8799 | | | | |
| one row per trade at t=30 | 7317 | 0.055 | 0.8654 | | | | |
| one row per trade at t=60 | 6596 | 0.056 | 0.8908 | | | | |
| one row per trade at t=120 | 5546 | 0.061 | 0.9084 | | | | |
| one row per trade at t=300 | 3798 | 0.06 | 0.9031 | | | | |
## Fire-time statistics, 2026, plain vote on lines_vote (3 of 5, K 5), out of fold
precision = share of fired trades that are base full stops (pnl <= -0.8 R) against the base rate; the last four columns give the same stop rate by the open result AT the fire second (no hindsight).
| session | dial | fired / trades | base stop rate | precision | fires in first 60 s | fires in first 300 s | stop rate, fires in first 300 s | open >= 0 R | -0.5..0 R | -1..-0.5 R | <= -1 R |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NY PM | LOW | 262 / 1343 | 0.148 | 0.569 | 0.359 | 0.653 | 0.52 | 0.222 (n 9) | 0.467 (n 105) | 0.66 (n 147) | 1.0 (n 1) |
| NY PM | MEDIUM | 490 / 1343 | 0.148 | 0.371 | 0.504 | 0.743 | 0.343 | 0.179 (n 78) | 0.341 (n 287) | 0.56 (n 125) | None (n 0) |
| NY PM | HIGH | 715 / 1343 | 0.148 | 0.266 | 0.631 | 0.806 | 0.262 | 0.138 (n 203) | 0.298 (n 449) | 0.444 (n 63) | None (n 0) |
| NY AM | LOW | 466 / 3674 | 0.131 | 0.781 | 0.185 | 0.652 | 0.711 | None (n 0) | 0.25 (n 32) | 0.818 (n 428) | 1.0 (n 6) |
| NY AM | MEDIUM | 884 / 3674 | 0.131 | 0.502 | 0.378 | 0.756 | 0.443 | 0.0 (n 10) | 0.354 (n 424) | 0.653 (n 450) | None (n 0) |
| NY AM | HIGH | 1304 / 3674 | 0.131 | 0.354 | 0.561 | 0.848 | 0.319 | 0.074 (n 122) | 0.319 (n 913) | 0.599 (n 269) | None (n 0) |
## Reading
The committees are early in clock time (65-85% of fires come within 300 s of the fill; at LOW 18-36% within 60 s). The precision of 0.57 (NY PM) and 0.78 (NY AM) at LOW is conditional on firing mainly when the open result is already -0.5 to -1 R: there the stop rate among fires is 0.66 and 0.82. When a fire happens with the open result at or above -0.5 R the stop rate is 0.2-0.47 (NY PM) and 0-0.35 (NY AM), only above the 0.13-0.15 base rate. Labels, not tests; the exact value is EX-GATE's row.
