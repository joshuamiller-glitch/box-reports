# EX-LON BAKE-OFF 1: BOOK-NOW (WHOLE TRADE) ON THE 12 RECENT WEEKS, WALK-FORWARD (train on the 4 weeks before; threshold = top 0.5% / 2% of in-profit seconds of the previous week scored by a model fit on the earlier three (rank-based, training data only); chain-level dollars at the live capped lots (KO-FIB 16, KO-RVWB 8, ...), whole lots, fee 4.84 a lot closed; lots rule B = book half (round half up, min 1), C = book all; Asia + London; NQ-only inputs (the v6 week files carry NO cross-market columns: internals: none); the engine's partial at 0.5 T is inside the per-lot result of the rest: DOUBLE-COUNT RISK as W-OPS warned: whole-trade numbers are a chain LEAD only: signs and ranks, not dollars; EX-GATE: chain-level dollars are 0.2-0.3 of exact)

## Asia: gain over the engine, 12 weeks total in dollars (positive weeks of 12) by model x rule
| model | T05 B | T05 C | T2 B | T2 C |
|---|---|---|---|---|
| catboost | -113561 (5) | -226852 (5) | -151323 (4) | -299007 (4) |
| elastic_net | -62989 (5) | -125852 (5) | -113683 (5) | -220380 (5) |
| extra_trees | -70488 (6) | -140374 (5) | -201964 (3) | -395290 (3) |
| lightgbm | -107846 (6) | -211779 (6) | -91376 (4) | -177980 (5) |
| logistic | -63454 (7) | -128048 (6) | -137583 (5) | -267535 (5) |
| mix_avg_all | -3745 (6) | -15278 (6) | -167643 (4) | -335480 (4) |
| mix_avg_gbm | -9402 (6) | -20869 (6) | -121214 (5) | -242529 (5) |
| mlp | -131782 (4) | -259470 (4) | -179656 (5) | -351277 (5) |
| random_forest | -19319 (8) | -42945 (9) | -86165 (5) | -169501 (5) |
| tree4 | -234225 (2) | -458114 (2) | -234225 (2) | -458114 (2) |
| vote_2of3_gbm | -80173 (7) | -159182 (7) | -155897 (3) | -309199 (3) |
| xgboost | -110094 (6) | -220501 (6) | -127856 (4) | -250251 (4) |

## London: gain over the engine, 12 weeks total in dollars (positive weeks of 12) by model x rule
| model | T05 B | T05 C | T2 B | T2 C |
|---|---|---|---|---|
| catboost | -9625 (3) | -22743 (3) | -14390 (4) | -34494 (4) |
| elastic_net | -8869 (5) | -20849 (5) | -24483 (3) | -54425 (3) |
| extra_trees | -11200 (4) | -24911 (3) | -22378 (4) | -47556 (4) |
| lightgbm | -16477 (4) | -36358 (4) | -19313 (5) | -42674 (5) |
| logistic | -10410 (5) | -24829 (5) | -31145 (4) | -65652 (3) |
| mix_avg_all | -5409 (5) | -15210 (5) | -17753 (5) | -39896 (4) |
| mix_avg_gbm | -15180 (3) | -32604 (3) | -21853 (4) | -46161 (4) |
| mlp | -17301 (3) | -37587 (3) | -14536 (5) | -32803 (5) |
| random_forest | -16922 (2) | -36276 (3) | -17960 (3) | -38777 (3) |
| tree4 | -13017 (3) | -31861 (3) | -13017 (3) | -31861 (3) |
| vote_2of3_gbm | -11046 (2) | -25323 (1) | -19372 (5) | -42409 (5) |
| xgboost | -12801 (2) | -29326 (2) | -21302 (5) | -46582 (5) |

## ROW-LEVEL AUC OF THE BOOK-NOW SIGNAL (in-profit rows, mean over the 12 weeks; flattered: labels are the hindsight perfect action): xgboost 0.944; catboost 0.940; random_forest 0.939; lightgbm 0.932; extra_trees 0.925; mlp 0.918; tree4 0.910; elastic_net 0.908; logistic 0.907

## SIGN BY THRESHOLD RULE (Asia + London, total gain over the 12 weeks): 
- catboost: T05 B -123k, T05 C -250k, T2 B -166k, T2 C -334k
- elastic_net: T05 B -72k, T05 C -147k, T2 B -138k, T2 C -275k
- extra_trees: T05 B -82k, T05 C -165k, T2 B -224k, T2 C -443k
- lightgbm: T05 B -124k, T05 C -248k, T2 B -111k, T2 C -221k
- logistic: T05 B -74k, T05 C -153k, T2 B -169k, T2 C -333k
- mix_avg_all: T05 B -9k, T05 C -30k, T2 B -185k, T2 C -375k
- mix_avg_gbm: T05 B -25k, T05 C -53k, T2 B -143k, T2 C -289k
- mlp: T05 B -149k, T05 C -297k, T2 B -194k, T2 C -384k
- random_forest: T05 B -36k, T05 C -79k, T2 B -104k, T2 C -208k
- tree4: T05 B -247k, T05 C -490k, T2 B -247k, T2 C -490k
- vote_2of3_gbm: T05 B -91k, T05 C -185k, T2 B -175k, T2 C -352k
- xgboost: T05 B -123k, T05 C -250k, T2 B -149k, T2 C -297k