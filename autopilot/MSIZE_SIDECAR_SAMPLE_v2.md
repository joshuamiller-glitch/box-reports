MSIZE_SIDECAR_SAMPLE (EX-LON, 13 Dec 2026, v2 of this file: bundle_exlon_msize_v6 / ASIA_start_half, input tosess_end renamed tosess_end, same models; plain text; all numbers copied from the bundle files)

1. MANIFEST OF ASIA_start_half (bundle_exlon_msize_v6), VERBATIM (manifest.json):
{
 "bundle": "bundle_exlon_msize_v6",
 "created": "2026-12-12",
 "target": "ASIA_start_half",
 "decision": "ENTRY: probability that the trade goes to a full stop (last exit by the stop order at >= 0.9 x original stop) without ever reaching 0.25 stop in favour; ACTION on a flagged entry = half size (round half up, min 1; 1-lot unchanged) AFTER the cap and the clip, BEFORE the ER half and pair half",
 "features": [
  "S1_er20",
  "S2_range2R",
  "S3_sess_min",
  "S4_stops_so_far",
  "S5_book",
  "S6_flow30",
  "S7_flow60",
  "S8_flow300",
  "S9_volrate",
  "T_over_R",
  "R",
  "side",
  "hr",
  "tosess_end"
 ],
 "feature_definitions": "MODEL_TEAM_INPUTS_AND_PARITY_WOPS_v2.md section C (S1-S9) + entry inputs T_over_R, R, side, hr, tosess_end; missing S1 / S2: NaN allowed (LightGBM native; logistic and forest read NaN as 0, as trained)",
 "models": [
  {
   "name": "lgbm",
   "file": "model_lgbm.json",
   "kind": "trees"
  },
  {
   "name": "logit",
   "file": "model_logit.json",
   "kind": "linear"
  },
  {
   "name": "et",
   "file": "model_et.json",
   "kind": "trees (forest: leaf values pre-divided by the number of trees, link identity)"
  }
 ],
 "ensemble": {
  "type": "mean",
  "models": [
   "lgbm",
   "logit",
   "et"
  ],
  "note": "each member is turned into a RANK (empirical cdf of its in-sample training scores, stored as the monotone calibration table, a step encoded with nextafter pairs); ensemble = mean of the three ranks"
 },
 "bands": [
  {
   "lo": 0.0,
   "hi": 0.8,
   "name": "B1",
   "action": "no action"
  },
  {
   "lo": 0.8,
   "hi": 0.9,
   "name": "B2",
   "action": "flag at HIGH (top 20 percent)"
  },
  {
   "lo": 0.9,
   "hi": 0.95,
   "name": "B3",
   "action": "flag at MEDIUM (top 10 percent)"
  },
  {
   "lo": 0.95,
   "hi": 1.0000001,
   "name": "B4",
   "action": "flag at LOW (top 5 percent)"
  }
 ],
 "thresholds": {
  "ensemble": {
   "LOW": 0.95,
   "MEDIUM": 0.9,
   "HIGH": 0.8
  }
 },
 "dials": {
  "LOW": "top 5 percent of the training ensemble ranks",
  "MEDIUM": "top 10 percent",
  "HIGH": "top 20 percent"
 },
 "dial_thresholds": {
  "LOW": 0.95,
  "MEDIUM": 0.9,
  "HIGH": 0.8
 },
 "dial_share": {
  "LOW": 0.05,
  "MEDIUM": 0.1,
  "HIGH": 0.2
 },
 "train_set": "ALL_EQ, all entries of the 13 months of v7 labels; same recipe as the monthly research fits behind the exact rows (the exact rows are rolling: each month fitted on the months before it)",
 "repro_vs_exact_flag_files": [
  {
   "session": "ASIA",
   "dial": 0.05,
   "evaluator": "library(searchsorted)",
   "entries": 3341,
   "flag_here": 118,
   "flag_v2": 118,
   "mismatches": 0,
   "unmatched": 0
  },
  {
   "session": "ASIA",
   "dial": 0.05,
   "evaluator": "bundle JSON evaluator",
   "entries": 3341,
   "flag_here": 118,
   "flag_v2": 118,
   "mismatches": 0,
   "unmatched": 0
  },
  {
   "session": "ASIA",
   "dial": 0.1,
   "evaluator": "library(searchsorted)",
   "entries": 3341,
   "flag_here": 320,
   "flag_v2": 320,
   "mismatches": 0,
   "unmatched": 0
  },
  {
   "session": "ASIA",
   "dial": 0.1,
   "evaluator": "bundle JSON evaluator",
   "entries": 3341,
   "flag_here": 320,
   "flag_v2": 320,
   "mismatches": 0,
   "unmatched": 0
  },
  {
   "session": "ASIA",
   "dial": 0.2,
   "evaluator": "library(searchsorted)",
   "entries": 3341,
   "flag_here": 704,
   "flag_v2": 704,
   "mismatches": 0,
   "unmatched": 0
  },
  {
   "session": "ASIA",
   "dial": 0.2,
   "evaluator": "bundle JSON evaluator",
   "entries": 3341,
   "flag_here": 704,
   "flag_v2": 704,
   "mismatches": 0,
   "unmatched": 0
  }
 ],
 "leak_check": "PENDING (W-OPS audit)",
 "feature_set_id": "FS_MSIZE_S1_S9",
 "session": "ASIA",
 "action": {
  "name": "start_half",
  "stage": "ENTRY decision, before the order: enter at HALF of the lots computed so far (cap, clip, then this half; ER half and pair half after it); round half up, min 1; a 1-lot trade is not changed",
  "half_done_required": null,
  "when": "once per entry, at the decision second (the engine entry second)"
 },
 "book_codes": {
  "KO-FIB": 0,
  "KO-RVWB": 1,
  "AS-PNF": 2,
  "AS-RSI": 3,
  "KO-FADE": 4,
  "AS-FADE": 5,
  "KO-V3B16": 6
 },
 "book_feature": "S5_book",
 "cap_usd": 15000,
 "trained_at": 10000,
 "note": "Asia start_half = the M-SIZE v4 model files unchanged (hashes identical to bundle_exlon_msize_v4/msize_asia). exact rows: research-team rolling fits K10 on top of the pair: 5 percent +9.3 / +6.4 / +9.9 / +8.0 / +4.8k, 10 percent -53.2 / -20.0 / +2.6 / +4.0 / +4.2k (2026 / 32w / 13w / 8w / 6w); K15 research rows 5 percent +10.6 / +6.3 / +9.7 / +7.8 / +4.6k. Proposed dial LOW. The shipped model is one fit on all 13 months.",
 "clock_note": {
  "S3_sess_min": "minutes from 18:00 ET (the session open; at the weekly open Sunday 18:00 ET) to the entry decision second",
  "hr": "ET clock hours (decimal) at the entry minute",
  "tosess_end": "minutes to the session END: (26 - hr) x 60 for hr >= 12 (evening), (2 - hr) x 60 after midnight (session end 02:00 ET); NOT 960 - et_min"
 },
 "rename_note": "v6 = v5 with the input tosess_end renamed tosess_end (identical values; the relay computes tosess_end as 960 - et_min in every session); model files byte-identical to v4/v5 (position-based, no names inside)"
}

