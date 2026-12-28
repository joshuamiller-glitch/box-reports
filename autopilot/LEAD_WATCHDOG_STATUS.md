# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-28 14:30Z
- daily log: MORNING_20261228.md
- minutes since the last LEAD line: 920 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 16253, EX-LON 2583, EX-NYPM 17067, W-OPS 19324 (fires at > 30)
- load 2.6 on 32 cores = 8% busy
- last resume message typed: 2026-12-28 14:20Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
