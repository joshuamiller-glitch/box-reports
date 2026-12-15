# LIVE_INPUT_CALC_CS_EXGATE_v3 part 1 of 2 (EX-GATE; LiveInputCalc_v3.cs, C# 5; concatenate the two code blocks in order; v1 / v2 stay; v3 = v2 plus the prior-RTH-day fix: an RTH day enters the daily table only if it had prints, so weekends and holidays no longer replace Friday; NOT compiled here; research only)

```csharp
// LiveInputCalc.cs  (EX-GATE; research only). C# 5, no LINQ, no packages, no unsafe, no threads, no file / network access.
// LINE-FOR-LINE translation of live_input_calc.py (the Python twin, proven on the NY AM parity entries; see ENTRY_CALCULATOR_NYAM_EXGATE_v1.md).
// Session "NY_AM" = the 77-input pack bundle_entry_NYAM_v1r; session "ASIA" = the 79-input pack bundle_entry_AS_v1r. Times are UTC .NET ticks (100 ns) as long.
// LABELS: a print / quote at time t belongs to the second label ceil(t); the STATE at label L = all events with time <= L. Tape / mid / book / cross / levels groups read the
// labels <= signal second - 1; trail and move inputs read the mid at the label = signal second; the clock inputs use the order time = signal + 1 s.
using System;
using System.Collections.Generic;

public class LiveTrail
{
    public int n = 70; public double m = 1.5; public int k = 200; public long barS;
    public int nb; public double prevC; public bool hasPrev; public long lastEnd; public bool hasLast;
    public List<double> trs = new List<double>(); public double atr; public bool hasAtr; public double fu; public double fl; public int trend; public long flipEnd;
    public List<double> closes = new List<double>(); public double csum; public double line; public bool hasLine; public double sma;
    public LiveTrail(long barSeconds) { barS = barSeconds; Reset(); }
    public void Reset()
    {
        nb = 0; prevC = double.NaN; hasPrev = false; lastEnd = 0; hasLast = false; trs = new List<double>(); atr = double.NaN; hasAtr = false; fu = double.NaN; fl = double.NaN; trend = 0; flipEnd = 0;
        closes = new List<double>(); csum = 0.0; line = double.NaN; hasLine = false; sma = double.NaN;
    }
    // feed one COMPLETED bar of barS seconds; start = bar start (epoch seconds, multiple of barS)
    public void Update(long start, double o, double h, double l, double c)
    {
        if (hasLast && start - lastEnd >= 3 * 3600) Reset();      // weekend / holiday gap of at least 3 hours: full restart
        long end = start + barS; lastEnd = end; hasLast = true; nb++;
        double tr;
        if (!hasPrev) tr = h - l; else tr = Math.Max(h - l, Math.Max(Math.Abs(h - prevC), Math.Abs(l - prevC)));
        double prevOld = prevC; prevC = c; hasPrev = true;
        closes.Add(c); csum += c;
        if (closes.Count > k) { csum -= closes[0]; closes.RemoveAt(0); }
        sma = (closes.Count == k) ? csum / k : double.NaN;
        if (!hasAtr)
        {
            trs.Add(tr);
            if (trs.Count < n) { hasLine = false; line = double.NaN; return; }
            double s = 0.0; for (int i = 0; i < trs.Count; i++) s += trs[i];
            atr = s / n; hasAtr = true; trs = new List<double>();
            double hl2a = (h + l) / 2.0; fu = hl2a + m * atr; fl = hl2a - m * atr;
            trend = (c >= hl2a) ? 1 : -1; flipEnd = end;
        }
        else
        {
            atr = (atr * (n - 1) + tr) / n;
            double hl2 = (h + l) / 2.0; double bu = hl2 + m * atr; double bl = hl2 - m * atr;
            double pc = prevOld;
            double nfu = (bu < fu || pc > fu) ? bu : fu;
            double nfl = (bl > fl || pc < fl) ? bl : fl;
            int tp = trend;
            if (tp == -1 && c > nfu) trend = 1;
            else if (tp == 1 && c < nfl) trend = -1;
            fu = nfu; fl = nfl;
            if (trend != tp) flipEnd = end;
        }
        line = (trend == 1) ? fl : fu; hasLine = true;
    }
}

public class LiveInputCalc
{
    const long EpochTicks = 621355968000000000L;
    const long TPS = 10000000L;
    const int RING = 8192;
    static readonly double NaN = double.NaN;

    static readonly string[] BaseNames = new string[] {
        "S3_sess_min", "hour_et", "minute_et", "weekday", "DS_n_before", "DS_stops_before", "DS_min_since_stop", "DS_pnl_before_R", "DS_open_same", "DS_open_opp",
        "tape30_signed", "tape60_signed", "tape300_signed", "tape300_vol", "tape300_nprints", "tape300_big20_share", "tape300_sweep_adv", "tape300_sweep_fav", "tape_volrate_60_1800",
        "mid_ret30_R", "mid_ret60_R", "mid_ret300_R", "mid_range300_R", "mid_sd1s300_R", "bk_imb1", "bk_imb5", "bk_imb10", "bk_spread_tk", "bk_pull5",
        "xm_es_z30", "xm_es_z120", "xm_rty_z30", "xm_rty_z120", "xm_nq_z30", "lv_d_pdh", "lv_d_pdl", "lv_d_pdc", "lv_d_onh", "lv_d_onl", "lv_d_vwap", "lv_d_rth_hi", "lv_d_rth_lo",
        "rg_ratioU", "rg_ratioB", "S1_er20", "S2_range2R", "S6_flow30", "S7_flow60", "S8_flow300", "S9_volrate", "risk0_pts", "target_R", "side",
        "avg_with", "avg_side_with", "atr_rel", "mv_sp5", "mv_sp15", "mv_sp60", "agree_n", "with_trail_1", "with_trail_3", "with_trail_5", "with_trail_15",
        "dist_1", "dist_3", "dist_5", "dist_15", "flip_1", "flip_3", "flip_5", "flip_15" };
    static readonly string[] NyAmBooks = new string[] { "KO-NK2", "NY-EMA", "NY-OFI", "konma04", "konmc01" };
    static readonly string[] AsiaBooks = new string[] { "AS-FADE", "AS-PNF", "AS-RSI", "KO-FADE", "KO-FIB", "KO-RVWB", "KO-V3B16" };

    public string[] Names;
    public bool TrueFlow = false;          // false = S6-S8 'as trained' (side if any buyer print in the window else 0.0); true = the real signed flow
    public double RangeU = double.NaN;     // rg_ratioU / rg_ratioB: the relay may set them (options-conditioned forecast); NaN otherwise
    public double RangeB = double.NaN;

    string session; string[] books; long openSec;

    // per-label rings
    long[] lab = new long[RING]; long[] tapeLab = new long[RING];
    double[] buyV = new double[RING]; double[] sellV = new double[RING]; double[] totV = new double[RING]; double[] nPr = new double[RING]; double[] v20 = new double[RING];
    double[] swpB = new double[RING]; double[] swpS = new double[RING];
    double[] mid = new double[RING]; double[] B1 = new double[RING]; double[] B5 = new double[RING]; double[] B10 = new double[RING]; double[] A1 = new double[RING]; double[] A5 = new double[RING]; double[] A10 = new double[RING];
    double[] bidpx = new double[RING]; double[] askpx = new double[RING]; double[] bage = new double[RING];
    double[] lpES = new double[RING]; double[] lpRTY = new double[RING]; double[] ageES = new double[RING]; double[] ageRTY = new double[RING];
    // current state
    double bid = double.NaN; double ask = double.NaN; double[] szB = new double[10]; double[] szA = new double[10]; double bookT = -1.0;
    double lastES = double.NaN; double lastRTY = double.NaN; double tES = double.NaN; double tRTY = double.NaN;
    long snapTo = -1;
    // sweep detector: see OnNqPrint
    long swT = -1; int swSide = 0; double swPx0 = double.NaN; bool swCounted = false;
    public bool SweepsExact = false;       // set true only if the print timestamps have us / ns resolution; false = tape300_sweep_adv / fav are NaN (not 0)
    // exact print times for S6-S9 (last 1900 s)
    List<double> prT = new List<double>(); List<double> prSz = new List<double>(); List<int> prSide = new List<int>(); int prh = 0;
    // minute bars of the mid
    List<long> mbStart = new List<long>(); List<double> mbO = new List<double>(); List<double> mbH = new List<double>(); List<double> mbL = new List<double>(); List<double> mbC = new List<double>();
    long curMin = -1; double cmO = double.NaN; double cmH = double.NaN; double cmL = double.NaN; double cmC = double.NaN;
    long[] trailBs = new long[] { 60, 180, 300, 900 }; LiveTrail[] trails;
    int[] trailPos = new int[4]; long[] trailGrp = new long[] { -1, -1, -1, -1 }; double[] grpO = new double[4]; double[] grpH = new double[4]; double[] grpL = new double[4]; double[] grpC = new double[4];
    double[] trailLastStart = new double[] { double.NaN, double.NaN, double.NaN, double.NaN };
    // NQ trade-price minute bars: start -> [high, low, close]
    Dictionary<long, double[]> tm = new Dictionary<long, double[]>(); List<long> tmKeys = new List<long>();
    // levels
    bool lvHasG = false; long lvG = 0; double lvLast = double.NaN; double lvPdh = double.NaN; double lvPdl = double.NaN; double lvPdc = double.NaN;
    double lvOnh = double.NaN; double lvOnl = double.NaN; double lvRthHi = double.NaN; double lvRthLo = double.NaN; double lvPv = 0.0; double lvV = 0.0;
    Dictionary<long, double[]> rthDays = new Dictionary<long, double[]>(); List<long> rthDates = new List<long>();
    double[][] lvRing = new double[RING][];
    Dictionary<long, double> secHi = new Dictionary<long, double>(); Dictionary<long, double> secLo = new Dictionary<long, double>(); Dictionary<long, double> secVol = new Dictionary<long, double>(); Dictionary<long, double> secLast = new Dictionary<long, double>();
    // desk state
    class TradeRec { public string session; public string book; public int side; public long entrySec; public bool closed; public double exitSec; public bool stopped; public double R; public double entryT; }
    List<TradeRec> trades = new List<TradeRec>();

    public LiveInputCalc(string sessionName)
    {
        session = sessionName;
        if (session == "NY_AM") { books = NyAmBooks; openSec = 8 * 3600 + 30 * 60; } else { books = AsiaBooks; openSec = 18 * 3600; }
        Names = new string[BaseNames.Length + books.Length];
        for (int i = 0; i < BaseNames.Length; i++) Names[i] = BaseNames[i];
        for (int i = 0; i < books.Length; i++) Names[BaseNames.Length + i] = "bkk_" + books[i];
        for (int i = 0; i < RING; i++)
        {
            lab[i] = -1; tapeLab[i] = -1; mid[i] = NaN; B1[i] = NaN; B5[i] = NaN; B10[i] = NaN; A1[i] = NaN; A5[i] = NaN; A10[i] = NaN; bidpx[i] = NaN; askpx[i] = NaN; bage[i] = NaN;
            lpES[i] = NaN; lpRTY[i] = NaN; ageES[i] = NaN; ageRTY[i] = NaN; lvRing[i] = null;
        }
        trails = new LiveTrail[] { new LiveTrail(60), new LiveTrail(180), new LiveTrail(300), new LiveTrail(900) };
        for (int q = 0; q < 4; q++) { grpO[q] = NaN; grpH[q] = NaN; grpL[q] = NaN; grpC[q] = NaN; }
    }

    // ------------------------------------------------------------------ time helpers
    static long LabelOfTicks(long t) { long s = t - EpochTicks; return (s + TPS - 1) / TPS; }
    static long SecFloor(long t) { return (t - EpochTicks) / TPS; }
    static double SecF(long t) { return (double)(t - EpochTicks) / (double)TPS; }
    static long DaysFromCivil(long y, long m, long d)
    {
        if (m <= 2) y -= 1;
        long era = (y >= 0 ? y : y - 399) / 400; long yoe = y - era * 400;
        long mm = m + (m > 2 ? -3 : 9); long doy = (153 * mm + 2) / 5 + d - 1; long doe = yoe * 365 + yoe / 4 - yoe / 100 + doy;
        return era * 146097 + doe - 719468;
    }
    static void CivilFromDays(long z, out long y, out long m, out long d)
    {
        z += 719468; long era = (z >= 0 ? z : z - 146096) / 146097; long doe = z - era * 146097;
        long yoe = (doe - doe / 1460 + doe / 36524 - doe / 146096) / 365; y = yoe + era * 400; long doy = doe - (365 * yoe + yoe / 4 - yoe / 100);
        long mp = (5 * doy + 2) / 153; d = doy - (153 * mp + 2) / 5 + 1; m = mp + (mp < 10 ? 3 : -9); if (m <= 2) y += 1;
    }
    static long NthSunday(long y, long m, long n) { long first = DaysFromCivil(y, m, 1); long wd = (first + 3) % 7; return 1 + ((6 - wd) % 7) + 7 * (n - 1); }
    static long EtOffsetSeconds(long utcSec)
    {
        long y, m, d; CivilFromDays(utcSec / 86400, out y, out m, out d);
        long start = DaysFromCivil(y, 3, NthSunday(y, 3, 2)) * 86400 + 7 * 3600;       // 02:00 EST = 07:00 UTC, second Sunday of March
        long end = DaysFromCivil(y, 11, NthSunday(y, 11, 1)) * 86400 + 6 * 3600;       // 02:00 EDT = 06:00 UTC, first Sunday of November
        return (utcSec >= start && utcSec < end) ? -14400 : -18000;
    }
    // ET calendar day (days since 1970-01-01), seconds of the ET day, weekday Monday = 0
    static void EtParts(long utcSec, out long day, out long sod, out long wd)
    {
        long local = utcSec + EtOffsetSeconds(utcSec); day = local / 86400; sod = local - day * 86400; wd = (day + 3) % 7;
    }
    long TradingDay(long entrySec) { long d, sod, wd; EtParts(entrySec + 6 * 3600, out d, out sod, out wd); return d; }
    static bool IsNaN(double x) { return double.IsNaN(x); }

    // ------------------------------------------------------------------ snapshots
    void SnapUpto(long L)
    {
        if (snapTo < 0) { snapTo = (L > 0) ? L - 1 : -1; if (L > 0) return; }
        while (snapTo < L)
        {
            snapTo++; long s = snapTo; int i = (int)(s % RING);
            lab[i] = s;
            mid[i] = (!IsNaN(bid) && !IsNaN(ask) && bid > 0 && ask > 0) ? (bid + ask) / 2.0 : NaN;
            bidpx[i] = bid; askpx[i] = ask;
            double b1 = szB[0]; double a1 = szA[0]; double b5 = 0.0; double a5 = 0.0; double b10 = 0.0; double a10 = 0.0;
            for (int k = 0; k < 10; k++) { if (k < 5) { b5 += szB[k]; a5 += szA[k]; } b10 += szB[k]; a10 += szA[k]; }
            B1[i] = b1; A1[i] = a1; B5[i] = b5; A5[i] = a5; B10[i] = b10; A10[i] = a10;
            bage[i] = (bookT >= 0) ? (double)s - bookT : NaN;
            lpES[i] = (!IsNaN(lastES) && lastES > 0) ? Math.Log(lastES) : NaN;
            lpRTY[i] = (!IsNaN(lastRTY) && lastRTY > 0) ? Math.Log(lastRTY) : NaN;
            ageES[i] = !IsNaN(tES) ? (double)s - tES : NaN;
            ageRTY[i] = !IsNaN(tRTY) ? (double)s - tRTY : NaN;
            MinuteBar(s, mid[i]);
            LevelsLabel(s);
        }
    }
    int TapeSlot(long L)
    {
        int i = (int)(L % RING);
        if (tapeLab[i] != L) { tapeLab[i] = L; buyV[i] = 0.0; sellV[i] = 0.0; totV[i] = 0.0; nPr[i] = 0.0; v20[i] = 0.0; swpB[i] = 0.0; swpS[i] = 0.0; }
        return i;
    }

    // ------------------------------------------------------------------ event handlers
    // aggressor +1 = buyer-aggressor (lifted the ask), -1 = seller-aggressor (hit the bid)
    public void OnNqPrint(long ticks, double price, int size, int aggressor)
    {
        long L = LabelOfTicks(ticks);
        SnapUpto(L - 1);
        int i = TapeSlot(L);
        if (aggressor > 0) buyV[i] += size; else sellV[i] += size;
        totV[i] += size; nPr[i] += 1.0;
        if (size >= 20) v20[i] += size;
        double tsec = SecF(ticks);
        prT.Add(tsec); prSz.Add((double)size); prSide.Add(aggressor > 0 ? 1 : -1);
        while (prh < prT.Count && prT[prh] < tsec - 1900.0) prh++;
        if (prh > 50000) { prT.RemoveRange(0, prh); prSz.RemoveRange(0, prh); prSide.RemoveRange(0, prh); prh = 0; }
        // SWEEP (exact trained definition, EX-NYPM SWEEPS_LIVE_VERSION_EXNYPM_v1): records with the SAME exchange timestamp and the SAME aggressor side touching >= 2 different prices, counted once in label ceil(time).
        // Exact only when the print timestamps have us / ns resolution: see SweepsExact (false = the sweep inputs are NaN).
        int sd = aggressor > 0 ? 1 : -1;
        if (swSide == sd && ticks == swT)
        {
            if (price != swPx0 && !swCounted) { if (sd > 0) swpB[i] += 1.0; else swpS[i] += 1.0; swCounted = true; }
        }
        else { swSide = sd; swPx0 = price; swT = ticks; swCounted = false; }
        long ms = (SecFloor(ticks) / 60) * 60;
        double[] v;
        if (!tm.TryGetValue(ms, out v))
        {
            tm[ms] = new double[] { price, price, price }; tmKeys.Add(ms);
            while (tmKeys.Count > 400) { tm.Remove(tmKeys[0]); tmKeys.RemoveAt(0); }
        }
        else { if (price > v[0]) v[0] = price; if (price < v[1]) v[1] = price; v[2] = price; }
        if (!secHi.ContainsKey(L)) { secHi[L] = price; secLo[L] = price; secVol[L] = (double)size; }
        else { if (price > secHi[L]) secHi[L] = price; if (price < secLo[L]) secLo[L] = price; secVol[L] += size; }
        secLast[L] = price;
    }
    public void OnNqQuote(long ticks, double bidPrice, int bidSize, double askPrice, int askSize)
    {
        long L = LabelOfTicks(ticks); SnapUpto(L - 1);
        bid = bidPrice; ask = askPrice; szB[0] = (double)bidSize; szA[0] = (double)askSize; bookT = SecF(ticks);
    }
    // side 0 = bid, 1 = ask; level 0..9 (0 = best); size = the size at the level AFTER the change (0 if the level is gone)
    public void OnNqDepth(long ticks, int side, int level, double price, int size)
    {
        long L = LabelOfTicks(ticks); SnapUpto(L - 1);
        if (side == 0) szB[level] = (double)size; else szA[level] = (double)size;
        bookT = SecF(ticks);
    }
    public void OnOtherPrint(string market, long ticks, double price)
    {
        long L = LabelOfTicks(ticks); SnapUpto(L - 1);
        double t = SecF(ticks);
        if (market == "ES") { lastES = price; tES = t; } else { lastRTY = price; tRTY = t; }
    }
    // EXTENSION: report every entry when it is sent (the desk-state inputs count trades that are still open)
    public void OnTradeOpened(string sessionName, string book, int side, long entryTicks)
    {
        TradeRec t = new TradeRec(); t.session = sessionName; t.book = book; t.side = side; t.entrySec = SecFloor(entryTicks); t.closed = false; t.exitSec = 0.0; t.stopped = false; t.R = 0.0; t.entryT = SecF(entryTicks);
        trades.Add(t);
    }
    // realised points per lot = realisedUsd / (20 x lots); without the exit word a loss of at least 0.70 x the original stop counts as 'stopped'
    public void OnTradeClosed(string sessionName, string book, int side, long entryTicks, long exitTicks, int lots, double stopPts, double realisedUsd)
    {
        double pts = lots > 0 ? realisedUsd / (20.0 * lots) : 0.0;
        OnTradeClosedEx(sessionName, book, side, entryTicks, exitTicks, lots, stopPts, realisedUsd, pts <= -0.70 * stopPts);
    }
    public void OnTradeClosedEx(string sessionName, string book, int side, long entryTicks, long exitTicks, int lots, double stopPts, double realisedUsd, bool exitedAtStop)
    {
        double es = SecF(entryTicks); double xs = SecF(exitTicks);
        double pts = lots > 0 ? realisedUsd / (20.0 * lots) : 0.0; double R = stopPts > 0 ? pts / stopPts : 0.0;
        for (int i = 0; i < trades.Count; i++)
        {
            TradeRec t = trades[i];
            if (t.session == sessionName && t.book == book && t.entryT == es && !t.closed) { t.closed = true; t.exitSec = xs; t.stopped = exitedAtStop; t.R = R; return; }
        }
        TradeRec n = new TradeRec(); n.session = sessionName; n.book = book; n.side = side; n.entrySec = SecFloor(entryTicks); n.closed = true; n.exitSec = xs; n.stopped = exitedAtStop; n.R = R; n.entryT = es; trades.Add(n);
    }

    // ------------------------------------------------------------------ minute bars of the mid and the trails
    void MinuteBar(long s, double m)
    {
        long mn = (s / 60) * 60;
        if (curMin != mn)
        {
            if (curMin >= 0 && !IsNaN(cmO))
            {
                mbStart.Add(curMin); mbO.Add(cmO); mbH.Add(cmH); mbL.Add(cmL); mbC.Add(cmC);
                while (mbStart.Count > 5000)
                {
                    mbStart.RemoveAt(0); mbO.RemoveAt(0); mbH.RemoveAt(0); mbL.RemoveAt(0); mbC.RemoveAt(0);
                    for (int q = 0; q < 4; q++) { if (trailPos[q] > 0) trailPos[q] -= 1; }
                }
            }
            curMin = mn; cmO = NaN; cmH = NaN; cmL = NaN; cmC = NaN;
        }
        if (!IsNaN(m) && m > 0)
        {
            if (IsNaN(cmO)) { cmO = m; cmH = m; cmL = m; }
            else { if (m > cmH) cmH = m; if (m < cmL) cmL = m; }
            cmC = m;
        }
    }
    // feed every aggregated bar whose end <= ms (ms = the signal minute start) to its trail
    void AdvanceTrails(long ms)
    {
        for (int q = 0; q < 4; q++)
        {
            long bs = trailBs[q];
            while (trailPos[q] < mbStart.Count && mbStart[trailPos[q]] + 60 <= ms)
            {
                int j = trailPos[q]; long st = mbStart[j]; long g = (st / bs) * bs;
                if (trailGrp[q] != g)
                {
                    if (trailGrp[q] >= 0 && trailGrp[q] + bs <= ms) { trails[q].Update(trailGrp[q], grpO[q], grpH[q], grpL[q], grpC[q]); trailLastStart[q] = (double)trailGrp[q]; }
                    trailGrp[q] = g; grpO[q] = mbO[j]; grpH[q] = mbH[j]; grpL[q] = mbL[j]; grpC[q] = mbC[j];
                }
                else
                {
                    if (mbH[j] > grpH[q]) grpH[q] = mbH[j];
                    if (mbL[j] < grpL[q]) grpL[q] = mbL[j];
                    grpC[q] = mbC[j];
                }
                trailPos[q]++;
            }
            if (trailGrp[q] >= 0 && trailGrp[q] + bs <= ms && (IsNaN(trailLastStart[q]) || (long)trailLastStart[q] != trailGrp[q]))
            { trails[q].Update(trailGrp[q], grpO[q], grpH[q], grpL[q], grpC[q]); trailLastStart[q] = (double)trailGrp[q]; }
        }
    }

```
