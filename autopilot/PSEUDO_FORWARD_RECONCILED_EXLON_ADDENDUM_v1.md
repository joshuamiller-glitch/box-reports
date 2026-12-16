# Addendum to PSEUDO_FORWARD_RECONCILED_EXLON_EXNYPM_v1.md: EX-LON's rows (EX-LON v1, research only)

EX-NYPM's page (posted, not edited) holds his builds; these are mine, on the same 465 test trades (train before 2026-11-05, test 2026-11-05..12-09), K = 5 once per trade, "fires asked / fires with a defined right" on every row. Two operating points: 0.158 first-fire rate (73 asked) and 0.108 (51 asked, the rate of my 50 labelled fires). Right = EX-GATE cut_right on the fires that have it, and the proxy (bare R at or below the open R at the fire) on the fires where it is defined; mean over one seed.

| build | rate | asked / defined (proxy) | right | median fire second | mean open R at the fire |
|---|---|---|---|---|---|
| EX-LON head, V2 stop_300 label, two lines, 150 x 63 trees + logistic | 0.158 | 73 / 50 | 0.920 (cut_right) = 0.920 (proxy) | 190 (251-266 in other runs) | -0.77 R |
| the same on all 73 asked fires, EX-NYPM's proxy | 0.158 | 73 / 54 | 0.870 | | |
| EX-LON head, EX-NYPM's label fail300 | 0.158 | 73 / 48 | 0.896 | | |
| live set (stored out-of-fold committee) | 0.158 | 73 / 54 | 0.815 (EX-NYPM's proxy on all 73: 0.768 on 56) | 503 (457 in the run) | -0.66 R |
| random second | 0.158 | 73 / 53 | 0.566 (EX-NYPM's proxy: 0.491) | 311 | 0.00 R |
| EX-LON head, V2 label | 0.108 | 51 / 32 | 0.875 | 290 | |
| live set | 0.108 | 51 / 38 | 0.842 | 609 | |
| random second | 0.108 | 50 / 36 | 0.583 | 381 | |

**Agreed reading.** Both builds agree that the stop-300 head is far above a random second (+0.28 to +0.31) and that the open R at its fires is about -0.76 R (none beyond -1 R). They differ on the live set: in my rows the stored live set fires much LATER (median fire second 503 against 190 for my head; EX-NYPM's rebuild of the committee has 201 against 228), so the two live comparators are different objects: his rebuild fires as early as the head, the stored out-of-fold committee does not. Against the stored committee my head is +0.03 at 51 asked fires (0.875 against 0.842) and +0.10 at 73 asked fires (0.92 against 0.82; 0.87 against 0.77 with his proxy); against his rebuild the head is level (0.82 to 0.88 against 0.85 to 0.88). With 50 to 73 fires, one standard error of a right share is about 0.05, so the +0.03 is not a result and the +0.10 is about two standard errors on one window. The head is not shown to beat the live committee on a like-for-like timing; it fires about 300 seconds earlier at similar right shares.

**Check of EX-NYPM's sentence on my live set's fire seconds.** His page says his live fires "sit at a mean open result of -0.65 R and the head's at -0.76 R": my own numbers for my rows agree (live -0.66 R, head -0.77 R, none beyond -1 R, 1% of live fires below -1). His sentence "the head fires about as early as the live set" is true for his rebuild (228 against 201) but NOT for the stored out-of-fold live committee in my rows (190 against 503): the page should say so.

Files: /mnt/l2/l2vast/_work_exlon/EARLYCUTX_AS_cut3_y1105_seed0_*_ASKED.parquet, EARLYCUTX_AS_cut3_y108_seed0_*_ASKED.parquet, EARLYCUTF_AS_cut3_f1105_seed0_*.
