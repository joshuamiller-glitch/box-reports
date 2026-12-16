# JOSH_SUMMARY_EXGATE_v1 (EX-GATE; plain summary for Josh; research only; every number is from a posted page, named in brackets)

## 1. What the lab reproduces of the live strategy (share of live entries from 11-23 to about 12-09 that an engine run also takes, same book, same side, within a minute)
- Asia: the engine run reproduces 34 of 159 live entries (21.4%) [MATCH_RATE_HARNESS_EXGATE_v5, CONSOLIDATED_VERDICTS_EXGATE_v8].
- London: 23 of 73 (31.5%) [MATCH_RATE_HARNESS_EXGATE_v5].
- NY AM: 47 of 115 (40.9%) with the first engine run; 74 of 115 (64.3%) with the fuller book set EX-NYPM built later [DIAL_LIVELIKE_HISTORY_NYAM_V3_EXGATE_v1].
- NY PM: 1 of 42 (2.4%) with the first engine run; 39 of 45 (86.7%) with the fuller book set [DIAL_LIVELIKE_HISTORY_NYPM_V3_EXGATE_v1].
- Adjusted for the roster (the books switched ON by default at that build, and that the lab copy models): Asia 30 of 59 (50.8%), NY AM 71.8%, NY PM 25 of 25 [ROSTER_DEFAULTS_EXGATE_v1].
- Why the lab finds many more trades than live: most of the extra entries are on books that were switched OFF by default at that time (Asia 135 of 166 extra entries, NY AM 115 of 208, NY PM 29 of 49) [ROSTER_DEFAULTS_EXGATE_v1]. Only 38 of 680 live trades sit on a default-OFF book, all in the first two days (unarchived builds) [ROSTER_DEFAULTS_EXGATE_v1].
- AS-DEPTH: all 23 live entries are on one night, 11-23; the lab engine opens 24 to 28 trades that night but matches only 1 to 6 of the 23 [LIVE_GAP_STATS_EXGATE_v1].
- Still missing: nine live books have no signal specification or file in the lab (KO-VWB, KO-VW30B, KO-AVW10, kolnb07, kolnb03, kolnc10, KO-NMC10, NY-RSI, NP-WICK) [LIVE_ID_TO_LAB_MAP_EXGATE_v1]; the lab cell is not the live signal for AS-DEPTH, LO-IMB and NY-OFI (relay status); the relay still owes the KO-FIB delay clock, the AS-DEPTH signal definition and the stops of a few books (konma06, konmd03, KO-NPA02, KO-NPA04, KO-NPA10 are assumed) [LEVERS_IN_LIVE_DOLLARS_EXGATE_v2]; no tape after 12-09 (the engine runs end 12-09).

