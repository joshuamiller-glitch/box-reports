# POLICY SIMULATOR, CANONICAL (W-OPS, 12 Dec 2026 ~15:30Z). Code: code/wops_policy_sim_v2.py (copy autopilot/POLICY_SIM_CANONICAL_wops_policy_sim_v2.py). Trade diff code: autopilot/POLICY_SIM_DIFF_wops_policy_sim_diff.py. Raw outputs /mnt/l2/l2vast/_wops_scratch/sim2_*.txt
SUPERSEDED: every dollar number from wops_policy_sim_v1.py, EX-LON's step3_v5d.py policy() and EX-NYPM's EXNYPM_learn5.py policy() is superseded by this file for any cross-model comparison.

## RULES (fixed)
- Data: v5 labels (rows to the live exit); live trades from EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv (lots, entry_px, actual_usd = live result); NQ prints for prices.
- Decision second t: the model sees only that second's probabilities (leave-one-day-out). Act at the FIRST second t before the live exit where the signal >= threshold; no minimum seconds in trade. Book signal also needs the trade in profit; exit signal does not.
- Price: first print after the END of second t, one tick (0.25) against the position. Entry = live entry_px.
- FEE: 4.84 USD per lot on every lot the model closes. (v1 took (gross-actual)/lots from the file, which is 0 in that file: v1 charged NO fee on model legs, worth about 4.84 x lots a trade.)
- Lots: A = exit_all closes ALL lots, book_part closes HALF (lots//2; a 1-lot trade books its 1 lot); B = book signal only, half; C = book signal only, all lots. The lots the model did not close keep the live per-lot result (actual_usd x rest / lots). Trades the model never acts on keep the live result. Model acting after the live exit = never (seconds stop at the live exit).
- Tighten: UNPRICED (treated as hold) in all rules. Hold-to-live-exit = the live row (the live manager's own result, as in EX-LON's and EX-NYPM's).
- Thresholds from the OTHER FOUR days' predictions only (known small leak: those predictions came from models that saw the held-out day).

## TRADE DIFF (EXNYPM_preds_v5, LGBM, same thresholds 0.5/0.5, 138 NY trades; script POLICY_SIM_DIFF): week gain over live: v1 mine +4.5k | EX-NYPM rule +3.5k | EX-LON rule half +1.7k | EX-LON rule all +2.7k. With the SAME thresholds the three simulators agree in sign and are within about 3k a week: the pricing is NOT what flips signs. EX-LON KO-FIB rows (autopilot/EXLON_KOFIB_POLICY_ROWS.csv): at his decision second my price rule gives the same print (next_print_exc_pts identical) and a gain within $10-60 a trade of his (trade 4: his -20401, mine -20343 before fee; trade 102 -14041 vs -14012). Differences found: (1) fee 0 in v1 vs 4.84 a lot; (2) EX-NYPM's book_part books all of a 1-lot trade, EX-LON's the same, v1 none; (3) EX-LON's signal is ONE binary book-now model (no exit_all action); mine and EX-NYPM's also fire on p_exit_all (all lots); (4) the biggest: the THRESHOLD and the decision second differ per rule; KO-FIB +5.5k vs -34.8k is that, not execution.

## RESULT: gain over live, dollars a day (mean of five days; worst day), by threshold rule x lots rule (A / B / C). Models: EX-LON fit252 (Asia+London, 114 trades) and EX-NYPM (NY, 138 trades). P20/P30/P50 = training precision target; T05/T2 = top 0.5% / 2% of in-profit training seconds; BEST = dollar-best grid (optimistic).
| model | rule | A (exit all + half book) | B (book, half) | C (book, all) |
|---|---|---|---|---|
| lgb_nq_v5_fit252 | T05 | -2.1k (worst -28.3k) | +4.0k (-3.8k) | +8.2k (-7.7k) |
| | T2 | -2.3k (-37.3k) | +3.6k (-2.4k) | +7.4k (-5.4k) |
| | BEST | +4.4k (-17.7k) | -2.6k (-19.9k) | -4.6k (-39.7k) |
| lgb_nq_xmkt_v5_fit252 | T05 / T2 / BEST | +0.5k / +1.1k / -2.7k (worst -32.5k) | +6.1k / +5.0k / +4.5k | +12.7k / +10.4k / +9.5k |
| logistic_nq_xmkt | T05 / T2 / BEST | +4.1k / +6.7k / +11.5k | +5.7k / +3.4k / +7.7k | +11.6k / +7.1k / +16.3k |
| mix (lgb,xgb,logistic) | T05 / T2 / BEST | -4.6k / -1.2k / +0.7k (worst -32.5k) | +7.6k / +3.6k / +9.5k | +15.6k / +7.5k / +19.3k |
| EX-NYPM LGBM | P20 / P30 / T05 / T2 / BEST | +1.2k / +1.3k / +4.3k / -1.0k / -2.7k | +1.2k / +1.3k / +5.0k / +4.9k / +1.3k | +2.5k / +2.7k / +9.9k / +10.1k / +2.6k |
| EX-NYPM RF | P20 / T05 / T2 / BEST | -0.8k / +7.8k / +5.5k / +1.9k | -0.8k / +6.0k / +7.2k / 0 | -1.7k / +11.7k / +14.0k / 0 |
| EX-NYPM logistic | P20 / P30 / T05 / T2 / BEST | +4.6k / +1.9k / +1.0k / +5.3k / +4.0k | +2.9k / +1.9k / +1.8k / +6.3k / +2.7k | +6.1k / +3.8k / +3.6k / +12.8k / +5.7k |
Precision-target rules P20/P30/P50 never fire on EX-LON's models (no threshold reaches 0.2 precision): result 0.

## SIGN VERDICT (threshold-rule sensitivity)
- Rule A (exit_all on): sign FLIPS with the threshold rule for every model (all seven model rows say "NOT A RESULT"). Worst days -28k to -37k from exit_all fires on big-lot trades. Do NOT quote any A number as a gain.
- Rules B and C (book signal only): positive under T05 and T2 for all four EX-LON models and all three EX-NYPM models; flips only for lgb_nq_v5 under BEST (-2.6k) and RF under BEST (0). Sign is positive in 13 of 14 model x (T05,T2) cells but the size runs +1k to +15k a day and C (all lots) is about double B (half lots) with a worse worst day. Treat as a LEAD, not a result: the thresholds use predictions from models that saw the test day; the top-x% rule picks how often to fire, not a precision; exit-side and big-lot risk untouched. Per-trade sizes are what the manager spec can use, not the weekly total.
- "KO-FIB +5.5k vs -34.8k": same model, rule/signal/threshold differences; under the canonical rule, see model rows: not a result.
