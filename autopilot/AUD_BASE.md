# AUD_BASE: which base each "as built" / "build" page used, key by key against the v47 list (agent AUD, 30 Nov 2026 ~12:30Z)

Order: DIRECTIVE_20261130_1212Z.md item 4 (and the London audit asked before it). Method: every base set was decoded from its set file in the exact engine (manager keys, lock / take, zone, early-cut hooks, event files, re-entry, late-entry suffix) and compared with the v47 strings; page lines were matched to bases by the set ids they print. Nothing was run in the engine; no live system touched.

## ANSWER FIRST

1. **No page written since 29 Nov 12:00Z uses the v47 build as its "as built" base.** The nearest is the London row `TL3_DX_LO_EXJ_TB0` (EX_JOINT round 6); every NY AM, Asia and NY PM base is the older V40C family, which lacks the loser keys of v47 (NY AM: TSP=120 / XS+XSV / TSP=90 / STK; Asia: RSI ZH=20 and PNF CUT=15/0.75; NY PM: SHV=4, CUT=15/0.75, XS=2.0). EX_JOINT rounds 2-5, EX_KEYS and every all-day number in EX_SLEEVE / EX_SLEEVE_R7 used the **Sunday-final London row (G=50/60 CRUDE with no LK / TK, IMB TR only, BOND G=75/50), which matches v47 on none of the three London books.**
2. **The engine CAN model the two keys EX_JOINT called "not modelled".** `CU=` is the early-cut rule `flat` and `NFT=` the rule `nft` of the early-cut hook (code/th_ec/ec_hooks.py): the NY PM base already carries `CU=0.8` (96 pt) and `CU=1.0` (80 pt) as `flat` rules; the London sets simply have an empty rule list. `CU=1.0` on LO-CRUDE is, by construction, a cut at the stop distance read on the 1-second mid: close to a no-op against the resting stop. `NFT=10/20` is not: at 20 minutes after the fill the rule exits any trade whose open P&L is below +10 pt. A tape approximation on the real London build (TB0) finds that 1,113 of 1,638 LO-BOND trades held beyond 20 minutes are below +10 pt at minute 20; exiting them there changes LO-BOND P&L by about **-$69k (EARLIER -$15.6k, LATER -$53.4k) before slippage** on a LO-BOND net of $125k (London $381k). Direction and size are rough; the drawdown effect is not estimated. So the London numbers are **not** a statement about v47 until an `nft` rule is run.
3. **Numbers that survive on the wrong base** are the per-book results independent of the other sessions (a book alone, an IR book alone, per-book bracket tables, London-alone TB0 rows with the two caveats above) and anything the page labels as one session joint on its own set. Numbers that do NOT survive for build use: every all-day joint before EX_JOINT round 6 (London wrong), every London number of rounds 2-5, and the EX_KEYS all-day verdicts. Details and the LEAD TO JOSH lines in section C.
4. Parser meanings (relay, confirmed against the engine key code): **SCRR=a/c = worst open R <= -a and then open R back to >= -c -> market exit** (engine key `scr [d_R, s_R]`, R = the book's stop distance, evaluated once per second: the same code path for LO-BOND SCRR=0.4/0.1 and for the CRUDE "SCR=0.3/0.05", so EX-JOINT's CRUDE scratch IS the relay's SCRR rule). **STK=a/c = one check at a minutes: best R < c and under water -> market exit** (engine key `stuck [a, c]`). **There is no SPD key** (engine `spd` exists in the research manager; every EX_JOINT "SPD" row, including the 10:09Z "LONDON BEST ROW 'LO-CRUDE SPD=60/0.25;STK=30/..." line, is not shippable).

## A. Bases decoded (engine set file; v47 string on the left)

Book tags: NY MF1 FIB, MF2 VA, MF4 NODE, MF5 OFI; Asia MF1 NR7, MF2 RSI, MF3 PNF; NY PM MF2 BOND, MF3 DOW; London MF1 CRUDE, MF2 IMB, MF3 BOND. `G=a/b` = give-back keep a% after arming at b%; `TR=n` = trail; KT=1 = bracket target kept (the event file has no `_nt`).

| v47 key | NY V40C_C | AS R6_BUILD_ONE | NP V40C_C | NY EXJ_FIBK1T30 | AS SBK3_b | LO Sunday-final (R6_Cpl60k50_Mtr50_Zg75a50) | LO R6_BUILD | LO EXJ_TB0 | LO EXJ_TBscr_30_05 |
|---|---|---|---|---|---|---|---|---|---|
| NY-FIB G=75/30;KT=1;TSP=120 | G ok; **KT=0 (target removed), no TSP** | | | **MATCH** | | | | | |
| NY-VA G=67/70;XS=1.5;XSV=2 | G ok; **no XS / XSV** | | | G ok; **no XS** | | | | | |
| NY-NODE G=67/70;TSP=90 | G ok; **no TSP** | | | G ok; **no TSP** | | | | | |
| NY-OFI G=75/70;STK=30/0.25 | G ok; **no STK** | | | G ok; **no STK** | | | | | |
| AS-NR7 LK=0.5/10;ZH=50;TR=100;KT=1 | | **MATCH** (LK, ZH, TR, KT, re-entry ON) | | | **MATCH** | | | | |
| AS-RSI SCR=45/5;LK=0.8/0;TK=0.95/30;ZH=20;G=67/50;KT=1 | | SCR, LK, TK, G, KT ok; **no ZH=20** | | | same, **no ZH=20** | | | | |
| AS-PNF TR=100;ZS=20;CUT=15/0.75 | | TR, ZS ok; **no CUT** | | | **MATCH** | | | | |
| LO-CRUDE CU=1.0;LK=0.5/20;TK=0.95/30 | | | | | | **G=50/60 only, target removed: no LK, TK, CU** | LK, TK, KT ok; no CU | LK, TK, KT ok; **no CU** (engine can: `flat`) | same + SCRR=0.3/0.05 (not in v47) |
| LO-IMB ZH=50;TR=50;XS=1.5;XSP=30 | | | | | | **TR=50 only** | TR, ZH ok; **no XS / XSP** | **MATCH** | **MATCH** |
| LO-BOND NFT=10/20;TR=50;SCRR=0.4/0.1 | | | | | | **G=75/50, no TR / SCRR / NFT** | TR ok; **no SCRR, no NFT** | TR, SCRR ok; **no NFT** (engine can: `nft`) | same |
| NP-BOND CU=0.8;SHV=4;ZH=10;G=75/50;CUT=15/0.75 | | | CU, ZH, G ok; **no SHV (not in any set), no CUT** | | | | | | |
| NP-DOW CU=1.0;ZH=30;G=67/70;XS=2.0 | | | CU, ZH, G ok; **no XS** | | | | | | |
| late entry Asia 0 / London 75 / NY PM 50 | Asia none ok | | NY PM late50 in events ok | | | London late75 ok | late75 ok | late75 ok | late75 ok |
| one re-entry Asia ON | | ok (all three books) | | | ok | | | | |
| lots | NY books 3 / 6 (OFI 2-3) | 2 / 3 / 6 | 2 / 3 / 6 | | | London 8 (CRUDE 8 / 4), IMB 1, BOND 1-2: ok | | ok | ok |
| IR sleeve (2 lots; NY09 6/150 swing300 MARKET; NY06-D 5/150; AS02 6/150; NP01 6/150; F006 25/150; Y03 OFF; day cap 0.5 x stop) | not in these sets (additive legs in EX pages) | | | | | | | | |

Nothing in the sets models: NP-BOND SHV=4 (target shave: an engine layer exists in the layer generator, not in these sets), KT=1 on NY-FIB in V40C_C, XSV (vote) on NY-VA, and the NY / NP late-entry or lots tables beyond the observed lots.

## B. Page lines (base id and match). Pages from 29 Nov 12:00Z that print "as built" / "build"

| page | base used (set ids) | vs v47 | keys that differ / not modelled |
|---|---|---|---|
| EX_JOINT.md rounds 2-5 (all-day tables, London tstop / stk30 / spd / J_ rows, floors, 19-25 Jan week) | NY V40C_C + AS R6_BUILD_ONE + NP V40C_C + **LO Sunday-final** (page says so: "NOT the build") | **NO MATCH** | London all three books; NY AM / Asia / NY PM as in the table above |
| EX_JOINT.md round 6 (TB0 London alone and all-day; recents table; CRUDE rows; weekly floor) | NY V40C_C, AS R6_BUILD_ONE, NP V40C_C, **LO EXJ_TB0**; recommended row = FIBK1T30 + AS SBK3_b + NP V40C_C + TBscr_30_05 + 5 IR legs | London MATCH except CU / NFT; others differ | NY AM (VA, NODE, OFI keys), Asia (RSI ZH, PNF CUT unless SBK3_b), NY PM (SHV, CUT, XS), London CU=1.0 and NFT=10/20 (engine can, not in set); recommended row adds CRUDE SCRR=0.3/0.05 (not v47) and uses IR sleeve with NY06-D 4/150, F006 25/120, NY09 stop-entry |
| EX_KEYS.md | NY AM: FIBK1T30 + "other NY AM keys as built" (V40C_C); all-day = **London as built (Sunday-final, per EX_JOINT TSP table 5,117,010) + sleeve with Y03 ON** + sessions under test | **NO MATCH** (London, sleeve) | London all books; sleeve Y03 in (v47 off), F006 25/120, NY06-D 4/150; NY AM other keys |
| EX_SLEEVE.md (round 1-6, FINAL SLEEVE SPEC) | sleeve legs alone = fine per book; all-day joints = EX_JOINT regular (V40C_C / R6_BUILD_ONE / V40C_C / **LO Sunday-final**) | per-book rows independent of base; **all-day rows NO MATCH** | London; sleeve as coded (NY06-D 4/150, F006 25/120, Y03 ON, NY09 stop-entry) vs v47 (5/150, 25/150, OFF, MARKET) |
| EX_SLEEVE_R7.md | F006 25/150 on the live previous-bar-close convention; sleeve legs | book-level MATCH to v47 F006 25/150; any all-day figure carries the London caveat | London if all-day |
| SBK_FINAL_SET_JOINT_V2.md, SBK_SUNDAY_BUILD_KEYS_12 (29 Nov 01:21Z, outside window but cited) | NY V40C_C, AS R6_BUILD_ONE, NP V40C_C, **LO Sunday-final** "build without loser keys" | NY / Asia / NP: partial (no loser keys by design); **London NO MATCH** | London all books; the keys tested on top (XS vote, STK, CUT, SCRR) are the v47 loser keys, so SBK per-book gains are on the right NY / NP / Asia base without them |
| SBK_NYFIB_ROWS.md | NY V40C_C base + SBK final keys on VA / NODE / OFI; FIB variants (KT=1 = target kept) | other three NY AM books carry the SBK keys (VA XS, NODE TSP=90, OFI STK) = v47 **MATCH for NY AM**; FIB rows on KT / TSP / G are the v47 family | none for NY AM except XSV vote detail |
| SBK_ASIA_TRAIL.md | AS SBK3_b | **MATCH** except RSI ZH=20 | AS-RSI ZH=20 |
| SUNDAY_BUILD_KEYS_FINAL.md | NY V40C_C, AS R6_BUILD_ONE, NP V40C_C, **LO Sunday-final** (page itself says London NOT the build) | no keys of v47 loser set; London NO MATCH | as above |
| LAH_LIVE_BOOKS.md | the same four bases (12 regular live-build books look-ahead check) | book-level look-ahead, base-independent; London book definitions are Sunday-final not v47 | London |
| WF_NYAM.md | pool of survivor books; no "as built" base | n/a | |
| D8_ALL_SESSIONS_COMBINED.md | "BUILD v38" = D8 STK sets (TL3_SR_*), different system | not comparable to v47 | whole base |
| IRJ_BOOK_OF_BOOKS.md, IRJ_TEN.md | "build" = exact-engine regular set income 4,745,617 (EX_JOINT regular, **Sunday-final London**) + IR legs | **NO MATCH** for any joint / correlation vs build number | London; correlations with build days |
| IR_*, IRX_* packs (BUILD_PACK pages) | "build pack" = spec for the IR book (not a base comparison) | book level | n/a |
| ALL_NEW_STACK_*, NEW_BOOK_*, DS3_* (12:00Z-12:04Z pages) | "live" / "BASE" = candidate pool bases, not v47 | not comparable | whole base |

## C. LEAD TO JOSH lines (MORNING.md) that quote numbers from a non-matching base

| time (30 Nov) | line | status |
|---|---|---|
| 08:19Z | EX_JOINT item 3 (NY AM and all-day worst weeks) | NY AM part: V40C_C base (no VA / NODE / OFI keys): partial; all-day numbers use Sunday-final London: **NOT build** |
| 08:44Z, 09:12Z, 09:26Z, 09:48Z, 10:40Z, 11:02Z | EX_SLEEVE rounds 1-6 | per-book / sleeve-alone numbers independent of London (verified in AUD_EX_SLEEVE.md); **all-day joint numbers quoted (5,053,727 / 5,094,498 / 5,111,600 / mixed lots) use the Sunday-final London: not build** |
| 08:58Z | NY-FIB confirmed on NY AM set "as built" | NY AM only: base V40C_C with SBK keys on the others = MATCH for NY AM keys except KT / TSP handled in the FIB row itself: **stands for NY AM**; any all-day quote in it: not build |
| 09:08Z, 09:13Z | EX_JOINT rounds 2-3 (week -$70,496 is NY AM; London worst week -$76,503; London LO-CRUDE -$55,970) | London numbers **void** (Sunday-final); NY AM week attribution stands |
| 09:56Z, 10:09Z | EX_JOINT rounds 4-5: LONDON BEST ROW (tstop / stk30 / SPD) | **void for build use** (wrong London; SPD is not a parser key) |
| 11:55Z | EX_KEYS family tables, all-day verdicts | **void** (London base, sleeve with Y03) |
| 11:58Z | EX_JOINT round 6 correction | the correction is right; numbers are the first on a near-v47 London; still lacks CU=1.0, NFT=10/20 and the v47 NY / Asia / NY PM loser keys |
| 08:47Z | WF_NYAM rotation addendum | base-independent (pool of survivors): stands |
| 02:01Z (29 Nov) | SBK keys relayed with the half-cut IRM numbers | already withdrawn (AUD_NUMBERS_AFTER_BUG.md); SBK NY AM / NY PM key results rest on V40C_C: those books carry the v47 keys |
| 19:40Z, 19:59Z (29 Nov), 00:04Z, 01:05Z (30 Nov) | IR causal re-run, ACCEPT-CAUSAL, Y03 pack | book-level numbers; no build base; unaffected |

## D. Round 6 EX_JOINT London audit (kept from the earlier assignment)

- **(1) Is TB0 the real build, key by key?** Yes for the keys the engine carries: CRUDE bracket with target + LK=0.5/20 + TK=0.95/30; IMB ZH=50;TR=50;XS=1.5;XSP=30; BOND TR=50;SCRR=0.4/0.1; late 75; lots 8 / 1 / 1-2. Gaps: CRUDE CU=1.0 (engine key `flat`, not set; near no-op), BOND NFT=10/20 (engine key `nft`, not set; roughly -$69k on BOND in a tape estimate, section A / answer 2).
- **(2) Re-scored from the trade files (my own series code, p484, exit date ET + 7 h):** the round-6 ONE recents-first table reproduces to the dollar in all 16 cells (live build L3M $584,870 / -$45,160 / -$19,306 / -$19,306; L6M $1,704,128; 2026 $1,945,932; all $4,335,201 / -$103,238 / -$63,508 / -$80,234; recommended late 0 $638,400 ... $4,682,331 / -$95,330 / -$55,517 / -$68,579; late 75 and without-sleeve rows also exact). CRUDE rows exact: London alone TB0 $381,064 / -$123,956 / -$33,503 / -$114,301; STK30 $261,115; STK40 $302,749; **SCR 0.3/0.05 $417,779 / -$92,745 / -$35,574 / -$74,038** (E $38,850 / L $378,929; L6M $241,861; L3M $159,919); all-day rows (no sleeve and FIB + sleeve) exact in ALL / E / L / L6M / L3M.
- **Caveats on the scratch pick:** in-sample best of about 15 keys. Plateau in the file family: SCR 0.35/0.05 $410.9k / -$102.2k, 0.40/0.05 $396.8k / -$107.1k, 0.25/0.00 $298.9k / -$99.3k, 0.20/0.05 $262.7k / -$101.3k, 0.25/0.10 $336.4k / -$153.4k: income is flat across 0.30-0.40 at 0.05 but the drawdown is best only at 0.30; the scratch-back level matters (0.00 and 0.10 variants collapse). Three variant sets (0.30/0.00, 0.30/0.10, 0.50/0.05) have only 32-34 of 37 months run and others (0.20/0.10, 0.35/0.10, 0.40/0.10) have empty early months in the trade files: do not read those rows. Both folds improve with 0.30/0.05 vs TB0 (EARLIER London alone max DD -$92.7k vs -$124.0k; LATER -$38.9k vs -$51.3k), which is the consistent evidence; London earns only $32k in 2023-09..2025-09 on TB0 ($349k later): the London net is a late-period result.
- **(3) Void for build use:** the 08:58Z-10:09Z London numbers (section C). Survives: NY AM-only and per-book results; London TB0 rows of round 6 with the NFT / CU caveat.

## E. Fix list (owners)

1. EX-JOINT: re-run the all-day regular row on v47 (NY AM TSP / XS+XSV / TSP / STK, Asia RSI ZH=20 and PNF CUT, NY PM SHV / CUT / XS, London TB0 + `nft` 10/20 on BOND + `flat` 1.0 on CRUDE) and re-state every all-day figure; keep SPD out.
2. EX-SLEEVE / EX-KEYS: switch the all-day regular base to the v47 row above; sleeve = NY09 6/150 market + NY06-D 5/150 + AS02 6/150 + NP01 6/150 + F006 25/150, Y03 OFF.
3. SBK / IRJ / LAH: relabel "build" as the V40C family without the v47 loser keys where London is Sunday-final.
4. Relay: Josh was told all-day and London numbers on these bases (section C): restate.
