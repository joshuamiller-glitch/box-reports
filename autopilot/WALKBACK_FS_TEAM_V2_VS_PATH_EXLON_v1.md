# FS_TEAM_V2 (path + flow + cross-market inputs) vs PATH-ONLY, Asia and London, unseen months (EX-LON, v1, chain level, 12 Dec 2026)
CAPTURE FIRST (median of the 12 monthly unseen cells; dollars = 12-month sum vs engine; Asia gap 10.28M, London 2.32M; chain level, about 0.2-0.7 of exact). FS_TEAM_V2 = FS_EXLON_TEAM1 + N1,N2,N4,N5,N6-N9,N12 (rebuilt from prints for EVERY row, incl. 14 Nov-9 Dec from /mnt/l2/l2vast/_nightly/trades_all) + opR/pkR/wR on the fill print + F1-F6 (ES, RTY, YM, 6J, ES-NQ 1-minute changes).

## Asia
| manager (unseen) | path-only capture / dollars | FS_TEAM_V2 capture / dollars |
|---|---|---|
| M-CUT LightGBM cut-all 5 % (12 m) | -0.5 % / -15k | -0.1 % / -20k |
| M-CUT LightGBM cut-part 10 % (12 m) | -0.6 % / -30k | -0.3 % / -0.4k |
| M-CUT HAZARD cut-part 10 % (12 m) | -0.2 % / -38k | -0.2 % / -72k |
| M-RUN LightGBM take-rest 5 % (6 m) | +0.1 % / +6.0k | 0.0 % / -2.3k |
| value-form cut-all 10 % (12 m) | -1.0 % / -154k | -1.2 % / -64k |
| value-form take-rest 10 % (12 m) | -0.4 % / -51k | -0.2 % / -31k |
In-sample ceiling (q = 10 %): M-CUT cut-all +0.1 % -> +0.6 %; same-month +2.5 % -> +4.1 %.
## London
| manager (unseen) | path-only | FS_TEAM_V2 |
|---|---|---|
| M-CUT LightGBM cut-all 5 % (12 m) | 0.0 % / -7k | +0.1 % / +27.0k |
| M-CUT LightGBM cut-all 5 % (6 m) | 0.0 % / -3k | 0.0 % / +14.5k |
| M-CUT LightGBM cut-part 10 % (12 m) | 0.0 % / -1k | 0.0 % / +8.5k |
| M-RUN value-form take-rest 10 % (12 m) | +0.8 % / +21.4k | +0.4 % / +9.5k |
| M-CUT HAZARD cut-all 5 % (12 m) | -0.4 % / -10k | -2.5 % / -54k |
In-sample ceiling London cut-all q10: +2.9 % -> +1.3 %.

## Reading
- Flow and cross-market inputs lift the Asia in-sample ceiling only from +0.1 % to +0.6 % of the gap; unseen months stay at or below zero (-0.3 % to 0 for the cuts). The shape of the problem is the same as before: the 60-second cut and runner-death hazards are not readable from the inputs we hold.
- London: the new inputs turn LightGBM M-CUT cut-all (5 % of trades) from -7k to +27k over 12 months (+14.5k on the 6-month fit): small, positive in the sum (median monthly capture +0.1 %). BEST_OF_FOUND London M-CUT = FS_TEAM_V2 LightGBM cut-all 5 % (LEAD: not yet tested on the last 8 weeks alone). The M-RUN value-form take-rest lead halves (+21k -> +9.5k).
- HAZARD (logistic) with the flow inputs gets worse on London M-CUT (-54k): it overfits the added columns on small samples.
- Open: CatBoost/XGBoost averaged with LightGBM, M-ROOM veto, M-ACT vote, per-book dial table, 8-week unseen check; sources: team_*_fs2.parquet under /mnt/l2/l2vast/_exlon_kofade/ff/wb[_LO]/.
