# BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_top (top-level files, fenced)
## CASES.csv
```
case,why,book,sig_s,utc,nan_inputs
c01_NYOFI,NY-OFI,NY-OFI,1782920150,2026-07-01T15:35:50,1
c02_NYOFI,NY-OFI,NY-OFI,1790948050,2026-10-02T13:34:10,1
c03_NYOFI,NY-OFI,NY-OFI,1778247219,2026-05-08T13:33:39,1
c04_NYOFI,NY-OFI,NY-OFI,1782135777,2026-06-22T13:42:57,4
c05_NYOFI,NY-OFI,NY-OFI,1787582805,2026-08-24T14:46:45,1
c06_NYEMA,NY-EMA,NY-EMA,1780407313,2026-06-02T13:35:13,0
c07_NYEMA,NY-EMA,NY-EMA,1778679303,2026-05-13T13:35:03,0
c08_NYEMA,NY-EMA,NY-EMA,1778506232,2026-05-11T13:30:32,3
c09_NYEMA,NY-EMA,NY-EMA,1782480782,2026-06-26T13:33:02,0
c10_NYEMA,NY-EMA,NY-EMA,1781792445,2026-06-18T14:20:45,0
c11_KONK2,KO-NK2,KO-NK2,1793024041,2026-10-26T14:14:01,3
c12_KONK2,KO-NK2,KO-NK2,1790690041,2026-09-29T13:54:01,0
c13_KONK2,KO-NK2,KO-NK2,1779198361,2026-05-19T13:46:01,0
c14_KONK2,KO-NK2,KO-NK2,1784296441,2026-07-17T13:54:01,0
c15_KONK2,KO-NK2,KO-NK2,1789655161,2026-09-17T14:26:01,0
c16_konma04,konma04,konma04,1785509731,2026-07-31T14:55:31,0
c17_konma04,konma04,konma04,1781275981,2026-06-12T14:53:01,0
c18_konma04,konma04,konma04,1783345861,2026-07-06T13:51:01,3
c19_konma04,konma04,konma04,1788358501,2026-09-02T14:15:01,0
c20_konma04,konma04,konma04,1779206131,2026-05-19T15:55:31,0
c21_konmc01,konmc01,konmc01,1787932136,2026-08-28T15:48:56,0
c22_konmc01,konmc01,konmc01,1781275882,2026-06-12T14:51:22,0
c23_konmc01,konmc01,konmc01,1793281961,2026-10-29T13:52:41,0
c24_konmc01,konmc01,konmc01,1779283806,2026-05-20T13:30:06,0
c25_konmc01,konmc01,konmc01,1782483650,2026-06-26T14:20:50,0
c26_NYEMA,DESKSTATE,NY-EMA,1789740226,2026-09-18T14:03:46,0
c27_NYOFI,DESKSTATE,NY-OFI,1793201955,2026-10-28T15:39:15,1
c28_konma04,DESKSTATE,konma04,1779980431,2026-05-28T15:00:31,0
c29_konmc01,MINBOUND,konmc01,1792769100,2026-10-23T15:25:00,0
c30_NYEMA,MINBOUND,NY-EMA,1780322700,2026-06-01T14:05:00,3
c31_NYEMA,QUIET,NY-EMA,1781621603,2026-06-16T14:53:23,0
c32_konma04,QUIET,konma04,1781623111,2026-06-16T15:18:31,2
c33_konma04,LATEOPEN,konma04,1778169481,2026-05-07T15:58:01,0
c34_konma04,LATEOPEN,konma04,1781279821,2026-06-12T15:57:01,0
c35_konmc01,WARMING,konmc01,1792074643,2026-10-15T14:30:43,0
c36_NYEMA,WARMING,NY-EMA,1789997437,2026-09-21T13:30:37,3
c37_konma04,TARGET,konma04,1781880991,2026-06-19T14:56:31,0
c38_konma04,TARGET,konma04,1784644051,2026-07-21T14:27:31,0
```
## README.md
```
# NYAM_ENTRY_PARITY_EXNYPM_v2 (EX-NYPM; parity folder for the 77 inputs of bundle_entry_NYAM_v1r; 38 real NY AM entries of May-Oct 2026, 5 books; research only)
Cases (CASES.csv): c01-c25 = five random entries of each book (NY-OFI, NY-EMA, KO-NK2, konma04, konmc01); c26-c28 desk state (>= 2 trades and >= 1 stop earlier the same day); c29-c30 signal on a minute boundary (sig second % 60 == 0); c31-c32 quiet tape (lowest tape300_vol); c33-c34 late open entries (S3_sess_min highest); c35-c36 trail warming (agree_n <= 1); c37-c38 books with a target. Roll days excluded. Each case folder: inputs_at_entry_77.csv (one row: book, entry_ns, sig_ns, the 77 inputs in manifest order, 17 significant digits, empty = NaN), entry.json (ids, raw_files list, input_sources map), and the raw files:
- nq_seconds_sig-3700_to_sig.csv: per-second NQ arrays (mid, buy_vol, sell_vol, trd_vol, vol_ge20, vol_ge5, n_prints, swp_n_buy, swp_n_sell), the book (B1 A1 B5 A5 B10 A10 bid_px ask_px rowlag stateage; derived 10-level snapshots on the replica grid, not the raw exchange feed) and the cross series (lp_nq / lp_es / lp_rty log prices, C1_ / C2_ running sums), sec_label = the second ending at that label; the inputs read the row labelled sig_s - 1 (time convention: recipe risk 9).
- nq_prints_1800s_before_sig.csv: NQ trade prints with ts in [sig_ns - 1800 s, sig_ns) (ts ns, sz, side 66 = buyer aggressor, 83 = seller): S6-S9.
- feed_levels_rows_at_or_before_sig-1.csv, feed_range_rows_at_or_before_sig-1.csv: last 3 rows of each feed, the LAST row is the one used (lv_d_*, rg_*).
- nq_1m_bars_sig-9000s_to_sig.csv: NQ 1-minute bars (sec, open, high, low, close, volume) for S1_er20 and S2_range2R.
- mid_minute_bars_since_last_reset.csv: 1-minute bars built from the per-second mid since the last gap of 3 h or more (input to the four trail sizes, agree_n, avg_*, atr_rel, mv_sp*, with_trail_*, dist_*, flip_*).
- desk_state_trades_same_day.csv: every bare-replay NY AM trade of the same trading day (book, entry_ns, sig_ns, side, exit_second, exit class, bare R, exit_ns): DS_*.
Arithmetic: recipe page NYAM_ENTRY_RECIPE_EXNYPM_v1.md (code: code/entry_table.py, code/trail_rule_ref_v2.py). Values are the pack's training inputs computed on the box files (quote-mid bars, per-second tables); a live chart will differ at tick level (recipe risks 8, 9b).
```
## trail_rule_ref_v2.py
```
#!/usr/bin/env python3
"""TRAIL RULE reference v2 (bar size is a parameter; 1708Z: rule baseline = 3-minute bars). TRAIL RULE reference (EX-GATE, 15 Dec 2026). Standard library only. ONE stated setting: Supertrend ATR period 70, multiplier 1.5, 1-minute bars; plus a 200-bar simple average of closes.
See autopilot/TRAIL_RULE_RECIPE_EXGATE_v1.md for the recipe. Bars are built from per-second mid prices (O first, H max, L min, C last valid mid inside the UTC clock minute).
Everything is decided from COMPLETED bars: at second t only bars with minute start < floor(t/60)*60 exist."""
import math
ATR_N=70; MULT=1.5; SMA_N=200; RESET_GAP_S=3*3600
class Trail:
    def __init__(s,atr_n=ATR_N,mult=MULT,sma_n=SMA_N,bar_s=60):
        s.n=atr_n; s.m=mult; s.k=sma_n; s.bar_s=bar_s; s.reset()
    def reset(s):
        s.nb=0; s.prev_c=None; s.last_end=None; s.trs=[]; s.atr=None; s.fu=None; s.fl=None; s.trend=0; s.flip_end=None; s.closes=[]; s.csum=0.0; s.line=None; s.sma=None
    def update(s,minute_start,o,h,l,c):
        """feed one COMPLETED bar of s.bar_s seconds; minute_start = bar start in epoch seconds (UTC, multiple of bar_s)."""
        if s.last_end is not None and minute_start-s.last_end>=RESET_GAP_S: s.reset()   # weekend / holiday break: full restart, warm-up again
        end=minute_start+s.bar_s; s.last_end=end; s.nb+=1
        tr=(h-l) if s.prev_c is None else max(h-l,abs(h-s.prev_c),abs(l-s.prev_c)); s.prev_c_old=s.prev_c; s.prev_c=c
        # 200-bar simple average of closes (None until 200 bars)
        s.closes.append(c); s.csum+=c
        if len(s.closes)>s.k: s.csum-=s.closes.pop(0)
        s.sma=(s.csum/s.k) if len(s.closes)==s.k else None
        # Wilder ATR: seed = simple mean of the first n true ranges, then atr=(atr*(n-1)+tr)/n
        if s.atr is None:
            s.trs.append(tr)
            if len(s.trs)<s.n: s.line=None; return
            s.atr=sum(s.trs)/s.n; s.trs=None
            hl2=(h+l)/2.0; s.fu=hl2+s.m*s.atr; s.fl=hl2-s.m*s.atr; s.trend=1 if c>=hl2 else -1; s.flip_end=end   # first state: warm-up bar n
        else:
            s.atr=(s.atr*(s.n-1)+tr)/s.n; hl2=(h+l)/2.0; bu=hl2+s.m*s.atr; bl=hl2-s.m*s.atr
            pc=s.prev_c_old; fu=bu if (bu<s.fu or pc>s.fu) else s.fu; fl=bl if (bl>s.fl or pc<s.fl) else s.fl
            tp=s.trend
            if tp==-1 and c>fu: s.trend=1
            elif tp==1 and c<fl: s.trend=-1
            s.fu,s.fl=fu,fl
            if s.trend!=tp: s.flip_end=end
        s.line=s.fl if s.trend==1 else s.fu
    def read(s,t,mid,risk_pts):
        """readings at second t (epoch s) for price mid: None if warming up."""
        if s.line is None: return None
        d=s.trend*(mid-s.line)
        r=dict(trail_side=s.trend,trail_dist_pts=d,trail_dist_stops=d/risk_pts if risk_pts else float('nan'),secs_since_flip=t-s.flip_end,trail_line=s.line)
        if s.sma is not None: r.update(avg_side=1 if mid>=s.sma else -1,avg_dist_stops=(mid-s.sma)/risk_pts if risk_pts else float('nan'))
        return r
def rule_allows(side,trail_side):
    """NON-fade books: no long while the trail is down, no short while it is up. side +1 long / -1 short; trail_side +1 up / -1 down / 0 or None = warm-up (allowed)."""
    if not trail_side: return True
    return side==trail_side
def bars_from_mid(sec0,mid):
    """yield (minute_start,o,h,l,c) for every clock minute with at least one valid mid (mid>0 and finite); sec0 must be a multiple of 60."""
    n=len(mid); i=0
    while i<n:
        j=min(i+60-(i%60),n); o=h=l=c=None
        for q in range(i,j):
            v=mid[q]
            if v==v and v>0:
                if o is None: o=h=l=v
                else:
                    if v>h:h=v
                    if v<l:l=v
                c=v
        if o is not None: yield (sec0+i-(i%60) if False else sec0+(i//60)*60,float(o),float(h),float(l),float(c))
        i=j

def aggregate_minutes(bm,bo,bh,bl,bc,bar_s):
    """aggregate 1-minute bars (start seconds bm, multiples of 60) into bars of bar_s seconds on UTC multiples of bar_s: O first, H max, L min, C last of the minutes inside; a bar exists if at least one minute exists. Yields (start,o,h,l,c) in time order. A bar is only COMPLETE when the next minute bar is in a later bucket (or at the end of data), so callers must not use the newest yielded bar before its end time."""
    cur=None
    for i in range(len(bm)):
        b=(int(bm[i])//bar_s)*bar_s
        if cur is None or cur[0]!=b:
            if cur is not None: yield tuple(cur)
            cur=[b,float(bo[i]),float(bh[i]),float(bl[i]),float(bc[i])]
        else:
            if bh[i]>cur[2]: cur[2]=float(bh[i])
            if bl[i]<cur[3]: cur[3]=float(bl[i])
            cur[4]=float(bc[i])
    if cur is not None: yield tuple(cur)
```
