# EXGATE_V2_TARGET_PROPOSAL_v1 (21:41Z): what is learnable from the V2 labels (answer to the near-zero rank correlations)

## (e) FIRST: base-rate table, no model. Share of decision rows where CLOSE beats HOLD by more than the $38 act cost (bare trade, _v2 labels, 15.75 M Asia / 9.58 M NY PM / 10.15 M NY AM / 5.51 M London rows; no fees):
| session | all rows P(close beats hold by > $38) | P(close > hold) | mean v_close | median v_close |
|---|---|---|---|---|
| Asia | 0.507 | 0.509 | -470 | +90 |
| NY PM | 0.521 | 0.524 | -99 | +240 |
| NY AM | 0.465 | 0.468 | -615 | (negative) |
| London | 0.460 | 0.464 | -99 | (negative) |
By state variable (share of rows where close beats hold by > $38; Asia / NY PM / NY AM / London):
- open result R: deeply under water (<= -0.5 R) 0.674 / 0.619 / 0.662 / 0.581; -0.5..0 R 0.60 / 0.57 / 0.52 / 0.53; 0..0.25 R 0.515 / 0.503 / 0.426 / 0.422; 0.25..1 R 0.40-0.44 / 0.46-0.48 / 0.38-0.41 / 0.09-0.26 (London has almost no rows above 0.5 R); open > 1 R 0.467 / 0.532 / 0.444 / 0.014.
- working stop distance (in R): stop within 0.5 R 0.674 / 0.619 / 0.662 / 0.581; 0.5..1 R 0.596 / 0.567 / 0.508 / 0.51; 1..1.5 R 0.484 / 0.491 / 0.410 / ~0.46; > 1.5 R 0.434 / 0.493 / 0.428 / ~0.44.
- given back (best minus open result, R): <= 0.1 R 0.44 / 0.47 / 0.365 / 0.34-0.39; 0.5..1 R 0.541 / 0.541 / 0.534 / 0.532; > 1 R 0.620 / 0.576 / 0.550 / 0.654.
- minutes since the fill: first minute 0.565 / 0.531 / 0.434 / 0.436; 5..15 min 0.538 / 0.529 / 0.458 / 0.451; > 2 h 0.486 / 0.511 / 0.484 / 0.457.
- best-so-far R: best <= 0 R 0.589 / 0.604 / 0.472 / 0.566; best 0.5..1 R 0.463 / 0.464 / 0.434 / 0.278 (the low point in every session); best > 2 R 0.505 / 0.585 / 0.461 / (none).
READ: the SIGN of close-minus-hold is only mildly state dependent: the state variables move the base rate between about 0.38 and 0.67 (stop distance and open result are the strongest, the first minute and 'given back > 1 R' next). The DOLLAR value is not: the mean v_close is negative in almost every state (Asia -115 at its best state, NY PM +109..+815 only for open > 0.25 R or best > 1 R, NY AM and London -50..-1,100): the heavy right tail of the bare trade (the trades that run to the target after looking bad) makes 'act now' worse than holding on average even where it wins more often. That is the arithmetic behind the near-zero rank correlation with dollars: a regression on dollars is dominated by tail rows the state cannot predict; only the sign carries weak, stable information (base rates 0.46-0.52, state range 0.38-0.67, so an AUC of about 0.55-0.62 is the expected ceiling for sign, not 0.8).

## What I would build (cheapest first), labels only
1. (c)+(d) SIGN / COST-AWARE FLAG per action (zero build cost; a column from the existing values): y_beats_a = value_a > cost_a (cost table EXGATE_V2_ACT_COST_v1.csv) and y_pos = value_a > 0, plus the rank of the value inside the trade (percentile of the row among the trade's rows). Train a classifier on it; lines are set on the probability, not the dollars. Expected quality: AUC 0.55-0.62 (table e).
2. (b) TRADE-LEVEL OUTCOME CLASS at each decision row (cost: about 10 minutes on my 32 cores, four sessions): for each row the bare trade's outcome class (exits: Target / Stop / time limit / early roll) and whether it ends above the entry, plus time to exit; these are the heads that gave AUC 0.6 in V1 (give-back / ends below entry); here they are on the whole trade.
3. (a) HAZARD LABELS on the decision rows from the engine's own price path (cost: about 15 minutes, 32 cores, four sessions): P(price moves against me by 0.25 / 0.5 / 1.0 R within the next 60 / 300 / 900 s) and P(price reaches +0.25 / +0.5 / +1.0 R within the same horizons) per row, censored at the trade's exit. These are low-noise (no tail dollars), directly usable for stop moves (the tighten steps and stop_entry are bets on adverse hazard) and for the sales (bets on the favorable hazard). The action values are then a model of two hazards plus the position: the committee can learn the hazards and compute expected values from them.
RECOMMENDATION: build 2 and 3 now (about 25 minutes in total, on cores 96-127), keep 1 as the training target for the existing heads. I would NOT keep training heads on the raw dollar value (heavy tail) and I would not expect rank correlation above 0.05 on it.
