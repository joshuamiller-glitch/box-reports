# EXGATE_V2_ODDS_LABELS_SPEC_v1 (22:03Z): odds labels for the 2200Z order (members predict ODDS about the REST of the bare trade; fixed trader arithmetic on top)
FILES (autopilot/, and serverC /mnt/l2/l2vast/_exgate_v157/): EXGATE_V2_ODDS_LABELS_{ASIA,NYPM,NYAM,LONDON}_v2.parquet. Rows = the decision rows of EXGATE_V2_LABELS_BARE_<SESSION>_v2.parquet (the bare state), keys (book, entry_ns, t_wall) and 'row' = the decision-row index (the column named s in the V2_LABELS files). Rows: Asia 15,754,191 (7,115 trades), NY PM 9,582,840 (2,672), NY AM 10,147,648 (4,387), London 5,510,361 (2,848). Everything is derived from the bare replays' decision rows (engine grid about 2.1 s) with the price carried on a 1-second wall grid for the 300 s window; first passage is therefore resolved at the engine's decision rows (a touch between two rows is seen at the next row). R = the trade's original stop distance (risk0).
## LABELS (1), one row per decision row; the rest = from this row to the bare exit
- p_stop (0/1): the rest ends at the original stop (the bare exit is a Stop). p_target (0/1): the rest reaches the Target (the bare exit is a Target). exit_class (0 Target, 1 Stop, 2 time limit, 3 other). These are trade-level outcomes repeated on every row of the trade (the rest of the trade always ends the same way); weight them by trade, not by row.
- y_back: first passage. If the row is green (open result > 0): 1 if the price returns to the entry (open result <= 0) BEFORE it makes a new best, 0 if a new best comes first; if red (open <= 0): 1 if the price reaches the original stop (-1 R) before a new best, 0 if a new best comes first; -1 = neither event before the bare exit (the trade ends by target / time limit first). The original-stop hit is the exit itself, so for a trade that ends at the stop the stop counts as hit after the last row (a first version of these files missed this and showed p_back = 0 for red rows; it is fixed).
- y_new_best_300 (0/1) with cens_300 (1 = the 300 s window runs past the trade's end and no new best was seen: censored; use cens_300 = 0 rows for a clean rate): a new best (a price above every earlier price of the trade) within the next 300 wall seconds. secs_since_best = seconds since the last new best at this row.
- rest_R = (bare exit result - open result now) / R: the result of the rest in R, raw; rest_R_clip = clipped to [-1, +target_R] (target_R = the book's target distance / R from the event files; target_R column). rest_class (5-class ordinal, edges in R of the rest): 0 full stop = the rest ends at the original stop; 1 small loss = rest_R < -0.1 and not a stop exit; 2 flat = |rest_R| <= 0.1; 3 part target = rest_R > +0.1 and not a Target exit; 4 target = the rest reaches the Target. Class shares (trade-weighted, roll days excluded): Asia 0.250 / 0.252 / 0.117 / 0.232 / 0.148; NY PM 0.268 / 0.221 / 0.095 / 0.154 / 0.262; NY AM 0.283 / 0.119 / 0.081 / 0.107 / 0.410; London 0.082 / 0.212 / 0.204 / 0.298 / 0.203.
- v_rest: I give BOTH. (i) v_rest_absdev = |rest_R_clip - m_hat| with m_hat = the trade-weighted mean of rest_R_clip in the row's STATE BUCKET (open result in R in 7 bins x progress to the target in 6 bins; columns bucket, m_hat). This is a noisy regression target; (ii) the class probabilities of rest_class, from which the members' own m and v can be derived: I recommend (ii) (calibrated class heads) and use (i) only as a check.
- State columns for the members' own features / base rates: openR_calc (open result / R), prog_target (open result / target distance), secs_since_best, hour_et (hour of day, America/New_York).
## STOP-LEVEL LABELS (3B), levels {as is = -1 R, tighten_1 = -0.5 R, tighten_2 = -0.25 R, entry = 0} (columns stop_<asis|t1|t2|entry>_avail / _hit / _hitnb)
- _avail = 1 if the open result is above the level (the stop would tighten); _hit = 1 if the price later reaches the level (a stop there would be taken) else 0, -1 where not available; _hitnb = 1 if it is hit AND the trade afterwards makes a new best (a later record above everything before: the stop would have cut a trade that went on), 0 otherwise, -1 where not available.
- The level 'as is' CANNOT be labelled for the second half: the bare trade ends at the original stop, so what happens after cannot be seen from the replays; stop_asis_hit is the trade's own p_stop and stop_asis_hit_newbest is -1 everywhere. (It could be taken from the tape after the exit, which I did not build.)
## TRADE WEIGHTS (4) and roll days
roll_day = 1 for trades in ROLL_DAY_TRADES_EXGATE_v1.csv (excluded: w_trade = 0); w_trade = 1 / (rows in the trade) otherwise (each trade counts once); all rates below are trade-weighted with roll days excluded.
## BASE RATES PER STATE BUCKET (3): they move strongly

### ASIA (trade-weighted, roll days excluded)
overall (trade weighted): p_stop 0.250 p_target 0.148 P(back first | event) 0.417 P(new best 300 s | uncensored) 0.349 mean rest_R_clip -0.017
 by open result R
                  rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                  
(-9.0, -0.5]    871074   0.556     0.017         0.874           0.052       -0.138
(-0.5, -0.25]  1415360   0.367     0.044         0.619           0.096       -0.174
(-0.25, 0.0]   2660794   0.251     0.085         0.273           0.263       -0.122
(0.0, 0.25]    3037944   0.183     0.165         0.564           0.458        0.006
(0.25, 0.5]    2318157   0.140     0.254         0.294           0.495        0.106
(0.5, 1.0]     2505893   0.111     0.314         0.172           0.549        0.123
(1.0, 9.0]     2838165   0.152     0.260         0.165           0.354        0.333
 by progress to target (open / target distance)
                rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                
(-9.0, 0.0]  4130494   0.357     0.067         0.496           0.191       -0.121
(0.0, 0.25]  3626736   0.216     0.173         0.524           0.450        0.054
(0.25, 0.5]  2280181   0.097     0.312         0.229           0.508        0.234
(0.5, 0.75]  1223788   0.037     0.437         0.099           0.613        0.246
(0.75, 1.0]   347174   0.012     0.550         0.034           0.740        0.146
 by hour of day ET
       rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                       
0   1634986   0.166     0.140         0.358           0.307        0.058
1   1880682   0.076     0.057         0.321           0.371        0.009
2      1108   0.000     0.000         0.000           0.000       -0.044
18  1269632   0.385     0.132         0.472           0.419       -0.112
19  1973207   0.296     0.167         0.433           0.347       -0.045
20  2718298   0.302     0.193         0.439           0.397       -0.006
21  2400030   0.249     0.186         0.406           0.346        0.007
22  2049137   0.233     0.157         0.426           0.278       -0.004
23  1749367   0.188     0.144         0.422           0.227        0.024
 by seconds since the best
                           rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                           
(-1.0, 60.0]            2167764   0.258     0.252         0.252           0.805        0.034
(60.0, 300.0]           2439051   0.316     0.176         0.432           0.434       -0.032
(300.0, 900.0]          2892765   0.291     0.125         0.494           0.204       -0.058
(900.0, 3600.0]         4922361   0.199     0.081         0.523           0.085       -0.025
(3600.0, 1000000000.0]  3254506   0.117     0.048         0.569           0.040       -0.004
stop level t1: avail rows 14805373 | P(hit) 0.430 | P(hit and new best later) 0.046
stop level t2: avail rows 13390013 | P(hit) 0.508 | P(hit and new best later) 0.109
stop level entry: avail rows 10729219 | P(hit) 0.515 | P(hit and new best later) 0.200
stop level as is: avail rows 15676447 | P(hit = trade ends at the original stop) 0.250 | hit-and-new-best NOT observable from the bare replay (the trade ends)

### NYPM (trade-weighted, roll days excluded)
overall (trade weighted): p_stop 0.268 p_target 0.262 P(back first | event) 0.423 P(new best 300 s | uncensored) 0.430 mean rest_R_clip -0.012
 by open result R
                  rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                  
(-9.0, -0.5]    481122   0.630     0.050         0.870           0.084       -0.111
(-0.5, -0.25]   991980   0.421     0.106         0.609           0.161       -0.145
(-0.25, 0.0]   1974006   0.293     0.198         0.284           0.354       -0.074
(0.0, 0.25]    2161489   0.202     0.312         0.558           0.540        0.040
(0.25, 0.5]    1515493   0.127     0.448         0.284           0.577        0.121
(0.5, 1.0]     1390119   0.074     0.544         0.160           0.628        0.102
(1.0, 9.0]     1057055   0.048     0.000         0.108           0.351        0.033
 by progress to target (open / target distance)
                rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                
(-9.0, 0.0]  1509205   0.490     0.205         0.518           0.359       -0.089
(0.0, 0.25]   766431   0.248     0.474         0.532           0.653        0.126
(0.25, 0.5]   515133   0.141     0.667         0.237           0.703        0.225
(0.5, 0.75]   302789   0.072     0.812         0.116           0.769        0.201
(0.75, 1.0]    90378   0.034     0.916         0.056           0.852        0.101
 by hour of day ET
       rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                       
0       294   0.000     1.000         0.000           0.354        0.225
12  1734445   0.351     0.330         0.421           0.501       -0.033
13  2551782   0.310     0.277         0.441           0.414       -0.036
14  2626323   0.251     0.243         0.435           0.363       -0.013
15  2628890   0.177     0.205         0.399           0.444        0.029
16    22910   0.077     0.189         0.367           0.251       -0.066
18     2247   0.000     0.330         0.004           0.022        0.143
19      760   0.000     1.000         0.000           0.000        0.548
20     1342   0.000     1.000         0.000           0.269        0.361
21     1027   0.000     1.000         0.000           0.000        0.431
22      769   0.000     1.000         0.000           0.104        0.223
23      475   0.000     1.000         0.000           0.000        0.222
 by seconds since the best
                           rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                           
(-1.0, 60.0]            1291968   0.268     0.486         0.273           0.860        0.080
(60.0, 300.0]           1620299   0.354     0.282         0.461           0.501       -0.043
(300.0, 900.0]          1941443   0.307     0.175         0.507           0.240       -0.070
(900.0, 3600.0]         3268826   0.187     0.089         0.533           0.091       -0.041
(3600.0, 1000000000.0]  1448728   0.074     0.040         0.631           0.041       -0.017
stop level t1: avail rows 9090142 | P(hit) 0.433 | P(hit and new best later) 0.056
stop level t2: avail rows 8098162 | P(hit) 0.500 | P(hit and new best later) 0.132
stop level entry: avail rows 6124156 | P(hit) 0.521 | P(hit and new best later) 0.223
stop level as is: avail rows 9571264 | P(hit = trade ends at the original stop) 0.268 | hit-and-new-best NOT observable from the bare replay (the trade ends)

### NYAM (trade-weighted, roll days excluded)
overall (trade weighted): p_stop 0.283 p_target 0.410 P(back first | event) 0.399 P(new best 300 s | uncensored) 0.552 mean rest_R_clip 0.009
 by open result R
                  rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                  
(-9.0, -0.5]    788458   0.739     0.055         0.879           0.107       -0.148
(-0.5, -0.25]  1181824   0.484     0.170         0.615           0.222       -0.167
(-0.25, 0.0]   1983769   0.294     0.382         0.265           0.499       -0.032
(0.0, 0.25]    2067299   0.156     0.613         0.445           0.718        0.108
(0.25, 0.5]    1300345   0.111     0.679         0.192           0.736        0.117
(0.5, 1.0]     1233991   0.139     0.483         0.165           0.603        0.063
(1.0, 9.0]     1590807   0.071     0.000         0.092           0.366        0.102
 by progress to target (open / target distance)
                rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                
(-9.0, 0.0]  2867675   0.360     0.317         0.422           0.404       -0.026
(0.0, 0.25]  1177075   0.130     0.613         0.525           0.707        0.175
(0.25, 0.5]   892679   0.066     0.767         0.216           0.764        0.208
(0.5, 0.75]   559814   0.029     0.877         0.089           0.838        0.166
(0.75, 1.0]   176373   0.011     0.949         0.032           0.903        0.088
 by hour of day ET
       rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                       
9   2218264   0.401     0.499         0.420           0.696       -0.030
10  4442997   0.262     0.431         0.390           0.499        0.037
11  3470904   0.113     0.221         0.365           0.408        0.032
12     3467   0.000     0.000         0.260           0.203       -0.765
13     3334   0.000     0.000         1.000           0.000       -0.935
14     3267   0.000     0.000         1.000           0.000       -0.853
15     3384   0.000     0.000         0.000           0.000       -0.620
16     2031   0.000     0.000         0.000           0.000       -0.373
 by seconds since the best
                           rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                           
(-1.0, 60.0]            1669106   0.216     0.645         0.249           0.891        0.074
(60.0, 300.0]           2040691   0.360     0.401         0.457           0.556       -0.032
(300.0, 900.0]          2255244   0.351     0.244         0.544           0.270       -0.046
(900.0, 3600.0]         3207206   0.245     0.137         0.556           0.107        0.001
(3600.0, 1000000000.0]   975401   0.130     0.021         0.652           0.036       -0.007
stop level t1: avail rows 9359190 | P(hit) 0.350 | P(hit and new best later) 0.050
stop level t2: avail rows 8177366 | P(hit) 0.390 | P(hit and new best later) 0.118
stop level entry: avail rows 6193597 | P(hit) 0.433 | P(hit and new best later) 0.223
stop level as is: avail rows 10147648 | P(hit = trade ends at the original stop) 0.283 | hit-and-new-best NOT observable from the bare replay (the trade ends)

### LONDON (trade-weighted, roll days excluded)
overall (trade weighted): p_stop 0.082 p_target 0.203 P(back first | event) 0.288 P(new best 300 s | uncensored) 0.417 mean rest_R_clip 0.050
 by open result R
                  rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                  
(-9.0, -0.5]    271643   0.432     0.053         0.830           0.025       -0.072
(-0.5, -0.25]   641337   0.176     0.091         0.444           0.057       -0.056
(-0.25, 0.0]   1845723   0.069     0.148         0.087           0.272        0.025
(0.0, 0.25]    2093988   0.033     0.247         0.393           0.592        0.105
(0.25, 0.5]     617359   0.019     0.358         0.096           0.705        0.107
(0.5, 1.0]       36524   0.008     0.945         0.027           0.867        0.096
(1.0, 9.0]        3408   0.000     0.000         0.000           0.261        0.414
 by progress to target (open / target distance)
                rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                
(-9.0, 0.0]  1285200   0.203     0.232         0.272           0.264        0.003
(0.0, 0.25]   467108   0.069     0.455         0.525           0.627        0.150
(0.25, 0.5]   315565   0.038     0.532         0.226           0.693        0.146
(0.5, 0.75]   185348   0.014     0.615         0.089           0.775        0.119
(0.75, 1.0]    54936   0.004     0.690         0.029           0.870        0.061
 by hour of day ET
      rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                      
2   626051   0.105     0.202         0.277           0.437        0.048
3  1160678   0.092     0.237         0.273           0.415        0.066
4  1050396   0.090     0.223         0.289           0.414        0.046
5   715976   0.063     0.226         0.294           0.368        0.055
6   661678   0.094     0.228         0.326           0.345        0.042
7   804615   0.082     0.195         0.289           0.417        0.063
8   490588   0.041     0.099         0.293           0.507        0.018
 by seconds since the best
                           rows  p_stop  p_target  p_back_first  p_new_best_300  mean_rest_R
b                                                                                           
(-1.0, 60.0]             786936   0.052     0.348         0.166           0.861        0.126
(60.0, 300.0]            881145   0.092     0.240         0.289           0.518        0.076
(300.0, 900.0]          1088315   0.117     0.162         0.359           0.234        0.017
(900.0, 3600.0]         2019423   0.088     0.094         0.422           0.091       -0.007
(3600.0, 1000000000.0]   734163   0.040     0.069         0.493           0.058       -0.009
stop level t1: avail rows 5238339 | P(hit) 0.204 | P(hit and new best later) 0.022
stop level t2: avail rows 4597002 | P(hit) 0.340 | P(hit and new best later) 0.081
stop level entry: avail rows 2751279 | P(hit) 0.468 | P(hit and new best later) 0.273
stop level as is: avail rows 5509982 | P(hit = trade ends at the original stop) 0.082 | hit-and-new-best NOT observable from the bare replay (the trade ends)

READ: the state moves the odds a long way. Asia, by open result: p_stop 0.556 (<= -0.5 R) down to 0.111 (0.5..1 R); p_target 0.017 up to 0.314; P(new best within 300 s) 0.052 up to 0.549; by seconds since the best P(new best within 300 s) is 0.805 inside a minute and 0.040 after an hour; first passage P(back first) is 0.874 when well under water (the stop comes before a new best) and 0.165-0.294 for green rows above 0.25 R. Mean rest_R_clip moves only between -0.17 and +0.33 R, so the DIRECTION of the rest is weakly predictable but the odds (stop, target, new best) are not weak. NOTE the open-result buckets above 1 R are confounded by book (books with a target at about 1 R rarely have rows above 1 R: p_target 0.000 there for NY PM and NY AM); use prog_target (open / target distance) for the trade-state bucket.
The stop levels: P(a tightened stop is hit AND the trade afterwards makes a new best) is small at tighten_1 (0.02-0.06) and tighten_2 (0.08-0.13) and large at the entry level (0.20-0.27): the price visits the entry about half the time and goes on to a new best on a fifth to a quarter of rows; in London P(hit) is lower (0.20 / 0.34 / 0.47) because its stop is wide.
CANNOT BE LABELLED FROM THE BARE REPLAYS: (i) hit-and-new-best for the as-is stop (above); (ii) anything after the bare exit; (iii) p_back below the engine's decision grid (first passage is seen at the next decision row, about 2.1 s average, up to 39 s); (iv) hour_et is the wall clock of the row; the session clock (minutes into the session) can be derived from entry_ns + t_wall.
