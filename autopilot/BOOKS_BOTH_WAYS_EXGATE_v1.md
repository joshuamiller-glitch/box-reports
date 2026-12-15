# BOOKS_BOTH_WAYS_EXGATE_v1 (EX-GATE, 20:16Z; the 'both ways' per-book table of the 1922Z item 4; research only; Josh rules on the book type from it)
WHAT IS MEASURED. For each book: (iii) the 3-minute trail rule's own row first (the rule blocks the entry against the trail; label = the bare trade ends at its original stop); (i) the FADE-MODEL view: the LightGBM + logistic pair trained on the session's fade books (Asia: AS-FADE, KO-FADE, KO-FIB, AS-PNF, AS-RSI, KO-RVWB; NY AM: NY-FIB, NY-NODE, NY-BOLL; NY PM: KO-NPA04, NP-DELTA) with the pack's inputs, scored on the book; (ii) the NON-FADE-MODEL view: the same pair trained on the session's non-fade books (NY AM: the pack's books, the book never in training; NY PM: NP-BOND, NP-DOW; Asia: the shipped pack's scope = all Asia books, KO-FIB included, because only one Asia non-fade book exists). For each view: the model at the rule's exact flag count (like-with-like a / b / c: a = full-stop share of flagged, b = share of all full-stop entries caught, c = share of target trades flagged, lower is better) and the model at the 5-per-100 and 10-per-100 floor lines of the book's own entries; right share is shown raw and shrunk (k = 25) toward the book's base rate. Entry-month = 5 folds by month inside the training scope; temporal = trained before the session's cut date (Asia 2026-03-30, NY AM 2026-02-19, NY PM 2025-12-16), tested after. Lines at 5 / 10 per 100 are the top-k of the same scores (frozen on the evaluated set; the scores are out-of-fold). Last six months first; samples are small (a book has 60-230 entries in the last six months): treat differences under about 0.05 as noise.
NOT MEASURED: Wilson intervals and seeds (single fit per cell, seed 7); dial lines of a pack for these books (none exists for the fade books).
## One line per book (pooled; rule row first)
- KO-FIB (rule flags 13-17 per 100, rule right 0.63-0.73 vs base 0.548): both views beat the rule on a and b at the rule's count (right 0.80 vs 0.63-0.73; caught 0.16-0.25 vs 0.14-0.19) but flag more target trades pooled (c 0.17-0.28 vs 0.14-0.15); at the 5 / 10 floor lines right 0.79-0.82 (shrunk 0.73-0.74). The two views are close.
- NY-FIB (rule 18-21 per 100, right 0.33-0.36 vs base 0.289): the fade view beats the rule pooled in the entry-month fold (right 0.473 vs 0.363, caught 0.350 vs 0.268, c 0.247 vs 0.228) but in the temporal last six months the model at the rule count is worse than the rule (0.367 vs 0.433); the non-fade view is worse than the fade view in every temporal row. Mixed: no stable gain.
- NY-NODE (rule 22-28 per 100, right 0.46-0.82; no target on this book, c = 0): the rule is hard to beat: entry-month pooled fade view right 0.625 vs 0.464, caught 0.355 vs 0.264; temporal pooled 0.763 vs 0.737 (a tie); the non-fade view is worse than the rule.
- NY-BOLL: rule flags 2.5 per 100 (6 of 240 entries; 1 of 97 in the temporal last six months): below the 5-per-100 floor; not measurable. The models at the floor lines flag 5-24 entries with right share 0.1-0.3 (base 0.129): nothing.
- NP-DELTA (rule blocks 47-53 per 100 of entries; rule right 0.27-0.31 vs base 0.315): both views beat the rule on a and b at the rule's count (right 0.41-0.48 vs 0.27-0.31; caught 0.59-0.70 vs 0.38-0.48) but flag more target trades (c 0.53-0.66 vs 0.49-0.54); at the 5 / 10 floor lines the fade view reaches right 0.56-0.65 (shrunk 0.45-0.51) with c 0.05-0.12, the lowest target cost of any row: that is the usable row.
- KO-NPA04 (rule blocks 36-46 per 100; right 0.33-0.34 vs base 0.348): at the rule's count both views give 0.38-0.44 vs 0.33 on a, c worse; at the floor lines the non-fade view reaches 0.57-0.64 on 7-14 flags (shrunk 0.42-0.47), the fade view 0.36-0.43 on 7-39 flags: small samples; no stable gain.
## Full table (csv: BOOKS_BOTH_WAYS_EXGATE_v1.csv)
| book | fold | period | model | row | entries | flags | per 100 | right | right shrunk k=25 | b caught | c target flagged |
|---|---|---|---|---|---|---|---|---|---|---|---|
| KO-FIB | temporal | last six months | rule | 3-minute rule | 228 | 28 | 12.3 | 0.643 | 0.677 | 0.110 | 0.207 |
| KO-FIB | temporal | last six months | fade model | model at the rule count | 228 | 28 | 12.3 | 0.786 | 0.752 | 0.135 | 0.207 |
| KO-FIB | temporal | last six months | fade model | model at 5 per 100 (floor line) | 228 | 11 | 4.8 | 0.909 | 0.774 | 0.061 | 0.034 |
| KO-FIB | temporal | last six months | fade model | model at 10 per 100 (floor line) | 228 | 23 | 10.1 | 0.826 | 0.768 | 0.117 | 0.138 |
| KO-FIB | temporal | last six months | non-fade model | model at the rule count | 228 | 28 | 12.3 | 0.786 | 0.752 | 0.135 | 0.207 |
| KO-FIB | temporal | last six months | non-fade model | model at 5 per 100 (floor line) | 228 | 11 | 4.8 | 0.909 | 0.774 | 0.061 | 0.034 |
| KO-FIB | temporal | last six months | non-fade model | model at 10 per 100 (floor line) | 228 | 23 | 10.1 | 0.783 | 0.747 | 0.110 | 0.172 |
| KO-FIB | temporal | pooled | rule | 3-minute rule | 327 | 44 | 13.5 | 0.727 | 0.710 | 0.144 | 0.149 |
| KO-FIB | temporal | pooled | fade model | model at the rule count | 327 | 44 | 13.5 | 0.795 | 0.753 | 0.158 | 0.170 |
| KO-FIB | temporal | pooled | fade model | model at 5 per 100 (floor line) | 327 | 16 | 4.9 | 0.812 | 0.731 | 0.059 | 0.043 |
| KO-FIB | temporal | pooled | fade model | model at 10 per 100 (floor line) | 327 | 33 | 10.1 | 0.788 | 0.741 | 0.117 | 0.128 |
| KO-FIB | temporal | pooled | non-fade model | model at the rule count | 327 | 44 | 13.5 | 0.795 | 0.753 | 0.158 | 0.170 |
| KO-FIB | temporal | pooled | non-fade model | model at 5 per 100 (floor line) | 327 | 16 | 4.9 | 0.812 | 0.731 | 0.059 | 0.043 |
| KO-FIB | temporal | pooled | non-fade model | model at 10 per 100 (floor line) | 327 | 33 | 10.1 | 0.788 | 0.741 | 0.117 | 0.128 |
| KO-FIB | entry-month | last six months | rule | 3-minute rule | 228 | 28 | 12.3 | 0.643 | 0.677 | 0.110 | 0.207 |
| KO-FIB | entry-month | last six months | fade model | model at the rule count | 228 | 28 | 12.3 | 0.821 | 0.771 | 0.141 | 0.172 |
| KO-FIB | entry-month | last six months | fade model | model at 5 per 100 (floor line) | 228 | 11 | 4.8 | 0.909 | 0.774 | 0.061 | 0.034 |
| KO-FIB | entry-month | last six months | fade model | model at 10 per 100 (floor line) | 228 | 23 | 10.1 | 0.870 | 0.789 | 0.123 | 0.103 |
| KO-FIB | entry-month | last six months | non-fade model | model at the rule count | 228 | 28 | 12.3 | 0.893 | 0.809 | 0.153 | 0.103 |
| KO-FIB | entry-month | last six months | non-fade model | model at 5 per 100 (floor line) | 228 | 11 | 4.8 | 0.818 | 0.746 | 0.055 | 0.069 |
| KO-FIB | entry-month | last six months | non-fade model | model at 10 per 100 (floor line) | 228 | 23 | 10.1 | 0.870 | 0.789 | 0.123 | 0.103 |
| KO-FIB | entry-month | pooled | rule | 3-minute rule | 1005 | 168 | 16.7 | 0.631 | 0.620 | 0.192 | 0.137 |
| KO-FIB | entry-month | pooled | fade model | model at the rule count | 1005 | 168 | 16.7 | 0.804 | 0.770 | 0.245 | 0.284 |
| KO-FIB | entry-month | pooled | fade model | model at 5 per 100 (floor line) | 1005 | 50 | 5.0 | 0.820 | 0.729 | 0.074 | 0.078 |
| KO-FIB | entry-month | pooled | fade model | model at 10 per 100 (floor line) | 1005 | 100 | 10.0 | 0.790 | 0.742 | 0.143 | 0.196 |
| KO-FIB | entry-month | pooled | non-fade model | model at the rule count | 1005 | 168 | 16.7 | 0.786 | 0.755 | 0.240 | 0.304 |
| KO-FIB | entry-month | pooled | non-fade model | model at 5 per 100 (floor line) | 1005 | 50 | 5.0 | 0.820 | 0.729 | 0.074 | 0.078 |
| KO-FIB | entry-month | pooled | non-fade model | model at 10 per 100 (floor line) | 1005 | 100 | 10.0 | 0.780 | 0.734 | 0.142 | 0.196 |
| NY-FIB | temporal | last six months | rule | 3-minute rule | 163 | 30 | 18.4 | 0.433 | 0.384 | 0.245 | 0.174 |
| NY-FIB | temporal | last six months | fade model | model at the rule count | 163 | 30 | 18.4 | 0.367 | 0.348 | 0.208 | 0.261 |
| NY-FIB | temporal | last six months | fade model | model at 5 per 100 (floor line) | 163 | 8 | 4.9 | 0.625 | 0.398 | 0.094 | 0.043 |
| NY-FIB | temporal | last six months | fade model | model at 10 per 100 (floor line) | 163 | 16 | 9.8 | 0.375 | 0.345 | 0.113 | 0.130 |
| NY-FIB | temporal | last six months | non-fade model | model at the rule count | 163 | 30 | 18.4 | 0.300 | 0.311 | 0.170 | 0.290 |
| NY-FIB | temporal | last six months | non-fade model | model at 5 per 100 (floor line) | 163 | 8 | 4.9 | 0.500 | 0.368 | 0.075 | 0.058 |
| NY-FIB | temporal | last six months | non-fade model | model at 10 per 100 (floor line) | 163 | 16 | 9.8 | 0.312 | 0.320 | 0.094 | 0.145 |
| NY-FIB | temporal | pooled | rule | 3-minute rule | 290 | 52 | 17.9 | 0.327 | 0.328 | 0.177 | 0.228 |
| NY-FIB | temporal | pooled | fade model | model at the rule count | 290 | 52 | 17.9 | 0.404 | 0.380 | 0.219 | 0.236 |
| NY-FIB | temporal | pooled | fade model | model at 5 per 100 (floor line) | 290 | 14 | 4.8 | 0.571 | 0.417 | 0.083 | 0.049 |
| NY-FIB | temporal | pooled | fade model | model at 10 per 100 (floor line) | 290 | 29 | 10.0 | 0.448 | 0.394 | 0.135 | 0.114 |
| NY-FIB | temporal | pooled | non-fade model | model at the rule count | 290 | 52 | 17.9 | 0.308 | 0.315 | 0.167 | 0.268 |
| NY-FIB | temporal | pooled | non-fade model | model at 5 per 100 (floor line) | 290 | 14 | 4.8 | 0.429 | 0.366 | 0.062 | 0.065 |
| NY-FIB | temporal | pooled | non-fade model | model at 10 per 100 (floor line) | 290 | 29 | 10.0 | 0.310 | 0.320 | 0.094 | 0.146 |
| NY-FIB | entry-month | last six months | rule | 3-minute rule | 163 | 30 | 18.4 | 0.433 | 0.384 | 0.245 | 0.174 |
| NY-FIB | entry-month | last six months | fade model | model at the rule count | 163 | 30 | 18.4 | 0.533 | 0.439 | 0.302 | 0.174 |
| NY-FIB | entry-month | last six months | fade model | model at 5 per 100 (floor line) | 163 | 8 | 4.9 | 0.250 | 0.307 | 0.038 | 0.087 |
| NY-FIB | entry-month | last six months | fade model | model at 10 per 100 (floor line) | 163 | 16 | 9.8 | 0.312 | 0.320 | 0.094 | 0.145 |
| NY-FIB | entry-month | last six months | non-fade model | model at the rule count | 163 | 30 | 18.4 | 0.367 | 0.348 | 0.208 | 0.261 |
| NY-FIB | entry-month | last six months | non-fade model | model at 5 per 100 (floor line) | 163 | 8 | 4.9 | 0.500 | 0.368 | 0.075 | 0.058 |
| NY-FIB | entry-month | last six months | non-fade model | model at 10 per 100 (floor line) | 163 | 16 | 9.8 | 0.438 | 0.369 | 0.132 | 0.130 |
| NY-FIB | entry-month | pooled | rule | 3-minute rule | 852 | 182 | 21.4 | 0.363 | 0.354 | 0.268 | 0.228 |
| NY-FIB | entry-month | pooled | fade model | model at the rule count | 852 | 182 | 21.4 | 0.473 | 0.450 | 0.350 | 0.247 |
| NY-FIB | entry-month | pooled | fade model | model at 5 per 100 (floor line) | 852 | 43 | 5.0 | 0.535 | 0.444 | 0.093 | 0.060 |
| NY-FIB | entry-month | pooled | fade model | model at 10 per 100 (floor line) | 852 | 85 | 10.0 | 0.541 | 0.484 | 0.187 | 0.111 |
| NY-FIB | entry-month | pooled | non-fade model | model at the rule count | 852 | 182 | 21.4 | 0.423 | 0.407 | 0.313 | 0.278 |
| NY-FIB | entry-month | pooled | non-fade model | model at 5 per 100 (floor line) | 852 | 43 | 5.0 | 0.488 | 0.415 | 0.085 | 0.066 |
| NY-FIB | entry-month | pooled | non-fade model | model at 10 per 100 (floor line) | 852 | 85 | 10.0 | 0.459 | 0.420 | 0.159 | 0.139 |
| NY-NODE | temporal | last six months | rule | 3-minute rule | 76 | 17 | 22.4 | 0.824 | 0.670 | 0.326 | 0.000 |
| NY-NODE | temporal | last six months | fade model | model at the rule count | 76 | 17 | 22.4 | 0.765 | 0.646 | 0.302 | 0.000 |
| NY-NODE | temporal | last six months | fade model | model at 5 per 100 (floor line) | 76 | 4 | 5.3 | 0.750 | 0.591 | 0.070 | 0.000 |
| NY-NODE | temporal | last six months | fade model | model at 10 per 100 (floor line) | 76 | 8 | 10.5 | 0.750 | 0.610 | 0.140 | 0.000 |
| NY-NODE | temporal | last six months | non-fade model | model at the rule count | 76 | 17 | 22.4 | 0.647 | 0.599 | 0.256 | 0.000 |
| NY-NODE | temporal | last six months | non-fade model | model at 5 per 100 (floor line) | 76 | 4 | 5.3 | 1.000 | 0.626 | 0.093 | 0.000 |
| NY-NODE | temporal | last six months | non-fade model | model at 10 per 100 (floor line) | 76 | 8 | 10.5 | 0.750 | 0.610 | 0.140 | 0.000 |
| NY-NODE | temporal | pooled | rule | 3-minute rule | 134 | 38 | 28.4 | 0.737 | 0.672 | 0.364 | 0.000 |
| NY-NODE | temporal | pooled | fade model | model at the rule count | 134 | 38 | 28.4 | 0.763 | 0.688 | 0.377 | 0.000 |
| NY-NODE | temporal | pooled | fade model | model at 5 per 100 (floor line) | 134 | 7 | 5.2 | 0.857 | 0.636 | 0.078 | 0.000 |
| NY-NODE | temporal | pooled | fade model | model at 10 per 100 (floor line) | 134 | 13 | 9.7 | 0.769 | 0.641 | 0.130 | 0.000 |
| NY-NODE | temporal | pooled | non-fade model | model at the rule count | 134 | 38 | 28.4 | 0.684 | 0.641 | 0.338 | 0.000 |
| NY-NODE | temporal | pooled | non-fade model | model at 5 per 100 (floor line) | 134 | 7 | 5.2 | 0.857 | 0.636 | 0.078 | 0.000 |
| NY-NODE | temporal | pooled | non-fade model | model at 10 per 100 (floor line) | 134 | 13 | 9.7 | 0.769 | 0.641 | 0.130 | 0.000 |
| NY-NODE | entry-month | last six months | rule | 3-minute rule | 76 | 17 | 22.4 | 0.824 | 0.670 | 0.326 | 0.000 |
| NY-NODE | entry-month | last six months | fade model | model at the rule count | 76 | 17 | 22.4 | 0.824 | 0.670 | 0.326 | 0.000 |
| NY-NODE | entry-month | last six months | fade model | model at 5 per 100 (floor line) | 76 | 4 | 5.3 | 1.000 | 0.626 | 0.093 | 0.000 |
| NY-NODE | entry-month | last six months | fade model | model at 10 per 100 (floor line) | 76 | 8 | 10.5 | 0.625 | 0.580 | 0.116 | 0.000 |
| NY-NODE | entry-month | last six months | non-fade model | model at the rule count | 76 | 17 | 22.4 | 0.588 | 0.575 | 0.233 | 0.000 |
| NY-NODE | entry-month | last six months | non-fade model | model at 5 per 100 (floor line) | 76 | 4 | 5.3 | 0.500 | 0.557 | 0.047 | 0.000 |
| NY-NODE | entry-month | last six months | non-fade model | model at 10 per 100 (floor line) | 76 | 8 | 10.5 | 0.500 | 0.550 | 0.093 | 0.000 |
| NY-NODE | entry-month | pooled | rule | 3-minute rule | 457 | 112 | 24.5 | 0.464 | 0.458 | 0.264 | 0.000 |
| NY-NODE | entry-month | pooled | fade model | model at the rule count | 457 | 112 | 24.5 | 0.625 | 0.590 | 0.355 | 0.000 |
| NY-NODE | entry-month | pooled | fade model | model at 5 per 100 (floor line) | 457 | 23 | 5.0 | 0.783 | 0.600 | 0.091 | 0.000 |
| NY-NODE | entry-month | pooled | fade model | model at 10 per 100 (floor line) | 457 | 46 | 10.1 | 0.739 | 0.631 | 0.173 | 0.000 |
| NY-NODE | entry-month | pooled | non-fade model | model at the rule count | 457 | 112 | 24.5 | 0.616 | 0.582 | 0.350 | 0.000 |
| NY-NODE | entry-month | pooled | non-fade model | model at 5 per 100 (floor line) | 457 | 23 | 5.0 | 0.739 | 0.579 | 0.086 | 0.000 |
| NY-NODE | entry-month | pooled | non-fade model | model at 10 per 100 (floor line) | 457 | 46 | 10.1 | 0.674 | 0.588 | 0.157 | 0.000 |
| NY-BOLL | temporal | last six months | rule | 3-minute rule | 97 | 1 | 1.0 | 0.000 | 0.109 | 0.000 | 0.000 |
| NY-BOLL | temporal | last six months | fade model | model at the rule count | 97 | 1 | 1.0 | 0.000 | 0.109 | 0.000 | 0.020 |
| NY-BOLL | temporal | last six months | fade model | model at 5 per 100 (floor line) | 97 | 5 | 5.2 | 0.000 | 0.095 | 0.000 | 0.100 |
| NY-BOLL | temporal | last six months | fade model | model at 10 per 100 (floor line) | 97 | 10 | 10.3 | 0.200 | 0.138 | 0.182 | 0.120 |
| NY-BOLL | temporal | last six months | non-fade model | model at the rule count | 97 | 1 | 1.0 | 0.000 | 0.109 | 0.000 | 0.020 |
| NY-BOLL | temporal | last six months | non-fade model | model at 5 per 100 (floor line) | 97 | 5 | 5.2 | 0.200 | 0.128 | 0.091 | 0.080 |
| NY-BOLL | temporal | last six months | non-fade model | model at 10 per 100 (floor line) | 97 | 10 | 10.3 | 0.100 | 0.110 | 0.091 | 0.160 |
| NY-BOLL | temporal | pooled | rule | 3-minute rule | 194 | 5 | 2.6 | 0.000 | 0.103 | 0.000 | 0.020 |
| NY-BOLL | temporal | pooled | fade model | model at the rule count | 194 | 5 | 2.6 | 0.200 | 0.136 | 0.042 | 0.040 |
| NY-BOLL | temporal | pooled | fade model | model at 5 per 100 (floor line) | 194 | 10 | 5.2 | 0.200 | 0.146 | 0.083 | 0.079 |
| NY-BOLL | temporal | pooled | fade model | model at 10 per 100 (floor line) | 194 | 19 | 9.8 | 0.263 | 0.184 | 0.208 | 0.119 |
| NY-BOLL | temporal | pooled | non-fade model | model at the rule count | 194 | 5 | 2.6 | 0.200 | 0.136 | 0.042 | 0.040 |
| NY-BOLL | temporal | pooled | non-fade model | model at 5 per 100 (floor line) | 194 | 10 | 5.2 | 0.200 | 0.146 | 0.083 | 0.079 |
| NY-BOLL | temporal | pooled | non-fade model | model at 10 per 100 (floor line) | 194 | 19 | 9.8 | 0.211 | 0.161 | 0.167 | 0.139 |
| NY-BOLL | entry-month | last six months | rule | 3-minute rule | 97 | 1 | 1.0 | 0.000 | 0.109 | 0.000 | 0.000 |
| NY-BOLL | entry-month | last six months | fade model | model at the rule count | 97 | 1 | 1.0 | 0.000 | 0.109 | 0.000 | 0.020 |
| NY-BOLL | entry-month | last six months | fade model | model at 5 per 100 (floor line) | 97 | 5 | 5.2 | 0.000 | 0.095 | 0.000 | 0.080 |
| NY-BOLL | entry-month | last six months | fade model | model at 10 per 100 (floor line) | 97 | 10 | 10.3 | 0.100 | 0.110 | 0.091 | 0.140 |
| NY-BOLL | entry-month | last six months | non-fade model | model at the rule count | 97 | 1 | 1.0 | 0.000 | 0.109 | 0.000 | 0.020 |
| NY-BOLL | entry-month | last six months | non-fade model | model at 5 per 100 (floor line) | 97 | 5 | 5.2 | 0.200 | 0.128 | 0.091 | 0.080 |
| NY-BOLL | entry-month | last six months | non-fade model | model at 10 per 100 (floor line) | 97 | 10 | 10.3 | 0.300 | 0.167 | 0.273 | 0.140 |
| NY-BOLL | entry-month | pooled | rule | 3-minute rule | 240 | 6 | 2.5 | 0.167 | 0.136 | 0.032 | 0.016 |
| NY-BOLL | entry-month | pooled | fade model | model at the rule count | 240 | 6 | 2.5 | 0.167 | 0.136 | 0.032 | 0.032 |
| NY-BOLL | entry-month | pooled | fade model | model at 5 per 100 (floor line) | 240 | 12 | 5.0 | 0.167 | 0.141 | 0.065 | 0.071 |
| NY-BOLL | entry-month | pooled | fade model | model at 10 per 100 (floor line) | 240 | 24 | 10.0 | 0.167 | 0.148 | 0.129 | 0.143 |
| NY-BOLL | entry-month | pooled | non-fade model | model at the rule count | 240 | 6 | 2.5 | 0.167 | 0.136 | 0.032 | 0.040 |
| NY-BOLL | entry-month | pooled | non-fade model | model at 5 per 100 (floor line) | 240 | 12 | 5.0 | 0.167 | 0.141 | 0.065 | 0.079 |
| NY-BOLL | entry-month | pooled | non-fade model | model at 10 per 100 (floor line) | 240 | 24 | 10.0 | 0.333 | 0.229 | 0.258 | 0.127 |
| NP-DELTA | temporal | last six months | rule | 3-minute rule | 172 | 82 | 47.7 | 0.268 | 0.284 | 0.379 | 0.487 |
| NP-DELTA | temporal | last six months | fade model | model at the rule count | 172 | 82 | 47.7 | 0.415 | 0.397 | 0.586 | 0.553 |
| NP-DELTA | temporal | last six months | fade model | model at 5 per 100 (floor line) | 172 | 9 | 5.2 | 0.556 | 0.395 | 0.086 | 0.053 |
| NP-DELTA | temporal | last six months | fade model | model at 10 per 100 (floor line) | 172 | 17 | 9.9 | 0.647 | 0.463 | 0.190 | 0.079 |
| NP-DELTA | temporal | last six months | non-fade model | model at the rule count | 172 | 82 | 47.7 | 0.439 | 0.415 | 0.621 | 0.526 |
| NP-DELTA | temporal | last six months | non-fade model | model at 5 per 100 (floor line) | 172 | 9 | 5.2 | 0.444 | 0.366 | 0.069 | 0.066 |
| NP-DELTA | temporal | last six months | non-fade model | model at 10 per 100 (floor line) | 172 | 17 | 9.9 | 0.353 | 0.344 | 0.103 | 0.105 |
| NP-DELTA | temporal | pooled | rule | 3-minute rule | 372 | 175 | 47.0 | 0.314 | 0.318 | 0.426 | 0.510 |
| NP-DELTA | temporal | pooled | fade model | model at the rule count | 372 | 175 | 47.0 | 0.451 | 0.438 | 0.612 | 0.542 |
| NP-DELTA | temporal | pooled | fade model | model at 5 per 100 (floor line) | 372 | 19 | 5.1 | 0.579 | 0.447 | 0.085 | 0.052 |
| NP-DELTA | temporal | pooled | fade model | model at 10 per 100 (floor line) | 372 | 37 | 9.9 | 0.622 | 0.511 | 0.178 | 0.084 |
| NP-DELTA | temporal | pooled | non-fade model | model at the rule count | 372 | 175 | 47.0 | 0.446 | 0.433 | 0.605 | 0.548 |
| NP-DELTA | temporal | pooled | non-fade model | model at 5 per 100 (floor line) | 372 | 19 | 5.1 | 0.632 | 0.470 | 0.093 | 0.045 |
| NP-DELTA | temporal | pooled | non-fade model | model at 10 per 100 (floor line) | 372 | 37 | 9.9 | 0.459 | 0.414 | 0.132 | 0.110 |
| NP-DELTA | entry-month | last six months | rule | 3-minute rule | 172 | 82 | 47.7 | 0.268 | 0.284 | 0.379 | 0.487 |
| NP-DELTA | entry-month | last six months | fade model | model at the rule count | 172 | 82 | 47.7 | 0.439 | 0.415 | 0.621 | 0.553 |
| NP-DELTA | entry-month | last six months | fade model | model at 5 per 100 (floor line) | 172 | 9 | 5.2 | 0.444 | 0.366 | 0.069 | 0.066 |
| NP-DELTA | entry-month | last six months | fade model | model at 10 per 100 (floor line) | 172 | 17 | 9.9 | 0.588 | 0.439 | 0.172 | 0.092 |
| NP-DELTA | entry-month | last six months | non-fade model | model at the rule count | 172 | 82 | 47.7 | 0.476 | 0.443 | 0.672 | 0.513 |
| NP-DELTA | entry-month | last six months | non-fade model | model at 5 per 100 (floor line) | 172 | 9 | 5.2 | 0.444 | 0.366 | 0.069 | 0.039 |
| NP-DELTA | entry-month | last six months | non-fade model | model at 10 per 100 (floor line) | 172 | 17 | 9.9 | 0.412 | 0.367 | 0.121 | 0.105 |
| NP-DELTA | entry-month | pooled | rule | 3-minute rule | 891 | 476 | 53.4 | 0.286 | 0.287 | 0.484 | 0.535 |
| NP-DELTA | entry-month | pooled | fade model | model at the rule count | 891 | 476 | 53.4 | 0.414 | 0.409 | 0.701 | 0.658 |
| NP-DELTA | entry-month | pooled | fade model | model at 5 per 100 (floor line) | 891 | 45 | 5.1 | 0.622 | 0.513 | 0.100 | 0.054 |
| NP-DELTA | entry-month | pooled | fade model | model at 10 per 100 (floor line) | 891 | 89 | 10.0 | 0.562 | 0.508 | 0.178 | 0.120 |
| NP-DELTA | entry-month | pooled | non-fade model | model at the rule count | 891 | 476 | 53.4 | 0.420 | 0.415 | 0.712 | 0.668 |
| NP-DELTA | entry-month | pooled | non-fade model | model at 5 per 100 (floor line) | 891 | 45 | 5.1 | 0.556 | 0.470 | 0.089 | 0.051 |
| NP-DELTA | entry-month | pooled | non-fade model | model at 10 per 100 (floor line) | 891 | 89 | 10.0 | 0.551 | 0.499 | 0.174 | 0.111 |
| KO-NPA04 | temporal | last six months | rule | 3-minute rule | 139 | 64 | 46.0 | 0.328 | 0.341 | 0.404 | 0.467 |
| KO-NPA04 | temporal | last six months | fade model | model at the rule count | 139 | 64 | 46.0 | 0.406 | 0.397 | 0.500 | 0.507 |
| KO-NPA04 | temporal | last six months | fade model | model at 5 per 100 (floor line) | 139 | 7 | 5.0 | 0.429 | 0.386 | 0.058 | 0.053 |
| KO-NPA04 | temporal | last six months | fade model | model at 10 per 100 (floor line) | 139 | 14 | 10.1 | 0.357 | 0.368 | 0.096 | 0.120 |
| KO-NPA04 | temporal | last six months | non-fade model | model at the rule count | 139 | 64 | 46.0 | 0.375 | 0.375 | 0.462 | 0.533 |
| KO-NPA04 | temporal | last six months | non-fade model | model at 5 per 100 (floor line) | 139 | 7 | 5.0 | 0.571 | 0.417 | 0.077 | 0.040 |
| KO-NPA04 | temporal | last six months | non-fade model | model at 10 per 100 (floor line) | 139 | 14 | 10.1 | 0.643 | 0.471 | 0.173 | 0.067 |
| KO-NPA04 | temporal | pooled | rule | 3-minute rule | 289 | 115 | 39.8 | 0.339 | 0.347 | 0.351 | 0.403 |
| KO-NPA04 | temporal | pooled | fade model | model at the rule count | 289 | 115 | 39.8 | 0.435 | 0.426 | 0.450 | 0.444 |
| KO-NPA04 | temporal | pooled | fade model | model at 5 per 100 (floor line) | 289 | 14 | 4.8 | 0.357 | 0.374 | 0.045 | 0.062 |
| KO-NPA04 | temporal | pooled | fade model | model at 10 per 100 (floor line) | 289 | 29 | 10.0 | 0.345 | 0.363 | 0.090 | 0.132 |
| KO-NPA04 | temporal | pooled | non-fade model | model at the rule count | 289 | 115 | 39.8 | 0.435 | 0.426 | 0.450 | 0.438 |
| KO-NPA04 | temporal | pooled | non-fade model | model at 5 per 100 (floor line) | 289 | 14 | 4.8 | 0.643 | 0.477 | 0.081 | 0.035 |
| KO-NPA04 | temporal | pooled | non-fade model | model at 10 per 100 (floor line) | 289 | 29 | 10.0 | 0.621 | 0.511 | 0.162 | 0.076 |
| KO-NPA04 | entry-month | last six months | rule | 3-minute rule | 139 | 64 | 46.0 | 0.328 | 0.341 | 0.404 | 0.467 |
| KO-NPA04 | entry-month | last six months | fade model | model at the rule count | 139 | 64 | 46.0 | 0.422 | 0.408 | 0.519 | 0.467 |
| KO-NPA04 | entry-month | last six months | fade model | model at 5 per 100 (floor line) | 139 | 7 | 5.0 | 0.429 | 0.386 | 0.058 | 0.053 |
| KO-NPA04 | entry-month | last six months | fade model | model at 10 per 100 (floor line) | 139 | 14 | 10.1 | 0.357 | 0.368 | 0.096 | 0.120 |
| KO-NPA04 | entry-month | last six months | non-fade model | model at the rule count | 139 | 64 | 46.0 | 0.422 | 0.408 | 0.519 | 0.480 |
| KO-NPA04 | entry-month | last six months | non-fade model | model at 5 per 100 (floor line) | 139 | 7 | 5.0 | 0.571 | 0.417 | 0.077 | 0.040 |
| KO-NPA04 | entry-month | last six months | non-fade model | model at 10 per 100 (floor line) | 139 | 14 | 10.1 | 0.500 | 0.419 | 0.135 | 0.093 |
| KO-NPA04 | entry-month | pooled | rule | 3-minute rule | 778 | 281 | 36.1 | 0.331 | 0.332 | 0.343 | 0.328 |
| KO-NPA04 | entry-month | pooled | fade model | model at the rule count | 778 | 281 | 36.1 | 0.413 | 0.408 | 0.428 | 0.431 |
| KO-NPA04 | entry-month | pooled | fade model | model at 5 per 100 (floor line) | 778 | 39 | 5.0 | 0.385 | 0.370 | 0.055 | 0.067 |
| KO-NPA04 | entry-month | pooled | fade model | model at 10 per 100 (floor line) | 778 | 78 | 10.0 | 0.372 | 0.366 | 0.107 | 0.134 |
| KO-NPA04 | entry-month | pooled | non-fade model | model at the rule count | 778 | 281 | 36.1 | 0.384 | 0.381 | 0.399 | 0.423 |
| KO-NPA04 | entry-month | pooled | non-fade model | model at 5 per 100 (floor line) | 778 | 39 | 5.0 | 0.410 | 0.386 | 0.059 | 0.062 |
| KO-NPA04 | entry-month | pooled | non-fade model | model at 10 per 100 (floor line) | 778 | 78 | 10.0 | 0.474 | 0.444 | 0.137 | 0.109 |
