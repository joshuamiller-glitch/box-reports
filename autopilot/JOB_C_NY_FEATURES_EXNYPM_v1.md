# JOB C NY: EX-GATE's new inputs (momentum G1-G6, robust speeds, first-passage and regime) added to the NY ladder questions (EX-NYPM, 15 Dec 2026)

A real retrain on NY, not a second stage: the same boosted trees (200 rounds, 16 leaves, minimum leaf 300, every 25th row of the training folds) on the 42 NY pack inputs ("control", no new inputs) and on the 42 inputs plus each new group, scored out of fold (month index mod 5) on every 5th row of the held-out fold, ONLY on rows that have the new features (to 2026-11-05; roll-day trades removed by my flag; missing values left NaN for the trees). Last six months = entry date from 2026-06-14 (rows to 2026-11-05 only). AUC; "within bins" = AUC inside the state bins; log-loss gain = control log-loss minus the set's log-loss (positive = better). Sets tried: 4 (+ the control). Families of the whole Job C so far: 7 (first pass) + 2 sequence nets (page JOB_C_NY_SEQUENCE_EXNYPM_v1 when finished) + this feature test.

### NY PM: p_is_high (rows 999,610; last six months 156,404)

| inputs | AUC last six months | AUC out-of-fold | AUC within state bins | log-loss gain, all | log-loss gain, last six months |
|---|---|---|---|---|---|
| control: the 42 inputs only (no new inputs) | 0.757 | 0.748 | 0.706 | +0.0000 | +0.0000 |
| + G1-G6 momentum / effort / push / acceleration | 0.759 | 0.752 | 0.711 | +0.0043 | +0.0004 |
| + robust speeds (Theil-Sen, Kendall) | 0.761 | 0.749 | 0.708 | +0.0010 | +0.0038 |
| + first-passage odds and regime readings | 0.758 | 0.749 | 0.708 | +0.0023 | +0.0004 |
| + all new inputs | 0.763 | 0.751 | 0.710 | +0.0029 | +0.0044 |

### NY PM: p_back (reversal, halved before a new best) (rows 543,456; last six months 88,662)

| inputs | AUC last six months | AUC out-of-fold | AUC within state bins | log-loss gain, all | log-loss gain, last six months |
|---|---|---|---|---|---|
| control: the 42 inputs only (no new inputs) | 0.793 | 0.800 | 0.779 | +0.0000 | +0.0000 |
| + G1-G6 momentum / effort / push / acceleration | 0.789 | 0.799 | 0.778 | -0.0014 | -0.0041 |
| + robust speeds (Theil-Sen, Kendall) | 0.794 | 0.800 | 0.778 | -0.0003 | +0.0020 |
| + first-passage odds and regime readings | 0.794 | 0.800 | 0.779 | -0.0006 | +0.0016 |
| + all new inputs | 0.792 | 0.799 | 0.778 | -0.0015 | -0.0015 |

### NY PM: p_new_best_300 (rows 947,186; last six months 147,291)

| inputs | AUC last six months | AUC out-of-fold | AUC within state bins | log-loss gain, all | log-loss gain, last six months |
|---|---|---|---|---|---|
| control: the 42 inputs only (no new inputs) | 0.872 | 0.882 | 0.864 | +0.0000 | +0.0000 |
| + G1-G6 momentum / effort / push / acceleration | 0.873 | 0.883 | 0.866 | +0.0023 | +0.0015 |
| + robust speeds (Theil-Sen, Kendall) | 0.872 | 0.882 | 0.864 | +0.0005 | +0.0012 |
| + first-passage odds and regime readings | 0.872 | 0.883 | 0.866 | +0.0024 | +0.0005 |
| + all new inputs | 0.872 | 0.884 | 0.867 | +0.0035 | +0.0011 |

### NY AM: p_is_high (rows 1,301,339; last six months 216,777)

