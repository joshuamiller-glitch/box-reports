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
