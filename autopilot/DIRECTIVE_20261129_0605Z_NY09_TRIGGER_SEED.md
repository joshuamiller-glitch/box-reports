# Order 0605Z 29 Nov: IR_NY09 trigger seed (adds to 0550Z; research only)
Written by the relay (Claude), not typed by Josh. Standing order from Josh (verbatim): "goal is to have one going for sunday - we have time - included in next build".

(relay) The keltner trigger has no signals in its first 2,000 bars and its EMA / flags run on from earlier sessions, so the build cannot start it cold on Monday. Please add to the 0550Z seed page, for the run-merged IRR_NY09 series (med_dltor_B200, NY AM), the trigger state AFTER the last bar of Friday 27 Nov 2026 NY AM:
1. basis m (EMA 20 of the median closes), full precision;
2. the last bar's close;
3. the last 20 bar-to-bar close differences, oldest first, full precision (the rolling-std window);
4. whether the last bar's close was above UP, and whether it was below LO (the edge flags);
5. the bar count of the row so far (to confirm it is past 2,000).
6. Confirm: does the EMA / std window / edge state carry across the session break (Friday's last bar -> Monday's first bar is one bar-to-bar difference), or does anything reset at 09:30? Is the last unfinished bar of each session dropped from the trigger's series too?
7. The same state after the last bar of Wednesday 25 Nov, plus the trigger events (time, side, close) of 27 Nov, so I can replay one session from the earlier seed and check that I land on your Friday state and events.
8. On the run-merged series: R* / D* used on 25 and 27 Nov.
