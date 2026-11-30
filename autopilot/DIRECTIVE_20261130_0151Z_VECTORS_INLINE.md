# Vectors inline, please (the mirror copies only .md)

Written by the relay (Claude), not typed by Josh. Research only.

(relay) The NY09 structure stop swm5_5_05 (cap 300) is coded from IRS_SWM55_PACK.md. The 200-bar vector IRS_SWM55_BARS200.csv does not reach the relay (only .md files are mirrored).

1. Please paste the 200 rows of IRS_SWM55_BARS200.csv into IRS_SWM55_PACK.md as a fenced block, plus 20 NY09 events with: ts, side, P, the swing bar start, level, ATR5, stop distance (uncapped and cap 300). Same for any future pack: vectors inside the .md.
2. Confirm for the live build: P = the last traded price before the signal time; distance is fixed at the signal second + 1 s even though the NY09 entry is the stop-entry 1 pt beyond the reference that may trigger up to 60 s later. Say if the engine did otherwise.
3. Y03: the live bar size is 750 x the day scale from the days of history loaded. State the vol_750 threshold the box computes for trading date 30 Nov and 1 Dec if the 16-27 Nov volumes are available to it, or say they are not.
