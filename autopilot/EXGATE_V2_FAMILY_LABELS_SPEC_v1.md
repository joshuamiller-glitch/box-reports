# EXGATE_V2_FAMILY_LABELS_SPEC_v1 (22:35Z): the question FAMILIES that showed skill, widened (2240Z order): momentum, reversal, stop, adverse-before-favourable
FILES: EXGATE_V2_FAMILY_LABELS_{ASIA,NYPM,NYAM,LONDON}_v1.parquet (autopilot/ and serverC /mnt/l2/l2vast/_exgate_v157/V2_FAMILY_LABELS_<SESSION>_v1.parquet). Rows = the bare-state decision rows of EXGATE_V2_LABELS_BARE_<SESSION>_v2.parquet, keys (book, entry_ns, t_wall, row); columns prog (open result / target distance), w_trade (1 per trade, roll days 0), roll_day. Built from the bare path only. Windows are on the engine's decision rows (about 2.1 s, up to 39 s) with the price carried per second; first passage is seen at the next decision row.
CODING: 1 / 0 = event / no event; -1 = CENSORED or neither event before the exit (for windows: no event seen and the window runs past the trade's end; for first passage: neither event happened before the bare exit). All rates below are trade-weighted among rows with label >= 0.
## Labels
- MOMENTUM (new best): nb_30, nb_60, nb_120, nb_300, nb_900 = a new best (a price above every earlier price of the trade) within H seconds; nb01_300, nb01_900 = a new best that exceeds the best so far by at least 0.1 R within 300 / 900 s.
- REVERSAL, each BEFORE a new best (first passage; 1 = the reversal comes first, 0 = a new best first, -1 = neither before the exit):
  - rev_entry: green rows (open result > 0): the open result returns to the entry; red rows (<= 0): the mirror = the open result reaches the original stop (-1 R).
  - rev_half: green: back by half of the open profit (open result <= half of now); red: half of the remaining distance to the stop (open result <= now + half of (-1 R - now)).
  - rev_pull: green: back to the LAST PULLBACK LOW, defined on the decision-row path as the lowest open result between the record (new best) before the current best and the current best itself, i.e. the trough of the pullback that preceded the current best (0 = the entry level when the current best is the first record); red: a new worst (the open result goes below the lowest low so far).
- STOP: stop_300, stop_900 = the bare trade ends at the original stop within 300 / 900 s of this row.
- ADVERSE BEFORE FAVOURABLE of the same size, from the price now: advfirst_025, advfirst_05 = 1 if the open result falls by 0.25 R (0.5 R) before it rises by the same amount, 0 if it rises first, -1 neither before the exit (an adverse move that is the exit at the stop counts as adverse).
## Which labels already existed in the hazard files (EXGATE_V2_HAZARD_LABELS_*): adv_<A>_<H> / fav_<A>_<H> (A = 0.25 / 0.5 / 1 R, H = 60 / 300 / 900 s; London v3: 0.05 / 0.1 / 0.25 R, 60-1800 s) = within-window events with NO ordering; the first-passage 'adverse before favourable' (advfirst) was missing and is added here. The within-window momentum / new-best flags existed only for 300 s (odds file y_new_best_300); this file adds 30 / 60 / 120 / 900 s and the 0.1 R versions.
## BASE RATES per session and by progress to target (buckets (-99, 0], (0, .25], (.25, .5], (.5, .75], (.75, 1]); 15-85% rule

### ASIA (trade-weighted, roll days excluded; 'answered' = share of rows with a label >= 0)
nb_30          answered rows 99.7% (rest censored / neither) base rate 0.139 | by progress: (-99.0, 0.0]: 0.056; (0.0, 0.25]: 0.207; (0.25, 0.5]: 0.236; (0.5, 0.75]: 0.304; (0.75, 1.0]: 0.427
nb_60          answered rows 99.2% (rest censored / neither) base rate 0.185 | by progress: (-99.0, 0.0]: 0.082; (0.0, 0.25]: 0.267; (0.25, 0.5]: 0.305; (0.5, 0.75]: 0.390; (0.75, 1.0]: 0.528
nb_120         answered rows 98.4% (rest censored / neither) base rate 0.244 | by progress: (-99.0, 0.0]: 0.119; (0.0, 0.25]: 0.338; (0.25, 0.5]: 0.385; (0.5, 0.75]: 0.485; (0.75, 1.0]: 0.628
nb_300         answered rows 96.1% (rest censored / neither) base rate 0.349 | by progress: (-99.0, 0.0]: 0.200; (0.0, 0.25]: 0.450; (0.25, 0.5]: 0.508; (0.5, 0.75]: 0.613; (0.75, 1.0]: 0.740
nb_900         answered rows 90.0% (rest censored / neither) base rate 0.521 | by progress: (-99.0, 0.0]: 0.363; (0.0, 0.25]: 0.609; (0.25, 0.5]: 0.666; (0.5, 0.75]: 0.762; (0.75, 1.0]: 0.855
nb01_300       answered rows 95.5% (rest censored / neither) base rate 0.227 | by progress: (-99.0, 0.0]: 0.127; (0.0, 0.25]: 0.292; (0.25, 0.5]: 0.364; (0.5, 0.75]: 0.427; (0.75, 1.0]: 0.388
nb01_900       answered rows 88.7% (rest censored / neither) base rate 0.397 | by progress: (-99.0, 0.0]: 0.269; (0.0, 0.25]: 0.468; (0.25, 0.5]: 0.547; (0.5, 0.75]: 0.612; (0.75, 1.0]: 0.580
rev_entry      answered rows 78.1% (rest censored / neither) base rate 0.417 | by progress: (-99.0, 0.0]: 0.492; (0.0, 0.25]: 0.524; (0.25, 0.5]: 0.229; (0.5, 0.75]: 0.099; (0.75, 1.0]: 0.034
rev_half       answered rows 87.1% (rest censored / neither) base rate 0.550 | by progress: (-99.0, 0.0]: 0.637; (0.0, 0.25]: 0.626; (0.25, 0.5]: 0.359; (0.5, 0.75]: 0.196; (0.75, 1.0]: 0.098
rev_pull       answered rows 95.5% (rest censored / neither) base rate 0.835 | by progress: (-99.0, 0.0]: 0.825; (0.0, 0.25]: 0.863; (0.25, 0.5]: 0.851; (0.5, 0.75]: 0.820; (0.75, 1.0]: 0.741
stop_300       answered rows 100.0% (rest censored / neither) base rate 0.087 | by progress: (-99.0, 0.0]: 0.141; (0.0, 0.25]: 0.034; (0.25, 0.5]: 0.006; (0.5, 0.75]: 0.002; (0.75, 1.0]: 0.000
stop_900       answered rows 100.0% (rest censored / neither) base rate 0.149 | by progress: (-99.0, 0.0]: 0.226; (0.0, 0.25]: 0.085; (0.25, 0.5]: 0.027; (0.5, 0.75]: 0.008; (0.75, 1.0]: 0.003
advfirst_025   answered rows 91.4% (rest censored / neither) base rate 0.534 | by progress: (-99.0, 0.0]: 0.589; (0.0, 0.25]: 0.491; (0.25, 0.5]: 0.419; (0.5, 0.75]: 0.434; (0.75, 1.0]: 0.783
advfirst_05    answered rows 74.5% (rest censored / neither) base rate 0.564 | by progress: (-99.0, 0.0]: 0.624; (0.0, 0.25]: 0.477; (0.25, 0.5]: 0.434; (0.5, 0.75]: 0.726; (0.75, 1.0]: 0.752

### NYPM (trade-weighted, roll days excluded; 'answered' = share of rows with a label >= 0)
nb_30          answered rows 99.5% (rest censored / neither) base rate 0.173 | by progress: (-99.0, 0.0]: 0.082; (0.0, 0.25]: 0.321; (0.25, 0.5]: 0.369; (0.5, 0.75]: 0.439; (0.75, 1.0]: 0.537
nb_60          answered rows 98.9% (rest censored / neither) base rate 0.233 | by progress: (-99.0, 0.0]: 0.122; (0.0, 0.25]: 0.410; (0.25, 0.5]: 0.471; (0.5, 0.75]: 0.547; (0.75, 1.0]: 0.649
nb_120         answered rows 97.9% (rest censored / neither) base rate 0.307 | by progress: (-99.0, 0.0]: 0.179; (0.0, 0.25]: 0.515; (0.25, 0.5]: 0.574; (0.5, 0.75]: 0.650; (0.75, 1.0]: 0.738
nb_300         answered rows 94.9% (rest censored / neither) base rate 0.430 | by progress: (-99.0, 0.0]: 0.289; (0.0, 0.25]: 0.653; (0.25, 0.5]: 0.703; (0.5, 0.75]: 0.769; (0.75, 1.0]: 0.852
nb_900         answered rows 87.0% (rest censored / neither) base rate 0.622 | by progress: (-99.0, 0.0]: 0.489; (0.0, 0.25]: 0.809; (0.25, 0.5]: 0.843; (0.5, 0.75]: 0.891; (0.75, 1.0]: 0.939
nb01_300       answered rows 94.2% (rest censored / neither) base rate 0.307 | by progress: (-99.0, 0.0]: 0.182; (0.0, 0.25]: 0.518; (0.25, 0.5]: 0.587; (0.5, 0.75]: 0.634; (0.75, 1.0]: 0.530
nb01_900       answered rows 85.5% (rest censored / neither) base rate 0.509 | by progress: (-99.0, 0.0]: 0.371; (0.0, 0.25]: 0.722; (0.25, 0.5]: 0.766; (0.5, 0.75]: 0.810; (0.75, 1.0]: 0.771
rev_entry      answered rows 74.8% (rest censored / neither) base rate 0.423 | by progress: (-99.0, 0.0]: 0.469; (0.0, 0.25]: 0.532; (0.25, 0.5]: 0.237; (0.5, 0.75]: 0.116; (0.75, 1.0]: 0.056
rev_half       answered rows 84.8% (rest censored / neither) base rate 0.546 | by progress: (-99.0, 0.0]: 0.592; (0.0, 0.25]: 0.634; (0.25, 0.5]: 0.373; (0.5, 0.75]: 0.229; (0.75, 1.0]: 0.125
rev_pull       answered rows 94.7% (rest censored / neither) base rate 0.819 | by progress: (-99.0, 0.0]: 0.827; (0.0, 0.25]: 0.827; (0.25, 0.5]: 0.808; (0.5, 0.75]: 0.767; (0.75, 1.0]: 0.702
stop_300       answered rows 100.0% (rest censored / neither) base rate 0.122 | by progress: (-99.0, 0.0]: 0.153; (0.0, 0.25]: 0.077; (0.25, 0.5]: 0.044; (0.5, 0.75]: 0.023; (0.75, 1.0]: 0.015
stop_900       answered rows 100.0% (rest censored / neither) base rate 0.193 | by progress: (-99.0, 0.0]: 0.234; (0.0, 0.25]: 0.151; (0.25, 0.5]: 0.079; (0.5, 0.75]: 0.039; (0.75, 1.0]: 0.021
advfirst_025   answered rows 90.6% (rest censored / neither) base rate 0.523 | by progress: (-99.0, 0.0]: 0.562; (0.0, 0.25]: 0.457; (0.25, 0.5]: 0.391; (0.5, 0.75]: 0.426; (0.75, 1.0]: 1.000
advfirst_05    answered rows 68.4% (rest censored / neither) base rate 0.555 | by progress: (-99.0, 0.0]: 0.592; (0.0, 0.25]: 0.441; (0.25, 0.5]: 0.406; (0.5, 0.75]: 0.999; (0.75, 1.0]: 1.000

### NYAM (trade-weighted, roll days excluded; 'answered' = share of rows with a label >= 0)
nb_30          answered rows 99.3% (rest censored / neither) base rate 0.239 | by progress: (-99.0, 0.0]: 0.109; (0.0, 0.25]: 0.373; (0.25, 0.5]: 0.436; (0.5, 0.75]: 0.503; (0.75, 1.0]: 0.601
nb_60          answered rows 98.6% (rest censored / neither) base rate 0.316 | by progress: (-99.0, 0.0]: 0.161; (0.0, 0.25]: 0.475; (0.25, 0.5]: 0.540; (0.5, 0.75]: 0.614; (0.75, 1.0]: 0.715
nb_120         answered rows 97.1% (rest censored / neither) base rate 0.407 | by progress: (-99.0, 0.0]: 0.236; (0.0, 0.25]: 0.576; (0.25, 0.5]: 0.644; (0.5, 0.75]: 0.720; (0.75, 1.0]: 0.810
nb_300         answered rows 93.1% (rest censored / neither) base rate 0.552 | by progress: (-99.0, 0.0]: 0.379; (0.0, 0.25]: 0.707; (0.25, 0.5]: 0.764; (0.5, 0.75]: 0.838; (0.75, 1.0]: 0.903
nb_900         answered rows 83.3% (rest censored / neither) base rate 0.749 | by progress: (-99.0, 0.0]: 0.618; (0.0, 0.25]: 0.847; (0.25, 0.5]: 0.881; (0.5, 0.75]: 0.924; (0.75, 1.0]: 0.963
nb01_300       answered rows 91.4% (rest censored / neither) base rate 0.407 | by progress: (-99.0, 0.0]: 0.285; (0.0, 0.25]: 0.562; (0.25, 0.5]: 0.612; (0.5, 0.75]: 0.611; (0.75, 1.0]: 0.392
nb01_900       answered rows 79.9% (rest censored / neither) base rate 0.646 | by progress: (-99.0, 0.0]: 0.534; (0.0, 0.25]: 0.766; (0.25, 0.5]: 0.798; (0.5, 0.75]: 0.805; (0.75, 1.0]: 0.688
rev_entry      answered rows 74.9% (rest censored / neither) base rate 0.399 | by progress: (-99.0, 0.0]: 0.475; (0.0, 0.25]: 0.525; (0.25, 0.5]: 0.216; (0.5, 0.75]: 0.089; (0.75, 1.0]: 0.032
rev_half       answered rows 83.0% (rest censored / neither) base rate 0.502 | by progress: (-99.0, 0.0]: 0.568; (0.0, 0.25]: 0.629; (0.25, 0.5]: 0.347; (0.5, 0.75]: 0.196; (0.75, 1.0]: 0.098
rev_pull       answered rows 93.6% (rest censored / neither) base rate 0.784 | by progress: (-99.0, 0.0]: 0.785; (0.0, 0.25]: 0.818; (0.25, 0.5]: 0.782; (0.5, 0.75]: 0.750; (0.75, 1.0]: 0.695
stop_300       answered rows 100.0% (rest censored / neither) base rate 0.134 | by progress: (-99.0, 0.0]: 0.207; (0.0, 0.25]: 0.038; (0.25, 0.5]: 0.015; (0.5, 0.75]: 0.005; (0.75, 1.0]: 0.002
stop_900       answered rows 100.0% (rest censored / neither) base rate 0.216 | by progress: (-99.0, 0.0]: 0.323; (0.0, 0.25]: 0.084; (0.25, 0.5]: 0.040; (0.5, 0.75]: 0.015; (0.75, 1.0]: 0.005
advfirst_025   answered rows 87.3% (rest censored / neither) base rate 0.496 | by progress: (-99.0, 0.0]: 0.543; (0.0, 0.25]: 0.380; (0.25, 0.5]: 0.357; (0.5, 0.75]: 0.514; (0.75, 1.0]: 1.000
advfirst_05    answered rows 64.9% (rest censored / neither) base rate 0.587 | by progress: (-99.0, 0.0]: 0.598; (0.0, 0.25]: 0.473; (0.25, 0.5]: 0.573; (0.5, 0.75]: 1.000; (0.75, 1.0]: 1.000

### LONDON (trade-weighted, roll days excluded; 'answered' = share of rows with a label >= 0)
nb_30          answered rows 99.6% (rest censored / neither) base rate 0.178 | by progress: (-99.0, 0.0]: 0.110; (0.0, 0.25]: 0.305; (0.25, 0.5]: 0.362; (0.5, 0.75]: 0.431; (0.75, 1.0]: 0.556
nb_60          answered rows 99.1% (rest censored / neither) base rate 0.235 | by progress: (-99.0, 0.0]: 0.154; (0.0, 0.25]: 0.390; (0.25, 0.5]: 0.459; (0.5, 0.75]: 0.543; (0.75, 1.0]: 0.683
nb_120         answered rows 98.1% (rest censored / neither) base rate 0.305 | by progress: (-99.0, 0.0]: 0.210; (0.0, 0.25]: 0.491; (0.25, 0.5]: 0.559; (0.5, 0.75]: 0.654; (0.75, 1.0]: 0.784
nb_300         answered rows 95.4% (rest censored / neither) base rate 0.417 | by progress: (-99.0, 0.0]: 0.313; (0.0, 0.25]: 0.627; (0.25, 0.5]: 0.693; (0.5, 0.75]: 0.775; (0.75, 1.0]: 0.870
nb_900         answered rows 87.3% (rest censored / neither) base rate 0.591 | by progress: (-99.0, 0.0]: 0.492; (0.0, 0.25]: 0.775; (0.25, 0.5]: 0.829; (0.5, 0.75]: 0.888; (0.75, 1.0]: 0.935
nb01_300       answered rows 93.1% (rest censored / neither) base rate 0.202 | by progress: (-99.0, 0.0]: 0.139; (0.0, 0.25]: 0.391; (0.25, 0.5]: 0.421; (0.5, 0.75]: 0.388; (0.75, 1.0]: 0.171
nb01_900       answered rows 82.7% (rest censored / neither) base rate 0.386 | by progress: (-99.0, 0.0]: 0.305; (0.0, 0.25]: 0.609; (0.25, 0.5]: 0.646; (0.5, 0.75]: 0.614; (0.75, 1.0]: 0.334
rev_entry      answered rows 70.3% (rest censored / neither) base rate 0.288 | by progress: (-99.0, 0.0]: 0.274; (0.0, 0.25]: 0.525; (0.25, 0.5]: 0.226; (0.5, 0.75]: 0.089; (0.75, 1.0]: 0.029
rev_half       answered rows 78.1% (rest censored / neither) base rate 0.417 | by progress: (-99.0, 0.0]: 0.414; (0.0, 0.25]: 0.627; (0.25, 0.5]: 0.356; (0.5, 0.75]: 0.198; (0.75, 1.0]: 0.099
rev_pull       answered rows 92.0% (rest censored / neither) base rate 0.780 | by progress: (-99.0, 0.0]: 0.777; (0.0, 0.25]: 0.824; (0.25, 0.5]: 0.788; (0.5, 0.75]: 0.749; (0.75, 1.0]: 0.669
stop_300       answered rows 100.0% (rest censored / neither) base rate 0.023 | by progress: (-99.0, 0.0]: 0.029; (0.0, 0.25]: 0.009; (0.25, 0.5]: 0.006; (0.5, 0.75]: 0.001; (0.75, 1.0]: 0.000
stop_900       answered rows 100.0% (rest censored / neither) base rate 0.046 | by progress: (-99.0, 0.0]: 0.057; (0.0, 0.25]: 0.021; (0.25, 0.5]: 0.011; (0.5, 0.75]: 0.003; (0.75, 1.0]: 0.000
advfirst_025   answered rows 70.5% (rest censored / neither) base rate 0.470 | by progress: (-99.0, 0.0]: 0.479; (0.0, 0.25]: 0.379; (0.25, 0.5]: 0.470; (0.5, 0.75]: 0.618; (0.75, 1.0]: 1.000
advfirst_05    answered rows 31.5% (rest censored / neither) base rate 0.593 | by progress: (-99.0, 0.0]: 0.591; (0.0, 0.25]: 0.450; (0.25, 0.5]: 1.000; (0.5, 0.75]: 1.000; (0.75, 1.0]: 1.000

RULE 15-85%, where it cannot be met (corrected to the printed numbers): stop_300 is below 15% in every session (Asia 0.087, NY PM 0.122, NY AM 0.134, London 0.023: the bare trade rarely ends at the stop within 5 minutes of a given row); stop_900 is in the band for NY PM (0.193) and NY AM (0.216), just under for Asia (0.149) and far under for London (0.046): use the odds file's p_stop (whole rest of the trade) for London; nb_30 is 0.139 in Asia (just under; 0.17-0.24 elsewhere); rev_pull sits at 0.78-0.84 (inside the band, near the top: the last pullback low is usually reached before a new best); the reversal labels answer 70-95% of rows (rev_entry only 70-78%: rows where neither the entry nor a new best comes before the exit are -1). Everything else is inside 15-85%.
