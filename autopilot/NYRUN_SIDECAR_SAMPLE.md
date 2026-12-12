# NYRUN_SIDECAR_SAMPLE (v2: option (a) per the relay's 2200Z order: the model acts on the books other than NY-NODE / NY-OFI and never where WL05 already moved the stop; EX-NYPM, 12 Dec 2026; research only; the sample of bundle_wb_nyrun_v002 for the sidecar; W-OPS co-verifies)
Bundle: /mnt/l2/l2vast/_bundles/bundle_wb_nyrun_v002 (14 files, 5,475,109 bytes, SHA-256 of SHA256SUMS 7a217c0f995b561d6eab9b38ab2afd61c3063f2b13ad4a879237ceddc9222135). Targets: NYAM_run_stop_entry and NYPM_run_stop_entry (the same layout; the NYPM target has its own thresholds and models). Each target folder: manifest.json, model_et.json, model_lgbm.json, model_ridge.json, test_vectors.csv, SHA256SUMS.

## 1. THE EXACT manifest.json OF NYAM_run_stop_entry (full text)
```
{
 "bundle": "bundle_wb_nyrun_v002",
 "created": "2026-12-12",
 "target": "run_stop_entry_value",
 "session": "NYAM",
 "feature_set": "TEAM_NYPM_V1+PRINTS (30 inputs; definitions MODEL_TEAM_INPUTS_AND_PARITY_WOPS.md + MODEL_TEAM_INPUTS_EXNYPM.md; missing input = 0)",
 "features": [
  "opT",
  "pkT",
  "gbT",
  "opR",
  "pkR",
  "wR",
  "age_s",
  "T_over_R",
  "side",
  "bookc",
  "et_min",
  "tobell",
  "N1_pbR",
  "N2_sec_best",
  "N3_dstopR",
  "N4_chg30R",
  "N5_chg60R",
  "N10_half_done",
  "N11_lots_share",
  "F1_es5",
  "F2_es2",
  "F3_rty5",
  "F4_ym5",
  "F5_j65",
  "F6_esnq5",
  "N6_d30",
  "N7_d60",
  "N8_pace30",
  "N9_big30",
  "N12_rng60R"
 ],
 "missing_value": 0.0,
 "training": {
  "label_set": "LS1 (EXGATE v7H + v7)",
  "weeks": "2024-07-01 .. 2026-12-07",
  "weighting": "half-life 6 months",
  "rows": 182670,
  "refit": "everything incl. 7-11 Dec"
 },
 "output": {
  "kind": "regression",
  "unit": "stops per lot: the dollars-per-lot-per-stop gain of moving the stop to the entry price at this step",
  "link": "identity",
  "calibration": "none"
 },
 "models": [
  {
   "name": "et",
   "file": "model_et.json",
   "kind": "trees",
   "family": "ET"
  },
  {
   "name": "lgbm",
   "file": "model_lgbm.json",
   "kind": "trees",
   "family": "BOOST"
  },
  {
   "name": "ridge",
   "file": "model_ridge.json",
   "kind": "linear",
   "family": "LOGIT/ridge"
  }
 ],
 "ensemble": {
  "type": "vote",
  "k": 2,
  "of": 3,
  "rule": "act when at least 2 of the 3 member scores are at or above their own threshold for the chosen dial"
 },
 "thresholds": {
  "et": {
   "LOW": 0.15546629595586817,
   "MEDIUM": 0.0868454023673726,
   "HIGH": 0.02487148316670052
  },
  "lgbm": {
   "LOW": 0.1900742671803807,
   "MEDIUM": 0.11231673648994894,
   "HIGH": 0.036485919517856624
  },
  "ridge": {
   "LOW": 0.11073093116283417,
   "MEDIUM": 0.0823650136590004,
   "HIGH": 0.05002259090542793
  }
 },
 "dials": {
  "LOW": "top 5 percent of the training scores",
  "MEDIUM": "top 10 percent",
  "HIGH": "top 20 percent"
 },
 "action": {
  "name": "STOP_TO_ENTRY",
  "stage": "after the half only (N10_half_done = 1)",
  "when": "first 5-second step of the trade where the vote fires; at most once per trade; executes at the next print: the working stop order is moved to the entry price (never loosened)",
  "floor": "cap lots underneath; the stop can only move toward the price"
 },
 "parity_max_abs_diff": {
  "et": 2.7755575615628914e-16,
  "lgbm": 0.0,
  "ridge": 4.7884557097255254e-08
 },
 "cap_lots_note": "dollars in the validation are at the Sunday cap lots",
 "note_v002": "model JSONs carry calibration {type: none} for the v007 evaluator"
}
```

