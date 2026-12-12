# JOINT SIGN PROBABILITY AND THE OTHER BOOTSTRAPS (EX-NYPM, 12 Dec 2026; DESCRIPTION; bootstrap of exact series; no model; the probability is that a FRESH sample of the same size drawn from the same weekly / nightly series has a positive sum: it assumes the future looks like the sampled weeks)

## KO-FIB HC60 (EX-GATE FQ overlay rows v3): per-week values are NOT in the file, only counts over 32 weeks: 18 weeks better, 3 worse, 11 same (+17.75k); sign test on the 21 changed weeks: P(18 or more better of 21 | fair coin) = 0.0007 (one-sided); windows history +7.3k, 13 weeks +2.3k, 6 weeks +4.9k, 32 weeks +17.8k, all positive; a magnitude interval cannot be bootstrapped without weekly values (ask EX-GATE for the weekly KO-FIB HC60 deltas).

## THE CAP: weekly income vs uncapped is not in any exact file (the ladder rows are windows): SKIPPED.

## PAIR ON THE SUNDAY BASE (KC10 = cap 10k + the live clip, EXGATE_PAIR60KC10_pernight_v1.csv, 69 nights): observed +27515; 90% interval -46141 to +108480; P(sum > 0) 0.71; nights positive 21 of 69; best night share 87%. The PLAIN K10 file (69 nights): observed +46490, interval -39644 to +144207, P 0.79.

## JOINT: P(NODE WL05 > 0 AND OFI WL05 > 0 AND PAIR > 0) in a fresh sample
- NODE alone 0.971, OFI alone 0.991 (same-week resampling, block 4); both together (the same weeks resampled jointly) 0.962 vs product 0.962 (weekly correlation NODE-OFI -0.01).
- PAIR alone: plain K10 0.79; KC10 (with the clip) 0.71.
- JOINT (NODE and OFI jointly, pair independent): with the plain-K10 pair 0.76; with the KC10 pair 0.68; product of the three marginals 0.76 / 0.68.

READ: the NODE and OFI signs are well established inside the sampled weeks (0.97 / 0.99, joint 0.96); the pair is the weak link (P 0.71-0.79 per the nights), so the probability that all three hold in a fresh sample is about 68-76 percent; the intervals describe week-to-week variation only; they do not include regime change, the +/-10k sizing noise of the exact rows, or a live build that differs from the engine (build-age facts).