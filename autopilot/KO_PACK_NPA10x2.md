# KO_PACK_NPA10x2: NPA10 x2 (NY PM fade, absorption / exhaustion; row pasl_56 = price-action swing legs, barnative absorb_exhaust, filter K3of5[psar, adx_di, heikin, hma_turn, ma_kama], bracket e_t60_s120_T60_cd5, WITH), build pack (EX-NYPM, 2026-12-03; research only)

**Labels.** EXACT size-neutral (EX-FIT R170, EX_V96_EXACT.md): v96 + NPA10 x2 = DD 27.1k (v96 28.5k), income +1.1%, held-out 7 / 7, exact-series luck 30 of 30 (EX-GATE), equal-DD WF 73%; neighbours: island (a label only now). Exact 1-lot bare cell (NYPM_cells_labels.csv): P0..P4 +1,461 / +9,132 / +4,653 / +15,405 / +6,082, 42 months, all five periods positive, long share 0.59. TAPE numbers below are the tape chain (1 lot, fee in), not the exact engine.
**DATA GAP (keep):** the tape bar store on the research box has no bars for 20261102, 20261103, 20261104 and only partial data for 20261105 (NY PM session 54 bars of the day that day vs a normal session); the lists are empty / partial there. The port is checkable on 20261030, 20261106, 20261109, 20261110.
**Bar row built with the CORRECTED live scale** (s_rng 6 Nov 2.9295, 9 Nov 3.0483, 10 Nov 3.2657; bars for 2026-11 rebuilt from the trade store with th_bars/build_month.py and the corrected stats; earlier months are the stored rows).

## BUILD SPEC
- Bar row pasl_56 (price-action swing legs): reversal threshold th = max(thmin, 0.5 x the length of the previous completed leg) ticks with thmin = max(2, round(56 x s_rng(td))) ticks: 20261106 164 ticks (41.00 pt), 20261109 171 ticks (42.75 pt), 20261110 183 ticks (45.75 pt). One bar per completed swing leg (open = leg start, close = leg extreme), known at the print that confirms the pivot. Measured leg heights on the corrected bars (min / median / max pt): 6 Nov 41.5 / 88.4 / 313.5, 9 Nov 43.0 / 78.1 / 395.0, 10 Nov 46.25 / 83.5 / 390.75. Bars per trading date (all sessions / NY PM): 20261106 160 / 37, 20261109 98 / 9, 20261110 68 / 13 (20261030: 69 / 26; 20261105: 103 / 54 partial).
- Session: NY PM 12:00-16:00 ET (sess code 4, part 0), flat at 16:00 ET.
- Signal bar: a CLOSED swing-leg bar (t_close = known_ts = the confirming print); MARKET entry stamped t_close + 1 s, filled at the first print at / after it.
- Trigger / base: module barnative absorb_exhaust (tag LAD_barnative_absorb_exhaust_96739_both), WITH (module side traded as emitted: absorption / exhaustion = the bar's own flow reverses: a fade of the leg). Source verbatim in the code-level section. Filter (must PASS): K3of5 of the five state filters [psar, adx_di, heikin, hma_turn, ma_kama]: at least 3 of the 5 B_ states point in the trade direction (hf_stack masks_deep: variant name K3of5[psar,adx_di,heikin,hma_turn,ma_kama]).
- Bracket: cell e_t60_s120_T60_cd5: target 60 pt, stop 120 pt fixed points from the fill, time exit 60 minutes after the fill, cooldown cd5 (counted in bars of the pasl_56 row after the first bar that closes after the exit; one position at a time; nothing carries across sessions).
- Exit keys / manager used by the exact set: 'G keep = none, arm = none' (no profit key); PLAIN ls_mgr (tag MF31, rr 0.5 = 60 / 120, sess NP, plus the unused range-forecast path): no gb / tr / xi / rg / lv / cut-at / stuck / lvf / ir / dcap; NOT the session's ir_mgr (that is only on NP-BOND MF2 and NP-DOW MF3). Net effect: a fixed 60 / 120 bracket plus the 60-minute time exit.
- Lots: 2 (tag MF31; events lots 2; the sizer may halve to 1).
- Layers (exact set TL3_EXF_R170_NP_NPA10_x2_TG, size-neutral fills + size-neutral target switch; the same set also carries NPA02 x4 (MF30), v96): NY PM stack profit cap = 11,200 x (total lots in force) / 10 = 11,200 x 16 / 10 = 17,920 over MF2 / MF3 / MF30 / MF31 (d1 10 lots + NPA02 4 + NPA10 2; = 11,200 x 12 / 10 = 13,440 when NPA02 is OFF); this book's day caps [84,000, 25,200] x 2 / 6 = [28,000, 8,400]; ER sizer thr 0.4 lo 0.5 (half-up, min 1 lot: a 2-lot trade can be halved to 1); dl_joint book X = 3 (mode close) and stack Y = 6,000 per lot per book (mode new) with MF31 in both tag lists; zone keys (MF2 dist 10, MF3 dist 30, both Half) and dcap exist only on the d1 books NP-BOND (MF2) and NP-DOW (MF3); no L2.
- No-entry windows: none.

## EVENT CHECK (RESOLVED 2026-12-04, order 2352Z)
The exact set's event file ADD_R170_NPA10_x2.parquet (= HF_NPA10.parquet, 614 events) was built from the CORRECTED pasl_56 rows. Proof: rebuilding pasl_56 for 2025-11 .. 2026-11 with the corrected scale (EX_SCALEFIX_stats_day_fixed.csv) and re-running the tape chain gives 613 trades, 613 identical to the file (same signal second and side), 0 only in my chain and 1 only in the file (2025-12-23 ~13:21 ET long). The earlier 630 (60 / 44 differences) was my chain on the STORED rows, which carry the frozen pre-fix scale in 2025-11 .. 2026-05; it is NOT what the exact set used. The trade lists below for 20261030 / 05 / 06 / 09 / 10 Nov are identical under both row versions (7 signals, same seconds and sides), so nothing in the lists changes. Use only the corrected scale: 164 / 171 / 183 ticks on 6 / 9 / 10 Nov.

## BAR BUILDER (pasl_56), verbatim from code/th_bars
```
# th_bars/kernels.py k_pasl
@njit(cache=True)
def k_pasl(ts,px,sz,side,iid,key,thmin,kf,cap):
    """price-action swing legs: like directional-change legs, but the reversal needed to confirm a pivot is max(thmin, kf * length of the previous completed leg) ticks (a retrace of kf of the last leg = a pivot)."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; bidx=0
    started=False; d=0; ext=0; st=0; vol=0;n=0;dlt=0;t0=0; ehi=0; elo=0; te=0; last=0.0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]): started=False; bidx=0
        p=px[i]
        if not started:
            started=True; d=0; ehi=p; elo=p; st=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]; last=0.0
        vol+=sz[i];n+=1;dlt+=side[i]*sz[i]
        th=max(float(thmin[i]),kf*last)
        if d==0:
            if p>ehi: ehi=p
            if p<elo: elo=p
            if p-elo>=th: d=1; st=elo; ext=p; te=ts[i]
            elif ehi-p>=th: d=-1; st=ehi; ext=p; te=ts[i]
        elif d==1:
            if p>ext: ext=p; te=ts[i]
            elif ext-p>=th:
                _emit(out,nb,key[i],bidx,st,ext,st,ext,vol,n,dlt,t0,te,ts[i],iid[i],0); nb+=1; bidx+=1
                last=float(ext-st); st=ext; d=-1; ext=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
        else:
            if p<ext: ext=p; te=ts[i]
            elif p-ext>=th:
                _emit(out,nb,key[i],bidx,st,st,ext,ext,vol,n,dlt,t0,te,ts[i],iid[i],0); nb+=1; bidx+=1
                last=float(st-ext); st=ext; d=1; ext=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
    return out[:nb]
# th_bars/kernels.py _emit (NC = 14 columns)
NC=14
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part

@njit(cache=True)
# th_bars/build_month.py scales()
def scales():
    d=pd.read_parquet(BARS+'stats_day.parquet').sort_values('td').reset_index(drop=True)
    s=pd.read_parquet(BARS+'stats_sess.parquet')
    out={'td':d.td.values}
    for c in ('vol','n','dol','rng','rv'):
        x=d[c].values.astype(float); r0=np.median(x[:60]); tr=np.full(len(x),r0)
        for i in range(len(x)):
            w=x[max(0,i-20):i]; w=w[w>0]
            if len(w)>=5: tr[i]=np.median(w)
        out['abs_'+c]=tr; out['s_'+c]=tr/r0
    sv={}
    for code in range(6):
        q=s[s.code==code].set_index('td').vol.reindex(d.td.values)
        x=q.values.astype(float); tr=np.full(len(x),np.nan)
        for i in range(len(x)):
            w=x[max(0,i-20):i]; w=w[w>0]
            if len(w)>=5: tr[i]=np.median(w)
        f=pd.Series(tr).bfill().ffill().values; sv[code]=f
    out['sess_vol']=sv
    return out
# th_bars/common.py sessionize (session code and trading date)
def sessionize(ts):
    """ET session clock: returns tdate (int yyyymmdd, trading date = ET+6h), code 0 Asia 18-02, 1 London 02-08:30, 2 pre 08:30-09:30, 3 NYAM 09:30-12, 4 NYPM 12-16, 5 close 16-17 (17-18 = halt: code 5)"""
    idx=pd.DatetimeIndex(ts.astype('datetime64[ns]')).tz_localize('UTC').tz_convert('America/New_York')
    m=(idx.hour*60+idx.minute).values.astype(np.int32)
    code=np.full(len(ts),0,np.int8)
    code[(m>=120)]=1; code[m>=510]=2; code[m>=570]=3; code[m>=720]=4; code[m>=960]=5; code[m>=1080]=0
    sh=(idx+pd.Timedelta(hours=6))
    td=(sh.year*10000+sh.month*100+sh.day).values.astype(np.int64)
    return td,code
# th_bars/build_month.py: how the row is built (thmin in ticks = max(2, round(p x s_rng)), kf 0.5, p = 56)
    rs=lambda p: np.maximum(2,np.round(p*S['rng'])).astype(np.int64)
        for p in [10,14,20,28,40,56]: save(f'pasl_{p}',k_pasl(ts,px,sz,side,iid,key,rs(p),0.5,cap))
```
The corrected s_rng (EX_SCALEFIX_stats_day_fixed.csv) replaces the stored stats table in scales().

## CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env, SESS=4, BARS_DIR = corrected pasl_56 row)
(the appendix prints the fixed phrase "eligible Asia bars"; the run used SESS=4 = NY PM)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row pasl_56, 51171 bars, row first bar 2023-04-02 18:00:42 ET, last bar 2026-11-13 16:44:19 ET; base LAD_barnative_absorb_exhaust_96739_both_WITH; filter set K3of5[psar,adx_di,heikin,hma_turn,ma_kama]; mask 2031616)
- last PASS signal bar of this run = 51165 (2026-11-13 15:01:27 ET); base signals in eligible Asia bars 2040, pass 832 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NPA10: row pasl_56, trigger trig_barnative_absorb / exhaust / {"len": 20, "dz": 1.5}, filter set K3of5[psar,adx_di,heikin,hma_turn,ma_kama]
#### Trigger: trig_barnative_absorb variant exhaust {"len": 20, "dz": 1.5} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_barnative_absorb.py and helpers (verbatim)
"""trig_barnative_absorb.py - W-GRIDB. absorption: large |delta| (>= dz x EMA) with little price progress -> trade against the aggressor; exhaustion: delta extreme bar then a bar that fails to extend. Implementation: triggers_b/ (registry.py). Contract: README_TRIGGER_CONTRACT.md."""
import os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from triggers_b.registry import make
globals().update(make('barnative', 'absorb'))

