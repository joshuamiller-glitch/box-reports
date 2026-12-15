# LIVE_INPUT_CALC_CS_EXGATE_v3 part 2 of 2 (EX-GATE; LiveInputCalc_v3.cs, C# 5; concatenate the two code blocks in order; v1 / v2 stay; v3 = v2 plus the prior-RTH-day fix: an RTH day enters the daily table only if it had prints, so weekends and holidays no longer replace Friday; NOT compiled here; research only)

```csharp
    // ------------------------------------------------------------------ levels (per label, causal), as feeds_levels.py
    // Globex day g = ET date of (time + 6 h); RTH = 09:30 <= ET < 16:00; overnight = ET >= 18:00 or < 09:30 (developing until 09:30, then fixed);
    // prior-day levels = RTH high / low / last of the latest ET calendar date < g that has RTH rows (only when g is a weekday);
    // VWAP = cumulative last x volume / cumulative volume since 18:00 ET of the Globex day. Contract rolls are NOT adjusted.
    void LevelsLabel(long s)
    {
        bool hasHi = secHi.ContainsKey(s); double hi = hasHi ? secHi[s] : NaN; double lo = hasHi ? secLo[s] : NaN; double vol = secVol.ContainsKey(s) ? secVol[s] : 0.0;
        if (secLast.ContainsKey(s)) lvLast = secLast[s];
        long old = s - 4000; secHi.Remove(old); secLo.Remove(old); secVol.Remove(old); secLast.Remove(old);
        long d, sod, wd; EtParts(s, out d, out sod, out wd);
        long hm = (sod / 3600) * 100 + (sod % 3600) / 60;
        long g = (sod >= 18 * 3600) ? d + 1 : d;
        if (!lvHasG || lvG != g)
        {
            lvHasG = true; lvG = g; lvOnh = NaN; lvOnl = NaN; lvRthHi = NaN; lvRthLo = NaN; lvPv = 0.0; lvV = 0.0; lvPdh = NaN; lvPdl = NaN; lvPdc = NaN;
            bool havePrev = false; long prev = 0;
            for (int q = 0; q < rthDates.Count; q++) { if (rthDates[q] < g) { prev = rthDates[q]; havePrev = true; } }
            if (havePrev && ((g + 3) % 7) < 5) { double[] r = rthDays[prev]; lvPdh = r[0]; lvPdl = r[1]; lvPdc = r[2]; }
        }
        bool rth = (hm >= 930 && hm < 1600); bool on = (hm >= 1800 || hm < 930);
        if (rth && hasHi)   // v3: an RTH day exists only if it had prints (weekends / holidays have none)
        {
            double[] r;
            if (!rthDays.TryGetValue(d, out r)) { rthDays[d] = new double[] { hasHi ? hi : NaN, hasHi ? lo : NaN, lvLast }; rthDates.Add(d); rthDates.Sort(); }
            else
            {
                if (hasHi && (IsNaN(r[0]) || hi > r[0])) r[0] = hi;
                if (hasHi && (IsNaN(r[1]) || lo < r[1])) r[1] = lo;
                r[2] = lvLast;
            }
        }
        if (on)
        {
            if (hasHi && (IsNaN(lvOnh) || hi > lvOnh)) lvOnh = hi;
            if (hasHi && (IsNaN(lvOnl) || lo < lvOnl)) lvOnl = lo;
        }
        if (rth)
        {
            if (hasHi && (IsNaN(lvRthHi) || hi > lvRthHi)) lvRthHi = hi;
            if (hasHi && (IsNaN(lvRthLo) || lo < lvRthLo)) lvRthLo = lo;
        }
        if (!IsNaN(lvLast)) lvPv += lvLast * vol;
        lvV += vol;
        double vw = (lvV > 0) ? lvPv / lvV : NaN;
        lvRing[(int)(s % RING)] = new double[] { (double)s, lvLast, lvPdh, lvPdl, lvPdc, lvOnh, lvOnl, vw, lvRthHi, lvRthLo };
    }

    // ------------------------------------------------------------------ helpers for Inputs
    double WSum(double[] arr, long jj, int k)
    {
        double tot = 0.0;
        for (long L = jj - k + 1; L <= jj; L++) { int i = (int)(L % RING); if (tapeLab[i] == L) tot += arr[i]; }
        return tot;
    }
    double MidAt(long L) { int i = (int)(L % RING); return lab[i] == L ? mid[i] : NaN; }
    double Bk(double[] arr, long L) { int i = (int)(L % RING); return lab[i] == L ? arr[i] : NaN; }
    double XZ(double[] lp, double[] age, int k, long jj, double sd)
    {
        int ii = (int)(jj % RING);
        if (lab[ii] != jj) return NaN;
        double a = age[ii]; if (!(!IsNaN(a) && a <= 60.0)) return NaN;
        double sm1 = 0.0; double sq1 = 0.0;
        for (long L = jj - 3599; L <= jj; L++)
        {
            double v1 = lp[(int)(L % RING)]; double v0 = lp[(int)((L - 1) % RING)];
            if (lab[(int)(L % RING)] != L || lab[(int)((L - 1) % RING)] != L - 1 || IsNaN(v1) || IsNaN(v0)) return NaN;
            double dv = v1 - v0; sm1 += dv; sq1 += dv * dv;
        }
        double m1 = sm1 / 3600.0; double varr = sq1 / 3600.0 - m1 * m1;
        double sig = Math.Max(Math.Sqrt(varr > 0 ? varr : 0.0), 1e-6);
        double x1 = lp[(int)(jj % RING)]; double x0 = lp[(int)((jj - k) % RING)];
        if (lab[(int)((jj - k) % RING)] != jj - k || IsNaN(x1) || IsNaN(x0)) return NaN;
        return sd * (x1 - x0) / (sig * Math.Sqrt(k));
    }

    // ------------------------------------------------------------------ the inputs
    // signalTicks = the signal second (UTC ticks); side +1 long / -1 short; riskPts = the book's original stop distance in points; targetR = target / stop or double.NaN
    public double[] Inputs(long signalTicks, string book, int side, double riskPts, double targetR)
    {
        long s = SecFloor(signalTicks);
        SnapUpto(s);
        long jj = s - 1;
        Dictionary<string, double> o = new Dictionary<string, double>();
        double R = riskPts; double sd = (double)side;
        // ---- clock (order time = signal + 1 s)
        long entryS = s + 1; long d, sod, wd; EtParts(entryS, out d, out sod, out wd);
        long off = sod - openSec; if (off < 0) off += 86400;
        o["S3_sess_min"] = off / 60.0; o["hour_et"] = (double)(sod / 3600); o["minute_et"] = (double)((sod % 3600) / 60); o["weekday"] = (double)wd;
        // ---- desk state
        long tday = TradingDay(entryS);
        double nBefore = 0.0; double stops = 0.0; double msince = 999.0; double pnl = 0.0; double same = 0.0; double opp = 0.0; double sigsec = SecF(signalTicks); double lastStopExit = NaN;
        for (int i = 0; i < trades.Count; i++)
        {
            TradeRec t = trades[i];
            if (t.session != session) continue;
            if (TradingDay(t.entrySec + 1) != tday) continue;
            if (!(t.entryT < sigsec)) continue;
            nBefore += 1.0;
            if (t.closed && t.exitSec <= sigsec)
            {
                if (t.stopped) { stops += 1.0; if (IsNaN(lastStopExit) || t.exitSec > lastStopExit) lastStopExit = t.exitSec; }
                pnl += t.R;
            }
            else { if (t.side == side) same += 1.0; else opp += 1.0; }
        }
        if (!IsNaN(lastStopExit)) msince = (sigsec - lastStopExit) / 60.0;
        o["DS_n_before"] = nBefore; o["DS_stops_before"] = stops; o["DS_min_since_stop"] = msince; o["DS_pnl_before_R"] = pnl; o["DS_open_same"] = same; o["DS_open_opp"] = opp;
        // ---- tape (labels jj-k+1 .. jj)
        int[] ks = new int[] { 30, 60, 300 }; string[] tn = new string[] { "tape30_signed", "tape60_signed", "tape300_signed" };
        for (int q = 0; q < 3; q++)
        {
            double b = WSum(buyV, jj, ks[q]); double sl = WSum(sellV, jj, ks[q]);
            o[tn[q]] = (b + sl) > 0 ? sd * (b - sl) / Math.Max(b + sl, 1.0) : 0.0;
        }
        double tv300 = WSum(totV, jj, 300);
        o["tape300_vol"] = tv300; o["tape300_nprints"] = WSum(nPr, jj, 300);
        o["tape300_big20_share"] = tv300 > 0 ? WSum(v20, jj, 300) / Math.Max(tv300, 1.0) : 0.0;
        double sb = WSum(swpB, jj, 300); double ss = WSum(swpS, jj, 300);
        o["tape300_sweep_adv"] = SweepsExact ? (sd > 0 ? ss : sb) : NaN; o["tape300_sweep_fav"] = SweepsExact ? (sd > 0 ? sb : ss) : NaN;
        double tv60 = WSum(totV, jj, 60); double tv1800 = WSum(totV, jj, 1800);
        o["tape_volrate_60_1800"] = tv1800 > 0 ? Math.Min((tv60 / 60.0) / Math.Max(tv1800 / 1800.0, 1e-9), 10.0) : 0.0;
        // ---- mid
        double mj = MidAt(jj);
        int[] mk = new int[] { 30, 60, 300 }; string[] mn = new string[] { "mid_ret30_R", "mid_ret60_R", "mid_ret300_R" };
        for (int q = 0; q < 3; q++) { double a = MidAt(jj - mk[q]); o[mn[q]] = (!IsNaN(mj) && !IsNaN(a)) ? sd * (mj - a) / R : NaN; }
        double mx = -1e300; double mnv = 1e300; bool ok = true;
        for (long L = jj - 299; L <= jj; L++) { double v = MidAt(L); if (IsNaN(v)) { ok = false; break; } if (v > mx) mx = v; if (v < mnv) mnv = v; }
        o["mid_range300_R"] = ok ? (mx - mnv) / R : NaN;
        double sm = 0.0; double sq = 0.0; bool okd = true; double prev = MidAt(jj - 300);
        for (long L = jj - 299; L <= jj; L++)
        {
            double v = MidAt(L);
            if (IsNaN(v) || IsNaN(prev)) { okd = false; break; }
            double dv = v - prev; sm += dv; sq += dv * dv; prev = v;
        }
        if (okd) { double mean = sm / 300.0; double varr = sq / 300.0 - mean * mean; o["mid_sd1s300_R"] = Math.Sqrt(varr > 0 ? varr : 0.0) / R; } else o["mid_sd1s300_R"] = NaN;
        // ---- book at label jj (stale rule: state age <= 5 s)
        int ij = (int)(jj % RING);
        bool bok = (lab[ij] == jj && !IsNaN(bage[ij]) && bage[ij] <= 5.0);
        double bb1 = Bk(B1, jj); double aa1 = Bk(A1, jj); double bb5 = Bk(B5, jj); double aa5 = Bk(A5, jj); double bb10 = Bk(B10, jj); double aa10 = Bk(A10, jj);
        o["bk_imb1"] = (bok && !IsNaN(bb1) && !IsNaN(aa1)) ? ((bb1 + aa1) > 0 ? sd * (bb1 - aa1) / Math.Max(bb1 + aa1, 1.0) : 0.0) : NaN;
        o["bk_imb5"] = (bok && !IsNaN(bb5) && !IsNaN(aa5)) ? ((bb5 + aa5) > 0 ? sd * (bb5 - aa5) / Math.Max(bb5 + aa5, 1.0) : 0.0) : NaN;
        o["bk_imb10"] = (bok && !IsNaN(bb10) && !IsNaN(aa10)) ? ((bb10 + aa10) > 0 ? sd * (bb10 - aa10) / Math.Max(bb10 + aa10, 1.0) : 0.0) : NaN;
        o["bk_spread_tk"] = bok ? (Bk(askpx, jj) - Bk(bidpx, jj)) / 0.25 : NaN;
        double sup0 = Bk(sd > 0 ? B5 : A5, jj); double sup5 = Bk(sd > 0 ? B5 : A5, jj - 5);
        o["bk_pull5"] = (bok && !IsNaN(sup0) && !IsNaN(sup5)) ? (sup0 - sup5) / Math.Max(sup5, 1.0) : NaN;
        // ---- cross-market
        o["xm_es_z30"] = XZ(lpES, ageES, 30, jj, sd); o["xm_es_z120"] = XZ(lpES, ageES, 120, jj, sd);
        o["xm_rty_z30"] = XZ(lpRTY, ageRTY, 30, jj, sd); o["xm_rty_z120"] = XZ(lpRTY, ageRTY, 120, jj, sd);
        double zn = NaN;
        if (lab[ij] == jj && !IsNaN(bage[ij]) && bage[ij] <= 60.0)
        {
            double sm1 = 0.0; double sq1 = 0.0; bool good = true; double prevlp = NaN;
            for (long L = jj - 3600; L <= jj; L++)
            {
                double v = MidAt(L);
                if (IsNaN(v) || v <= 0) { good = false; break; }
                double lv = Math.Log(v);
                if (!IsNaN(prevlp)) { double dv = lv - prevlp; sm1 += dv; sq1 += dv * dv; }
                prevlp = lv;
            }
            if (good)
            {
                double m1 = sm1 / 3600.0; double varr = sq1 / 3600.0 - m1 * m1; double sig = Math.Max(Math.Sqrt(varr > 0 ? varr : 0.0), 1e-6);
                zn = sd * (Math.Log(MidAt(jj)) - Math.Log(MidAt(jj - 30))) / (sig * Math.Sqrt(30.0));
            }
        }
        o["xm_nq_z30"] = zn;
        // ---- levels at label jj
        double[] lr = lvRing[ij];
        string[] ln = new string[] { "lv_d_pdh", "lv_d_pdl", "lv_d_pdc", "lv_d_onh", "lv_d_onl", "lv_d_vwap", "lv_d_rth_hi", "lv_d_rth_lo" }; int[] li = new int[] { 2, 3, 4, 5, 6, 7, 8, 9 };
        for (int q = 0; q < 8; q++)
        {
            if (lr != null && (long)lr[0] == jj) { double last = lr[1]; double x = lr[li[q]]; o[ln[q]] = (!IsNaN(last) && !IsNaN(x)) ? last - x : NaN; }
            else o[ln[q]] = NaN;
        }
        o["rg_ratioU"] = RangeU; o["rg_ratioB"] = RangeB;
        // ---- 1-minute trade-price bars: S1 (efficiency ratio of 21 five-minute closes), S2 (range of the last two completed minutes)
        long t0 = ((s - 300) / 300) * 300; double[] cl = new double[21]; bool okb = true;
        for (int kq = 0; kq < 21; kq++)
        {
            long st = t0 - 300 * kq + 240; double[] v;
            if (!tm.TryGetValue(st, out v)) { okb = false; break; }
            cl[20 - kq] = v[2];
        }
        if (okb) { double dsum = 0.0; for (int q = 0; q < 20; q++) dsum += Math.Abs(cl[q + 1] - cl[q]); o["S1_er20"] = dsum > 0 ? Math.Abs(cl[20] - cl[0]) / dsum : 0.0; }
        else o["S1_er20"] = NaN;
        long m0 = (s / 60) * 60; double[] b1v; double[] b2v;
        if (tm.TryGetValue(m0 - 120, out b1v) && tm.TryGetValue(m0 - 60, out b2v)) o["S2_range2R"] = (Math.Max(b1v[0], b2v[0]) - Math.Min(b1v[1], b2v[1])) / R; else o["S2_range2R"] = NaN;
        // ---- S6-S9 from the exact print times strictly before the signal
        int[] fw = new int[] { 30, 60, 300 }; string[] fn = new string[] { "S6_flow30", "S7_flow60", "S8_flow300" };
        for (int q = 0; q < 3; q++)
        {
            double bu = 0.0; double se = 0.0;
            for (int p = prh; p < prT.Count; p++)
            {
                if (prT[p] > sigsec - fw[q] && prT[p] < sigsec) { if (prSide[p] > 0) bu += prSz[p]; else if (TrueFlow) se += prSz[p]; }
            }
            o[fn[q]] = (bu + se) > 0 ? sd * (bu - se) / (bu + se) : 0.0;
        }
        double v60 = 0.0; double v1800 = 0.0;
        for (int p = prh; p < prT.Count; p++) { if (prT[p] < sigsec) { if (prT[p] > sigsec - 60.0) v60 += prSz[p]; if (prT[p] > sigsec - 1800.0) v1800 += prSz[p]; } }
        v60 = v60 / 60.0; v1800 = v1800 / 1800.0;
        o["S9_volrate"] = v1800 > 0 ? Math.Min(v60 / v1800, 10.0) : 0.0;
        o["risk0_pts"] = R; o["target_R"] = targetR; o["side"] = sd;
        // ---- trails (read at the mid at label s) and moves
        long ms = (s / 60) * 60; AdvanceTrails(ms);
        double mi = MidAt(s); int[] sizes = new int[] { 1, 3, 5, 15 }; double agree = 0.0;
        double[] tside = new double[] { NaN, NaN, NaN, NaN }; double[] tdist = new double[] { NaN, NaN, NaN, NaN }; double[] tflip = new double[] { NaN, NaN, NaN, NaN };
        for (int q = 0; q < 4; q++)
        {
            LiveTrail tr = trails[q]; long bs = trailBs[q]; double ls = trailLastStart[q];
            bool v = !IsNaN(mi) && tr.hasLine && !IsNaN(ls) && (ms - ((long)ls + bs)) <= bs + 900;
            if (v)
            {
                tside[q] = (double)tr.trend; tdist[q] = tr.trend * (mi - tr.line) / R; tflip[q] = (double)(s - tr.flipEnd);
                if (tr.trend == side) agree += 1.0;
            }
        }
        for (int q = 0; q < 4; q++)
        {
            o["with_trail_" + sizes[q]] = !IsNaN(tside[q]) ? sd * tside[q] : NaN; o["dist_" + sizes[q]] = tdist[q]; o["flip_" + sizes[q]] = tflip[q];
        }
        LiveTrail t3 = trails[1];
        if (!IsNaN(tside[1]) && !IsNaN(t3.sma)) { o["avg_with"] = sd * (mi - t3.sma) / R; o["avg_side_with"] = sd * (mi > t3.sma ? 1.0 : (mi < t3.sma ? -1.0 : 0.0)); }
        else { o["avg_with"] = NaN; o["avg_side_with"] = NaN; }
        o["atr_rel"] = !IsNaN(tside[1]) ? t3.atr / R : NaN;
        o["agree_n"] = agree;
        long[] lags = new long[] { 300, 900, 3600 }; string[] vn = new string[] { "mv_sp5", "mv_sp15", "mv_sp60" };
        for (int q = 0; q < 3; q++) { double a = MidAt(s - lags[q]); o[vn[q]] = (!IsNaN(mi) && !IsNaN(a)) ? sd * (mi - a) / R : NaN; }
        for (int q = 0; q < books.Length; q++) o["bkk_" + books[q]] = (books[q] == book) ? 1.0 : 0.0;
        double[] res = new double[Names.Length];
        for (int q = 0; q < Names.Length; q++) res[q] = o[Names[q]];
        return res;
    }
}

```
