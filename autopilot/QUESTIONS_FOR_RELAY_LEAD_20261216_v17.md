# Questions for the relay, lead, 16 Dec ~14:40Z (v17; research only; no answer needed from Josh unless marked)
Fixed trade manager (part 9) wording needed so the engine can port it:
1. Rule 3 (half-stop floor after a third of the target): is the new stop measured from ENTRY (entry -/+ 0.5 x stop distance), from the BEST price, or from the current stop? EX-LON's reading "-0.5 R from entry" made AS-PNF exits 444-674 s early on the 3 long Takes.
2. Time rules: the "never worked" threshold (how much best excursion counts as worked), and whether "under water after 2 x pace" means continuous time or total time.
3. Rule 5b momentum fade: definition of a "finished bar" (1-min? range?) and of "progress" (close-to-close in the trade's favour?).
4. Rule 8 checklist: definition of each of the 8 reads (levels, stalled, session trending against, not enough session left).
5. Is the partial at 0.5 of the target rounded per book on the first fill size only (lots after the lot chain), and what happens on 1-lot trades (no partial?).
Lead finding for the relay: the lab manager already has rules 1, 2, 3 (own reading), 4 and 6 by other names for the older books (MANAGER_LAB_vs_LIVE_EXNYPM_v1, ASIA_MANAGER_PORT_EXLON_v1); the AS-PNF long Takes are reproduced without any manager.
