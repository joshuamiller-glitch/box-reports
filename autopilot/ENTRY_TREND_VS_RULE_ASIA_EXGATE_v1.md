# ENTRY_TREND_VS_RULE_ASIA_EXGATE_v1 (EX-GATE, 1805Z: is the entry model better than the static 3-minute trail rule? Asia; counts and shares only, no profit table; DRAFT book types, relay to confirm)
HEADLINE: on the Asia NON-FADE book the model does NOT beat the rule under the new test, and the Asia non-fade set is one book (KO-V3B16: 358 entries, 61 in the last six months, 11 and 48 rule blocks): the sample cannot settle it either way. The Asia pack's value is among the FADE books (mainly KO-FIB), where the rule is not designed to apply; there, at the same share of entries blocked, the model's flags are full stops 0.60 of the time (last six months 0.75) against 0.27 (0.30) for the rule.
'Full stop' = the bare trade ends at its ORIGINAL stop, -1 R (V2b lab_full_stop; exit counted). Rule flag = the entry is against the 3-minute Supertrend (ATR 70 x 1.5; TRAIL3M_RECIPE_EXGATE_v1.md): no setting searched. Model = the Asia entry pack (79 inputs, mean of LightGBM and logistic, isotonic), scored OUT OF FOLD (5 folds by entry month) on the same entries as the rule, so rule and model are read on the same unseen trades; entries are the 5,691 Asia entries with a 3-minute trail reading (the first 6 weeks of the file are warm-up). Rows: (3) the rule's own row first; (1) the model with its line set so that it flags the SAME NUMBER of entries as the rule (exact count: the top-k by raw model score); (2) the model at its two dial lines (7.3 / 5.9 flags per 100 over all Asia books). Figures: (a) full-stop share of the flagged; (b) share of all full-stop entries that were flagged (caught); (c) target trades flagged (the cost) with the share of all target trades.
### non-fade books (Asia: KO-V3B16 only) (base full-stop rate: last six months 0.279, pooled 0.134)
| row | period | entries | flagged (per 100) | (a) full-stop share of flagged | 80% lower band | (b) share of all full-stop entries caught | (c) target trades flagged |
|---|---|---|---|---|---|---|---|
| RULE: 3-minute trail, ATR 70 x 1.5 | last six months | 61 | 11 (18.0) | 0.273 | 0.139 | 0.176 | 4 of 23 (0.174) |
| MODEL, same flag count as the rule | last six months | 61 | 11 (18.0) | 0.273 | 0.139 | 0.176 | 7 of 23 (0.304) |
| model at dial1 line 0.6000 | last six months | 61 | 0 (0.0) | - | - | 0 | 0 of 23 (0.000) |
| model at dial2 line 0.6857 | last six months | 61 | 0 (0.0) | - | - | 0 | 0 of 23 (0.000) |
| RULE: 3-minute trail, ATR 70 x 1.5 | pooled | 358 | 48 (13.4) | 0.188 | 0.126 | 0.188 | 10 of 77 (0.130) |
| MODEL, same flag count as the rule | pooled | 358 | 48 (13.4) | 0.375 | 0.291 | 0.375 | 27 of 77 (0.351) |
| model at dial1 line 0.6000 | pooled | 358 | 0 (0.0) | - | - | 0 | 0 of 77 (0.000) |
| model at dial2 line 0.6857 | pooled | 358 | 0 (0.0) | - | - | 0 | 0 of 77 (0.000) |
### all Asia books (reference: the rule is not meant for fades) (base full-stop rate: last six months 0.328, pooled 0.232)
| row | period | entries | flagged (per 100) | (a) full-stop share of flagged | 80% lower band | (b) share of all full-stop entries caught | (c) target trades flagged |
|---|---|---|---|---|---|---|---|
| RULE: 3-minute trail, ATR 70 x 1.5 | last six months | 1446 | 184 (12.7) | 0.304 | 0.263 | 0.118 | 35 of 257 (0.136) |
| MODEL, same flag count as the rule | last six months | 1446 | 184 (12.7) | 0.750 | 0.707 | 0.291 | 29 of 257 (0.113) |
| model at dial1 line 0.6000 | last six months | 1446 | 135 (9.3) | 0.785 | 0.737 | 0.223 | 22 of 257 (0.086) |
| model at dial2 line 0.6857 | last six months | 1446 | 108 (7.5) | 0.778 | 0.723 | 0.177 | 19 of 257 (0.074) |
| RULE: 3-minute trail, ATR 70 x 1.5 | pooled | 5691 | 922 (16.2) | 0.269 | 0.251 | 0.187 | 128 of 765 (0.167) |
| MODEL, same flag count as the rule | pooled | 5691 | 922 (16.2) | 0.601 | 0.580 | 0.419 | 136 of 765 (0.178) |
| model at dial1 line 0.6000 | pooled | 5691 | 415 (7.3) | 0.740 | 0.711 | 0.232 | 67 of 765 (0.088) |
| model at dial2 line 0.6857 | pooled | 5691 | 333 (5.9) | 0.760 | 0.729 | 0.191 | 55 of 765 (0.072) |

