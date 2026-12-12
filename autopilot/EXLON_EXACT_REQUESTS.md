*** STALE-CHECK BANNER (EX-LON, 12 Dec ~04:20Z): numbers and rules below are the OLD derivation and are SUPERSEDED where they differ from the final recipe in AL_BUILD_SPEC.md (top block) / AL_ONE_PAGE_FOR_JOSH.md: S3 (8k smaller next entry) is STRUCK; the first clip with floor is WITHDRAWN (exact engine: drawdown 1.5-2.4 x the flat cap); the AS-PNF base was stop-only (live is a take rule, arm ~24 / exit best-5, INFERRED); LO-BOND is 120/60 live; the clip definition (two completed 1-minute bars, > R/2, x0.5) is UNCONFIRMED vs live v157; the clip list is KO-FIB, KO-RVWB, AS-RSI, AS-FADE and the T1 list (-R/2) LO-BOND, KO-RVWB, AS-RSI, LO-CRUDE (not 'all books'); the CURRENT install bundle is bundle_v005b_small (20,390,827 bytes, 114 files, SHA-256 of SHA256SUMS 402e2e8b96a5969a1b1826caa8e0c392e1a8293a09d4e4b6845768372479c84d; v005 and the 03:34Z line are superseded), not bundle_v003 (46/42 inputs). ***

# EXLON EXACT REQUESTS (EX-LON, Sat 12 Dec; research only): run EXACTLY these plain-rules sets in the exact engine (for EX-GATE)

Nothing here changes the execution server, a chart, a key, spend or data. My numbers are TAPE (the bare bracket of each trade walked on the NQ prints, one position per book); the exact engine should reproduce the SHAPE (set order, which piece carries which column), not my dollars. Units: R = the book's stop in points, T = its target in points, 1 point = 20 USD per lot, round turn 0.242 pt per lot, P = the lots the book would trade after the sizer. Tested sets and signal lists: the Asia / London sets of autopilot/EXLON_SETB_SPEC.md (my ten books; per-book R / T / lots in PLAIN_RULES_SPEC.md section d; tags in EXLON_BANDS_SPEC.md section 1).

## 1. The pieces in hook terms (OnSignal = at the entry decision, OnPrint = at every print while a position is open)
CAP (OnSignal): cap_lots = max(1, floor(CAP / (R x 20))); lots_1 = min(P, cap_lots). CAP = 10,000 and 15,000.
HALF CLIP (OnSignal, after CAP): lots_2 = max(1, round(lots_1 / 2)) with the rounding of the tape tests (round half to even: 1.5 -> 2, 2.5 -> 2, 0.5 -> 0 -> raised to 1). The position is lots_2 from the fill (no add) in set PLAIN; see ADD below for PLAIN-v2.
ADD ON PROOF (PLAIN-v2 only; OnPrint): first clip = lots_2; at the FIRST print with open profit >= T/6 add (lots_1 - lots_2) lots (halved, rounded to whole lots, if another book of the session holds the same side), once per trade. STOP FLOOR after the add: the stop moves to the price where the whole position's loss equals the first clip's full-stop dollars (the weighted average entry floor of sim3: level = (-L0 x R + sum(added lots x add price)) / total lots, never looser than the old stop). The tape used this rule for "half first clip + add on proof"; the T/6 rule of the engine's max(T/6, 0.1 R) variant is a separate queued test.
SELL HALF (OnPrint; once per trade; per PRINT, from the fill): the first print with open profit <= -R/3 (long: price <= entry - R/3; short: price >= entry + R/3): market-sell floor(N / 2) lots of the open N (N >= 2). If N = 1: move the stop to (price at that print) - R/4 against the trade, i.e. to open profit - R/4 (never looser than the original stop). The rest keeps the stop and the target. Variants queued by the relay: R/2, R/4 (R/2: +4.2M full-stop$ vs +5.6M at R/3; R/4: +6.3M) and "from 30 s on".
SD (shadow only, log): after a stop exit with best open profit < T/6, the same book takes no entry for 60 minutes (either side), inside the session.
Nothing else changes: the book's own stop, target, exits, bell, checklist.

