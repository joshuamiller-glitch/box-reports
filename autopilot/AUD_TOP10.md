# AUD_TOP10: deep check of the ten best AUD_TRIAGE PASS sets (factory2 Y-sets), 30 Nov 2026

Research only. Sets: NP_IRX_Y301, Y502, Y1201, Y701, Y704, Y803, Y705, Y1401 and NY_IRX_Y1202, Y1001 (the ten highest joint scores among PASS).

## ANSWER FIRST

**No set is cleared as a pack. Every one is LEAD at best; two (Y704, Y705) are WITHDRAWN as pack candidates.** The books are clean and causal (bookkeeping, fills, prefix invariance, 100% event reproduction), but they were picked out of a random registry of 4,352 cells and 759,560 (cell x session x way x bracket) combinations (584,994 inside the 4-25 pt target / 90-150 pt stop window; 191,189 in NY PM with 300+ trades). A 200-draw matched null can reach p = 0.005 at best, so after multiplicity none of them can be called significant (Bonferroni: 0.005 x 585,000 is about 2,900; BH would need p of about 2e-4 for rank 1). And the pool itself says NY PM has no early-to-late persistence (below), which is what the earlier clean-pick work found.

## Per set

| set | verdict | what matters |
|---|---|---|
| NP_IRX_Y301 (fade 10/150, dib_40000 swsr60 break) | LEAD (best of the ten; first forward-test candidate) | 1,698 trades (40/month), $204k, weekly DD $9.0k, 37 of 42 months and 15 of 15 quarters positive, longest losing run 3 trades, 28 stops. Matched null p 0.015 (best draw $96k vs real $89k tape). Engine/tape 1.14. Family check: its best early-only neighbour (fade 25/150) read +$122k later. |
| NP_IRX_Y502 (with 12/120, dib_15000 ichimoku tk_cross) | LEAD | 2,003 trades, $193k, 30/42 months, 15/15 quarters, null p 0.005 (1 draw of 200 above real). Year net $32k / $71k / $49k / $40k: peaked 2024. |
| NP_IRX_Y1201 (with 25/120, dlt_250 trendline break) | LEAD | 2,189 trades, $224k; 29/42 months, 12/15 quarters, worst quarter -$23.1k, longest losing run 6 trades; 2023 only $20k, 2025-26 $162k of $224k. Null p 0.015. |
| NP_IRX_Y701 (fade 25/90, wrenko_14 swsr15 retest) | LEAD | 2,998 trades (71/month, up to 179), $266k, 28/42 months, 14/15 quarters; null p 0.040 (draws reach $186k vs real $112k tape: weak). Highest trade count, 6% of time in market. |
| NP_IRX_Y803 (fade 25/90, drb_240 opens false_break) | LEAD | 2,470 trades, $227k; 28/42 months, worst month -$23.6k; 2026 $77k vs 2023 $28k (growing with trade count). Null p 0.040; its early rank in the NP pool is 16,477 of 191,189 (early period weak, 2025-26 strong). |
| NP_IRX_Y1401 (fade 25/90, vib_240 opens false_break_native) | LEAD | 2,454 trades, $212k; worst month -$31.7k (worst quarter the same); null p 0.035; same family as Y803 (do not take both). |
| NY_IRX_Y1202 (with 12/120, drb_40000 sdx3 lim_mid) | LEAD | 1,367 trades, $148k, 29/42 months, worst month -$20.1k; years $44k / $56k / $25k / $23k: decaying. Null p 0.010. NY pool does show persistence (below). |
| NY_IRX_Y1001 (with 25/150, dlt_600 envelope break) | LEAD | 1,460 trades, $185k; 28/41 months, 11/15 quarters, worst month -$20.4k; years $12.5k / $74.6k / $78.3k / $19.7k: two years carry 83% of net; 2026 weak. Null p 0.005. |
| NP_IRX_Y704 (fade 25/90, vsess_50 sdx3 rej) | WITHDRAWN as a pack candidate | Family check: only 6% of its 48 neighbours are positive in both periods, its pool quick-sim later period is $8.9k; worst month -$18.4k, 2024 $22.5k; null p 0.035. |
| NP_IRX_Y705 (with 12/150, vsess_600 tape_div div_fade) | WITHDRAWN as a pack candidate | Early period (to 2025-03) only $3.7k in the pool run and 2023 only $1.4k; 96% of its family negative early; 4 of 243 target exits flagged ambiguous. A late-period-only edge. |

