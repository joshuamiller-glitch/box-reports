# NY_QUESTION_TABLE_NYPM_EXNYPM_v1 (EX-NYPM, 14 Dec 2026): the 2215Z trader questions A1-A4, B1-B4 for NY PM: can the members answer them? (out of fold, tape, bare states; labels EXGATE_V2_QUESTION_LABELS_NYPM_v1; nothing here is an income row)
Members: path / trade-state trees, order-flow trees, regime trees, logistic anchor (the kNN and the two memory lengths are not built yet). Each question is fitted on its ELIGIBLE rows only (label 0 or 1; -2 not asked, -1 neither event before the exit are dropped), trade-weighted. COMMON VOTER RULE (all three authors): calibration slope in [0.5, 1.5]; top-minus-bottom decile outcome difference > 2 SE across the 5 month-block folds; same sign in at least 4 of 5 folds; AUC > 0.52. 'Baseline' = a predictor that knows only the open result (7 bins) and the progress to the target (6 bins), refitted per fold: a member only answers a question 'beyond the state' if its AUC is clearly above it. B3 is the 900 s version.
## 1. The table (one row per question)
| question | eligible rows | base rate | best member | its AUC | state-bucket baseline AUC | top decile realised | bottom decile realised | top - bottom (mean over folds) | skilled voters | answerable beyond the state? | how it is used |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A1 stalled | 4906094 | 0.421 | path | 0.593 | 0.517 | 0.503 | 0.166 | +0.325 | path, flow, regime, linear | YES | input only (stalled: keep less when high in a winner, not used directly) |
| A2 failed break | 1079936 | 0.675 | linear | 0.822 | 0.652 | 0.991 | 0.262 | +0.719 | path, flow, regime, linear | YES | direct: high = keep 0 or stop to entry |
| A3 straight to the stop | 400891 | 0.435 | linear | 0.789 | 0.687 | 0.832 | nan | +0.817 | path, flow, regime, linear | YES | direct: high = keep 0 or stop to entry |
| A4 holding the level | 326456 | 0.543 | path | 0.611 | 0.495 | 0.624 | 0.294 | +0.255 | path, flow, linear | YES | direct: high = keep all |
| B1 this is the high | 5083909 | 0.469 | path | 0.741 | 0.600 | 0.878 | 0.170 | +0.694 | path, flow, regime, linear | YES | direct: high = keep less |
| B2 give-back | 2656494 | 0.482 | path | 0.513 | 0.500 | 0.491 | 0.492 | +0.029 | none | NO: not answerable from these inputs | direct: high = keep less |
| B3 target in reach (900 s) | 5083909 | 0.217 | linear | 0.926 | 0.896 | 0.596 | nan | +0.592 | path, flow, regime, linear | YES | direct: high = keep all |
| B4 round trip | 672572 | 0.195 | linear | 0.621 | 0.625 | 0.284 | 0.091 | +0.187 | path, flow, linear | NO: not answerable beyond the open result x progress buckets | direct: high = keep less |

