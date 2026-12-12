# RUNNER BE0 BY BOOK v2 (W-OPS ~17:00Z 12 Dec; new file; supersedes RUNNER_BE0_BY_BOOK_wops.md for the numbers; code autopilot/RUNNER_BE0_wops_be0_v2.py (code/wops_be0_v2.py); AS-PNF rows autopilot/RUNNER_BE0_ASPNF_ROWS_wops.csv). MECHANICAL, CHAIN LEVEL, 32 weeks, runner legs after the engine half, EXACT PENDING.
## WHAT I FOUND IN THE DIFF vs EX-LON (AS-PNF first)
- RUNNER EXIT: my v1 price used live_runner_exit_pnl_pts_per_lot = the IMPLIED exit (2 x average - 0.5 T): it can exceed the target (AS-PNF 65 pts on T = 45) and is not an observed price. v2 uses the OBSERVED exit = exc_pts on the last row (the live runner exit second). Effect: small on the Asia books (AS-PNF -29.4k implied vs -27.8k observed, uncapped; KO-RVWB -10.3k vs -8.4k; AS-FADE -4.7k vs -4.1k) and large only on NY (NY-NODE +59.3k -> +82.0k, NY-OFI -0.3k -> +5.1k, NP-DOW +25.7k -> +32.2k). So the implied exit is NOT what flips the Asia signs.
- LOTS: v1 used runner_lots_open uncapped (9 of 18 on an 18-lot trade); v2 also gives CAPPED16 (scale by min(lots,16)/lots): AS-PNF -28.4k, KO-RVWB -7.6k, AS-FADE -4.1k: no sign change; LO-CRUDE falls from +15.2k to +3.9k and NP-DOW +32.2k to +28.9k.
- FEES / TICK: BE0 leg = entry less a tick (-0.25 pts) and 4.84 a lot = about 9.84 USD a runner lot: on 34 AS-PNF hit legs x 5 lots = 1.7k: not the cause either.
- FIRST RETURN: mine = the ns flag runner_first_return_to_entry_sec_after_t counted from the FIRST ROW after the half (the half-booking second), valid only if it falls at or before the live runner exit second; exit at entry less a tick. AS-PNF: 34 of 171 legs hit; 12 of them are legs that LATER WON (observed mean +): BE0 gives back -58.2k; 22 are legs that lost: BE0 saves +30.4k; net -27.8k. Engine stop used: the observed exit already contains the engine's -22.5 pts stop (live exits at -15.9 to -19.5 on the losing hit legs: BE0 at -0.25 saves ~16-19 pts a lot).
- UNRESOLVED: EX-LON's AS-PNF +9.7k (and AS-FADE +9.3k, KO-RVWB -0.7k) vs mine -27.8k / -4.1k / -7.6k; LO-BOND (-18.7k vs -20.1k) and kolnb09 (+22.4k vs +16.4k) agree within 5k. My rows are in RUNNER_BE0_ASPNF_ROWS_wops.csv (171 legs: week, day, trade_id, lots, runner lots, first-row second, live runner exit second, first return, hit flag, implied / observed pts, USD live and BE0 uncapped / capped). For the diff I need EX-LON's per-leg rows for AS-PNF (week, trade_id, his live runner exit, his first-return second, his BE0 USD); the most likely causes: (a) his return time counts from a different start (the half-booking time vs first row; or 1-second rows that see a touch my ns flag has after the live exit), (b) his 'tighten' treats winners that return to entry as not stopped (stop lower than entry on the legs that have an engine lock), (c) the window (his observed legs vs 3,108 here). Until the rows are compared the three Asia books are tagged 'SIGN DISPUTED: no BE0 call'.

## CANONICAL TABLE (observed exit, CAPPED16 lots; USD over 32 weeks; engine stop after the half: EXGATE_ENGINE_LOCK_AFTER_HALF_v2.csv)
| book | session | runner legs | hit legs | BE0 change (observed, capped16) | (observed, uncapped) | (implied, uncapped = v1) | call |
|---|---|---|---|---|---|---|---|
| AS-PNF | Asia | 171 | 34 | -28360 | -27764 | -29439 | SIGN DISPUTED |
| NP-DELTA | NY PM | 192 | 29 | -21009 | -21704 | -24654 | NEGATIVE |
| LO-BOND | London | 220 | 23 | -20136 | -20136 | -20621 | NEGATIVE (agrees) |
| KO-NK2 | NY AM | 91 | 18 | -11791 | -11791 | -12445 | NEGATIVE |
| KO-RVWB | Asia | 238 | 36 | -7613 | -8378 | -10288 | SIGN DISPUTED (both small) |
| NY-EMA | NY AM | 87 | 13 | -7425 | -7425 | -7911 | NEGATIVE |
| konmc01 | NY AM | 71 | 18 | -6419 | -6419 | -9618 | NEGATIVE |
| AS-FADE | Asia | 341 | 41 | -4067 | -4067 | -4677 | SIGN DISPUTED |
| KO-NPA04 | NY PM | 91 | 0 | +0 | +0 | +0 | about 0 / no change (engine stop at or above entry) |
| KO-FIB | Asia | 82 | 0 | +0 | +0 | +0 | about 0 / no change (engine stop at or above entry) |
| AS-RSI | Asia | 89 | 0 | +0 | +0 | +0 | about 0 / no change (engine stop at or above entry) |
| KO-V3B16 | Asia | 52 | 0 | +0 | +0 | +0 | about 0 / no change (engine stop at or above entry) |
| NP-BOND | NY PM | 65 | 0 | +0 | +0 | +0 | about 0 / no change (engine stop at or above entry) |
| KO-FADE | Asia | 41 | 0 | +0 | +0 | +0 | about 0 / no change (engine stop at or above entry) |
| NY-FIB | NY AM | 43 | 0 | +0 | +0 | +0 | about 0 / no change (engine stop at or above entry) |
| konma04 | NY AM | 145 | 22 | +539 | +539 | -920 | about 0 |
| LO-CRUDE | London | 166 | 40 | +3942 | +15170 | +14330 | ARTEFACT (engine stop above entry) |
| NY-OFI | NY AM | 172 | 15 | +5145 | +5145 | -309 | POSITIVE |
| NY-BOLL | NY AM | 56 | 9 | +15478 | +15478 | +15184 | POSITIVE |
| kolnb09 | London | 114 | 22 | +16412 | +16412 | +15753 | POSITIVE (agrees with EX-LON) |
| NP-DOW | NY PM | 119 | 26 | +28912 | +32173 | +25693 | POSITIVE |
| NY-NODE | NY AM | 462 | 87 | +78785 | +81965 | +59265 | POSITIVE, both of us? (EX-LON check) |
TOTAL (all books): observed capped16 +42.4k, observed uncapped +59.2k, implied uncapped +9.3k (v1). The total is carried by NY-NODE and NP-DOW; the conclusion 'implied exit exaggerates' is true on NY (NY-NODE +59k -> +82k is the OTHER direction: observed is bigger), so the implied exit did NOT exaggerate BE0 here; it exaggerated KO-RVWB B in EX-LON's other test (different rule).
