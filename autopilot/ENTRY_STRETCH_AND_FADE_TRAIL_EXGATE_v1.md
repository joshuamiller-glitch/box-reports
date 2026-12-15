NOTE 1730Zb: section (2) below (the fade-against-trail split on the box's fade trades) is WITHDRAWN by the relay ('not a backtesting parade'); it was already computed when the withdrawal arrived and is kept only as a reference, not to be extended or acted on. Section (1) (stretch inputs as model inputs) stands as an input check.
# ENTRY_STRETCH_AND_FADE_TRAIL_EXGATE_v1 (EX-GATE, 1725Zb pointer; jobs A and B; DRAFT book types, relay to confirm; no profit tables; research only)
Numbers: STRETCH_CHECK_EXGATE_v1.csv, FADE_TRAIL_SPLIT_EXGATE_v1.csv. Inputs for the model rows are the 3-minute-baseline set (four trail sizes + agree count, MODEL_OOF2).
## (1) STRETCH inputs: do they add over the trail side?
Five inputs, all at the signal second, side-signed so that positive = the move already ran in the entry's direction: move since the session start in stops; distance from the 60-minute extreme the move came from (stops); distance from the 3-minute trail line in ATR units; the move since the session start divided by the expected day range (slow EWMA volatility x sqrt(390 minutes)); speed decay (5-minute move x 3 / 15-minute move). Same trees with and without them, same folds, labels A1 / A2:
- Job A (non-fade, DRAFT): NY AM A2 pooled +0.0003 log-loss, last six months +0.0088 (AUC 0.599 -> 0.614, 4 of 5 folds); NY PM A2 -0.0006 pooled, +0.0078 six months (AUC 0.661 -> 0.678); London negative (-0.002 / -0.006); Asia (358 non-fade entries) nothing usable. A1: nothing (-0.001..+0.005).
- Job B (fades, DRAFT): nothing (log-loss -0.008..+0.003, AUC down in most rows).
READ: the stretch inputs do NOT add over the trail side pooled; a recent gain shows in NY AM / NY PM A2 only (six months, 545 / 457 entries) and goes the other way in London. Not a result to build on; one setting, not searched. (Entry-model note: these inputs do not make 'selling the low' visible in these labels; the label asks 'ends at the full stop', not 'is the move over-extended'.)
## (2) The fade pointer on the box's fade trades: fades taken AGAINST a longer trail
Share of bare-replay fade entries (draft fade books: Asia AS-FADE, KO-FADE, KO-FIB, AS-PNF, AS-RSI, KO-RVWB; NY AM NY-FIB, NY-NODE, NY-BOLL; NY PM and London have none in the draft) that END AT THE FULL STOP, by whether the entry was with or against the trail on that bar size (full-stop rate, 95% band):
| session | scope | trail | against: n, rate | with: n, rate |
|---|---|---|---|---|
| Asia | pooled | 5 min | 1,167, 0.284 (0.259-0.310) | 3,970, 0.229 (0.216-0.242) |
| Asia | pooled | 15 min | 1,924, 0.268 (0.248-0.288) | 3,061, 0.231 (0.216-0.246) |
| Asia | last six months | 5 min | 268, 0.358 (0.301-0.416) | 1,069, 0.326 (0.297-0.354) |
| Asia | last six months | 15 min | 509, 0.358 (0.316-0.399) | 788, 0.326 (0.293-0.359) |
| NY AM | pooled | 5 min | 358, 0.349 (0.300-0.399) | 1,191, 0.293 (0.267-0.319) |
| NY AM | pooled | 15 min | 503, 0.346 (0.304-0.387) | 772, 0.294 (0.262-0.326) |
| NY AM | last six months | 5 min | 56, 0.464 (0.334-0.595) | 280, 0.289 (0.236-0.342) |
| NY AM | last six months | 15 min | 101, 0.386 (0.291-0.481) | 176, 0.301 (0.233-0.369) |
Asia: 1- and 3-minute split is flat or reversed in the last six months (1-min against 0.389 vs with 0.320; 3-min 0.306 vs 0.334). Target-reached rates are the same with and against (Asia 0.13 vs 0.13 pooled). READ: the pointer HOLDS in direction on the box's fade entries: fades taken against the 5- and 15-minute trail end at the full stop about 4-6 points more often pooled (Asia and NY AM, bands apart); in the last six months the difference is smaller in Asia (3 points, bands overlap) and larger but thin in NY AM (56 and 101 entries). It is a modest lean, not a filter: the against-trail fades still end at the full stop only 27-36% of the time (Asia) and the 15-minute 'against' group is 39% of Asia fades, so skipping them would drop a large share of entries; flag-level precision was not computed here (job B models already carry these inputs; they did not clear the state-only baseline in the 1545Z / sweep tables). NOT measured: money, the live trades of the relay's sample.
