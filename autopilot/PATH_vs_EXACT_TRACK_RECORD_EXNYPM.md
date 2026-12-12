# PATH vs EXACT: TRACK RECORD OF MY PATH LEADS (EX-NYPM, 12 Dec 2026)
Path = my replay on the observed legs (tape); exact = EX-GATE engine. Only cells where both exist are listed; cells with no exact counterpart are marked.

| cell | window | path | exact | sign | size | verdict |
|---|---|---|---|---|---|---|
| NODE C60 cut-half, T25, cap lots | 32 wk | -12,840 | -12,850 | match | within 0.1% | reproduced to the dollar |
| NODE C60 cut-half, T33, cap lots | 32 wk | -9,712 | -9,680 | match | within 0.4% | reproduced |
| DOW C30 cut-half (path: cut30_q +7.1k, cut30_t +5.7k; exact C30 T25) | 32 wk | +5.7k to +7.1k | +2.0k | match | path 3x too big | sign ok, size not |
| DOW C30 | last 13 wk | not computed | -2.7k | n/a | n/a | exact flips sign vs history +1.4k |
| DELTA C30 | 32 wk | 0 to +1.6k | -14.5k | MISS | path flat, exact -14.5k | path missed a loss |
| session NY PM C30 (DOW + DELTA, HIGH size) | 32 wk | -0.3k to +3.0k | -12.6k | partial (cut30_q sign ok, cut30_t wrong) | miss by 10k+ | path cannot be trusted below about 10k |
| 15 worst days, C30 session | 32 wk | about +0.5k / -3.0k | +10.1k | mixed | wrong | path undersized the loss-day benefit |
| WL05 NODE, OFI (path on live lots, v124 print mark) | selected weeks | positive | exact +30.8k / +25.8k | match | exact larger | sign right; the path number was live-lot and half-banked, not comparable in dollars |
| WL05 BOLL, DOW, DELTA | 32 wk | negative or flipped by halves in path | exact +12.1k / +10.9k / +6.8k (rest -1.5k / -6.5k / +6.0k) | path flipped by half, exact positive on the total | n/a | path inconclusive; exact rest says flat |
| Step-in (path: negative everywhere) | 32 wk | -86k to -97k | no exact cell | n/a | n/a | untested exactly; keep OFF |
| KO-FIB HC60 | 32 wk | no path cell | exact +17.8k, rest -10.5k | n/a | n/a | exact only |
| HC120 on NY | by window | flips in path | exact also flips by window | match | n/a | consistent: not a lead |
| DELTA sizer thresholds | halves | flips in path | no exact cell | n/a | n/a | not a lead |

READ: where the path used the same lots and the same rule as the engine (NODE C60 at cap lots) it matched to the dollar. Where the rule mixes books, sizes or the second half of a trade (DELTA C30, session C30) it missed in size or in sign. Rule of thumb for the relay: trust a path lead for sign only when it is large against its weekly noise, never for size; two of the three book-level exact comparisons beyond NODE (DOW size, DELTA sign) disagreed. Treat every path number as a lead to send to EX-GATE, not a result.
