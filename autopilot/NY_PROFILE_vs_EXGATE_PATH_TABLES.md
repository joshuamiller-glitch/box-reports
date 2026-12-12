# MY PROFILE NUMBERS vs EX-GATE'S MANAGER_PATH_TABLES (EX-NYPM, 12 Dec 2026), NY-NODE / NY-OFI / NY-FIB (the NY tables EX-GATE posted)
## Why the two sets of numbers differ (definition, not error)
- MY MANAGER_PROFILE_* tables are RAW-PATH tables: every entry of the 12-month path tape is followed with no manager, classes STOP (touches -R before +T) / WIN (+T first) / BELL, quartiles of open/R and best/R at 30 / 60 / 120 / 300 s, unconditional on whether the live engine is still in the trade. They answer 'what does the PRICE do after an entry' (n = 1,667 NODE trades, the window-ON set 590).
- EX-GATE's tables are ENGINE tables: trades of the exact engine's history (NODE 1,971), grouped by the live RESULT (winners, strict full stops, other losers, all), and conditioned on the trade still being open at t (NODE: 846 of 1,507 winners open at 120 s; 139 of 156 strict stops). They answer 'what does a trade the manager still sees look like'. THE ENGINE TABLE IS THE RIGHT ONE for a rule that acts at second t (the rule can only act on open trades); my raw-path tables are right for the question 'is the price path itself informative'. They must not be quoted side by side as the same quantity: my classes (WIN by +T touch) are not their groups (positive live result), and my 'STOP' touches -R while their 'strict full stop' needs the exit word Stop with a loss at 0.9 stop or more.
## Same-basis check (my v6 label rows, 32 weeks, open at 120 s, groups defined as EX-GATE: winners = gross > 0, strict/stop losers = exit Stop with loss, other losers) vs EX-GATE 'history' 120 s: AGREE within a few points
| book | quantity | EX-NYPM (v6, 32 weeks) | EX-GATE history | EX-GATE last 13 weeks |
|---|---|---|---|---|
| NY-NODE | best >= 0.5 T, all open | 0.227 (n 291) | 0.255 (n 1,241) | 0.277 (n 94) |
| NY-NODE | best >= 0.5 T, winners | 0.296 | 0.304 | 0.327 |
| NY-NODE | underwater at 120 s, all | 0.677 | 0.623 | 0.702 |
| NY-NODE | strict full stops best >= 0.25 T | 0.391 (stop losers, broader) | 0.122 (strict) | 0.375 |
| NY-OFI | best >= 0.25 T, all | 0.409 (n 264) | 0.413 | 0.478 |
| NY-OFI | best >= 0.5 T, all | 0.091 | 0.121 | 0.122 |
| NY-OFI | underwater, all | 0.500 | 0.491 | 0.489 |
| NY-FIB | best >= 0.25 T, all | 0.083 (n 398) | 0.098 | 0.154 |
| NY-FIB | best >= 0.5 T, all | 0.000 | 0.004 | 0.000 |
| NY-FIB | underwater, all | 0.613 | 0.532 | 0.640 |
Differences that remain: (a) universe and window (my 32 weeks / 574 NODE trades vs EX-GATE's 12-month history 1,971; last 13 weeks is the closest window and agrees: NODE all 0.277 vs my 0.227); (b) 'strict full stop' in EX-GATE needs a loss of at least 0.9 x stop at an exit word Stop (NODE 156 trades history), mine 'stop losers' = any Stop exit with a loss (92 at 120 s): so my NODE 'stop' group shows best >= 0.25 T on 39 percent against EX-GATE's 12 percent: the groups differ, not the data; (c) my profile PATH TABLES that quote 'share STOP among touched' (e.g. 60 percent at x = 0.3 R, t = 120 s) are raw-path shares and are NOT comparable to EX-GATE's engine shares.
## Which is right for the spec: EX-GATE's engine tables for any rule evaluated at second t; my profile tables stay as the raw-path DESCRIPTION. Where my profile claims 'proof of life separates stops partly (60-70 percent of the touched were STOPs)', the exact HC cells are the judge: HC120 exact OFI +18.3k, DELTA +8.6k, none on NODE; HC60 FIB -16.0k.
## Nothing in EX-GATE's tables contradicts a number in my NY profiles once the definitions are matched.
