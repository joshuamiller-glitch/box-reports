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

## NY PM (same method)
```
NYPM takerest        LOW     v4: 2026 16/6225  L3M 3/2390  last8 0/0 | refit: 2026 14/7100  L3M 3/2390  last8 0/0
NYPM takerest        MEDIUM  v4: 2026 31/19820  L3M 5/3275  last8 1/-300 | refit: 2026 26/15135  L3M 5/3275  last8 1/-300
NYPM tighten_post    LOW     v4: 2026 21/5570  L3M 3/-1830  last8 0/0 | refit: 2026 19/5520  L3M 3/-1830  last8 0/0
NYPM tighten_post    MEDIUM  v4: 2026 35/6820  L3M 5/-2370  last8 1/0 | refit: 2026 34/1455  L3M 6/-2130  last8 2/2430
NYPM tighten_pre_m50 LOW     v4: 2026 80/22886  L3M 20/2110  last8 10/-8140 | refit: 2026 82/7803  L3M 27/-2818  last8 13/-16413
NYPM tighten_pre_m50 MEDIUM  v4: 2026 160/4992  L3M 43/-3458  last8 17/-12605 | refit: 2026 168/6114  L3M 44/3182  last8 22/-15913
NYPM tighten_pre_m25 LOW     v4: 2026 60/-14047  L3M 20/-820  last8 11/-27040 | refit: 2026 74/-26777  L3M 24/-28430  last8 14/-31180
NYPM tighten_pre_m25 MEDIUM  v4: 2026 138/15248  L3M 38/-12740  last8 26/-20378 | refit: 2026 171/-128  L3M 43/-28330  last8 29/-32648
NYPM cut_half        LOW     v4: 2026 59/-8606  L3M 28/-14725  last8 13/-20140 | refit: 2026 78/9327  L3M 27/-7870  last8 20/-15345
NYPM cut_half        MEDIUM  v4: 2026 134/-14518  L3M 50/-24970  last8 31/-16605 | refit: 2026 175/26085  L3M 56/-7160  last8 36/-10975
```
Verdict NY PM: take at MEDIUM (shipped dial): refit 2026 +15.1k vs +19.8k (L3M and last8 equal): worse, keep v4 training span (2024-07 on). tighten_post LOW equal (+5.5k vs +5.6k): refit shipped. tighten_pre -0.5R and -0.25R LOW: refit worse: keep v4. cut_half LOW: refit better (+9.3k vs -8.6k): refit shipped (still LOW, reads nothing).
bundle_allsession_ny_v5 = refit: NYAM take/tighten_post/tighten_pre_025, NYPM tighten_post/cut_half; v4 span kept: NYPM take, NYAM tighten_pre/cut_half, NYPM tighten_pre/tighten_pre_025. Kept folders were rebuilt by the same script; the LightGBM member differs from the v4 file by thread nondeterminism (retrained), thresholds recomputed, folder verified. Dial defaults unchanged (NYAM_take LOW, NYPM_take MEDIUM, rest LOW).

Take note (EX-GATE verdict, 13 Dec ~03:05Z): WL05 on NODE and OFI plus take adds +0.3k to +2.5k on top of WL05 alone (small positive, harmless). NYAM_take stays LOW, NYPM_take MEDIUM. ny_v4 is the install; ny_v5 stays a candidate (relay re-proves).
