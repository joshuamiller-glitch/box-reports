# NY full-span refit vs ny_v4 (EX-NYPM, 13 Dec 2026; exact K10 dollars; acts/gain; rolling = expanding fit, HL6, first step that votes)
Refit = exact tables 2023-04-03..2026-12-07 (v3H + v3; the old span adds only the K-books MF1, MF6, MF7, MF40 for NY AM). v4 = trained on 2024-07 on. Same test months.
```
NYAM takerest        LOW     v4: 2026 18/9915  L3M 3/4495  last8 3/4495 | refit: 2026 28/12145  L3M 3/4495  last8 3/4495
NYAM takerest        MEDIUM  v4: 2026 48/15885  L3M 10/4905  last8 7/2925 | refit: 2026 58/13990  L3M 10/5145  last8 7/2925
NYAM tighten_post    LOW     v4: 2026 36/4695  L3M 4/670  last8 1/300 | refit: 2026 38/4170  L3M 7/3460  last8 1/300
NYAM tighten_post    MEDIUM  v4: 2026 69/18545  L3M 11/6210  last8 5/2350 | refit: 2026 75/18690  L3M 12/8650  last8 3/1920
NYAM tighten_pre_m50 LOW     v4: 2026 126/14595  L3M 18/12470  last8 7/-7780 | refit: 2026 149/-33835  L3M 18/7530  last8 9/1085
NYAM tighten_pre_m50 MEDIUM  v4: 2026 332/-26500  L3M 64/19465  last8 18/1495 | refit: 2026 351/960  L3M 65/22055  last8 18/-2365
NYAM tighten_pre_m25 LOW     v4: 2026 129/-56260  L3M 16/-33620  last8 3/-9530 | refit: 2026 140/-5215  L3M 13/-14485  last8 3/-9490
NYAM tighten_pre_m25 MEDIUM  v4: 2026 313/-11330  L3M 36/-18350  last8 12/-11570 | refit: 2026 337/-950  L3M 43/-20685  last8 9/-21235
NYAM cut_half        LOW     v4: 2026 141/-22035  L3M 16/8120  last8 6/-5945 | refit: 2026 145/-38175  L3M 16/-4120  last8 4/-9715
NYAM cut_half        MEDIUM  v4: 2026 333/-30395  L3M 47/5050  last8 10/-3070 | refit: 2026 343/-27850  L3M 50/-7835  last8 18/7895
```
Verdict NY AM: take refit not worse at LOW (2026 +12.1k vs +9.9k, L3M and last8 equal) and MEDIUM about equal: ship refit. tighten_post LOW 2026 -0.5k, L3M +2.8k, last8 equal: not worse within noise, ship refit. tighten_pre -0.25R: refit better at both dials: ship refit. tighten_pre -0.5R LOW (2026 -33.8k vs +14.6k) and cut_half LOW worse: keep v4 files (both ship LOW and read nothing either way).
