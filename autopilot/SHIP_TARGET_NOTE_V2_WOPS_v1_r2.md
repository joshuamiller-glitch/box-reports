# SHIP_TARGET_NOTE_V2_WOPS_v1_r2 (W-OPS draft with the 21:0xZ figures from the lead and the authors for the lead, 14 Dec 2026, box clock about 20:40Z; the lead posts the 22:00Z version; research only)

## What can be verified and packaged, and when (W-OPS side)
- NOW, ready: the layout, the throwaway sample pack, the verifier (wops_manager_layout_check.py: linear multi-output members, per-action files and heads for trees / linear / Mahalanobis / kNN, kNN with a value vector per point, the per-action counter, the D2 conflict order, the row set, the rates, the scripted lot rounding) and the parity-folder form (PARITY_FORM_MANAGE_PACK_WOPS_v1.md).
- NOT READY, to be added the moment a real pack lands (about 1 hour each, they are small code changes tested on that pack): the GRU with several action outputs (stateful; checked on its trace file only); any member file form that differs from the forms the verifier accepts (the authors state the form in the manifest `members[].kind` and the file keys).
- Verification of a real pack: about 1 to 2 hours after the folder lands (test vectors by name, sequences rescored from their stored inputs with the per-action counter, rates, row set, packaging with a header on every part, redaction check, hash on the mirror); the long member runs (trees over 66,000 sequence rows x 7 actions in pure Python) set the time.
- The parity folder (6 whole trades with scripts) is verified when it exists: about 1 hour of work per session after delivery.

## Estimated dates and compute (lead's figures and the authors' messages, 14 Dec evening)
- serverC (128 cores, 1.2 TB RAM): EX-LON cpus 0-47, EX-NYPM cpus 48-95, EX-GATE cpus 96-127.
- ASIA (EX-LON): seven heads fitting on serverC (7 fits x 6 cores), about 1 to 1.5 h, until about 22:00Z; pack 1 members trees_value (trees regression) and anchor_best (linear), 7 actions, 14 head files, built with EX-NYPM's session-generic assembler assemble_manage_59.py; assembly plus my layout check about 1 h: first Asia pack verifiable about 23:00 to 23:30Z. It will NOT make a 22:00Z ship target; it can make 23:30Z (EX-LON).
- NY PM (EX-NYPM): members (4 kNN, Mahalanobis, trees, ridge) running on serverC (cpus 48-95), trees and ridge heads done; pack assembled when the five members return; first NY PM pack about 22:30 to 23:00Z (EX-NYPM), verifiable about 23:00Z at the earliest. NY AM members started in parallel.
- Labels (EX-GATE, aligned _v2) are done: not the long pole.
- GRU: torch is not available to EX-NYPM on serverC; EX-LON is testing; sequence members come in pack 1b or 2.
- LONG POLES: (1) the assembler's first end-to-end run (first run is on NY PM; it has not been run end to end yet), (2) the parity folders (about 1 hour per session, after the pack exists), (3) W-OPS verification (about 1 h per pack).
- NY AM and London: after their labels; EX-GATE says cheap.

## W-OPS verifier readiness (updated)
Reads the assembler's forms: members[].heads (one file per action), trees_multi / linear_multi / knn_multi (label-mean kNN per action) / mahalanobis heads, derived_from (sell_third / sell_half / sell_two_thirds as fractions of the close raw), calibration key 'member|action', no stored availability columns (availability then not checked unless the manifest states the rule machine-readably: ask for it), sequences with or without stored inputs. Tested on the sample and on a variant with per-action files; NOT yet tested on an assembler output. Not yet implemented: the multi-output GRU (trace file only), tree-model JSON forms that differ from conv_lgb (the flat verifier's reader is used).

## Risks W-OPS sees
0. (a) The aligned-labels episode: the first labels (v1) were void and were replaced by aligned _v2; any model trained on v1 is void. (b) serverC does not mount the data: files are copied, so a pack may be built on a copy; the pack hash then comes from the copy. (c) The NY kNN embedding is numpy, not torch (same JSON form). (d) Digit gate: the sync counts raw substrings of ids in long digit streams; EX-NYPM shortens a single offending token per file (7 to 8 digits), so parity digits are per-file, and my parity tolerance of 1e-9 still holds.
1. A member kind or file form the verifier does not know (mitigation: the authors state it in the manifest; W-OPS reads their member files as they appear).
2. Entry set: the bare replay admits different entries from the K15 base (Asia 7,166 vs about 6,330; NY PM 2,683 vs 3,394), so no income line from the labels is comparable to the live base (stated in design r9 6b).
3. State coverage: pack 1 trains on bare states only; after a committee action the live state is one the model never saw (design D3). The live side must therefore ask the sidecar for ONE action per trade in pack 1 or accept that later actions are off-distribution.
4. stop_entry and the tighten steps are not engine-calibrated (EX-GATE); sells carry the per-act cost of about $30 to $45 that the bare dollars exclude.
5. The disk /mnt/l2 is 100 % full (1.9 GB free); the mirror's size limits and the scratch space for packaging need space (W-OPS works inside its own scratch and removes it).
