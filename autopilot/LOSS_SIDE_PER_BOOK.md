# LOSS_SIDE_PER_BOOK (W-SUNDAY-LS; order 1618Z row 4 and 1611Z item 2): best tested loss-side rule per book

Tested rules (EXIT_MGMT_KEYS.md, W-SUNDAY exact sets sun_<code>_M, live mix, 42 months): cu40/60/80 = flat early cut at 40/60/80% of the stop S0; cx = same only on fresh context; sc50_10 / sc67_10 = scratch (after a drawdown of 50 / 67% S0 leave when back within 10% S0); nf10/20/30 = no-follow-through exit at 10/20/30 min; stk30 = stuck-trade exit at 30 min; cut15 = cut-at-15-min. These REPLACE the book's own live loss rule in that set and keep its profit-side TH as live. v0.3 desk-manager loss rows are not per-book sets and are not in this table.

Selection rule (stated before reading): among the rules with L6M income gap not below -3% of the live mix L6M income and a max-DD gap >= 0, the one with the best max-DD gap; if none, the rule with the smallest DD loss and the smallest income cost, marked WEAK. full = count of full stop-outs (Stop or EarlyCut at a loss >= 0.75 x S0) of the tested book over 42 months, live after the slash, and $ lost.


## AS-NR7 (live: full stops 777 / $1982k over 42 months; live mix income $915k, DD $-68k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **cx60** | -69k | +1k | +2k | -56k / -3k | -8k / -3k | 534 | $1415k | WEAK |
| sc50_10 | -241k | -2k | -1k | -140k / -9k | -38k / +0k | 605 | $1489k | WEAK |
| sc67_10 | -109k | -4k | +1k | -79k / -3k | -14k / +10k | 686 | $1710k | WEAK |
| cx80 | -22k | -4k | -0k | -33k / +1k | -6k / +0k | 835 | $2011k | WEAK |
| cut15 | -7k | -5k | -5k | +15k / -1k | -1k / +6k | 710 | $1801k | WEAK |
| stk30 | -153k | -8k | +0k | -13k / -8k | -17k / +10k | 596 | $1527k | WEAK |
| cx40 | -88k | -15k | -9k | -80k / +1k | -16k / -1k | 552 | $1440k | WEAK |
| nf30 | -106k | -17k | +0k | +13k / +2k | +11k / +14k | 545 | $1345k | WEAK |
| cu80 | -107k | -24k | +1k | -66k / +4k | -0k / +8k | 953 | $2079k | WEAK |
| nf10 | -414k | -31k | -9k | -108k / -0k | -21k / +9k | 384 | $949k | WEAK |
| cu40 | -375k | -43k | -7k | -176k / -19k | -27k / +14k | 3 | $5k | WEAK |
| cu60 | -293k | -47k | -4k | -132k / +0k | -26k / +13k | 43 | $105k | WEAK |
| nf20 | -282k | -63k | -8k | +48k / +4k | +42k / +11k | 428 | $1077k | WEAK |

BEST loss-side rule: `cx60` key {"rules": [{"kind": "flat", "p": {"d": 24.0}, "ctx": ["fresh"]}]}; income -69k, max DD +1k, full stops 777 -> 534.

## AS-RSI (live: full stops 114 / $428k over 42 months; live mix income $915k, DD $-68k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **cu40** | -147k | +2k | -6k | -86k / -3k | -31k / +14k | 0 | $0k | WEAK |
| cu60 | -43k | -0k | -3k | -32k / +1k | -21k / +11k | 2 | $6k | WEAK |
| sc67_10 | -5k | -0k | -3k | -3k / +0k | -9k / +0k | 109 | $409k | WEAK |
| nf30 | -134k | -2k | -5k | -59k / -3k | -27k / +8k | 69 | $259k | WEAK |
| sc50_10 | -47k | -2k | +1k | -36k / -4k | -10k / +0k | 96 | $365k | WEAK |
| cx40 | -27k | -3k | -6k | -14k / -3k | +5k / +2k | 98 | $379k | WEAK |
| cut15 | +14k | -5k | -2k | +5k / +0k | +16k / +2k | 106 | $398k | WEAK |
| cx60 | -11k | -5k | -3k | +0k / +1k | +10k / +2k | 98 | $379k | WEAK |
| stk30 | -114k | -7k | -0k | -51k / -3k | -11k / +8k | 78 | $305k | WEAK |
| cx80 | +11k | -7k | -1k | +9k / +0k | +21k / +2k | 131 | $478k | WEAK |
| cu80 | -19k | -10k | -3k | -10k / +0k | -5k / +7k | 160 | $515k | WEAK |
| nf20 | -254k | -11k | -3k | -94k / -2k | -15k / -1k | 51 | $202k | WEAK |
| nf10 | -174k | -12k | +1k | -81k / -3k | -34k / +10k | 28 | $106k | WEAK |

