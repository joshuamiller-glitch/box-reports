# SCORES_FILE_USE: how scores_NQ.csv and events_NQ.csv are read after the first live week (W-OPS, with EX-LON and EX-NYPM reads; written 12 Dec 2026 BEFORE any live data; research only; nothing here changes an order, a key, a bundle or a rule)

The week-2 verdict is fixed here. Numbers below are decided now and are not to be moved after the data is seen. First live week starts Sun 13 Dec 23:00Z; reads happen after week 1 (Sun 20 Dec) and the verdict after week 2 (Sun 27 Dec). Bundle: bundle_v006_small (SHA-256 of SHA256SUMS 25e64a85...0e94), one price rule for every set.

## 0. What the files hold
- scores_NQ.csv: one row per answer: utc, build, book, entry_utc, target, t, ensemble, latency_ms, the answer (ensemble, band, missing-input count, each model's calibrated probability) and the inputs as sent.
- events_NQ.csv: the size log (lots plan / cap / clip, flags) and one line per manager action (rule, open, best, held, target, stop in force, lots, dollars).
- Rows are correlated: about 24.6 scored rows per trade (EX-NYPM), so 1,500-2,300 rows a week rest on about 50-90 NY trades and about 95-115 Asia/London trades. EVERY test below counts TRADES (one per trade per target, at its first scored row or at a fixed t), never rows.
- The models are SHADOW scorers. No score acts unless Josh sets the M1 threshold (ships at 0 = off). The bundle's labels are bracket exits, not the live keys' exits: the bundle's own AUC is a reference, not a promise.

## 1. (a) PARITY AUDIT (week 1; pass/fail, no judgement)
1. Draw 100 random score rows (seed fixed: 20261220, sorted by utc, rows spread over Asia, London, NY AM, NY PM; at least 10 per set that has rows).
2. Rebuild each row's inputs from the NQ print tape: decision time = the strategy's own fill print time + t; entry price = the fill print; price now = the last print at or before the decision time; best/worst over every print from the fill print (SMALL_FEATURE_BOOK_v4, rule as in SMALL_PARITY_CASES_v3/v4). Constants from the bundle table: Asia/London use the TRAINED pace M (KO-FIB 35, KO-RVWB 35, KO-V3B16 64; every other book equals the live table); NY age is seconds.
3. Tolerance as in v4: Asia/London and NY open/best/worst agree to within one tick (0.25 pt) on at least 95% of rows; any row off by more than 1.25 pt is listed with its cause (fast second, fill print choice). Systematic offset in one book = a defect.
4. Re-score with the reference evaluator (bundle_eval.py): z within 2e-5, p within 1e-5 of the logged values on every row (the bundle's own test-vector tolerance). One failing row = a defect to report, the set's scores are marked UNTRUSTED for that week.
5. Also check: missing-input count is 0 on all but a stated list of rows; latency_ms median and p99 reported; out-of-set books (NY-RSI, NP-WICK, konmd03, KO-NMU10) carry no score or are marked out of set; the best >= T/6 gate for NY uses the table T (NP-BOND 20, NY-FIB 20, NY-OFI/NP-DELTA/NY-BOLL/konmc01 10, NP-DOW/NY-EMA/konma04/KO-NK2 6.7, NY-NODE 5, KO-NPA04 4.2).

## 2. (b) THE MODEL READ
**Reference numbers (bundle hold-out, mean of four calibrated models):** Asia/London a_rest_worse about 0.66-0.67, b_stop_before_target about 0.79; NY a 0.667, b 0.748 (v006).
**Week 1-2 reads (descriptive; they cannot pass a bar):**
- AUC by target on the week's closed trades (rest-worse / stop-before-target defined on the actual bracket continuation from the tape, since the live exits are keyed), one score per trade per t-bucket, against the bundle's live-row AUC. Bootstrap by trade; report the 90% interval. Hanley-McNeil standard error for AUC 0.65: about 0.078 with 50 trades, 0.055 with 100, 0.039 with 200, 0.027 with 400. One week of Asia/London (about 100 trades) can only say "AUC clearly above 0.5" (z about 2.7 if it is really 0.65), never "equal to the bundle".
- Calibration by band: reliability table in 0.1 steps of the ensemble probability, observed rate against mean predicted, counts per bin; bins under 15 trades are shown but not judged.

**THE BAR (same as the relay's 0125Z bar; a band is allowed to ACT only if ALL THREE hold; fixed now):**
1. TIMING vs RANDOM SECONDS: when the band fires on a trade, the outcome of acting (the original-bracket continuation after that second, in dollars per lot, for the action the band proposes) beats the same action taken at random seconds within the same trades at the same firing rate (1,000 random draws; the model must be in the top 5% of the draws on mean dollars per lot and on the share of trades improved).
2. vs A FIXED PLAIN TRIGGER on the unselected window: beats the best single plain rule of the same action (for example the half-stop / give-back / time rule already live, same firing rate) on the unselected (not-used-to-pick) window, same dollar measure.
3. THE LIVE RECORD: the same sign and at least half the size on the live weeks, with no single week carrying more than 40% of the total gain.
**Events needed (n = distinct TRADES where the band acted), decided now:**
- To see a win-rate advantage of +15 points over a 50% baseline at 80% power one-sided 5%: about 66 acted trades; +10 points: about 150; +20 points: about 36. THE BAR USES n >= 70 ACTED TRADES PER BOOK-GROUP AND BAND (Asia, London, NY AM, NY PM separately) AND AT LEAST 3 WEEKS. Below that: "NO VERDICT" (never "pass").
- Expected supply: one week gives about 100 Asia/London and 50-90 NY trades before a band filter; a band that acts on 20% of them gives 20-40 acted trades a week. So THE EARLIEST POSSIBLE PASS IS WEEK 3-4, NOT WEEK 2. THE WEEK-2 VERDICT IS "continue shadow", "defect" or "stop scoring that set" (see below); it is never "turn a band on".
- Stop-scoring rule (week 2): a set whose AUC interval after 100+ trades lies wholly below 0.55, or whose calibration is off by more than 0.15 in the bins holding most trades, is flagged for retrain; the weekly retrain should relabel on the keys' exits using the shadow log.
- M1 (Josh's threshold, KO-FIB drawdown rule paid in runners): stays at 0 unless he sets it; its value is NOT read in weeks 1-2.

## 3. (c) THE MANAGER N1-N3 READS (events_NQ.csv; one line per action)
Everything is rebuilt from the tape using the action second: the original-bracket continuation = from the entry print, the original stop (-R) and target (+T) in force, lots open at the action, to the first print that hits either, at most session end + 60 min (NY: to the bell 21:00Z). It is an UPPER BOUND on a rule's cost. Worked examples in EXLON_SCORES_READS.md (KO-RVWB SHORT 18 lots, 11 Dec, NeverWorked close at -13,945; continuation stop -21,687; saved +7,742) and EXNYPM (NP-BOND 3 Dec, partial saved 140 dollars at 4 lots).
- **N1 time rules (EX-LON's rule; ONE RULE: ratio 1.30, not 1.5):** per session, London first. After at least 2 weeks AND at least 10 time-rule closes in that session, remove only if ALL hold: bracket-saved/ bracket-lost ratio Sb/Lb >= 1.30; net (Sb - Lb) >= 0.2 x the closes' losses; substituted weekly drawdown no worse by more than 10%; worst day no worse by more than 5k. Keep if Sb/Lb < 1.15; between 1.15 and 1.30 extend to week 6. London sees about 1.1 closes a week: cannot be decided in 2 weeks. Asia about 5.5 a week: first read at week 2 if 10 closes.
- **N2 half stop (mine):** removal only if cost > 1.5 x saved over at least 40 events AND at least 2 weeks AND the exact equal-income verdict (EX-GATE engine) is below the cap-only line. The week-2 read is only the cost/saved table.
- **N3 partial on NY PM (EX-NYPM's rule):** per event bound cost = sold lots x 20 x (continuation points - sale points); positive = the partial cost money. Decision per book only at >= 5 weeks AND >= 25 events AND cumulative bound cost >= +40k AND >= 3 of 5 weeks net cost. Whole NY PM session only at +65k with >= 90 events. Keep if below +10k after 6 weeks. NO DECISION IN WEEK 2.

## 4. (d) THE SIZE-LOG READS (week 1: deterministic checks, zero tolerance unless stated)
1. Cap: every entry's lots <= max(1, min(plan, floor(10,000 / (stop x 20)))); lots below the formula are legitimate only when an older sizer halved them (sizer order: plan, cap, clip, older sizers). Any entry above the cap = a bug. Largest single loss about 10k on a capped book; above 11k on a capped book = a bug.
2. Clip (KO-FIB, AS-RSI only): log decision must equal (range of the two completed 1-minute NQ bars before the signal minute > R/2) recomputed from the tape (R/2 = 15 for KO-FIB, 30 for AS-RSI; range within 0.25 pt); lots after clip = round half up(0.5 x capped lots), min 1. The first decision after Josh's reload has no two-bar window: no clip there (not a bug). KO-RVWB is log-only: any lots cut on KO-RVWB is a bug. Share check (soft): KO-FIB 18-55% of entries (exact history 35%), AS-RSI 0-6 of about 14 entries.
3. NY low-leg flag must equal (NY-day closed sum <= -10,000) on every line; the tape expects about 2.3 flagged days a week and about 18% of entries (value judged later). GA flag (optional shadow) is read only for count.
4. NY-NODE entries only 09:30-10:00 ET (at most 5 a session); NP-BOND no entry from 15:00 ET.
5. Roll: Wednesday 16 Dec (third Friday 18 Dec). The first clip decision after a reload has no window; list every reload.
6. Entry-count band (soft, investigate not fail; outside 0.5x-1.5x of the band means investigate): whole book 150-185 fills a week; Asia + London 95-115; Asia 55-85; London 10-25; NY AM 49-65; NY PM 15-28.
7. Exact weekly bands (EX-GATE): worst day usually -10k to -30k, bad week -40k; below -45k in 6% of weeks; one day worse than -75k = INVESTIGATE (not a stop). Weekly income 10th/50th/90th: -27k / +31k / +100k; a negative week is normal (26% of history, 50% of the last 13 weeks).

## 5. (e) WHAT IS NOT JUDGED IN WEEKS 1-2
- Income gain or loss of the cap, the clip, the time rules, the partial or any piece (two weeks can fail a rule, cannot prove an income gain).
- Drawdown gains beyond the cap (the exact engine confirms only the cap); the clip's value; London time-rule removal; any manager removal; any book removal or book mix; the cap level; per-book caps; days below half; models and M1; T1/T2.
- No model band is turned on. No rule is changed in week 1-2 for money reasons.
- JUDGED in weeks 1-2: lots = formula, no entry above the cap, clip decisions, day key, exit words, roll, price-rule parity and the scored-row audit, entry counts (investigate band), the shadow-log lines being written (rule, open, best, held, target, stop).

## 6. Files and owners
Reads by session: Asia/London time rules and clip share = EX-LON (EXLON_SCORES_READS.md); NY partial, NY flags, NY bands = EX-NYPM (MORNING.md "EX-NYPM SCORES READS"); exact bands = EX-GATE (WEEKLY_BANDS_K10_KC10.txt); parity audit, model read, bar, N2, size-log = W-OPS. Parity references: SMALL_FEATURE_BOOK_v4.md, SMALL_PARITY_CASES_v3.md, SMALL_PARITY_CASES_v4.md. Release: bundle_v006_small, 114 files, 20,392,402 bytes.
