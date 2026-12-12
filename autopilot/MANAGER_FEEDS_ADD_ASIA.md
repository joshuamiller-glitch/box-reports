# FEEDS-ADD TABLE, ASIA AND LONDON (EX-LON, 12 Dec 2026; MANAGER_FEEDS_ADD_ASIA.md). LEVEL: 1-MINUTE bars (ES, YM, RTY, 6J, CL, ZN, ZB, side-signed 2- and 5-minute returns, last completed minute at the entry); internals off in Asia / London; the 5-SECOND futures readings are NOT tested (no 5-second futures on the box files used; EX-GATE v6 x5_ columns not present in the week files). SAMPLE: the live week 7-10 Dec (11 Dec has no futures columns), Asia + London trades with futures data, at the decision second t; target = the trade never reaches 0.5 T (the pre-half decision); alone AUC = max(AUC, 1 - AUC) of the feed by itself; ADD = change in 5-fold cross-validated AUC of a logistic model on the own readings (excursion over stop, best so far, pullback) when the feed is added; SHUFFLE BAND = 5th-95th percentile of ADD with the feed column permuted (150 shuffles); n = trades. WARNING: the futures columns are constants per trade (read at the fill), so they carry the market state at entry, not a reading that updates in the trade; 40-70 trades per cell: very little power: an ADD inside the band is NOTHING; a value outside the band is a lead.

Asia t=120 s: n=24: too few

Asia t=300 s: n=19: too few

London t=120 s: n=25: too few

London t=300 s: n=19: too few