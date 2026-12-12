# EXLON SET B AND THE UNIFORM SETS, IN THE ENGINE'S TERMS (EX-LON, 12 Dec; research only; tape reference rows for EX-GATE's exact Asia / London run)

Written by EX-LON. Nothing here changes the execution server, a live chart, a key, spend or data. Every number below is a TAPE (chain price-path) result on my own blocked, one-position-per-book walks at the live base lots; EX-GATE's exact run should reproduce the SHAPE (set order and the piece effects), not the dollars: the engine has its own sizer, signal lists, fills and checklist. Tables to reproduce: MORNING.md posts "UNIFORM SETS", "ABLATION-ADJUSTED SETS B AND C", "ABLATION OF THE PLANNED SUNDAY SET".

## Files (add-only folder /mnt/l2/l2vast/_exlon_kofade/setb/)
- SETB_signals_unblocked_<book>.parquet: every signal of my event list for the book (entry_ns UTC ns, side +1 long / -1 short, bare exit points per lot p, seconds to the bare exit ex, best open profit best, stop R, target T, session id sess). Lists: MX16 / N0122 / V3B16 / LNB09 = the nightly chain lists; AS-RSI = asrsi_j502_ev; AS-PNF = ladder L9c2622b0; AS-FADE = the live-spec 60-60 list (Wlevels_vwap_false_break_kagi_20, to 11 Dec 01:08Z only); LO-CRUDE L19201dfc (ends 12 Nov), LO-BOND L74274eca; RDO6 = the 7,518 unblocked signals (RDO6_unblocked_signals.parquet, chain1211). They are UNBLOCKED: the engine's own busy rule must pick the trades.
- SETB_<book>_<set>.parquet for set in bare / sun (planned Sunday set) / B / C / U1 / U2 / U3 / U4: my walk's trade list for that set (entry_ns, side, bare_exit_pts, bare_hold_s, clip_factor, item2_overlap_half, stop_pts, target_pts, plan_lots) with usd_set (the set's dollars on that trade at plan_lots, round turn 0.242 pt per lot, 20 USD per point), added (the add happened), fastcut_fired, checklist_acted (my 4-read proxy acted). The 60-minute stand-down sets (B on MX16 / RDO6, U2, U4) use a list rebuilt WITH the stand-down, so their trade lists differ.

## Per-book inputs (points per lot; T = target, R = stop)
| book | plan lots | T pts | R pts | T/6 (first mark) | T/3 | R/6 (fast-cut loss, 'a sixth of the stop') | half-first lots now / plan | thirds lots now / at T/6 / full | bad start third (pts) | bad start sixth (pts) | M (median minutes to exit; checklist clock) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| MX16 | 18 | 120 | 30 | 20.00 | 40.00 | 5.0 | 9 / 18 | 6 / 12 / 18 | 10.00 | 5 | 35 |
| N0122 | 6 | 120 | 60 | 20.00 | 40.00 | 10.0 | 3 / 6 | 2 / 4 / 6 | 20.00 | 10 | 60 |
| V3B16 | 12 | 60 | 60 | 10.00 | 20.00 | 10.0 | 6 / 12 | 4 / 8 / 12 | 20.00 | 10 | 64 |
| ASRSI | 18 | 60 | 60 | 10.00 | 20.00 | 10.0 | 9 / 18 | 6 / 12 / 18 | 20.00 | 10 | 48 |
| ASPNF | 18 | 45 (nominal; no target order) | 45 | 7.50 | 15.00 | 7.5 | 9 / 18 | 6 / 12 / 18 | 15.00 | 7.5 | 41 |
| ASFADE | 3 | 45 | 45 | 7.50 | 15.00 | 7.5 | 2 / 3 | 1 / 2 / 3 | 15.00 | 7.5 | 43 |
| RDO6 | 18 | 60 | 60 | 10.00 | 20.00 | 10.0 | 9 / 18 | 6 / 12 / 18 | 20.00 | 10 | 35 |
| LOCRUDE | 24 | 30 | 90 | 5.00 | 10.00 | 15.0 | 12 / 24 | 8 / 16 / 24 | 30.00 | 15 | 31 |
| LOBOND | 2 | 60 | 120 | 10.00 | 20.00 | 20.0 | 1 / 2 | 1 / 1 / 2 | 40.00 | 20 | 78 |
| LNB09 | 6 | 40 | 60 | 6.67 | 13.33 | 10.0 | 3 / 6 | 2 / 4 / 6 | 20.00 | 10 | 36 |

