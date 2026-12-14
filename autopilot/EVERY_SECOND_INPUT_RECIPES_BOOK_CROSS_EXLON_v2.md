# EVERY_SECOND_INPUT_RECIPES_BOOK_CROSS_EXLON_v2 (EX-LON, Asia and London; order 2205Z; research only)

STATUS: recipes and reference code v1 with a SYNTHETIC worked example (exact 17-digit values from the reference code in section 4: a made-up 10-level book and made-up 1-s price series, so the relay can prove its code arithmetic before real data is attached). The REAL prints / book sample (one Asia trade from the raw mbp-10 files) and the training months follow after EX-GATE's data inventory; until then no model uses these inputs. Same naming as EX-NYPM's NY recipes where possible (BI_k, DWM_ticks, spread_ticks, pull_k, cover_to_stop, cover_to_target, sweep_adv, sweep_fav; es_z_k, rty_z_k, nq_minus_es_z_k, agree30, es_flow300, lead_lag_es, since_es, since_rty).

## 00. DATA WINDOWS AND RULES (EX-GATE inventory INVENTORY_OWNED_DATA_EXGATE_v1.md, 14 Dec)
- BOOK member: NQ mbp-10 (10 levels, quotes and prints) owned 2023-02-01 .. 2026-11-12; the per-second nq10_ tables reach 2026-11-05, so the book member trains on 2024-07 .. 2026-11-05 (about 28 months); trades after 2026-11-05 have NO book inputs (NaN, the trees treat them as missing) and are outside this member's training and its reliability table.
- CROSS-MARKET member: ES / RTY mbp-10 quotes owned to 2026-10-30, so it trains on 2024-07 .. 2026-10-30 (about 28 months); after 2026-10-30 only trade bars exist: the since_es / since_rty inputs then show the age of the last update and the z inputs go NaN past N = 60 s.
- No other index / FX / rate instrument below 1 s.
- ONLY mbp-10-derived (10-level) inputs: NO MBO-derived input anywhere in these recipes (the live account has no MBO). Ten levels reach about 2.25 NQ points, so every book input is a near-the-touch measure.
- Rows after the last owned date are dropped from the member's training, never filled.

## 0. Clocks and book snapshot
- Grid = the existing fill-anchored per-second grid (second t = floor((ts - tf)/1 s), tf = the fill print). The book snapshot of second t is the LAST mbp-10 record with ts_recv < tf + (t+1) s (causal: nothing from second t+1). s = +1 long / -1 short. Tick = 0.25. Prices pb_i / pa_i, sizes b_i / a_i, i = 1..10 (level 1 = touch). A missing level (UNDEF price or size 0) counts as size 0 and price = the previous level price -/+ one tick. Book staleness input since_book = seconds since the last mbp-10 record (cap 600); live N for NQ book = 5 s: when since_book > 5 every book input below is set to NaN (the trees take NaN as missing; the linear anchor imputes 0 after z-scoring).
- float64 arithmetic, cast to float32 before scoring (as for the 35 inputs).

