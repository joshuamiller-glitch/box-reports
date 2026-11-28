# Live configuration v40 (registered 16:03Z 28 Nov for the forward comparison from Sunday 23:00Z)
Recorded from the relay's 16:04Z note (build v40 sent to Josh 16:02Z). Research record only; nothing here changes any live system.
- Mixes: lowest-drawdown row per session of SUNDAY_JOINT_MIXES.md / SUNDAY_FINAL_ROWS.md.
- NY AM: drift removed (MF3 MF6 MF7 MF8 MF9) + NY-NODE on g67a70 (no target); NY-FIB on its bracket (Josh may switch NY-FIB to g75a30 himself).
- Asia: drift removed (MF4) + AS-VWAPBRK on tr100 (no target; trail 1.0 x stop distance armed at 50% of the old target).
- London: drift at 1 lot (MF2) + late75.
- NY PM: drift removed (MF1 MF4) + late50.
- BE70: nowhere.
- Late-entry rule: expanding p50/p75 as in LATE_ENTRY_SPEC.md; seed lists in LATE_ENTRY_SEED.md.
- Desk manager: not acting on trades (shadow only).
Forward comparison: from Sunday 23:00Z compare live fills with the exact-engine prediction of this configuration (income, max DD, worst week).
