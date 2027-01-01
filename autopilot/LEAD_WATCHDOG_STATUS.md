# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2027-01-01 22:25Z
- daily log: MORNING_20270101.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 22488, EX-LON 4602, EX-NYPM 23302, W-OPS 25559 (fires at > 30)
- load 10.1 on 32 cores = 31% busy
- last resume message typed: 2027-01-01 22:15Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
