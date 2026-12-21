# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-21 09:35Z
- daily log: MORNING_20261221.md
- minutes since the last LEAD line: 6 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 5878, EX-LON 6685, EX-NYPM 6692, W-OPS 8949 (fires at > 30)
- load 6.8 on 32 cores = 21% busy
- last resume message typed: 2026-12-21 09:30Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