## 2. The levers (judged on 27 months of Asia and 30 months of NY trades, plus the last 5 weeks)
- SUPPORTED, Asia packs dial 3 (take + give-back + protect at the strongest dial): largest drawdown 33.2 R falls by 8.9 R, and the average result per 100 trades goes UP by 0.61 R [CONSOLIDATED_VERDICTS_EXGATE_v8, DIAL_LIVELIKE_HISTORY_ASIA_LONDON_EXGATE_v1].
- SUPPORTED, Asia give-back dial 3: drawdown down 6.8 R, average result up 1.05 R per 100; it lowers the drawdown in 10 of 10 quarters (packs: 9 of 10) and holds under 8 ways of drawing the confidence interval [DIAL_LIVELIKE_HISTORY_ASIA_LONDON_EXGATE_v1, INTERVAL_SENSITIVITY_EXGATE_v1].
- In dollars at live lots on those trades: drawdown smaller by about $27k (give-back) and $39k (packs); about +$10k and +$6k a month; the early cut dial 1 would cost about $19k a month [LEVERS_IN_LIVE_DOLLARS_EXGATE_v2]. These are modelled amounts without fees, not a forecast.
- Caveats for the Asia result: the scores are out of fold by calendar month (the model that scored each month was trained on the other months, including later ones), and the shipped pack was trained on those same months up to 2026-10, so only Nov-Dec 2026 is unseen; there the packs dial 3 passes (-6.8 R) and the give-back alone does not quite (-5.3 R, interval touches zero) [DIAL_LIVELIKE_HISTORY_ASIA_LONDON_EXGATE_v1].
- NOT supported, NY AM early cut (dial 3): with the full book set the 30-month gain shrinks to -1.4 R and the interval crosses zero; the cost is 1.66 R per 100 [DIAL_LIVELIKE_HISTORY_NYAM_V3_EXGATE_v1].
- NOT supported, NY PM early cut (dial 3): it lowers the drawdown by 10.8 R but all of it comes from one book, NP-ATR; without it the gain is 0.5 R. It costs 1.50 R per 100. NP-ATR's own lock is not in the test yet; EX-NYPM is rerunning with it [DIAL_LIVELIKE_HISTORY_NYPM_V3_EXGATE_v1].
- NOT supported: Asia early cut dial 1 (costs 2.14 R per 100), take, stop-to-entry, the 30- and 60-second guards, entry-flag skip / halve, the 3-minute trail rule, the 15-minute fade gate [CONSOLIDATED_VERDICTS_EXGATE_v8, ENTRY_FLAG_NEW_BASES_EXGATE_v1].
- London: no layer lowers the drawdown over 2,931 trades [DIAL_LIVELIKE_HISTORY_ASIA_LONDON_EXGATE_v1].

## 3. What to do today
Keep the shipped packs and the Asia give-back / packs at their strongest dial; make no early-cut change anywhere; change nothing in London; turn on no flag or rule gate [CONSOLIDATED_VERDICTS_EXGATE_v10].

## 4. Only Josh can decide or supply (as the lead listed them), and what we do not know
- The tape quote for 12-10 to 12-16 (the lab has nothing after 12-09); the start-up and signal logs for 1-8 December; the disk-leak fix.
- We do not know: how the live exits differ from the engine's (the engine uses a lots-model); the exact cut-off of the data the shipped pack was trained on; what a panel switch on a given day did (only the defaults are known); whether the live signals of AS-DEPTH, LO-IMB and NY-OFI equal the lab cells; the exact moment each build went live (taken from first and last live trade) [ROSTER_DEFAULTS_EXGATE_v1].
- Two live rules came in during the window (the one-re-entry rule about 11-28 and the wide-stop day cap about 12-02), so the first days of the 5-week base are compared with engine copies that already had them [ROSTER_DEFAULTS_EXGATE_v1].

## 5. How reliable
- Bases: the long results use the engine's trades at live-like rules (Asia 6,207 trades; NY AM 17,891; NY PM 9,764); the last 5 weeks are short and give wide intervals [DIAL_LIVELIKE_HISTORY_NYAM_V3_EXGATE_v1, DIAL_LIVELIKE_HISTORY_NYPM_V3_EXGATE_v1].
- Coverage: the lab reproduces 21% to 87% of the live entries depending on the session and the base, so every result describes the books the lab can model, not the whole live account [section 1].
- Out of fold and intervals: scores are out of fold by month, not forward in time; the intervals are 90% and one-sided around the drawdown, because each base's worst drawdown sits in one stretch (Asia: 11-06 to 11-23) [INTERVAL_SENSITIVITY_EXGATE_v1].
- What could still change the answer: the NP-ATR lock rerun (NY PM); the book specs still missing and the three books whose lab cell is not the live signal; a month of unseen data for the Asia pack; the relay's owed answers. The Asia result is the most robust (no sign change under any method); the NY results changed twice as books were added [CONSOLIDATED_AUDIT_EXGATE_v1, CONSOLIDATED_VERDICTS_EXGATE_v10].
