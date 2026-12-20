# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-20 12:15Z
- daily log: MORNING_20261220.md
- minutes since the last LEAD line: 15 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 4598, EX-LON 5405, EX-NYPM 5412, W-OPS 7669 (fires at > 30)
- load 3.0 on 32 cores = 9% busy
- last resume message typed: 2026-12-20 12:15Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