2. MEMBER FILES (model_lgbm.json, model_logit.json, model_et.json), keys and rules:

LightGBM member: top-level keys ['kind', 'link', 'base', 'trees', 'calibration']; kind "trees", link "sigmoid", base 0.0. Each tree has keys {'strict': 'bool', 'feature': 'list', 'threshold': 'list', 'left': 'list', 'right': 'list', 'default_left': 'list', 'missing': 'list', 'leaf': 'list'} (arrays indexed by node; feature -1 = leaf; strict false: go left when x <= threshold; missing 0/1/2 and default_left as in bundle_eval.eval_tree; NaN follows LightGBM native rule per node). Raw margin z = base + sum of the leaf values of all trees; p = sigmoid(z).

Logistic member: top-level keys ['kind', 'link', 'intercept', 'coef', 'mean', 'scale', 'impute', 'calibration']; kind "linear", link "sigmoid". z = intercept + sum_i coef[i] * ((x[i] - mean[i]) / scale[i]); NaN input is replaced by impute[i] (all zeros) BEFORE scaling; p = sigmoid(z).

Extra-trees (forest) member: top-level keys ['kind', 'link', 'base', 'trees', 'calibration']; kind "trees", link "identity", base 0.0; the leaf values are PRE-DIVIDED by the number of trees (150 trees), so the sum of the leaves is the mean class-1 probability: z = sum of leaf values; p = z (identity link, no sigmoid). missing = 0 in every node: a NaN input is read as 0.0 and then compared; strict false (x <= threshold goes left). Tree keys {'strict': 'bool', 'feature': 'list', 'threshold': 'list', 'left': 'list', 'right': 'list', 'default_left': 'list', 'missing': 'list', 'leaf': 'list'}.

RANK TABLE (every member, key "calibration"): type string "isotonic", keys "x" (ascending) and "y": linear interpolation, flat outside [x[0], x[-1]] (bundle_eval.calibrate). It encodes a step function: the empirical cdf of that member's own training probabilities (y = share of training probabilities strictly below x; each step is written as the pair x_prev+ulp (nextafter), then x with the same y; the final point x_last+ulp -> 1.0). So c = calibrate(p) is the member's RANK in [0, 1] among the training scores; ties are handled by the step pairs (equal p gives the same c). Tables: lgbm {'type': 'isotonic', 'n_points': 7396, 'x[0..2]': [0.008383978783719867, 0.008383978783719869, 0.008771324714048638], 'y[0..2]': [0.0, 0.00026616981634282674, 0.00026616981634282674], 'last x,y': (0.7705091445355505, 1.0)}; logit {'type': 'isotonic', 'n_points': 7512, 'x[0..2]': [0.018598335130990337, 0.01859833513099034, 0.02372758727020375], 'y[0..2]': [0.0, 0.00026616981634282674, 0.00026616981634282674], 'last x,y': (0.48498210043881473, 1.0)}; et {'type': 'isotonic', 'n_points': 7472, 'x[0..2]': [0.015195335638658618, 0.01519533563865862, 0.015550312455994222], 'y[0..2]': [0.0, 0.00026616981634282674, 0.00026616981634282674], 'last x,y': (0.2938656706846759, 1.0)}.