# registry fn (verbatim)
def absorb_sig(d, variant, p):
    o, h, l, c, dl = d['o'], d['h'], d['l'], d['c'], d['dlt']; L = int(p['len'])
    adl = ema(np.abs(dl), L)
    if variant == 'absorb': return _absorb(o, h, l, c, dl, ema(h - l, L), adl, float(p['dz']), float(p['prog']))
    return _exhaust(o, c, dl, adl, float(p['dz']))

# impl_bn._absorb (verbatim)
@nb.njit(cache=True)
def _absorb(o, h, l, c, dl, rngavg, adl, dz, prog):
    n = len(c); s = np.zeros(n, np.int8)
    for i in range(1, n):
        if adl[i - 1] > 0 and abs(dl[i]) >= dz * adl[i - 1] and abs(c[i] - o[i]) <= prog * rngavg[i - 1]:
            s[i] = -1 if dl[i] > 0 else 1
    return s

# impl_bn.absorb_sig (verbatim)
def absorb_sig(d, variant, p):
    o, h, l, c, dl = d['o'], d['h'], d['l'], d['c'], d['dlt']; L = int(p['len'])
    adl = ema(np.abs(dl), L)
    if variant == 'absorb': return _absorb(o, h, l, c, dl, ema(h - l, L), adl, float(p['dz']), float(p['prog']))
    return _exhaust(o, c, dl, adl, float(p['dz']))

# impl_st.ema (verbatim)
@nb.njit(cache=True)
def ema(x, n):
    a = 2.0 / (n + 1.0); e = np.empty(len(x))
    for i in range(len(x)): e[i] = x[i] if i == 0 else a * x[i] + (1 - a) * e[i - 1]
    return e

# impl_bn._exhaust (verbatim)
@nb.njit(cache=True)
def _exhaust(o, c, dl, adl, dz):
    """delta extreme in the direction of the bar on bar i-1, then bar i fails to extend (close back through the prior close): fade it"""
    n = len(c); s = np.zeros(n, np.int8)
    for i in range(2, n):
        if adl[i - 2] > 0 and abs(dl[i - 1]) >= dz * adl[i - 2]:
            if dl[i - 1] > 0 and c[i - 1] > o[i - 1] and c[i] < c[i - 1]: s[i] = -1
            elif dl[i - 1] < 0 and c[i - 1] < o[i - 1] and c[i] > c[i - 1]: s[i] = 1
    return s