## What was tested

1. **Event reproduction.** For all ten, I re-ran the real trigger code on the stored bar row and the regenerated signals equal the stored event file exactly (signal second + 1 s: 1,992 / 2,614 / 5,074 / 9,572 / 2,875 / 1,442 / 36,905 / 4,518 / 48,078 / 1,847 events, 0 missing). Earlier triage already showed prefix invariance with 0 differences. This is a reproduction with the same library code, **not an independent re-implementation from raw prints: that was NOT done in this window (the ten triggers are swsr60, ichimoku, trendline, swsr15, sdx3, opens, tape_div, envelope: UNCHECKED). It is the one gate still open for any pack.**
2. **Fill realism.** Trades per month 33-71 (max 179 in a month for Y701); median hold 3-21 min; time in market 0.8-6.0% per set; across the ten sets together at most 8 trades (16 lots) are open at once and two or more are open 9.3% of the time (so these ten are largely non-overlapping streams but not independent of the tape). Entry price against the tape at stamped second + 1 s on 300 sampled trades per set: mean adverse 0.0-0.6 pt, 90th percentile 1.6-2.7 pt, worst 5.9-18 pt (the 2 lots walk the book as designed). Tape re-score with 1 lot, $4.84 per lot and the print-by-print rule (stop tested before target on every print) gives engine/tape 1.06-1.19. Trades whose stop and target both fall inside the one exit second are 0-2% of target exits on the tape sample (a contract-roll tape artefact is the likely cause; under stop-first ordering they would be losses, which is what the tape sim already does).
3. **Harder null.** 200 draws per set: events shifted by a random 5-400 days (either direction) with a random side per event, same bracket, same session code, net rescaled to the real trade count. Real is above all but 1-9 draws: p = 0.005 (Y502, Y1001), 0.010 (Y1202), 0.015 (Y301, Y1201), 0.035 (Y1401, Y704), 0.040 (Y701, Y803), 0.045 (Y705). The draw medians are -$6k to -$23k, so the bracket alone is not the edge. Multiplicity: denominator 759,560 combinations (584,994 in the bracket window) from 4,352 cells in nine finished chunks of the random registry; the 242 accepted sets are the survivors of that. None survives Bonferroni or BH at any sensible level with 200 draws.
4. **Time structure.** Per set above: months positive 28-37 of 41-42, quarters 11-15 of 15, worst month -$7.9k (Y502) to -$31.7k (Y1401), longest losing run 1-3 months and 3-6 trades. Y301 and Y502 are the only sets positive in every quarter.
5. **Split sample (pool level).** Using IRX's own pool (759,560 combinations, early = 2023-04..2025-03, late = 2025-04+): in **NY PM** the top 50 combinations by early net earned a median **-$30.4k** later and 32% were positive (pool median -$22.2k, 29% positive); Spearman rank correlation early vs late 0.25; top 10 by early: median late -$41.4k. In **NY AM** the correlation is 0.50 and the top 10 by early earned a median +$56.4k later (60% positive vs 18% for the pool): NY AM persists. In **Asia** the top 50 by early lost later (4% positive vs 16%). So the pool gives no support for NY PM as a session and some support for NY AM. At family level (same trigger cell, 48 bracket / way variants) the early-only best variant read positive later in all ten families (+$8.9k to +$122k), but those families were already filtered on being positive in both windows.

## Note on the earlier clean-pick finding

The pool agrees with it: NY PM combinations do not carry early skill into the later period. The eight NP sets here are what is left after a 585k-combination search; treat them as hypotheses for a forward test, not as books.

## What it would take to release one

Independent re-implementation of the trigger and bar row from raw prints (for Y301 first: dib_40000 + swsr60 break), then a forward test on data after the pick date (IRX_FORWARD_ALL.md machinery) and a matched null with 1,000+ draws. Y301 and Y502 are the candidates with the cleanest time structure. Do not pack two sets of one family (Y803 / Y1401).

## Owners

IRX_: independent trigger re-implementation for Y301, Y502, Y1202; forward register for the survivors. Relay: no pack from this list until then.
