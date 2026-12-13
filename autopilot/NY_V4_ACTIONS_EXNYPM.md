**RETRACTED NY AM ROWS (13 Dec): the NY AM results in this file used the opening-range input built from bars AFTER the entry (look-ahead for entries 09:30-10:00). With a causal rebuild the NYAM tighten_pre -0.5R desk-state cell is LOW -96.1k / MEDIUM -65.2k (K10 table) instead of +22.5k / +55.0k. Do NOT use any NYAM desk-state / range row in this file or its K15 replays. NY PM rows are unaffected by the leak (entries at or after 12:00).**

# v4 before-the-half actions, NY AM and NY PM (EX-NYPM, 13 Dec 2026; exact K10 per-step tables EXGATE_STEPS_NY_{AM,PM}_v4, rolling 2026 incl Dec; LOW / MEDIUM gain, months positive, last 8 weeks; one run each; K15 chain replay pending)
Boosted full-stop classifier on the 30 inputs ("base") and with the 13 desk-state / session-range inputs ("+DR"). Actions: stop to -0.75R, cut a third, cut two thirds (2+ lots), time stop (close all at 120 / 600 s before the half).
| session action | base LOW / MEDIUM (last8 L,M) | +DR LOW / MEDIUM (last8 L,M) |
|---|---|---|
| NYPM stop -0.75R | +9.7k / +5.2k (-4.5k, -7.0k) | +9.8k / +10.0k (+0.1k, -4.5k) |
| NYPM cut a third | +14.2k (10/11) / +24.8k (-2.7k, -5.7k) | +21.9k (9/11) / +15.1k (-0.4k, -1.7k) |
| NYPM cut two thirds | +24.1k / +31.8k (-8.4k, -18.2k) | +32.5k / +10.6k (-4.8k, -8.4k) |
| NYPM time stop | +8.2k / -1.3k | +0.4k / +9.5k |
| NYAM stop -0.75R | -40.8k / -31.7k (+26.1k, +37.3k) | +8.6k / +10.3k (8/12 months, +23.6k, +35.3k) |
| NYAM cut a third | -41.9k / -45.5k | +38.2k (9/11) / -14.1k (+6.5k, +8.7k) |
| NYAM cut two thirds | -44.9k / -107.5k | +35.9k (8/12) / -14.6k (+11.0k, +15.6k) |
| NYAM time stop | -91.6k / -160.9k | +14.1k (8/12) / -33.8k (+27.0k, +54.8k) |
Reading: the milder actions (stop -0.75R, cut a third, cut two thirds) turn positive with the desk-state / range inputs on NY AM; NY PM is positive in several cells with small last-8-week costs. NY AM cells exceed 10,000 rows (seed matters): 3-seed averages and flag files for EX-GATE K15 replay follow (worst day first). Cells looked at: about 8 actions x 2 sessions x 2 input sets here, about 150 in all.

## 3-seed checks (exact K10 rolling 2026 incl Dec; LOW / MEDIUM per seed 0 / 1 / 2; last 8 weeks)
- NYAM cut a third (+DR): LOW +13.9k / +16.3k / +1.5k, MEDIUM +10.3k / +4.4k / +0.4k (last 8 weeks +1.4k..+10.8k LOW, +10.1k..+15.3k MEDIUM): positive in every seed at both dials, small in seed 2; average LOW +14.7k / MEDIUM +8.6k: LEAD.
- NYAM stop -0.75R (+DR): LOW -27.4k / +47.2k / +13.7k, MEDIUM +1.8k / +9.3k / -0.8k: seed-unstable (the average +19.7k / +6.0k hides it); last 8 weeks positive in every seed (+16.9k..+33.0k LOW). NOT offered on the table alone; flag file filed for the replay with that label.
- NYPM cells are deterministic below 10,000 training rows (seed identical until December): cut a third LOW +21.4k, cut two thirds LOW +36.2k, +DR 3-seed average.
