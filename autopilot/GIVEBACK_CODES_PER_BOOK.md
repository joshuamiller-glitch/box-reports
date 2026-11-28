# GIVEBACK_CODES_PER_BOOK (W-SUNDAY-LS for W-SUNDAY-MX; order 1618Z job A, 28 Nov)

Single book changed in the LIVE mix, exact engine, 42 months, p484 dollars; gaps = whole-mix change vs the live mix as run (+ better; DD gap + = shallower). Facts are from the TESTED book's own trades: n50 / $50 = trades whose peak was >= 50% of the old target distance T0 and that closed at a loss (count / loss $); maxGB = largest single give-back (peak to exit, at live lots, before fees); n90 = peak >= 90% of T0 then closed at a loss (live count after the slash); full = full stop-outs (Stop or EarlyCut exit at a loss >= 0.75 x S0) count / $ lost. Peaks: engine best print for g / tr rows, the replayed 1-s tape peak for the W-SUNDAY be / pl / nt rows and live; other target-kept keys have no peak data and are not offered as n90 removers.

Rows per book: LIVE (as run), BEST g/tr (no target; drawdown-first among the g and tr codes: largest max-DD improvement, ties by income), CHEAPEST n90 REMOVER (any code with a peak record and n90 = 0 on 42 months, smallest income cost; the target stays in force for pl / nt / be keys, is removed for g / tr). Columns: income gap | max DD gap | worst-week gap | L6M inc / DD | L3M inc / DD | n50 / $50 | maxGB | n90 / n90 live | full-stop count / $.


## AS-NR7 (S0 40 / T0 80; live: n50 112 / $244k, n90 1, full stops 777 / $1982k; live mix income $915k, max DD $-68k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g67a50 | -270k | -0k | +2k | -119k / +7k | -74k / +2k | 0 / $0k | $8k | 0 / 1 | 826 / $2118k |
| CHEAPEST n90 REMOVER | tr100 | -54k | -5k | -2k | +4k / +11k | -30k / +8k | 2 / $0k | $5k | 0 / 1 | 727 / $1807k |

Keys: BEST `g67a50` = NO target, own stop; resting stop keeps 67% of the peak once peak >= 50% of the old target distance (40 pts); peaklock [arm_R 1.000, keep 0.67] in ls_mgr / dx_algo; REMOVER `tr100` = NO target, own stop; resting trail 1.00 x S0 = 40 pts behind the best once best >= 0.5 x T0 (40 pts); trail k_R 1.00.

All tested give-back codes (inc gap / DD gap / n90 / full): nt80k15 -152k/+0k/0/819; be50 -12k/+0k/4/718; g67a50 -270k/-0k/0/826; be70 -37k/-0k/5/756; nt70k15 -233k/-3k/0/826; be80 -18k/-3k/2/772; pl50k67 -271k/-3k/0/832; nt80k25 -130k/-3k/0/810; g75a70 -219k/-3k/0/822; tr100 -54k/-5k/0/727; pl70k75 -231k/-6k/0/824; tr50 -222k/-6k/0/817; g75a50 -234k/-8k/0/837; pl70k50 -124k/-10k/0/800; pl50k50 -147k/-10k/0/798; nt70k25 -216k/-12k/0/820; pl50k75 -248k/-13k/0/840; pl70k67 -204k/-18k/0/816; g67a70 -225k/-21k/0/805; g50a50 -218k/-22k/0/754; g75a30 -361k/-94k/0/846; g67a30 -312k/-99k/0/836; g50a30 -327k/-144k/0/772

## AS-RSI (S0 60 / T0 60; live: n50 67 / $103k, n90 10, full stops 114 / $428k; live mix income $915k, max DD $-68k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g50a30 | -131k | +1k | -2k | -78k / -4k | -28k / -2k | 0 / $0k | $7k | 0 / 10 | 81 / $296k |
| CHEAPEST n90 REMOVER | nt70k15 | +20k | -12k | -0k | +21k / +1k | -4k / +11k | 33 / $70k | $12k | 0 / 10 | 107 / $403k |