## 2. Not answerable from these inputs / adds nothing
- B2 give-back: no member passes (best AUC 0.513, top and bottom decile realised rates 0.491 and 0.492): NOT ANSWERABLE from these inputs. It is not used.
- B4 round trip: skilled voters pass the rule, but the best AUC (0.621) is not above the state baseline (0.625): ADDS NOTHING beyond the open result x progress buckets. Use it only through the state.
- B3 target in reach: AUC 0.926 against a baseline of 0.896; most of the information is the state; the members add 0.03.
- A4 holding the level (0.61 against 0.495), A1 stalled (0.59 against 0.52): real but modest.
- The strongest answers beyond the state: A2 failed break (0.82 against 0.65), A3 straight to the stop (0.79 against 0.69), B1 this is the high (0.74 against 0.60). Their eligible windows are small (A3: first 300 s only, 4.3 percent of rows; A4 4.7 percent; A2 22 percent), so the folds are the honest noise.
## 3. Used both ways (what I do and why)
(a) AS INPUTS to the m_rest and v_rest heads (stacking): the out-of-fold calibrated answers of the answerable questions (A1-A4, B1, B3; not B2, not B4) are inputs, with an 'eligible' flag, to a second-stage multinomial model of the 5 rest classes. Measured on NY PM: the rest-class log-loss falls from 1.008 to 0.991, and the top-minus-bottom decile spread of m_rest in realised rest R goes from +0.277 (SE 0.064, 5/5 folds) to +0.357 (SE 0.042, 5/5 folds): a modest gain, the same sign in all five folds. This is the main use: the questions sharpen the odds.
(b) DIRECTLY in the keep and stop arithmetic: A2 and A3 high (failed break, straight to the stop) mean keep 0 or stop to entry; B1 high (this is the high) means keep less; A4 and B3 high mean keep all; A1 is input-only; B2 and B4 are not used directly (B2 unanswerable, B4 adds nothing beyond the state). Direct use is only for questions whose members pass the voter rule; each direct use needs its own line and its own K.
## 4. What I can and cannot answer about the C questions (pressure flip, absorbed, pulled)
- C1 pressure flip and C2 absorbed: I can build their inputs from the NY flow tables (aggressor-signed volume over 1/5/30 s, prints per second, volume and a volume-at-the-best-price count) about one hour after I see EX-GATE's label definition; the per-second tables I have today carry signed volume windows (30, 60, 300 s), prints and volume over 30 s, but not 'volume at the best price' (needs a print-level rebuild).
- C3 pulled (book): needs the 10-level book per second. Raw mbp-10 for NQ is owned to 2026-12-09 (two holes) but the per-second book table is not built; the old nq10_ feed has only the level-5 size and add/pull sums to 2026-10-12. After the decode (disk is short on box 1; serverC) the training window is the months with owned depth; I estimate 3 to 4 hours of compute.
## 5. Cross-market with and without (NY PM, this session)
The cross-market inputs from 1-minute bars over the whole label span (ES, YM, RTY, CL, ZN, ZB, 6J, NQ: 120 s and 600 s own-range returns, group means, the risk-on / risk-off agreement, NQ minus what the indexes imply) were added to the path member: pooled out-of-fold AUC on the odds questions with against without them: p_stop 0.805 vs 0.809, p_target 0.899 vs 0.895, back 0.823 vs 0.822, new-best-300 0.877 vs 0.876, tighten_1 hit-then-new-best 0.726 vs 0.724, tighten_2 0.722 vs 0.721, entry 0.753 vs 0.751. A cross-market-only member reaches about the order-flow member's AUC because it carries the same basic path inputs. So on 1-minute bars the new eyes ADD NOTHING measurable (every change within +-0.005). The 5 s and 30 s windows (ES / RTY quotes) were not tested: owned only to 2026-10-30.
## 6. Reliability tables behind section 1
| question | member | decile 1 predicted -> realised | decile 5 | decile 10 | AUC | calibration slope | top - bottom decile (mean over folds) | SE across folds | folds positive | skilled voter |
|---|---|---|---|---|---|---|---|---|---|---|
| a1 | path | 0.166 -> 0.166 | 0.480 -> 0.479 | 0.503 -> 0.503 | 0.593 | 0.99 | +0.325 | 0.005 | 5/5 | YES |
| a1 | flow | 0.177 -> 0.178 | 0.479 -> 0.480 | 0.502 -> 0.502 | 0.591 | 0.99 | +0.319 | 0.008 | 5/5 | YES |
| a1 | regime | 0.346 -> 0.346 | nan -> nan | 0.468 -> 0.467 | 0.528 | 0.99 | +0.115 | 0.014 | 5/5 | YES |
| a1 | linear | 0.240 -> 0.240 | 0.455 -> 0.456 | 0.488 -> 0.488 | 0.570 | 1.00 | +0.243 | 0.008 | 5/5 | YES |
| a2 | path | 0.304 -> 0.301 | 0.587 -> 0.585 | 0.997 -> 0.998 | 0.799 | 0.99 | +0.700 | 0.028 | 5/5 | YES |
| a2 | flow | 0.280 -> 0.274 | 0.599 -> 0.597 | 0.997 -> 0.996 | 0.808 | 0.99 | +0.708 | 0.027 | 5/5 | YES |
| a2 | regime | 0.553 -> 0.556 | 0.675 -> 0.672 | 0.742 -> 0.741 | 0.562 | 1.00 | +0.164 | 0.042 | 5/5 | YES |
| a2 | linear | 0.263 -> 0.262 | 0.595 -> 0.597 | 0.996 -> 0.991 | 0.822 | 0.97 | +0.719 | 0.017 | 5/5 | YES |
| a3 | path | 0.035 -> 0.034 | 0.195 -> 0.202 | 0.783 -> 0.784 | 0.765 | 0.99 | +0.747 | 0.032 | 5/5 | YES |
| a3 | flow | 0.004 -> 0.006 | 0.271 -> 0.268 | 0.780 -> 0.781 | 0.771 | 1.00 | +0.746 | 0.019 | 5/5 | YES |
| a3 | regime | 0.073 -> 0.073 | 0.321 -> 0.324 | 0.547 -> 0.549 | 0.652 | 1.00 | +0.320 | 0.082 | 5/5 | YES |
| a3 | linear | nan -> nan | 0.206 -> 0.211 | 0.830 -> 0.832 | 0.789 | 0.99 | +0.817 | 0.014 | 5/5 | YES |
| a4 | path | 0.279 -> 0.294 | 0.505 -> 0.514 | 0.619 -> 0.624 | 0.611 | 0.94 | +0.255 | 0.017 | 5/5 | YES |
| a4 | flow | 0.425 -> 0.428 | 0.510 -> 0.515 | 0.630 -> 0.639 | 0.594 | 0.92 | +0.190 | 0.022 | 5/5 | YES |
| a4 | regime | 0.462 -> 0.457 | 0.524 -> 0.524 | 0.582 -> 0.583 | 0.512 | 0.86 | +0.070 | 0.020 | 5/5 | no |
| a4 | linear | 0.295 -> 0.286 | nan -> nan | 0.610 -> 0.620 | 0.582 | 0.90 | +0.223 | 0.011 | 5/5 | YES |
| b1 | path | 0.169 -> 0.170 | 0.350 -> 0.350 | 0.879 -> 0.878 | 0.741 | 1.00 | +0.694 | 0.016 | 5/5 | YES |
| b1 | flow | 0.146 -> 0.150 | 0.358 -> 0.354 | 0.888 -> 0.887 | 0.735 | 1.00 | +0.728 | 0.023 | 5/5 | YES |
| b1 | regime | 0.359 -> 0.358 | nan -> nan | 0.563 -> 0.563 | 0.573 | 1.00 | +0.176 | 0.027 | 5/5 | YES |
| b1 | linear | 0.192 -> 0.191 | 0.367 -> 0.368 | 0.868 -> 0.868 | 0.735 | 1.00 | +0.675 | 0.030 | 5/5 | YES |
| b2 | path | 0.407 -> 0.492 | nan -> nan | 0.492 -> 0.491 | 0.513 | 0.98 | +0.029 | 0.014 | 4/5 | no |
| b2 | flow | 0.441 -> 0.441 | 0.478 -> 0.477 | 0.524 -> 0.523 | 0.506 | 0.99 | +0.073 | 0.011 | 5/5 | no |
| b2 | regime | 0.442 -> 0.440 | nan -> nan | 0.501 -> 0.501 | 0.509 | 0.97 | +0.027 | 0.007 | 5/5 | no |
| b2 | linear | 0.457 -> 0.466 | 0.482 -> 0.484 | 0.490 -> 0.488 | 0.495 | 0.74 | +0.027 | 0.014 | 5/5 | no |
| b3_900 | path | nan -> nan | nan -> nan | 0.575 -> 0.576 | 0.925 | 1.00 | +0.573 | 0.026 | 5/5 | YES |
| b3_900 | flow | nan -> nan | nan -> nan | 0.606 -> 0.604 | 0.924 | 0.99 | +0.592 | 0.028 | 5/5 | YES |
| b3_900 | regime | nan -> nan | nan -> nan | 0.418 -> 0.418 | 0.861 | 1.00 | +0.398 | 0.029 | 5/5 | YES |
| b3_900 | linear | nan -> nan | nan -> nan | 0.596 -> 0.596 | 0.926 | 1.00 | +0.592 | 0.027 | 5/5 | YES |
| b4 | path | 0.074 -> 0.074 | 0.175 -> 0.175 | 0.262 -> 0.263 | 0.558 | 1.00 | +0.135 | 0.034 | 5/5 | YES |
| b4 | flow | 0.084 -> 0.085 | 0.206 -> 0.204 | 0.270 -> 0.275 | 0.570 | 1.00 | +0.187 | 0.030 | 5/5 | YES |
| b4 | regime | 0.139 -> 0.140 | nan -> nan | 0.236 -> 0.237 | 0.516 | 0.99 | +0.085 | 0.025 | 5/5 | no |
| b4 | linear | 0.090 -> 0.091 | 0.187 -> 0.190 | 0.287 -> 0.284 | 0.621 | 0.97 | +0.187 | 0.027 | 5/5 | YES |

