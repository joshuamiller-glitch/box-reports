# V2B_ENTRY_READOUT_ASIA_LONDON_EXLON_v1 (EX-LON; relay order 1030Z; read-out only, no pack, no dollars, no R; research only)
## Short answer
- ASIA: NO stop question is answerable. (a) full stop: the committee (0.788 pooled, 0.690 recent six months, 0.732 forward) does not beat the trailing base rate (0.749, 0.718, 0.727); (b) straight-to-stop: committee 0.698 / 0.647 / 0.569 against trailing 0.652 / 0.637 / 0.647 (fails the forward split). Questions (c) and (d) (reaches +0.5 of target, reaches the Target) ARE answerable on the gate (committee AUC 0.682 / 0.625 / 0.648 and 0.694 / 0.641 / 0.611, ahead of both baselines and both sizer rows by 0.03 to 0.08), but the ordered action is for the STOP question, so no action table is built for them.
- LONDON: stop questions pass the AUC gate: (a) full stop committee 0.803 / 0.781 / 0.758 (pooled / recent six months / forward) against book + side 0.707 / 0.708 / 0.707, trailing 0.712 / 0.692 / 0.701, sizer inputs 0.684 / 0.625 / 0.629, sizer output 0.470 / 0.513 / 0.524; (b) straight-to-stop committee 0.742 / 0.731 / 0.716 against 0.654 / 0.643 / 0.632 (baseline) and 0.635 / 0.617 / 0.634 (trailing), but with only 135 positives of 2,852 entries. (c) and (d) are NOT answerable in London.
- ACTION TABLE: for London (a) and (b) the calibrated odds never reach the 0.60 line: base rates are 8.2 % (full stop) and 4.7 % (straight-to-stop), so every grid line 0.60 to 0.90 gives 0 fires (out-of-fold, recent six months and forward split): no cell at or above 0.80 right exists. For Asia there is no answerable stop question, so no table. Result: NO ENTRY-SIZING ACTION CELL, in either session, on the ordered grid.
- The fixed sizer's own output (lots out against lots in, mLOT, mSIGQ, mREG) carries no information on these questions: AUC 0.46 to 0.56 everywhere (below 0.5 for stop questions in several cells). Its inputs, refitted as a logistic, give 0.60 to 0.68 on the stop questions, below the book + side baseline plus drift.

## Method and rules
Inputs: the entry table from EX-GATE (EXGATE_V2B_ENTRY_TABLE_{ASIA,LONDON}_v1.parquet; 62 numeric inputs at or before the signal second: S1 to S9 sizer inputs, DS_* desk state, lv_* / rg_* range state, tape* / mid_* last 300 s of NQ, bk_* / xm_* book and cross at sig - 1 s, side, hour, book code, risk and target in points; the ref_* sizer-output columns are kept OUT of the members and used only for the sizer-output reference row). Rows: roll days dropped; (c) and (d) use only the rows with a target (finite labels): Asia 6,039 of 7,094, London 1,541 of 2,852. Members: trees, linear, forest, distance (the winner / loser Mahalanobis form), each trained per fold. Folds: fold_exlon = night-label month index mod 5 (interleaved; the same rule as the V2 packs), out-of-fold predictions, nested isotonic calibration (fit on the other four folds). FORWARD SPLIT beside every number: the by-date 60 / 40 flag from the table (bydate_test; split dates Asia 2026-03-30, London 2026-03-03): train on the first 60 percent, score the last 40 percent. Recent six months = entries from 2026-07-01 (out-of-fold). Every number is AUC / log-loss. A member counts as a voter only if the five-condition rule passes (calibration slope 0.5 to 1.5; top-minus-bottom decile above 2 standard errors; sign agrees in 4 of 5 folds; AUC above 0.52; beats the HIGHER of book + side and the trailing base rate by 0.01 AUC in 4 of 5 folds). A question is answerable only if the committee (second-largest odds of the voters; S = 2) beats the best of book + side, trailing base rate and both sizer rows by more than 0.01 AUC pooled AND in the recent six months AND on the forward split. Drift warning from EX-GATE: the last 40 percent of trades have much higher full-stop and target rates than the first 60 percent (Asia full stop 0.19 train vs 0.34 test), so the forward split is read against the trailing base rate, not only against book + side.

