# LEAN_VS_FULL_VS_RULE_EXGATE_v1 (EX-GATE, 1922Z JOB 1: the 1805Z like-with-like table with the LEAN pack; counts and shares only; research only; DRAFT book types)
Method as ENTRY_TREND_VS_RULE_*: label 'full stop' = the bare trade ends at its original -1 R stop (V2b lab_full_stop); RULE = entry against the 3-minute Supertrend (ATR 70 x 1.5, unsearched); FULL = the 79-input pack's two members; LEAN = the same two members refit on the 59 / 57 inputs of LEAN_ENTRY_INPUTS_RECIPE_EXGATE_v1.md. Both models take the rule's own flag count (exact top-k). Cells 'a / b / c': (a) full-stop share of the flagged, (b) share of all full-stop entries caught, (c) share of all target trades flagged (lower is better). Folds: 'entry-month' = 5 out-of-fold folds by entry month; 'temporal' = trained before the session's by-date split date (Asia 2026-03-30, NY AM 2026-02-19), read after it. Last six months first. Files: LEAN_DROP_{ASIA,NYAM}_EXGATE_v1.csv (drop-one-group), the in-file tables are quoted below.
## VERDICT: the LEAN pack keeps the gain in Asia and NY AM (and London, NY PM); nothing in the left-out inputs carries it.
### Asia, all books of the session (the pack's scope; base 0.328 last six months, 0.232 pooled)
| folds | period | entries | rule a / b / c | FULL a / b / c | LEAN a / b / c | AUC full / lean |
|---|---|---|---|---|---|---|
| entry-month | last six months | 1,446 | 0.304 / 0.118 / 0.136 | 0.755 / 0.293 / 0.113 | 0.728 / 0.282 / 0.113 | 0.756 / 0.754 |
| entry-month | pooled | 5,691 | 0.269 / 0.187 / 0.167 | 0.606 / 0.423 / 0.175 | 0.598 / 0.416 / 0.173 | 0.812 / 0.808 |
| temporal | last six months | 1,446 | 0.304 / 0.118 / 0.136 | 0.750 / 0.291 / 0.109 | 0.712 / 0.276 / 0.121 | 0.753 / 0.750 |
| temporal | pooled | 2,094 | 0.345 / 0.157 / 0.150 | 0.693 / 0.316 / 0.134 | 0.676 / 0.308 / 0.142 | 0.757 / 0.752 |
### NY AM, draft non-fade books (the pack's scope; base 0.328 last six months, 0.267 pooled)
| folds | period | entries | rule a / b / c | FULL | LEAN | AUC full / lean |
|---|---|---|---|---|---|---|
| entry-month | last six months | 545 | 0.368 / 0.335 / 0.282 | 0.497 / 0.453 / 0.182 | 0.509 / 0.464 / 0.175 | 0.692 / 0.696 |
| entry-month | pooled | 2,697 | 0.302 / 0.336 / 0.273 | 0.498 / 0.554 / 0.163 | 0.499 / 0.556 / 0.158 | 0.769 / 0.769 |
| temporal | last six months | 545 | 0.368 / 0.335 / 0.282 | 0.491 / 0.447 / 0.193 | 0.497 / 0.453 / 0.186 | 0.679 / 0.691 |
| temporal | pooled | 993 | 0.334 / 0.312 / 0.275 | 0.510 / 0.476 / 0.176 | 0.510 / 0.476 / 0.170 | 0.705 / 0.706 |
### NY AM, all eight books (reference; the three draft fades included)
last six months, entry-month: rule 0.412 / 0.304 / 0.228, FULL 0.545 / 0.402 / 0.108, LEAN 0.536 / 0.395 / 0.103; pooled 0.328 / 0.302 / 0.246, FULL 0.516 / 0.477 / 0.128, LEAN 0.517 / 0.477 / 0.122. Temporal pooled: rule 0.369 / 0.280 / 0.233, FULL 0.538 / 0.407 / 0.124, LEAN 0.551 / 0.417 / 0.120.
### London (all three books are non-fade in the draft; base 0.096 / 0.079) and NY PM (non-fade: NP-DOW, KO-NPA04, NP-BOND; base 0.267 / 0.237)
London last six months entry-month: rule 0.085 / 0.298 / 0.269, FULL 0.209 / 0.737 / 0.669, LEAN 0.209 / 0.737 / 0.677 (pooled 0.072 / 0.377 / 0.347 against 0.158 / 0.832 / 0.778 and 0.160 / 0.841 / 0.782); temporal pooled: rule 0.097 / 0.347 / 0.301, FULL 0.206 / 0.733 / 0.707, LEAN 0.211 / 0.752 / 0.703. NY PM non-fade, last six months entry-month: rule 0.259 / 0.539 / 0.467, FULL 0.418 / 0.868 / 0.800, LEAN 0.418 / 0.868 / 0.800; temporal pooled: rule 0.255 / 0.483 / 0.403, FULL 0.429 / 0.810 / 0.833, LEAN 0.416 / 0.787 / 0.847. In both, LEAN equals FULL; the model's (c) stays WORSE than the rule's in NY PM and London at the rule's flag count (a rule that blocks 33-55% of the entries), as in the earlier pages: no pack for those two.
## Drop-one-group (the FULL model, entry-month folds, all entries, at the rule's flag count; group removed -> right share pooled / last six months and AUC)
| group removed | Asia right 0.606 / 0.755 -> | Asia AUC 0.812 -> | NY AM (all books) right 0.516 / 0.545 -> | NY AM AUC 0.749 -> |
|---|---|---|---|---|
| book depth (bk_*) | 0.604 / 0.745 | 0.811 | 0.508 / 0.555 | 0.749 |
| ES / RTY / NQ z-scores (xm_*) | 0.602 / 0.761 | 0.812 | 0.515 / 0.564 | 0.749 |
| sweeps and big prints | 0.599 / 0.755 | 0.811 | 0.518 / 0.559 | 0.749 |
| overnight / VWAP / RTH levels | 0.604 / 0.739 | 0.809 | 0.518 / 0.550 | 0.750 |
| range feed (rg_*) | 0.603 / 0.750 | 0.809 | 0.521 / 0.536 | 0.750 |
| prior-day levels (kept) | 0.612 / 0.745 | 0.812 | 0.514 / 0.569 | 0.750 |
| desk state (kept) | 0.603 / 0.755 | 0.811 | 0.520 / 0.540 | 0.745 |
| tape volume / flow (kept) | 0.611 / 0.755 | 0.813 | 0.525 / 0.569 | 0.750 |
| mid returns / range (kept) | 0.602 / 0.755 | 0.810 | 0.517 / 0.545 | 0.749 |
| TRAIL 1 / 3 / 5 / 15 min (kept) | 0.618 / 0.739 | 0.809 | 0.507 / 0.531 | 0.747 |
| move speeds (kept) | 0.606 / 0.766 | 0.812 | 0.514 / 0.550 | 0.749 |
| 1-minute bars: ER and 2-bar range (kept) | 0.611 / 0.755 | 0.811 | 0.521 / 0.545 | 0.750 |
READ: no single group moves the AUC by more than 0.004 in either session; the five left-out groups change the pooled right share by -0.007 to +0.005; the one group whose removal lowers the last-six-months right share consistently in both sessions is the TRAIL group (Asia 0.755 -> 0.739, NY AM 0.545 -> 0.531), which the strategy already runs; the information is spread across the inputs (a drop-one table cannot show a pair carried by two groups). So the lean pack ships first; nothing has to be coded from the depth, cross-market, sweep, level or range inputs.
## The lean PACKS (autopilot/ASIA_LEAN_ENTRY_PACK_v1 + _extra, NYAM_LEAN_ENTRY_PACK_v1 + _extra; same layout as the full packs; plain scorer: 1,000 vectors to 5e-16 / 2.6e-14, 0 flag mismatches; asof never after the signal)
- ASIA LEAN: dial 1 line 0.600 flags 5.25 per 100, right 0.779 (shrunk k = 25 0.757), last six months 7.0 per 100 at 0.812, target trades 16% of the flags; dial 2 / 3 (the 5-per-100 line) line 0.730: 5.15 per 100 at 0.782 (shrunk 0.759), last six months 6.8 per 100 at 0.816. The flags are KO-FIB entries almost entirely (as in the full Asia pack).
- NY AM LEAN: dials LOW / MEDIUM / HIGH (out-of-fold flag-rate targets 14 / 10 / 6 per 100): lines 0.472 / 0.490 / 0.627, flags 15.6 / 10.9 / 9.0 per 100 at right 0.598 / 0.651 / 0.684, last six months 18.2 / 12.3 / 10.8 per 100 at 0.586 / 0.672 / 0.695. Temporal held-out (993 entries): same count as the rule 0.503 right against the rule's 0.334, last six months 0.503 against 0.368; dial lines 0.465 / 0.588 flag 31.1 / 14.2 per 100 at right 0.505 / 0.667.
## BOOK TYPES shown BOTH ways (Josh's rulings pending): KO-FIB, NY-FIB, NY-NODE, NY-BOLL, NP-DELTA, KO-NPA04
Non-fade view (the 3-minute rule is the baseline; LEAN a / b / c at the rule's count; last six months entry-month, then pooled): KO-FIB rule 0.643 / 0.110 / 0.207, LEAN 0.857 / 0.147 / 0.138 (pooled 0.631 / 0.192 / 0.137 against 0.762 / 0.232 / 0.333); NY-FIB rule 0.433 / 0.245 / 0.174, LEAN 0.467 / 0.264 / 0.217 (pooled 0.363 / 0.268 / 0.228 against 0.451 / 0.333 / 0.272); NY-NODE rule 0.824 / 0.326 / 0.000 (17 entries), LEAN 0.647 / 0.256 / 0.000, pooled rule 0.464 / 0.264 against LEAN 0.625 / 0.355; NY-BOLL (rule flags only 6 entries, 2.5 per 100; below the floor); NP-DELTA rule 0.268 / 0.379 / 0.487, LEAN 0.488 / 0.690 / 0.487 (pooled 0.286 / 0.484 / 0.535 against 0.424 / 0.719 / 0.671); KO-NPA04 rule 0.328 / 0.404 / 0.467, LEAN 0.453 / 0.558 / 0.467 (pooled 0.331 / 0.343 / 0.328 against 0.431 / 0.446 / 0.417). By the test: KO-FIB passes in both folds; NY-FIB and NY-NODE do not clearly (NY-NODE's last six months favour the rule); NP-DELTA and KO-NPA04 pass on (a) and (b) but fail (c) pooled.
Fade view (state-only baseline, no rule): ENTRY_FAMILY_SWEEP_EXGATE_v1.md, ENTRY_FAMILY_SEEDS_EXGATE_v1.md and ENTRY_PERBOOK_EXGATE_v1.md: no model clears the state-only baseline at the floor on the NY AM fades; the NY PM NP-DELTA and Asia fade rows pass the base-rate gate (lift 1.4 and 1.3). The job B fade queue (per session, 8 families, 5 trail inputs at 5 / 15 minutes) is running; its table is added when it lands.
NOT measured: money; live trail parity; London / NY PM packs; the lean packs' W-OPS verification (same layout as the full packs; W-OPS has them).
