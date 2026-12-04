# EX-GATE: time-decay tightening (tdec) as research on the v96 base (order 2352Z B); PARTIAL, 88 of 192 sets read at 00:15Z

Rule (copy managers code/th_ls/ls_mgr_td.py and ir_mgr_td.py, no live file edited; dx_algo action 'tighten'): key tdec [N_min, f, frac]: N minutes after the fill, if the open profit is below frac x the target distance, move the resting stop to f x the original stop distance, once per trade. Grid N 5 / 10 / 15 / 30 x frac 0 / 0.25 / 0.5 x f 0.5 / 0.75 = 24 sets per book; books = the ones whose stops define v96's 28.5k episode (2025-05-14..16) and the worst week (2024-11-11..17): Asia MF2 (MX16), NY MF6 (NMC01), NY MF1 (NY-FIB), NP MF3 (NP-DOW), NP MF2 (NP-BOND) and, added later, NY MF7 (NMA04), London MF9 (LNB07), Asia MF4 (N0083). Exact, TG, whole book v96 (+4,367k / DD 28.5k / ww -17.4k / wd -24.8k / 153.2), caps scaled, 37 months, in-sample. Reader code/exit_refit/td_wf.py; CSV session_proc/EX_V96_TDEC_partial.csv. Form name n<N>p<frac%>f<f%>.

## Best form per book so far (by whole-book DD, then worst week, then income)
| Book | Best form | Income % | DD | Worst week | Worst day | Luck | Held-out s / d | Nested pick over the grid s / d |
|---|---|---|---|---|---|---|---|---|
| Asia MF2 (MX16) | n15 p0 f75 (15 min, under water -> stop to 0.75 x) | 100.2 | 26.7k (-1.8k) | -17.0k (+0.4k) | -24.8k | 30 | 9 / 10 | 8 / 8 (picks the same form in 3 of 4 shown) |
| NP MF3 (NP-DOW), 16 of 24 sets | n5 p25 f75 | 100.4 | 26.1k (-2.4k) | -16.9k (+0.5k) | -24.2k | 30 | 7 / 8 | 8 / 8 |
| NY MF6 (NMC01) | n10 p50 f75 | 99.3 | 27.5k (-1.0k) | -18.7k (1.3k WORSE) | -27.3k (WORSE) | 30 | 6 / 7 | 6 / 7 |
| NY MF1 (NY-FIB) | n15 p0 f75 | 99.2 | 28.2k | -19.5k (WORSE) | -26.7k | 30 | 2 / 7 | 0 / 1 |
NP MF2 (NP-BOND), NY MF7 (NMA04), London MF9 (LNB07) and Asia MF4 (N0083): sets not yet landed.

## Walk-forward (two forms, the fitted form must hold on the window it was not fitted on)
Switch WF (183-day pick among the grid and none, 14-day step) is unstable: Asia MF2 131.8 / DD 28.9k, NP MF3 110.5 / DD 34.0k, NY MF1 81.1, NY MF6 137.3 / DD 27.3k against v96 133.9 / 28.5k. Fit-on-one-half / judge-on-the-other:
- Asia MF2: fit P4+P3 picks n15 p0 f50 -> on P2..P0 DD 28.6k vs 28.5k, worst week -13.9k vs -9.4k (worse), income 99.0%: FAILS; fit P1+P0 picks n15 p50 f75 -> on P4..P2 DD 26.7k vs 28.5k, ww -16.5k vs -17.4k, income 100.9%: passes.
- NP MF3: fit P4+P3 picks n10 p50 f50 -> DD 28.8k vs 28.5k, ww -16.3k vs -9.4k, income 94.7%: FAILS; fit P1+P0 picks n15 p0 f50 -> DD 24.9k vs 28.5k, ww -13.4k vs -17.4k: passes.
- NY MF6: fit P4+P3 -> DD 26.2k vs 28.5k but ww -10.8k vs -9.4k; reverse DD 27.1k, ww -18.0k vs -17.4k: mixed. NY MF1 fails both.
VERDICT (partial): tdec lowers the whole-book DD by 1.8k to 2.4k in-sample on Asia MX16 and NP-DOW at no income cost, and it holds out in the 10-split test (9 / 10 and 7 / 8), but the parameter is not stable under a forward fit (the form picked on the first half fails on the second half for both books), so by the order's rule (report only if it passes held-out AND equal-DD walk-forward) it does NOT pass. It is shown here as evidence, not as a deliverable. The remaining 104 sets (NP MF2, NMA04, LNB07, N0083, rest of NP MF3) are still landing; this page is updated when they do.

