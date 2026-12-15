# FORWARD_TEST_ENTRY_PACKS_EXGATE_v3 (EX-GATE, 23:15Z; the never-seen read of the shipped packs rerun with sweeps NaN instead of 0, as EX-NYPM's NYAM_INPUT_SPECIFICS_EXNYPM_v1 showed; v1 and v2 stay; research only)
CONFOUND CONFIRMED: the v1 / v2 forward tests fed tape300_sweep_adv / fav = 0 for the added entries (the replica has no sweep counters); the shipped members read 0 as 'quiet', not as 'missing', so the dial flags were pushed down. Here the sweeps are NaN for every added entry (as are ES / RTY z; range ratios NaN in the 'relevant' row). Same entries (Asia 372, NY AM non-fade 81, 2026-10-30 to 2026-12-09), shipped v1r packs, frozen dial lines.
| session | feed | rule count: rule a / b / c | model at the rule's count a / b / c | dial 1 (Asia) or LOW (NY AM): flags per 100, right | dial 2 or MEDIUM | HIGH |
|---|---|---|---|---|---|---|
| Asia | sweeps 0, range built to 11-12 (v2) | 0.493 / 0.234 / 0.147 | 0.685 / 0.325 / 0.168 | 14.2 (53), 0.774 | 12.9 (48), 0.812 | |
| Asia | sweeps NaN, range built to 11-12 | same | 0.685 / 0.325 / 0.168 | 16.4 (61), 0.738 | 13.7 (51), 0.784 | |
| Asia | sweeps NaN, range NaN (relevant) | same | 0.699 / 0.331 / 0.158 | 16.4 (61), 0.738 | 13.4 (50), 0.800 | |
| NY AM | sweeps 0 (v2) | 0.348 / 0.381 / 0.236 | 0.304 / 0.333 / 0.236 | 7.4 (6), 0.500 | 6.2 (5), 0.600 | 4.9 (4), 0.500 |
| NY AM | sweeps NaN, range built to 11-12 | same | 0.304 / 0.333 / 0.236 | 13.6 (11), 0.455 | 11.1 (9), 0.333 | 6.2 (5), 0.600 |
| NY AM | sweeps NaN, range NaN (relevant) | same | 0.304 / 0.333 / 0.236 | 13.6 (11), 0.455 | 11.1 (9), 0.333 | 6.2 (5), 0.600 |
## What changes
- NY AM dial flags: LOW 6 to 11 entries (7.4 to 13.6 per 100), MEDIUM 5 to 9 (6.2 to 11.1), HIGH 4 to 5 (4.9 to 6.2): now close to the set rates (15.7 / 13.9 / 7.3 on the lab), so the v1 / v2 reading '4-6 dial flags' was the sweeps = 0 artifact; the right shares are 0.455 / 0.333 / 0.600 on 11 / 9 / 5 flags: still too few to say (a 0.6-0.7 share is neither shown nor refuted). At the rule's count the model is still not better than the rule (0.304 against 0.348): the rule-count figures do not move with the sweeps feed (the top-23 by score is the same entries).
- Asia: the 'Asia 14.2 per 100' of v2 IS affected: with sweeps NaN dial 1 flags 16.4 per 100 (61 entries), right 0.738 (0.774 before); dial 2 13.4 per 100, right 0.800; at the rule's count the numbers are unchanged (a 0.685-0.699). The never-seen Asia result is the same in kind: model flagged 0.69-0.70 against the rule's 0.49, 78-90% KO-FIB, within KO-FIB 0.82 flagged against 0.56 unflagged (v2).
- Conclusion for the NY AM never-seen read is unchanged ('too small to say, not proven on new data'); the earlier dial-flag counts should not be quoted.
Csv: FORWARD_TEST_ENTRY_PACKS_EXGATE_v3_cells.csv (all rows, including the dial counts).
