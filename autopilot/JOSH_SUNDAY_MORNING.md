# JOSH, SUNDAY MORNING (W-OPS draft 06:12Z box clock, 13 Dec 2026; final by 13:30Z; one short page; research only: the relay reports, you decide)
## WHAT IS INSTALLED
Kit v161c: strategy v161 + sidecar 0.3 + bundle_allsession_al_v4 (Asia + London, SHA256SUMS 35b78d90faaeb0553771c8682fa6625c9a3892579f272d04b1c78b22c667aefa) + bundle_allsession_ny_v4 (NY AM + NY PM, 73962ea5ac9b4165f68a1d9624b71341b8aaa70528ffa40b16ccc82e4f72de85); 22 sets, all proved by the relay. Cap 15,000 dollars per entry (lots = max(1, min(plan, floor(15000 / (stop x 20))))), clip, Asia pair (60 min + half), WL05 on NY NODE and OFI, HC60 on KO-FIB.
## WHAT EACH LIVE PIECE SHOULD DO ON A NORMAL NIGHT (EX-GATE exact engine at K15; windows labelled)
| piece | normal night | exact K15 evidence |
|---|---|---|
| Asia start-half (LOW) | about 13 entries scored, 0.5 to 0.7 entries a night started at half (most nights none; mostly KO-FIB) | on top of the pair: +10.6k history-window 2026 / +6.3k 32w (selection list) / +9.7k 13w / +7.8k 8w / +4.6k 6w; worst day unchanged |
| Asia pair | halves size after the third counted stop (60-minute pause) | +73.3k history (2026 +183.4k); worst day -61.5k -> -54.1k; 8 weeks -52.2k -> -28.6k |
| WL05 on NODE and OFI | stop to entry after the half on those two books | +112.4k history, +44.4k 13w, +17.0k 8w; worst day unchanged |
| Asia take (al_v4, LOW) | about 0.3 take lines a night (77 trades in 2026), most nights none | +30.0k 2026 / +37.7k 32w consecutive / +11.0k 13w / +9.7k 8w (pair on); worst day and largest loss unchanged; income-only; the shipped model is one final fit |
| NY take: NYAM LOW, NYPM MEDIUM | about 0.05 a day (AM), 0.1 a day (PM) | NY AM +19.3k history, NY PM +31.4k history (K15); worst day and largest loss unchanged |
| tighten_post (all sessions, LOW) | rare, about nothing | Asia K15 LOW +2.1k history (8w -1.3k); London 0 (no acts); NY K15 row NOT AVAILABLE YET (K10: NY AM MEDIUM +20.2k vs WL05 alone +93.1k) |
| HC60 (KO-FIB) | K15 row NOT AVAILABLE YET (asked of EX-GATE) | |
| cap 15k | lots per book as in FIRST_NIGHT_K15.md (KO-RVWB 12 / 6, AS-PNF 16 / 8, KO-FIB 18 / 9, NY-NODE 8 / 4 ...) | |
OFF but scored and logged: tighten_pre, tighten_pre_025, cut_half (all sessions), LONDON_start_half; scale-in ADD sets and NY start_half are not built (held).
## FAIL LINES (K15, exact base; a night worse than these is a flag, not a verdict)
Asia night worse than -58.9k (base without clip and pair; the live night should be smaller); London worse than -22.6k; NY AM at or below -14.2k is a bad night, below -41.7k a new record; NY PM at or below -11.5k bad, below -41.0k a new record. Model lines: sidecar sets=22 and sha=35b78d90faae+73962ea5ac9b; a MODEL START line for every Asia entry with S1 present; ASIA_take lines far more frequent than about 1 a night; any ACT from an OFF set; 'missing=' non-zero on every row: see FIRST_NIGHT_MODEL_LINES.md (nine conditions).
## WHAT THE BOX POSTS DURING THE FIRST NIGHT
The daily log autopilot/MORNING_YYYYMMDD.md (mirror refreshed about every 3 minutes; MORNING.md is the read-only archive): status ticks every 30 minutes (agents' liveness, disk), EXGATE ROWS LANDED lines, relay and agent posts. The relay logs 'D8Asia MODELS ...', 'D8Asia MODEL START <book>: entry score ...' and 'D8Asia MODEL ACT <book> <set>: ...' lines; the live scores file holds every answer with its inputs. The daily 'model versus perfect manager' page follows from that file (MODEL_VS_PERFECT_DAILY_TEMPLATE.md). Weekly refit: WEEKLY_RETRAIN_RUNBOOK_v4.md. Candidates for the first weekly update: ny_v5, ny_v6 (HANDOVER_BUNDLES.md).