## 2. The sets to run (12 months Dec 2025 - Nov 2026 on the tested sets; also last 6 months and last 3 months)
S0 bare at P; S1 CAP 10k; S2 CAP 15k; S3 CAP 10k + HALF CLIP; S4 CAP 10k + SELL HALF; S5 PLAIN = CAP 10k + HALF CLIP + SELL HALF; S6 PLAIN-v2 (HALF CLIP + ADD ON PROOF + SELL HALF); S7 = S5 with CAP 15k; S8 = S5 without the half clip on MX16 (KO-FIB) and S9 = S5 without the sell half on MX16 (the runner pricing; see section 4).
Controls (12 seeds, seeds 0..11): R1 = the SELL HALF replaced by the same action at a random print of the trade at the same per-trade rate (one Bernoulli draw per trade at the set's own acting rate, then a uniform draw among the trade's prints); R2 = HALF CLIP at a random 57 percent / 85 percent of the MX16 entries (the rates of the f >= 0.35 / 0.25 flags); R3 = the PLAIN trigger variants (R/2, R/4). The objective columns for each set: largest loss, full-stop$ (rows with stop exits), best-before-red, days below half-peak, worst day, longest losing run, income LAST; month by month and the half years since 2025H1; per-book and the MX16 runner trades (126 trades ending at +120 in the window) separately.

## 3. My tape reference rows (ten books, base lots; the engine's sizer will change the lots, not the order)
| set | largest loss | full-stop$ | worst day | losing run | income |
|---|---|---|---|---|---|
| S0 bare | -43.3k | -28.6M | -264k | -225k | +6.49M |
| S1 CAP 10k | -10.0k | -18.1M | -148k | -143k | +3.65M |
| S3 CAP + HALF CLIP | -5.4k | -9.5M | -77k | -76k | +1.88M |
| S4 CAP + SELL HALF | -10.0k | -12.5M | -122k | -100k | +2.87M |
| S5 PLAIN | -5.4k | -6.6M | -58k | -53k | +1.43M |
| S6 PLAIN-v2 | -6.5k | -9.7M | -78k | -64k | +2.03M |
LIVE 189 rows (recorded lots): as traded -20.3k / -320k / -7.7k / -41.1k / +58.9k; S5 with CAP THEN HALF -3.4k / -101k / -4.6k / -10.5k / +31.7k; S5 with HALF THEN CAP -6.7k / -114k / -5.6k / -13.9k / +31.9k. Order: CAP THEN HALF.

## 4. The KO-FIB runner (the price) and the exemptions
MX16 trades reaching the sell-half trigger: 750 in 12 months; 66 end at +120 (8.8 percent), 583 at the stop (77.7 percent): no state separates them (runner rate 5-13 percent in every bucket: was up >= T/6 first 8.2 percent, trigger within 30 s 7.5 percent, slow fall 5.2 percent, flow with the trade 4.9 percent, flow since the fill positive 13.4 percent). Exemption pricing (tape, plain set; MX16 runner $ = income of the 126 runner trades): all books +1.72M; no half clip on MX16 +3.45M (worst day -86k, largest loss -9.7k); no sell half on MX16 +2.41M (worst day -65k); neither on MX16 +4.82M (worst day -103k, fs -10.3M). State rule "act only on books where >= 50 percent of the historical full stops were slow stops (had been up >= T/6)": sell half off on MX16 and N0122: full-stop$ -7.6M, worst day -64k, income +1.53M.

## 5. NOT in this request
Models (a, f, d, c1, b) are log-only; the score files are in /mnt/l2/l2vast/_scores/ if the hook wants them; SD is shadow.