## 1. BOOK inputs (NQ, 10 levels), all trade-oriented (positive = the book supports the trade)
| input | exact arithmetic |
|---|---|
| BI1, BI3, BI5, BI10 | s x (sum_{i<=k} b_i - sum_{i<=k} a_i) / (sum_{i<=k} b_i + sum_{i<=k} a_i), k = 1, 3, 5, 10. Range [-1, 1]. Zero denominator -> 0. |
| DWM_ticks | s x (dw - mid) / 0.25 with mid = (pb_1 + pa_1)/2 and dw = (sum_i pb_i b_i + sum_i pa_i a_i) / (sum_i b_i + sum_i a_i) over all 10 levels (depth-weighted mid). |
| spread_ticks | (pa_1 - pb_1) / 0.25. |
| pull1, pull5, pull30 | SUP(t) = sum of the sizes of levels 1..5 on the side the trade needs (long: bids b_1..b_5; short: asks a_1..a_5). pull_k = (SUP(t) - SUP(t-k)) / max(SUP(t-k), 1). Negative = the supporting side is being pulled, positive = refilled. For t < k the reference is the snapshot of second 0. |
| cover_to_stop, cover_to_target | DROPPED (relay 2235Z): the inputs 'size standing between price and the stop / the target' are NOT used (ten levels reach 2.25 points, the stops are 30-120 points). Replaced by the COVERAGE inputs only: cover_to_stop = min(1, visible depth span of the supporting side / distance from the touch to the stop), cover_to_target = min(1, visible depth span of the opposing side / distance from the touch to the target); span = |price of level 10 - price of level 1| (2.25 points when the ten levels are full). They say how much of the way the visible book covers; no size is summed. |
| sweep_adv, sweep_fav | Levels consumed inside the second, from the best-price extremes of the mbp-10 records of second t against the previous snapshot: long: sweep_adv = max(0, (pb_1[prev] - min_pb_1 in second t) / 0.25), sweep_fav = max(0, (max_pa_1 in second t - pa_1[prev]) / 0.25); short: swap the sides. Ticks. |

## 2. CROSS-MARKET inputs (ES, RTY; NQ as the base)
Per instrument the 1-s price = the last trade price of each second, forward-filled (same construction as NQ px; the front contract of each day, roll days: a return that spans a contract change is set to 0 as in F1..F6). sigma1 = standard deviation (ddof 0) of the 1-s log returns of rows t-3599..t-1 (the previous hour, current row excluded) = the instrument's own recent range per second.
| input | exact arithmetic |
|---|---|
| es_z5, es_z30, es_z120, es_z600, rty_z5 ... rty_z600 | s x ln(px[t]/px[t-k]) / (sigma1 x sqrt(k)), k = 5, 30, 120, 600 (units: own recent range; sqrt(k) scaling). |
| nq_minus_es_z30, nq_minus_es_z120 | s x (ln(NQ[t]/NQ[t-k]) - beta x ln(ES[t]/ES[t-k])) / (sigma1_NQ x sqrt(k)); beta = cov(NQ ret, ES ret) / var(ES ret) over the same previous-hour 1-s returns. Positive = NQ moved more than ES implies, in the trade's direction. |
| agree30 | s x (sign(ln NQ[t]/NQ[t-30]) + sign(ES same) + sign(RTY same)) / 3. +1 = all three moved the trade's way over 30 s. |
| es_flow300 | the flow300 recipe applied to ES prints: s x S / max(V, 1) over rows t-299..t (S = sum of signed ES print size by aggressor, V = total ES print size), 0 if V = 0. |
| lead_lag_es | sign( sum_j nq1[j] es1[j-1] - sum_j es1[j] nq1[j-1] ) over the last 30 1-s log-returns (nq1, es1). +1 = ES moved first (ES leads NQ), -1 = NQ leads, 0 = tie. |
| since_es, since_rty | seconds since the last ES / RTY print (cap 600). N = 60 s: if since > 60 the instrument's z inputs, nq_minus_es, agree30 (and es_flow300 for ES) are NaN (thin overnight trading; not a stale value). RTY is thinner than ES, so since_rty is usually the one that trips. |