## 2. JSON LAYOUT OF EACH MEMBER KIND (cut-down examples: ILLUSTRATIVE, not the shipped trees; the real files have 60 ET trees, 120 LightGBM trees, depth up to 10 / 15 leaves up to 15; all share this layout)
### 2a. Extra Trees member (kind "trees", link "identity", base 0.0; the file holds 60 trees; each tree's leaf values are ALREADY divided by 60, so the output = base + the SUM of the 60 leaf values). Two trees cut to depth 2:
```
{"kind": "trees", "link": "identity", "base": 0.0, "trees": [{"strict": false, "feature": [12, 2, -1, -1, 7, -1, -1], "threshold": [0.6149590277488325, 0.8089828463370241, 0.0, 0.0, 0.895843590250634, 0.0, 0.0], "left": [1, 2, -1, -1, 5, -1, -1], "right": [4, 3, -1, -1, 6, -1, -1], "default_left": [1, 1, 1, 1, 1, 1, 1], "missing": [2, 2, 2, 2, 2, 2, 2], "leaf": [0.0, 0.0, 0.0004607351729256921, 0.0017453169278471667, 0.0, 0.0032869378679070984, 0.001021238754473178]}, {"strict": false, "feature": [12, 17, -1, -1, 12, -1, -1], "threshold": [0.20044886385523675, 0.4359557490963283, 0.0, 0.0, 0.3401688422976065, 0.0, 0.0], "left": [1, 2, -1, -1, 5, -1, -1], "right": [4, 3, -1, -1, 6, -1, -1], "default_left": [1, 1, 1, 1, 1, 1, 1], "missing": [2, 2, 2, 2, 2, 2, 2], "leaf": [0.0, 0.0, 0.0002288927149544426, 7.80275928149191e-05, 0.0, 0.0005442062102337557, 0.00073692185319989]}], "calibration": {"type": "none"}}
```
### 2b. LightGBM member (kind "trees", link "identity", base 0.0; 120 trees; output = base + the SUM of the leaf values reached). Two trees cut to depth 2:
```
{"kind": "trees", "link": "identity", "base": 0.0, "trees": [{"strict": false, "feature": [3, 9, -1, -1, 0, -1, -1], "threshold": [-0.132291667163372, 1.0000000180025095e-35, 0.0, 0.0, 0.05520833283662797, 0.0, 0.0], "left": [1, 2, -1, -1, 5, -1, -1], "right": [4, 3, -1, -1, 6, -1, -1], "default_left": [1, 1, 1, 1, 1, 1, 1], "missing": [0, 0, 0, 0, 0, 0, 0], "leaf": [0.0, 0.0, 0.016375347294734822, 0.035936246280498615, 0.0, 0.021876945458757926, 0.019700983543449575]}, {"strict": false, "feature": [14, 9, -1, -1, 0, -1, -1], "threshold": [0.8529513776302339, 1.0000000180025095e-35, 0.0, 0.0, 0.12708333134651187, 0.0, 0.0], "left": [1, 2, -1, -1, 5, -1, -1], "right": [4, 3, -1, -1, 6, -1, -1], "default_left": [1, 1, 1, 1, 1, 1, 1], "missing": [0, 0, 0, 0, 0, 0, 0], "leaf": [0.0, 0.0, -0.005193481195579184, 0.013463611948792281, 0.0, -0.0004065164464794877, -0.0015767085403538056]}], "calibration": {"type": "none"}}
```
### 2c. Ridge member IN FULL (kind "linear", link "identity"; output = intercept + sum over i of coef[i] x (x[i] - mean[i]) / scale[i]; the order of the 30 entries is the order of manifest "features"; there is NO "impute" key: never send NaN to this member, send 0 for a missing input exactly as in training):
```
{"kind": "linear", "link": "identity", "intercept": 0.020161233842372894, "coef": [-0.011438176035881042, 0.004788742400705814, 0.03470132499933243, -0.0014081256231293082, 0.001907608238980174, 0.0019787331111729145, 0.002028148155659437, 0.0019810046069324017, 0.001926613156683743, 0.0016004177741706371, -0.0004851248231716454, 0.0004808296507690102, 0.006288799457252026, -0.003533896990120411, -0.0013839957537129521, 0.004347351845353842, 0.002435845322906971, -0.01228542160242796, -0.0046692341566085815, -0.00036667624954134226, 0.001162156229838729, -0.002905741333961487, 0.0007091384613886476, 0.002618522383272648, -0.0014553999062627554, -0.00011826231639133766, 0.0011997214751318097, 0.0006330330506898463, 0.0025615484919399023, -3.094571002293378e-05], "mean": [0.42886418589081493, 0.7866205561789347, 0.35775637083451267, 0.25658529077701125, 0.4484078739906088, 0.2422953715829516, 1305.2897574861772, 0.5935986617192681, 0.40268243280232113, 4.0367493293917995, 637.7975511436987, 322.20244886340157, 0.1918225832512899, 371.5418973883234, 1.2534320087041828, 0.019082430102084404, 0.037355475217215765, 0.9384354300104013, 0.5740442751663466, 0.03420033189031919, 0.01504413014830838, 0.027417430731872663, 0.01459662605636143, -0.0031172898763585466, -0.025757526785566327, 0.01245649710538152, 0.016632174570835576, 1.0165519526147448, 0.02428681221829487, 0.20770439871798901], "scale": [0.7417972569453363, 0.6689825033058019, 0.3374876824753904, 0.36412823875303457, 0.3256212891780427, 0.1936498450320255, 1291.1031487187192, 0.26418461996364756, 0.9153397502088523, 2.2560567333710684, 42.838789538012605, 42.83878952933407, 0.18037949452120033, 627.1826917655762, 0.3638214264283364, 0.1096591306698396, 0.15002659790710948, 0.24036300404095995, 0.1292395817499348, 0.07133035706707762, 0.04665165419785981, 0.13101816319377624, 0.08572026544511069, 0.042579227560399426, 0.057664068348712426, 0.15330202474077045, 0.11795809763110303, 0.41265212570190096, 0.03637753568002468, 0.14942086070540278], "calibration": {"type": "none"}}
```

