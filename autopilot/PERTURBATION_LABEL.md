# PERTURBATION_LABEL (EX-LON, order 0225Z item 4, posted 03:28Z box clock box clock)
Chain level only (tape estimator, 1 lot, $4.84 round turn, May-Oct 2026 = L6M, same bracket / filters as live); no exact runs. Labels only: nothing is dropped on them.

**Rule (stated):** a book is `robust` if on EVERY variant run its L6M income stays >= 60% of its own unperturbed value and its L6M max drawdown stays <= 1.5x of the unperturbed value; `needs one exact setting` if any variant breaks either bound (worst variant named); `no L6M edge` if the unperturbed L6M income is <= 0 (the check is not meaningful). Noise floor to keep in mind: moving every later bar boundary by a 5-minute data change moved count-based books by about +-4k per lot per half-year (hole test), so a miss of a few k on a book with ~10k L6M is a warning, not proof.

**Grid:** bar size +-2% (scale of the range / volume tables: cusum threshold, delta N, volume-session N, range / renko / fast-renko / P&F / swing-leg row size; delta +-2.5% and volume-session +-2% also from the earlier table), anchor +-1 / +-5 ticks and +-50 ms / -2 ms (EX-FIT's A_* grid on 12 books), time boundary +-50 ms (all time-bar books; session-anchored for minute bars, epoch for 10 s / 30 s bars).

## Part 1: the 27 live books
| book | label | L6M income / lot | L6M max DD | variants run | grid families | worst variant |
|---|---|---|---|---|---|---|
| MX02 | robust | 10986.0 | 13045.0 | 2.0 | time |  |
| MX16 | no L6M edge (base <= 0) | -7827.0 | 23555.0 | 9.0 | anchor,size |  |
| N0083 | needs one exact setting | 10053.0 | 4207.0 | 2.0 | time | time -50ms: +4546 / DD 4147 (income 45%, DD x0.99) |
| N0122 | robust | 28675.0 | 7518.0 | 2.0 | time |  |
| V2pnf | no L6M edge (base <= 0) | -35589.0 | 54185.0 | 9.0 | anchor,size |  |
| V3B16 | needs one exact setting | 6911.0 | 4290.0 | 11.0 | anchor,old:vsess_0.98,old:vsess_1.02,size | size +2%: -1883 / DD 10450 (income -27%, DD x2.44) |
| V3C18 | robust | 4072.0 | 7628.0 | 2.0 | time |  |
| LNC08 | robust | 20428.0 | 13341.0 | 9.0 | anchor,size |  |
| LNB09 | needs one exact setting | 15630.0 | 9872.0 | 9.0 | anchor,size | size -2%: +7609 / DD 11634 (income 49%, DD x1.18) |
| LNB07 | robust | 7533.0 | 9427.0 | 9.0 | anchor,size |  |
| LNB04 | robust | 19431.0 | 9224.0 | 11.0 | anchor,old:dlt_0.975,old:dlt_1.025,size |  |
| LNA03 | needs one exact setting | 24267.0 | 8424.0 | 2.0 | time | time +50ms: -8255 / DD 18261 (income -34%, DD x2.17) |
| LNH07 | robust | 16615.0 | 10478.0 | 2.0 | time |  |
| LNG03 | not run |  |  |  |  | tape-run trigger: its tape features (fd store) are not rebuilt for variant rows |
| NMA06 | robust | 18818.0 | 4706.0 | 2.0 | time |  |
| NMC01 | robust | 28089.0 | 6678.0 | 9.0 | anchor,size |  |
| NMD03 | needs one exact setting | 7848.0 | 2307.0 | 9.0 | anchor,size | anchor +5 ticks: +2042 / DD 3082 (income 45%, DD x1.34) |
| NFA | needs one exact setting | 28967.0 | 21952.0 | 9.0 | anchor,size | anchor -50 ms: -8292 / DD 49133 (income -28%, DD x1.48) |
| NK2 | robust | 9077.0 | 9544.0 | 2.0 | time |  |
| NMU10 | needs one exact setting | 19630.0 | 6134.0 | 11.0 | anchor,old:vsess_0.98,old:vsess_1.02,size | old:vsess_1.02: +7002 / DD 12805 (income 29%, DD x1.90) |
| NMA04 | robust | 24651.0 | 11186.0 | 2.0 | time |  |
| NPA02 | robust | 10636.0 | 3858.0 | 2.0 | time |  |
| NPA10 | needs one exact setting | 14481.0 | 6993.0 | 9.0 | anchor,size | size -2%: +7364 / DD 8771 (income 51%, DD x1.25) |
| NME03 | not run |  |  |  |  | no chain / bar rows in the nightly tool (NY AM book not in chain_var) |
| NMC10 | not run |  |  |  |  | same |
| NYC27 | not run |  |  |  |  | same |
| NY-FIB | not run |  |  |  |  | same |

Reading: 12 `robust` (MX02, N0122, V3C18, LNC08, LNB07, LNB04, LNH07, NMA06, NMC01, NK2, NMA04, NPA02); `needs one exact setting`: N0083 (time -50 ms: 45% of income), V3B16 (size +2%: -27%, DD x2.4), LNB09 (size -2%: 49%), LNA03 (time +50 ms: -34%, DD x2.2), NMD03 (anchor +5 ticks), NFA (anchor -50 ms: -28%, DD x1.5), NMU10 (volume-session +2%: 29%, DD x1.9), NPA10 (size -2%: 51%); `no L6M edge`: MX16, V2pnf. Time-bar books were tested on the time boundary only (ticks-anchor does not apply to a time bar).

## Part 2: candidates that beat a live book (NEW_BOOK_BEATS_LIVE_NYAM / ASIA / NYPM)
NOT RUN. Missing tool: a chain adapter for the ladder's cell ids. My chain runner (chain_var.py) is hard-wired to the 23 live cell tuples (session, row, base signal, filter word, bracket); the ladder candidates are bare cells with the 'sym15u' exit family on rows such as vol_750, swing_atr, kagi, pasl, tm240 (some not in the nightly rows) and need a cell-id -> (row, module, variant, params, exit) resolver plus variant rows for each of those row types; the 29 NY AM / 43 Asia / 4 NY PM ladder cells are therefore unlabelled. Quickest route: EX-GATE runs the perturbation grid in the exact engine on the top 10 per session by L6M (his tool already resolves cell ids) with the same rule; or tell me to build the resolver (about half a day).

## Part 2 - NY AM top 10 (first ten distinct streams in the drawdown-first order of NEW_BOOK_BEATS_LIVE_NYAM.md) (posted 03:56Z box clock)
Resolver built: ladder cell -> trigger module + params + bracket + session on rows rebuilt with the nightly builder (corrected -2 ms anchor, last-print close) and perturbed. Mirrors th_grid/gjob (signals on part-0 bars of the session, fill 1 s later, sym / asym brackets from u), so numbers are ladder-style tape estimates, NOT exact-engine rows; not validated against the ladder's own npz (not found for these rows). NOT RUN: the three book_* cells (book_micro, book_dwm, book_ofi): they read per-bar L2 features (feat_c) that must be rebuilt for each variant row (EX-FIT tape_feats / featc tool). None of the 7 run cells is a standout: robust = only tm45 stoch (base +3.3k, DD 9.7k); no L6M edge = vol_750 profile_nodes (-4.0k); needs one exact setting = tick_500 / wrenko_20 profile_va, tick_8000 open_range (size -2%: -9%, DD x1.7), vsess_80 atrchan (size +2%: -31%, DD x1.9), vol_1100 profile_va (size -2%: -127%). Bar-count rows (tick, vol, vsess) move a lot with a 2% size change: expected for count-based bars.

| id | cell | label | unperturbed L6M ($/lot, 1 lot) | variants | worst variant |
|---|---|---|---|---|---|
| L96205086 | tick_500 / levels_profile_va.false_break_native {M 1,k 0.5} / plain60/60 / long | needs one exact setting | base L6M n 140 income +1483 DD 14877 | 8.0 | anchor +50 ms: -10852 / DD 21005 (income -732%, DD x1.41) |
| L21f079b6 | wrenko_20 / levels_profile_va.break_native {n 1,k 0} / sym15u / long | needs one exact setting | base L6M n 99 income +11018 DD 21805 | 8.0 | anchor +50 ms: -5640 / DD 22101 (income -51%, DD x1.01) |
| book_micro cell | vrb_700 / book_micro.follow_sm {L 200,z 2,sm 3} / sym15u / both | not run | book module: needs per-bar L2 features (feat_c) rebuilt for each variant row |  |  |
| open_range cell | tick_8000 / levels_open_range.break_native {n 3,k 0.25} / plain60/60 / both | needs one exact setting | base L6M n 455 income +30837 DD 16772 | 8.0 | size -2%: -2627 / DD 29124 (income -9%, DD x1.74) |
| book_dwm cell | vrb_700 / book_dwm.dev_follow {L 100,z 1.5} / plain60/60 / long | not run | book module: needs per-bar L2 features (feat_c) rebuilt for each variant row |  |  |
| L6a25b155 | drb_2000 / book_ofi.follow_native {L 3600,z 2} / sym15u / both | not run | book module: needs per-bar L2 features (feat_c) rebuilt for each variant row |  |  |
| L11631333 | vol_750 / levels_profile_nodes.retest {M 3,tol 0} / plain60/60 / long | no L6M edge (base <= 0) | base L6M n 201 income -4012 DD 22173 | 8.0 |  |
| L6c84f416 | vsess_80 / bands_atrchan.break_ema {n 20,atr 14,k 3} / asym10u/20u / both | needs one exact setting | base L6M n 149 income +24946 DD 19839 | 8.0 | size +2%: -7702 / DD 37158 (income -31%, DD x1.87) |
| tm45 stoch | tm45 / momentum_stoch.zone_break_native {len 21,lvl 80} / asym20u/10u / long | robust | base L6M n 45 income +3279 DD 9715 | 6.0 |  |
| vol_1100 profile | vol_1100 / levels_profile_va.break_native {n 2,k 0} / sym8u / long | needs one exact setting | base L6M n 95 income +9415 DD 12909 | 8.0 | size -2%: -11933 / DD 29544 (income -127%, DD x2.29) |

## Part 2 - Asia top 10 by L6M ulcer improvement (both-side beating cells vs A7 in NEW_BOOK_BEATS_LIVE_ASIA.md) (posted 03:57Z box clock)
Same resolver and conventions as the NY AM section (ladder-style tape estimates, corrected -2 ms anchor, last-print close). All 10 cells run; no book / tape module among them. ROBUST: La5b5d03a time_m_2 atrchan sym8u long (+24.8k, DD 12.1k; ladder rank 4) and L23b1c4e0 swing_atr_0.15 vwap retest sym30u long (+9.7k, DD 29.1k; rank 2: a big drawdown); tm15 structure_inside is robust only because its base is about zero (+0.3k). NEEDS ONE EXACT SETTING: pasl_10 macd (anchor +50 ms: 8% of income), both pnf_7 cells (anchor -5 ticks: -235%), wrenko_10 vwap_bands (anchor -5 ticks), vsess_80 libstack (size -2%: 1%). NO EDGE: vol_750 stoch (-7.0k). tm120: 0 trades (not meaningful). Exact confirmation rows (EX-GATE) are requested only for the robust top-5 cells La5b5d03a and L23b1c4e0 (see NY PM section for the third).

| id | cell | label | unperturbed L6M ($/lot, 1 lot) | variants | worst variant |
|---|---|---|---|---|---|
| L0248940b | pasl_10 / trend_macd.zero_native {len 8,width 0.1} / sym15u / long | needs one exact setting | base L6M n 103 income +8276 DD 20209 | 8 | anchor +50 ms: +652 / DD 20654 (income 8%, DD x1.02) |
| L23b1c4e0 | swing_atr_0.15 / levels_vwap.retest_native {M 10,tol 0.5} / sym30u / long | robust | base L6M n 115 income +9682 DD 29092 | 8 |  |
| Lda55d973 | vol_750 / momentum_stoch.zone_break_native {len 9,lvl 80} / plain60/60 / long | no L6M edge (base <= 0) | base L6M n 357 income -7010 DD 30975 | 8 |  |
| La5b5d03a | time_m_2 / bands_atrchan.break_ema_native {clk 5,k 1.5} / sym8u / long | robust | base L6M n 164 income +24822 DD 12131 | 8 |  |
| L9c2622b0 | pnf_7 / levels_vwap.break {n 3,k 0.5} / plain60/60 / long | needs one exact setting | base L6M n 292 income +5686 DD 14452 | 8 | anchor -5 ticks: -13339 / DD 24490 (income -235%, DD x1.69) |
| Lc7889984 | wrenko_10 / levels_vwap_bands.break_native {n 2,k 0.25} / plain60/60 / both | needs one exact setting | base L6M n 710 income +13170 DD 42326 | 8 | anchor -5 ticks: -9289 / DD 43431 (income -71%, DD x1.03) |
| Lcb276f27 | tm120 / bands_atrchan.break_ema_native {clk 5,k 1.5} / sym8u / long | not meaningful (0 trades on the 120-minute row in May-Oct) | base L6M n 0 income +0 DD 0 | 6 |  |
| Lfea1c9fc | tm15 / structure_inside.outside {cf 0.75,filt 50} / plain60/60 / long | robust | base L6M n 79 income +347 DD 7899 | 6 |  |
| L028d0c03 | vsess_80 / trend_libstack.ema_stack {set 8-21-34} / plain60/60 / long | needs one exact setting | base L6M n 163 income +14170 DD 8590 | 8 | size -2%: +128 / DD 10562 (income 1%, DD x1.23) |
| L0509f37c | pnf_7 / levels_ob5.break_native {n 3,k 0.5} / sym15u / both | needs one exact setting | base L6M n 160 income +6330 DD 20585 | 8 | size -2%: +2793 / DD 22138 (income 44%, DD x1.08) |

## Part 2 - NY PM, the 4 beating cells (posted 03:57Z box clock)
Same resolver and conventions. RUN: L200d27da time_m_3 manual_macd.zero sym15u both: ROBUST (+16.0k, DD 20.3k; the ladder's rank-1 NY PM cell); L79612dbe drb_1200 profile_va.break asym20u/10u both: no L6M edge (-0.2k). NOT RUN: L0ff67f61 swing_atr_0.4 tape_stack.r5_fade (tape module: per-bar tape features must be rebuilt for each variant row) and Lba08182a drb_1200 book_cancel.net_follow_native (book module: per-bar L2 features). One exact confirmation row requested from EX-GATE for L200d27da.

| id | cell | label | unperturbed L6M ($/lot, 1 lot) | variants | worst variant |
|---|---|---|---|---|---|
| L200d27da | time_m_3 / manual_macd.zero {f 5,s 13,g 5} / sym15u / both | robust | base L6M n 206 income +15975 DD 20283 | 8.0 |  |
| L0ff67f61 | swing_atr_0.4 / tape_stack.r5_fade {k 4} / sym15u / both | not run | tape module (needs per-bar tape features rebuilt per variant row) |  |  |
| L79612dbe | drb_1200 / levels_profile_va.break {n 2,k 0.5} / asym20u/10u / both | no L6M edge (base <= 0) | base L6M n 109 income -160 DD 25789 | 8.0 |  |
| Lba08182a | drb_1200 / book_cancel.net_follow_native {L 3600,z 2} / plain60/60 / both | not run | book module (needs per-bar L2 features rebuilt per variant row) |  |  |
