# EX-GATE: candidates judged on the v100 base (order of 4 Dec ~01:50Z; neighbours a label only)

Base v100 = v98 (= v97F) + chop rule (a) + NPA10 x2, no LNJ18 (EX-FIT, EX_V100_CHOP.md): TL3_EXF_R182_AS_B16_EXG_TG + TL3_EXS_SN1_LO_TG + TL3_EXF_R260_NY_all_opp1_TG + TL3_EXF_R263_NP97F_NPA10_TG: reproduced +4,352k / DD 24.4k / ww -15.9k / score 178.2 (EX-FIT +4,353k / 24.4k / -15.9k). Gates as in EX_V96_RERANK.md (knock-out by half-year, DD or worst week better by >= 0.5k at income >= 97%, luck >= 27 of 30, held-out >= 8 / 8, switch walk-forward above the base's 155.4). Cells = exact 1-lot MF1 series of the 988 registry sets + F2 sets, added LINEARLY to the base (the NY AM chop rule is not applied to the cell: NY AM cells would be halved by the hook in the exact row); estimates; exact rows decide. The G301..G349 generated batch (39 cells, 1,638 rows) is queued at the front (class -4, ahead of the v98 tdec rebuilds); it joins this screen when its rows land. Code code/exit_refit/v96_rerank.py (BASE_SETS env); CSV session_proc/EX_V100_RERANK_rows.csv.

## Counts (screened / knock-out / DD-ww gain + luck / held-out and WF)
991 screened | 323 pass the knock-out | 22 also lower DD or worst week by >= 0.5k at income >= 97% with luck >= 27 | 6 also pass held-out >= 8 / 8 and WF above base.
## The 6 that pass every gate on v100 (linear, in-sample)
| Cell | Label | Lots | Score / DD / ww / income | Luck | Held-out s / d | Nested | WF score / DD |
|---|---|---|---|---|---|---|---|
| NPD09 (NY PM) | plateau(proxy) | x2 | 187.5 / 23.8k / -19.8k (ww worse) / 102.5% | 30 | 10 / 9 | 8 / 6 | 168.8 / 23.6k |
| NPD16 (NY PM) | plateau(proxy) | x1 | 186.1 / 23.6k / -16.9k / 101.0% | 28 | 10 / 9 | 8 / 8 | 164.1 / 23.9k |
| MX32 = MX49 = MX25 (same trades, Asia) | plateau(proxy) | x2 | 185.2 / 23.6k / -16.0k / 100.3% | 30 | 8 / 8 | 5 / 6 | 156.6 / 24.4k |
| NYC17 (NY AM) | plateau(proxy) | x1 | 184.7 / 23.7k / -16.1k / 100.6% | 30 | 10 / 9 | 8 / 7 | 158.1 / 24.9k |
Higher scores that fail held-out or WF: NYC27 (OUT by Josh's instruction) 190.2, NPD13 191.3 (WF 157.2 at DD 25.3k), NK6 189.6 (WF 140.1), OOS8_mrenko_14 187.5, V2K0_L1, NPD20, PVA03_vlm2, LNA09, NMU32 / NMU32b, BOTH13_renko_40, LNA05, PVA03_vhp2, LND01, LNJ18 (DD 24.4k: no gain on v100). All are linear estimates on the v100 daily; the chop rule changes NY AM trade counts, so NY AM adds (NYC17) need an exact row with the hook.
Reading: on v100 the DD room is smaller (24.4k): the best linear adds lower it by 0.6k to 0.8k (23.6-23.8k), mainly NY PM NPD family cells (no L2, aggressor-delta style) and the Asia MX25 / MX32 / MX49 trades. The worst week improves only for NPD16 (-16.9k vs -15.9k: worse), MX trades (-16.0k: flat); none improves ww. Exact rows via EX-FIT decide; no L2 needed for any of the six (MX / NPD / NYC families have no L2 filter in their names; not verified per cell).