## 3. HOW A TREE IS WALKED
Node 0 is the root. At node n: feature[n] < 0 means a LEAF: add leaf[n] and stop. Otherwise read v = x[feature[n]]; with strict = false (every tree in this bundle) go LEFT when v <= threshold[n] (less-or-equal), else RIGHT; left[n] / right[n] are node indices. NaN / missing: the trees were trained on inputs where a missing value was replaced by 0.0, so the sidecar MUST SEND 0.0 FOR EVERY MISSING INPUT TO EVERY MEMBER (trees and ridge). If a NaN does reach a tree: the ET trees have missing = 2 and default_left = 1 (NaN goes LEFT); the LightGBM trees carry the dump values (missing 0 = NaN is read as 0.0 then compared; missing 1 = NaN or a value within 1e-35 of 0 follows default_left); the v007 evaluator's eval_tree implements exactly these rules. The ridge member has no NaN rule: a NaN gives a NaN score (a failure, see NYRUN_LIVE_RULE.md). Thresholds are float64; the 30 inputs are float32 values converted to float64 (the vectors are given to 9 significant digits).

## 4. HOW THE MEMBERS COMBINE (vote 2 of 3, per dial) AND WHERE THE THRESHOLDS SIT
Each member outputs a raw expected gain in stops per lot (identity link, calibration {"type":"none"}: the score is used as it is). The manifest key "thresholds" holds, per member (et, lgbm, ridge) and per dial (LOW, MEDIUM, HIGH), the member's own threshold. For the chosen dial: member_vote = 1 if the member's raw output >= its own threshold else 0 (greater-or-equal). VOTES = the sum of the three. ACT when VOTES >= 2 (manifest ensemble: type "vote", k = 2, of = 3) AND half_done = 1 (input N10) AND the trade has not been acted on already. There is no averaging of the scores and no sigmoid. Starting dial: MEDIUM.

