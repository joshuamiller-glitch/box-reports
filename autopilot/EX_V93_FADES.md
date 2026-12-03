# EX_V93_FADES: fade / counter-trend cells screened on the v93 base (EX-LONB, order 1940Z; research only)

Base v93 = weights-down row = TL3_EXS_SN1_AS84_F2 + TL3_EXS_SN1_LO + TL3_EXF_R50_NY_F2D16_SN + TL3_EXS_SN1_NP exact daily (size-neutral, 37 months, in-sample): +3,773k / DD 30.9k / worst week -22.8k / score 122.2. Candidates: every exact 1-lot TL3_HF_* set (book MF1, >= 36 months) = 988 cells. Linear add on the exact 1-lot series at lots 1-6 (layers NOT re-run: exact rows by EX-FIT decide). Stages in order: (a) knock-out rule (last 6 months, prior two 6-month blocks all positive and both >= 60% of the last), (b) neighbours = gate tier AB / FULL-1 / PASS on file (column tierAB; only ~1/3 of the sets have a gate on file; NOT used as a hard filter in the counts), (c) lowers whole-book max DD or worst week at income >= 97% at >= 2 of lots 1-6, (d) luck +-3..31 step 2 (30 shifts, zero-fill, strict beat, bar 27 of 30) AND held-out score > base >= 8/10 AND equal-DD WF(a) >= 58%. Class from the trigger of the cell where the registry knows it: FADE = WITH on a reject / false-break / fade / revert module or INV on a break / follow module; 620 of 988 cells have no base on file (class unknown) and are counted in ALL only. Session = entry hour (New York time), computed for cells passing (a)+(c) only.

## Counts (screened / (a) / (a)+(c) / (a)(c)+luck>=27 / all of (a)-(d))
| group | screened | (a) | (a)+(c) | + luck >= 27 | all (a)-(d) |
|---|---|---|---|---|---|
| ALL cells | 988 | 362 | 170 | 38 | 4 |
| fade / counter-trend (class known) | 94 | 39 | 23 | 7 | 0 |
| trend-follow / other (class known) | 274 | 121 | 64 | 10 | 3 |
| class unknown (no base on file) | 620 | 202 | 83 | 21 | 1 |

Fade / counter-trend cells passing (a)+(c), by session (class FADE; best lots by score): cells screened per session are known only for these:
- Asia: 4 cells; luck >= 27: 1; all of (a)-(d): 0
- London: 10 cells; luck >= 27: 3; all of (a)-(d): 0
- NY AM: 4 cells; luck >= 27: 0; all of (a)-(d): 0
- NY PM: 5 cells; luck >= 27: 3; all of (a)-(d): 0

