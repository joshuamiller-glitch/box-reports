# ENTRY_INPUT_PARITY_HARNESS_WOPS_v4 (W-OPS; supersedes v1, v2 and v3 of this page; v4 changes the C# (csv.gz event files) and the Python twin (replay-folder converter): research only; nothing touches the execution server)
STATUS: THE C# HARNESS BELOW HAS NOT BEEN COMPILED (no mcs / mono / csc / dotnet on the research box; the relay has mono). It is plain C# 5 (no string interpolation, no null-conditional, no lambdas, no var, no LINQ); brace and paren balance checked by script. The Python twin of it DID run here (page ENTRY_INPUT_PARITY_CHECK_WOPS_v1.md holds the input-by-input table of EX-GATE's calculator on the derived folders).
## THE RELAY'S STEPS (no edit to EX-GATE's file is needed: v2 has an adapter for LiveInputCalc.cs AS POSTED)
1. Save the code block of section 1 as ParityHarness_v3.cs; save EX-GATE's two code blocks (LIVE_INPUT_CALC_CS_EXGATE_v1_part01.md and part02.md, concatenated in order) as LiveInputCalc.cs.
2. Compile: `mcs ParityHarness_v3.cs LiveInputCalc.cs -out:ph.exe`
3. Run: `mono ph.exe <parity folder> --session NY_AM` (or `--session ASIA`; optional `--tol tolerances.csv`; default = tolerances.csv inside the folder, else exact to 1e-9 relative).
4. Send any compile error line to W-OPS (harness) or EX-GATE (LiveInputCalc.cs) as printed. Exit code 0 only if every input matched on every case.
What the adapter does (class LiveInputAdapter, the only place that touches EX-GATE's class): converts the harness's double sizes / lots to the int arguments LiveInputCalc takes (rounded), passes OnTradeOpened (EX-GATE's extension) when the folder's events.csv has `U` rows, and returns his `Names` field as the interface's Names property. If the calculator is renamed or its constructor changes, only LiveInputAdapter and CalcAdapter.Make() change.
## What the harness does
Reads a parity folder, one subfolder per case with `events.csv` (kind,ticks,a..h; UTC .NET ticks; time ordered; P = NQ print price,size,aggressor +1/-1; Q = quote bidPx,bidSz,askPx,askSz; D = depth update side(0 bid / 1 ask),level 0..9,price,size; O = ES / RTY print market,price; U = trade opened session,book,side,entryTicks; T = closed trade session,book,side,entryTicks,exitTicks,lots,stopPts,realisedUsd), `signal.csv` (signalTicks,book,side,riskPts,targetR; empty = NaN) and `expected.csv` (name,value in the PACK'S ORDER; empty = NaN). A fresh calculator per case; every event with ticks < signalTicks is fed in file order (strictly causal); then Inputs(...) is compared input by input. NaN must match NaN; otherwise a value passes if |diff| <= abs_tol or relative diff (diff / max(1, |expected|)) <= rel_tol; default EXACT (1e-9 relative); `tolerances.csv` (name,abs_tol,rel_tol,note) states looser tolerances for inputs where the live version is a causal approximation (the note is printed). Also checked: input count, Names equal the pack's names in the pack's order, events time ordered. Table: input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched (k of N).
## Folders
- DERIVED folders (EX-NYPM's v2b for NY AM, EX-GATE's v2c for Asia) become harness folders with `python wops_parity_harness_twin.py convert <folder> <out> NY_AM|ASIA`: the prints keep their time, size and side but NO PRICE (price set to the per-second mid: approximation), quotes and synthetic depth levels come from the per-second book sums, ES / RTY from the per-second log prices. So the levels and anything price-based are NOT exercised faithfully there.
- REPLAY-GRADE folder (EX-NYPM's NYAM_ENTRY_PARITY_REPLAY_EXNYPM_v3: raw prints with price, quotes, depth, ES / RTY, earlier trades): it needs its own converter to events.csv (posted when the folder is packaged); its input_status.csv marks which inputs are REPLAY / REPLAY_TOL / REPLAY_SEEDED / SKIP; tolerance for tape300_nprints 8 percent.
## v4 changes
(1) C#: ParityHarness_v3.cs reads the events file as events.csv OR events.csv.gz and every other csv as plain or .gz alike (System.IO.Compression.GZipStream; mono has it); still plain C# 5, still NOT compiled here; the interface, the adapter for LiveInputCalc and the compile line are unchanged except the file name: `mcs ParityHarness_v3.cs LiveInputCalc.cs -out:ph.exe`. The C# reads an events file; it does NOT read the raw replay folder: `python wops_parity_harness_twin.py convert_replay <replay folder> <out folder>` makes events.csv / signal.csv / expected.csv per case from a replay-grade folder (prints with price, quotes, depth, ES / RTY, earlier trades Opened / Closed, expected_inputs csv; csv and csv.gz alike; the prior-RTH summary becomes two synthetic prints; the trail seed bars become synthetic quotes before the first quote; session NYAM is mapped to NY_AM). (2) Twin: convert_replay, a progress-free shard merge as in v3. (3) wops_trim_replay_case.py (section 5): the trimmer that made the mirror sets.
## Files (sha256 of each saved file must equal the value given)
1. ParityHarness_v3.cs (C# 5; sha256 f2a0ec2cd7bcc3eec018aca164b4be8a12fc331bf83630c7a33be87bf039df7a)
2. wops_parity_harness_twin.py (Python 3, standard library; sha256 6c11fe20e18e8cb225a7dbce183c8e6b7c448e15aee5d078b28b9cea957e261a)
3. wops_calc_adapter.py (sha256 1676f7249bfec7b6c7dd2aa0b7c56a27737e187c9712c0482416ca78b4da8ea8) and 4. wops_calc_adapter_v2.py (sha256 1ef45ddfb65445ccb0282eb4da685fa1cce5bfdfaa085b17dca0b80381e5dff7): adapters for EX-GATE's live_input_calc.py / live_input_calc_v2.py
5. wops_trim_replay_case.py (sha256 21f748521b7e446d8d4e83d3ae06d933528f72290b0f366637643babfca022ad)

## 1. ParityHarness_v3.cs
```csharp
// ParityHarness.cs  (W-OPS, order 2240Z). Plain C# 5, mono mcs, no packages. NOT COMPILED ON THE RESEARCH BOX (no mcs/mono there): see the page.
// v3 (adapter for EX-GATE's LiveInputCalc.cs AS POSTED: no edit to his file; csv and csv.gz event files alike: events.csv or events.csv.gz).
// The raw replay folders (prints, quotes, depth, ES / RTY, trades) are turned into events.csv by the python twin: `convert_replay`; this C# reads the events file, not the raw folder.
// Compile:  mcs ParityHarness_v3.cs LiveInputCalc.cs -out:ph.exe        Run:  mono ph.exe <parity folder> [--session NY_AM|ASIA] [--tol tolerances.csv]
// LiveInputAdapter wraps LiveInputCalc (constructor LiveInputCalc(string session)); any other calculator: write another adapter and change CalcAdapter.Make().
// Folder: one subfolder per case with events.csv, signal.csv, expected.csv (formats in the page / python twin docstring). Exit code 0 only if every input matched on every case.
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.IO.Compression;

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

public interface ITradeOpened { void OnTradeOpened(string session, string book, int side, long entryTime); }   // EX-GATE extension (desk-state inputs)

// Wraps EX-GATE's LiveInputCalc as posted (int sizes / lots, Names is a field there, OnTradeOpened extra).
public class LiveInputAdapter : IEntryInputs, ITradeOpened
{
    LiveInputCalc c;
    public LiveInputAdapter(string session) { c = new LiveInputCalc(session); }
    public void OnNqPrint(long time, double price, double size, int aggressor) { c.OnNqPrint(time, price, (int)Math.Round(size), aggressor); }
    public void OnNqQuote(long time, double bidPrice, double bidSize, double askPrice, double askSize) { c.OnNqQuote(time, bidPrice, (int)Math.Round(bidSize), askPrice, (int)Math.Round(askSize)); }
    public void OnNqDepth(long time, int side, int level, double price, double size) { c.OnNqDepth(time, side, level, price, (int)Math.Round(size)); }
    public void OnOtherPrint(string market, long time, double price) { c.OnOtherPrint(market, time, price); }
    public void OnTradeClosed(string session, string book, int side, long entryTime, long exitTime, double lots, double stopPts, double realisedUsd) { c.OnTradeClosed(session, book, side, entryTime, exitTime, (int)Math.Round(lots), stopPts, realisedUsd); }
    public void OnTradeOpened(string session, string book, int side, long entryTime) { c.OnTradeOpened(session, book, side, entryTime); }
    public double[] Inputs(long signalTime, string book, int side, double riskPts, double targetR) { return c.Inputs(signalTime, book, side, riskPts, targetR); }
    public string[] Names { get { return c.Names; } }
}

public static class CalcAdapter
{
    public static string Session = "NY_AM";
    public static IEntryInputs Make() { return new LiveInputAdapter(Session); }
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

    // v3: plain csv or gzip (.gz) alike (System.IO.Compression.GZipStream; mono has it)
    static TextReader OpenText(string path)
    {
        FileStream fs = new FileStream(path, FileMode.Open, FileAccess.Read);
        if (path.EndsWith(".gz")) return new StreamReader(new GZipStream(fs, CompressionMode.Decompress));
        return new StreamReader(fs);
    }

    static string Pick(string dir, string name)   // name.csv or name.csv.gz
    {
        string p = Path.Combine(dir, name);
        if (File.Exists(p)) return p;
        return p + ".gz";
    }

    static List<string[]> ReadCsv(string path)   // no quoted commas are used in these files
    {
        List<string[]> rows = new List<string[]>();
        using (TextReader r = OpenText(path))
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
        if (args.Length < 1) { Console.WriteLine("usage: mono ph.exe <parity folder> [--session NY_AM|ASIA] [--tol tolerances.csv]"); return 2; }
        string folder = args[0];
        string tolPath = Path.Combine(folder, "tolerances.csv");
        for (int a = 1; a + 1 < args.Length; a++)
        {
            if (args[a] == "--session") CalcAdapter.Session = args[a + 1];
            if (args[a] == "--tol") tolPath = args[a + 1];
        }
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
            List<string[]> ev = ReadCsv(Pick(dir, "events.csv"));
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
                else if (k == "U") { ITradeOpened to = calc as ITradeOpened; if (to != null) to.OnTradeOpened(r[2], r[3], (int)Num(r[4]), long.Parse(r[5], IC)); }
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
  convert:  python wops_parity_harness_twin.py convert <parity_folder> <out_folder> [NY_AM|ASIA]      (makes events.csv / signal.csv / expected.csv per case from the EX-NYPM v2b folder; DERIVED events, see the page)
  run:      python wops_parity_harness_twin.py run <parity_folder> <calc_module.py> [tolerances.csv]
Folder format (one subfolder per case): events.csv  signal.csv  expected.csv ; tolerances.csv optional (name,abs_tol,rel_tol,note); default = exact to 1e-9 relative.
events.csv header: kind,ticks,a,b,c,d,e,f,g,h  (UTC .NET ticks, time ordered, file order breaks ties)
  P ticks,price,size,aggressor(+1/-1)          Q ticks,bidPx,bidSz,askPx,askSz     D ticks,side(0 bid/1 ask),level,price,size
  O ticks,market(ES|RTY),price                 U ticks=entry,session,book,side,entryTicks (optional OnTradeOpened, EX-GATE extension)   T ticks=exit,session,book,side,entryTicks,exitTicks,lots,stopPts,realisedUsd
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
        elif k == 'D': calc.OnNqDepth(t, int(r[2]), int(r[3]), num(r[4]), num(r[5]))
        elif k == 'O': calc.OnOtherPrint(r[2], t, num(r[3]))
        elif k == 'U':
            if hasattr(calc, 'OnTradeOpened'): calc.OnTradeOpened(r[2], r[3], int(r[4]), int(r[5]))
        elif k == 'T': calc.OnTradeClosed(r[2], r[3], int(r[4]), int(r[5]), int(r[6]), num(r[7]), num(r[8]), num(r[9]))
        n += 1
    got = calc.Inputs(st, sig['book'], int(sig['side']), num(sig['riskPts']), num(sig['targetR']))
    exp = [(r['name'], num(r['value'])) for r in csv.DictReader(open(os.path.join(d, 'expected.csv')))]
    return exp, list(got), list(calc.Names), n
def merge(files):
    import json
    stat = {}; order = []; problems = []; ncases = 0; tol = {}
    for f in files:
        j = json.load(open(f)); ncases += j['cases']; problems += j['problems']; tol.update({k: tuple(v) for k, v in j['tol'].items()})
        for nm in j['order']:
            s = j['stat'][nm]
            if nm not in stat: stat[nm] = {'n': 0, 'ok': 0, 'worst_abs': 0.0, 'worst_rel': 0.0, 'nan_mismatch': 0}; order.append(nm)
            d = stat[nm]; d['n'] += s['n']; d['ok'] += s['ok']; d['nan_mismatch'] += s['nan_mismatch']; d['worst_abs'] = max(d['worst_abs'], s['worst_abs']); d['worst_rel'] = max(d['worst_rel'], s['worst_rel'])
    print('PARITY HARNESS RESULT (python twin, merged from %d shards): %d cases, %d inputs' % (len(files), ncases, len(order)))
    print('input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched')
    for nm in order:
        s = stat[nm]; flag = '' if s['ok'] == s['n'] else '  <-- NOT MATCHED'
        print('%s | %s | %.3g | %.3g | %d | %d of %d%s' % (nm, 'exact' if nm not in tol else 'tolerance %s' % (tol[nm],), s['worst_abs'], s['worst_rel'], s['nan_mismatch'], s['ok'], s['n'], flag))
    for p in problems: print('PROBLEM', p)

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
    if os.environ.get('WOPS_STATS_JSON'):
        import json
        json.dump({'cases': len(cases), 'order': order, 'stat': stat, 'problems': problems, 'tol': {k: list(v) for k, v in tol.items()}}, open(os.environ['WOPS_STATS_JSON'], 'w'))
        return 0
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
def convert(src, out, session='NY_AM'):
    """v2b / v2c folder -> events/signal/expected. DERIVED events (the folder holds no raw quotes / depth / ES-RTY prints): NQ prints as recorded (30 min only; NO price in the file:
    the price is set to the per-second mid at the print's label = APPROXIMATION), one quote per second (bid_px/ask_px, B1/A1), synthetic depth levels per second reproducing the
    cumulative sums B3/B5/B10 (level 1 = B3-B1 or B5-B1, level 3/5 ...; prices are placeholders), one ES / RTY price per second (exp of lp_es / lp_rty), trades from the desk file
    (OnTradeOpened at entry, OnTradeClosed at exit with lots 1, stopPts 1, realisedUsd = bare_R * 20)."""
    import json
    os.makedirs(out, exist_ok=True)
    for c in sorted(x for x in os.listdir(src) if os.path.isdir(os.path.join(src, x))):
        d = os.path.join(src, c); o = os.path.join(out, c); os.makedirs(o, exist_ok=True)
        ej = json.load(open(os.path.join(d, 'entry.json'))); sig_ns = int(ej['sig_ns'])
        sec = list(csv.DictReader(open(os.path.join(d, 'nq_seconds_sig-3700_to_sig.csv'))))
        midby = {}
        for r in sec: midby[int(r['sec_label'])] = float(r['mid'])
        ev = []
        for r in csv.DictReader(open(os.path.join(d, 'nq_prints_1800s_before_sig.csv'))):
            ns = int(r['ts']); t = ns // 100 + EPOCH_TICKS; lab = -((-ns) // 10**9); ag = 1 if r['side'] == '66' else -1
            px = midby.get(lab, midby.get(lab - 1, float('nan')))
            ev.append((t, 2, ['P', t, repr(px), r['sz'], ag]))
        has3 = 'B3' in sec[0]
        for r in sec:
            t = (int(r['sec_label']) * 10**9) // 100 + EPOCH_TICKS
            ev.append((t, 0, ['Q', t, r['bid_px'], r['B1'], r['ask_px'], r['A1']]))
            for sd, pre in ((0, 'B'), (1, 'A')):
                b1 = float(r[pre + '1']); b5 = float(r[pre + '5']); b10 = float(r[pre + '10'])
                lv = [(0, b1)]
                if has3:
                    b3 = float(r[pre + '3']); lv += [(1, b3 - b1), (3, b5 - b3), (5, b10 - b5)]
                else: lv += [(1, b5 - b1), (5, b10 - b5)]
                done = set()
                for L_, sz in lv:
                    done.add(L_); ev.append((t, 1, ['D', t, sd, L_, '', repr(sz)]))
                for L_ in range(10):
                    if L_ not in done: ev.append((t, 1, ['D', t, sd, L_, '', '0.0']))
            for m, col in (('ES', 'lp_es'), ('RTY', 'lp_rty')):
                if r[col] != '': ev.append((t, 3, ['O', t, m, repr(math.exp(float(r[col])))]))
        # TRAIL SEED: minute bars of the mid since the last reset that start BEFORE the per-second window: four synthetic quotes per bar (mid = O, H, L, C at seconds +0..+3)
        first_sec = int(sec[0]['sec_label']); sf = os.path.join(d, 'mid_minute_bars_since_last_reset.csv')
        if os.path.exists(sf):
            for r in csv.DictReader(open(sf)):
                bs = int(r['bar_start_s'])
                if bs + 60 > first_sec - 1: continue
                for k_, col in enumerate(('o', 'h', 'l', 'c')):
                    mid = float(r[col]); t = ((bs + k_) * 10**9) // 100 + EPOCH_TICKS
                    ev.append((t, 0, ['Q', t, repr(mid - 0.125), '1', repr(mid + 0.125), '1']))
        for r in csv.DictReader(open(os.path.join(d, 'desk_state_trades_same_day.csv'))):
            tx = int(r['exit_ns']) // 100 + EPOCH_TICKS; en = int(r['entry_ns']) // 100 + EPOCH_TICKS
            ev.append((en, 4, ['U', en, session, r['book'], r['side'], en]))
            ev.append((tx, 5, ['T', tx, session, r['book'], r['side'], en, tx, '1', '1', repr(float(r['bare_R']) * 20.0)]))
        ev.sort(key=lambda x: (x[0], x[1]))
        with open(os.path.join(o, 'events.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['kind', 'ticks', 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
            for t, _, row in ev: w.writerow(row)
        with open(os.path.join(o, 'signal.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['signalTicks', 'book', 'side', 'riskPts', 'targetR'])
            w.writerow([sig_ns // 100 + EPOCH_TICKS, ej['book'], ej['side'], ej['risk0_pts'], '' if ej.get('target_R') is None else ej['target_R']])
        fn = [x for x in os.listdir(d) if x.startswith('inputs_at_entry_')][0]
        row = list(csv.DictReader(open(os.path.join(d, fn))))[0]
        with open(os.path.join(o, 'expected.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['name', 'value'])
            for k, v in row.items():
                if k in ('book', 'entry_ns', 'sig_ns'): continue
                w.writerow([k, v])
    print('converted into', out)

def _opn(p):
    import gzip
    return gzip.open(p, 'rt', newline='') if p.endswith('.gz') else open(p, newline='')
def _find(d, prefix):
    for f in sorted(os.listdir(d)):
        if f.startswith(prefix) and (f.endswith('.csv') or f.endswith('.csv.gz')): return os.path.join(d, f)
    return None
def _sess(s): return {'NYAM': 'NY_AM', 'NYPM': 'NY_PM'}.get(s, s)
def convert_replay(src, out):
    """REPLAY-GRADE folder (raw prints with price, quotes, depth, ES / RTY prints, earlier trades, expected_inputs_NN.csv; csv or csv.gz alike) -> events / signal / expected.
    Globex-day prints are used only BEFORE the first print of the (last 65 min) NQ prints file, so nothing is counted twice; Globex and prior-RTH prints carry no aggressor (fed as -1: they
    are outside the tape windows). The prior-RTH SUMMARY (high / low) is injected as two synthetic size-1 prints inside that RTH if the full prior-RTH prints are not in the folder."""
    import json
    os.makedirs(out, exist_ok=True)
    for c in sorted(x for x in os.listdir(src) if os.path.isdir(os.path.join(src, x))):
        d = os.path.join(src, c); o = os.path.join(out, c); os.makedirs(o, exist_ok=True)
        ej = json.load(open(os.path.join(d, 'entry_v2b.json'))); sig_ns = int(ej['sig_ns']); ev = []
        tk = lambda ns: int(ns) // 100 + EPOCH_TICKS
        nq = _find(d, 'NQ_prints_') ; first_nq = None
        for f in sorted(os.listdir(d)):
            if f.startswith('NQ_prints_') and ('last65min' in f or '150min' in f):
                rd = csv.reader(_opn(os.path.join(d, f))); next(rd)
                for r in rd:
                    ns = int(r[0]); first_nq = ns if first_nq is None or ns < first_nq else first_nq
                    ev.append((tk(ns), 2, ['P', tk(ns), r[1], r[2], r[3]]))
        for f in sorted(os.listdir(d)):
            if f.startswith('NQ_prints_globex') or f.startswith('NQ_prints_prior_RTH_last'):
                rd = csv.reader(_opn(os.path.join(d, f))); next(rd)
                for r in rd:
                    ns = int(r[0])
                    if first_nq is not None and ns >= first_nq: continue
                    ev.append((tk(ns), 2, ['P', tk(ns), r[1], r[2], '-1']))
            if f.startswith('NQ_prints_prior_RTH_summary'):
                s = list(csv.DictReader(open(os.path.join(d, f))))[0]; f0 = int(s['first_ts_ns']) + 1000
                ev.append((tk(f0), 2, ['P', tk(f0), s['high'], '1', '-1'])); ev.append((tk(f0 + 1000), 2, ['P', tk(f0 + 1000), s['low'], '1', '-1']))
        for tag in ('ES', 'RTY'):
            p = _find(d, tag + '_prints_')
            if p:
                rd = csv.reader(_opn(p)); next(rd)
                for r in rd: ev.append((tk(r[0]), 3, ['O', tk(r[0]), tag, r[1]]))
        p = _find(d, 'NQ_quotes_top_of_book')
        rd = csv.reader(_opn(p)); next(rd)
        for r in rd: ev.append((tk(r[0]), 0, ['Q', tk(r[0]), repr(int(r[1]) / 1e9), r[2], repr(int(r[3]) / 1e9), r[4]]))
        p = _find(d, 'NQ_depth_per_level_updates')
        rd = csv.reader(_opn(p)); next(rd)
        for r in rd: ev.append((tk(r[0]), 1, ['D', tk(r[0]), '0' if r[1] == '66' else '1', r[2], repr(int(r[3]) / 1e9), r[4]]))
        sf = os.path.join(d, 'mid_minute_bars_since_last_reset.csv')   # TRAIL SEED before the first quote: four synthetic quotes per bar (mid = O, H, L, C)
        qs = [e[0] for e in ev if e[2][0] == 'Q']; q0 = min(qs) if qs else None
        if os.path.exists(sf) and q0 is not None:
            for r in csv.DictReader(open(sf)):
                bs = int(r['bar_start_s'])
                if tk(bs * 10**9 + 60 * 10**9) > q0 - 10**7: continue
                for k_, col in enumerate(('o', 'h', 'l', 'c')):
                    mid = float(r[col]); tt = tk((bs + k_) * 10**9); ev.append((tt, 0, ['Q', tt, repr(mid - 0.125), '1', repr(mid + 0.125), '1']))
        tf = os.path.join(d, 'earlier_trades_events_Opened_Closed.csv')
        if os.path.exists(tf):
            for r in csv.DictReader(open(tf)):
                if r['event'] == 'OnTradeOpened': ev.append((tk(r['time_ns']), 4, ['U', tk(r['time_ns']), _sess(r['session']), r['book'], r['side'], tk(r['entryTimeNs'])]))
                else: ev.append((tk(r['time_ns']), 5, ['T', tk(r['time_ns']), _sess(r['session']), r['book'], r['side'], tk(r['entryTimeNs']), tk(r['exitTimeNs']), r['lots'], r['stopPts'], r['realisedUsd']]))
        ev.sort(key=lambda x: (x[0], x[1]))
        with open(os.path.join(o, 'events.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['kind', 'ticks', 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
            for _t, _k, row in ev: w.writerow(row)
        with open(os.path.join(o, 'signal.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['signalTicks', 'book', 'side', 'riskPts', 'targetR'])
            w.writerow([tk(sig_ns), ej['book'], ej['side'], ej['risk0_pts'], '' if ej.get('target_R') is None else ej['target_R']])
        fn = [x for x in os.listdir(d) if x.startswith('expected_inputs_')][0]
        row = list(csv.DictReader(open(os.path.join(d, fn))))[0]
        with open(os.path.join(o, 'expected.csv'), 'w', newline='') as f:
            w = csv.writer(f); w.writerow(['name', 'value'])
            for k, v in row.items():
                if k in ('book', 'entry_ns', 'sig_ns'): continue
                w.writerow([k, v])
    print('converted (replay) into', out)
if __name__ == '__main__':
    a = sys.argv[1:]
    if len(a) >= 3 and a[0] == 'convert_replay': convert_replay(a[1], a[2])
    elif len(a) >= 3 and a[0] == 'convert': convert(a[1], a[2], a[3] if len(a) > 3 else 'NY_AM')
    elif len(a) >= 2 and a[0] == 'merge': merge(a[1:])
    elif len(a) >= 3 and a[0] == 'run': sys.exit(run(a[1], a[2], a[3] if len(a) > 3 else None))
    else: print(__doc__)
```

## 3. wops_calc_adapter.py
```python
"""Adapter so wops_parity_harness_twin.py can run EX-GATE's code/live_input_calc.py: session from env HARNESS_SESSION (NY_AM or ASIA)."""
import os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import live_input_calc
def make(): return live_input_calc.LiveInputCalc(os.environ.get('HARNESS_SESSION', 'NY_AM'))
```

## 4. wops_calc_adapter_v2.py
```python
"""Adapter for code/live_input_calc_v2.py (EX-GATE v2: sweeps rule, SweepsExact false by default): session from env HARNESS_SESSION."""
import os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import live_input_calc_v2 as M
def make(): return M.LiveInputCalc(os.environ.get('HARNESS_SESSION', 'NY_AM'))
```

## 5. wops_trim_replay_case.py
```python
#!/usr/bin/env python3
"""W-OPS: trim ONE replay-grade parity case to the mirror size cap (lead decision 23:3xZ). Reads gz or plain csv, writes csv.gz. Source case untouched.
usage: wops_trim_replay_case.py SRC_CASE_DIR DST_CASE_DIR
Trims: NQ / ES / RTY prints -> last 65 min before the signal; quotes -> last 10 min + the one quote row in force at the cut; depth -> last 70 s (state at the cut rebuilt by replaying the updates
from the file start and written as 'snapshot' rows, then the updates after the cut: the book state after the cut is identical to the full file; checked); Globex-day prints kept; prior-RTH prints -> a one-row
summary (first / last ts, high, low, last price, volume, n prints) PLUS the prints of the last 90 min of that RTH. Files not needed by the calculator (nq_seconds_*, nq_prints_1800s_*) are left out. Everything else is copied unchanged."""
import sys, os, gzip, csv, json, shutil, io
src, dst = sys.argv[1:3]; os.makedirs(dst, exist_ok=True)
def opn(p):
    return gzip.open(p, 'rt', newline='') if p.endswith('.gz') else open(p, newline='')
def find(prefix):
    for f in sorted(os.listdir(src)):
        if f.startswith(prefix) and (f.endswith('.csv') or f.endswith('.csv.gz')): return os.path.join(src, f)
    return None
sig = int(json.load(open(os.path.join(src, 'entry_v2b.json')))['sig_ns'])
def write(name, header, rows):
    with gzip.open(os.path.join(dst, name), 'wt', newline='', compresslevel=9) as f:
        w = csv.writer(f); w.writerow(header); n = 0
        for r in rows: w.writerow(r); n += 1
    return n
log = {}
for tag in ('NQ', 'ES', 'RTY'):
    p = find(tag + '_prints_150min'); 
    if not p: continue
    rd = csv.reader(opn(p)); h = next(rd); lo = sig - 3900 * 10**9
    log[tag + '_prints'] = write(tag + '_prints_last65min_before_signal.csv.gz', h, (r for r in rd if int(r[0]) >= lo))
p = find('NQ_quotes_top_of_book'); rd = csv.reader(opn(p)); h = next(rd); lo = sig - 600 * 10**9; last = None; keep = []
for r in rd:
    t = int(r[0])
    if t < lo: last = r
    else: keep.append(r)
if last is not None: keep.insert(0, last)
log['quotes'] = write('NQ_quotes_top_of_book_last10min.csv.gz', h, keep)
p = find('NQ_depth_per_level_updates'); rd = csv.reader(opn(p)); h = next(rd); cut = sig - 70 * 10**9
state = {}; after = []
for r in rd:
    t = int(r[0])
    if t < cut: state[(r[1], r[2])] = r
    else: after.append(r)
snap = [[str(cut), k[0], k[1], v[3], v[4], 'snapshot'] for k, v in sorted(state.items(), key=lambda kv: (kv[0][0], int(kv[0][1])))]
log['depth'] = write('NQ_depth_per_level_updates_last70s.csv.gz', h, snap + after)
# check: state after the full file = state after snap+after
a = {}
for r in snap + after: a[(r[1], r[2])] = (r[3], r[4])
rd = csv.reader(opn(p)); next(rd); b = {}
for r in rd: b[(r[1], r[2])] = (r[3], r[4])
log['depth_end_state_identical'] = (a == b)
p = find('NQ_prints_globex_day_start'); shutil.copy(p, os.path.join(dst, os.path.basename(p))) if p.endswith('.gz') else write('NQ_prints_globex_day_start_to_signal.csv.gz', *( (lambda rd: (next(rd), rd))(csv.reader(opn(p))) ))
p = find('NQ_prints_prior_RTH')
if p:
    rd = csv.reader(opn(p)); h = next(rd); rows = list(rd); ts = [int(r[0]) for r in rows]; px = [float(r[1]) for r in rows]; vol = sum(int(float(r[2])) for r in rows)
    with open(os.path.join(dst, 'NQ_prints_prior_RTH_summary.csv'), 'w', newline='') as f:
        w = csv.writer(f); w.writerow(['first_ts_ns', 'last_ts_ns', 'high', 'low', 'last_price', 'volume', 'n_prints', 'source_file'])
        w.writerow([min(ts), max(ts), max(px), min(px), px[ts.index(max(ts))], vol, len(rows), os.path.basename(p)])
    lo = max(ts) - 90 * 60 * 10**9
    log['prior_rth_last90min'] = write('NQ_prints_prior_RTH_last90min.csv.gz', h, (r for r in rows if int(r[0]) >= lo))
skip = ('nq_seconds_sig-3700', 'nq_prints_1800s')
for f in sorted(os.listdir(src)):
    full = os.path.join(src, f)
    if not os.path.isfile(full): continue
    if f.startswith(skip) or f in os.listdir(dst) or f.startswith(('NQ_', 'ES_', 'RTY_')): continue
    shutil.copy(full, os.path.join(dst, f))
json.dump(log, open(os.path.join(dst, 'trim_log_WOPS.json'), 'w'), indent=1); print(os.path.basename(src), log)
```
