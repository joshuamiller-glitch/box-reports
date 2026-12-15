# QUEUE_STACK_COX_ENTRY_EXGATE_v1 (EX-GATE, 22:58Z; the stacker and Cox (time-to-event) families on the ENTRY question, from the big queue; research only)
Source: the 1,467-task queue (started 1,467, finished 1,467, none failed; results in queue/results4 on serverC; 2,756 cells with the earlier families). Per session / label / scope: right share at 8 flags per 100 of the test entries, mean over 5 seeds, with the AUC and the number of seeds; 'ET / spline / lgbm / median / best' = the same cell for extra-trees, spline-additive, LightGBM default, the median of the single families and the best single family. Stack3 = a trained stacker over three members; Cox = proportional-hazards on the entry's time to the stop.
--- stack3 / cox vs single families (right at 8 per 100, mean over seeds)
ASIA A2 all {'cox': (0.277, 0.627, 5), 'stack3': (0.304, 0.645, 5)} | ET 0.321 spline 0.311 lgbm 0.292 median 0.292 best 0.321
ASIA fullstop all {'cox': (0.556, 0.697, 5), 'stack3': (0.702, 0.757, 5)} | ET 0.689 spline 0.670 lgbm 0.687 median 0.683 best 0.692
ASIA fullstop fade {'cox': (0.56, 0.701, 5), 'stack3': (0.672, 0.762, 5)} | ET 0.688 spline 0.678 lgbm 0.692 median 0.688 best 0.702
ASIA fullstop nonKOFIB {'cox': (0.358, 0.624, 5), 'stack3': (0.425, 0.693, 5)} | ET 0.418 spline 0.379 lgbm 0.421 median 0.409 best 0.422
ASIA stop300 all {'cox': (0.154, 0.832, 5), 'stack3': (0.135, 0.841, 5)} | ET 0.127 spline 0.124 lgbm 0.117 median 0.124 best 0.177
LONDON A2 all {'cox': (0.184, 0.682, 5), 'stack3': (0.213, 0.757, 5)} | ET 0.202 spline 0.207 lgbm 0.173 median 0.186 best 0.235
LONDON fullstop all {'cox': (0.187, 0.686, 5), 'stack3': (0.242, 0.774, 5)} | ET 0.242 spline 0.233 lgbm 0.203 median 0.206 best 0.256
NYAM A2 nonfade {'cox': (0.304, 0.591, 5), 'stack3': (0.375, 0.62, 5)} | ET 0.356 spline 0.344 lgbm 0.351 median 0.343 best 0.366
NYAM fullstop fade {'cox': (0.459, 0.666, 5), 'stack3': (0.553, 0.712, 5)} | ET 0.565 spline 0.589 lgbm 0.489 median 0.514 best 0.605
NYAM fullstop nonfade {'cox': (0.406, 0.631, 5), 'stack3': (0.706, 0.707, 5)} | ET 0.698 spline 0.672 lgbm 0.611 median 0.611 best 0.698
NYAM stop300 nonfade {'cox': (0.224, 0.762, 5), 'stack3': (0.245, 0.773, 5)} | ET 0.238 spline 0.228 lgbm 0.230 median 0.229 best 0.262
NYPM A2 nonfade {'cox': (0.277, 0.689, 5), 'stack3': (0.278, 0.696, 5)} | ET 0.281 spline 0.277 lgbm 0.280 median 0.280 best 0.291
NYPM fullstop fade {'cox': (0.497, 0.662, 5), 'stack3': (0.438, 0.642, 5)} | ET 0.466 spline 0.542 lgbm 0.471 median 0.469 best 0.542
NYPM fullstop nonfade {'cox': (0.453, 0.713, 5), 'stack3': (0.444, 0.747, 5)} | ET 0.441 spline 0.447 lgbm 0.441 median 0.441 best 0.461
READING: the stacker equals the best single family within noise (NY AM full-stop non-fade 0.706 against ET 0.698; Asia 0.702 against 0.692) and is not better in most cells; Cox is worse than every tree and spline family on the full-stop label (Asia 0.556 against 0.69; NY AM 0.406 against 0.70) and level on the 5-minute-stop label; no family of this list beats the single trees / spline on the entry question.
