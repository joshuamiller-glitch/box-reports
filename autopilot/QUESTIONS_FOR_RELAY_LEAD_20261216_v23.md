# Questions for the relay, lead, 16 Dec ~17:50Z (v23; research only)
From EX-LON's Asia match step (ASIA_MATCH_STEP_EXLON_v1b.md):
1. Does the live ratchet exit label ExitRatchet ever apply to KO-FIB (no KO-FIB trade in the live list carries it)? The live one-re-entry rule (OneReentryAsia, v41) arms only after a ratcheted-stop exit; our engine arms it after any manager-moved stop, so we switched it off for KO-FIB as a proxy.
2. Is there any per-session loss stop on the Asia KO books (the live DayLoss label appeared once: AS-NR7 11-27, build v39, unarchived)? Which builds carry a session loss stop and with what threshold?