Table cells: AUC / log-loss. Order: recent six months FIRST, then pooled out-of-fold (mod-5 interleaved folds), then the by-date forward split (first 60 % -> last 40 %).

## ASIA (entries after roll-day drop: 7094; recent six months 1875; forward test 2842)

### (a) the trade ends at its full stop: 7094 labelled rows, 1779 positives; voters ['trees', 'linear', 'forest', 'distance']; ANSWERABLE: NO
| row | recent six months | pooled out-of-fold (mod-5) | forward split (60 / 40) | five rules |
|---|---|---|---|---|
| BASELINE book + side | 0.696 / 0.611 | 0.708 / 0.498 | 0.710 / 0.711 |  |
| BASELINE 2: trailing rate of the last 100 trades of the book | 0.718 / 0.573 | 0.749 / 0.482 | 0.727 / 0.566 |  |
| REFERENCE: logistic on the fixed sizer INPUTS (er20, range2R, session minutes, flow30/60/300, volrate) | 0.623 / 0.649 | 0.684 / 0.522 | 0.642 / 0.737 |  |
| REFERENCE: logistic on the fixed sizer OUTPUT (lots in / out, mLOT, mSIGQ, mREG) | 0.497 / 0.680 | 0.514 / 0.565 | 0.482 / 0.737 |  |
| member trees (LightGBM 150 x 15) | 0.716 / 0.599 | 0.795 / 0.456 | 0.737 / 0.563 | YYYYY |
| member linear (logistic C 0.05) | 0.679 / 0.641 | 0.776 / 0.476 | 0.701 / 0.695 | YYYYY |
| member forest (extra trees 200) | 0.724 / 0.581 | 0.789 / 0.457 | 0.733 / 0.583 | YYYYY |
| member distance (Mahalanobis winner/loser) | 0.676 / 0.666 | 0.775 / 0.480 | 0.649 / 1.222 | YYYYY |
| COMMITTEE (S = 2 of voters) | 0.690 / 0.626 | 0.788 / 0.465 | 0.732 / 0.566 | |

### (b) the trade is straight-to-stop (never +0.2 R): 7094 labelled rows, 680 positives; voters ['linear', 'forest', 'distance']; ANSWERABLE: NO
| row | recent six months | pooled out-of-fold (mod-5) | forward split (60 / 40) | five rules |
|---|---|---|---|---|
| BASELINE book + side | 0.606 / 0.392 | 0.636 / 0.303 | 0.639 / 0.379 |  |
| BASELINE 2: trailing rate of the last 100 trades of the book | 0.637 / 0.384 | 0.652 / 0.303 | 0.647 / 0.356 |  |
| REFERENCE: logistic on the fixed sizer INPUTS (er20, range2R, session minutes, flow30/60/300, volrate) | 0.565 / 0.402 | 0.602 / 0.314 | 0.587 / 0.395 |  |
| REFERENCE: logistic on the fixed sizer OUTPUT (lots in / out, mLOT, mSIGQ, mREG) | 0.477 / 0.405 | 0.476 / 0.317 | 0.497 / 0.380 |  |
| member trees (LightGBM 150 x 15) | 0.584 / 0.397 | 0.667 / 0.303 | 0.593 / 0.371 | YYYYn |
| member linear (logistic C 0.05) | 0.597 / 0.401 | 0.668 / 0.301 | 0.563 / 0.630 | YYYYY |
| member forest (extra trees 200) | 0.651 / 0.385 | 0.698 / 0.295 | 0.657 / 0.356 | YYYYY |
| member distance (Mahalanobis winner/loser) | 0.638 / 0.391 | 0.689 / 0.297 | 0.561 / 0.627 | YYYYY |
| COMMITTEE (S = 2 of voters) | 0.647 / 0.390 | 0.698 / 0.296 | 0.569 / 0.622 | |

