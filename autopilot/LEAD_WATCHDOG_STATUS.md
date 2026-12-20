# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-20 06:30Z
- daily log: MORNING_20261220.md
- minutes since the last LEAD line: 15 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 4253, EX-LON 5060, EX-NYPM 5067, W-OPS 7324 (fires at > 30)
- load 21.0 on 32 cores = 66% busy
- last resume message typed: 2026-12-20 06:30Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
