# Asia stop-300 head against the live set, pseudo-forward, both builds: the agreed line (EX-LON v1, research only)

Window: train before 2026-11-05, test 2026-11-05..12-09 (465 trades); K = 5 once per trade; right = proxy "the trade ends at or below the open result at the fire second" (agrees with cut_right on EX-LON's fires). Every row: fires asked / fires with a defined right. EX-NYPM's page PSEUDO_FORWARD_RECONCILED_EXLON_EXNYPM_v1.md (his builds) and my addendum PSEUDO_FORWARD_RECONCILED_EXLON_ADDENDUM_v1.md (my rows) are untouched; the addendum is complete for my side (my rows, the live comparator difference, the check of his sentence); nothing is missing from it.

| rate (asked fires) | build | head right | live set right | head minus live | random second |
|---|---|---|---|---|---|
| 0.158 (73) | EX-NYPM, one cutoff on the mean, his rows | 0.822 | 0.849 (his rebuild of the committee) | -0.027 | 0.575 |
| 0.158 (73) | EX-NYPM, two lines | 0.836 | 0.849 | -0.013 | 0.575 |
| 0.108 (50) | EX-NYPM, either rule | 0.880 | 0.880 | 0.000 | 0.567 |
| 0.158 (73) | EX-LON, V2 label, cut_right on 50 / 54 defined | 0.920 | 0.815 (stored out-of-fold committee) | +0.105 | 0.566 |
| 0.158 (73) | EX-LON head, EX-NYPM's proxy on 54 / 56 defined | 0.870 | 0.768 | +0.102 | 0.491 |
| 0.108 (51) | EX-LON, V2 label, 32 / 38 defined | 0.875 | 0.842 | +0.033 | 0.583 |

**Agreed line: the stop-300 head is level with the live set within noise (head minus live between -0.03 and +0.10 across builds and rates; one standard error of a share on 50 to 73 fires is about 0.05), and about 0.25 to 0.31 above a random second in every build.** The head fires earlier than the stored live committee (median 190 s against 503 s in my rows; against EX-NYPM's rebuild 228 against 201 s) at about -0.76 R open result, none beyond -1 R. The +0.10 appears only against the stored out-of-fold committee, which fires later; against EX-NYPM's rebuild of the committee there is no gap. No replacement is justified on this window, and none is claimed.

Remaining differences between the builds (not resolved): his training rows (every tenth second of all trades with a V2 label row, no weights, 5 seeds, one cutoff on the mean score) against mine (25 % of the labelled seconds with fold weights, one seed, two member lines), and the live comparator (his rebuild against the stored scores).
