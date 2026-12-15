# ENTRY_INPUT_PARITY_HARNESS_WOPS_v1 (W-OPS; order 2240Z; research only; nothing touches the execution server)
READ THIS FIRST. (1) THE C# HARNESS BELOW HAS NOT BEEN COMPILED: this research box has no mcs, mono, csc or dotnet (checked 22:38Z). It was written in plain C# 5 (no string interpolation, no ?., no =>, no var, no LINQ), brace/paren balance checked by script, and mirrors a PYTHON TWIN that DID run here. The relay (or any box with mono) must compile it: `mcs ParityHarness.cs <calculator>.cs -out:ph.exe`, then `mono ph.exe <parity folder>`. Report any compile error to W-OPS as a copyable line and I fix it at once. (2) The folder EX-NYPM's NYAM_ENTRY_PARITY_EXNYPM_v2b does NOT carry enough raw data for a replay of the whole calculator (list below): the harness runs on it only for the parts it carries; the table will show the rest as not matched, which is correct.

## What the harness does
Reads a parity folder, one subfolder per case with three files: `events.csv` (kind,ticks,a..h; UTC .NET ticks; time ordered; P = NQ print price,size,aggressor +1/-1; Q = quote bidPx,bidSz,askPx,askSz; D = depth update side(0 bid / 1 ask),level 0..9,price,size; O = ES / RTY print market,price; T = closed trade session,book,side,entryTicks,exitTicks,lots,stopPts,realisedUsd), `signal.csv` (signalTicks,book,side,riskPts,targetR; empty = NaN) and `expected.csv` (name,value in the PACK'S ORDER; empty = NaN). A fresh calculator object is made per case; every event with ticks < signalTicks is fed in file order (strictly causal); then Inputs(signalTime, book, side, riskPts, targetR) is compared with expected.csv input by input. Rule: NaN must match NaN; otherwise passes if |diff| <= abs_tol or relative diff (diff / max(1, |expected|)) <= rel_tol; default = EXACT to 1e-9 relative (arithmetic inputs); a `tolerances.csv` (name,abs_tol,rel_tol,note) in the folder, or given as 2nd argument, states a looser tolerance for inputs where the live version is a causal approximation (the note is printed in the table). Also checked: input count, Names equal to the pack's names in the pack's order, events time ordered. Result table: input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched (k of N). Exit code 0 only if everything matched.
Interface the calculator must have (order 2240Z; the class declares `: IEntryInputs`; ONE line to change in CalcAdapter.Make()): OnNqPrint(time, price, size, aggressor), OnNqQuote(time, bidPrice, bidSize, askPrice, askSize), OnNqDepth(time, side, level, price, size), OnOtherPrint(market, time, price), OnTradeClosed(session, book, side, entryTime, exitTime, lots, stopPts, realisedUsd), double[] Inputs(signalTime, book, side, riskPts, targetR), string[] Names. All times UTC .NET ticks (long).

## Tests of the harness itself (python twin, run on the box)
(a) Converted EX-NYPM's v2b folder (38 cases, 77 inputs each) with `convert`; (b) ran the twin against a test calculator that returns the pack's own values: 38 cases, 77 inputs, ALL INPUTS MATCHED (exit 0); (c) perturbed one input by 0.0004: that input shows "0 of 38 <-- NOT MATCHED", worst abs diff 0.0004, exit 1. So the comparison, the NaN rule, the name / count checks and the table work. This does NOT test any calculator: none has been posted yet (EX-GATE's trail part was not on the mirror at 22:41Z).

## WHAT THE v2b FOLDER LACKS FOR A FULL REPLAY (for EX-NYPM: please extend it under a NEW name, e.g. NYAM_ENTRY_PARITY_EXNYPM_v3)
The order asks for raw prints, quotes, depth updates and ES / RTY prints for at least the last 65 minutes before each signal, plus the day's earlier trades. v2b carries, per case: (1) nq_prints_1800s_before_sig.csv: only 30 minutes, and ONLY ts, sz, side: NO PRICE column (price-based inputs, the levels and the VWAP cannot be rebuilt from it); (2) nq_seconds_sig-3700_to_sig.csv: 3,700 seconds of DERIVED per-second arrays (mid, volumes, the book columns B1 A1 B5 A5 B10 A10 bid_px ask_px, lp_nq / lp_es / lp_rty log prices, C1_ / C2_ running sums, ages) on the replica grid: NOT raw quotes, NOT per-level depth updates, NOT ES / RTY prints (only per-second log prices); (3) feed_levels_rows_at_or_before_sig-1.csv and feed_range_rows_at_or_before_sig-1.csv: the LAST THREE ROWS of the box levels and range feeds (pdh, pdl, pdc, onh, onl, rth_hi, rth_lo, vwap; rg ratios), not the prints they are built from, and the range ratios are an external forecast; (4) mid_minute_bars_since_last_reset.csv: finished minute bars (a calculator must build these itself from the mid since the last gap of 3 h or more, so it needs the raw stream back to that reset: up to several hours, not 65 minutes); (5) nq_1m_bars_sig-9000s_to_sig.csv: 150 minutes of minute bars for S1 / S2 (the calculator needs 150 minutes of raw prints or bars); (6) desk_state_trades_same_day.csv: bare-replay exit class and bare R, NOT the OnTradeClosed fields (session, lots, stopPts, realisedUsd).
EXACT REQUEST per case (all in raw event time, ns or ticks, with price): (A) NQ prints with price, size, aggressor from the start of the TRAIL WARM-UP (the last gap of 3 h or more before the signal, at least 150 minutes) to signal - 1 s; (B) NQ top-of-book quote events (bid / ask price and size) over the same span; (C) NQ per-level depth updates (side, level 0..9, price, size) over the same span, plus a book snapshot at the span start; (D) ES and RTY prints (time, price) over the same span; (E) the level sources: NQ prints (with price) from the previous trading day's session open to the signal (prior-day high / low / close, overnight high / low, RTH high / low, VWAP) with the session rules written in the README, or, if the box levels feed is not built from prints, the feed's definition stated as an UNREPRODUCIBLE input to be given a tolerance; (F) the range-ratio inputs rg_ratioU / rg_ratioB: say whether a live process can compute them (they come from a forecast table that ends 2026-11-12); (G) the day's earlier closed trades in the OnTradeClosed form, or a stated mapping from the bare-replay fields; (H) the sweep counts (tape300_sweep_adv / _fav): the known non-reproducible case: give the live-causal definition and its tolerance. Until then the harness can only exercise: S3 / clock fields, the per-second trail and move group from the mid series, tape sums from the print sizes and sides, and DS_* from the trades.

## Files on this page (sha256 of each saved file must equal the value given)
1. ParityHarness.cs (C# 5; sha256 135c53906a889a0dc86a4c7b88bd956a730b6c46842d5ddbaa6769c0c690fad5)
2. wops_parity_harness_twin.py (Python 3 standard library; sha256 f7d54205737cbc8e1c15f263d6ddbd917140279094c055980f7349249605a602): `python wops_parity_harness_twin.py convert <v2b folder> <out folder>` makes events / signal / expected per case (DERIVED events: prints without price, one synthetic quote and ES / RTY price per second from the per-second columns, trades from the desk file); `run <folder> <calculator.py> [tolerances.csv]`. The calculator for the twin is a Python object with the same methods (module with make() or class EntryInputCalculator).

## 1. ParityHarness.cs
```csharp
// ParityHarness.cs  (W-OPS, order 2240Z). Plain C# 5, mono mcs, no packages. NOT COMPILED ON THE RESEARCH BOX (no mcs/mono there): see the page.
// Compile:  mcs ParityHarness.cs <the calculator .cs file(s)> -out:ph.exe        Run:  mono ph.exe <parity folder> [tolerances.csv]
// The calculator class must implement IEntryInputs (add ": IEntryInputs" to its class line) and be created in CalcAdapter.Make().
// Folder: one subfolder per case with events.csv, signal.csv, expected.csv (formats in the page / python twin docstring). Exit code 0 only if every input matched on every case.
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;

public interface IEntryInputs
{
    void OnNqPrint(long time, double price, double size, int aggressor);
    void OnNqQuote(long time, double bidPrice, double bidSize, double askPrice, double askSize);
    void OnNqDepth(long time, int side, int level, double price, double size);   // side 0 = bid, 1 = ask; level 0..9
    void OnOtherPrint(string market, long time, double price);                    // market "ES" or "RTY"
    void OnTradeClosed(string session, string book, int side, long entryTime, long exitTime, double lots, double stopPts, double realisedUsd);
    double[] Inputs(long signalTime, string book, int side, double riskPts, double targetR);
    string[] Names { get; }
}

public static class CalcAdapter
{
    // ONE LINE TO CHANGE: the class EX-GATE's calculator is called.
    public static IEntryInputs Make() { return new EntryInputCalculator(); }
}

public class Stat
{
    public int N; public int Ok; public int NanMismatch; public double WorstAbs; public double WorstRel;
}

public static class ParityHarness
{
    static readonly CultureInfo IC = CultureInfo.InvariantCulture;

    static double Num(string s)
    {
        if (s == null) return double.NaN;
        s = s.Trim();
        if (s.Length == 0 || s.ToLowerInvariant() == "nan") return double.NaN;
        return double.Parse(s, NumberStyles.Float, IC);
    }

    static List<string[]> ReadCsv(string path)   // no quoted commas are used in these files
    {
        List<string[]> rows = new List<string[]>();
        using (StreamReader r = new StreamReader(path))
        {
            string line;
            while ((line = r.ReadLine()) != null)
            {
                if (line.Length == 0) continue;
                rows.Add(line.Split(','));
            }
        }
        return rows;
    }

    public static int Main(string[] args)
    {
        if (args.Length < 1) { Console.WriteLine("usage: mono ph.exe <parity folder> [tolerances.csv]"); return 2; }
        string folder = args[0];
        string tolPath = args.Length > 1 ? args[1] : Path.Combine(folder, "tolerances.csv");
        Dictionary<string, double[]> tol = new Dictionary<string, double[]>();
        Dictionary<string, string> tolNote = new Dictionary<string, string>();
        if (File.Exists(tolPath))
        {
            List<string[]> t = ReadCsv(tolPath);
            for (int i = 1; i < t.Count; i++)
            {
                tol[t[i][0]] = new double[] { Num(t[i][1]), Num(t[i][2]) };
                tolNote[t[i][0]] = t[i].Length > 3 ? t[i][3] : "";
            }
        }
        string[] cases = Directory.GetDirectories(folder);
        Array.Sort(cases, StringComparer.Ordinal);
        Dictionary<string, Stat> stat = new Dictionary<string, Stat>();
        List<string> order = new List<string>();
        List<string> problems = new List<string>();
        int ncases = 0;
        foreach (string dir in cases)
        {
            string cname = Path.GetFileName(dir);
            if (!File.Exists(Path.Combine(dir, "signal.csv"))) continue;
            ncases++;
            IEntryInputs calc = CalcAdapter.Make();           // a fresh calculator per case
            List<string[]> sig = ReadCsv(Path.Combine(dir, "signal.csv"));
            long st = long.Parse(sig[1][0], IC);
            string book = sig[1][1]; int side = int.Parse(sig[1][2], IC);
            double risk = Num(sig[1][3]); double targetR = sig[1].Length > 4 ? Num(sig[1][4]) : double.NaN;
            List<string[]> ev = ReadCsv(Path.Combine(dir, "events.csv"));
            long lastT = long.MinValue;
            for (int i = 1; i < ev.Count; i++)
            {
                string[] r = ev[i];
                long t = long.Parse(r[1], IC);
                if (t >= st) continue;                          // causality: only events strictly before the signal time
                if (t < lastT) problems.Add(cname + ": events.csv is not time ordered at row " + (i + 1));
                lastT = t;
                string k = r[0];
                if (k == "P") calc.OnNqPrint(t, Num(r[2]), Num(r[3]), (int)Num(r[4]));
                else if (k == "Q") calc.OnNqQuote(t, Num(r[2]), Num(r[3]), Num(r[4]), Num(r[5]));
                else if (k == "D") calc.OnNqDepth(t, (int)Num(r[2]), (int)Num(r[3]), Num(r[4]), Num(r[5]));
                else if (k == "O") calc.OnOtherPrint(r[2], t, Num(r[3]));
                else if (k == "T") calc.OnTradeClosed(r[2], r[3], (int)Num(r[4]), long.Parse(r[5], IC), long.Parse(r[6], IC), Num(r[7]), Num(r[8]), Num(r[9]));
                else problems.Add(cname + ": unknown event kind " + k);
            }
            double[] got = calc.Inputs(st, book, side, risk, targetR);
            string[] names = calc.Names;
            List<string[]> ex = ReadCsv(Path.Combine(dir, "expected.csv"));
            int nexp = ex.Count - 1;
            if (got == null || got.Length != nexp || names == null || names.Length != nexp)
                problems.Add(cname + ": input count differs: got " + (got == null ? -1 : got.Length) + ", names " + (names == null ? -1 : names.Length) + ", pack " + nexp);
            for (int i = 0; i < nexp; i++)
            {
                string nm = ex[i + 1][0];
                double ev0 = Num(ex[i + 1].Length > 1 ? ex[i + 1][1] : "");
                if (got == null || i >= got.Length) break;
                if (names != null && i < names.Length && names[i] != nm) problems.Add(cname + ": name " + i + " is " + names[i] + ", pack says " + nm);
                double gv = got[i];
                Stat s;
                if (!stat.TryGetValue(nm, out s)) { s = new Stat(); stat[nm] = s; order.Add(nm); }
                double at = 0.0, rt = 1e-9;
                double[] tv;
                if (tol.TryGetValue(nm, out tv)) { at = tv[0]; rt = tv[1]; }
                s.N++;
                bool en = double.IsNaN(ev0), gn = double.IsNaN(gv);
                if (en || gn)
                {
                    if (en && gn) s.Ok++; else s.NanMismatch++;
                    continue;
                }
                double da = Math.Abs(gv - ev0);
                double dr = da / Math.Max(1.0, Math.Abs(ev0));
                if (da > s.WorstAbs) s.WorstAbs = da;
                if (dr > s.WorstRel) s.WorstRel = dr;
                if (da <= at || dr <= rt) s.Ok++;
            }
        }
        Console.WriteLine("PARITY HARNESS RESULT (C#): " + ncases + " cases, " + order.Count + " inputs");
        Console.WriteLine("input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched");
        bool allOk = true;
        foreach (string nm in order)
        {
            Stat s = stat[nm];
            string tdesc = "exact";
            double[] tv;
            if (tol.TryGetValue(nm, out tv)) tdesc = "abs " + tv[0].ToString("R", IC) + " rel " + tv[1].ToString("R", IC) + " " + tolNote[nm];
            string flag = (s.Ok == s.N) ? "" : "  <-- NOT MATCHED";
            if (flag.Length > 0) allOk = false;
            Console.WriteLine(nm + " | " + tdesc + " | " + s.WorstAbs.ToString("R", IC) + " | " + s.WorstRel.ToString("R", IC) + " | " + s.NanMismatch + " | " + s.Ok + " of " + s.N + flag);
        }
        foreach (string p in problems) Console.WriteLine("PROBLEM " + p);
        bool good = allOk && problems.Count == 0;
        Console.WriteLine(good ? "ALL INPUTS MATCHED ON ALL CASES" : "NOT ALL MATCHED");
        return good ? 0 : 1;
    }
}
```

## 2. wops_parity_harness_twin.py
```python
#!/usr/bin/env python3
"""W-OPS parity harness, PYTHON TWIN of ParityHarness.cs (same folder format, same comparison rules, same result table).
Runs here because this box has no C# compiler. A calculator is any Python object with the methods of the order 2240Z interface
(OnNqPrint, OnNqQuote, OnNqDepth, OnOtherPrint, OnTradeClosed, Inputs, Names) - used only to test the harness itself or a Python port.
usage:
  convert:  python wops_parity_harness_twin.py convert <v2b_parity_folder> <out_folder>      (makes events.csv / signal.csv / expected.csv per case from the EX-NYPM v2b folder; DERIVED events, see the page)
  run:      python wops_parity_harness_twin.py run <parity_folder> <calc_module.py> [tolerances.csv]
Folder format (one subfolder per case): events.csv  signal.csv  expected.csv ; tolerances.csv optional (name,abs_tol,rel_tol,note); default = exact to 1e-9 relative.
events.csv header: kind,ticks,a,b,c,d,e,f,g,h  (UTC .NET ticks, time ordered, file order breaks ties)
  P ticks,price,size,aggressor(+1/-1)          Q ticks,bidPx,bidSz,askPx,askSz     D ticks,side(0 bid/1 ask),level,price,size
  O ticks,market(ES|RTY),price                 T ticks=exit,session,book,side,entryTicks,exitTicks,lots,stopPts,realisedUsd
signal.csv: signalTicks,book,side,riskPts,targetR(empty = NaN).  expected.csv: name,value (empty/nan = NaN), pack order.
Causality: only events with ticks < signalTicks are fed (the calculator is asked at the signal time).
"""
import csv, os, sys, math, importlib.util
EPOCH_TICKS = 621355968000000000
def num(s):
    s = (s or '').strip()
    if s == '' or s.lower() == 'nan': return float('nan')
    return float(s)
def load_calc(path):
    spec = importlib.util.spec_from_file_location('calcmod', path); m = importlib.util.module_from_spec(spec); spec.loader.exec_module(m)
    return m.make() if hasattr(m, 'make') else m.EntryInputCalculator()
def read_events(p):
    with open(p, newline='') as f:
        rd = csv.reader(f); next(rd)
        for r in rd:
            if r: yield r
def run_case(calc, d):
    sig = list(csv.DictReader(open(os.path.join(d, 'signal.csv'))))[0]
    st = int(sig['signalTicks']); n = 0
    for r in read_events(os.path.join(d, 'events.csv')):
        k = r[0]; t = int(r[1])
        if t >= st: continue
        if k == 'P': calc.OnNqPrint(t, num(r[2]), num(r[3]), int(float(r[4])))
        elif k == 'Q': calc.OnNqQuote(t, num(r[2]), num(r[3]), num(r[4]), num(r[5]))
        elif k == 'D': calc.OnNqDepth(t, int(r[2]), int(r[3]), float(r[4]), float(r[5]))
        elif k == 'O': calc.OnOtherPrint(r[2], t, num(r[3]))
        elif k == 'T': calc.OnTradeClosed(r[2], r[3], int(r[4]), int(r[5]), int(r[6]), num(r[7]), num(r[8]), num(r[9]))
        n += 1
    got = calc.Inputs(st, sig['book'], int(sig['side']), num(sig['riskPts']), num(sig['targetR']))
    exp = [(r['name'], num(r['value'])) for r in csv.DictReader(open(os.path.join(d, 'expected.csv')))]
    return exp, list(got), list(calc.Names), n
def run(folder, calcpath, tolpath=None):
    tol = {}
    tp = tolpath or os.path.join(folder, 'tolerances.csv')
    if os.path.exists(tp):
        for r in csv.DictReader(open(tp)): tol[r['name']] = (num(r['abs_tol']), num(r['rel_tol']), r.get('note', ''))
    cases = sorted(x for x in os.listdir(folder) if os.path.isdir(os.path.join(folder, x)))
    stat = {}; order = []; problems = []
    for c in cases:
        calc = load_calc(calcpath)   # fresh calculator per case
        exp, got, names, nev = run_case(calc, os.path.join(folder, c))
        if len(got) != len(exp) or len(names) != len(exp): problems.append('%s: input count got %d names %d expected %d' % (c, len(got), len(names), len(exp)))
        for i, (nm, ev) in enumerate(exp):
            if i >= len(got): break
            if i < len(names) and names[i] != nm: problems.append('%s: name %d is %s, pack says %s' % (c, i, names[i], nm))
            gv = got[i]; s = stat.setdefault(nm, {'n': 0, 'ok': 0, 'worst_abs': 0.0, 'worst_rel': 0.0, 'nan_mismatch': 0}); 
            if nm not in order: order.append(nm)
            at, rt, _ = tol.get(nm, (0.0, 1e-9, 'exact'))
            s['n'] += 1
            if math.isnan(ev) or math.isnan(gv):
                if math.isnan(ev) and math.isnan(gv): s['ok'] += 1
                else: s['nan_mismatch'] += 1
                continue
            da = abs(gv - ev); dr = da / max(1.0, abs(ev))
            s['worst_abs'] = max(s['worst_abs'], da); s['worst_rel'] = max(s['worst_rel'], dr)
            if da <= at or dr <= rt: s['ok'] += 1
    print('PARITY HARNESS RESULT (python twin): %d cases, %d inputs' % (len(cases), len(order)))
    print('input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched')
    allok = True
    for nm in order:
        s = stat[nm]; at, rt, note = tol.get(nm, (0.0, 1e-9, 'exact'))
        flag = '' if s['ok'] == s['n'] else '  <-- NOT MATCHED'
        if flag: allok = False
        print('%s | %s | %.3g | %.3g | %d | %d of %d%s' % (nm, ('exact' if nm not in tol else 'abs %g rel %g %s' % (at, rt, note)), s['worst_abs'], s['worst_rel'], s['nan_mismatch'], s['ok'], s['n'], flag))
    for p in problems: print('PROBLEM', p)
    print('ALL INPUTS MATCHED ON ALL CASES' if allok and not problems else 'NOT ALL MATCHED')
    return 0 if allok and not problems else 1
def convert(src, out):
    """v2b folder -> events/signal/expected. DERIVED events: prints as recorded (30 min only), one synthetic quote per second from the per-second book columns,
    one synthetic ES / RTY print per second from lp_es / lp_rty (price = exp(lp)); no depth updates exist in v2b (see the page: what is missing)."""
    os.makedirs(out, exist_ok=True)
    for c in sorted(x for x in os.listdir(src) if os.path.isdir(os.path.join(src, x))):
        d = os.path.join(src, c); o = os.path.join(out, c); os.makedirs(o, exist_ok=True)
        ej = __import__('json').load(open(os.path.join(d, 'entry.json'))); sig_ns = int(ej['sig_ns'])
        ev = []
        for r in csv.DictReader(open(os.path.join(d, 'nq_prints_1800s_before_sig.csv'))):
            t = int(r['ts']) // 100 + EPOCH_TICKS; ag = 1 if r['side'] == '66' else -1
            ev.append((t, 0, ['P', t, '', r['sz'], ag]))
        for r in csv.DictReader(open(os.path.join(d, 'nq_seconds_sig-3700_to_sig.csv'))):
            t = (int(r['sec_label']) * 10**9) // 100 + EPOCH_TICKS
            ev.append((t, 1, ['Q', t, r['bid_px'], r['B1'], r['ask_px'], r['A1']]))
            for m, col in (('ES', 'lp_es'), ('RTY', 'lp_rty')):
                if r[col] != '': ev.append((t, 2, ['O', t, m, repr(math.exp(float(r[col])))]))
        ev.sort(key=lambda x: (x[0], x[1]))
        with open(os.path.join(o, 'events.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['kind', 'ticks', 'a', 'b', 'c', 'd', 'e'])
            for t, _, row in ev:
                if row[0] == 'P': w.writerow(['P', row[1], '', row[3], row[4]])    # price unknown in v2b prints file (no price column): left empty
                else: w.writerow(row)
            for r in csv.DictReader(open(os.path.join(d, 'desk_state_trades_same_day.csv'))):
                t = int(r['exit_ns']) // 100 + EPOCH_TICKS; en = int(r['entry_ns']) // 100 + EPOCH_TICKS
                w.writerow(['T', t, 'NY_AM', r['book'], r['side'], en, t, '', '', ''])
        with open(os.path.join(o, 'signal.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['signalTicks', 'book', 'side', 'riskPts', 'targetR'])
            w.writerow([sig_ns // 100 + EPOCH_TICKS, ej['book'], ej['side'], ej['risk0_pts'], '' if ej.get('target_R') is None else ej['target_R']])
        row = list(csv.DictReader(open(os.path.join(d, 'inputs_at_entry_77.csv'))))[0]
        with open(os.path.join(o, 'expected.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['name', 'value'])
            for k, v in row.items():
                if k in ('book', 'entry_ns', 'sig_ns'): continue
                w.writerow([k, v])
    print('converted into', out)
if __name__ == '__main__':
    a = sys.argv[1:]
    if len(a) >= 3 and a[0] == 'convert': convert(a[1], a[2])
    elif len(a) >= 3 and a[0] == 'run': sys.exit(run(a[1], a[2], a[3] if len(a) > 3 else None))
    else: print(__doc__)
```