| inputs | AUC last six months | AUC out-of-fold | AUC within state bins | log-loss gain, all | log-loss gain, last six months |
|---|---|---|---|---|---|
| control: the 42 inputs only (no new inputs) | 0.774 | 0.796 | 0.749 | +0.0000 | +0.0000 |
| + G1-G6 momentum / effort / push / acceleration | 0.777 | 0.797 | 0.751 | +0.0017 | +0.0031 |
| + robust speeds (Theil-Sen, Kendall) | 0.778 | 0.798 | 0.753 | +0.0027 | +0.0053 |
| + first-passage odds and regime readings | 0.783 | 0.801 | 0.756 | +0.0063 | +0.0108 |
| + all new inputs | 0.783 | 0.801 | 0.756 | +0.0058 | +0.0118 |

### NY AM: p_back (reversal, halved before a new best) (rows 711,547; last six months 115,087)

| inputs | AUC last six months | AUC out-of-fold | AUC within state bins | log-loss gain, all | log-loss gain, last six months |
|---|---|---|---|---|---|
| control: the 42 inputs only (no new inputs) | 0.796 | 0.809 | 0.771 | +0.0000 | +0.0000 |
| + G1-G6 momentum / effort / push / acceleration | 0.797 | 0.810 | 0.772 | +0.0002 | +0.0010 |
| + robust speeds (Theil-Sen, Kendall) | 0.796 | 0.810 | 0.771 | +0.0006 | -0.0001 |
| + first-passage odds and regime readings | 0.797 | 0.810 | 0.772 | +0.0010 | +0.0007 |
| + all new inputs | 0.798 | 0.810 | 0.773 | +0.0010 | +0.0022 |

### NY AM: p_new_best_300 (rows 1,213,519; last six months 198,705)

| inputs | AUC last six months | AUC out-of-fold | AUC within state bins | log-loss gain, all | log-loss gain, last six months |
|---|---|---|---|---|---|
| control: the 42 inputs only (no new inputs) | 0.881 | 0.881 | 0.855 | +0.0000 | +0.0000 |
| + G1-G6 momentum / effort / push / acceleration | 0.883 | 0.882 | 0.858 | +0.0029 | +0.0035 |
| + robust speeds (Theil-Sen, Kendall) | 0.881 | 0.881 | 0.855 | -0.0000 | -0.0000 |
| + first-passage odds and regime readings | 0.883 | 0.882 | 0.857 | +0.0022 | +0.0032 |
| + all new inputs | 0.883 | 0.882 | 0.858 | +0.0026 | +0.0034 |

## Reading (4 input sets tried beside the control; a gain is named only if it also shows in the last six months)
- NY AM, "this is the high": the first-passage odds and regime readings are the one gain: AUC 0.783 against 0.774 in the last six months (+0.009; out of fold +0.005), log-loss gain +0.011 in the last six months, and the same with all new inputs; momentum G1-G6 and the robust speeds add +0.003 to +0.004 AUC. This is the only cell above +0.005 AUC, and it is one question of six; the whole-NY-AM log-loss gain is about 1% of the loss: small.
- NY PM: nothing clears +0.006 AUC on any question (this-is-the-high with all new inputs 0.763 against 0.757 recent, log-loss gain +0.004; back and new-best: +-0.004): the new inputs add nothing measurable in NY PM.
- p_back and p_new_best_300: every set is within +-0.003 AUC of the control in both sessions; log-loss gains of +0.001 to +0.004 on new-best from G1-G6 (both sessions) are the largest: tiny.
- EX-GATE's London finding (gain in G2 effort-versus-result, G3 push structure, G4 acceleration) does NOT carry to NY here: in NY the first-passage and regime group is the one that helps (NY AM, this-is-the-high), G1-G6 help a little on new-best in both sessions, the robust speeds add nothing. The HMM was fitted on bars before 2025-07-01, so the rows before are in-sample for it (the last-six-months rows are not).
- Not done: a pack revision. These are member skill figures, not dial cells (no shrunk figures); no profit tables. Source: /tmp/rb/wb/job_c_feats.py, jobc_feats_NP.json, jobc_feats_NY.json.
