# EX_STATE_OF_SEARCH (EX-FIT, refreshed to v103 on 4 Dec 2026): what the exact-engine search has found, what is validated, what is thin, what is noise
(The v102 text below the line 'PART 2' is kept unchanged. PART 1 is the v103 refresh: one-screen summary, the three decisions, a glossary of the gates, and the new sections since v102. Every number is exact-engine, size-neutral fills + target, caps lots-scaled, 2023-09-01..2026-10-31, in-sample unless stated; items from other agents are marked with their page.)

## PART 1A. One screen (my read)
Base: v102 = +4,357k / DD 24.4k / ww -15.9k / wd -23.6k (score 178). Planning figures (EX_V102_BOOTSTRAP.md): historical DD 24.4k, but the 12-month block-bootstrap DD median is 30.9k (stationary 24.4k), p90 40.9k, p99 51k; the 24.4k itself rests on ONE next-day recovery (2024-09-30 -22.0k, 2024-10-01 +35.7k; without it 31.7k), so plan on 30-32k at x1. A full tick of extra market-exit slip costs 6% of income, DD 24.9k (EX_V102_SLIP.md).
WHAT I WOULD SHIP (validated on several independent gates, base-independent):
- the v102 stack as built: layers and weights, Asia adds V2_pnf_7_1 / V3C18d15 (DD gain outside the two deepest windows +2.85k / +1.8k) and V3B16 (earns income, but its DD gain exists only inside the windows), NPA02 x4, NP-DOW 0.75 prior-day-range dial (lowers DD on every base, EX-GATE: -0.9..-1.1k, luck 30), chop (a) cap 3 (lowers DD on every base -0.4..-1.6k; held-out 10/10, luck 30/30, WF 67/69/92), NPA10 x2 (its exact delta knock-out passes on EX-NYPM's base, its own series fails at H1 47%; DD gain 1.4k outside the two windows and none inside; thin as a DD lever).
- REVERT the NP-BOND 15:00 skip (EX-GATE exact leave-one-out: DD unchanged 24.4k, ww -15.5k, income +6k; knock-out FAIL; placebo p 0.96; EX-NYPM row b): it earns nothing.
WHAT IS THIN (a small, base- or window-dependent gain; Josh's call):
- NPA04 x2 key pair (EX-NYPM): +1.3% income, DD -0.4k, knock-out passes at 64% (H2), luck 26-30/30 only on the newest bases, WF 60/42/8; paired-bootstrap DD benefit 59-69% of resamples (block) / 45-62% (stationary): an income add with an indistinguishable DD benefit.
- NPA02 lots 4 -> 2 with key G75_90C30 (EX-NYPM row d): ww -13.8k in-sample, but second-half ww is worse (-13.8k vs -11.2k).
- Worst-day lever: NY AM lost >= 2k -> halve NP (ww +2.0k, wd +4.3k, DD flat, income -2.3%, DD higher at x2-x5): only as a worst-day insurance, p 0.06-0.10, loses its gain outside the two windows.
- MX25 gA70K70 / PLSW cut5r25 adds (DD -0.7..-1.2k), V3C14 x2 (knock-out flips on one day).
WHAT IS NOISE (do not build): NYC17 (L2; fails on the live-style construction), the 243 new-trigger-family cells, carry rules London -> NY AM / Asia -> London, tdec, vol-state and every equity-curve / prior-day whole-book overlay, daily loss lockout, whole-book net-exposure caps, NMC01 swaps, lots changes on the recurring seven, V3B16's DD gain (only inside the windows), PVA03_vlm1 (a twin of LNA03: = LNA03 +1 lot, correlation 0.917, passes luck on v102 only, EX-GATE), generated fade batches G3 / G4, NP-DOW day-type rules.
THE THREE DECISIONS FOR JOSH: (1) NPA04 x2 key pair ON or OFF (coded OFF in v103); (2) NP-BOND 15:00 skip: revert (recommended by the exact leave-one-out and the knock-out) or keep; (3) MX16 'pause after 3 own full stops' insurance (+9..15k income, no DD change; protects against a Jan-2025-type run). CLOSED: L2 / NYC17 (not validated).

## PART 1B. The gates in plain words
- Knock-out (by half-year): the rule's own P&L must be positive in each of the last three half-years (H0 = 2026-05-01..10-30, H1, H2) and H1 and H2 must be at least 60% of H0: a rule that only earns recently, or only a long time ago, fails.
- Held-out (10 splits): the 37 months are cut into five 6-month blocks; choose on 3, test on the other 2, every combination (10): how often does the rule still beat the base on the unseen blocks (score; DD).
- Nested: the whole selection (pick the best of a family) is repeated inside each training part and judged on the unseen part, so the pick itself is tested, not just the winner.
- Walk-forward (equal-DD, 58% bar): every 14 days, scale the rule to the base's trailing DD and ask if it earned more than the base in the next period; 'all / L26 / L13' = all periods / last 26 / last 13 periods; below 58% = fails.
- Luck (shift test, 27 of 30): shift the rule's gain by 3..31 days either way; if the rule's score beats the shifted versions in at least 27 of 30 cases the timing matters, if not the gain is a level effect.
- Exact shift luck on other bases: the same test on older bases (v93, v96...) to see if the rule depends on the rest of the stack (base dependence).
- Income >= 97%: the rule may not give up more than 3% of the base income to buy its DD.
- First-half fit: pick the rule on 2023-09..2025-04 only, read the second half untouched.
- Placebo: shuffle the state labels within half-year blocks 1,000 times, repeat the same search; the p-value is how often noise does as well.
- Bootstrap / jackknife: resample weeks (or remove a month / half-year) to see how much the DD figure depends on the path.

## PART 1C. New sections since v102 (page, verdict, key numbers)
| area | page | verdict |
|---|---|---|
| v103 decision sheet rows a-f (EX-NYPM) | EX_V103_DECISION.md | a v102 4,357k / 24.4k / -15.9k / -23.6k; b minus BOND skip 4,364k / 24.4k / -15.5k / -24.0k; c b + NPA04 pair 4,417k / 24.0k / -16.2k / -24.0k (luck 26/30, WF 60/42/8); d b + NPA02 lots 2 4,311k / 23.8k / -13.8k / -23.8k; e b + pair + lots 2 4,370k / 23.9k / -15.0k / -23.8k (luck 30/30, WF 54/54/46); f minimal 4,310k / 24.5k / -16.2k / -24.0k. No row b..f beats a on the second-half DD / ww; the first-half fit picks d; knock-out: BOND skip FAIL, NPA10 PASS, NPA04 pair PASS (H2 64%), NPA02 lots 2 not testable |
| base dependence and exact leave-one-out (EX-GATE) | EX_V102_BASEDEP.md | chop cap 3 lowers DD on all five bases (-0.9 / -0.4 / -1.3 / -1.6 / -1.6k on v93..v102); NP-DOW 0.75 lowers DD on every base; BOND skip interaction-dependent (+0.2k worse on v100 / v102); NPA10 weak (-0.2k on v100 / v102). Leave-one-out on v102: without DOW75 DD +1.1k (keep); without NPA02 +0.5k, ww -1.3k, income -104k; without NPA10 DD +0.2k, income -54k; without V3B16 / V2 DD +1.0k each (both off 25.4k); without V3C18d15 DD +0.0k, ww -2.6k, income -171k |
| bootstrap, jackknife, paired path | EX_V102_BOOTSTRAP.md (+ addendum NPA04 pair) | v84 -> v102 DD reduction distinguishable from luck (90-97% of paired resamples); v102 -> pair indistinguishable (59-69% / 45-62%); Oct 2024 effect is one recovery day |
| slippage / cost | EX_V102_SLIP.md | +1 tick market-exit slip: income 94.1%, DD 24.9k; no book loses > 25% at +1 tick (NMA04 -18.8% worst); down-weighting the cost-sensitive books does not lower DD |
| exposure | EX_V102_EXPOSURE.md | sessions never overlap; deep windows were not large-exposure events; net-exposure caps fail; NY AM -> NP state is a worst-day lead |
| carry states | EX_V103_CARRY.md | NY AM lost >= 2k -> NP half: ww +2.0k, wd +4.3k, DD flat, income 97.7%; others fail; asymmetric |
| placebo / multiple testing | EX_V103_PLACEBO.md (+ windows-excluded addendum) | no rule reaches 5% family-wise on in-sample DD; thin leads lose their gain outside Jan 2025 / 2025-05-30; books V2, V3C18d15, NPA02, NPA10, NP-DOW, NP-BOND real outside the windows; V3B16's DD gain lives in the windows |
| NYC17 final | EX_V102_NYC17.md (addendum 8-11) | NOT validated: on the live-style construction knock-out FAIL under both H0 boundaries (H1 19-20%), WF 61/31/15, luck 28, DD 24.0k; the earlier pass was a stale event file; exact bar-builder and 1-second quote-table algorithms are written there for any future live build |
| diversifier verdicts | EX_V102_KO.md, EX_V102_NEW.md, EX_V102_DIVERS.md (EX-GATE) | rows 21-60 of the KO-first ranking: none lowers DD by 0.2k; new trigger families (243 cells): none; EX-GATE scored 1,037 cells by P&L inside the five deepest windows (29 de-duplicated cells, exact adds x1 / x2 queued; read their page for the results) |
| PVA03_vlm1 twin (EX-GATE) | MORNING.md 4 Dec notes | PVA03_vlm1 = LNA03 events 70.8% same-side within 10 s, daily correlation 0.917: a lots increase of LNA03, passes luck on v102 only (v93 8-10, v96 9-24): not a diversifier |
| collision audits | MORNING.md 4 Dec notes | mine: only two R353 swap rows ran at the wrong lots (rebuilt R353B: both fail at true lots, 'no no-L2 swap passes' stands); EX-GATE reports a collision in its own R376 / R377 / R395 add rows (effective lots x5 / x2; only the matching sets are valid): see their correction note |
| tdec, vol-state, equity-curve overlays, prior-day book dials | EX_V102_EQUITY.md | tdec NP-DOW n5 f75 holds on both halves in DD (-0.7k) but WF 38/31 and placebo p 0.13; every overlay fails (vol state -2k DD only at 86% income); lockout raises DD |

## PART 2. v102 text (as published earlier on 4 Dec; the numbers in it are unchanged)
All numbers are the exact engine (size-neutral fills + target, caps lots-scaled), whole book = sum of four independent session sets, 2023-09-01..2026-10-31 (Nov 2025 zeroed), IN-SAMPLE unless stated. Score = income / whole-book max drawdown. Gates: held-out (10 splits of five 6-month blocks), nested, equal-DD walk-forward (58% bar), exact shift luck (27 of 30), income >= 97%, half-year knock-out (H0 = 2026-05-01..10-30; H1, H2 >= 60% of H0; all > 0). Details are on the linked pages; this page is the map.

## 1. The base: v102 and how it got there
v102 = Asia R182 (MX02 2, MX16 6, N0122 2, N0083 8, V2_pnf_7_1 x3, V3B16 x3, V3C18d15 x4) + London d1 (LNC08 2, LNB09 2, LNB07 3, LNA03 4, LNB04 2, LNH07 1) + NY AM (NY-FIB 2, NMC01 4, NMA04 1, NMA06 5, NMD03 16; chop (a) stop-run halve with cap 3) + NY PM (NP-BOND 4 with no entries from 15:00, NP-DOW 6 halved at prior-day-range ratio <= 0.75, NPA02 x4 with key, NPA10 x2): +4,357k / DD 24.4k / ww -15.9k / wd -23.6k / score 178.4. Sets TL3_EXF_R182_AS_B16_EXG_TG + TL3_EXS_SN1_LO_TG + TL3_EXF_R300_NY_chop_max3_TG + TL3_EXF_R263_NP97F_NPA10_TG.
| step | income | DD | ww | what changed |
|---|---|---|---|---|
| v90 | +3,974k | 29.9k | -21.4k | weights and exit keys on the layered base (EX_V90_DD.md) |
| v93 (TG) | +3,832k | 30.9k | -22.8k | size-neutral rebuild (EX_V93_BASE.md) |
| v96 | +4,368k | 28.5k | -17.4k | Asia adds V2_pnf_7_1 / V3B16 / V3C18d15 + NPA02 x4 (EX_V96_BASE.md) |
| v97F = v98 | +4,347k | 26.0k | -17.6k | NP-DOW prior-day-range half, NP-BOND no entries from 15:00 (EX_V97F_BOOKS.md, EX_V98_QA.md) |
| v100 | +4,353k | 24.4k | -15.9k | chop (a) NY AM stop-run halve + NPA10 x2 (EX_V100_CHOP.md, EX_V100_NEXT.md) |
| v102 | +4,357k | 24.4k | -15.9k | chop (a) capped at 3 halved entries per session; restart fix of the 3-stops halt (live-code form of v100) |
| v102 + NPA04 x2 plain (= EX-FIT v101) | +4,407k | 23.9k | -15.0k | NY PM add, knock-out FAIL on the plain row (EX_V101.md, EX_V102_NPA04.md) |
| v102 + NPA04 x2 key pair (v103 candidate, EX-NYPM) | +4,411k | 23.7k | -15.3k | target 37.5 / stop 25, trail 1.0R armed at 50%, cut 15 min R 0.38; wd -22.1k; knock-out PASS thin |

## 2. Verdict by family (best row and numbers; page)
| family | verdict | best row / why |
|---|---|---|
| Layers and weights (stack caps, consec-N halt, ER sizer thr 0.4 / lo 0.5, lots by book) | VALIDATED, built into v90..v102 | EX_V90_DD / EX_V93_LOTS. Lots +-1 on the recurring books on v101 / v102: nothing passes (NMA06 5->4 DD 23.0k but WF 63/50/38 and ww worse; MX16 6->4 income 97.0%, WF 42/35/15); joint per-session pick fails income (95.3%); EX_V101_NEXT.md, EX_V102_KO.md |
| Asia adds (V2_pnf_7_1, V3B16, V3C18d15) + exit keys | VALIDATED (v93 -> v96 DD 30.9k -> 28.5k) | EX_V96_BASE.md; keys on them: EX_V96_KEYGRID.md |
| NPA02 x4 (NY PM add with key) | VALIDATED (knock-out PASS, H1 285% / H2 333%) | in v96 |
| Prior-day-range dials on NP-DOW / NP-BOND | VALIDATED (v96 28.5k -> v98 26.0k with the other v97F changes) | EX_V97F_BOOKS.md; state definition and live reads EX_V98_QA.md |
| Chop (a): NY AM stop-run halve (halve all NY AM books after >= 1 opposite-side full stop in the session; cap 3 halved entries) | VALIDATED: v98 26.0k -> 24.7k, held-out 10/10 and 10/10, luck 30/30, WF 67/69/92 | EX_V100_CHOP.md; cap 3 removes the second-half worst-week caveat (EX_V101.md); live-code differences (halving counted before later blocks; per-ET-date counter; ER sizer not counted) in MORNING.md 0320Z note |
| NPA10 x2 (NY PM add) | VALIDATED but thin (v98 + chop 24.7k -> 24.4k; removing it from v102: DD 24.7k, income 98.8%) and its own knock-out FAILS (H1 = 47% of H0) | EX_V99_NPA10KEYS.md, EX_V102_NPA04.md |
| NPA04 x2 (NY PM add, 35-min 25 / 25 bracket) | LEAD (decision for Josh): plain row knock-out FAIL (H2 43%), key pair PASS thin (H2 61%); luck depends on the base (v84 19-23, v93 16, v96 10, v100 / v102 30) | v102 + key pair: +4,411k / 23.7k / -15.3k / -22.1k; EX_V102_NPA04.md |
| NPC04 x1 | FAIL | knock-out (H2 1%, H3 -22.1k) |
| Key packages K / S (profit and loss keys on V3B16 / NPA02, sizer 0.5, halt N 4) | FAIL out of sample | K after-window DD / v96 = 1.00 / 0.98 / 1.15 / 1.11; S about 0.97 (EX_V96_PACKAGES.md) |
| Time-decay tightening (tdec; EX-GATE, partial run on v96) | LEAD, unstable: lowers whole-book DD 1.8-2.4k in-sample on MX16 and NP-DOW at no income cost and holds out in the 10-split test (9/10, 7/8), but the chosen parameters are not stable under a forward fit (fit on one half fails on the other in 2 of 4 tries) and it was not re-run on v102 | EX_V96_TDEC.md |
| Exit-side rules on the recurring books (structure stop, partial cut at -0.5R / -0.75R, 90-min time stop, 11:00 / 11:30 clock cuts, BOND EarlyCut grid, joint partial cuts) | FAIL | DD flat or up (BOND EarlyCut grid DD flat at 24.4k; partial cuts fail held-out / WF); EX_V100_ASIA.md, EX_V101_NEXT.md |
| Stop-run halve / pause in Asia, London, NY PM (the chop idea in the other sessions) | FAIL | EX_V100_ASIA.md, EX_V100_LONDON.md |
| NP-DOW day-type rules (trades per day, first-trade result, prior-day return with / against, same-side bond exposure), NP same-side exposure cap (caps 6 / 8 / 10 lots) | FAIL | replay screen DD never below 24.4k; closest row fixes 30 May 2025 (-23.6k -> -22.0k) at WF 36/23/8, luck 21 (EX_V102_KO.md); exposure caps 8 / 10 never bind, 6 flat |
| NP-DOW exit / loss-side forms and a counter-trade hedge (v97F) | FAIL | nothing passes: every form leaves DD at 26.0k (the limiting episode is Jan 2025, not NP-DOW), cuts cost 0.1-1.1% income, held-out 0-3/10, WF 0-37% (EX_V97F_BOOKS.md) |
| London adds (LNJ18 x1, LNA10 x1, LNH02, LNB02, LNJ05, LNB06_fr) | NEUTRAL / FAIL | LNJ18 x1: DD 24.4k unchanged, income +0.1% (EX_V100_CHOP.md); LNH02 / LNB02 raise DD; LNJ05 / LNB06_fr leave DD flat with worse ww; others fail luck |
| Diversifier adds (Asia / NY / London / NP, 1-lot cells from 988 screened) | LEAD only: three pass all gates with DD gains of 0.7-1.2k: V3C14 x2 (boundary-sensitive knock-out, not validated), MX25 gA70K70 (DD 23.7k, WF 79/92/92, luck 28), PLSW cut5r25 (DD 23.2k, WF 73/65/77); NYC17 x1 (L2) | EX_V101_NEXT.md, EX_V102_KO.md, EX_V102_NYC17.md. Rows 21-60 of the KO-first ranking: none lowers DD by 0.2k |
| NMC01 swap (replace NMC01 by a KO-first NY AM cell) | FAIL | NMC01 off = income 92.0%, DD 28.9k; every swap at income >= 97% has DD 24.5-26.1k; the only DD-lowering swap uses L2 NYC17 and fails its delta knock-out (H2 -92%) (EX_V102_KO.md, EX_V102_NYC17.md) |
| New trigger families on 1-minute bars (opening-range failed breakout, prior-day H/L sweep-reclaim, overnight sweep, VWAP-band fade, time-of-day drift, Asia versions; 243 cells) | FAIL | 3 pass the knock-out, none lowers DD, none earns in all five half-years (EX_V102_NEW.md) |
| Equity-curve / state-of-book overlays at the whole-book level (drawdown-from-peak, trailing P&L, trailing vol, losing-day streak, daily loss lockout; 30 rules + 7 lockouts) | FAIL | the vol state cuts DD to 22.6k only at 86% income; loss-based states never help (recovery follows loss); lockout raises DD 9-30k (EX_V102_EQUITY.md) |
| Generated fade batches G3 / G4 (EX-GATE) | FAIL / partial | only G302 clears luck, fails held-out and WF (EX-GATE, MORNING.md) |
| Sizer threshold / halt N per session (Asia 0.5 + N4, London) | FAIL | Asia: income 98.1%, DD 23.4k, ww -16.3k (worse), WF 60/65/85, held-out 5/5: not a pass on ww; London luck 15 |

## 3. Validated / lead / failed, in one view
VALIDATED (in v102): layers and weights, Asia adds V2 / V3B16 / V3C18d15, NPA02 x4, prior-day-range dials on NP-DOW / NP-BOND, chop (a) NY AM halve with cap 3, NPA10 x2 (thin).
LEADS (not validated): NPA04 x2 key pair (thin knock-out, base-dependent luck), V3C14 x2 (knock-out flips on one day, 2026-04-30), MX25 gA70K70, PLSW cut5r25 (each DD -0.7k to -1.2k), NYC17 x1 (L2).
FAILED (tdec is a lead, unstable), and the gate that stopped each: knock-out (NPA04 plain, NPC04, BOTH28, NMC01 swap, NPA10 own series), luck (NPD16 / MX forms by base, vol-state DD cuts are trivial scale), held-out (lots rows, new families), walk-forward (NMA06 5->4, exit-side rules, day-type rules, Asia sizer / halt), base dependence (NPA04: luck 10-16 on v93 / v96), income < 97% (joint lots pick 95.3%, vol overlay 86%, NMC01 off 92%), construction sensitivity (NYC17 stored vs rebuilt events), DD up (lockout, drawdown-state overlay, NMC01 off).

## 4. What each recurring book contributes (v102, exact; income and the five deepest windows; $k)
v102 in those windows: Jan 2025 17-21 -23.9k, Jun 2024 21-25 -22.6k, 30 May 2025 -23.6k, worst week Mar 2024 18-24 -14.1k, Aug 2025 8-12 -22.6k.
  File "code/ex_fit/r372_books.py", line 2, in <module>
    exec(open('r340_ko.py').read().split("if __name__")[0])
         ^^^^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: 'r340_ko.py'
Reading: the seven recurring books (MX16, NMC01, NP-DOW, NP-BOND, NMA06, NMD03, NY-FIB) are 61% of the income (NMD03 13.2%, MX16 9.0%, NP-DOW 8.8%, NY-FIB 8.4%, NMC01 7.8%, NMA06 7.2%, NP-BOND 6.5%) and carry most of every deep window (NMC01 -5.5 / -5.8 / -4.7k, MX16 -3.7 / -5.4k, NP-DOW -13.6k on 30 May 2025, NP-BOND -6.1k and -9.0k, NMA06 -3.6 / -4.2k, NMD03 -4.7 / -3.9k). Removing or shrinking any of them costs more income than it saves DD (NMC01 off: income 92%, DD 28.9k; NMA04 off DD 25.2k; LNH07 off DD 27.4k; NPA10 off DD 24.7k) because the same books earn the recoveries. Knock-out per book (EX_V102_KO.md): MX16, N0083, NMD03, NY-FIB pass; NMC01, NMA06, NP-BOND, NP-DOW fail (H1 / H2 below 60% of H0), so those four are the ones the newest half-year leans on least; no lots reduction on them passes the other gates.

## 5. The three decisions for Josh
1. L2 / NYC17 x1: the cell needs ONE L2 token (sign of microprice minus mid from the level-1 quote, 1-second snapshot; no MBO, no depth beyond level 1) and is construction-sensitive: with the stored events DD 24.4k -> 23.7k (23.0k on the key-pair base), luck 30, held-out 10/10, knock-out PASS under both H0 boundaries; with events rebuilt from the same code the knock-out and WF fail; without the token DD 27.5k, luck 16. Cost: a 1-second level-1 quote feed in the live process and exact reproduction of the vrb_400 volume-run bars (path-dependent: one different print moves every later bar). Gain 0.7k DD (-3%). EX_V102_NYC17.md, EX_V102_NEW.md section 3.
2. NPA04 x2 key pair on or off: +4,411k / DD 23.7k / ww -15.3k / wd -22.1k (v102 24.4k / -15.9k / -23.6k): -0.7k DD, +54k income; knock-out passes only with the key pair and thinly (H2 61%), plain row fails; luck depends on the base (30 on v100 / v102, 16 on v93, 10 on v96); live-code diff: coded but OFF in v103.
3. MX16 pause insurance (pause MX16 after 3 own full stops in the session): adds +9k to +15k income and no DD change in the exact rows (EX_V101.md, EX_V100_ASIA.md); it is insurance against a run of MX16 stops (Jan 2025 had 3 of 3), costs one hook in the Asia set.

## 6. Where the search stands
Entry / exit / add / sizing / dial / overlay search on v102 is exhausted at the gates above: every remaining DD gain found is 0.2-1.2k (1-5%) and either L2-dependent, boundary-sensitive or base-dependent. The structural reason: v102's deep windows (Jan 2025, Jun 2024, 30 May 2025, Aug 2025) are the same recurring books stopping out together in chop / high-range days, the books are mean-reverting so every loss-based state or lockout removes the recovery, and the diversifiers screened (988 cells + 243 new) do not earn in those windows.