## The pieces (all in the book's own units; the engine already has most of the hooks)
1. STEP-IN HALF-FIRST (Sets planned / B Asia / U1 / U2): first clip = half of the plan (round, at least 1; times min(0.5, factor) when the clip is on). ONE add to the full plan at the FIRST print with open profit >= T/6 (add at the mark, no pullback arm). Add lots halved if another book of the session holds the same side (Sunday set only; item 2 off in B / C / U). After the add the stop floor moves to x = (first_clip_lots * -R + sum(add_lots * add_profit)) / total_lots (never below -R, never lowered): a stop-out of the whole position loses what the first clip alone would have lost at the original stop. Bad start (MX16 only in B / C / planned): no add if the trade's worst before the add was >= R/3 against (10 pts on MX16; 4 pts or R/6 are the neighbours). No partial at T/2 is modelled in the walk (the engine has it).
2. STEP-IN THIRDS (Set C Asia, U3): first clip = plan/3 (>= 1; times min(1/3, factor) with the clip), add to two thirds at the first print >= T/6, to full at the first print >= 2 x T/6 = T/3; floor after each add as above.
3. NO STEP-IN (London in B / C, U4): whole entry = round(plan x factor), at least 1, no adds.
4. FAST-MARKET FIRST CLIP: range = high - low over the previous COMPLETED 1-minute bar plus the forming bar up to the fill (the previous bar is dropped when it has no prints = session gap); factor = min(1, max(1/3, 0.5 x R / range)); no range -> 1. Half-first: first clip = plan x min(0.5, factor); thirds: plan x min(1/3, factor); no step-in: whole entry = plan x factor. Rounded to whole lots, at least 1.
5. FAST CUT (v150 form): ONE check at the first print >= 20 s after the fill: if best open profit < 1 pt and open <= -R/6: close at market. On in Set B for AS-RSI, AS-PNF, LO-CRUDE, LO-BOND, LNB09, N0122, V3B16; OFF on MX16, RDO6, AS-FADE (Set B); ON on every book in U1 / U2; OFF in U3 / U4.
6. 60-MINUTE STAND-DOWN (v148 straight, NO same-side block, NO guard elsewhere): STRAIGHT = a stop exit (loss >= 75 percent of R) on a trade whose best never reached T/6; after it THAT BOOK enters nothing for 60 minutes (inside the same session: Asia 18:00-02:00 ET, London 02:00-08:30 ET). Set B: MX16 and RDO6 only; U2 and U4: every Asia / London book.
7. CHECKLIST REDUCE (v156 as built): the engine's count rule and its reads (mine is a 4-read price proxy: thesis, giving-back, stall, clock; the engine has the full set): once per trade sell floor(position / 2) at market (at least 1, never all); a 1-lot position instead pulls its stop to open profit minus R/4; 'take' counts as the partial. CLOSE instead of reduce and 'off' were the ablation neighbours.
8. ITEM 2 (planned Sunday set only): a book entering the side another book of its session took within the last 30 s and that still holds enters at half the plan.

## The sets
- BARE: whole plan at the signal, own bracket T / R, nothing else.
- PLANNED SUNDAY SET: (1) half-first + bad start R/3 on MX16 + (4) clip + (5) fast cut off on MX16 / RDO6 / AS-FADE + (7) reduce + (8) item 2; London: the same half-first.
- SET B: the planned set with item 2 OFF, the 60-min stand-down (6) on MX16 and RDO6, London step-in OFF (whole entry = plan x factor; clip, fast cut and reduce kept).
- SET C: Set B with thirds (2) instead of half-first in the Asia books.
- U1: half-first (1, no bad start) + clip + fast cut + reduce on EVERY book. U2: U1 + the 60-min stand-down on EVERY book. U3: thirds + clip + reduce (no fast cut, no stand-down). U4: no step-in + clip + 60-min stand-down + reduce.

## What to compare (my tape numbers, all-years income / L6M / last 6 weeks, Asia group at live base lots)
BARE +11,540k / +2,068k / +264k; planned Sunday set +5,605k / +1,417k / +350k; SET B +5,898k / +1,823k / +495k; SET C +4,766k / +1,589k / +299k; U1 +5,676k / +1,546k / +351k; U2 +5,613k / +1,601k / +481k; U3 +4,764k / +1,461k / +244k; U4 +8,778k / +2,186k / +640k. London: BARE +2,996k / +793k / -80k; Sunday +1,258k / +191k / -48k; B = C +2,188k / +590k / -58k; U1 +1,240k / +175k / -43k; U2 +1,239k / +156k / -45k; U3 +1,155k / +66k / -28k; U4 +2,042k / +527k / -58k. The signs and the ORDER matter: U4 > B > U2 ~ U1 ~ Sunday > C > U3 in Asia income; DD runs the other way. Known differences from the engine: my checklist is a 4-read proxy (it acts on about half of the trades where EX-NYPM's full reads act on 90 percent), the aggressor-delta add condition and the pullback arm are not modelled, the other-book overlap sees only my own books, the AS-PNF / LO-CRUDE / LO-BOND lists are ladder lists, and the tape ends before the live fills (no slippage).