BEST loss-side rule: `cu40` key {"rules": [{"kind": "flat", "p": {"d": 24.0}}]}; income -147k, max DD +2k, full stops 114 -> 0.

## AS-VWAPBRK (live: full stops 691 / $2217k over 42 months; live mix income $915k, DD $-68k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| sc50_10 | +8k | +7k | +2k | -75k / +1k | -33k / -4k | 514 | $1627k |  |
| **stk30** | -164k | +6k | +1k | -2k / +6k | -13k / +1k | 471 | $1502k |  |
| cx40 | -66k | +6k | -7k | -22k / -1k | +19k / +8k | 554 | $1808k |  |
| sc67_10 | +14k | +3k | -4k | -66k / -6k | -29k / -11k | 607 | $1919k |  |
| cx80 | -25k | +2k | +2k | -27k / +0k | -8k / +1k | 722 | $2225k |  |
| cut15 | -7k | -0k | +2k | -22k / +4k | -19k / -0k | 596 | $1890k |  |
| cx60 | -37k | -4k | -7k | -29k / +3k | +7k / +2k | 553 | $1803k |  |
| nf10 | -324k | -6k | +5k | -85k / -1k | -42k / +6k | 274 | $837k |  |
| nf20 | -220k | -10k | +3k | -41k / -0k | -23k / -1k | 348 | $1083k |  |
| cu40 | -325k | -19k | -1k | -124k / -7k | -51k / -12k | 6 | $25k |  |
| cu80 | -182k | -22k | -3k | -99k / -0k | -42k / -5k | 850 | $2337k |  |
| nf30 | -239k | -30k | -6k | -2k / +6k | -6k / +1k | 467 | $1460k |  |
| cu60 | -306k | -54k | -7k | -148k / -16k | -58k / -21k | 38 | $123k |  |

BEST loss-side rule: `stk30` key {"rec": {"stuck": [30, 0.25]}}; income -164k, max DD +6k, full stops 691 -> 471.

## LO-CRUDE (live: full stops 116 / $1641k over 42 months; live mix income $914k, DD $-213k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **stk30** | -263k | +13k | +8k | -197k / -29k | -88k / -30k | 48 | $673k | WEAK |
| sc50_10 | -30k | +10k | +19k | -173k / -11k | -65k / -11k | 102 | $1445k | WEAK |
| nf30 | -142k | +6k | +9k | -210k / -27k | -104k / -27k | 50 | $681k | WEAK |
| sc67_10 | -45k | +6k | +15k | -65k / +0k | -8k / +0k | 113 | $1601k | WEAK |
| cut15 | -110k | -1k | +6k | -97k / -2k | -8k / +0k | 104 | $1468k | WEAK |
| cx80 | -28k | -15k | +0k | -28k / -10k | -34k / -11k | 135 | $1764k | WEAK |
| cx40 | -134k | -18k | -8k | -82k / -9k | -84k / -9k | 79 | $1119k | WEAK |
| cu60 | -288k | -20k | +31k | -247k / -13k | -72k / -12k | 2 | $23k | WEAK |
| nf20 | -255k | -25k | -22k | -196k / -23k | -42k / -0k | 30 | $406k | WEAK |
| cx60 | -170k | -32k | +0k | -86k / -14k | -58k / -14k | 78 | $1105k | WEAK |
| nf10 | -538k | -51k | -2k | -311k / -27k | -88k / -3k | 21 | $294k | WEAK |
| cu80 | -166k | -55k | -4k | -123k / -8k | -62k / -9k | 170 | $2009k | WEAK |
| cu40 | -315k | -60k | +24k | -287k / -18k | -103k / -19k | 0 | $0k | WEAK |

BEST loss-side rule: `stk30` key {"rec": {"stuck": [30, 0.25]}}; income -263k, max DD +13k, full stops 116 -> 48.

