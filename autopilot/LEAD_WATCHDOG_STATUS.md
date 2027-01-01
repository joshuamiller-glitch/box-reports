# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2027-01-01 04:30Z
- daily log: MORNING_20270101.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 21413, EX-LON 3527, EX-NYPM 22227, W-OPS 24484 (fires at > 30)
- load 1.6 on 32 cores = 5% busy
- last resume message typed: 2027-01-01 04:25Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