## 5. TEN FULL TEST-VECTOR ROWS OF NYAM_run_stop_entry (the first ten rows of test_vectors.csv; 30 inputs in manifest order, each member's raw output, the votes at LOW / MEDIUM / HIGH and the act flag = votes >= 2 and half_done = 1; verified against the v007 evaluator functions eval_tree / score_trees / score_linear)
Input order: 0:opT, 1:pkT, 2:gbT, 3:opR, 4:pkR, 5:wR, 6:age_s, 7:T_over_R, 8:side, 9:bookc, 10:et_min, 11:tobell, 12:N1_pbR, 13:N2_sec_best, 14:N3_dstopR, 15:N4_chg30R, 16:N5_chg60R, 17:N10_half_done, 18:N11_lots_share, 19:F1_es5, 20:F2_es2, 21:F3_rty5, 22:F4_ym5, 23:F5_j65, 24:F6_esnq5, 25:N6_d30, 26:N7_d60, 27:N8_pace30, 28:N9_big30, 29:N12_rng60R
row 0: inputs = 0.224999994, 0.600000024, 0.375, 0.112499997, 0.300000012, 0.390625, 960, 0.5, -1, 2, 717, 243, 0.1875, 116.212349, 1.09687495, -0.078125, -0.125, 1, 0.666666687, 0.0734730363, 0.0223727953, 0.0574279465, -0.0117064035, 0.0236257687, -0.0850652084, -0.365967363, -0.212449253, 0.771909475, 0.0466200449, 0.162499994 | et = -0.0250397846, lgbm = -0.00303246334, ridge = 0.00782640894 | votes LOW/MEDIUM/HIGH = 0/0/0 | act LOW/MEDIUM/HIGH = 0/0/0
row 1: inputs = -0.0687500015, 0.637499988, 0.706250012, -0.0229166672, 0.212500006, 0.112499997, 285, 0.333333343, 1, 0, 622.75, 337.25, 0.235416666, 250.855225, 0.972916663, -0.12083333, 0.0583333336, 1, 0.5, -0.0328828394, -0.0755982101, -0.063331224, -0.0900486633, -0.0236332119, -0.0319993459, -0.094339624, -0.000738007366, 1.10149193, 0, 0.291666657 | et = -0.0543550067, lgbm = -0.0943217471, ridge = 0.0501781328 | votes LOW/MEDIUM/HIGH = 0/0/1 | act LOW/MEDIUM/HIGH = 0/0/0
row 2: inputs = 0.481249988, 0.668749988, 0.1875, 0.320833325, 0.445833325, 0.0833333358, 285, 0.666666687, 1, 6, 579.75, 380.25, 0.125, 10.5303421, 1.29999995, -0.00833333377, -0.0250000004, 1, 0.666666687, 0.00955901109, 0.025494758, 0.161351234, -0.00380365527, -0.0078125, -0.090915814, 0.117891818, 0.0156862754, 0.734860182, 0.0152565883, 0.291666657 | et = -0.000429419335, lgbm = -0.0184952859, ridge = -0.0096014551 | votes LOW/MEDIUM/HIGH = 0/0/0 | act LOW/MEDIUM/HIGH = 0/0/0
row 3: inputs = 0.00416666688, 0.600000024, 0.595833361, 0.00208333344, 0.300000012, 0.600000024, 3745, 0.5, 1, 1, 641.416687, 318.583344, 0.297916681, 327.641663, 0.983333349, -0.0270833336, -0.00208333344, 1, 0.5, -0.0290163457, -0.0225697234, -0.0982973501, -0.0367547497, -0.0394383967, 0.0689132586, 0.0847457647, -0.00353356893, 0.691151917, 0.0915254205, 0.0791666657 | et = 0.151801376, lgbm = 0.201786365, ridge = 0.0589364985 | votes LOW/MEDIUM/HIGH = 1/2/3 | act LOW/MEDIUM/HIGH = 0/1/1
row 4: inputs = 0.331250012, 0.637499988, 0.306250006, 0.220833331, 0.425000012, 0.0333333351, 35, 0.666666687, -1, 6, 572.583313, 387.416656, 0.204166666, 5.33638763, 1.24583328, 0.162499994, 0.220833331, 1, 0.5, -0.00635667285, -0.038152162, 0.0390236974, -0.30036968, 0.00789141376, -0.301621974, 0.0875058472, 0.0867129713, 1.23526633, 0, 0.629166663 | et = 0.00345173788, lgbm = -0.0238626947, ridge = 0.0252007273 | votes LOW/MEDIUM/HIGH = 0/0/0 | act LOW/MEDIUM/HIGH = 0/0/0
row 5: inputs = 0.112499997, 0.8125, 0.699999988, 0.0562499985, 0.40625, 0.0687500015, 400, 0.5, 1, 2, 654.666687, 305.333344, 0.349999994, 231.073654, 1.03125, -0.0125000002, -0.00312500005, 1, 0.666666687, -0.022502251, -0.0353561342, -0.0820490867, -0.0606439635, 0, -0.0283519141, -0.0728155375, -0.111617312, 0.63182199, 0, 0.109375 | et = -0.00788375231, lgbm = -0.00469603748, ridge = 0.0528064764 | votes LOW/MEDIUM/HIGH = 0/0/1 | act LOW/MEDIUM/HIGH = 0/0/0
row 6: inputs = -0.366666675, 0.583333313, 0.949999988, -0.183333337, 0.291666657, 0.21041666, 1515, 0.5, 1, 1, 625.25, 334.75, 0.474999994, 910.872314, 0.800000012, -0.114583336, -0.03125, 1, 0.5, -0.00952108949, -0.0317299142, 0.0244969372, -0.0733081251, -0.0157232713, 0.0237575714, 0.0032017075, 0.0829493105, 1.37280703, 0.0117395949, 0.141666666 | et = 0.175314862, lgbm = 0.159706384, ridge = 0.089744157 | votes LOW/MEDIUM/HIGH = 1/3/3 | act LOW/MEDIUM/HIGH = 0/1/1
row 7: inputs = -0.487500012, 0.681249976, 1.16875005, -0.162499994, 0.22708334, 0.177083328, 50, 0.333333343, -1, 0, 610.833313, 349.166656, 0.389583319, 41.9700623, 0.845833361, -0.329166681, -0.162499994, 1, 0.5, 0.0136314072, 0.0885377675, 0.0617553033, -0.0569722205, -0.00797003228, -0.0558960848, -0.143958867, 0.045213595, 1.35770547, 0.0263496153, 0.404166669 | et = -0.113049565, lgbm = -0.064174959, ridge = 0.102315738 | votes LOW/MEDIUM/HIGH = 0/1/1 | act LOW/MEDIUM/HIGH = 0/0/0
row 8: inputs = -0.341666669, 0.529166639, 0.870833337, -0.170833334, 0.264583319, 0.324999988, 245, 0.5, -1, 7, 658.083313, 301.916656, 0.435416669, 165.560791, 0.847916663, 0.0500000007, 0.0625, 1, 0.5, 0.109224506, -0.0430934466, 0.17605634, 0.112722337, -0.0079751173, -0.0182406437, 0.0205882359, 0.0184049085, 0.804467678, 0, 0.310416669 | et = -0.0534755024, lgbm = -0.167309816, ridge = 0.0862074216 | votes LOW/MEDIUM/HIGH = 0/1/1 | act LOW/MEDIUM/HIGH = 0/0/0
row 9: inputs = 0.487500012, 0.608333349, 0.12083333, 0.243750006, 0.304166675, 0.254166663, 815, 0.5, 1, 1, 682.583313, 277.416656, 0.0604166649, 18.4332428, 1.25625002, 0.0270833336, 0.0333333351, 1, 0.5, 0.0290782209, 0.00969086122, 0.025425883, 0.0401860029, 0.00788705703, 0.00291280425, -0.00967117958, -0.0305676851, 0.967005074, 0, 0.141666666 | et = -0.00298356647, lgbm = 0.00474106225, ridge = -0.0153888119 | votes LOW/MEDIUM/HIGH = 0/0/0 | act LOW/MEDIUM/HIGH = 0/0/0

## 6. TOLERANCES
Member raw outputs: absolute difference up to 2e-8 against the stored scores in test_vectors.csv (ET and LightGBM reproduce to 1e-15; the ridge to about 1e-7 because the inputs are float32); the vote and act flags must match exactly at every dial (the thresholds are compared after the scores are computed in float64; a score within 1e-9 of a threshold is a coin-flip: none of the 1,000 vectors is that close). NYPM_run_stop_entry has its own test_vectors.csv (1,000 rows) with the same layout.
