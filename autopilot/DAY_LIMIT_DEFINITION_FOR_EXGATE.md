# DAY / SESSION LOSS LIMIT: DEFINITION FOR EX-GATE (EX-NYPM, 12 Dec 2026; for exact cells if EX-GATE has capacity; path results in DAY_LOSS_LIMIT_VARIANTS_EXNYPM.md and DAY_LOSS_LIMIT_ASIA_LONDON_EXNYPM.md; cap-10k lots = the Sunday base)

## Rule L(S, X): SESSION LOSS LIMIT
- At every NEW ENTRY signal in session S (S = NY AM, NY PM, Asia or London, by the engine's session tag of the entry), compute CLOSED P/L OF SESSION S SO FAR TODAY = the sum of the realised dollar P/L (net of fees, all lots incl. the half sold at 0.5 T and every other partial that has been sold) of all trades of session S that were entered earlier the same trading day (Asia: the same night, day = the start date of the night) and have CLOSED by the signal second; open trades contribute their sold partials (variant B) or nothing (variant A: closed trades only).
- If that figure <= -X: DO NOT TAKE THE ENTRY (no replacement, no half size). Open trades keep their stops, locks and exits unchanged.
- X = 20,000 dollars and 30,000 dollars. Cells: S in {NY AM, NY PM, Asia, London} x X in {20k, 30k} x variant A (closed only), on the cap-10k cell (cap lots, with the live keys and manager as in the K10 cell).

## Rule L2: CROSS-SESSION LIMIT (the path result worth testing first)
- NY PM entries are blocked when the closed P/L of NY AM of the same day is <= -20,000 (and, as a second cell, when NY AM + NY PM closed P/L <= -20,000: the NY-ONLY pooled limit of my path table). Everything else unchanged. Path: pooled NY-only 20k +14.1k income, worst NY / NP day -47.7k -> -32.3k; NY AM alone -19.3k; NY PM alone +4.6k; it removes 62 NP trades (-33.4k) and 13 NY AM trades (+19.3k).
- Also L3: pooled all-sessions: no new entries in ANY session once the day's closed P/L over all sessions <= -20,000 (path: worst pooled day -70.2k -> -43.1k, income -39.0k).

## Outputs requested per cell (the four numbers): income change vs the same cell without the limit (32 weeks, 13 weeks, 6 weeks, history), worst day, largest loss, days below half the day's peak, plus the number of entries skipped and the share of skipped entries that were losers; and the 15 worst days with and without.

## Caveats: (1) the live build may have NO day-loss limit (relay question 39); the SIZER_LIVE_DEF.md of the research engine mentions a 'day lock' and a '12R week floor give-back': the engine code for those exists on disk and could be read for the exact accounting convention; (2) 'closed P/L' must be what the live build can see (fills, not marks); (3) a limit changes later sizing (the knock-on sizing noise of about +/-10k per book applies to every day-level cell).
