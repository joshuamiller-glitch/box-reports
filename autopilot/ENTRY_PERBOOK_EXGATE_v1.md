# ENTRY_PERBOOK_EXGATE_v1 (EX-GATE, per-book entry fits, job 1; run on box 1 under /mnt/l2/l2vast/_exgate_box1/; 792 tasks, 792 finished, 20 book x label cells skipped (too few rows or positives; listed below); research only; DRAFT book types)
Method: one model per BOOK (own 77-input table rows), 6 families (LightGBM default, extra-trees, random forest, logistic, spline-additive, XGBoost), 3 seeds, labels FULLSTOP (-1 R stop) and A2, the same temporal split as the pooled sweeps (train before 2026-03-30 Asia / 2026-02-19 NY AM / 2025-12-16 NY PM / 2026-03-03 London), lines frozen from the training out-of-fold scores at a flag-rate target of 8 per 100 of the book's training entries (the flag rate on the later entries is higher: the base stop rates rose). Numbers are means over families and seeds at that line; 'best family' = the best family's mean over seeds. Full rows: ENTRY_PERBOOK_ALL_EXGATE_v1.csv, summary ENTRY_PERBOOK_SUMMARY_EXGATE_v1.csv.
## Held-out right share of the flagged against the BOOK'S OWN base (lift) - label FULLSTOP
| session | book | test entries | base | right (mean of 6 families) | best family | lift | AUC | last six months right |
|---|---|---|---|---|---|---|---|---|
| NY PM | NP-DOW | 223 | 0.287 | 0.520 | 0.621 | 1.81 | 0.731 | 0.574 |
| NY PM | NP-DELTA (draft fade) | 373 | 0.346 | 0.486 | 0.571 | 1.41 | 0.647 | 0.477 |
| Asia | AS-PNF | 294 | 0.398 | 0.522 | 0.615 | 1.31 | 0.609 | 0.514 |
| Asia | AS-FADE | 716 | 0.263 | 0.340 | 0.355 | 1.30 | 0.598 | 0.381 |
| NY AM | NY-FIB (draft fade) | 290 | 0.331 | 0.422 | 0.500 | 1.28 | 0.630 | 0.438 |
| NY AM | konma04 | 361 | 0.299 | 0.367 | 0.411 | 1.23 | 0.583 | 0.419 |
| London | kolnb09 | 255 | 0.259 | 0.315 | 0.667 | 1.22 | 0.515 | 0.233 |
| NY AM | NY-OFI | 174 | 0.638 | 0.758 | 0.844 | 1.19 | 0.652 | 0.695 |
| Asia | KO-FIB | 329 | 0.675 | 0.781 | 0.838 | 1.16 | 0.595 | 0.791 |
| NY AM | NY-NODE (draft fade) | 135 | 0.578 | 0.638 | 0.725 | 1.10 | 0.594 | 0.643 |
| NY PM | KO-NPA04 | 289 | 0.384 | 0.404 | 0.476 | 1.05 | 0.545 | 0.391 |
| NY AM | konmc01 | 133 | 0.188 | 0.175 | 0.241 | 0.93 | 0.555 | 0.259 |
A2 rows: Asia AS-FADE 0.252 (base 0.191), AS-PNF 0.149 (0.153), KO-FIB 0.346 (0.328); NY AM NY-FIB 0.279, NY-OFI 0.376 (0.345), konma04 0.340 (0.277), NY-NODE 0.306, konmc01 0.175 (0.188); NY PM NP-DELTA 0.346 (0.271), NP-DOW 0.249 (0.175), KO-NPA04 0.273 (0.270); London kolnb09 0.254 (0.239).
Family means (AUC / right): extra-trees 0.591 / 0.378, spline-additive 0.586 / 0.392, random forest 0.582 / 0.376, logistic 0.577 / 0.396, XGBoost 0.569 / 0.370, LightGBM default 0.567 / 0.355: the same ordering as the pooled sweeps.
## Skipped (stated, not omitted): Asia AS-RSI, KO-FADE, KO-RVWB, KO-V3B16 (both labels; 88-423 test entries, 15-39 positives), London LO-BOND and LO-CRUDE (15-20 positives), NY AM KO-NK2, NY-BOLL, NY-EMA (the draft fades NY-BOLL / NY-EMA have 40-46 training entries before the split), NY PM NP-BOND (0 positives).
## READ
Within a book the model's lift on the full-stop label is modest (1.0-1.4 for most books; 1.8 for NP-DOW, the one clear read) and the best-of-6 family is flattered by 0.05-0.4 in the small books (London kolnb09 0.667 against a mean of 0.315 on 255 entries). A per-book fit does not rescue the books that the pooled model ignores: the lift sits where the books' own stop rates already differ (KO-FIB, NY-OFI, NP-DOW). NOT measured: money; the 5-per-100 floor on the flag rates in the later period (the flagged shares reach 25-57 per 100 of the book's entries because the stop rates rose after the training period).
