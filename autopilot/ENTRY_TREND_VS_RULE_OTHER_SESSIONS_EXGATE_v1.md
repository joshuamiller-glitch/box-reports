# ENTRY_TREND_VS_RULE_OTHER_SESSIONS_EXGATE_v1 (EX-GATE, 1805Z table for London, NY AM and NY PM; counts and shares only; DRAFT book types, relay to confirm; EX-NYPM's own fits for NY AM / NY PM follow in his format)
Same method as ENTRY_TREND_VS_RULE_ASIA_EXGATE_v1.md: non-fade books (draft: London all three books; NY AM NY-OFI, NY-EMA, konma04, konmc01, KO-NK2; NY PM NP-DOW, KO-NPA04, NP-BOND; NP-DELTA, NY-FIB, NY-NODE, NY-BOLL classed as fades and left out); label 'full stop' = the bare trade ends at its original -1 R stop (V2b lab_full_stop); rule = entry against the 3-minute Supertrend (ATR 70 x 1.5, no setting searched); model = mean of LightGBM and logistic on the session's entry inputs (the 79-input layout), scored OUT OF FOLD (5 folds by entry month) on the same entries; 'same flag count' = the exact top-k of raw model scores, k = the rule's count in that period; the three last rows are the model at lines giving 5 / 8 / 12 flags per 100 of ALL entries of the session (lines from the out-of-fold odds; hand-set grid, not a pack). (a) full-stop share of flagged; (b) share of all full-stop entries caught; (c) target trades flagged (the cost). Test: model better on (a) and (b) and not worse on (c), last six months as well as pooled.
## NY AM  (the model WINS the like-with-like test)
#### non-fade books (base full-stop rate: last six months 0.328, pooled 0.267)
| row | period | entries | flagged (per 100) | (a) full-stop share of flagged | 80% lower band | (b) share of all full-stop entries caught | (c) target trades flagged |
|---|---|---|---|---|---|---|---|
| RULE: 3-minute trail, ATR 70 x 1.5 | last six months | 545 | 163 (29.9) | 0.368 | 0.321 | 0.335 | 79 of 280 (0.282) |
| MODEL, same flag count as the rule | last six months | 545 | 163 (29.9) | 0.503 | 0.453 | 0.458 | 49 of 280 (0.175) |
| model at line at 5 flags per 100 of all entries line 0.6316 | last six months | 545 | 46 (8.4) | 0.717 | 0.626 | 0.184 | 0 of 280 (0.000) |
| model at line at 8 flags per 100 line 0.5556 | last six months | 545 | 68 (12.5) | 0.647 | 0.570 | 0.246 | 4 of 280 (0.014) |
| model at line at 12 flags per 100 line 0.5090 | last six months | 545 | 95 (17.4) | 0.600 | 0.534 | 0.318 | 11 of 280 (0.039) |
| RULE: 3-minute trail, ATR 70 x 1.5 | pooled | 2697 | 802 (29.7) | 0.302 | 0.281 | 0.336 | 348 of 1276 (0.273) |
| MODEL, same flag count as the rule | pooled | 2697 | 802 (29.7) | 0.499 | 0.476 | 0.556 | 205 of 1276 (0.161) |
| model at line at 5 flags per 100 of all entries line 0.6316 | pooled | 2697 | 183 (6.8) | 0.732 | 0.688 | 0.186 | 2 of 1276 (0.002) |
| model at line at 8 flags per 100 line 0.5556 | pooled | 2697 | 278 (10.3) | 0.665 | 0.628 | 0.257 | 10 of 1276 (0.008) |
| model at line at 12 flags per 100 line 0.5090 | pooled | 2697 | 375 (13.9) | 0.624 | 0.591 | 0.325 | 24 of 1276 (0.019) |
At the rule's flag count (29.9 per 100) the model is better on (a) (0.499 against 0.302 pooled; 0.503 against 0.368 last six months), better on (b) (0.556 against 0.336; 0.458 against 0.335) and better on (c) (16% of target trades flagged against 27%; 17.5% against 28%). At its own lines (6.8 / 10.3 / 13.9 flags per 100) the flagged entries are full stops 0.73 / 0.67 / 0.62 of the time pooled (last six months 0.72 / 0.65 / 0.60) with 0.2-2% of the target trades flagged.
## London  (the rule is WORSE than no flag; the model's gain is at its own lines only)
#### non-fade books (base full-stop rate: last six months 0.096, pooled 0.079)
| row | period | entries | flagged (per 100) | (a) full-stop share of flagged | 80% lower band | (b) share of all full-stop entries caught | (c) target trades flagged |
|---|---|---|---|---|---|---|---|
| RULE: 3-minute trail, ATR 70 x 1.5 | last six months | 594 | 201 (33.8) | 0.085 | 0.063 | 0.298 | 35 of 130 (0.269) |
| MODEL, same flag count as the rule | last six months | 594 | 201 (33.8) | 0.204 | 0.170 | 0.719 | 88 of 130 (0.677) |
| model at line at 5 flags per 100 of all entries line 0.2546 | last six months | 594 | 68 (11.4) | 0.324 | 0.256 | 0.386 | 41 of 130 (0.315) |
| model at line at 8 flags per 100 line 0.2546 | last six months | 594 | 68 (11.4) | 0.324 | 0.256 | 0.386 | 41 of 130 (0.315) |
| model at line at 12 flags per 100 line 0.2116 | last six months | 594 | 114 (19.2) | 0.289 | 0.238 | 0.579 | 64 of 130 (0.492) |
| RULE: 3-minute trail, ATR 70 x 1.5 | pooled | 2800 | 1157 (41.3) | 0.072 | 0.063 | 0.377 | 194 of 559 (0.347) |
| MODEL, same flag count as the rule | pooled | 2800 | 1157 (41.3) | 0.161 | 0.147 | 0.845 | 433 of 559 (0.775) |
| model at line at 5 flags per 100 of all entries line 0.2546 | pooled | 2800 | 317 (11.3) | 0.274 | 0.244 | 0.395 | 190 of 559 (0.340) |
| model at line at 8 flags per 100 line 0.2546 | pooled | 2800 | 317 (11.3) | 0.274 | 0.244 | 0.395 | 190 of 559 (0.340) |
| model at line at 12 flags per 100 line 0.2116 | pooled | 2800 | 506 (18.1) | 0.251 | 0.227 | 0.577 | 274 of 559 (0.490) |
The rule blocks 34-41% of London entries, which end at the full stop LESS often (0.072 / 0.085) than the base (0.079 / 0.096): no value. At the same flag count the model is better on (a) and (b) but flags 68-78% of the target trades (cost: flagging 41 of every 100 entries unavoidably flags most target trades). At its own lines (11.3 per 100) it flags entries that are full stops 0.27-0.32 of the time against a base of 0.08-0.10 (lift 3), catching 0.39 of the full stops and 0.32-0.34 of the target trades: a lead, nowhere near a 0.70 share.
## NY PM  (non-fade = NP-DOW, KO-NPA04, NP-BOND only; 1,723 entries)
#### non-fade books (base full-stop rate: last six months 0.267, pooled 0.237)
| row | period | entries | flagged (per 100) | (a) full-stop share of flagged | 80% lower band | (b) share of all full-stop entries caught | (c) target trades flagged |
|---|---|---|---|---|---|---|---|
| RULE: 3-minute trail, ATR 70 x 1.5 | last six months | 285 | 158 (55.4) | 0.259 | 0.217 | 0.539 | 35 of 75 (0.467) |
| MODEL, same flag count as the rule | last six months | 285 | 158 (55.4) | 0.418 | 0.369 | 0.868 | 57 of 75 (0.760) |
| model at line at 5 flags per 100 of all entries line 0.4951 | last six months | 285 | 33 (11.6) | 0.394 | 0.292 | 0.171 | 18 of 75 (0.240) |
| model at line at 8 flags per 100 line 0.4670 | last six months | 285 | 68 (23.9) | 0.485 | 0.409 | 0.434 | 30 of 75 (0.400) |
| model at line at 12 flags per 100 line 0.4670 | last six months | 285 | 68 (23.9) | 0.485 | 0.409 | 0.434 | 30 of 75 (0.400) |
| RULE: 3-minute trail, ATR 70 x 1.5 | pooled | 1723 | 875 (50.8) | 0.225 | 0.208 | 0.483 | 117 of 357 (0.328) |
| MODEL, same flag count as the rule | pooled | 1723 | 875 (50.8) | 0.385 | 0.364 | 0.826 | 314 of 357 (0.880) |
| model at line at 5 flags per 100 of all entries line 0.4951 | pooled | 1723 | 103 (6.0) | 0.476 | 0.414 | 0.120 | 46 of 357 (0.129) |
| model at line at 8 flags per 100 line 0.4670 | pooled | 1723 | 236 (13.7) | 0.470 | 0.429 | 0.272 | 99 of 357 (0.277) |
| model at line at 12 flags per 100 line 0.4670 | pooled | 1723 | 236 (13.7) | 0.470 | 0.429 | 0.272 | 99 of 357 (0.277) |
The rule blocks 51-55% of the non-fade NY PM entries, full-stop share of the blocked 0.225 (pooled) / 0.259 (last six months). The model at the same count is better on (a) and (b) (0.385 against 0.225; 0.418 against 0.259) but worse on (c) (88% of the target trades flagged against 33%; 76% against 47%): by the stated test it does not beat the rule. At its own lines (11.6 and 23.9 per 100 in the last six months) the right share is 0.39-0.49 with 24-40% of the target trades flagged.
## How each model line was set; not measured
Lines: see the method line; no search over the rule's settings. These tables use out-of-fold scores of a model with all 79 inputs but NOT frozen packs; they read the same unseen entries as the rule. NOT measured: money; live 3-minute trail; the NY books by EX-NYPM's own fits; sessions' fade books (job B).
