# DAY-LOSS-LIMIT VARIANTS (EX-NYPM, 12 Dec 2026; DESCRIPTION; path, cap-10k lots, observed legs, 32 weeks; no model; the live build may not have a day limit (relay question 39); no new entries once the day figure reaches -X; open trades run to their exit)

Variants: A = REALISED closed trades only; B = realised + the BANKED HALVES of open trades (partial results already sold); C = realised + banked halves + MARK-TO-MARKET of the open lots on the print path (NY / NP trades only: print paths exist only for NY sessions); scope POOLED = all sessions, NY-ONLY = NY AM + NY PM trades only counted and limited.

| scope | variant | limit | worst day | 15 worst days sum | total income | income change | days that fire |
|---|---|---|---|---|---|---|---|
| POOLED | none | - | -70246 | -689768 | +1269899 | 0 | 0 |
| POOLED | A realised | 20k | -43070 | -411031 | +1230904 | -38995 | 49 |
| POOLED | A realised | 30k | -43070 | -556579 | +1162434 | -107464 | 29 |
| POOLED | A realised | 40k | -50705 | -657758 | +1218546 | -51353 | 16 |
| POOLED | B + banked halves | 20k | -43070 | -411189 | +1230434 | -39465 | 49 |
| POOLED | B + banked halves | 30k | -43070 | -556579 | +1162434 | -107464 | 29 |
| POOLED | B + banked halves | 40k | -50705 | -659097 | +1216870 | -53028 | 16 |
| NY-ONLY | none | - | -47721 | -415572 | +507027 | 0 | 0 |
| NY-ONLY | A realised | 20k | -32260 | -359433 | +521106 | +14080 | 17 |
| NY-ONLY | A realised | 30k | -33930 | -413677 | +506054 | -972 | 4 |
| NY-ONLY | A realised | 40k | -47721 | -415572 | +507027 | +0 | 0 |
| NY-ONLY | B + banked halves | 20k | -32260 | -359433 | +521106 | +14080 | 17 |
| NY-ONLY | B + banked halves | 30k | -33930 | -413677 | +506054 | -972 | 4 |
| NY-ONLY | B + banked halves | 40k | -47721 | -415572 | +507027 | +0 | 0 |
| NY-ONLY | C + mark-to-market | 20k | -30550 | -362541 | +520141 | +13115 | 18 |
| NY-ONLY | C + mark-to-market | 30k | -33930 | -413677 | +506054 | -972 | 4 |
| NY-ONLY | C + mark-to-market | 40k | -47721 | -415572 | +507027 | +0 | 0 |
READ (EX-NYPM): (1) counting the banked halves (B) changes almost nothing (the halves are small against the losers); open-trade mark-to-market (C) on the NY / NP sessions changes the 20k result by about 1k (worst day -32.3k -> -30.6k): the live build seeing only closed P/L (A) is close to the best case. (2) POOLED (all sessions): a 20k realised-loss limit cuts the worst pooled day -70.2k -> -43.1k and the 15 worst days -689.8k -> -411.0k at an income cost of -39.0k (3 percent of +1,270k); 30k costs -107.5k, 40k -51.4k (non-monotonic). (3) NY-ONLY (limit counted on NY AM + NY PM trades only): a 20k limit IMPROVES the NY / NP result: income +14.1k, worst NY / NP day -47.7k -> -32.3k, 15 worst days sum -415.6k -> -359.4k (the trades taken after a -20k NY loss were net losers over these 32 weeks); 30k: income -1.0k, worst day -33.9k; 40k: no effect. (4) the pooled worst day stays -43.1k at 20k because of Asia nights (the limit counts realised loss across all sessions; an Asia night that has already lost -20k stops the NY sessions of the same start date; the Asia loss itself is not stopped by a limit that is reached only after the Asia trades closed). In-sample, 32 weeks: description only; a day-level limit has not been tested out of sample.
