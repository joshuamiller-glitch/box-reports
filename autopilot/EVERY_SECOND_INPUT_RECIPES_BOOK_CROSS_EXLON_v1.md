# EVERY_SECOND_INPUT_RECIPES_BOOK_CROSS_EXLON_v1 (EX-LON, Asia and London; order 2205Z; research only)

STATUS: recipes and reference code v1 with a SYNTHETIC worked example (exact 17-digit values from the reference code in section 4: a made-up 10-level book and made-up 1-s price series, so the relay can prove its code arithmetic before real data is attached). The REAL prints / book sample (one Asia trade from the raw mbp-10 files) and the training months follow after EX-GATE's data inventory; until then no model uses these inputs. Same naming as EX-NYPM's NY recipes where possible (BI_k, DWM_ticks, spread_ticks, pull_k, size_to_stop_per_lot, size_to_target_per_lot, sweep_adv, sweep_fav; es_z_k, rty_z_k, nq_minus_es_z_k, agree30, es_flow300, lead_lag_es, since_es, since_rty).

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
| size_to_stop_per_lot | Resting size of the SUPPORTING side on the visible levels strictly between the current price and the stop (long: bid levels with stop < pb_i <= pb_1; short: ask levels with pa_1 <= pa_i < stop) divided by the trade's initial lots. Only the 10 visible levels (2.25 points) count; vis_to_stop = min(1, visible depth span / distance from the touch to the stop) says how much of the stop distance the 10 levels cover (almost always < 1 for stops of 30-120 points: the input is a near-the-touch wall measure, not the size up to the stop). |
| size_to_target_per_lot | Resting size of the OPPOSING side on the visible levels between the touch and the target (long: ask levels pa_1 <= pa_i < target; short: bid levels target < pb_i <= pb_1) / initial lots; also truncated at 10 levels. |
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
SYNTHETIC BOOK EXAMPLE: long, lots 3, stop 19978.50, target 19990.00; pb = 19980.00 down by 0.25 for 10 levels; b = [38, 13, 9, 10, 12, 6, 16, 1, 17, 2]; pa = 19980.25 up by 0.25; a = [13, 8, 7, 26, 21, 38, 19, 21, 12, 29]; previous snapshot best bid 19980.00 / best ask 19980.25 (second t-1); lowest best bid inside second t 19979.50, highest best ask 19980.50; snapshots t-1, t-5, t-30 = the random books of seeds 2, 3, 4 of the reference snippet. Expected (float64):
BI1 0.49019607843137253; BI3 0.36363636363636365; BI5 0.044585987261146494; BI10 -0.22012578616352202; DWM_ticks 1.9842767295631347; spread_ticks 1.0; pull1 0.0379746835443038; pull5 0.3442622950819672; pull30 0.6078431372549019; size_to_stop_per_lot 29.333333333333332; size_to_target_per_lot 64.66666666666667; vis_to_stop 1.0; sweep_adv 2.0; sweep_fav 1.0.
SYNTHETIC CROSS EXAMPLE (4,000-second series, numpy RandomState(11): base = cumsum(randn(n)*0.4); nq = 19980 exp(base 1e-4 + cumsum(randn(n) 2e-5)); es = 5900 exp(0.9 base 1e-4 + cumsum(randn(n) 2e-5)); rty = 2300 exp(0.7 base 1e-4 + cumsum(randn(n) 3e-5)); sv = randint(-20,20,n); tv = randint(20,60,n); draw order as in the snippet; s = +1, t = 3900): nq[3900] 19985.81737346471, es[3900] 5913.4976102148785, rty[3900] 2300.232856365558; es_z5 -1.2129582215069614; rty_z5 -1.9644586464224325; es_z30 0.5822832074637417; rty_z30 0.6416280725000328; es_z120 -1.0741963271680595; rty_z120 -0.01711657062153791; es_z600 -0.8800804486298192; rty_z600 0.9887490349536029; nq_minus_es_z30 0.2721303972748513; nq_minus_es_z120 0.029391632716482582; beta 0.8564592906068292; agree30 1.0; es_flow300 -0.015105999485022744; lead_lag_es -1.0 (lead stat -1.6666208002874461e-09).
(The random-book draw order for the snippet: snap(seed) = RandomState(seed).randint(1,40,10) for b then the next randint(1,40,10) for a; the reference snippet is in this page's code block plus: S0 = snap(1), H = {1: snap(2), 5: snap(3), 30: snap(4)}, prev = snap(2).)