## 3. What is NOT done yet
- Real sample from the raw files and the training months (waits for EX-GATE's inventory: ES / RTY owned only to 30 Oct per the lead; the training range is whatever the inventory says, every page will name the months).
- Models: BOOK member and CROSS member on the odds labels (order 2200Z) vote only if they pass the common voter rule; reliability read-out with and without the new inputs per member will follow on the pack page.
- Not claimed: that depth beyond the touch carries information; the NQ 10-level feed live is Josh's statement, the relay will log the levels actually received.

## 4. Reference code (exact; produced the sample below) and the synthetic worked example
```python
import numpy as np
TICK=0.25
def book_inputs(s,lots,stop_px,tgt_px,snap,prev,lo_bid_in_sec,hi_ask_in_sec,snaps_hist):
    """snap/prev: dict pb,b,pa,a (10 each). snaps_hist: {k: snap at t-k}. s=+1 long -1 short."""
    pb,b,pa,a=[np.array(snap[k],float) for k in ('pb','b','pa','a')]
    out={}
    for k in (1,3,5,10):
        out['BI%d'%k]=s*((b[:k].sum()-a[:k].sum())/(b[:k].sum()+a[:k].sum()))
    mid=(pb[0]+pa[0])/2; dw=((pb*b).sum()+(pa*a).sum())/(b.sum()+a.sum()); out['DWM_ticks']=s*(dw-mid)/TICK
    out['spread_ticks']=(pa[0]-pb[0])/TICK
    sup=lambda S:(np.array(S['b'],float) if s>0 else np.array(S['a'],float))[:5].sum()
    for k in (1,5,30):
        r=snaps_hist[k]; out['pull%d'%k]=(sup(snap)-sup(r))/max(sup(r),1.0)
    # size between price and stop (supporting side, visible levels) / lots; between price and target (opposing side)
    if s>0:
        sup_px,sup_sz,opp_px,opp_sz=pb,b,pa,a
        in_stop=(sup_px>stop_px)&(sup_px<=pb[0]); in_tgt=(opp_px<tgt_px)&(opp_px>=pa[0])
    else:
        sup_px,sup_sz,opp_px,opp_sz=pa,a,pb,b
        in_stop=(sup_px<stop_px)&(sup_px>=pa[0]); in_tgt=(opp_px>tgt_px)&(opp_px<=pb[0])
    out['size_to_stop_per_lot']=sup_sz[in_stop].sum()/lots; out['size_to_target_per_lot']=opp_sz[in_tgt].sum()/lots
    out['vis_to_stop']=min(1.0,abs(sup_px[-1]-pb[0] if s>0 else sup_px[-1]-pa[0])/max(abs(stop_px-(pb[0] if s>0 else pa[0])),TICK))
    # sweeps: best price displacement inside the second, in ticks, trade-adverse and trade-favourable side
    if s>0: out['sweep_adv']=max(0.0,(prev['pb'][0]-lo_bid_in_sec)/TICK); out['sweep_fav']=max(0.0,(hi_ask_in_sec-prev['pa'][0])/TICK)
    else:   out['sweep_adv']=max(0.0,(hi_ask_in_sec-prev['pa'][0])/TICK); out['sweep_fav']=max(0.0,(prev['pb'][0]-lo_bid_in_sec)/TICK)
    return out
def cross_inputs(s,nq,es,rty,esv,t,N=60):
    """nq/es/rty: 1-s last prices (forward filled) arrays up to and including row t; esv: ES signed volume per second and total volume (sv,tv)."""
    o={}
    def lr(x,k): return np.log(x[t]/x[t-k])
    def sig(x): r=np.diff(np.log(x[t-3600:t]),); return r.std(ddof=0)   # rows t-3600..t-1, 1-s log returns of rows t-3599..t-1
    sn,se,sr=sig(nq),sig(es),sig(rty)
    for k in (5,30,120,600):
        o['es_z%d'%k]=s*lr(es,k)/(se*np.sqrt(k)); o['rty_z%d'%k]=s*lr(rty,k)/(sr*np.sqrt(k))
    rn=np.diff(np.log(nq[t-3600:t])); re=np.diff(np.log(es[t-3600:t])); beta=np.cov(rn,re,ddof=0)[0,1]/re.var(ddof=0)
    for k in (30,120): o['nq_minus_es_z%d'%k]=s*(lr(nq,k)-beta*lr(es,k))/(sn*np.sqrt(k))
    o['beta']=beta
    o['agree30']=s*(np.sign(lr(nq,30))+np.sign(lr(es,30))+np.sign(lr(rty,30)))/3.0
    sv,tv=esv; lo=max(0,t-299); S=sv[lo:t+1].sum(); V=tv[lo:t+1].sum(); o['es_flow300']=s*S/max(V,1.0) if V>0 else 0.0
    n1=np.diff(np.log(nq[t-30:t+1])); e1=np.diff(np.log(es[t-30:t+1]))   # 30 returns
    lead=(n1[1:]*e1[:-1]).sum()-(e1[1:]*n1[:-1]).sum(); o['lead_lag_es']=float(np.sign(lead)); o['lead_stat']=lead
    return o
```
NOTE (2235Z): size_to_stop_per_lot and size_to_target_per_lot in the reference code and in the expected values below are DROPPED inputs (ignore them); vis_to_stop in the code is the first version of cover_to_stop (the same min(1, span/distance) form, 1.0 in the example because the stop is inside the visible span); cover_to_target is the same with the opposing side and the target.
SYNTHETIC BOOK EXAMPLE: long, lots 3, stop 19978.50, target 19990.00; pb = 19980.00 down by 0.25 for 10 levels; b = [38, 13, 9, 10, 12, 6, 16, 1, 17, 2]; pa = 19980.25 up by 0.25; a = [13, 8, 7, 26, 21, 38, 19, 21, 12, 29]; previous snapshot best bid 19980.00 / best ask 19980.25 (second t-1); lowest best bid inside second t 19979.50, highest best ask 19980.50; snapshots t-1, t-5, t-30 = the random books of seeds 2, 3, 4 of the reference snippet. Expected (float64):
BI1 0.49019607843137253; BI3 0.36363636363636365; BI5 0.044585987261146494; BI10 -0.22012578616352202; DWM_ticks 1.9842767295631347; spread_ticks 1.0; pull1 0.0379746835443038; pull5 0.3442622950819672; pull30 0.6078431372549019; size_to_stop_per_lot 29.333333333333332; size_to_target_per_lot 64.66666666666667; vis_to_stop 1.0; sweep_adv 2.0; sweep_fav 1.0.
SYNTHETIC CROSS EXAMPLE (4,000-second series, numpy RandomState(11): base = cumsum(randn(n)*0.4); nq = 19980 exp(base 1e-4 + cumsum(randn(n) 2e-5)); es = 5900 exp(0.9 base 1e-4 + cumsum(randn(n) 2e-5)); rty = 2300 exp(0.7 base 1e-4 + cumsum(randn(n) 3e-5)); sv = randint(-20,20,n); tv = randint(20,60,n); draw order as in the snippet; s = +1, t = 3900): nq[3900] 19985.81737346471, es[3900] 5913.4976102148785, rty[3900] 2300.232856365558; es_z5 -1.2129582215069614; rty_z5 -1.9644586464224325; es_z30 0.5822832074637417; rty_z30 0.6416280725000328; es_z120 -1.0741963271680595; rty_z120 -0.01711657062153791; es_z600 -0.8800804486298192; rty_z600 0.9887490349536029; nq_minus_es_z30 0.2721303972748513; nq_minus_es_z120 0.029391632716482582; beta 0.8564592906068292; agree30 1.0; es_flow300 -0.015105999485022744; lead_lag_es -1.0 (lead stat -1.6666208002874461e-09).
(The random-book draw order for the snippet: snap(seed) = RandomState(seed).randint(1,40,10) for b then the next randint(1,40,10) for a; the reference snippet is in this page's code block plus: S0 = snap(1), H = {1: snap(2), 5: snap(3), 30: snap(4)}, prev = snap(2).)

## V2 ADDITIONS (order 2220Z: every instrument, groups, NQ-own tape / book, live-log fields; the sections above stay valid)

### V2-A. Which clock for which instrument (the owned data decides)
- 1-SECOND versions (sections 2 above): ES and RTY only, from the mbp-10 quotes / trades, trainable 2024-07 .. 2026-10-30 (28 months). YM, 6J, ZN, ZB, CL have 1-s trade bars only 2026-10-12 .. 12-10 (two months): NOT enough to train a member; their 1-s inputs are defined below for the live log but a model uses them only after a longer history exists.
- 1-MINUTE versions (the F1..F6 convention): for every instrument I in {ES, YM, RTY, 6J, ZN, ZB, CL}; SUPERSEDED (EX-GATE INVENTORY_ADDENDUM_HISTORY_EXGATE_v1): 1-minute front-month bars exist for ES, NQ, YM, 6J, 6E, ZN, ZB, CL, GC, NKD from 2013-01-02 and RTY from 2017-07-09, all to 2026-12-10 (/mnt/l2/l2vast/_xm_ext_1210/<INSTR>_1m.parquet, present on both servers), so the all-instrument 1-minute cross member trains on the WHOLE V2 label span 2024-07 .. 2026-12 including ZB and NQ. Convention: at wall second D (the row's clock second) the last COMPLETED bar is the one that starts at floor((D - 61)/60) x 60 (the same D-61 rule as F1..F6; a bar still forming is never read). Prices = bar closes. A return that spans a contract change (instrument_id change) is set to 0.
- Which one a member uses: 1-minute for the all-instrument cross member (28 months, ten instruments of data are all at 1 min); 1-second for the ES / RTY quote member (28 months). The page of each pack says which.

### TRAINING WINDOWS (stated per member)
- all-instrument 1-minute cross member: 2024-07 .. 2026-12 (the whole V2 label span, every instrument owned); ES / RTY 1-second quote member: 2024-07 .. 2026-10-30; book member: 2024-07 .. 2026-11-05; NQ-own tape inputs: from EX-GATE's tables after the question labels (cdelta since fill ~45 min, size mix / gaps ~2 h, book resilience ~3 h after the labels).

### V2-B. All-instrument 1-minute cross inputs (per instrument I; k in bars of 5, 15, 60, 240 minutes (lead's order 22:20Z; 1-min returns are too noisy))
| input | exact arithmetic |
|---|---|
| I_z1m_k | s x ln(C[m]/C[m-k]) / (sig_I x sqrt(k)), C = closes of completed 1-min bars, m = the last completed bar; sig_I = std (ddof 0) of the 1-min log returns of the previous 240 completed bars (excluding bar m). own-range units. |
| nq_minus_I_z1m_k (I = the group means below, not each instrument) | s x (ln(NQ[m]/NQ[m-k]) - beta x ln(G[m]/G[m-k])) / (sig_NQ x sqrt(k)) with G = the group mean log return and beta = cov(NQ, G)/var(G) over the previous 240 bars. |
| since_I | minutes since the instrument's last completed bar had volume > 0 (cap 60); if since_I > 5 min (thin overnight) the instrument's inputs are NaN (N = 5 min for 1-min bars; N = 60 s for 1-s versions). |
GROUPS (group z = the mean of the member z's over the instruments that are not NaN; at least one required, else NaN): IDX = ES, YM, RTY; RATES = ZN, ZB (bond PRICE direction; price up = yields down = risk-off); FX = 6J (yen per dollar futures price: 6J up = yen stronger = risk-off); OIL = CL. Inputs: idx_z1m_k, rates_z1m_k, fx_z1m_k, oil_z1m_k for k = 5, 15, 60, 240 (trade-oriented with s as above), and agree_idx = the mean sign over ES, YM, RTY of the 15-min return times s.
ONE RISK-ON / RISK-OFF AGREEMENT INPUT: ron15 = (sgn(IDX 15-min return) - sgn(RATES 15-min return) - sgn(FX 15-min return)) / 3 in [-1, 1] (+1 = equities up, bond prices down, yen weaker: risk-on). Oil is excluded from ron15 (its sign is ambiguous between demand and supply); NQ's own sign is not in it. Oriented input: s x ron15.
WHO MOVED FIRST: lead_lag_idx = sign( sum_j nq1[j] x1[j-1] - sum_j x1[j] nq1[j-1] ) over the last 15 completed 1-min returns, x = the IDX mean return (+1 = indexes lead NQ). 1-s ES version as in section 2.

### V2-C. NQ-own tape and book inputs (not used before; mbp-10-derived, NO MBO)
| input | exact arithmetic |
|---|---|
| big_share60 | share of NQ print volume in prints of size >= 10 contracts over the last 60 s (rows t-59..t): sum(size of prints with size >= 10) / sum(size); 0 if no prints. Threshold 10 = my first guess (marked: to be moved if the base rate of big prints per second is under 5% or over 95%). |
| gap_med60 | median of the seconds between consecutive prints inside the last 60 s (prints with identical ts count as gap 0), capped at 60; 60 if fewer than 2 prints. |
| print_rate10 | prints in the last 10 s divided by the mean prints per 10 s over the previous 600 s (>= 1 = busier than normal); denominator floor 0.1. |
| res_after_sweep | book resilience after a sweep: t_sw = the last second in rows t-60..t with sweep_adv >= 1 tick (section 1); res = SUP(t) / max(SUP(t_sw), 1) with SUP = the supporting-side size at levels 1..5 (section 1); NaN if no sweep inside 60 s. Plus since_sweep = t - t_sw (cap 60). |
| cdelta_fill | trade-oriented cumulative delta since the fill: s x sum(sv) / max(sum(tv), 1) over rows 0..t (the flow300 recipe with an expanding window). |
| cdelta_open | the same since the session open: sum over the session's prints from the open (Asia 18:00 ET, London 02:00 ET, the clock of the trade's own session) to the fill (taken from the per-second table of the day) plus the since-fill part; share form s x sum(sv) / max(sum(tv), 1). Needs the print table from the session open, not only from the fill: another input build (the fill-anchored tables start at the fill). |

### V2-D. The 'not answerable / adds nothing' list
Every input of this page gets one line per session (Asia, London, never pooled): the question(s) for which the input raised the OUT-OF-FOLD reliability read-out of any member (common voter rule: calibration slope in [0.5, 1.5], top-minus-bottom decile > 2 SE, same sign in >= 4 of 5 folds, AUC > 0.52), or the words 'adds nothing' with the best AUC change. The list is filled when the models are trained; today no input of this page has been tested (EMPTY BY DESIGN: nothing is claimed).

### V2-E. LIVE-LOG FIELDS for W-OPS (Asia / London needs; research list, nothing built live)
Per second while a trade is open (compact, one row per second, one file per trade; float64 text or float64 binary, prices to 0.01, sizes as integers):
1. NQ book, 10 levels, the LAST mbp-10 snapshot of the second: bid_px_1..10, bid_sz_1..10, ask_px_1..10, ask_sz_1..10 (40 numbers) plus the receive time (ns) of that record; and for the sweep inputs the lowest best bid and the highest best ask seen inside the second (2 numbers).
2. NQ prints inside the second: count, total size, signed size by aggressor, the sizes >= 10 total, the first and last print time (ns), the median gap between prints.
3. Per instrument I in ES, YM, RTY, 6J, ZN, ZB, CL: last trade price, best bid, best ask, last-update receive time (ns), the active contract / instrument id, and the completed 1-minute bar (open, high, low, close, volume, bar start) for the last 240 minutes (one write per minute is enough for the bars); ES and RTY also the signed print size of the second (for es_flow300).
4. Trade state: entry second, fill print time, lots, stop and target prices (so size_to_stop / size_to_target can be rebuilt).
Precision: prices exactly as received (no rounding), times in ns; rows are written even when nothing printed (carry-forward flagged with since_update seconds). Per day: about 86,400 seconds x 130 numbers is small; the log is only needed while a trade is open plus 600 s before the fill (for the rolling windows) and 3,600 s before it for the sigma windows.