## LO-IMB (live: full stops 1183 / $4174k over 42 months; live mix income $914k, DD $-213k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **stk30** | -39k | +12k | +1k | -3k / +1k | -11k / +1k | 985 | $3473k |  |
| sc67_10 | -48k | +10k | +19k | -20k / -2k | +2k / -3k | 1073 | $3788k |  |
| cut15 | +13k | -4k | +1k | -8k / -4k | -16k / -4k | 1059 | $3735k |  |
| cx60 | -69k | -6k | +2k | -37k / -9k | -34k / -9k | 965 | $3398k |  |
| cx80 | -59k | -10k | +1k | -12k / -3k | -2k / -4k | 1271 | $4299k |  |
| nf30 | -168k | -12k | +4k | -37k / -2k | -49k / +0k | 933 | $3268k |  |
| sc50_10 | -139k | -17k | +37k | -85k / -14k | -42k / -14k | 950 | $3354k |  |
| nf10 | -287k | -25k | +14k | -40k / -3k | -19k / -4k | 659 | $2296k |  |
| cx40 | -149k | -39k | +1k | -43k / -7k | -39k / -8k | 1000 | $3526k |  |
| nf20 | -314k | -43k | +21k | -70k / -15k | -60k / -15k | 793 | $2765k |  |
| cu80 | -191k | -51k | +5k | -42k / -8k | -49k / -9k | 1461 | $4429k |  |
| cu60 | -330k | -85k | +24k | -108k / -12k | -62k / -12k | 101 | $303k |  |
| cu40 | -626k | -182k | +13k | -190k / -18k | -109k / -10k | 21 | $63k |  |

BEST loss-side rule: `stk30` key {"rec": {"stuck": [30, 0.25]}}; income -39k, max DD +12k, full stops 1183 -> 985.

## LO-ZB (live: full stops 237 / $1123k over 42 months; live mix income $914k, DD $-213k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **cx80** | +44k | +12k | +4k | +4k / -9k | -8k / -4k | 274 | $1208k |  |
| cut15 | +13k | +8k | +4k | +0k / +0k | +4k / +0k | 224 | $1061k |  |
| nf30 | -119k | +3k | +6k | +16k / -16k | +34k / -7k | 126 | $583k |  |
| sc50_10 | +47k | -3k | -1k | +35k / +1k | +30k / +1k | 212 | $1004k |  |
| cx60 | -25k | -4k | +10k | -43k / -7k | -25k / -5k | 176 | $834k |  |
| sc67_10 | -20k | -11k | -8k | +14k / -0k | -6k / +0k | 232 | $1100k |  |
| stk30 | -187k | -15k | +2k | +40k / -6k | +25k / -7k | 98 | $463k |  |
| cu80 | +31k | -18k | +15k | +47k / -12k | +10k / -13k | 347 | $1364k |  |
| nf20 | -213k | -29k | +6k | +39k / -8k | +35k / -3k | 80 | $370k |  |
| cu60 | -9k | -35k | -9k | +2k / -14k | +12k / -14k | 2 | $8k |  |
| cx40 | -71k | -36k | +10k | -19k / -8k | -7k / +4k | 191 | $904k |  |
| cu40 | -105k | -45k | +3k | +2k / -12k | +21k / -13k | 2 | $9k |  |
| nf10 | -474k | -74k | -4k | -53k / -14k | -0k / +4k | 85 | $396k |  |

BEST loss-side rule: `cx80` key {"rules": [{"kind": "flat", "p": {"d": 96.0}, "ctx": ["fresh"]}]}; income +44k, max DD +12k, full stops 237 -> 274.

## NP-CONF (live: full stops 163 / $960k over 42 months; live mix income $1572k, DD $-98k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **cut15** | -9k | +5k | +5k | +0k / +2k | +3k / +2k | 141 | $823k |  |
| sc67_10 | -156k | +1k | +5k | -27k / -9k | -31k / -9k | 156 | $923k |  |
| sc50_10 | -138k | +1k | +5k | -53k / -9k | -25k / -9k | 139 | $822k |  |
| nf20 | -365k | -6k | +2k | -34k / -9k | -14k / -9k | 80 | $449k |  |
| stk30 | -179k | -6k | -2k | -57k / -9k | -43k / -9k | 115 | $678k |  |
| cu60 | -293k | -8k | +9k | -20k / -12k | -32k / -12k | 2 | $9k |  |
| cx60 | -182k | -9k | +5k | +5k / -12k | -27k / -12k | 55 | $305k |  |
| cx80 | -151k | -11k | +2k | +7k / +1k | +5k / +1k | 229 | $1178k |  |
| nf30 | -260k | -11k | -0k | -71k / -9k | -54k / -9k | 105 | $602k |  |
| cu80 | -210k | -13k | +4k | -2k / +0k | +6k / +1k | 256 | $1265k |  |
| cx40 | -299k | -31k | +7k | -46k / -9k | -75k / -9k | 66 | $365k |  |
| nf10 | -359k | -32k | +3k | -90k / -8k | -53k / -8k | 64 | $355k |  |
| cu40 | -435k | -35k | +19k | -81k / -10k | -66k / -10k | 1 | $4k |  |

