# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-28 04:05Z
- daily log: MORNING_20261228.md
- minutes since the last LEAD line: 295 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 15628, EX-LON 1958, EX-NYPM 16442, W-OPS 18699 (fires at > 30)
- load 13.1 on 32 cores = 41% busy
- last resume message typed: 2026-12-28 03:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
