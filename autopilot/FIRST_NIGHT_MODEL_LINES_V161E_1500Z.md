# FIRST NIGHT: MODEL LOG LINES, KIT v161e (W-OPS; 14:52Z box clock, 13 Dec 2026; new file; FIRST_NIGHT_MODEL_LINES.md is the older v161c / v161d text; research only)
## AT START (once): 'D8Asia BUILD v161e ...'; 'D8Asia SIDECAR connected: PONG D8Sidecar-0.4 sets=22 <names> bundle=... sha=8b4e34e0c527+4d2244490ecc' (al_v5 stem + ny_v7cp2 stem); 'D8Asia MODELS: sets installed in the sidecar: ...' (22 names); MODELS LIVE line: protect runner 4, take 4, start half 1, early tighten 0, cut half 0, add 0 (as in v161d unless the relay's v161e line says otherwise).
## EXPECTED COUNTS
- ASIA NIGHT: about 12 entries (median 12, 8-19; about 5 in the first hour); 'MODEL START' about 11 to 12 (S1 present); START AT HALF 0.5 to 0.7 a night; ASIA_take (3-seed average, MEDIUM): about 0.62 ACT lines a night (136 acts in 2026). FAIL LINE: more than 3 ASIA_take ACT lines in one night or more than 5 in two nights.
- NY AM DAY (about 13 to 15 entries): NYAM_take is the change-point set: ACT lines about 0.2 a day on average (0.36 / 0.23 / 0.12 in the three replay draws from 85 / 55 / 28 acts over about 235 days); the relay says about 40 percent of flags never act (trade already exited), so the count can be lower. NYAM_take only on the six books (NY-NODE, NY-OFI, NY-BOLL, NY-EMA, konma04, konmc01); NY-FIB and KO-NK2: no take, and a request for them is REFUSED by the sidecar (correct, not a defect). NYPM_take MEDIUM about 0.1 a day; tighten_post on books WL05 does not own under one a week.
## THE cp ROWS (how the new set answers): at a grid step (age_s = 300 / 900 / 1500 / 2400 / 3600, evaluated at the FIRST SCORED SECOND t >= step, i.e. the first print of a whole second at or after it) the answer carries a score and votes_LOW / MEDIUM / HIGH; at any other second the score is -1 and there is no vote (correct, not a defect); a grid second without a print is skipped, so the step is evaluated at the next second that has a print.
## WRONG
1. 'sets=' is not 22, or the sha stems are not 8b4e34e0c527 + 4d2244490ecc, or the sidecar is not 0.4.
2. An Asia entry with S1 present and NO 'MODEL START' line; or a START line when S1 is missing.
3. 'missing=' non-zero on EVERY row.
4. An ACT on an OFF set (tighten_pre, tighten_pre_025, cut_half, LONDON_start_half, add) or on a book outside the set's book_codes; two ACT lines for one trade and action.
5. A NYAM take ACT on a 1-lot trade, before the half sale (half_done = 0), without open profit, or at a second that is not a first-scored second at or after a grid step; a cp score other than -1 off the steps.
6. More than 2 NYAM take ACT lines in one NY AM day or more than 4 in three days; more than 3 ASIA_take ACT lines in one night (more than 5 in two nights).
7. START AT HALF with lots b not floor(a/2 + 0.5), min 1.
8. latency_ms above the second, or 'bad=' non-zero.
9. A vote on missing inputs.