## Note on the lead rows (EX-GATE, 4 Dec): sessions of the NT8_PL / MX17 events
The three leads MX17, NT8_PL_BAR_rv_10_7 and NT8_PL_SW_L5R10 were first described as 'all-session' from a minute-of-day range 0..1439: that was wrong. Entry hours (ET): MX17 18-23 and 0-1 (1,557 events); PL_BAR 18-23 and 0-1 plus 2 events at 16:00 (3,152); PL_SW 18-23 and 0-1 plus 3 events at 16:00 (2,677). They are Asia-session cells (18:00-02:00 ET); none has an entry in the London, NY AM or NY PM windows. So the unsplit Asia-set rows TL3_EXG_LD_* are the correct form (Asia 15-min open delay, Asia stack cap, Asia layers); the split sets TL3_EXG_LS_<cell>_AS_TG (the Asia window only, dropping the 2-3 events at 16:00) are queued as the reference. OOS17_tick_300's mislabel in the earlier pages ('entries at every hour') had the same origin; see the hour counts printed with this note.

## UPDATE 4 Dec 00:50Z: all 192 sets read (8 books on the v96 base; the v98-base rebuilds and NMA06 / NMD03 are queued, TL3_EXG_TD_{NY_MF8,NY_MF11,AS98_MF2,AS98_MF4,NP98_MF3}_*)
v96: +4,367k / DD 28.5k / ww -17.4k / wd -24.8k. Best form per book by (DD, worst week, income), held-out (10 splits), nested pick over the 24 forms inside training, and the forward test (fit on P4+P3 = 2024-05-13..2025-05-12, judge P2+P1+P0; reverse = fit P1+P0, judge P4+P3+P2). CSV session_proc/EX_V96_TDEC_all8.csv.
| Book | Best in-sample form | Income / DD / ww / wd | Luck | Held-out s / d | Nested s / d | Forward test (fit older, judge newer): judge-window DD vs plain, ww vs plain, income | Reverse |
|---|---|---|---|---|---|---|---|
| Asia MF2 MX16 | n15 p0 f75 | 100.2% / 26.7k / -17.0k / -24.8k | 30 | 9 / 10 | 8 / 8 | 28.6k vs 28.5k, ww -13.9k vs -9.4k, 99.0% | FAIL | passes (26.7k vs 28.5k) |
| Asia MF4 N0083 | n30 p25 f75 | 99.0% / 28.5k / -16.9k / -28.2k | 21 | 1 / 8 | 0 / 0 | 31.9k vs 28.5k | FAIL | flat |
| London MF9 LNB07 | n30 p50 f50 | 99.5% / 27.7k / -18.9k / -24.3k | 30 | 5 / 10 | 5 / 9 | 27.7k vs 28.5k, ww -8.9k vs -9.4k, 99.5%, score 88.3 vs 86.0 | PASSES (the only book) | flat (28.5k) |
| NP MF2 NP-BOND | n5 p0 f50 | 98.6% / 27.1k / -17.4k / -24.8k | 30 | 4 / 8 | 2 / 6 | 27.7k vs 28.5k, ww -12.0k vs -9.4k (worse), 99.1% | fails on ww | flat |
| NP MF3 NP-DOW | n30 p25 f50 | 98.2% / 24.9k / -16.9k / -24.8k | 30 | 7 / 9 | 5 / 5 | 28.8k vs 28.5k, ww -15.6k vs -9.4k, 95.2% | FAIL | passes (24.9k) |
| NY MF1 NY-FIB | n15 p0 f75 | 99.2% / 28.2k / -19.5k / -26.7k | 30 | 2 / 7 | 0 / 1 | 34.1k vs 28.5k | FAIL | fail |
| NY MF6 NMC01 | n10 p50 f75 | 99.3% / 27.5k / -18.7k / -27.3k | 30 | 6 / 7 | 6 / 7 | 26.2k vs 28.5k, ww -10.8k vs -9.4k (worse), 99.0% | mixed (DD better, ww and worst day worse) | mixed |
| NY MF7 NMA04 | n5 p25 f50 | 99.8% / 27.6k / -18.3k / -24.8k | 29 | 5 / 5 | 2 / 4 | 28.5k vs 28.5k, ww -10.0k vs -9.4k | FAIL | small |
VERDICT on the first read: no tdec form passes the forward test on a book whose stops define the 28.5k episode (Asia MX16, NP-DOW, NP-BOND, NMC01, NY-FIB, NMA04): the older-half pick fails on the newer half every time (DD no better, worst week worse; NP-DOW also loses 4.8% of income). The one book whose older-half pick improves the newer half is London MF9 (LNB07): n30 p25 f50 gives DD 27.7k vs 28.5k, ww -8.9k vs -9.4k, income 99.5%, score 88.3 vs 86.0, but its 10-split held-out is only 5 / 10 on score (the best-DD form n30 p50 f50 deepens the whole-book worst week to -18.9k), and the reverse direction is flat: a weak lead, not a pass. The tdec rule is therefore NOT a deliverable on the v96 base; the v98-base rows decide for MX16, N0083 and NP-DOW, and NMA06 / NMD03 are new.
