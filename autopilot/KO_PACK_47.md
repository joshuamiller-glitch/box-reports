# KO_PACK_47: V3N0023 (dol_6000 EXACT-SPLIT, levels_piv_floor_retest_native_12339, filters vr800_1.5, bracket e_t120_s60_T0_cd5) - Asia V3 exact-positive (EX-PACKS, 2026-12-02; research only)

**EXACT ENGINE (V3B03 = TL3_HF_V3B03, 1 lot, book MF1, fee in, 42 months, P0 to 10-30, in-sample; EX-GATE Asia_GATE_V3C_exact.csv):** P0..P4 +37,185 / +23,972 / +19,497 / +14,693 / +1,474; Aug-Oct 2023 +2,371, Jan-Mar 2025 +962; max DD 7,219; worst week 4,514; 42 months +100,044; 559 trades; long share 0.49; all five periods positive True; exact correlation with the baseline mix 0.28.
**Gate (Asia_GATE_PASS_V3.csv):** gate_status PASS, GATE_PASS_FULL = True, GATE_FULL1 = True; volume-clock cell on EXACT-SPLIT run-merged bars (N +-2% held in the gate). BOUNDARY-SENSITIVE: the edge depends on reproducing the builder bar for bar (code below). Rows in this page's vector/signals are local rebuilds (corrected scale, MBO-filled hole days) of the exact-split xR row; tape columns are not shown because the local rows start 2026-08.

## Definitions
Cell: row `dol_6000`, base `LAD_levels_piv_floor_retest_native_12339_both_WITH`, filter set `vr800_1.5`, bracket `e_t120_s60_T0_cd5`. Bar row threshold rule for this row: bar closes at the first CONTRACT whose cumulative dollar value (price x 5.0 per contract) reaches 6000 x 300000 x s_dol(td) (mode 0 with unit = price x 5).

## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR regenerates this)
#### Builder code and rule (EXACT-SPLIT, run-merged prints)
```
# code/ex_rm/split_build.py (verbatim): prints(), k_split(), the row table and build()
def prints(ts, px, sz, side, iid, key, mode):
    n = len(ts); same = np.r_[False, (key[1:] == key[:-1]) & (iid[1:] == iid[:-1]) & (px[1:] == px[:-1]) & (side[1:] == side[:-1])]
    if mode == 'T': same[:] = False
    s = np.flatnonzero(~same); e = np.r_[s[1:], n] - 1
    sz2 = np.add.reduceat(sz.astype(np.int64), s)
    nxt = np.r_[ts[s[1:]], ts[-1]]; lastin = np.r_[(key[s[1:]] != key[s[:-1]]) | (iid[s[1:]] != iid[s[:-1]]), True]
    known = np.where(lastin, ts[e], nxt)
    return ts[s], known, px[s], sz2, side[s], iid[s], key[s], s
@njit(cache=True)
def k_split(t0s, kts, px, sz, side, iid, key, unit, thr, mode, cap):
    nn = len(px); out = np.zeros((cap, NC), np.int64); nb = 0; opn = False; bidx = 0
    o = h = l = c = 0; vol = 0; n = 0; dlt = 0; t0 = 0; cum = 0.0
    for i in range(nn):
        if i > 0 and (key[i] != key[i-1] or iid[i] != iid[i-1]):
            if opn:
                _emit(out, nb, key[i-1], bidx, o, h, l, c, vol, n, dlt, t0, kts[i-1], kts[i-1], iid[i-1], 1); nb += 1
            opn = False; bidx = 0; cum = 0.0
        rem = sz[i]; p = px[i]; s = side[i]; first = True
        while rem > 0:
            if not opn:
                opn = True; o = p; h = p; l = p; vol = 0; n = 0; dlt = 0; t0 = t0s[i]; cum = 0.0
            if mode == 0: need = int(np.ceil((thr[i] - cum) / unit[i] - 1e-9))
            else:
                if s > 0: need = int(np.ceil(thr[i] - cum - 1e-9))
                elif s < 0: need = int(np.ceil(thr[i] + cum - 1e-9))
                else: need = rem + 1
            if need < 1: need = 1
            take = need if rem >= need else rem
            if p > h: h = p
            if p < l: l = p
            c = p; vol += take; n += 1; dlt += s * take
            if mode == 0: cum += unit[i] * take
            else: cum += s * take
            rem -= take
            if take == need:
                _emit(out, nb, key[i], bidx, o, h, l, c, vol, n, dlt, t0, kts[i], kts[i], iid[i], 0); nb += 1; bidx += 1; opn = False; cum = 0.0
    if opn:
        _emit(out, nb, key[nn-1], bidx, o, h, l, c, vol, n, dlt, t0, kts[nn-1], kts[nn-1], iid[nn-1], 1); nb += 1
    return out[:nb]
    t, td, code = r; key = td * 10 + code; ts = t.ts.values; px = t.px.values.astype(np.int64); sz = t.sz.values.astype(np.int64); sd = t.side.values.astype(np.int64); iid = t.iid.values.astype(np.int64)
def build(ym):
    r = BM.month_trades(ym)
    if r is None: return
    t, td, code = r; key = td * 10 + code; ts = t.ts.values; px = t.px.values.astype(np.int64); sz = t.sz.values.astype(np.int64); sd = t.side.values.astype(np.int64); iid = t.iid.values.astype(np.int64)
    sc = BM.scales()
    for conv in CONVS:
        t0s, kts, p2, s2, d2, i2, k2, ix0 = prints(ts, px, sz, sd, iid, key, conv)
        tdp = td[ix0]; ix = np.minimum(np.searchsorted(sc['td'], tdp), len(sc['td']) - 1); codep = code[ix0]
        svol = np.zeros(len(p2))
        for cd in range(6):
            m = codep == cd; svol[m] = sc['sess_vol'][cd][ix[m]]
        for nm, fam, P in ROWS:
            if SEL and nm not in SEL: continue
            unit = np.ones(len(p2)); mode = 0
            if fam == 'vol': thr = P * sc['s_vol'][ix]
            elif fam == 'vsess': thr = np.maximum(svol / P, 1.0)
            elif fam == 'dlt': thr = P * sc['s_vol'][ix]; mode = 1
            else: thr = P * 300000.0 * sc['s_dol'][ix]; unit = p2 * 5.0
            thr = thr * JIT
            o = k_split(t0s, kts, p2, s2, d2, i2, k2, unit, thr, mode, len(p2) + 10)
            df = BM.finish(o, nm)
            if df is None: continue
            d = '%s/x%s%s/%s/' % (OUT, conv, ('' if JIT == 1 else 'j%g' % JIT), nm); os.makedirs(d, exist_ok=True); df.to_parquet(d + ym + '.parquet', compression='zstd', index=False)
    print('built', ym, flush=True)
```
- Rule in words (all from the code above): (1) PRINT = D8 run merge: consecutive records with the same price AND the same aggressor side, no time condition, never across a session (sess_id) or contract change; size summed; the merged print's ts = FIRST record; its KNOWN time = the first record of the NEXT print (last print of a session = its own last record). (2) THRESHOLD per print = max(sess_vol(td, session code) / 50, 1.0) contracts, sess_vol = median of the previous 20 corrected stats_sess volumes of THAT session code (>= 5 positive, else nearest valid, bfill/ffill); N_eff = ceil(threshold - 1e-9) contracts remaining. (3) CROSSING PRINT IS SPLIT: need = ceil(thr - cum); if the print's remaining size >= need, take = need: the bar closes with `take` contracts of this print at THIS print's price (high/low/close include that price, delta += side x take, vol += take, n += 1), the REMAINDER (rem - take) opens the NEXT bar at the SAME price and side (o = h = l = p, delta = side x remainder carried into the next bar) and the loop repeats if the remainder alone crosses again; so every full bar holds exactly N_eff contracts. (4) Known time of a closing bar = the known time of the print that carried the closing contracts (xR: the first record of the next print; xT = raw T records: the record's own ts). (5) Resets: cum, open bar and bidx reset at every session or contract change; the unfinished last bar of the session is emitted with part = 1 (known at its last print, never a signal bar). (6) Scale: thresholds change only at the trading-date roll (18:00 ET), from the corrected tables.

### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row dol_6000, 7555 bars, row first bar 2026-08-02 18:17:37 ET, last bar 2026-11-13 16:59:59 ET; base LAD_levels_piv_floor_retest_native_12339_both_WITH; filter set vr800_1.5; mask 1024)
- last PASS signal bar of this run = 7456 (2026-11-13 00:55:02 ET); base signals in eligible Asia bars 176, pass 155 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell V3N0023: row dol_6000, trigger trig_levels_piv_floor / retest_native / {"M": 10, "tol": 0.5}, filter set vr800_1.5
#### Trigger: trig_levels_piv_floor variant retest_native {"M": 10, "tol": 0.5}; WITH (module side traded as emitted)
- trig_levels_piv_floor.py is a shim to triggers_d/lv_piv_floor.py. Level lines (1-minute line store, raw prices, each value known at the START of the minute, read for a bar at T0 = previous bar's t_close in whole seconds: last minute start <= T0, stale limit 120 s): ['PIV_D_P', 'PIV_D_R1', 'PIV_D_R2', 'PIV_D_R3', 'PIV_D_S1', 'PIV_D_S2', 'PIV_D_S3', 'PIV_W_P', 'PIV_W_R1', 'PIV_W_R2', 'PIV_W_R3', 'PIV_W_S1', 'PIV_W_S2', 'PIV_W_S3', 'CPR_TC', 'CPR_BC']. Every line is tested; the first line in this order with an event is `fired`; a bar with long and short events on different lines is dropped. Code (verbatim):
```
# triggers_d module + lv_base.make + fd_common (verbatim)
"""W-GRIDD family D level trigger: piv_floor. Classic floor pivots P R1-3 S1-3 daily and weekly plus CPR edges (CPR_W width stored as regime tag)."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_base as LB
FAMILY='levels'; NAME='piv_floor'; OWNER='W-GRIDD'; DATA_NEED='none (prior RTH day / prior week H L C from own bars)'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID=LB.make_grid(); GRID_AXES=LB.GRID_AXES
LINES=['PIV_D_P','PIV_D_R1','PIV_D_R2','PIV_D_R3','PIV_D_S1','PIV_D_S2','PIV_D_S3','PIV_W_P','PIV_W_R1','PIV_W_R2','PIV_W_R3','PIV_W_S1','PIV_W_S2','PIV_W_S3','CPR_TC','CPR_BC']
signal_fn,state_fn=LB.make(LINES)

def make(line_names, extra=None, leg_lines=None):
    """line_names: list of line store names (raw-price minute arrays, see fd_levels / fd_zones / fd_profile) or callables f(b)->list of arrays."""
    def levels(b):
        out=[]
        for nm in line_names:
            if callable(nm): out+=nm(b)
            elif FC.have(nm): out.append(FC.line_at(b,nm))
        return out
    def _ev(bars,params):
        b=iface.as_arrays(bars)
        var=params['variant']; nat=var.endswith('_native'); base=var.replace('_native','')
        u=FC.unit(b) if nat else np.full(len(b['c']),U0)
        n=len(b['c']); LG=np.zeros(n,bool); SH=np.zeros(n,bool); FIRED=np.full(n,np.nan)
        for L in levels(b):
            lg,sh=FC.level_events(b,L,u,base,params); m=(lg|sh)&np.isnan(FIRED); FIRED[m]=L[m]; LG|=lg; SH|=sh
        b['_fired']=FIRED
        if leg_lines:
            A=FC.line_at(b,leg_lines[0]); Bv=FC.line_at(b,leg_lines[1]); b['_leg']=np.abs(A-Bv)/leg_lines[2]
        return b,LG,SH
    def signal_fn(bars,params):
        b,LG,SH=_ev(bars,params); return FC.events_to_frame(b,LG,SH,fired=b.get('_fired'),leg=b.get('_leg'))
    def state_fn(bars,params):
        b,LG,SH=_ev(bars,params); s=np.zeros(len(LG),np.int8); ev=np.where(LG&~SH,1,np.where(SH&~LG,-1,0)); 
        import pandas as pd
        x=pd.Series(np.where(ev!=0,ev,np.nan)).ffill().fillna(0).values; return x.astype(np.int8)
    return signal_fn,state_fn
def decision_s(b):
    """T0 per bar in whole seconds (int64); -1 for bar 0 without t_open."""
    tc=np.asarray(b['t_close'],dtype=np.int64)//10**9
    pc=np.r_[-1,tc[:-1]]
    if 't_open' in b and b['t_open'] is not None:
        to=np.asarray(b['t_open'],dtype=np.int64)//10**9; t0=np.maximum(pc,to)
        t0=np.minimum(t0,tc)       # never later than the bar's own close
    else: t0=pc
    return t0
def line_index(b,maxstale=120):
    """minute-grid index i of the last minute START <= decision time T0 (the line entry at i uses minutes < i only), ok mask."""
    t0=decision_s(b); ts=nq_ts()
    i=np.searchsorted(ts,t0,'right')-1; ok=(i>=0)&(t0>=0)
    i=np.clip(i,0,len(ts)-1); ok&=(t0-ts[i])<=maxstale; return i,ok
def line_at(b,name,maxstale=120):
    """raw-price line value at each bar's decision time (NaN when unavailable)."""
    i,ok=line_index(b,maxstale); a=line(name)
    return np.where(ok,np.asarray(a)[i],np.nan).astype(np.float64)
def unit(b,n=100):
    """bar-native measuring stick: trailing (past-only) median bar range in points, floor 0.5 pt"""
    k=('U',n,len(b['h']),int(b['t_close'][0]),int(b['t_close'][-1]),float(np.sum(b['h'][:64]-b['l'][:64])))
    def f():
        import pandas as pd
        r=pd.Series(b['h']-b['l']); u=r.rolling(n,min_periods=20).median().shift(1).values
        return np.where(np.isfinite(u),np.maximum(u,0.5),np.nan)
    return _load(k,f)
def edge(m):
    m=np.asarray(m,bool).copy(); e=m.copy(); e[1:]&=~m[:-1]; e[0]=False; return e
def shift(x,k,fill=np.nan):
    """x[j-k] aligned to j"""
    y=np.full(len(x),fill,dtype=x.dtype if x.dtype!=bool else bool)
    if k==0: return x.copy()
    y[k:]=x[:-k]; return y
def level_events(b,L,u,variant,p):
    """L = float array (level at each bar's decision time, NaN none). Returns (long_mask,short_mask) of EVENT bars (edge)."""
    o,h,l,c=b['o'],b['h'],b['l'],b['c']; ok=np.isfinite(L)&np.isfinite(u); Ls=np.where(ok,L,0.0)
    pc=shift(c,1,np.nan)
    if variant=='break':
        k=p.get('k',0.0)*u; N=int(p.get('n',1))
        up=(c>Ls+k)&ok; dn=(c<Ls-k)&ok
        lu=up.copy(); ld=dn.copy()
        for m in range(1,N):
            lu&=shift(c,m,np.nan)>Ls+k; ld&=shift(c,m,np.nan)<Ls-k
        fu=shift(c,N,np.nan)<=Ls+k; fd=shift(c,N,np.nan)>=Ls-k   # fresh: the bar before the hold sequence was not beyond
        return edge(lu&fu&np.isfinite(shift(c,N,np.nan))),edge(ld&fd&np.isfinite(shift(c,N,np.nan)))
    tol=p.get('tol',0.0)*u
    if variant=='reject':
        body=p.get('conf','close')=='body'
        sh=(pc<Ls)&(h>=Ls-tol)&(c<Ls)&ok; lg=(pc>Ls)&(l<=Ls+tol)&(c>Ls)&ok
        if body: sh&=c<o; lg&=c>o
        return edge(lg),edge(sh)
    M=int(p.get('M',3)); k=p.get('k',0.0)*u
    up=(c>Ls+k)&ok; dn=(c<Ls-k)&ok
    if variant=='retest':
        ru=roll_any(edge(up),M); rd=roll_any(edge(dn),M)
        lg=ru&(l<=Ls+tol)&(c>Ls)&(c>=o)&ok; sh=rd&(h>=Ls-tol)&(c<Ls)&(c<=o)&ok
        return edge(lg),edge(sh)
    if variant=='false_break':
        ru=roll_any(up,M); rd=roll_any(dn,M)
        sh=ru&(c<Ls)&ok; lg=rd&(c>Ls)&ok          # failed upside break -> short ; failed downside break -> long
        return edge(lg),edge(sh)
    raise ValueError(variant)
U0=5.0
```
- Event `reject` (tol 0.5, conf None, u = median(h-l) previous 100 bars (bar-native), touch tolerance tol*u): SHORT when previous close < L, high >= L - tol*u, close < L (and close < open if conf = body); LONG when previous close > L, low <= L + tol*u, close > L (and close > open if body); edge; fade of the level.
#### Filters of this cell (every B state module verbatim, with its defaults)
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2026-08-02 18:17:37 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (0,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 0 (Asia, 18:00-02:00 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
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
# session end used for the 'flat at 02:00 ET' exit: gcore2.py sess_end_fast and _TH (verbatim) ; hf_core.py walk_multi time-exit branch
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
- Flat at 02:00 ET: end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 10. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | PIV_D_P | PIV_D_R1 | PIV_D_R2 | PIV_D_R3 | PIV_D_S1 | PIV_D_S2 | PIV_D_S3 | PIV_W_P | PIV_W_R1 | PIV_W_R2 | PIV_W_R3 | PIV_W_S1 | PIV_W_S2 | PIV_W_S3 | CPR_TC | CPR_BC | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
7397 | 2026-11-12 10:16:09 | 28250.75 | 28296.75 | 28231.25 | 28273.25 | 7788 | 162 | 0 | 28228.29 | 81.189 | 73.288 | 70.060 | 1.108 | 1.159 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7398 | 2026-11-12 10:20:36 | 28273.25 | 28331.75 | 28251.00 | 28267.75 | 7780 | -84 | 0 | 28229.56 | 81.158 | 73.362 | 70.073 | 1.106 | 1.158 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7399 | 2026-11-12 10:25:48 | 28267.75 | 28349.75 | 28257.50 | 28319.50 | 7777 | 311 | 0 | 28231.34 | 81.950 | 73.551 | 70.101 | 1.114 | 1.169 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7400 | 2026-11-12 10:30:39 | 28319.25 | 28325.00 | 28264.50 | 28283.50 | 7778 | -48 | 0 | 28232.65 | 80.418 | 73.421 | 70.089 | 1.095 | 1.147 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7401 | 2026-11-12 10:34:52 | 28283.25 | 28305.75 | 28244.00 | 28254.75 | 7786 | -324 | 0 | 28233.41 | 79.085 | 73.304 | 70.079 | 1.079 | 1.129 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7402 | 2026-11-12 10:39:28 | 28254.75 | 28336.00 | 28253.50 | 28335.25 | 7778 | 264 | 0 | 28234.98 | 79.329 | 73.396 | 70.094 | 1.081 | 1.132 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7403 | 2026-11-12 10:45:03 | 28335.50 | 28379.75 | 28315.00 | 28359.75 | 7764 | 322 | 0 | 28237.38 | 78.287 | 73.309 | 70.088 | 1.068 | 1.117 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7404 | 2026-11-12 10:51:12 | 28359.75 | 28369.00 | 28313.00 | 28351.25 | 7765 | 35 | 0 | 28239.53 | 76.695 | 73.136 | 70.070 | 1.049 | 1.095 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7405 | 2026-11-12 10:54:54 | 28351.25 | 28447.00 | 28349.25 | 28445.25 | 7748 | 742 | 0 | 28242.97 | 78.199 | 73.382 | 70.104 | 1.066 | 1.115 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7406 | 2026-11-12 10:58:32 | 28445.25 | 28521.00 | 28436.25 | 28519.75 | 7731 | 243 | 0 | 28247.77 | 78.667 | 73.496 | 70.123 | 1.070 | 1.122 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7407 | 2026-11-12 11:01:50 | 28520.00 | 28542.00 | 28489.00 | 28494.00 | 7717 | -103 | 0 | 28252.69 | 76.834 | 73.291 | 70.101 | 1.048 | 1.096 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7408 | 2026-11-12 11:06:17 | 28494.25 | 28515.25 | 28461.00 | 28508.00 | 7727 | -3 | 0 | 28257.18 | 75.221 | 73.101 | 70.082 | 1.029 | 1.073 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | PIV_D_P | 1 | 0 | 1 | 1 | L1S1
7409 | 2026-11-12 11:09:57 | 28508.00 | 28609.00 | 28508.00 | 28601.50 | 7705 | 385 | 0 | 28262.92 | 77.062 | 73.380 | 70.120 | 1.050 | 1.099 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7410 | 2026-11-12 11:13:41 | 28601.50 | 28629.75 | 28580.00 | 28598.25 | 7694 | -46 | 0 | 28268.97 | 75.111 | 73.143 | 70.095 | 1.027 | 1.072 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7411 | 2026-11-12 11:19:00 | 28597.75 | 28636.50 | 28571.25 | 28628.75 | 7695 | 285 | 0 | 28274.98 | 74.407 | 73.064 | 70.089 | 1.018 | 1.062 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7412 | 2026-11-12 11:24:28 | 28628.75 | 28652.25 | 28602.50 | 28609.75 | 7688 | -194 | 0 | 28280.94 | 72.646 | 72.831 | 70.063 | 0.997 | 1.037 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7413 | 2026-11-12 11:28:31 | 28610.25 | 28618.00 | 28541.50 | 28575.25 | 7703 | -369 | 0 | 28285.97 | 72.921 | 72.868 | 70.071 | 1.001 | 1.041 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | PIV_W_R3 | 0 | 1 | -1 | -1 | L1S1
7414 | 2026-11-12 11:33:25 | 28575.75 | 28592.25 | 28496.50 | 28497.75 | 7708 | -474 | 0 | 28290.02 | 74.552 | 73.097 | 70.103 | 1.020 | 1.063 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7415 | 2026-11-12 11:39:50 | 28497.50 | 28550.50 | 28492.25 | 28519.50 | 7715 | 151 | 0 | 28293.80 | 73.387 | 72.948 | 70.089 | 1.006 | 1.047 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | CPR_TC | 1 | 0 | 1 | 1 | L1S1
7416 | 2026-11-12 11:45:27 | 28519.75 | 28529.50 | 28456.50 | 28461.50 | 7727 | -467 | 0 | 28296.85 | 73.360 | 72.949 | 70.092 | 1.006 | 1.047 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7417 | 2026-11-12 11:51:45 | 28461.25 | 28539.00 | 28452.00 | 28537.00 | 7724 | 404 | 0 | 28300.23 | 74.334 | 73.089 | 70.113 | 1.017 | 1.060 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7418 | 2026-11-12 11:59:59 | 28537.50 | 28552.50 | 28515.25 | 28529.75 | 7413 | -121 | 1 | 28303.72 | 71.685 | 72.731 | 70.072 | 0.986 | 1.023 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7419 | 2026-11-12 12:08:14 | 28530.00 | 28544.50 | 28476.00 | 28494.00 | 7719 | -231 | 0 | 28306.82 | 71.458 | 72.689 | 70.070 | 0.983 | 1.020 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7420 | 2026-11-12 12:18:08 | 28494.50 | 28517.50 | 28455.75 | 28455.75 | 7726 | -374 | 0 | 28309.39 | 70.764 | 72.579 | 70.060 | 0.975 | 1.010 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | CPR_TC | 0 | 1 | -1 | -1 | L1S1
7421 | 2026-11-12 12:27:13 | 28455.75 | 28491.00 | 28433.50 | 28484.75 | 7734 | 88 | 0 | 28311.79 | 69.817 | 72.428 | 70.044 | 0.964 | 0.997 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | CPR_TC | 1 | 0 | 1 | 1 | L1S1
7422 | 2026-11-12 12:38:29 | 28485.50 | 28521.25 | 28453.75 | 28510.50 | 7725 | -89 | 0 | 28314.50 | 69.651 | 72.379 | 70.041 | 0.962 | 0.994 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | PIV_D_P | 1 | 0 | 1 | 1 | L1S1
7423 | 2026-11-12 12:50:25 | 28511.00 | 28561.50 | 28506.25 | 28560.00 | 7713 | 361 | 0 | 28317.80 | 68.623 | 72.208 | 70.023 | 0.950 | 0.980 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7424 | 2026-11-12 12:58:41 | 28560.00 | 28575.00 | 28508.25 | 28508.25 | 7711 | -375 | 0 | 28320.84 | 68.489 | 72.153 | 70.018 | 0.949 | 0.978 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7425 | 2026-11-12 13:07:20 | 28508.00 | 28521.75 | 28463.25 | 28468.75 | 7724 | -154 | 0 | 28323.15 | 67.775 | 72.017 | 70.004 | 0.941 | 0.968 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | CPR_TC | 0 | 1 | -1 | -1 | L1S1
7426 | 2026-11-12 13:19:04 | 28468.50 | 28505.50 | 28448.50 | 28498.25 | 7730 | -80 | 0 | 28325.40 | 67.006 | 71.867 | 69.988 | 0.932 | 0.957 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | PIV_D_P | 1 | 0 | 1 | 1 | L1S1
7427 | 2026-11-12 13:33:48 | 28498.25 | 28513.00 | 28472.75 | 28513.00 | 7725 | -33 | 0 | 28327.79 | 65.095 | 71.550 | 69.951 | 0.910 | 0.931 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7428 | 2026-11-12 13:46:33 | 28513.00 | 28527.50 | 28440.75 | 28449.75 | 7726 | -66 | 0 | 28329.75 | 66.641 | 71.702 | 69.972 | 0.929 | 0.952 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | PIV_D_P | 0 | 1 | -1 | -1 | L1S1
7429 | 2026-11-12 13:53:09 | 28450.75 | 28454.25 | 28375.50 | 28393.00 | 7746 | 98 | 0 | 28330.79 | 67.506 | 71.773 | 69.983 | 0.941 | 0.965 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7430 | 2026-11-12 14:00:42 | 28392.75 | 28448.50 | 28383.75 | 28405.50 | 7744 | -150 | 0 | 28331.87 | 67.309 | 71.703 | 69.976 | 0.939 | 0.962 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7431 | 2026-11-12 14:06:21 | 28405.75 | 28436.00 | 28373.75 | 28431.75 | 7751 | 3 | 0 | 28332.94 | 66.948 | 71.608 | 69.966 | 0.935 | 0.957 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7432 | 2026-11-12 14:20:06 | 28431.50 | 28457.00 | 28408.50 | 28436.50 | 7740 | 248 | 0 | 28334.24 | 65.630 | 71.377 | 69.940 | 0.919 | 0.938 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7433 | 2026-11-12 14:31:51 | 28436.25 | 28466.50 | 28378.00 | 28385.00 | 7744 | 236 | 0 | 28335.20 | 67.264 | 71.548 | 69.963 | 0.940 | 0.961 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | PIV_D_P | 0 | 1 | -1 | -1 | L1S1
7434 | 2026-11-12 14:42:19 | 28385.00 | 28404.50 | 28346.25 | 28362.00 | 7757 | -335 | 0 | 28335.65 | 66.620 | 71.415 | 69.948 | 0.933 | 0.952 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7435 | 2026-11-12 14:55:35 | 28362.00 | 28400.00 | 28361.75 | 28383.00 | 7755 | -33 | 0 | 28336.22 | 64.594 | 71.084 | 69.909 | 0.909 | 0.924 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7436 | 2026-11-12 15:07:46 | 28383.00 | 28401.25 | 28340.25 | 28349.50 | 7760 | -514 | 0 | 28336.56 | 64.337 | 70.983 | 69.897 | 0.906 | 0.920 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7437 | 2026-11-12 15:17:05 | 28349.75 | 28378.75 | 28322.25 | 28323.50 | 7764 | -680 | 0 | 28336.62 | 63.777 | 70.838 | 69.881 | 0.900 | 0.913 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7438 | 2026-11-12 15:26:35 | 28323.25 | 28392.00 | 28311.50 | 28376.25 | 7761 | -325 | 0 | 28336.90 | 64.972 | 70.935 | 69.894 | 0.916 | 0.930 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7439 | 2026-11-12 15:33:54 | 28376.75 | 28376.75 | 28302.00 | 28314.75 | 7768 | -656 | 0 | 28336.83 | 65.670 | 70.973 | 69.900 | 0.925 | 0.939 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7440 | 2026-11-12 15:45:07 | 28314.00 | 28367.00 | 28306.75 | 28345.25 | 7767 | -257 | 0 | 28336.86 | 65.283 | 70.866 | 69.888 | 0.921 | 0.934 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7441 | 2026-11-12 15:53:44 | 28345.25 | 28377.75 | 28341.00 | 28354.00 | 7761 | -235 | 0 | 28337.10 | 63.245 | 70.524 | 69.847 | 0.897 | 0.905 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7442 | 2026-11-12 15:58:31 | 28354.25 | 28385.75 | 28336.50 | 28384.00 | 7761 | 143 | 0 | 28337.47 | 62.245 | 70.312 | 69.821 | 0.885 | 0.891 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7443 | 2026-11-12 15:59:56 | 28384.00 | 28396.00 | 28373.25 | 28383.00 | 7754 | -196 | 0 | 28337.99 | 59.424 | 69.836 | 69.762 | 0.851 | 0.852 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7444 | 2026-11-12 15:59:59 | 28383.25 | 28391.50 | 28379.25 | 28387.75 | 2437 | -101 | 1 | 28338.16 | 56.055 | 69.260 | 69.690 | 0.809 | 0.804 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7445 | 2026-11-12 16:05:33 | 28387.50 | 28432.25 | 28375.25 | 28419.50 | 7751 | -47 | 0 | 28338.95 | 56.122 | 69.138 | 69.674 | 0.812 | 0.805 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7446 | 2026-11-12 16:35:37 | 28418.00 | 28456.00 | 28384.00 | 28448.25 | 7743 | 247 | 0 | 28339.94 | 57.256 | 69.166 | 69.677 | 0.828 | 0.822 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7447 | 2026-11-12 16:59:59 | 28448.25 | 28450.00 | 28395.75 | 28401.50 | 2992 | -206 | 1 | 28340.26 | 57.041 | 69.017 | 69.658 | 0.826 | 0.819 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | . | 0 | 0 | 0 | 0 | L1S1
7448 | 2026-11-12 18:41:17 | 28399.25 | 28555.00 | 28393.50 | 28554.75 | 7528 | 760 | 0 | 28501.08 | 64.503 | 69.942 | 69.773 | 0.922 | 0.924 | 28460.00 | 28721.00 | 28958.00 | 29219.00 | 28223.00 | 27962.00 | 27725.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28472.00 | 28448.00 | CPR_BC | 1 | 0 | 1 | 1 | L1S1
7449 | 2026-11-12 19:05:58 | 28553.75 | 28607.75 | 28512.50 | 28580.50 | 7510 | 66 | 0 | 28533.96 | 66.699 | 70.195 | 69.804 | 0.950 | 0.956 | 28361.50 | 28678.50 | 28969.25 | 29286.25 | 28070.75 | 27753.75 | 27463.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28374.62 | 28348.38 | . | 0 | 0 | 0 | 0 | L1S1
7450 | 2026-11-12 19:47:29 | 28580.50 | 28593.00 | 28453.00 | 28480.00 | 7519 | -525 | 0 | 28525.53 | 71.935 | 70.893 | 69.892 | 1.015 | 1.029 | 28361.50 | 28678.50 | 28969.25 | 29286.25 | 28070.75 | 27753.75 | 27463.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28374.62 | 28348.38 | . | 0 | 0 | 0 | 0 | L1S1
7451 | 2026-11-12 20:27:54 | 28481.00 | 28572.00 | 28446.25 | 28543.50 | 7525 | 317 | 0 | 28524.29 | 75.779 | 71.442 | 69.962 | 1.061 | 1.083 | 28361.50 | 28678.50 | 28969.25 | 29286.25 | 28070.75 | 27753.75 | 27463.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28374.62 | 28348.38 | . | 0 | 0 | 0 | 0 | L1S1
7452 | 2026-11-12 21:19:38 | 28543.50 | 28582.25 | 28501.25 | 28518.50 | 7512 | -148 | 0 | 28526.23 | 76.152 | 71.537 | 69.976 | 1.065 | 1.088 | 28361.50 | 28678.50 | 28969.25 | 29286.25 | 28070.75 | 27753.75 | 27463.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28374.62 | 28348.38 | . | 0 | 0 | 0 | 0 | L1S1
7453 | 2026-11-12 22:18:11 | 28518.50 | 28548.00 | 28433.00 | 28437.25 | 7527 | -221 | 0 | 28517.31 | 78.927 | 71.972 | 70.032 | 1.097 | 1.127 | 28361.50 | 28678.50 | 28969.25 | 29286.25 | 28070.75 | 27753.75 | 27463.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28374.62 | 28348.38 | . | 0 | 0 | 0 | 0 | L1S1
7454 | 2026-11-12 23:03:07 | 28437.25 | 28455.25 | 28315.25 | 28331.25 | 7554 | -568 | 0 | 28495.79 | 83.289 | 72.652 | 70.120 | 1.146 | 1.188 | 28361.50 | 28678.50 | 28969.25 | 29286.25 | 28070.75 | 27753.75 | 27463.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28374.62 | 28348.38 | CPR_BC | 0 | 1 | -1 | -1 | L1S1
7455 | 2026-11-13 00:00:40 | 28331.25 | 28399.50 | 28327.50 | 28356.75 | 7562 | 238 | 0 | 28478.90 | 82.483 | 72.646 | 70.122 | 1.135 | 1.176 | 28361.50 | 28678.50 | 28969.25 | 29286.25 | 28070.75 | 27753.75 | 27463.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28374.62 | 28348.38 | CPR_BC | 1 | 0 | 1 | 1 | L1S1
7456 | 2026-11-13 00:55:02 | 28356.75 | 28383.25 | 28277.25 | 28278.50 | 7571 | -1185 | 0 | 28460.38 | 84.162 | 72.979 | 70.167 | 1.153 | 1.199 | 28361.50 | 28678.50 | 28969.25 | 29286.25 | 28070.75 | 27753.75 | 27463.00 | 26966.33 | 27566.17 | 28024.83 | 28624.67 | 26507.67 | 25907.83 | 25449.17 | 28374.62 | 28348.38 | PIV_D_P | 0 | 1 | -1 | -1 | L1S1
```



## SPEC 1732Z (V3N0023; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10 (NT8 tick files), EXACT-SPLIT run-merged rows.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `dol_6000`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s60_T0_cd5`: target 120 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 8 eligible Asia signals listed (the date has 39 base signals in all sessions; the other 31 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1.5 (value) | ALL | TAKEN
2026-11-05 19:07:41 | 6976 | E | +1 | +1 | BLOCK vr1.971 | BLOCK | -
2026-11-05 20:19:57 | 6980 | E | +1 | +1 | BLOCK vr2.067 | BLOCK | -
2026-11-05 20:46:47 | 6981 | E | -1 | -1 | BLOCK vr2.059 | BLOCK | -
2026-11-05 21:11:30 | 6982 | E | +1 | +1 | BLOCK vr2.090 | BLOCK | -
2026-11-05 21:36:03 | 6983 | E | +1 | +1 | BLOCK vr2.076 | BLOCK | -
2026-11-05 23:31:03 | 6986 | E | +1 | +1 | BLOCK vr2.002 | BLOCK | -
2026-11-06 00:26:04 | 6987 | E | -1 | -1 | BLOCK vr2.000 | BLOCK | -
2026-11-06 01:15:55 | 6988 | E | -1 | -1 | BLOCK vr1.992 | BLOCK | -
```
##### trading date 20261110: 4 eligible Asia signals listed (the date has 34 base signals in all sessions; the other 30 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1.5 (value) | ALL | TAKEN
2026-11-09 20:00:41 | 7187 | E | -1 | -1 | PASS vr0.802 | PASS | TAKEN
2026-11-09 21:24:00 | 7189 | E | +1 | +1 | PASS vr0.874 | PASS | -
2026-11-09 22:38:49 | 7190 | E | -1 | -1 | PASS vr0.932 | PASS | -
2026-11-10 00:42:16 | 7192 | E | +1 | +1 | PASS vr0.994 | PASS | -
```

