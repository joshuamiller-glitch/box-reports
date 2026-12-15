# PACK_CHECK_NYPM_EXGATE_v1 (EX-GATE independent check of EX-NYPM's r2 pack, 15:47Z 15 Dec; research only)
Pack: bundle_every_second_NP_manage_ladder_r2 (NY PM). Inputs: EX-NYPM's PACK_FIRES / PACK_ROWCONDS r2 files (his, not mine); everything else recomputed by me from V2_TRADE_OUTCOMES and the V2b labels. Right = pay_right (exit counted) / protect_alt (halved before a new best and not Target). K = 60 consecutive wall seconds, one first fire per trade, roll-day trades out.
## Cells (mine pooled / last six months from 2026-06-14, fires; manifest in brackets)
- PAY LOW 0.60: 0.734 (0.734), 128 fires = 4.78 per 100 (4.91); last six months 0.524 (0.524), 21 fires. Below the 0.70 floor in the last six months.
- PAY MEDIUM and HIGH 0.75: 0.853 (0.853), 34 fires = 1.27 (1.30); last six months 0.750 (0.750), 4 fires only. Too few to read.
- PROTECT_ALT LOW 0.70: 0.729 (0.739), 717 fires = 26.77 (27.49); last six months 0.667 (0.683), 123 fires. Small differences: 7 of 717 and 2 of 123 trades graded differently; cause not yet found.
- PROTECT MEDIUM / HIGH silent (best cell 0.764 at 0.75-0.80 in my table, below 0.80), agrees.
- TAKE (LOW only): 94 fires = 3.51 per 100 (manifest 3.60); 13 on trades that later reach the Target (13.8%); last six months 15. MEDIUM/HIGH: 0, agrees.
- Pay fires on Target trades: LOW 25 of 128 (19.5%).
## Method notes
- Fires per 100: my denominator is all non-roll trades (2678); the manifest's is smaller (2608 trades; 717/27.49 style), so my per-100 figures are lower by that ratio; fire counts agree exactly.
- TAKE: I rebuilt the AND of his cond_pay and cond_protect rows: identical to his cond_take on every row (agreement 1.000000). Strict 60 consecutive wall seconds gives his manifest count exactly; allowing the carried-forward gaps (decision rows ~2 s apart) gives more fires (e.g. 107 vs 94 at LOW), so the manifest rule is the strict one: the recipe page must say so.
- Scorer (code/pack_plain_scorer.py, plain loop, JSON only): the NY pack layout has members path / flow / linear / stack / state; the scorer as written does not cover all of them and now SKIPS outputs it cannot map (so on NY it printed an empty difference table, which is NOT a pass). Checked by hand on the first 300 test vectors: path and flow heads for p_is_high, p_new_best_300, p_back, p_stop reproduce the file to under 4e-15. NOT checked: linear, stack and state members, the test_sequences replay. To do before the pack is called proven.
## What is measured and what is not
Measured: right share and fires of the cells, TAKE sanity counts, two members of the score. Not measured: money effect of any action, live fills, the unchecked members above.
