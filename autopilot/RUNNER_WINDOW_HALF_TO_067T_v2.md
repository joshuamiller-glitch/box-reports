# EX-LON THE 0.5 T -> 0.67 T WINDOW v2 (the first version looked for exc <= -0.5 R in the 1-second rows and found none because the rows end before the stop fill: the stop is identified by the runner exit price instead) (engine lock timeline of EX-GATE: after the half the stop sits at -0.5 R on AS-FADE, KO-RVWB, AS-PNF, LO-BOND, kolnb09; break-even only at 0.67 T); 32 weeks; chain; EX-GATE LEGS_v1 + v6 label rows (second resolution)

## AS-FADE: 341 runner trades; reach 0.67 T after the half: 278 (82%); runner exit at about the -0.5 R stop (runner points per lot <= -0.4 stop) and never reached 0.67 T (i.e. stopped INSIDE the window): 44 (13%); return to entry (exc <= 0) before 0.67 T: 76; window length (half -> 0.67 T) for those that get there, seconds 10/25/50/75/90: [5.0, 16.0, 74.0, 333.0, 1092.0]
   runner points per lot (implied) when stopped inside the window: median -22.2; when it reaches 0.67 T: median 41.0

## KO-RVWB: 237 runner trades; reach 0.67 T after the half: 186 (78%); runner exit at about the -0.5 R stop (runner points per lot <= -0.4 stop) and never reached 0.67 T (i.e. stopped INSIDE the window): 20 (8%); return to entry (exc <= 0) before 0.67 T: 57; window length (half -> 0.67 T) for those that get there, seconds 10/25/50/75/90: [12.0, 41.0, 152.0, 435.0, 1211.0]
   runner points per lot (implied) when stopped inside the window: median -28.0; when it reaches 0.67 T: median 57.6

## AS-PNF: 171 runner trades; reach 0.67 T after the half: 129 (75%); runner exit at about the -0.5 R stop (runner points per lot <= -0.4 stop) and never reached 0.67 T (i.e. stopped INSIDE the window): 14 (8%); return to entry (exc <= 0) before 0.67 T: 49; window length (half -> 0.67 T) for those that get there, seconds 10/25/50/75/90: [3.0, 18.0, 93.0, 370.0, 1261.0]
   runner points per lot (implied) when stopped inside the window: median -19.4; when it reaches 0.67 T: median 22.6

## LO-BOND: 219 runner trades; reach 0.67 T after the half: 185 (84%); runner exit at about the -0.5 R stop (runner points per lot <= -0.4 stop) and never reached 0.67 T (i.e. stopped INSIDE the window): 0 (0%); return to entry (exc <= 0) before 0.67 T: 40; window length (half -> 0.67 T) for those that get there, seconds 10/25/50/75/90: [25.0, 52.0, 167.0, 484.0, 1328.0]
   runner points per lot (implied) when stopped inside the window: median nan; when it reaches 0.67 T: median 56.2

## kolnb09: 113 runner trades; reach 0.67 T after the half: 90 (80%); runner exit at about the -0.5 R stop (runner points per lot <= -0.4 stop) and never reached 0.67 T (i.e. stopped INSIDE the window): 19 (17%); return to entry (exc <= 0) before 0.67 T: 30; window length (half -> 0.67 T) for those that get there, seconds 10/25/50/75/90: [9.0, 31.0, 78.0, 218.0, 830.0]
   runner points per lot (implied) when stopped inside the window: median -29.2; when it reaches 0.67 T: median 32.1