BEST loss-side rule: `cut15` key {"rec": {"cutat": [15, 0.5]}}; income -9k, max DD +5k, full stops 163 -> 141.

## NP-MACD (live: full stops 289 / $1875k over 42 months; live mix income $1210k, DD $-153k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| nf30 | -148k | +13k | +0k | -19k / +0k | -2k / -9k | 171 | $1094k |  |
| cu40 | -219k | +8k | -2k | -65k / +5k | -26k / -7k | 2 | $9k |  |
| cx80 | -68k | +2k | -1k | -34k / -6k | -3k / -12k | 354 | $2089k |  |
| **cut15** | +31k | +1k | +1k | -3k / +0k | +0k / +0k | 233 | $1501k |  |
| cx60 | -227k | -4k | -1k | -54k / -2k | -15k / -10k | 172 | $1096k |  |
| stk30 | -74k | -6k | +1k | -21k / +0k | -12k / -1k | 161 | $1053k |  |
| nf10 | -246k | -7k | -2k | -104k / -1k | -34k / -12k | 86 | $537k |  |
| cu60 | -180k | -10k | -1k | -54k / +0k | -26k / -12k | 6 | $36k |  |
| sc67_10 | -48k | -10k | +0k | -7k / +0k | +13k / -1k | 271 | $1754k |  |
| cu80 | -67k | -13k | -1k | -54k / -4k | -14k / -16k | 411 | $2216k |  |
| sc50_10 | -34k | -13k | -8k | -1k / +5k | +20k / -2k | 252 | $1594k |  |
| cx40 | -258k | -17k | +2k | -106k / -5k | -46k / -17k | 182 | $1176k |  |
| nf20 | -154k | -30k | +2k | -45k / -2k | -10k / +1k | 134 | $845k |  |

BEST loss-side rule: `cut15` key {"rec": {"cutat": [15, 0.5]}}; income +31k, max DD +1k, full stops 289 -> 233.

## NP-YM (live: full stops 204 / $1117k over 42 months; live mix income $1129k, DD $-127k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| stk30 | -34k | +27k | +1k | -17k / +3k | -6k / -0k | 121 | $660k |  |
| nf30 | -82k | +22k | -0k | -25k / +4k | -16k / -0k | 110 | $580k |  |
| sc50_10 | -8k | +14k | -1k | -13k / +2k | -19k / -3k | 170 | $904k |  |
| **nf20** | -51k | +14k | +0k | +3k / +4k | -14k / -0k | 77 | $407k |  |
| nf10 | -187k | +11k | +1k | -62k / -0k | -54k / -5k | 66 | $354k |  |
| cu60 | -107k | +4k | -4k | -31k / +4k | -9k / +1k | 3 | $11k |  |
| cx40 | -166k | +4k | -3k | -57k / -4k | -30k / -9k | 71 | $388k |  |
| cx60 | -103k | +3k | -3k | -43k / +4k | -15k / +0k | 71 | $387k |  |
| cut15 | -17k | +1k | +0k | -11k / +0k | -6k / +0k | 176 | $978k |  |
| cx80 | -56k | -1k | -3k | -43k / +1k | -25k / +0k | 255 | $1218k |  |
| cu40 | -140k | -2k | -2k | -40k / -1k | -41k / -6k | 0 | $0k |  |
| sc67_10 | -38k | -4k | +0k | -8k / +4k | +0k / +0k | 189 | $1021k |  |
| cu80 | -58k | -7k | -6k | -43k / +1k | -22k / +1k | 275 | $1263k |  |

BEST loss-side rule: `nf20` key {"rules": [{"kind": "nft", "p": {"X": 8.0, "N": 20}}]}; income -51k, max DD +14k, full stops 204 -> 77.