### (c) the trade reaches +0.5 of its target: 6039 labelled rows, 2932 positives; voters ['trees', 'linear', 'forest', 'distance']; ANSWERABLE: YES
| row | recent six months | pooled out-of-fold (mod-5) | forward split (60 / 40) | five rules |
|---|---|---|---|---|
| BASELINE book + side | 0.596 / 0.663 | 0.602 / 0.661 | 0.600 / 0.707 |  |
| BASELINE 2: trailing rate of the last 100 trades of the book | 0.594 / 0.655 | 0.640 / 0.656 | 0.605 / 0.658 |  |
| REFERENCE: logistic on the fixed sizer INPUTS (er20, range2R, session minutes, flow30/60/300, volrate) | 0.501 / 0.700 | 0.537 / 0.688 | 0.524 / 0.852 |  |
| REFERENCE: logistic on the fixed sizer OUTPUT (lots in / out, mLOT, mSIGQ, mREG) | 0.545 / 0.687 | 0.562 / 0.685 | 0.539 / 0.746 |  |
| member trees (LightGBM 150 x 15) | 0.625 / 0.669 | 0.673 / 0.643 | 0.631 / 0.666 | YYYYY |
| member linear (logistic C 0.05) | 0.614 / 0.653 | 0.671 / 0.640 | 0.615 / 0.653 | YYYYY |
| member forest (extra trees 200) | 0.634 / 0.655 | 0.682 / 0.637 | 0.635 / 0.673 | YYYYY |
| member distance (Mahalanobis winner/loser) | 0.617 / 0.654 | 0.673 / 0.640 | 0.608 / 1.510 | YYYYY |
| COMMITTEE (S = 2 of voters) | 0.625 / 0.651 | 0.682 / 0.633 | 0.648 / 0.644 | |

### (d) the trade reaches its Target: 6039 labelled rows, 1055 positives; voters ['trees', 'linear', 'forest', 'distance']; ANSWERABLE: YES
| row | recent six months | pooled out-of-fold (mod-5) | forward split (60 / 40) | five rules |
|---|---|---|---|---|
| BASELINE book + side | 0.584 / 0.539 | 0.590 / 0.455 | 0.591 / 0.596 |  |
| BASELINE 2: trailing rate of the last 100 trades of the book | 0.578 / 0.532 | 0.610 / 0.459 | 0.586 / 0.536 |  |
| REFERENCE: logistic on the fixed sizer INPUTS (er20, range2R, session minutes, flow30/60/300, volrate) | 0.537 / 0.544 | 0.560 / 0.461 | 0.536 / 0.670 |  |
| REFERENCE: logistic on the fixed sizer OUTPUT (lots in / out, mLOT, mSIGQ, mREG) | 0.460 / 0.551 | 0.462 / 0.466 | 0.500 / 0.575 |  |
| member trees (LightGBM 150 x 15) | 0.608 / 0.525 | 0.674 / 0.444 | 0.595 / 0.544 | YYYYY |
| member linear (logistic C 0.05) | 0.581 / 0.549 | 0.663 / 0.442 | 0.582 / 0.941 | YYYYY |
| member forest (extra trees 200) | 0.647 / 0.512 | 0.693 / 0.436 | 0.612 / 0.537 | YYYYY |
| member distance (Mahalanobis winner/loser) | 0.624 / 0.519 | 0.681 / 0.434 | 0.567 / 0.943 | YYYYY |
| COMMITTEE (S = 2 of voters) | 0.641 / 0.514 | 0.694 / 0.429 | 0.611 / 0.529 | |

## LONDON (entries after roll-day drop: 2852; recent six months 578; forward test 1140)