Keys: BEST `g50a30` = NO target, own stop; resting stop keeps 50% of the peak once peak >= 30% of the old target distance (18 pts); peaklock [arm_R 0.300, keep 0.50] in ls_mgr / dx_algo; REMOVER `nt70k15` = bracket target KEPT; {"rec": {"neartgt": [0.7, 0.15]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): g50a30 -131k/+1k/0/81; g67a30 -126k/+1k/0/81; be80 -1k/+1k/8/113; g75a30 -128k/+0k/0/81; pl50k67 -30k/-2k/0/97; g67a50 -22k/-4k/0/97; tr100 -18k/-4k/12/96; g75a50 -40k/-5k/0/97; nt80k25 +6k/-5k/0/114; pl70k50 -1k/-5k/0/107; pl50k50 -46k/-5k/0/97; pl50k75 -41k/-5k/0/97; nt80k15 +10k/-6k/0/114; be70 +2k/-6k/8/106; tr50 -23k/-7k/0/97; g50a50 -68k/-8k/0/97; pl70k67 +9k/-9k/0/107; be50 -32k/-10k/8/96; nt70k25 +15k/-10k/0/107; pl70k75 +10k/-11k/0/107; g75a70 +12k/-11k/0/107; g67a70 +5k/-12k/0/107; nt70k15 +20k/-12k/0/107

## AS-VWAPBRK (S0 45 / T0 45; live: n50 62 / $168k, n90 1, full stops 691 / $2217k; live mix income $915k, max DD $-68k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | tr100 | +205k | +18k | -2k | -3k / +8k | -8k / +8k | 332 / $274k | $8k | 44 / 1 | 478 / $1473k |
| CHEAPEST n90 REMOVER | g67a50 | +197k | +7k | -8k | -1k / +5k | -7k / -0k | 1 / $0k | $11k | 0 / 1 | 642 / $2043k |

Keys: BEST `tr100` = NO target, own stop; resting trail 1.00 x S0 = 45 pts behind the best once best >= 0.5 x T0 (22 pts); trail k_R 1.00; REMOVER `g67a50` = NO target, own stop; resting stop keeps 67% of the peak once peak >= 50% of the old target distance (22 pts); peaklock [arm_R 0.500, keep 0.67] in ls_mgr / dx_algo.

All tested give-back codes (inc gap / DD gap / n90 / full): tr100 +205k/+18k/44/478; nt70k25 +114k/+16k/0/708; g67a70 +190k/+16k/0/682; pl70k75 +100k/+16k/0/709; pl70k67 +115k/+16k/0/708; be70 +102k/+16k/23/664; pl50k50 +58k/+14k/0/646; g50a50 +192k/+13k/0/603; nt70k15 +61k/+13k/0/718; g75a70 +140k/+8k/0/701; g75a50 +125k/+8k/0/659; pl70k50 +71k/+8k/0/695; tr50 +127k/+7k/0/583; g67a50 +197k/+7k/0/642; be80 +154k/+7k/26/683; g67a30 +2k/+6k/0/553; nt80k25 +78k/+6k/0/717; pl50k67 +72k/+5k/0/659; nt80k15 +63k/+3k/0/725; pl50k75 +70k/+3k/0/663; be50 +34k/-0k/20/587; g50a30 -37k/-2k/0/520; g75a30 -21k/-2k/0/559

## LO-CRUDE (S0 90 / T0 30; live: n50 117 / $910k, n90 27, full stops 116 / $1641k; live mix income $914k, max DD $-213k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g75a70 | -244k | -46k | +17k | -148k / -4k | -33k / -4k | 57 / $471k | $18k | 1 / 27 | 107 / $1513k |
| CHEAPEST n90 REMOVER | pl70k75 | -228k | -52k | +11k | -139k / -5k | -38k / -5k | 56 / $471k | $18k | 0 / 27 | 108 / $1527k |

Keys: BEST `g75a70` = NO target, own stop; resting stop keeps 75% of the peak once peak >= 70% of the old target distance (21 pts); peaklock [arm_R 0.233, keep 0.75] in ls_mgr / dx_algo; REMOVER `pl70k75` = bracket target KEPT; {"rec": {"peaklock": [0.2333, 0.75]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): be50 -266k/-31k/33/82; pl70k50 -248k/-31k/0/106; be70 -172k/-38k/39/106; pl50k67 -311k/-39k/0/83; pl70k67 -247k/-40k/0/107; pl50k50 -318k/-45k/0/82; g75a70 -244k/-46k/1/107; g67a70 -172k/-46k/1/104; g67a30 -444k/-47k/0/63; g50a50 -260k/-48k/0/81; nt70k15 -242k/-48k/0/108; g67a50 -304k/-49k/1/82; pl70k75 -228k/-52k/0/108; nt70k25 -246k/-52k/0/108; g75a50 -303k/-56k/1/83; pl50k75 -315k/-56k/0/84; g50a30 -422k/-57k/0/63; be80 -245k/-62k/41/115; g75a30 -511k/-67k/0/64; tr50 -149k/-80k/175/76; nt80k25 -306k/-92k/0/117; nt80k15 -297k/-94k/0/117; tr100 -106k/-149k/186/83

## LO-IMB (S0 45 / T0 45; live: n50 436 / $1282k, n90 64, full stops 1183 / $4174k; live mix income $914k, max DD $-213k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g67a30 | -313k | +14k | +10k | -149k / -5k | -72k / -5k | 2 / $2k | $22k | 0 / 64 | 1036 / $3660k |
| CHEAPEST n90 REMOVER | tr50 | -106k | -2k | +1k | -30k / -2k | -43k / +0k | 22 / $4k | $4k | 0 / 64 | 1042 / $3679k |

Keys: BEST `g67a30` = NO target, own stop; resting stop keeps 67% of the peak once peak >= 30% of the old target distance (14 pts); peaklock [arm_R 0.300, keep 0.67] in ls_mgr / dx_algo; REMOVER `tr50` = NO target, own stop; resting trail 0.50 x S0 = 22 pts behind the best once best >= 0.5 x T0 (22 pts); trail k_R 0.50.

All tested give-back codes (inc gap / DD gap / n90 / full): g67a30 -313k/+14k/0/1036; be80 +24k/+2k/48/1134; be70 -47k/-1k/46/1112; tr50 -106k/-2k/0/1042; g67a50 -161k/-2k/0/1128; pl50k50 -209k/-6k/0/1120; be50 -89k/-8k/46/1039; g50a50 -181k/-8k/0/1024; pl70k50 -72k/-8k/1/1162; g67a70 -84k/-10k/1/1143; pl50k67 -240k/-10k/0/1152; g75a50 -201k/-19k/1/1165; g75a30 -407k/-19k/0/1060; tr100 +2k/-20k/82/802; pl50k75 -235k/-23k/1/1166; nt80k25 -14k/-23k/1/1180; nt80k15 -121k/-24k/1/1195; nt70k25 -73k/-26k/1/1183; pl70k67 -110k/-27k/1/1183; g75a70 -125k/-28k/1/1184; nt70k15 -154k/-29k/1/1202; pl70k75 -109k/-33k/1/1194; g50a30 -347k/-38k/0/962

## LO-ZB (S0 120 / T0 60; live: n50 206 / $475k, n90 27, full stops 237 / $1123k; live mix income $914k, max DD $-213k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | tr50 | -97k | +50k | +34k | -2k / +1k | +58k / +2k | 354 / $229k | $3k | 48 / 27 | 164 / $776k |
| CHEAPEST n90 REMOVER | nt80k15 | +28k | +6k | +7k | +80k / +3k | +37k / +3k | 171 / $367k | $7k | 0 / 27 | 231 / $1093k |

Keys: BEST `tr50` = NO target, own stop; resting trail 0.50 x S0 = 60 pts behind the best once best >= 0.5 x T0 (30 pts); trail k_R 0.50; REMOVER `nt80k15` = bracket target KEPT; {"rec": {"neartgt": [0.8, 0.075]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): tr50 -97k/+50k/48/164; nt70k15 -77k/+21k/0/241; g67a70 -163k/+17k/0/235; g75a70 -121k/+11k/0/244; pl70k67 -98k/+6k/0/242; nt80k15 +28k/+6k/0/231; nt70k25 -99k/+5k/0/243; tr100 -27k/+2k/143/115; pl70k75 -99k/-3k/0/242; g50a50 -204k/-3k/0/219; g75a50 -17k/-5k/0/240; nt80k25 -17k/-8k/0/233; g50a30 -194k/-10k/0/210; pl50k75 -26k/-13k/0/239; pl50k67 -104k/-14k/0/241; g75a30 -196k/-15k/0/235; g67a50 -150k/-16k/0/241; g67a30 -148k/-17k/0/225; be80 -2k/-17k/15/228; be70 -48k/-31k/15/227; pl50k50 -139k/-35k/0/235; pl70k50 -179k/-41k/0/239; be50 -150k/-93k/13/219

## NP-CONF (S0 90 / T0 90; live: n50 90 / $324k, n90 10, full stops 163 / $960k; live mix income $1572k, max DD $-98k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g67a30 | -96k | +6k | +17k | -53k / -9k | -8k / +0k | 2 / $0k | $8k | 0 / 10 | 121 / $701k |
| CHEAPEST n90 REMOVER | nt80k15 | -3k | +2k | +9k | +19k / +0k | +27k / +0k | 73 / $260k | $18k | 0 / 10 | 160 / $941k |

Keys: BEST `g67a30` = NO target, own stop; resting stop keeps 67% of the peak once peak >= 30% of the old target distance (27 pts); peaklock [arm_R 0.300, keep 0.67] in ls_mgr / dx_algo; REMOVER `nt80k15` = bracket target KEPT; {"rec": {"neartgt": [0.8, 0.15]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): be70 -83k/+7k/3/155; g67a30 -96k/+6k/0/121; pl50k67 -30k/+5k/0/148; g50a30 -129k/+5k/0/121; pl70k67 -69k/+5k/0/160; pl70k50 -72k/+4k/0/159; g75a30 -129k/+4k/0/121; pl50k75 -31k/+2k/0/148; nt80k15 -3k/+2k/0/160; be80 -21k/+2k/3/155; pl50k50 -40k/+2k/0/148; be50 -51k/+1k/3/139; g75a50 -40k/+1k/0/148; nt70k25 -58k/+1k/0/160; nt80k25 -26k/+0k/0/160; g67a50 -30k/+0k/0/148; nt70k15 -53k/+0k/0/160; tr100 -154k/+0k/19/125; pl70k75 -69k/-0k/0/160; g75a70 -69k/-2k/0/160; g67a70 -92k/-3k/0/160; g50a50 -124k/-8k/0/147; tr50 -78k/-11k/0/145

## NP-MACD (S0 90 / T0 30; live: n50 255 / $909k, n90 43, full stops 289 / $1875k; live mix income $1210k, max DD $-153k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g75a30 | -170k | +10k | -2k | -144k / -2k | -36k / +5k | 3 / $2k | $3k | 1 / 43 | 153 / $977k |
| CHEAPEST n90 REMOVER | nt80k25 | -17k | -11k | -2k | -10k / -7k | +37k / +5k | 168 / $587k | $13k | 0 / 43 | 264 / $1695k |

Keys: BEST `g75a30` = NO target, own stop; resting stop keeps 75% of the peak once peak >= 30% of the old target distance (9 pts); peaklock [arm_R 0.100, keep 0.75] in ls_mgr / dx_algo; REMOVER `nt80k25` = bracket target KEPT; {"rec": {"neartgt": [0.8, 0.0833]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): g75a30 -170k/+10k/1/153; g67a30 -123k/+9k/1/154; g50a30 -32k/+4k/1/153; pl50k75 -203k/+2k/0/221; g67a50 -118k/+2k/1/219; pl50k67 -173k/+2k/0/220; g75a50 -203k/+1k/1/221; be50 -195k/-2k/11/220; be80 -12k/-3k/12/265; be70 -102k/-5k/12/256; nt70k15 -132k/-5k/0/255; nt80k15 -17k/-6k/0/265; pl70k75 -138k/-7k/0/255; pl50k50 -206k/-8k/0/220; g75a70 -134k/-9k/1/255; pl70k67 -125k/-10k/0/255; g67a70 -63k/-10k/1/253; nt70k25 -127k/-11k/0/255; nt80k25 -17k/-11k/0/264; g50a50 -103k/-12k/1/217; tr100 -18k/-14k/393/212; pl70k50 -141k/-16k/0/256; tr50 +143k/-19k/339/204

## NP-YM (S0 80 / T0 40; live: n50 155 / $506k, n90 25, full stops 204 / $1117k; live mix income $1129k, max DD $-127k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g67a70 | -28k | +18k | -3k | -14k / -2k | -18k / -3k | 86 / $252k | $13k | 0 / 25 | 179 / $981k |
| CHEAPEST n90 REMOVER | nt80k25 | -6k | +13k | -2k | -9k / -1k | +0k / -1k | 107 / $346k | $13k | 0 / 25 | 190 / $1040k |

Keys: BEST `g67a70` = NO target, own stop; resting stop keeps 67% of the peak once peak >= 70% of the old target distance (28 pts); peaklock [arm_R 0.350, keep 0.67] in ls_mgr / dx_algo; REMOVER `nt80k25` = bracket target KEPT; {"rec": {"neartgt": [0.8, 0.125]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): be80 +21k/+19k/11/187; g67a70 -28k/+18k/0/179; nt70k25 -79k/+17k/0/184; g75a70 -43k/+16k/0/182; be70 +13k/+16k/10/180; nt80k15 -7k/+16k/0/190; pl70k67 -72k/+15k/0/183; pl70k50 -72k/+15k/0/180; nt70k15 -58k/+14k/0/185; nt80k25 -6k/+13k/0/190; tr50 +34k/+12k/45/138; pl70k75 -103k/+12k/0/185; g67a30 -170k/+8k/0/112; g75a30 -172k/+5k/0/111; g50a30 -135k/+4k/0/107; be50 -136k/-9k/8/155; g75a50 -172k/-11k/0/159; g67a50 -181k/-11k/0/160; pl50k75 -189k/-14k/0/161; g50a50 -116k/-16k/0/155; pl50k67 -188k/-16k/0/161; pl50k50 -185k/-21k/0/159; tr100 -58k/-27k/176/124

## NP-ZN (S0 120 / T0 120; live: n50 44 / $182k, n90 4, full stops 115 / $813k; live mix income $1129k, max DD $-127k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g75a30 | -279k | +40k | -4k | -116k / +6k | -29k / +2k | 0 / $0k | $4k | 0 / 4 | 126 / $917k |
| CHEAPEST n90 REMOVER | pl70k67 | +14k | +3k | +0k | -21k / -4k | +13k / +0k | 25 / $101k | $21k | 0 / 4 | 117 / $850k |

Keys: BEST `g75a30` = NO target, own stop; resting stop keeps 75% of the peak once peak >= 30% of the old target distance (36 pts); peaklock [arm_R 0.300, keep 0.75] in ls_mgr / dx_algo; REMOVER `pl70k67` = bracket target KEPT; {"rec": {"peaklock": [0.7, 0.67]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): g75a30 -279k/+40k/0/126; g67a30 -243k/+38k/0/121; pl50k67 -6k/+30k/0/121; pl50k75 -21k/+29k/0/121; g67a50 -29k/+21k/0/118; g75a50 -10k/+21k/0/120; g50a30 -295k/+19k/0/119; tr100 -119k/+7k/7/97; nt80k15 -12k/+6k/0/119; nt80k25 -40k/+5k/0/120; nt70k25 +11k/+4k/0/116; nt70k15 +3k/+3k/0/118; pl70k67 +14k/+3k/0/117; pl50k50 -49k/+3k/0/118; pl70k75 -12k/+2k/0/118; g50a50 -105k/+1k/0/115; pl70k50 +6k/+0k/0/114; be80 -20k/+0k/1/113; tr50 -86k/-7k/0/109; g75a70 +2k/-7k/0/119; g67a70 +0k/-11k/0/115; be50 -33k/-14k/1/109; be70 -45k/-17k/1/111

## NY-FIB (S0 120 / T0 120; live: n50 163 / $1059k, n90 17, full stops 380 / $3588k; live mix income $3498k, max DD $-164k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g75a30 | -152k | +18k | +7k | -133k / -0k | -135k / -22k | 0 / $0k | $8k | 0 / 17 | 489 / $4533k |
| CHEAPEST n90 REMOVER | g75a50 | -25k | -103k | +0k | -101k / -17k | -118k / -39k | 0 / $0k | $8k | 0 / 17 | 434 / $4033k |

Keys: BEST `g75a30` = NO target, own stop; resting stop keeps 75% of the peak once peak >= 30% of the old target distance (36 pts); peaklock [arm_R 0.300, keep 0.75] in ls_mgr / dx_algo; REMOVER `g75a50` = NO target, own stop; resting stop keeps 75% of the peak once peak >= 50% of the old target distance (60 pts); peaklock [arm_R 0.500, keep 0.75] in ls_mgr / dx_algo.

All tested give-back codes (inc gap / DD gap / n90 / full): g75a30 -152k/+18k/0/489; nt80k15 +95k/+6k/n/a/405; nt80k25 -251k/+2k/n/a/412; tr100 -264k/-5k/26/283; tr50 -621k/-8k/0/375; nt70k15 +64k/-14k/n/a/422; be70 -149k/-16k/2/375; be80 -109k/-16k/4/370; be50 -294k/-23k/1/379; pl70k50 -482k/-24k/0/411; g67a50 -533k/-37k/0/449; g75a70 -243k/-52k/0/418; pl70k75 -93k/-52k/n/a/422; pl70k67 -501k/-53k/n/a/422; nt70k25 -502k/-60k/0/419; g50a30 -623k/-70k/0/435; g50a50 -572k/-78k/0/391; pl50k50 -588k/-89k/0/449; pl50k67 -522k/-89k/n/a/463; g75a50 -25k/-103k/0/434; pl50k75 -77k/-105k/n/a/445

## NY-NODE (S0 90 / T0 30; live: n50 348 / $1940k, n90 71, full stops 575 / $3998k; live mix income $3498k, max DD $-164k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g67a70 | +117k | +45k | -9k | -19k / -11k | +37k / +4k | 195 / $1050k | $13k | 1 / 71 | 568 / $3897k |
| CHEAPEST n90 REMOVER | nt80k15 | -54k | +17k | +3k | +19k / -7k | +28k / +7k | 249 / $1314k | $14k | 0 / 71 | 588 / $4068k |

Keys: BEST `g67a70` = NO target, own stop; resting stop keeps 67% of the peak once peak >= 70% of the old target distance (21 pts); peaklock [arm_R 0.233, keep 0.67] in ls_mgr / dx_algo; REMOVER `nt80k15` = bracket target KEPT; {"rec": {"neartgt": [0.8, 0.05]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): g67a70 +117k/+45k/1/568; tr50 -88k/+31k/509/349; g50a30 -299k/+25k/1/524; g75a70 +5k/+25k/1/574; nt80k25 -59k/+18k/0/591; nt80k15 -54k/+17k/0/588; nt70k25 -96k/+10k/0/583; nt70k15 -94k/+9k/0/580; g67a30 -381k/+8k/1/536; pl70k67 -137k/+8k/0/588; pl70k50 -284k/+7k/0/597; pl70k75 -83k/+7k/0/578; g75a30 -461k/+6k/1/533; g67a50 -254k/-9k/1/588; pl50k75 -377k/-11k/0/585; pl50k67 -352k/-13k/0/585; g75a50 -378k/-14k/1/586; be50 -622k/-17k/29/566; tr100 -46k/-18k/479/249; pl50k50 -433k/-25k/0/598; g50a50 -287k/-25k/1/573; be80 -188k/-28k/31/582; be70 -325k/-44k/28/579

## NY-OFI (S0 60 / T0 60; live: n50 360 / $843k, n90 46, full stops 987 / $2706k; live mix income $3498k, max DD $-164k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | tr50 | +87k | +11k | +7k | +5k / +2k | -11k / -5k | 1 / $0k | $2k | 0 / 46 | 807 / $2195k |
| CHEAPEST n90 REMOVER | nt70k15 | +121k | +3k | +12k | +2k / +1k | -1k / -3k | 183 / $449k | $6k | 0 / 46 | 967 / $2647k |

Keys: BEST `tr50` = NO target, own stop; resting trail 0.50 x S0 = 30 pts behind the best once best >= 0.5 x T0 (30 pts); trail k_R 0.50; REMOVER `nt70k15` = bracket target KEPT; {"rec": {"neartgt": [0.7, 0.15]}}.

All tested give-back codes (inc gap / DD gap / n90 / full): tr50 +87k/+11k/0/807; g67a50 +10k/+6k/0/897; pl50k67 +52k/+5k/0/906; pl50k50 -6k/+4k/0/894; pl70k75 +89k/+4k/0/969; g50a50 -6k/+4k/0/813; nt70k25 +72k/+3k/0/970; nt70k15 +121k/+3k/0/967; pl70k67 +51k/+2k/0/967; nt80k15 +45k/+2k/0/988; pl50k75 +48k/+2k/0/912; g75a50 +39k/+2k/0/913; g67a70 +21k/+2k/0/940; g67a30 -117k/+1k/0/798; nt80k25 -21k/+0k/0/989; g75a70 +97k/-0k/0/958; be50 -0k/-0k/8/827; tr100 -67k/-3k/57/620; g50a30 -127k/-4k/0/732; g75a30 -238k/-6k/0/807; be70 +20k/-6k/9/902; be80 -48k/-13k/8/951; pl70k50 -21k/-14k/0/951

## NY-VALUE (S0 60 / T0 60; live: n50 267 / $1045k, n90 34, full stops 785 / $3585k; live mix income $3498k, max DD $-164k)

| row | code | inc | max DD | worst wk | L6M | L3M | n50 / $50 | maxGB | n90 | full |
|---|---|---|---|---|---|---|---|---|---|---|
| BEST g/tr | g67a50 | -381k | +4k | +5k | -162k / -5k | -114k / -16k | 0 / $0k | $10k | 0 / 34 | 765 / $3497k |
| CHEAPEST n90 REMOVER | g67a70 | -114k | -26k | +6k | -83k / -2k | -63k / +2k | 147 / $585k | $12k | 0 / 34 | 750 / $3423k |

Keys: BEST `g67a50` = NO target, own stop; resting stop keeps 67% of the peak once peak >= 50% of the old target distance (30 pts); peaklock [arm_R 0.500, keep 0.67] in ls_mgr / dx_algo; REMOVER `g67a70` = NO target, own stop; resting stop keeps 67% of the peak once peak >= 70% of the old target distance (42 pts); peaklock [arm_R 0.700, keep 0.67] in ls_mgr / dx_algo.

All tested give-back codes (inc gap / DD gap / n90 / full): g67a50 -381k/+4k/0/765; be70 -220k/-1k/13/746; nt70k15 -269k/-1k/0/786; tr50 -226k/-4k/0/711; nt80k25 -152k/-4k/0/779; g50a50 -456k/-5k/0/726; pl70k75 -226k/-6k/0/780; g75a70 -285k/-7k/0/777; nt80k15 -137k/-7k/0/782; be80 -56k/-8k/15/766; nt70k25 -234k/-10k/0/780; pl70k67 -162k/-10k/0/773; g50a30 -270k/-17k/0/651; pl50k75 -295k/-18k/0/783; tr100 -284k/-19k/53/589; pl50k50 -452k/-19k/0/763; g75a50 -296k/-20k/0/782; pl70k50 -258k/-20k/0/767; be50 -325k/-22k/15/716; pl50k67 -409k/-24k/0/776; g67a70 -114k/-26k/0/750; g67a30 -323k/-31k/0/682; g75a30 -384k/-34k/0/698