## NP-ZN (live: full stops 115 / $813k over 42 months; live mix income $1129k, DD $-127k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **cut15** | -55k | +21k | -0k | -8k / +2k | +4k / -1k | 76 | $639k |  |
| sc67_10 | -85k | +18k | +5k | -57k / +2k | -26k / -1k | 81 | $675k |  |
| cu60 | -104k | +11k | -3k | -8k / +2k | -10k / -3k | 3 | $29k |  |
| cx60 | -48k | +1k | -1k | -33k / +1k | -15k / -4k | 36 | $298k |  |
| sc50_10 | -193k | +0k | +4k | -46k / -5k | -41k / -10k | 72 | $605k |  |
| cu80 | +0k | +0k | +0k | +0k / +0k | +0k / +0k | 115 | $813k |  |
| cx80 | -55k | -2k | -2k | -29k / +0k | -2k / +0k | 104 | $768k |  |
| nf20 | -390k | -3k | -1k | -107k / +1k | -50k / -3k | 42 | $375k |  |
| stk30 | -274k | -10k | +4k | -85k / -5k | -23k / +2k | 55 | $463k |  |
| nf30 | -299k | -34k | +4k | -97k / -5k | -24k / +3k | 56 | $451k |  |
| cx40 | -305k | -78k | +2k | -42k / +5k | -32k / +0k | 47 | $405k |  |
| nf10 | -404k | -80k | +1k | -89k / -6k | -102k / -11k | 23 | $215k |  |
| cu40 | -307k | -81k | +1k | -31k / -2k | -32k / +0k | 0 | $0k |  |

BEST loss-side rule: `cut15` key {"rec": {"cutat": [15, 0.5]}}; income -55k, max DD +21k, full stops 115 -> 76.

## NY-FIB (live: full stops 380 / $3588k over 42 months; live mix income $3498k, DD $-164k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| sc50_10 | -1k | +33k | +3k | -94k / +10k | -80k / -3k | 363 | $3377k |  |
| **stk30** | +6k | +17k | +1k | -23k / -8k | -25k / -13k | 303 | $2811k |  |
| cu80 | -192k | +15k | +21k | -204k / -24k | -149k / -32k | 544 | $4265k |  |
| sc67_10 | +13k | +6k | -4k | -1k / +6k | -24k / -3k | 377 | $3575k |  |
| cx80 | -227k | +4k | +6k | -246k / -23k | -190k / -44k | 441 | $3913k |  |
| nf30 | -276k | -6k | -3k | -114k / -9k | -42k / -31k | 301 | $2733k |  |
| cu40 | -854k | -14k | -13k | -560k / -39k | -442k / -60k | 2 | $12k |  |
| cx40 | -654k | -24k | +1k | -305k / -6k | -193k / -27k | 335 | $3262k |  |
| cu60 | -773k | -25k | +19k | -591k / -16k | -372k / -37k | 10 | $72k |  |
| cut15 | -52k | -38k | +0k | -12k / -39k | -27k / +0k | 327 | $3051k |  |
| cx60 | -359k | -38k | +3k | -295k / -34k | -218k / -56k | 295 | $2858k |  |
| nf10 | -609k | -53k | +0k | -371k / -4k | -198k / -19k | 204 | $1867k |  |
| nf20 | -293k | -150k | +10k | -118k / +12k | -121k / -9k | 230 | $2083k |  |

BEST loss-side rule: `stk30` key {"rec": {"stuck": [30, 0.25]}}; income +6k, max DD +17k, full stops 380 -> 303.

## NY-NODE (live: full stops 575 / $3998k over 42 months; live mix income $3498k, DD $-164k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **cx40** | -1k | +28k | +9k | -24k / -1k | -34k / -1k | 525 | $3656k |  |
| cx60 | -142k | +20k | +3k | -47k / -4k | -52k / -2k | 509 | $3569k |  |
| sc50_10 | -106k | +20k | +0k | -120k / +5k | -43k / -16k | 527 | $3658k |  |
| cu60 | -711k | +15k | +0k | -291k / -32k | -171k / -53k | 27 | $158k |  |
| sc67_10 | -38k | +11k | +0k | -68k / +5k | -13k / -3k | 554 | $3848k |  |
| cx80 | -117k | +11k | +2k | -30k / +1k | -37k / -5k | 611 | $4142k |  |
| cu80 | -339k | -2k | +9k | -96k / +6k | -29k / -4k | 805 | $4766k |  |
| cut15 | -127k | -2k | +4k | -66k / +6k | -70k / -4k | 483 | $3366k |  |
| stk30 | -107k | -3k | +4k | -53k / -2k | -32k / -9k | 472 | $3267k |  |
| nf30 | -93k | -8k | +4k | -61k / -6k | -26k / -4k | 492 | $3350k |  |
| nf20 | -238k | -29k | +2k | -50k / +1k | -42k / -4k | 444 | $3002k |  |
| cu40 | -1066k | -52k | -23k | -507k / -34k | -185k / -56k | 4 | $26k |  |
| nf10 | -503k | -59k | +27k | -157k / -7k | -123k / -28k | 329 | $2185k |  |

