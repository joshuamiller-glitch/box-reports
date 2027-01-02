# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2027-01-02 11:05Z
- daily log: MORNING_20270102.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 23248, EX-LON 5362, EX-NYPM 24062, W-OPS 26319 (fires at > 30)
- load 26.3 on 32 cores = 82% busy
- last resume message typed: 2027-01-02 11:00Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
