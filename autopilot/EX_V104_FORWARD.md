# EX_V104_FORWARD - forward out-of-sample check, Nov-Dec 2026 (INTERIM, 2026-12-04 07:20Z)

## 1. Feasibility (what can be run)
- The exact engine RUNS month 202611 (tested: Asia, London, NY AM sets landed, trades.parquet in runs_rf/<set>/202611/).
- The v102 event files already cover 2026-11-05..11-13 (last events 11-08..11-13 by book; 21 streams listed in the run notes): all 21 tested streams (Asia 7, London 6, NY AM 5, NY PM 4 incl. NP-BOND/NP-DOW whose files end 11-03 / 11-11) are no-L2 builds, so buildable from prints; NY-FIB and the Asia F2 books N0122 / N0083 and NP-BOND / NP-DOW have no KO pack by name (event files only). L2-dependent books (NYC17-type) cannot be rebuilt after 11-05 (L2 tables end 11-05).
- NOT yet built: events for 11-16..12-02 (needs the print extraction from raw mbp-10 'T' records, about 2 min per day, plus each book's trigger / filter code per pack); bars missing 11-02..11-04. So the forward window actually testable now is 2026-11-05..11-13 (7 trading days, about 1.5 weeks), not 4 weeks.
## 2. Exact rows landed 11-05..11-13 (tested v102 session sets, TG)
| session | trades | net | worst day |
|---|---|---|---|
| Asia | 53 | +2.65k | -10.3k (11-09 exit day: one full-stop cluster, then +11.1k on 11-10) |
| London | 38 | +0.09k | -3.6k (11-12) |
| NY AM (chop (a) cap 3) | 52 | +50.8k | -5.2k (11-11); +34.2k on 11-13 and +16.9k on 11-09 |
| NY PM | running (queued, not landed) | | |
Variants (v98, v100, chop off, NPA04, NY AM sizer 0.4) not yet run on 202611; replica comparison against relay live logs 11-06/09/10 not yet done. All numbers are weekly-scale, no p-values; one-and-a-half weeks.
## 3. Rules supported / contradicted
Too early: NY AM chop (a) cap 3 stack gave the +50.8k week; no rule has a contradicting week yet. Asia's -10.3k day on 11-09 is within the tested range (worst day -23.6k).