```
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_psar.py (verbatim)
"""Parabolic SAR flip (price touches SAR). Scale-free in price units, so no native variant (bar-native = same). W-GRIDA. keys: step (=af step), max, af0."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "psar"
DEFAULTS = dict(variant="flip", af0=0.02, step=0.02, max=0.2)
GRID = {"flip": [dict(af0=0.02, step=s, max=m) for s in (0.01, 0.02, 0.03, 0.04) for m in (0.1, 0.2, 0.3)]
                + [dict(af0=a, step=0.02, max=0.2) for a in (0.01, 0.03)]}
GRID_AXES = ("step", "max")
def state_fn(bars, params):
    b = iface.as_arrays(bars); _, d = ind.psar(b["h"], b["l"], float(params["af0"]), float(params["step"]), float(params["max"])); return d.astype(np.int8)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# ind.psar (verbatim)
@nb.njit(cache=True)
def psar(h, l, af0=0.02, afstep=0.02, afmax=0.2):
    """returns (sar, dir) dir +1 long / -1 short; flips when price touches SAR."""
    n = len(h); sar = np.full(n, np.nan); d = np.zeros(n, np.int8)
    if n < 2: return sar, d
    dr = 1; ep = h[0]; s = l[0]; af = af0; sar[0] = s; d[0] = 1
    for i in range(1, n):
        s = s + af * (ep - s)
        if dr == 1:
            s = min(s, l[i - 1], l[i - 2] if i > 1 else l[i - 1])
            if l[i] < s: dr = -1; s = ep; ep = l[i]; af = af0
            elif h[i] > ep: ep = h[i]; af = min(af + afstep, afmax)
        else:
            s = max(s, h[i - 1], h[i - 2] if i > 1 else h[i - 1])
            if h[i] > s: dr = 1; s = ep; ep = h[i]; af = af0
            elif l[i] < ep: ep = l[i]; af = min(af + afstep, afmax)
        sar[i] = s; d[i] = dr
    return sar, d
# trend_common.frame_flips (verbatim)
def frame_flips(st, t_close):
    """event = state changes sign from a nonzero opposite state (true flip)."""
    p = np.r_[0, st[:-1]]; return ind.to_frame((st == 1) & (p == -1), (st == -1) & (p == 1), t_close)
# trig_trend_adx_di.py (verbatim)
"""ADX/DI: di_cross = +DI/-DI cross taken only if ADX >= thr at the cross bar (state held until next qualifying cross); adx_cross = ADX crosses up through thr with the DI sign as direction (entry; state flat when ADX<thr).
Scale-free (ratios), so no native variant. W-GRIDA. keys: len (DI/ADX length), width (ADX threshold)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "adx_di"
DEFAULTS = dict(variant="di_cross", len=14, width=20)
_G = [dict(len=n, width=t) for n in (7, 10, 14, 20, 28) for t in (15, 20, 25)]
GRID = {"di_cross": [dict(p) for p in _G], "adx_cross": [dict(p) for p in _G]}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); adx, pdi, mdi = ind.adx_di(b["h"], b["l"], b["c"], int(params["len"])); t = float(params["width"])
    if params["variant"] == "di_cross":
        return tc.hold(ind.cross_up(pdi, mdi) & (adx >= t), ind.cross_dn(pdi, mdi) & (adx >= t))
    st = np.where(adx >= t, np.sign(pdi - mdi), 0).astype(np.int8); st[np.isnan(adx) | np.isnan(pdi) | np.isnan(mdi)] = 0; return st
def signal_fn(bars, params):
    st = state_fn(bars, params); t = iface.as_arrays(bars)["t_close"]
    return tc.frame_flips(st, t) if params["variant"] == "di_cross" else tc.frame_entries(st, t)

# ind.adx_di (verbatim)
def adx_di(h, l, c, n):
    up = np.diff(h, prepend=h[0]); dn = -np.diff(l, prepend=l[0])
    pdm = np.where((up > dn) & (up > 0), up, 0.0); mdm = np.where((dn > up) & (dn > 0), dn, 0.0)
    a = atr(h, l, c, n); ps = rma(pdm, n); ms = rma(mdm, n)
    pdi = 100 * ps / a; mdi = 100 * ms / a; dx = 100 * np.abs(pdi - mdi) / np.where(pdi + mdi > 0, pdi + mdi, np.nan)
    adx = np.full(len(c), np.nan); v = np.where(np.isnan(dx), 0, dx); first = np.flatnonzero(~np.isnan(dx))
    if len(first) >= n: adx[first[0]:] = rma(dx[first[0]:], n)
    return adx, pdi, mdi
# ind.cross_dn (verbatim)
def cross_dn(a, b):
    p = np.r_[False, (a[:-1] >= b[:-1]) & ~np.isnan(a[:-1]) & ~np.isnan(b[:-1])]; return p & (a < b)
# ind.cross_up (verbatim)
def cross_up(a, b):
    p = np.r_[False, (a[:-1] <= b[:-1]) & ~np.isnan(a[:-1]) & ~np.isnan(b[:-1])]; return p & (a > b)
# trend_common.frame_entries (verbatim)
def frame_entries(st, t_close):
    """event = state becomes +1/-1 from any different state (incl. flat); no event on bar 0."""
    p = np.r_[st[0], st[:-1]]; return ind.to_frame((st == 1) & (p != 1), (st == -1) & (p != -1), t_close)
# trend_common.hold (verbatim)
@nb.njit(cache=True)
def hold(up, dn):
    o = np.zeros(len(up), np.int8); s = 0
    for i in range(len(up)):
        if up[i]: s = 1
        elif dn[i]: s = -1
        o[i] = s
    return o
# trig_trend_heikin.py (verbatim)
"""Heikin-Ashi colour: run = N consecutive same-colour HA candles (event on the Nth bar of a run), flip_after_run = first opposite-colour candle after a run of >= N; each + _native. W-GRIDA.
keys: len (=N candles), width (min HA body in vol units for a candle to set its colour; smaller bodies carry the previous colour)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "heikin"
DEFAULTS = dict(variant="run", len=3, width=0.0)
GRID = {"run": [dict(len=n, width=w) for n in (2, 3, 4, 5) for w in (0.0, 0.1, 0.25)],
        "flip_after_run": [dict(len=n, width=w) for n in (2, 3, 4, 6, 8) for w in (0.0, 0.1, 0.25)]}
GRID["run_native"] = [dict(p) for p in GRID["run"]]; GRID["flip_after_run_native"] = [dict(p) for p in GRID["flip_after_run"]]
GRID_AXES = ("len", "width")
def _ev(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; w = float(params["width"])
    thr = w * tc.vol(bars, b, v, 14) if w > 0 else np.zeros(len(b["c"]))
    col = tc.ha_colour(b["o"], b["h"], b["l"], b["c"], thr)
    return b, tc.run_events(col, int(params["len"]), v.startswith("flip"))
def state_fn(bars, params): return _ev(bars, params)[1][0]
def signal_fn(bars, params):
    b, (st, ev) = _ev(bars, params); return ind.to_frame(ev == 1, ev == -1, b["t_close"])

# ind.to_frame (verbatim)
def to_frame(long_ev, short_ev, t_close):
    """build iface frame from two boolean event arrays"""
    il = np.flatnonzero(long_ev); is_ = np.flatnonzero(short_ev)
    idx = np.r_[il, is_]; side = np.r_[np.ones(len(il), np.int8), -np.ones(len(is_), np.int8)]
    o = np.argsort(idx, kind='stable'); import pandas as pd
    idx = idx[o]; return pd.DataFrame({'side': side[o], 'bar_idx': idx.astype(np.int64), 'sig_ts_ns': np.asarray(t_close, np.int64)[idx]})
# trend_common.ha_colour (verbatim)
@nb.njit(cache=True)
def ha_colour(o, h, l, c, thr):
    """Heikin-Ashi colour stream with hysteresis: colour = sign(hac-hao) if |body| >= thr[i] else carry previous (0 at start / NaN thr -> 0 carry)."""
    n = len(o); col = np.zeros(n, np.int8); ho = (o[0] + c[0]) / 2.0; pc_ = (o[0] + h[0] + l[0] + c[0]) / 4.0; cur = 0
    for i in range(n):
        hc = (o[i] + h[i] + l[i] + c[i]) / 4.0
        if i > 0: ho = (ho + pc_) / 2.0
        pc_ = hc; b = hc - ho
        if not np.isnan(thr[i]) and abs(b) >= thr[i] and b != 0.0: cur = 1 if b > 0 else -1
        col[i] = cur
    return col
# trend_common.run_events (verbatim)
@nb.njit(cache=True)
def run_events(col, N, after_run):
    """returns state array (+1/-1/0, held from last event) and event flags.
    after_run=False: event when colour has held N consecutive bars (run length == N), colour after a change.
    after_run=True : event on the first bar of a new colour when the previous run was >= N."""
    n = len(col); st = np.zeros(n, np.int8); ev = np.zeros(n, np.int8); r = 0; cur = 0
    for i in range(n):
        if i == 0 or col[i] == col[i - 1]: r += 1
        else:
            if after_run and col[i - 1] != 0 and r >= N and col[i] != 0: ev[i] = col[i]
            r = 1
        if (not after_run) and r == N and col[i] != 0: ev[i] = col[i]
        if ev[i] != 0: cur = ev[i]
        st[i] = cur
    return st, ev
# trend_common.vol (verbatim)
def vol(bars, b, variant, L=14):
    """volatility unit array in points (NaN while warming)."""
    h, l, c = b['h'], b['l'], b['c']
    if not eff_native(bars, variant): return ind.atr(h, l, c, max(int(L), 2))
    if fam(bars) == 'price':
        B = ind.ema(ind.tr(h, l, c), 200); d = dts(b); L = max(int(L), 2)
        f = np.sqrt(ind.ema(d, 8 * L) / ind.ema(d, L)); return B * np.clip(f, 0.5, 2.0)
    dc = np.diff(c, prepend=c[0]); dc[0] = 0.0; Lb = leff(bars, b, L, variant)
    s = ind.rolling_std(dc, max(Lb, 3), 0); return np.maximum(s, 1e-9)
# trig_trend_hma_turn.py (verbatim)
"""HMA slope turn: HMA direction change, optional min-slope threshold (|HMA[i]-HMA[i-1]| >= width * vol unit). variants turn / turn_native. W-GRIDA. keys: len, width (slope threshold in vol units per bar)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "hma_turn"
DEFAULTS = dict(variant="turn", len=16, width=0.0)
GRID = {"turn": [dict(len=n, width=w) for n in (9, 16, 25, 40, 60) for w in (0.0, 0.03, 0.08)],
        "turn_native": [dict(len=n, width=w) for n in (9, 16, 25, 40, 60) for w in (0.0, 0.03, 0.08)]}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; h = tc.ma("hma", b["c"], tc.leff(bars, b, params["len"], v))
    s = np.diff(h, prepend=np.nan); thr = float(params["width"]) * tc.vol(bars, b, v, 14) if params["width"] > 0 else 0.0
    return tc.hold(s > thr, s < -thr)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# trend_common.leff (verbatim)
def leff(bars, b, n, variant):
    """effective lookback in bars"""
    n = float(n)
    if eff_native(bars, variant) and fam(bars) == 'activity': n = n * 60.0 / ref_spb(b)
    return int(min(max(round(n), 2), 300))
# trend_common.ma (verbatim)
def ma(kind, x, n):
    if kind == 'sma': return ind.sma(x, n)
    if kind == 'ema': return ind.ema(x, n)
    if kind == 'hma': return ind.hma(x, n)
    if kind == 't3': return ind.t3(x, n)
    if kind == 'kama': return ind.kama(x, n)
    raise ValueError(kind)
# trig_trend_ma_kama.py (verbatim)
"""trend flips of KAMA: price-vs-MA and fast/slow cross, with optional hysteresis band (vol units). W-GRIDA.
variants: price / cross (plain, ATR(14) unit) and price_native / cross_native (see trend_common docstring).
dict keys: len (=MA length / fast length), width (price*: hysteresis band in vol units; cross: slow/fast ratio; cross_native: hysteresis band in vol units, ratio fixed 3)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "ma_kama"
DEFAULTS = dict(variant="price", len=20, width=0.0)
GRID = {
 "price": [dict(len=n, width=w) for n in (10, 20, 30, 50) for w in (0.0, 0.25, 0.5)],
 "cross": [dict(len=n, width=r, hyst=0.0) for n in (5, 10, 15, 25) for r in (2, 3, 4)],
 "price_native": [dict(len=n, width=w) for n in (10, 20, 30, 50) for w in (0.25, 0.5, 1.0)],
 "cross_native": [dict(len=n, width=w, ratio=3) for n in (5, 10, 15, 25) for w in (0.25, 0.5, 1.0)],
}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); c = b["c"]
    if base == "price":
        m = tc.ma("kama", c, tc.leff(bars, b, params["len"], v)); w = float(params["width"])
        a = tc.vol(bars, b, v, 14) * w if w > 0 else 0.0
        return tc.hold(c > m + a, c < m - a)
    nf = tc.leff(bars, b, params["len"], v); r = params["ratio"] if v == "cross_native" else params["width"]
    f = tc.ma("kama", c, nf); s = tc.ma("kama", c, min(int(round(nf * r)), 300)); h = float(params["width"]) if v == "cross_native" else 0.0
    a = tc.vol(bars, b, v, 14) * h if h > 0 else 0.0
    return tc.hold(f > s + a, f < s - a)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])


```
#### Filters, seeds and session behaviour as coded (items 8, 9)
```
# hf_core.py ema() and row_features() (verbatim)
def ema(x, n):
    return pd.Series(x).ewm(span=n, adjust=False).mean().to_numpy()
def row_features(ctx):
    b = ctx.b; c = b.c.values; h = b.h.values; l = b.l.values; v = b.v.values.astype(float)
    td = (ctx.sid // 10).astype(np.int64)
    e200 = ema(c, 200)
    # session (trading-day) VWAP of hlc3, volume weighted; bars with v==0 (multi-brick gaps) get weight 0
    tp = (h + l + c) / 3.0
    vw = np.empty(len(c)); cv = 0.0; cpv = 0.0
    for i in range(len(c)):
        if i == 0 or td[i] != td[i - 1]: cv = 0.0; cpv = 0.0
        cv += v[i]; cpv += v[i] * tp[i]
        vw[i] = cpv / cv if cv > 0 else tp[i]
    pc = np.r_[c[0], c[:-1]]; tr = np.maximum(h - l, np.maximum(np.abs(h - pc), np.abs(l - pc)))
    atr = pd.Series(tr).ewm(alpha=1 / 14, adjust=False).mean().to_numpy()
    atr_s = pd.Series(tr).ewm(alpha=1 / 800, adjust=False).mean().to_numpy()
    return dict(td=td, e200=e200, vw=vw, atr=atr, c=c, h=h, l=l, vr=(atr / np.maximum(atr_s, 1e-9)) <= 1.3)
```
```
# hf_stack.py wilder() (verbatim) and the filter lines of build_words()
def wilder(x, n): return pd.Series(x).ewm(alpha=1.0 / n, adjust=False).mean().to_numpy()
        e = H.ema(c, L); setb(1 + i, c > e, c < e)
    pc = np.r_[c[0], c[:-1]]; tr = np.maximum(h - l, np.maximum(np.abs(h - pc), np.abs(l - pc))); af = wilder(tr, 14)
    for i, (sl, x) in enumerate(VRS):
        ok = (af / np.maximum(wilder(tr, sl), 1e-9)) <= x; setb(6 + i, ok, ok)
    for i, nm in enumerate(BMODS):
            m = gjob.load_module(H.TG + f'/{nm}.py'); st = m.state_fn(b, dict(m.DEFAULTS)); setb(13 + i, st == 1, st == -1)
```
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:42 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (4,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 4 (NY PM, 12:00-16:00 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
```
# hf_stack.py block5 (verbatim)
@nb.njit(cache=True)
def block5(upos, bidx, sess, tdv, ENT, XT, XBR, PT, XI, cell_k, cool, cap, sidx_of, ST):
    nc = len(cell_k); n = len(upos)
    last_t = np.full(nc, -1, np.int64); last_b = np.full(nc, -1, np.int64); cnt = np.zeros(nc, np.int64); inst = np.full(nc, -1, np.int64)
    for q in range(n):
        u = upos[q]; b = bidx[q]; si = sidx_of[sess[q] % 10]
        if si < 0: continue
        td = tdv[q]; bk = 0
        if td >= 20251001: bk = 1
        if td >= 20260101: bk = 2
        if td >= 20260424: bk = 3
        if td >= 20260724: bk = 4
        for c in range(nc):
            k = cell_k[c]
            if XI[u, k] < 0: continue
            if sess[q] != inst[c]:
                inst[c] = sess[q]; cnt[c] = 0; last_t[c] = -1; last_b[c] = -1; ST[c, si, bk, 2] += 1.0
            if ENT[u] <= last_t[c]: continue
            if b < last_b[c] + cool[c]: continue
            if cnt[c] >= cap[c]: continue
            cnt[c] += 1; last_t[c] = XT[u, k]; last_b[c] = XBR[u, k]
            p = PT[u, k]; ST[c, si, bk, 0] += 1.0; ST[c, si, bk, 1] += p; ST[c, si, bk, 3] += p * p
```
```
# session end used for the 'flat at session end' exit (02:00 Asia, 08:30 London, 12:00 NY AM): gcore2.py sess_end_fast and _TH (verbatim) ; hf_core.py walk_multi time-exit branch
_TH = np.array([120, 510, 570, 720, 960, 1080])
def sess_end_fast(t_ns):
    """exact copy of C.sess_end_ns evaluated on unique minutes (function depends on t only through floor-minute)"""
    t_ns = np.asarray(t_ns, np.int64); NS = 10 ** 9; mn = t_ns // (60 * NS)
    um, inv = np.unique(mn, return_inverse=True)
    t = pd.to_datetime(um * (60 * NS), unit='ns', utc=True).tz_convert('America/New_York')
    mod = (t.hour * 60 + t.minute).to_numpy()
    nxt = np.where(mod[:, None] < _TH[None, :], _TH[None, :], 10 ** 6).min(axis=1)
    nxt = np.where(nxt == 10 ** 6, 120 + 1440, nxt)
    return ((um * (60 * NS)) + (nxt - mod).astype(np.int64) * 60 * NS)[inv]
# walk_multi tail (verbatim):
    for a in range(K):
        if act[a]:
            x = tj[a] if tj[a] < ie else ie - 1
            if x <= i0: x = i0
            xi[a] = x; xp[a] = px[x] - s * 1.0
```
- Flat at the session end (NY PM: 16:00 ET): end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day; London signal 02:00-08:29 ET -> 08:30 ET same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
```
# K-of-n counting: hf_stack.py popcnt, the gen() selection lines, setb and the B-state bits (verbatim)
def popcnt(x):
    x = x.astype(np.uint32); c = np.zeros(len(x), np.int64)
    for b in range(32): c += ((x >> np.uint32(b)) & np.uint32(1)).astype(np.int64)
    return c
        pc = {}
        for mn, M, G, k in MKX:
            sel = (word & np.uint32(M)) == np.uint32(M)
            if G:
                if G not in pc: pc[G] = popcnt(word & np.uint32(G))
                sel &= pc[G] >= k
            yield mn, bi0[sel], sd0[sel]
    BSD = {}
    WL = np.zeros(n, np.uint32); WS = np.zeros(n, np.uint32)
    def setb(bit, ml, ms):
        nonlocal WL, WS
        WL |= (ml.astype(np.uint32) << bit); WS |= (ms.astype(np.uint32) << bit)
    for i, nm in enumerate(BMODS):
        try:
            m = gjob.load_module(H.TG + f'/{nm}.py'); st = m.state_fn(b, dict(m.DEFAULTS)); setb(13 + i, st == 1, st == -1)
    BN = [m.replace('trig_trend_', '') for m in BMODS]; out = []
    base_sets = [('', 0), ('vwap', 1), ('vwap+ema200', 1 | 4), ('vwap+vr800_1.3', 1 | (1 << 9)), ('vwap+ema200+vr800_1.3+dlt', 1 | 4 | (1 << 9) | (1 << 12))]
    L2s = [('', 0)] + [('L2_' + n, 1 << b) for n, b in (('imb5', 21), ('micmid', 22), ('ofi5', 23), ('bigd', 24), ('swp', 25))]
    Bsets = []
    for i, j in itertools.combinations(range(8), 2): Bsets.append((f'B_{BN[i]}&B_{BN[j]}', (1 << (13 + i)) | (1 << (13 + j)), 0, 0, 2))
    for tri in ((0, 1, 2), (3, 4, 5), (5, 6, 7), (0, 3, 4), (1, 4, 6)):
        G = sum(1 << (13 + i) for i in tri); Bsets.append(('K2of3[' + ','.join(BN[i] for i in tri) + ']', 0, G, 2, 3))
    G5 = sum(1 << (13 + i) for i in range(5)); Bsets.append(('K3of5[' + ','.join(BN[:5]) + ']', 0, G5, 3, 5)); Bsets.append(('K3of5[' + ','.join(BN[3:]) + ']', 0, sum(1 << (13 + i) for i in range(3, 8)), 3, 5))
    G8 = sum(1 << (13 + i) for i in range(8)); Bsets.append(('K4of8', 0, G8, 4, 8)); Bsets.append(('K5of8', 0, G8, 5, 8))
```
- K-OF-N AGREEMENT RULE (hf_stack.gen, verbatim): `sel = (word & M) == M` with M = the required bits above (the listed 'required' bits only), then `pc = popcnt(word & G); sel &= pc >= k` with G = the bits of the B states ['psar', 'adx_di', 'heikin', 'hma_turn', 'ma_kama'] (bits [16, 17, 18, 19, 20]), k = 3. word = WL[bar] for a LONG signal and WS[bar] for a SHORT signal (the TRADE side of the signal, i.e. after the INV flip for an INVERSE cell: the filter bits are evaluated on the side that is traded). popcnt counts the 1-bits of (word & G) i.e. how many of those 5 B states AGREE with the signal side (B state = +1 for long bits / -1 for short bits, 0 = no vote); the signal passes when AT LEAST 3 agree. Value tables below show each B state and the count.
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): . vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_psar | state_adx_di | state_heikin | state_hma_turn | state_ma_kama | module side | trade side | bits (word & mask == mask) L,S
51106 | 2026-11-12 16:27:59 | 28456.00 | 28456.00 | 28384.00 | 28384.00 | 1682 | 26 | 0 | 28332.39 | 111.029 | 108.328 | 92.598 | 1.025 | 1.199 | -1 | 1 | -1 | 1 | 1 | 0 | 0 | L1S0
51107 | 2026-11-12 16:45:01 | 28384.00 | 28450.50 | 28384.00 | 28450.50 | 2634 | -52 | 0 | 28332.78 | 107.849 | 107.910 | 92.565 | 0.999 | 1.165 | -1 | 1 | 1 | 1 | 1 | 0 | 0 | L1S0
51108 | 2026-11-12 18:43:50 | 28393.50 | 28607.75 | 28393.50 | 28607.75 | 9515 | 703 | 0 | 28536.33 | 115.449 | 108.973 | 92.717 | 1.059 | 1.245 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | L1S0
51109 | 2026-11-12 20:20:41 | 28607.75 | 28607.75 | 28446.25 | 28446.25 | 19228 | -38 | 0 | 28512.08 | 118.738 | 109.499 | 92.803 | 1.084 | 1.279 | 1 | 1 | 1 | 1 | 1 | -1 | -1 | L1S0
51110 | 2026-11-12 21:15:55 | 28446.25 | 28582.25 | 28446.25 | 28582.25 | 8261 | -307 | 0 | 28517.63 | 119.971 | 109.764 | 92.857 | 1.093 | 1.292 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | L1S0
51111 | 2026-11-12 23:32:42 | 28582.25 | 28582.25 | 28315.25 | 28315.25 | 20036 | -514 | 0 | 28477.80 | 130.473 | 111.336 | 93.075 | 1.172 | 1.402 | -1 | 1 | 1 | 1 | 1 | 0 | 0 | L1S0
51112 | 2026-11-13 00:55:57 | 28315.25 | 28399.50 | 28315.25 | 28399.50 | 11229 | -1219 | 0 | 28460.30 | 127.171 | 111.065 | 93.064 | 1.145 | 1.366 | -1 | 1 | 1 | -1 | 1 | 1 | 1 | L1S0
51113 | 2026-11-13 01:19:57 | 28399.50 | 28399.50 | 28257.25 | 28257.25 | 5084 | -206 | 0 | 28449.52 | 128.248 | 111.377 | 93.125 | 1.151 | 1.377 | -1 | -1 | -1 | -1 | -1 | 0 | 0 | L0S1
51114 | 2026-11-13 02:22:28 | 28331.00 | 28392.50 | 28331.00 | 28392.50 | 3359 | 43 | 0 | 28446.12 | 128.749 | 111.616 | 93.178 | 1.153 | 1.382 | -1 | -1 | -1 | -1 | 1 | 0 | 0 | L0S1
51115 | 2026-11-13 02:57:20 | 28392.50 | 28392.50 | 28306.50 | 28306.50 | 4481 | -37 | 0 | 28440.00 | 125.695 | 111.359 | 93.169 | 1.129 | 1.349 | -1 | -1 | -1 | -1 | 1 | 0 | 0 | L0S1
51116 | 2026-11-13 03:00:08 | 28306.50 | 28365.75 | 28306.50 | 28365.75 | 533 | -31 | 0 | 28439.39 | 120.949 | 110.838 | 93.127 | 1.091 | 1.299 | -1 | -1 | -1 | -1 | 1 | 0 | 0 | L0S1
51117 | 2026-11-13 04:01:35 | 28365.75 | 28365.75 | 28243.25 | 28243.25 | 9076 | -310 | 0 | 28423.86 | 121.060 | 110.955 | 93.163 | 1.091 | 1.299 | -1 | -1 | -1 | -1 | -1 | 0 | 0 | L0S1
51118 | 2026-11-13 06:34:05 | 28243.25 | 28439.00 | 28243.25 | 28439.00 | 20806 | 388 | 0 | 28414.52 | 126.395 | 111.803 | 93.292 | 1.131 | 1.355 | -1 | -1 | -1 | -1 | 1 | 0 | 0 | L0S1
51119 | 2026-11-13 08:30:03 | 28432.50 | 28432.50 | 28380.00 | 28380.00 | 197 | -61 | 0 | 28414.49 | 121.581 | 111.275 | 93.249 | 1.093 | 1.304 | -1 | -1 | -1 | 1 | 1 | 0 | 0 | L0S1
51120 | 2026-11-13 08:35:34 | 28380.00 | 28583.75 | 28380.00 | 28583.75 | 7467 | 703 | 0 | 28420.84 | 127.450 | 112.200 | 93.387 | 1.136 | 1.365 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | L1S0
51121 | 2026-11-13 09:31:27 | 28399.00 | 28399.00 | 28293.50 | 28293.50 | 8764 | -514 | 0 | 28414.53 | 139.079 | 113.980 | 93.633 | 1.220 | 1.485 | 1 | 1 | 1 | 1 | -1 | -1 | -1 | L1S0
51122 | 2026-11-13 09:34:31 | 28293.50 | 28385.25 | 28293.50 | 28385.25 | 9659 | 247 | 0 | 28410.33 | 135.698 | 113.758 | 93.631 | 1.193 | 1.449 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | L1S0
51123 | 2026-11-13 09:39:02 | 28385.25 | 28385.25 | 28202.75 | 28202.75 | 17703 | -715 | 0 | 28393.61 | 139.041 | 114.445 | 93.742 | 1.215 | 1.483 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51124 | 2026-11-13 09:42:19 | 28202.75 | 28305.00 | 28202.75 | 28305.00 | 13359 | -279 | 0 | 28383.90 | 136.413 | 114.323 | 93.752 | 1.193 | 1.455 | -1 | 1 | -1 | -1 | -1 | 1 | 1 | L0S1
51125 | 2026-11-13 09:43:18 | 28305.00 | 28305.00 | 28211.50 | 28211.50 | 3276 | 218 | 0 | 28381.21 | 133.348 | 114.115 | 93.752 | 1.169 | 1.422 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51126 | 2026-11-13 09:44:18 | 28211.50 | 28267.00 | 28211.50 | 28267.00 | 2403 | -57 | 0 | 28379.38 | 127.787 | 113.529 | 93.704 | 1.126 | 1.364 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51127 | 2026-11-13 09:45:59 | 28267.00 | 28267.00 | 28190.25 | 28190.25 | 5972 | 64 | 0 | 28373.97 | 124.142 | 113.161 | 93.683 | 1.097 | 1.325 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51128 | 2026-11-13 09:48:08 | 28190.25 | 28288.00 | 28190.25 | 28288.00 | 8063 | 379 | 0 | 28368.89 | 122.257 | 113.007 | 93.688 | 1.082 | 1.305 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51129 | 2026-11-13 09:51:43 | 28288.00 | 28288.00 | 28110.25 | 28110.25 | 13509 | -365 | 0 | 28355.56 | 126.221 | 113.654 | 93.793 | 1.111 | 1.346 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51130 | 2026-11-13 09:55:40 | 28110.25 | 28199.25 | 28110.25 | 28199.25 | 11596 | -46 | 0 | 28345.46 | 123.562 | 113.408 | 93.787 | 1.090 | 1.317 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51131 | 2026-11-13 09:58:07 | 28199.25 | 28199.25 | 28067.50 | 28067.50 | 8261 | 93 | 0 | 28336.75 | 124.147 | 113.591 | 93.835 | 1.093 | 1.323 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51132 | 2026-11-13 10:00:07 | 28067.50 | 28119.75 | 28067.50 | 28119.75 | 6304 | -164 | 0 | 28330.27 | 119.011 | 112.978 | 93.783 | 1.053 | 1.269 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51133 | 2026-11-13 10:01:10 | 28119.75 | 28119.75 | 28038.25 | 28038.25 | 4310 | 110 | 0 | 28325.36 | 116.332 | 112.663 | 93.767 | 1.033 | 1.241 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51134 | 2026-11-13 10:02:00 | 28038.25 | 28091.50 | 28038.25 | 28091.50 | 2646 | 2 | 0 | 28322.53 | 111.826 | 112.069 | 93.717 | 0.998 | 1.193 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51135 | 2026-11-13 10:05:17 | 28091.50 | 28091.50 | 27958.00 | 27958.00 | 12476 | -196 | 0 | 28306.40 | 113.374 | 112.283 | 93.766 | 1.010 | 1.209 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51136 | 2026-11-13 10:08:11 | 27958.00 | 28037.25 | 27958.00 | 28037.25 | 10900 | 568 | 0 | 28293.93 | 110.937 | 111.953 | 93.748 | 0.991 | 1.183 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51137 | 2026-11-13 10:12:28 | 28037.25 | 28037.25 | 27836.25 | 27836.25 | 16250 | 30 | 0 | 28270.83 | 117.370 | 112.843 | 93.882 | 1.040 | 1.250 | -1 | 1 | -1 | -1 | -1 | -1 | -1 | L0S1
51138 | 2026-11-13 10:15:01 | 27836.25 | 27888.00 | 27836.25 | 27888.00 | 8613 | -243 | 0 | 28258.66 | 112.683 | 112.233 | 93.830 | 1.004 | 1.201 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51139 | 2026-11-13 10:15:22 | 27888.00 | 27888.00 | 27783.25 | 27783.25 | 1924 | 272 | 0 | 28255.69 | 112.116 | 112.158 | 93.843 | 1.000 | 1.195 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51140 | 2026-11-13 10:17:03 | 27783.25 | 27889.25 | 27783.25 | 27889.25 | 6659 | 73 | 0 | 28246.53 | 111.679 | 112.096 | 93.858 | 0.996 | 1.190 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51141 | 2026-11-13 10:22:41 | 27889.25 | 27889.25 | 27730.00 | 27730.00 | 17744 | -32 | 0 | 28219.97 | 115.077 | 112.568 | 93.940 | 1.022 | 1.225 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51142 | 2026-11-13 10:26:13 | 27730.00 | 27816.00 | 27730.00 | 27816.00 | 11138 | 474 | 0 | 28204.95 | 113.000 | 112.302 | 93.930 | 1.006 | 1.203 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51143 | 2026-11-13 10:27:11 | 27816.00 | 27816.00 | 27719.75 | 27719.75 | 3336 | 112 | 0 | 28200.29 | 111.804 | 112.141 | 93.933 | 0.997 | 1.190 | -1 | 1 | -1 | -1 | -1 | -1 | -1 | L0S1
51144 | 2026-11-13 10:30:54 | 27719.75 | 27866.00 | 27719.75 | 27866.00 | 12239 | 315 | 0 | 28186.35 | 114.264 | 112.483 | 93.999 | 1.016 | 1.216 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51145 | 2026-11-13 10:32:53 | 27866.00 | 27866.00 | 27797.25 | 27797.25 | 6128 | -2 | 0 | 28179.80 | 111.013 | 112.045 | 93.967 | 0.991 | 1.181 | -1 | 1 | -1 | 1 | -1 | 0 | 0 | L0S1
51146 | 2026-11-13 10:33:11 | 27797.25 | 27872.00 | 27797.25 | 27872.00 | 1531 | -63 | 0 | 28178.32 | 108.423 | 111.672 | 93.943 | 0.971 | 1.154 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51147 | 2026-11-13 10:33:45 | 27872.00 | 27872.00 | 27806.25 | 27806.25 | 1632 | 62 | 0 | 28176.66 | 105.375 | 111.213 | 93.908 | 0.948 | 1.122 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51148 | 2026-11-13 10:34:24 | 27806.25 | 27859.75 | 27806.25 | 27859.75 | 2264 | 50 | 0 | 28174.49 | 101.670 | 110.636 | 93.857 | 0.919 | 1.083 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51149 | 2026-11-13 10:37:44 | 27859.75 | 27859.75 | 27725.50 | 27725.50 | 10951 | -339 | 0 | 28162.15 | 103.997 | 110.872 | 93.908 | 0.938 | 1.107 | -1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51150 | 2026-11-13 10:53:37 | 27725.50 | 27883.50 | 27725.50 | 27883.50 | 37855 | 1151 | 0 | 28130.54 | 107.854 | 111.343 | 93.988 | 0.969 | 1.148 | 1 | 1 | 1 | 1 | -1 | 1 | 1 | L1S0
51151 | 2026-11-13 11:07:06 | 27883.50 | 27883.50 | 27710.50 | 27710.50 | 24944 | -488 | 0 | 28109.10 | 112.507 | 111.960 | 94.087 | 1.005 | 1.196 | -1 | 1 | -1 | -1 | -1 | -1 | -1 | L0S1
51152 | 2026-11-13 11:14:18 | 27710.50 | 27850.00 | 27710.50 | 27850.00 | 14309 | -39 | 0 | 28099.07 | 114.435 | 112.235 | 94.143 | 1.020 | 1.216 | -1 | 1 | -1 | -1 | -1 | 1 | 1 | L0S1
51153 | 2026-11-13 11:24:11 | 27850.00 | 27850.00 | 27695.25 | 27695.25 | 16454 | 32 | 0 | 28086.26 | 117.315 | 112.660 | 94.219 | 1.041 | 1.245 | -1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51154 | 2026-11-13 11:37:27 | 27695.25 | 27882.00 | 27695.25 | 27882.00 | 20645 | 239 | 0 | 28074.63 | 122.275 | 113.401 | 94.335 | 1.078 | 1.296 | 1 | 1 | -1 | -1 | -1 | 0 | 0 | L0S1
51155 | 2026-11-13 12:12:16 | 27795.00 | 27951.25 | 27795.00 | 27951.25 | 18851 | 979 | 0 | 28067.91 | 124.701 | 113.830 | 94.412 | 1.096 | 1.321 | 1 | 1 | -1 | 1 | -1 | 0 | 0 | L1S0
51156 | 2026-11-13 12:26:28 | 27951.25 | 27951.25 | 27841.25 | 27841.25 | 16210 | 68 | 0 | 28061.85 | 123.651 | 113.792 | 94.432 | 1.087 | 1.309 | 1 | 1 | 1 | 1 | -1 | -1 | -1 | L1S0
51157 | 2026-11-13 12:39:53 | 27841.25 | 27945.75 | 27841.25 | 27945.75 | 11490 | -324 | 0 | 28058.51 | 122.283 | 113.699 | 94.444 | 1.076 | 1.295 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51158 | 2026-11-13 12:44:03 | 27945.75 | 27945.75 | 27873.25 | 27873.25 | 3305 | 243 | 0 | 28057.49 | 118.727 | 113.287 | 94.417 | 1.048 | 1.257 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51159 | 2026-11-13 13:00:01 | 27873.25 | 27952.50 | 27873.25 | 27952.50 | 11750 | -48 | 0 | 28054.61 | 115.908 | 112.946 | 94.398 | 1.026 | 1.228 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51160 | 2026-11-13 13:06:31 | 27952.50 | 27952.50 | 27857.50 | 27857.50 | 5813 | 41 | 0 | 28052.83 | 114.414 | 112.767 | 94.399 | 1.015 | 1.212 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51161 | 2026-11-13 13:12:27 | 27857.50 | 27914.00 | 27857.50 | 27914.00 | 3951 | -25 | 0 | 28051.68 | 110.278 | 112.204 | 94.351 | 0.983 | 1.169 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51162 | 2026-11-13 13:21:19 | 27914.00 | 27914.00 | 27864.75 | 27864.75 | 6090 | 322 | 0 | 28049.80 | 105.918 | 111.575 | 94.295 | 0.949 | 1.123 | 1 | 1 | 1 | -1 | -1 | 0 | 0 | L1S0
51163 | 2026-11-13 14:00:44 | 27864.75 | 28029.25 | 27864.75 | 28029.25 | 30894 | 192 | 0 | 28045.79 | 110.103 | 112.104 | 94.383 | 0.982 | 1.167 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51164 | 2026-11-13 14:58:56 | 28029.25 | 28029.25 | 27960.75 | 27960.75 | 40965 | -605 | 0 | 28041.70 | 107.131 | 111.668 | 94.350 | 0.959 | 1.135 | 1 | 1 | 1 | 1 | -1 | 0 | 0 | L1S0
51165 | 2026-11-13 15:01:27 | 27960.75 | 28044.25 | 27960.75 | 28044.25 | 2920 | -324 | 0 | 28041.58 | 105.443 | 111.386 | 94.337 | 0.947 | 1.118 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | L1S0
```


## SPEC: every eligible NY PM signal on 2026-10-30, 11-02..05, 11-06, 11-09, 11-10 (code/hf/ko_spec.py; tape chain, 1 lot, in-sample)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261102, 20261103, 20261104, 20261105, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `pasl_56`, known at its `t_close` (known_ts). Eligible = NY PM (sess_id % 10 == 4) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY PM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s120_T60_cd5`: target 60 pt, stop 120 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (16:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 2 eligible NY PM signals listed (the date has 6 base signals in all sessions; the other 4 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | B_heikin (value) | B_hma_turn (value) | B_ma_kama (value) | K3of5 count | ALL | TAKEN
2026-10-30 12:18:32 | 50538 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS state-1 | PASS state-1 | PASS state-1 | 5 | PASS | TAKEN
2026-10-30 13:12:05 | 50541 | E | +1 | +1 | BLOCK state-1 | BLOCK state-1 | BLOCK state-1 | BLOCK state-1 | BLOCK state-1 | 0 | BLOCK | -
```
##### trading date 20261102: 0 eligible NY PM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | B_heikin (value) | B_hma_turn (value) | B_ma_kama (value) | K3of5 count | ALL | TAKEN
```
##### trading date 20261103: 0 eligible NY PM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | B_heikin (value) | B_hma_turn (value) | B_ma_kama (value) | K3of5 count | ALL | TAKEN
```
##### trading date 20261104: 0 eligible NY PM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | B_heikin (value) | B_hma_turn (value) | B_ma_kama (value) | K3of5 count | ALL | TAKEN
```
##### trading date 20261105: 8 eligible NY PM signals listed (the date has 14 base signals in all sessions; the other 6 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | B_heikin (value) | B_hma_turn (value) | B_ma_kama (value) | K3of5 count | ALL | TAKEN
2026-11-05 12:13:03 | 50602 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS state-1 | PASS state-1 | PASS state-1 | 5 | PASS | TAKEN
2026-11-05 12:18:01 | 50604 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS state-1 | BLOCK state+1 | PASS state-1 | 4 | PASS | -
2026-11-05 12:51:20 | 50616 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS state-1 | BLOCK state+1 | PASS state-1 | 4 | PASS | TAKEN
2026-11-05 13:04:00 | 50621 | E | +1 | +1 | BLOCK state-1 | BLOCK state-1 | BLOCK state-1 | BLOCK state-1 | BLOCK state-1 | 0 | BLOCK | -
2026-11-05 13:26:53 | 50626 | E | -1 | -1 | PASS state-1 | BLOCK state+1 | PASS state-1 | BLOCK state+1 | PASS state-1 | 3 | PASS | TAKEN
2026-11-05 14:41:06 | 50646 | E | -1 | -1 | BLOCK state+1 | BLOCK state+1 | PASS state-1 | BLOCK state+1 | PASS state-1 | 2 | BLOCK | -
2026-11-05 15:33:23 | 50648 | E | -1 | -1 | PASS state-1 | BLOCK state+1 | BLOCK state+1 | BLOCK state+1 | PASS state-1 | 2 | BLOCK | -
2026-11-05 15:57:22 | 50649 | E | +1 | +1 | BLOCK state-1 | PASS state+1 | PASS state+1 | PASS state+1 | BLOCK state-1 | 3 | PASS | TAKEN
```
##### trading date 20261106: 3 eligible NY PM signals listed (the date has 25 base signals in all sessions; the other 22 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | B_heikin (value) | B_hma_turn (value) | B_ma_kama (value) | K3of5 count | ALL | TAKEN
2026-11-06 12:38:36 | 50799 | E | -1 | -1 | PASS state-1 | PASS state-1 | BLOCK state+1 | PASS state-1 | PASS state-1 | 4 | PASS | TAKEN
2026-11-06 12:53:29 | 50800 | E | +1 | +1 | BLOCK state-1 | BLOCK state-1 | PASS state+1 | BLOCK state-1 | PASS state+1 | 2 | BLOCK | -
2026-11-06 13:57:27 | 50811 | E | -1 | -1 | BLOCK state+1 | PASS state-1 | PASS state-1 | BLOCK state+1 | BLOCK state+1 | 2 | BLOCK | -
```
##### trading date 20261109: 3 eligible NY PM signals listed (the date has 17 base signals in all sessions; the other 14 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | B_heikin (value) | B_hma_turn (value) | B_ma_kama (value) | K3of5 count | ALL | TAKEN
2026-11-09 12:26:05 | 50919 | E | +1 | +1 | PASS state+1 | PASS state+1 | PASS state+1 | PASS state+1 | PASS state+1 | 5 | PASS | TAKEN
2026-11-09 14:16:32 | 50921 | E | +1 | +1 | PASS state+1 | PASS state+1 | PASS state+1 | PASS state+1 | PASS state+1 | 5 | PASS | -
2026-11-09 14:55:41 | 50924 | E | -1 | -1 | BLOCK state+1 | BLOCK state+1 | BLOCK state+1 | BLOCK state+1 | BLOCK state+1 | 0 | BLOCK | -
```
##### trading date 20261110: 0 eligible NY PM signals listed (the date has 8 base signals in all sessions; the other 8 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | B_heikin (value) | B_hma_turn (value) | B_ma_kama (value) | K3of5 count | ALL | TAKEN
```


## #### TRADE LIST and BAR COUNTS (code/hf/pack_trades_nypm.py; cell e_t60_s120_T60_cd5, row pasl_56; tape chain, 1 lot, IN-SAMPLE dates; entry / exit prices = first tape print at / after the engine fill time, points = engine gross points (entry to exit, trade direction), session 4)

| trading date | bars (all sessions) | bars in book session | base signals (all) | base signals in session | trades taken | note |
|---|---|---|---|---|---|---|
| 20261030 | 69 | 26 | 6 | 2 | 1 |  |
| 20261102 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261103 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261104 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261105 | 103 | 54 | 14 | 8 | 4 |  |
| 20261106 | 160 | 37 | 25 | 3 | 1 |  |
| 20261109 | 98 | 9 | 17 | 3 | 1 |  |
| 20261110 | 68 | 13 | 8 | 0 | 0 |  |

```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
20261030 | 2026-10-30 12:18:32 | -1 | 2026-10-30 12:18:33.892 | 28603.00 | 2026-10-30 12:46:35.139 | 28542.50 | +60.00 | 50538
20261105 | 2026-11-05 12:13:03 | -1 | 2026-11-05 12:13:04.190 | 27062.00 | 2026-11-05 12:35:35.671 | 27000.00 | +60.00 | 50602
20261105 | 2026-11-05 12:51:20 | -1 | 2026-11-05 12:51:21.428 | 26997.25 | 2026-11-05 12:52:32.375 | 26936.75 | +60.00 | 50616
20261105 | 2026-11-05 13:26:53 | -1 | 2026-11-05 13:26:54.926 | 26935.75 | 2026-11-05 13:34:25.943 | 26873.50 | +60.00 | 50626
20261105 | 2026-11-05 15:57:22 | +1 | 2026-11-05 15:57:23.885 | 26760.75 | 2026-11-05 15:59:59.999 | 26742.25 | -15.29 | 50649
20261106 | 2026-11-06 12:38:36 | -1 | 2026-11-06 12:38:37.718 | 27047.00 | 2026-11-06 13:32:52.640 | 27167.00 | -120.29 | 50799
20261109 | 2026-11-09 12:26:05 | +1 | 2026-11-09 12:26:06.885 | 27951.00 | 2026-11-09 13:26:06.935 | 27897.25 | -53.54 | 50919
```