### (a) the trade ends at its full stop: 2852 labelled rows, 234 positives; voters ['trees', 'linear', 'forest', 'distance']; ANSWERABLE: YES
| row | recent six months | pooled out-of-fold (mod-5) | forward split (60 / 40) | five rules |
|---|---|---|---|---|
| BASELINE book + side | 0.708 / 0.304 | 0.707 / 0.256 | 0.707 / 0.307 |  |
| BASELINE 2: trailing rate of the last 100 trades of the book | 0.692 / 0.300 | 0.712 / 0.257 | 0.701 / 0.297 |  |
| REFERENCE: logistic on the fixed sizer INPUTS (er20, range2R, session minutes, flow30/60/300, volrate) | 0.625 / 0.336 | 0.684 / 0.269 | 0.629 / 0.341 |  |
| REFERENCE: logistic on the fixed sizer OUTPUT (lots in / out, mLOT, mSIGQ, mREG) | 0.513 / 0.348 | 0.470 / 0.288 | 0.524 / 0.344 |  |
| member trees (LightGBM 150 x 15) | 0.740 / 0.306 | 0.773 / 0.249 | 0.649 / 0.356 | YYYYY |
| member linear (logistic C 0.05) | 0.766 / 0.296 | 0.788 / 0.243 | 0.765 / 0.290 | YYYYY |
| member forest (extra trees 200) | 0.778 / 0.305 | 0.793 / 0.247 | 0.745 / 0.293 | YYYYY |
| member distance (Mahalanobis winner/loser) | 0.779 / 0.294 | 0.802 / 0.239 | 0.763 / 0.311 | YYYYY |
| COMMITTEE (S = 2 of voters) | 0.781 / 0.291 | 0.803 / 0.240 | 0.758 / 0.294 | |

### (b) the trade is straight-to-stop (never +0.2 R): 2852 labelled rows, 135 positives; voters ['linear', 'forest', 'distance']; ANSWERABLE: YES
| row | recent six months | pooled out-of-fold (mod-5) | forward split (60 / 40) | five rules |
|---|---|---|---|---|
| BASELINE book + side | 0.643 / 0.232 | 0.654 / 0.181 | 0.632 / 0.260 |  |
| BASELINE 2: trailing rate of the last 100 trades of the book | 0.617 / 0.241 | 0.635 / 0.187 | 0.634 / 0.236 |  |
| REFERENCE: logistic on the fixed sizer INPUTS (er20, range2R, session minutes, flow30/60/300, volrate) | 0.539 / 0.245 | 0.605 / 0.192 | 0.575 / 0.282 |  |
| REFERENCE: logistic on the fixed sizer OUTPUT (lots in / out, mLOT, mSIGQ, mREG) | 0.417 / 0.247 | 0.461 / 0.191 | 0.526 / 0.564 |  |
| member trees (LightGBM 150 x 15) | 0.468 / 0.256 | 0.636 / 0.188 | 0.592 / 0.285 | YYYYn |
| member linear (logistic C 0.05) | 0.721 / 0.693 | 0.722 / 0.276 | 0.705 / 0.230 | YYYYY |
| member forest (extra trees 200) | 0.714 / 0.222 | 0.733 / 0.176 | 0.649 / 0.244 | YYYYY |
| member distance (Mahalanobis winner/loser) | 0.713 / 0.224 | 0.732 / 0.177 | 0.719 / 0.226 | YYYYY |
| COMMITTEE (S = 2 of voters) | 0.731 / 0.221 | 0.742 / 0.173 | 0.716 / 0.228 | |

