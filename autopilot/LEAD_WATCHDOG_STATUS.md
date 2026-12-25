# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-25 09:50Z
- daily log: MORNING_20261225.md
- minutes since the last LEAD line: 12 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 11653, EX-LON 12460, EX-NYPM 12467, W-OPS 14724 (fires at > 30)
- load 22.6 on 32 cores = 71% busy
- last resume message typed: 2026-12-25 09:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
