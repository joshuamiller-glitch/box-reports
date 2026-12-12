# EX-LON MECHANICAL RUNNER BARS, ASIA AND LONDON (chain; EX-GATE LEGS_v1 runner exit price IMPLIED; capped live lots, runner lots = capped lots x runner share, whole lots min 1; 32 weeks (12 recent shown separately); my simulator)

## Asia: runner trades 1007 (12 recent: 485)
TAKE THE REST NOW at the first row after the half: 32 weeks +30010 (positive weeks 18 of 32); 12 recent weeks +9553
TIGHTEN THE RUNNER STOP TO ENTRY at the first row after the half (the runner is out at entry less a tick if the path returns to entry before the live exit): 32 weeks +18312 (positive weeks 17 of 32); 12 recent +33863; trades whose path returns to entry: 182 of 1007 (18%)
  of the 182 trades that return to entry: runner exit (implied) BELOW entry on 125 (the engine already lost the runner: the rule saves +175402), at or ABOVE entry on 57 (the path dipped to entry and the engine runner recovered: the rule cuts it: -157090)
  by book (tighten, 32 weeks): AS-FADE +9264 (n 341, returned 76); AS-PNF +9744 (n 171, returned 49); AS-RSI +0 (n 86, returned 0); KO-FADE +0 (n 41, returned 0); KO-FIB +0 (n 80, returned 0); KO-RVWB -696 (n 237, returned 57); KO-V3B16 +0 (n 51, returned 0)
  by book (take now, 32 weeks): AS-FADE -3690; AS-PNF +12372; AS-RSI +1608; KO-FADE -20812; KO-FIB +5132; KO-RVWB +44012; KO-V3B16 -8612

## London: runner trades 495 (12 recent: 187)
TAKE THE REST NOW at the first row after the half: 32 weeks -8216 (positive weeks 14 of 32); 12 recent weeks -4828
TIGHTEN THE RUNNER STOP TO ENTRY at the first row after the half (the runner is out at entry less a tick if the path returns to entry before the live exit): 32 weeks +1154 (positive weeks 18 of 32); 12 recent +7909; trades whose path returns to entry: 121 of 495 (24%)
  of the 121 trades that return to entry: runner exit (implied) BELOW entry on 61 (the engine already lost the runner: the rule saves +101270), at or ABOVE entry on 60 (the path dipped to entry and the engine runner recovered: the rule cuts it: -100116)
  by book (tighten, 32 weeks): LO-BOND -18729 (n 219, returned 40); LO-CRUDE -2535 (n 163, returned 51); kolnb09 +22418 (n 113, returned 30)
  by book (take now, 32 weeks): LO-BOND -31595; LO-CRUDE +10590; kolnb09 +12789

RECONCILIATION: my earlier line 'stop to entry after the partial changes nothing' was measured AFTER 0.75 T (and after the first partial at lower levels in the old table): once the path has reached 0.75 T the engine's locks already exit at entry or better, so the path never returns to entry before the live exit; the mechanical bar here acts at the first row after the HALF at 0.5 T, a lower level where the engine's locks are not yet in place on part of the trades. W-OPS's Asia -44.4k for tighten-to-entry versus my number here: see the decomposition above (the part that is a dip-and-recover cut is the cost; the saved part is where the implied runner exit is below entry).