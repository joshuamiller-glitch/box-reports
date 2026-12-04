# EX_V106_NYPM (EX-NYPM, 4 Dec 2026, order 1015Z): NY PM pieces for the v104 joint table, and least-cost profit-protection keys on v102c

v102c rest = Asia R182 EXG + London SN1_LO + NY AM TL3_EXF_R437_NY_FIBcorr_TG; NPA10 on its plain bracket throughout; the NY PM sets are NY PM only (a key changes the NP session's own series; whole book = rest + NP series, sessions never overlap). Code code/nypm/v106_nypm.py. All sets landed 37 of 37 months.

## 1. NY PM session sets for the joint table (v102c rest = Asia R182 EXG + London SN1_LO + NY AM R437 FIBcorr; NPA10 plain throughout). Sessions never overlap: whole book = rest + NY PM series.
| BOND skip | NPA04 | NY PM set | months landed | whole book income | DD | ww | wd | NY PM session only: income / DD / ww / wd |
|---|---|---|---|---|---|---|---|---|
| on | off | TL3_EXF_R263_NP97F_NPA10_TG | 37 | +4308k | 27.8k | -19.2k | -23.6k | +830k / 41.4k / -23.1k / -22.3k |
| on | plain | TL3_EXN_NP100_ADD_NPA04x2_TG | 37 | +4358k | 26.8k | -18.2k | -22.6k | +880k / 40.3k / -22.8k / -15.4k |
| off | off | TL3_EXF_R390_LOO_NP_noBONDskip_TG | 37 | +4315k | 27.3k | -17.0k | -24.0k | +837k / 42.2k / -24.1k / -22.3k |
| off | plain | TL3_EXN_V105_c_TG | 37 | +4365k | 26.9k | -15.9k | -24.0k | +886k / 40.1k / -23.8k / -15.4k |


## D. Least-cost profit-protection key per book on v102c (NY PM only: the DD effects are the NP session own; whole book = v102c rest + the set). Cost = whole-book change vs the book plain / as built; profit forms = give-back (gA<arm>K<keep>), break-even lock (be), trail (tr), target extension + trail (ext)

### NPA10 x2: profit forms (plain = as built, no key) (reference TL3_EXF_R263_NP97F_NPA10_TG: +4308k / DD 27.82k / ww -19.20k / wd -23.6k)
| form | set | income | DD vs ref | ww vs ref | wd | held-out score, DD (vs ref) | luck (vs ref) |
|---|---|---|---|---|---|---|---|
| gA95K40 | K10_gA95K40_TG | +4311k (+0.1%) | +0.00k | +0.00k | -23.6k | 6/10, 10/10 | 0/30 |
| tr75k100 | K10_tr75k100_TG | +4309k (+0.0%) | +0.00k | +0.00k | -23.6k | 10/10, 10/10 | 0/30 |
| tr75k75 | K10_tr75k75_TG | +4308k (-0.0%) | +0.00k | +0.00k | -23.6k | 5/10, 10/10 | 0/30 |
| gA95K50 | K10_gA95K50_TG | +4308k (-0.0%) | +0.00k | +0.00k | -23.6k | 4/10, 10/10 | 4/30 |
| gA95K60 | K10_gA95K60_TG | +4306k (-0.1%) | +0.00k | +0.00k | -23.6k | 4/10, 10/10 | 4/30 |
| gA95K70 | K10_gA95K70_TG | +4305k (-0.1%) | +0.00k | +0.00k | -23.6k | 4/10, 10/10 | 14/30 |

### NPA04 x2: profit forms (reference = NPA04 plain on v102c) (reference TL3_EXN_NP100_ADD_NPA04x2_TG: +4358k / DD 26.79k / ww -18.18k / wd -22.6k)
| form | set | income | DD vs ref | ww vs ref | wd | held-out score, DD (vs ref) | luck (vs ref) |
|---|---|---|---|---|---|---|---|
| gA80K70 | KA4_gA80K70_TG | +4365k (+0.2%) | +0.00k | -0.40k | -22.6k | 4/10, 5/10 | 19/30 |
| gA80K60 | KA4_gA80K60_TG | +4365k (+0.2%) | +0.00k | -0.24k | -22.6k | 4/10, 8/10 | 18/30 |
| gA95K70 | KA4_gA95K70_TG | +4362k (+0.1%) | +0.00k | +0.00k | -22.6k | 9/10, 10/10 | 4/30 |
| gA95K40 | KA4_gA95K40_TG | +4362k (+0.1%) | +0.00k | +0.00k | -22.6k | 9/10, 10/10 | 0/30 |
| gA80K50 | KA4_gA80K50_TG | +4362k (+0.1%) | +0.00k | -0.27k | -22.6k | 3/10, 8/10 | 14/30 |
| gA95K60 | KA4_gA95K60_TG | +4362k (+0.1%) | +0.00k | +0.00k | -22.6k | 9/10, 10/10 | 4/30 |

### NPA02 x4: key variants (reference = as built: trail [0.5, 1.0 R] + cut-at [15 min, 0.75 R]); G* = give-back arm / keep, TR50_10 = trail only, C15_50 = cut only (reference TL3_EXF_R263_NP97F_NPA10_TG: +4308k / DD 27.82k / ww -19.20k / wd -23.6k)
| form | set | income | DD vs ref | ww vs ref | wd | held-out score, DD (vs ref) | luck (vs ref) |
|---|---|---|---|---|---|---|---|
| key G75_90C30 | NPA02V_key_G75_90C30_TG | +4314k (+0.1%) | -2.06k | -0.38k | -23.6k | 6/10, 8/10 | 30/30 |
| key G50_75 | NPA02V_key_G50_75_TG | +4301k (-0.2%) | -1.30k | +0.73k | -23.6k | 6/10, 9/10 | 27/30 |
| key G50_75C15 | NPA02V_key_G50_75C15_TG | +4300k (-0.2%) | -1.30k | +0.73k | -23.6k | 6/10, 9/10 | 27/30 |
| key G50_50 | NPA02V_key_G50_50_TG | +4302k (-0.1%) | -0.75k | +0.00k | -23.6k | 7/10, 9/10 | 28/30 |
| key TR50_10 | NPA02V_key_TR50_10_TG | +4307k (-0.0%) | +0.00k | +0.00k | -23.6k | 0/10, 10/10 | 0/30 |
| key C15_50 | NPA02V_key_C15_50_TG | +4320k (+0.3%) | +0.42k | -1.03k | -23.6k | 5/10, 4/10 | 7/30 |

## Least-cost profit protection per book (one key each, v102c; the NP session's own DD effect)
- NPA10 x2: the profit side is free: 37 of the 38 profit forms leave whole-book DD, ww and wd exactly as plain (27.82k / -19.20k / -23.6k); income within -0.1% to +0.1%. LEAST-COST KEY: trail armed at 75% of target, distance 1.0 R (tr75k100): +4,309k (+0.0%), DD +0.00k, ww +0.00k, held-out 10/10 and 10/10 vs plain; luck 0/30 means indistinguishable from plain (not a gain). Alternative give-back arm 95% keep 40% (gA95K40): +0.1% income. Verdict: NPA10 can carry tr75k100 at zero cost; no key improves DD (the relay-coded gA70K70 + cut15 R0.38 pair costs +0.53k DD, see EX_V105_DECISION.md).
- NPA04 x2: the profit side is free as well: LEAST-COST KEY give-back arm 95% keep 70% (gA95K70): +4,362k (+0.1%), DD +0.00k, ww +0.00k, wd unchanged, held-out 9/10 and 10/10, luck 4/30 (indistinguishable); the best-income forms gA80K70 / gA80K60 (+0.2% income) cost 0.24 to 0.40k of worst week (luck 18 to 19/30). The target-extension forms (ext15tr50 / 75) are in the key-pair row (EX_V105_DECISION.md: DD +0.1k, luck 9/30). Verdict: NPA04 plain with gA95K70 has no cost; no profit key makes NPA04 better.
- NPA02 x4: as built it already carries profit protection (trail armed 50%, distance 1.0 R) and a cut (15 min, 0.75 R). On v102c the give-back variants LOWER whole-book DD: G75_90C30 (give-back arm 75% keep 90% + cut 30 min 0.5 R): -2.06k DD, ww -0.38k, income +0.1%, held-out 6/10 and 8/10, luck 30/30; G50_75: -1.30k DD, +0.73k ww, income -0.2%, held-out 6/10 and 9/10, luck 27/30; G50_50: -0.75k DD, 0.0k ww, -0.1% income, 7/10 and 9/10, luck 28/30; trail-only (TR50_10) = identical to the as-built DD (cost 0, income -0.0%). So the least-cost key is the as-built trail (TR50_10, cost 0); the give-back forms are candidates with a negative cost (DD gain) that have NOT yet been screened for single-day carry: EX-NYPM would run that screen next (the gain could sit on the 2026-06-09 halt day).
- Note on luck: for the NPA10 and NPA04 rows luck 0 to 4/30 means the delta series is too small to distinguish from the date-shifted placebo: the key is cost-free, not an improvement.