## Reading (non-fade: KO-V3B16 only)
- The rule blocks 13.4% of KO-V3B16 entries pooled (18.0% in the last six months); the blocked entries end at the full stop 0.188 of the time against a base of 0.134 pooled (lift 1.4), but 0.273 against 0.279 in the last six months (no lift); it catches 18.8% / 17.6% of the full-stop entries and flags 13% / 17% of the target trades.
- The model at the same flag count: pooled it is better on (a) (0.375 against 0.188) and (b) (0.375 against 0.188), but WORSE on (c) (27 of 77 target trades flagged = 0.35, against 10 = 0.13); in the last six months it flags the same 11 entries' worth with the same (a) and (b) (0.273, 0.176) and flags more target trades (7 of 23 against 4). So by the stated criterion the model does not beat the rule on the non-fade book (not better on (a) and (b) in the last six months, and worse on (c) in both).
- At its dial lines the model flags NOTHING among KO-V3B16 (0 of 358): the dial lines act on KO-FIB. For the non-fade book the deliverable under the 'something ships' rule is therefore the RULE, not the model.
## Reading (all Asia books, reference only: the rule was not built for the fades)
At the same flag count the rule's blocked entries are full stops 0.269 of the time pooled (base 0.232) and 0.304 in the last six months (base 0.328: no better than not flagging); the model's are 0.601 pooled and 0.750 in the last six months, catches 0.42 / 0.29 of all full-stop entries against 0.19 / 0.12, with 0.178 / 0.113 of the target trades flagged against 0.167 / 0.136 (about equal pooled, better in the last six months). Most of the model's flags are KO-FIB (see ASIA_ENTRY_PACK_EXGATE_v1.md: KO-FIB base 0.55, 0.715 recent).
## How each model line was set (no search over the rule's settings)
Rule: the single stated setting, never varied. Model, same-count row: the exact top-k of raw out-of-fold scores, k = the rule's flag count in that scope and period. Dial 1 line 0.600: the loosest line on the grid (0.30 ... 0.80) whose k = 25-shrunk right share is at least 0.70 and which flags at least 5 per 100 of all Asia entries (flags 7.3 per 100). Dial 2 line 0.6857 (also dial 3): no grid line reaches shrunk 0.80 at 5 or more per 100, so the line that flags 5 per 100 of the out-of-fold odds (5.9 per 100 after ties). Both lines come from all 5,691 out-of-fold odds (the pack's frozen lines), so the dial rows are a fit-sample read of the lines; the temporal split (train before 2026-03-30) gave 8.6 flags per 100 at right 0.742 (80% lower band 0.698), last six months 0.778, held out.
## Not measured
Money; the live 3-minute trail (bars from the quote mid here); NY AM / London / NY PM (EX-NYPM and I follow with the same format: rule row first, model at the rule's flag count, model at dial lines; (a), (b), (c); last six months and pooled).