ENSEMBLE: ensemble = mean of the three ranks c (lgbm, logit, et): ensemble.type "mean", models [lgbm, logit, et]. Dial rule (manifest thresholds / dial_thresholds): flag (half size) when ensemble >= threshold: LOW 0.95 (top 5 percent), MEDIUM 0.90 (top 10 percent), HIGH 0.80 (top 20 percent). The manifest "bands" block is B1 below 0.80, B2 0.80-0.90, B3 0.90-0.95, B4 0.95 and above (bundle_eval band lookup); act_LOW, act_MEDIUM, act_HIGH in the test vectors are the three flags.

TOLERANCE (the sidecar must reproduce its own test vectors, else NO MODEL ACTION): arithmetic in IEEE double with the operation order of bundle_eval.py (plain loops, math.exp for the sigmoid). FINAL tolerance (fixed by W-OPS): member z and p to 2e-8 absolute, rank c and ensemble to 1e-6 absolute (W-OPS's recomputation with bundle_eval matched the stored ensemble to 5e-9 on all 200 vectors of msize_asia), and the three flags act_LOW / act_MEDIUM / act_HIGH must match EXACTLY on every row. A rank-table step is 3e-4 high (training set 3,757 entries), so a mismatch of a single step in one member (about 1e-4 in the ensemble) means the inputs or the arithmetic differ: refuse.

PACKAGING AND LOADING: the sidecar identifies the three members only by the manifest 'models' list (names lgbm, logit, et and their files), never by file order; before loading it checks that sha256sum -c SHA256SUMS passes on the unpacked folder and that the SHA-256 of SHA256SUMS equals the value in the first line of the BUNDLE_ID of bundle_exlon_msize_v6 (SHA-256 of SHA256SUMS 6a8273c60f7345737f8c8663e8e23ee66303a2d5f897539ccbbe263b785d198e). Any failure of its own test vectors = NO MODEL ACTION.

3. HEADER LINE of test_vectors.csv (ASIA_start_half, 200 rows):
S1_er20,S2_range2R,S3_sess_min,S4_stops_so_far,S5_book,S6_flow30,S7_flow60,S8_flow300,S9_volrate,T_over_R,R,side,hr,tosess_end,lgbm_z,lgbm_p,lgbm_c,logit_z,logit_p,logit_c,et_z,et_p,et_c,ensemble,act_LOW,act_MEDIUM,act_HIGH,band

4. FIVE FULL ROWS (inputs in header order; z, p, c per member; ensemble; act_LOW, act_MEDIUM, act_HIGH, band). Rows 1-2 are flagged at MEDIUM, rows 3-5 are not:

row 1: 0.26812484639960676,1.8916666666666666,11.716666666666667,0.0,0.0,0.20701754385964913,-0.09407665505226481,0.047103755569700825,3.828368163628279,4.0,30.0,1.0,18.183333333333334,469.0,-0.95394585,0.27809197,0.96247006,-1.31232971,0.21209726,0.93691775,0.18651375,0.18651375,0.92706947,0.94215243,0,1,1,B3

row 2: 0.10318471337579618,0.6916666666666667,84.3,1.0,0.0,0.3103448275862069,0.3728813559322034,0.0859106529209622,1.585666293393057,4.0,30.0,-1.0,19.4,396.0000000000001,-1.50793133,0.18124557,0.86026085,-1.40187050,0.19751946,0.91935055,0.19166974,0.19166974,0.93345755,0.90435631,0,1,1,B3

row 3: 0.2115987460815047,0.7277777777777777,184.08333333333334,3.0,2.0,-0.24096385542168675,-0.0,0.06267806267806268,2.129667624128026,1.0,45.0,-1.0,21.066666666666666,296.0,-1.73054556,0.15051781,0.77348949,-1.86162000,0.13451434,0.74021826,0.13274061,0.13274061,0.75299441,0.75556739,0,0,0,B1

row 4: nan,0.37222222222222223,4.783333333333333,0.0,2.0,0.4594594594594595,0.2214765100671141,0.05830903790087463,3.1434599156118144,1.0,45.0,-1.0,18.066666666666666,476.0,-2.26702742,0.09389080,0.53287197,-2.19075263,0.10058399,0.55948895,0.11394706,0.11394706,0.61511845,0.56915979,0,0,0,B1

row 5: 0.13086830078936434,0.2708333333333333,50.11666666666667,3.0,1.0,0.5061728395061729,0.4644808743169399,0.18937644341801385,1.3135542529010646,1.0,60.0,1.0,18.833333333333332,430.00000000000006,-3.26482144,0.03679794,0.21160500,-2.90212596,0.05204857,0.22624434,0.04781463,0.04781463,0.12776151,0.18853695,0,0,0,B1
