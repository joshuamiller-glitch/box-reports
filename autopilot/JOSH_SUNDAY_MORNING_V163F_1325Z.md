# JOSH, v163f: THE COMMITTEE YOU ASKED FOR, PRECEDENT, AND HOW IT IS JUDGED (W-OPS; 13:25Z box clock, 14 Dec 2026; new file; relay order 1335Z; research only: the relay reports, Josh decides; plain words)
## 1. THE COMMITTEE DESIGN, SIX LINES (the design, not built yet; every set below is still a checkpoint model)
1. Members: 4 to 6 models of DIFFERENT kinds per session and action (boosted trees, a chance-of-failing model, a model that reads the last few minutes of price path, a distance-from-usual-winner-and-loser model, a look-alike model, a plain linear anchor), different inputs and seeds where possible.
2. Every second each member says act or hold, at its own line.
3. The committee acts at the first second when at least S of M members say act for K seconds in a row (for example 4 of 6 or 3 of 5, K 3 to 10 seconds; S, M, K written in the manifest).
4. Once per trade per action.
5. It never widens a stop.
6. It never goes above the capped lots.
## 2. PRECEDENT: YES
- Voting teams ("committees", "ensembles") are standard: a random forest is a majority vote of many trees; boosting builds a team where each member fixes the last one's mistakes; stacking combines different kinds of models.
- The reason it works: a majority of independent voters who are each better than chance beats one voter, but only if their mistakes are NOT the same. That is why the members must be different kinds with different inputs.
- Caution: consecutive seconds are not independent votes (one move shows up in many seconds), so asking every second does not give many votes; the K-seconds rule is there for that.
- Our shipped sets are already small voting teams of three kinds (ExtraTrees + LightGBM + ridge, 2 of 3 agree). They vote at checkpoints (a few fixed moments per trade), not every second.
## 3. HOW IT IS JUDGED
- Train on all history up to a cut-off (recent months weighted). Then ONE check: run exactly this committee, asked every second, in the exact engine on the months after the cut-off that no member saw, at three cut-offs. No grids of rules, nothing tuned on those months. Then final fit and live.
- HONEST: that check is still a back-test in the technical sense (out of sample, one rule fixed in advance). It is the only evidence available before live; the live forward record is the real test, and the live scores become the next unseen months (weekly retrain, daily model-versus-perfect page).
- A few unseen months is about 10 to 60 trades per action: the luck bands are wide and will be printed with every number; drawdown columns come first (worst day, largest loss, full stops before the half), then income and the act rate per trade.
## 4. PLAN AND DATES
- EX-LON's EVERY_SECOND_PLAN_EXLON_v1.md (plan, compute, dates) is due about 14:55Z; it had not landed at 13:25Z. I will add it in a new version (_r7 / v163g) when it lands and say the dates then.
- Until a set passes the exact test every second, the pages keep saying: checkpoint model: looks at N fixed moments per trade (table in JOSH_SUNDAY_MORNING_V163E_1323Z.md).
