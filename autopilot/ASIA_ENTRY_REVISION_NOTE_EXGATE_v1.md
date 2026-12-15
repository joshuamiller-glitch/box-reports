# ASIA_ENTRY_REVISION_NOTE_EXGATE_v1 (EX-GATE; is a v2 of the Asia entry model justified before tonight? research only)
ANSWER: NO. bundle_entry_AS_v1r stands for tonight.
- Candidate with 29 extra inputs (79 + 29) was evaluated against v1r on unseen entries, temporal and entry-month folds: it does NOT beat v1r on the main full-stop head. It improves the 5-minute-stop (stop-300) head only; that is an optional extra head for a later revision with a new bundle name (input order kept stable).
- Family / seed / per-book sweeps and second-stage retrains found no model that beats v1r on both figures (a) and (b) without losing on (c) in the like-with-like test; they are not a reason to swap tonight.
- NaN-cost page (ASIA_ENTRY_NAN_COST_EXGATE_v1.md, in-sample): leaving the not-buildable groups NaN keeps the flag rate above the floor and costs about 0.01-0.04 of right share per group; nothing there needs a retrain tonight. Out-of-fold NaN cost: unknown.
Not measured: how the pack behaves live (replica-grid parity is to the box's grid, not the raw exchange feed).
