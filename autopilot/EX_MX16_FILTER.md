# MX16 range-day filter study (causal features; exact MX16 x6 trade list of TL3_EXS_SN1_AS84_F2; gross P&L; in-sample)

MX16 trades 1247, gross +437k, win-by-day-type: trend days (look-ahead label) +400k on 566 trades, range days +36k on 681.

### Asia range forecast AS_U (known the day before)

| tercile (low -> high) | trades | net all | net per trade | stop rate | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|---|---|---|---|
| 0 (AS_U 0.0003363..0.006719) | 241 | +125k | +517 | 62% | +33k | +50k | +42k | -1k | +0k |
| 1 (AS_U 0.006735..0.009794) | 241 | +88k | +365 | 81% | +66k | -8k | +19k | +11k | +0k |
| 2 (AS_U 0.009798..0.02284) | 241 | +71k | +294 | 87% | -5k | +24k | +8k | +44k | +0k |

### mean range of the previous 5 Asia windows

| tercile (low -> high) | trades | net all | net per trade | stop rate | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|---|---|---|---|
| 0 (prange5 32.9..110) | 391 | +127k | +326 | 41% | +0k | +14k | +57k | -16k | +20k |
| 1 (prange5 112..198.7) | 389 | +162k | +417 | 72% | +39k | +35k | +8k | +62k | +20k |
| 2 (prange5 198.8..481.7) | 394 | +122k | +310 | 85% | +56k | +16k | +3k | +33k | +14k |

### previous Asia window range

| tercile (low -> high) | trades | net all | net per trade | stop rate | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|---|---|---|---|
| 0 (prange 17.75..94) | 392 | +99k | +253 | 43% | +9k | +11k | +17k | -0k | +25k |
| 1 (prange 94.25..195.8) | 392 | +183k | +467 | 70% | +22k | +32k | +61k | +49k | +15k |
| 2 (prange 196..1030) | 393 | +128k | +326 | 86% | +64k | +22k | -10k | +31k | +14k |

### previous Asia window trend ratio

| tercile (low -> high) | trades | net all | net per trade | stop rate | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|---|---|---|---|
| 0 (ptrend 0..0.3359) | 392 | +36k | +93 | 66% | +4k | +13k | +21k | -2k | -6k |
| 1 (ptrend 0.3371..0.6339) | 392 | +223k | +570 | 65% | +48k | +23k | +48k | +61k | +33k |
| 2 (ptrend 0.6359..0.9961) | 393 | +150k | +383 | 68% | +43k | +30k | -1k | +20k | +26k |

### Asia range so far at the entry / 5-window mean range

| tercile (low -> high) | trades | net all | net per trade | stop rate | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|---|---|---|---|
| 0 (sofar_rel 0.08585..0.4282) | 389 | +102k | +263 | 67% | +25k | -24k | -12k | +52k | +18k |
| 1 (sofar_rel 0.4289..0.7537) | 388 | +136k | +350 | 62% | +42k | +53k | +4k | +10k | +21k |
| 2 (sofar_rel 0.7543..5.98) | 389 | +173k | +446 | 69% | +29k | +33k | +76k | +15k | +19k |

## Reading and the causal rule (EX-NYPM, order 'MX16 range-day filter')
- The trend / range split of the earlier anatomy used the day's OWN outcome (|close - open| / range of the same Asia window): it is look-ahead, so it cannot be a filter. Of the causal features, none removes the loss cleanly: MX16 is positive in every tercile of every feature. The one that separates best and is stable is the PREVIOUS Asia window's trend ratio (ptrend): the lowest tercile (ptrend < 0.34) earns +93 per trade (+36k over 3.5 years) against +570 and +383 in the other terciles; per period (P0..P4) the low tercile is +4k / +13k / +21k / -2k / -6k versus +48k / +23k / +48k / +61k / +33k for the middle: positive-or-small in 3 of 5 periods and negative in 2.
- RULE: skip an MX16 entry when ptrend < 0.34, where ptrend = |close - open| / (high - low) of the previous trading date's 18:00 -> 02:00 ET Asia window (known before the 18:00 open; tape, price of every print). It removes 506 of 1,537 MX16 events (33%) but only 8% of MX16's gross, so it is a weak filter by itself: the exact whole-book rows decide.
- BUILT (exact, size-neutral fills + size-neutral target switch, base TL3_EXS_SN1_AS84_F2_TG; queued class -5, 126 rows): TL3_EXS_SN1_AS84_F2_TG_PT34_m16 (MX16 only, ptrend < 0.34), _PT50_m16 (MX16 only, < 0.50: removes 748 of 1,537), _PT34_all (the 0.34 rule on all four Asia books: MX02 1,256 -> 866, MX16 -> 1,031, N0122 503 -> 354, N0083 824 -> 561).
- Other causal features read for completeness: Asia range forecast AS_U (known the day before; only tape days from 2024-11): the higher tercile earns less (+294 per trade vs +517) with an 87% stop rate; previous window range: the middle tercile is best; Asia range so far at the entry relative to the 5-window mean: the higher the better (+446 vs +263): none is a filter on its own.
