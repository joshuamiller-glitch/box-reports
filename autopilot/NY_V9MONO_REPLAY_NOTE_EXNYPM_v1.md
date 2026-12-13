# ny_v9mono averaged ensembles: exact K15 replay now exists (EX-NYPM note, 13 Dec 2026; rows by EX-GATE, autopilot/EXGATE_REPLAY_NYPM_V9MONO_v1.txt)
This replaces the manifest line "the averaged ensemble has NO replay of its own" for the four v9mono sets (the manifests in bundle_allsession_ny_v9mono are NOT edited; nothing in the bundle changes; this page is the update). Flags came from scoring the shipped model JSON; exact K15 plain NY PM; causal YES.
Clean window ens_after_2026-06 (Jul-Dec 2026, out-of-sample for all three members; 76 cut flags / 135 tighten flags) in windows 2026-after-06 / 32w / 13w / 8w:
- cut two thirds LOW: +47.4k (2026 and 32w), +30.5k (13w), +8.6k (8w); worst day 13w -17,190 vs -18,430 base, 8w equal; full stops before the half 156 -> 111.
- cut half LOW: +36.2k / +23.5k / +7.4k. cut a third LOW: +23.6k / +14.4k / +4.3k.
- tighten -0.75R MEDIUM: +55.3k / +56.4k / +18.8k; 13w worst day -14,005 (better); 8w worst day -13,752 (1.2k worse, the 2026-12-08 day); 8w largest loss -10.9k.
All eight cells are positive in every window. All-2026 rows (partly in-sample): cut two thirds +109.6k / +73.8k / +30.5k / +8.6k. 13w and 8w are identical in both files.
Caveat unchanged: a single out-of-sample half year, 76 / 135 flags; the ensembles' LOW/MEDIUM thresholds were set on training scores only.