### (c) the trade reaches +0.5 of its target: 1541 labelled rows, 1075 positives; voters ['trees', 'linear', 'forest', 'distance']; ANSWERABLE: NO
| row | recent six months | pooled out-of-fold (mod-5) | forward split (60 / 40) | five rules |
|---|---|---|---|---|
| BASELINE book + side | 0.564 / 0.580 | 0.525 / 0.611 | 0.511 / 0.603 |  |
| BASELINE 2: trailing rate of the last 100 trades of the book | 0.481 / 0.586 | 0.535 / 0.620 | 0.474 / 0.571 |  |
| REFERENCE: logistic on the fixed sizer INPUTS (er20, range2R, session minutes, flow30/60/300, volrate) | 0.478 / 0.598 | 0.556 / 0.634 | 0.529 / 0.620 |  |
| REFERENCE: logistic on the fixed sizer OUTPUT (lots in / out, mLOT, mSIGQ, mREG) | 0.535 / 0.584 | 0.485 / 0.614 | 0.500 / 0.583 |  |
| member trees (LightGBM 150 x 15) | 0.495 / 0.590 | 0.562 / 0.616 | 0.526 / 0.566 | YYYYY |
| member linear (logistic C 0.05) | 0.530 / 0.587 | 0.582 / 0.614 | 0.534 / 0.597 | YYYYY |
| member forest (extra trees 200) | 0.464 / 0.627 | 0.585 / 0.616 | 0.522 / 0.959 | YYYYY |
| member distance (Mahalanobis winner/loser) | 0.526 / 0.586 | 0.583 / 0.622 | 0.544 / 0.570 | YYYYY |
| COMMITTEE (S = 2 of voters) | 0.539 / 0.585 | 0.596 / 0.610 | 0.531 / 0.588 | |

### (d) the trade reaches its Target: 1541 labelled rows, 582 positives; voters ['trees', 'forest', 'distance']; ANSWERABLE: NO
| row | recent six months | pooled out-of-fold (mod-5) | forward split (60 / 40) | five rules |
|---|---|---|---|---|
| BASELINE book + side | 0.603 / 0.684 | 0.632 / 0.628 | 0.639 / 0.706 |  |
| BASELINE 2: trailing rate of the last 100 trades of the book | 0.579 / 0.688 | 0.649 / 0.648 | 0.631 / 0.671 |  |
| REFERENCE: logistic on the fixed sizer INPUTS (er20, range2R, session minutes, flow30/60/300, volrate) | 0.551 / 0.705 | 0.611 / 0.661 | 0.566 / 0.759 |  |
| REFERENCE: logistic on the fixed sizer OUTPUT (lots in / out, mLOT, mSIGQ, mREG) | 0.597 / 0.679 | 0.599 / 0.638 | 0.494 / 0.792 |  |
| member trees (LightGBM 150 x 15) | 0.616 / 0.666 | 0.660 / 0.631 | 0.589 / 0.679 | YYYYY |
| member linear (logistic C 0.05) | 0.610 / 0.828 | 0.678 / 0.660 | 0.609 / 0.758 | YYYYn |
| member forest (extra trees 200) | 0.588 / 0.687 | 0.682 / 0.640 | 0.649 / 0.859 | YYYYY |
| member distance (Mahalanobis winner/loser) | 0.619 / 0.668 | 0.686 / 0.633 | 0.633 / 0.771 | YYYYY |
| COMMITTEE (S = 2 of voters) | 0.626 / 0.668 | 0.696 / 0.607 | 0.632 / 0.670 | |

## Action table (enter at half size when the STOP question is at or above a line; grid 0.60 to 0.90; cells at or above 0.80 right only)
None. Asia: no answerable stop question. London (a) and (b): 0 fires on every line (0.60, 0.65, ... 0.90) out-of-fold, in the recent six months and on the forward split, because the committee's calibrated odds do not reach 0.60 when the base rate is 8 % (full stop) and 5 % (straight-to-stop). Right share, fires per 100 entries and the share of Target trades halved: all empty. The grid was not changed.

## Cautions
- London (b) has 135 positives; the recent-six-month and forward numbers rest on a few dozen events. London (a) has 234 positives. The members' forward log-loss is sometimes worse than the baseline (distance Asia (a): 1.222; linear Asia (d): 0.941) while the AUC holds: the calibration curve (fit on pooled folds) does not carry to the forward half in a drifted base rate; a deployed form would need a rolling base rate.
- Answerable on AUC is not an action: for the ordered action (half size on a stop line) there is no cell.
- Nothing here touches pack 1; no sweeps; no pack built. Code serverC /mnt/l2/l2vast/_work_exlon/v2b_readout.py; data V2B_READOUT_AW.json and V2B_READOUT_LW.json.