## Fade / counter-trend cells passing (a) and (c), best row (lots = best score among 1-6)
| set | session | class | gate AB | 1-lot net k$ | P0 / P1 / P2 (last / prior 6-month blocks, $) | lots (c holds at) | best lots | income k$ / DD k / score | luck of 30 | held-out score / DD of 10 | WF(a) % |
|---|---|---|---|---|---|---|---|---|---|---|---|
| V3C56 | Asia | FADE | False | 78.0 | 21229 / 12848 / 16511 | 1,2 | 1 | 3851 / 28.6 / 134.9 | 30 | 6 / 5 | 65 |
| LND03 | London | FADE | True | 66.9 | 11106 / 25411 / 10829 | 1,2,3,4,5 | 5 | 4107 / 31.4 / 130.8 | 30 | 9 / 3 | 57 |
| NPA02 | NY PM | FADE | True | 35.8 | 6732 / 8603 / 9402 | 1,2,3,4 | 4 | 3916 / 30.0 / 130.5 | 29 | 4 / 4 | 54 |
| NMD03 | NY AM | FADE | True | 42.0 | 9797 / 6500 / 9830 | 1,2,3,4,5,6 | 6 | 4025 / 30.9 / 130.3 | 23 | 5 / 4 | 39 |
| LNB10 | London | FADE | True | 44.7 | 6129 / 13984 / 12206 | 1,2,3,4,5 | 2 | 3862 / 29.7 / 129.8 | 30 | 6 / 6 | 52 |
| LNA10 | London | FADE | True | 59.3 | 14953 / 9739 / 10621 | 1,2,3,4 | 1 | 3832 / 29.6 / 129.4 | 29 | 7 / 7 | 71 |
| NPC04 | NY PM | FADE | True | 57.4 | 15569 / 11190 / 12663 | 1,2 | 3 | 3945 / 30.9 / 127.7 | 29 | 7 / 7 | 54 |
| NMD02 | NY AM | FADE | True | 55.0 | 9298 / 12366 / 8204 | 1,2,3,4,5,6 | 3 | 3938 / 30.9 / 127.5 | 23 | 4 / 4 | 48 |
| NPB05 | NY PM | FADE | True | 73.5 | 13540 / 9669 / 13709 | 1,2,3,4 | 2 | 3920 / 30.9 / 126.9 | 23 | 7 / 7 | 52 |
| LNG03 | London | FADE | False | 22.0 | 1583 / 6716 / 6242 | 1,2,3 | 3 | 3839 / 30.3 / 126.7 | 26 | 8 / 7 | 52 |
| LND01 | London | FADE | True | 23.7 | 617 / 5721 / 6523 | 1,2 | 2 | 3820 / 30.3 / 126.0 | 25 | 7 / 7 | 59 |
| NPD19 | NY PM | FADE | False | 25.1 | 1835 / 4426 / 11735 | 1,2,3,4,5 | 5 | 3898 / 31.2 / 124.8 | 27 | 3 / 0 | 43 |
| NMA01 | NY AM | FADE (INV of a follow) | True | 24.1 | 2877 / 8229 / 12111 | 1,2,3 | 3 | 3845 / 30.9 / 124.5 | 26 | 3 / 4 | 41 |
| NMA03 | NY AM | FADE | True | 24.2 | 4984 / 8334 / 4474 | 1,2,3,4 | 2 | 3821 / 30.9 / 123.7 | 10 | 4 / 4 | 46 |
| LNC07 | London | FADE | True | 26.6 | 4920 / 12616 / 11263 | 1,2,3,4,5 | 1 | 3799 / 30.8 / 123.3 | 20 | 7 / 7 | 61 |
| V3A14 | Asia | FADE | False | 53.4 | 14289 / 13660 / 10201 | 1,2,3 | 1 | 3826 / 31.4 / 121.8 | 12 | 0 / 0 | 42 |
| NPB09 | NY PM | FADE | True | 25.3 | 3776 / 6191 / 6354 | 1,2,3,4,5 | 1 | 3798 / 31.2 / 121.8 | 14 | 4 / 2 | 52 |
| LNA09 | London | FADE | True | 37.6 | 9865 / 10438 / 10323 | 1,2 | 1 | 3810 / 31.3 / 121.8 | 11 | 5 / 3 | 49 |
| LNA05 | London | FADE | True | 29.9 | 5103 / 17285 / 6006 | 1,2,3,4,5,6 | 1 | 3803 / 31.3 / 121.4 | 15 | 4 / 3 | 70 |
| V3A05 | Asia | FADE (INV of a follow) | False | 19.6 | 3325 / 4021 / 5263 | 1,2,3,4,5,6 | 1 | 3792 / 31.5 / 120.2 | 10 | 1 / 1 | 51 |
| LNE02 | London | FADE | True | 47.5 | 1528 / 11994 / 13338 | 1,2,3,4,5,6 | 1 | 3820 / 32.8 / 116.6 | 11 | 6 / 5 | 45 |
| LNB01_noL2 | London | FADE | False | 66.1 | 19032 / 19468 / 15161 | 1,2 | 1 | 3839 / 35.5 / 108.0 | 5 | 3 / 3 | 38 |
| V3A13 | Asia | FADE (INV of a follow) | False | 69.3 | 13917 / 19772 / 12098 | 1,2 | 1 | 3842 / 37.5 / 102.5 | 1 | 3 / 2 | 38 |

## Cells passing all of (a)-(d) (any class)
| set | session | class | gate AB | best lots | income k$ / DD k / score | luck | held-out | WF(a) |
|---|---|---|---|---|---|---|---|---|
| LNG07 | London | trend-follow | True | 1 | 3856 / 29.0 / 132.8 | 30 | 10 / 10 | 72 |
| V2L2_pnf_7_2 | Asia | unknown | False | 1 | 3901 / 28.5 / 136.9 | 30 | 10 / 7 | 58 |
| V3A18 | Asia | trend-follow | False | 4 | 3979 / 28.4 / 140.3 | 30 | 8 / 7 | 68 |
| V3C53 | Asia | trend-follow | False | 3 | 4008 / 29.7 / 134.7 | 29 | 8 / 7 | 70 |

READ: no FADE / counter-trend cell passes all of (a)-(d) on v93. Closest fades: LNA10 (London, 1 lot: luck 29, held-out 7/10 and 7/10, WF(a) 71%: misses held-out by 1), LND03 (London x5: luck 30, held-out 9 / 3 of 10: DD held-out fails), NPC04 (NY PM x3: luck 29, 7 / 7, WF 54%), NPA02 (NY PM x4: luck 29, 4/4), LNB10 (London x2: luck 30, 6/6), V3C56 (Asia x1: luck 30, 6/5, WF 65%). Four cells pass all four stages: LNG07 (London, trend-follow, gate AB, 1 lot, held-out 10/10 and 10/10, WF 72%), V3A18 (Asia, trend-follow, x4), V3C53 (Asia, x3), V2L2_pnf_7_2 (Asia, class unknown, x1); they are not fades. Some 'FADE' rows are books already in v93 (NMD03, NMD02-class NY cells): they are listed as screened, not as new books. Not run on v93: exact rows with layers (EX-FIT), gates for ungated cells (EX-GATE), neighbours for the ~2/3 of cells with no gate on file. The London opening-range (lonopen) cells are exact-run in TL3_HF_LNJ01..20 with EX-LON2 and appear in the screen as LNJ05 etc.
