# SHIP_TARGET_NOTE_V2_WOPS_v1 (W-OPS draft for the lead, 14 Dec 2026, box clock about 20:40Z; the lead posts the 22:00Z version; research only)

## What can be verified and packaged, and when (W-OPS side)
- NOW, ready: the layout, the throwaway sample pack, the verifier (wops_manager_layout_check.py: linear multi-output members, per-action files and heads for trees / linear / Mahalanobis / kNN, kNN with a value vector per point, the per-action counter, the D2 conflict order, the row set, the rates, the scripted lot rounding) and the parity-folder form (PARITY_FORM_MANAGE_PACK_WOPS_v1.md).
- NOT READY, to be added the moment a real pack lands (about 1 hour each, they are small code changes tested on that pack): the GRU with several action outputs (stateful; checked on its trace file only); any member file form that differs from the forms the verifier accepts (the authors state the form in the manifest `members[].kind` and the file keys).
- Verification of a real pack: about 1 to 2 hours after the folder lands (test vectors by name, sequences rescored from their stored inputs with the per-action counter, rates, row set, packaging with a header on every part, redaction check, hash on the mirror); the long member runs (trees over 66,000 sequence rows x 7 actions in pure Python) set the time.
- The parity folder (6 whole trades with scripts) is verified when it exists: about 1 hour of work per session after delivery.

## Estimated dates (from the authors' own estimates; not mine)
- NY PM (EX-NYPM): first pack about 23:00Z, per the lead; bare states only, members: trees, linear, Mahalanobis, kNN; GRU later. W-OPS verified and packaged by about 01:00Z if it lands without surprises.
- Asia (EX-LON): about 01:00Z per the lead; W-OPS verified and packaged by about 03:30Z.
- NY AM and London: after their labels; EX-GATE says cheap.

## Long pole
The members' training, not the labels (EX-GATE's Asia and NY PM bare labels exist: 15.8 M and 9.6 M rows) and not the verifier. EX-NYPM's own estimate for a bare-states NY PM pack is 5 to 6 hours of compute once the arithmetic is fixed; EX-LON's: 6 to 8 hours to a first Asia pack after the labels, GRU a day later. The number of cores each has is theirs to state (W-OPS holds no core list).

## Risks W-OPS sees
1. A member kind or file form the verifier does not know (mitigation: the authors state it in the manifest; W-OPS reads their member files as they appear).
2. Entry set: the bare replay admits different entries from the K15 base (Asia 7,166 vs about 6,330; NY PM 2,683 vs 3,394), so no income line from the labels is comparable to the live base (stated in design r9 6b).
3. State coverage: pack 1 trains on bare states only; after a committee action the live state is one the model never saw (design D3). The live side must therefore ask the sidecar for ONE action per trade in pack 1 or accept that later actions are off-distribution.
4. stop_entry and the tighten steps are not engine-calibrated (EX-GATE); sells carry the per-act cost of about $30 to $45 that the bare dollars exclude.
5. The disk /mnt/l2 is 100 % full; the mirror's size limits and the scratch space for packaging need space (W-OPS works inside its own scratch and removes it).