BEST loss-side rule: `cx40` key {"rules": [{"kind": "flat", "p": {"d": 36.0}, "ctx": ["fresh"]}]}; income -1k, max DD +28k, full stops 575 -> 525.

## NY-OFI (live: full stops 987 / $2706k over 42 months; live mix income $3498k, DD $-164k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| **cut15** | -17k | +4k | +1k | -7k / +0k | -5k / +2k | 891 | $2434k |  |
| cx60 | -39k | +2k | +0k | -29k / +1k | -25k / -1k | 797 | $2195k |  |
| sc50_10 | -213k | +2k | +7k | -32k / +2k | -38k / -4k | 770 | $2093k |  |
| cx40 | -79k | -0k | +0k | -42k / +3k | -42k / +0k | 796 | $2191k |  |
| stk30 | +21k | -0k | +0k | +4k / +0k | +3k / +2k | 935 | $2554k |  |
| cu80 | -145k | -1k | +5k | -61k / +1k | -44k / -10k | 1151 | $2727k |  |
| sc67_10 | -196k | -2k | +7k | -90k / +0k | -56k / -9k | 896 | $2451k |  |
| cx80 | -10k | -4k | +0k | +3k / +1k | +0k / +1k | 1025 | $2710k |  |
| cu60 | -409k | -6k | +6k | -139k / -1k | -97k / -22k | 67 | $160k |  |
| nf10 | -181k | -7k | -2k | -42k / +2k | -41k / -8k | 689 | $1847k |  |
| nf20 | -221k | -7k | +3k | -31k / +2k | -21k / +1k | 810 | $2188k |  |
| nf30 | -7k | -9k | +6k | +3k / -1k | -8k / +2k | 876 | $2376k |  |
| cu40 | -472k | -17k | +10k | -114k / +4k | -71k / -15k | 7 | $16k |  |

BEST loss-side rule: `cut15` key {"rec": {"cutat": [15, 0.5]}}; income -17k, max DD +4k, full stops 987 -> 891.

## NY-VALUE (live: full stops 785 / $3585k over 42 months; live mix income $3498k, DD $-164k)

| code | income gap | max DD gap | worst wk gap | L6M inc / DD | L3M inc / DD | full stops | full-stop $ | WEAK? |
|---|---|---|---|---|---|---|---|---|
| cx60 | -166k | +6k | -11k | -125k / +3k | -139k / -5k | 681 | $3072k |  |
| **cut15** | -32k | +3k | +0k | -11k / -2k | -10k / -9k | 711 | $3239k |  |
| nf30 | -70k | +2k | +0k | -8k / +0k | -15k / -1k | 721 | $3258k |  |
| cx80 | -79k | +1k | -14k | -17k / +0k | -16k / +1k | 814 | $3606k |  |
| nf10 | -422k | +1k | +0k | -129k / -13k | -113k / -35k | 586 | $2615k |  |
| stk30 | -79k | -1k | +0k | -3k / +0k | -4k / -7k | 761 | $3453k |  |
| cx40 | -203k | -8k | +5k | -83k / +4k | -94k / -4k | 710 | $3235k |  |
| sc67_10 | -164k | -13k | +0k | -147k / -20k | -95k / -5k | 732 | $3313k |  |
| cu80 | -300k | -14k | +8k | -123k / -9k | -75k / -8k | 1033 | $4002k |  |
| cu60 | -476k | -17k | +12k | -177k / -20k | -157k / -12k | 58 | $216k |  |
| cu40 | -721k | -21k | -31k | -220k / -33k | -205k / -54k | 10 | $40k |  |
| sc50_10 | -193k | -27k | -3k | -118k / -21k | -76k / +1k | 671 | $3025k |  |
| nf20 | -303k | -30k | +0k | -49k / -5k | -41k / -15k | 681 | $3054k |  |

BEST loss-side rule: `cut15` key {"rec": {"cutat": [15, 0.5]}}; income -32k, max DD +3k, full stops 785 -> 711.
