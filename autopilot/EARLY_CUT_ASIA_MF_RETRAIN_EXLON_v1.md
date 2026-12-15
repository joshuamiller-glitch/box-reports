# Asia early-cut (stop-300 member) retrained with momentum / first-passage inputs: EX-LON v1

Question: does adding EX-GATE's momentum (G2,G3,G4,G6) and first-passage (fp_, r1_, r2_, r3_) inputs to the Asia stop-300 member (trees + logistic) beat the current member? Same two walk-forward splits, same matched act rate (first fire per trade 0.158), K=5, right = cut_right. Rule: replace only if better on both splits.

| Variant | s1 right | s1 fires/100 | s1 median s | s2 right | s2 fires/100 | s2 median s |
|---|---|---|---|---|---|---|
| live set | 0.766 | 12.9 | 1101 | 0.815 | 11.6 | 457 |
| current stop-300 (fixed) | 0.876 | 12.0 | 292 | 0.920 | 10.8 | 251 |
| + momentum (fixed) | 0.854 | 13.2 | 366 | 0.878 | 10.5 | 187 |
| + first-passage (fixed) | 0.862 | 12.3 | 321 | 0.922 | 11.0 | 297 |
| + both (fixed) | 0.877 | 12.1 | 343 | 0.878 | 10.5 | 191 |
| + both (half-life) | 0.850 | 12.9 | 369 | 0.957 | 10.1 | 66 |
| + first-passage (half-life) | 0.838 | 12.9 | 386 | 0.938 | 10.3 | 60 |

Test trades: s1 1,817, s2 465 (s2 has 47-51 fires per variant, so differences of a few points are within noise).

Verdict: no replacement. Nothing beats the current member on both splits: on s1 the best new variant (0.877) equals it (0.876); on s2 only the half-life variants gain, with median fire seconds of 60-66 that need explaining before they can be trusted, and they lose on s1. Variants tried: 8 plus state-only reference. Mirror pack AS_cut3_h300s stays as built.
Files: serverC /mnt/l2/l2vast/_work_exlon/EARLYCUTMF_AS_cut3_{s1,s2}.json
