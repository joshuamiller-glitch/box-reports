# EX_NYPM_KEYS: keys on give-back for the NY PM trio NPB05 / NPB01 / NPA04 (EX-NYPM 2 Dec 2026; exact engine, 1 lot, 42 months, Nov 2025 zeroed, p484, stored range rule; IN-SAMPLE; LS manager sess NP; research only)

Reference REF = the cell with an inert LS manager (fixed bracket). NOTE: REF is not the same row as TL3_HF_<cell>: the manager template carries the Asia one-re-entry rule (mxre one_new_extreme, start 18:00), so REF trades more than the bare cell (NPB05 REF +92k / DD 19.9k against bare +68k / 12.4k). Keys are judged against REF, not against the bare cell. Ranking (Josh 1752Z): max DD, worst week, profit given back (exact MFE best_px), L6M DD, income last. PASS = DD, worst week and give-back all better than REF and income >= 80% of REF. WF = 14-day windows 2024-04..2026-10, better / equal / worse share on DD then worst week; WEAK if better < 58%.

## Answer
* NO key passes with a usable walk-forward on any of the three cells. Only four settings pass the DD / worst week / give-back / income test at all and all four are WEAK (better share 0-14%): NPB05 TR50/1.0 trail (DD 19.9k -> 17.8k, worst week -14.4k -> -11.0k, give-back 400k -> 384k, income -13%, WF 14/76/10) and CUTAT 15/-0.50 (DD 19.9k -> 18.5k, income +3%, WF 11/86/3); NPB01 and NPA04 CUTAT 15/-0.50 (DD 9.7k -> 9.4k and 8.5k -> 7.9k, income -3% / +2%, WF 0/98/2 and 1/96/3). The loss cut touches few trades (86-98% of windows equal): it costs nothing and does little.
* The late-arming give-back keys (W_G 75/30, 85/30, G75/30 + TR50) cut give-back by 45-60% and DD by 30% on NPB01 (DD 9.7k -> 6.9k, give-back 195k -> 90k) but cost 83% of the income (+29k -> +5k): they fail the income rule. W_G 75/40 and 85/40 cost 70-75% on NPB05 and 40-65% on NPB01 / NPA04. No-target forms (NT) cost income equally.
* Recommendation: ship all three with NO profit key (fixed bracket as tested), optional CUTAT 15/-0.50 as a no-cost loss cut on NPB05 only. Say plainly what a key costs: DD -10% to -30% for income -45% to -85%.


**NPB05 (target distance 60 pts, stop 120)** reference = REF (inert manager = fixed bracket). ranked by DD, worst week, give-back $, L6M DD (rank sum), income last
| setting | rank sum | give-back total | % >=50% target then LOSS (n) | ALL net / DD / ww | L6M net / DD | L3M net / DD | WF better / equal / worse % | verdict |
|---|---|---|---|---|---|---|---|---|
| PW_G75_40 | 13 | $215k | 0% (142) | +28k / 15.9k / -8.5k | +9k / 4.2k | +9k / 3.3k | 40/27/33 | - |
| PNT_W_G75_50 | 15 | $267k | 0% (318) | +38k / 16.4k / -9.3k | +11k / 3.8k | +7k / 3.3k | 35/24/41 | - |
| PW_G85_40 | 17 | $195k | 0% (85) | +25k / 16.6k / -9.9k | +9k / 4.2k | +10k / 3.6k | 41/22/37 | - |
| PNT_W_G75_30 | 20 | $188k | 0% (51) | +10k / 17.5k / -9.2k | +8k / 4.4k | +7k / 2.1k | 41/21/38 | - |
| PG75_30_TR50 | 23 | $185k | 0% (51) | +8k / 18.4k / -10.4k | +7k / 4.4k | +7k / 2.1k | 41/21/38 | - |
| PW_G75_50 | 25 | $258k | 0% (320) | +35k / 16.7k / -11.5k | +10k / 3.8k | +7k / 3.3k | 35/24/41 | - |
| PNT_W_G85_50 | 25 | $239k | 0% (319) | +33k / 18.8k / -10.1k | +9k / 3.8k | +6k / 3.4k | 33/22/44 | - |
| PW_G67_50 | 28 | $274k | 0% (327) | +42k / 16.0k / -11.6k | +12k / 4.0k | +7k / 3.4k | 33/25/41 | - |
| PW_G75_30 | 28 | $185k | 0% (51) | +8k / 18.4k / -10.4k | +7k / 4.4k | +7k / 2.1k | 41/21/38 | - |
| PW_G85_50 | 30 | $235k | 0% (317) | +32k / 18.9k / -10.8k | +9k / 3.8k | +6k / 3.4k | 33/22/44 | - |
| PNT_TR50_1 | 31 | $576k | 35% (295) | +60k / 13.5k / -6.3k | +11k / 5.9k | +9k / 5.9k | 30/27/43 | - |
| PW_G85_30 | 36 | $170k | 0% (15) | +4k / 19.6k / -11.8k | +7k / 4.4k | +7k / 2.1k | 41/21/38 | - |
| PTR50_1 | 43 | $384k | 19% (384) | +80k / 17.8k / -11.0k | +19k / 6.4k | +12k / 4.2k | 14/76/10 | PASS WEAK |
| PTR30_1 | 47 | $386k | 19% (377) | +71k / 18.9k / -10.8k | +15k / 6.4k | +12k / 4.5k | 19/65/16 | - |
| LCUT15_50 | 54 | $394k | 16% (401) | +95k / 18.5k / -13.6k | +22k / 7.1k | +14k / 4.1k | 11/86/3 | PASS WEAK |
| LSTK30_25 | 60 | $379k | 17% (343) | +57k / 23.6k / -14.4k | +17k / 5.7k | +12k / 4.1k | 25/49/25 | - |
| REF | 63 | $400k | 16% (404) | +92k / 19.9k / -14.4k | +20k / 7.1k | +13k / 4.1k | -/-/- | REFERENCE |
| LCUT15_75 | 66 | $400k | 16% (403) | +91k / 19.4k / -14.4k | +21k / 7.1k | +14k / 4.1k | 2/97/2 | - |
| LCUT30_50 | 66 | $400k | 16% (402) | +90k / 19.2k / -14.4k | +16k / 7.1k | +9k / 4.1k | 8/89/3 | - |
| LCUT30_75 | 70 | $399k | 16% (404) | +93k / 19.9k / -14.4k | +20k / 7.1k | +13k / 4.1k | 0/100/0 | PASS WEAK |

**NPB01 (target distance 25 pts, stop 25)** reference = REF (inert manager = fixed bracket). ranked by DD, worst week, give-back $, L6M DD (rank sum), income last
| setting | rank sum | give-back total | % >=50% target then LOSS (n) | ALL net / DD / ww | L6M net / DD | L3M net / DD | WF better / equal / worse % | verdict |
|---|---|---|---|---|---|---|---|---|
| PG75_30_TR50 | 4 | $90k | 2% (63) | +5k / 6.9k / -1.8k | +3k / 0.9k | +1k / 0.5k | 38/38/24 | - |
| PNT_W_G75_30 | 7 | $90k | 2% (64) | +5k / 6.9k / -1.8k | +3k / 0.9k | +1k / 0.5k | 38/38/24 | - |
| PW_G75_30 | 10 | $90k | 2% (63) | +5k / 6.9k / -1.8k | +3k / 0.9k | +1k / 0.5k | 38/38/24 | - |
| PW_G85_30 | 10 | $84k | 4% (25) | +1k / 8.0k / -1.7k | +3k / 0.9k | +1k / 0.5k | 39/35/26 | - |
| PW_G75_40 | 29 | $113k | 1% (185) | +9k / 6.6k / -2.3k | +4k / 1.7k | +0k / 1.7k | 32/41/27 | - |
| PW_G85_40 | 30 | $104k | 1% (112) | +7k / 7.1k / -2.3k | +3k / 1.6k | +0k / 1.6k | 33/39/27 | - |
| LCUT15_50 | 39 | $194k | 23% (443) | +28k / 9.4k / -3.0k | +9k / 1.5k | +2k / 1.5k | 0/98/2 | PASS WEAK |
| PTR30_1 | 39 | $177k | 34% (397) | +21k / 10.6k / -2.6k | +9k / 1.2k | +2k / 1.0k | 18/67/15 | - |
| PW_G67_50 | 43 | $140k | 0% (407) | +14k / 8.4k / -3.0k | +6k / 1.4k | +1k / 1.4k | 32/50/18 | - |
| PNT_W_G75_50 | 43 | $135k | 0% (401) | +12k / 7.5k / -3.0k | +4k / 1.6k | +0k / 1.6k | 29/52/20 | - |
| REF | 45 | $195k | 22% (446) | +29k / 9.7k / -3.0k | +9k / 1.5k | +2k / 1.5k | -/-/- | REFERENCE |
| LCUT15_75 | 46 | $194k | 22% (446) | +30k / 9.6k / -3.0k | +9k / 1.5k | +2k / 1.5k | 0/100/0 | PASS WEAK |
| PW_G75_50 | 46 | $132k | 0% (404) | +12k / 7.5k / -3.0k | +5k / 1.6k | +0k / 1.6k | 27/53/20 | - |
| PNT_W_G85_50 | 46 | $123k | 0% (401) | +10k / 8.1k / -3.0k | +4k / 1.6k | +0k / 1.6k | 23/56/21 | - |
| LCUT30_50 | 51 | $196k | 23% (444) | +27k / 9.5k / -3.0k | +9k / 1.5k | +2k / 1.5k | 0/98/2 | - |
| PW_G85_50 | 51 | $122k | 0% (401) | +10k / 8.1k / -3.0k | +4k / 1.6k | +0k / 1.6k | 23/56/21 | - |
| PNT_TR50_1 | 54 | $282k | 34% (402) | +26k / 10.0k / -3.0k | +12k / 1.4k | +7k / 1.2k | 24/55/21 | - |
| LCUT30_75 | 55 | $196k | 23% (445) | +28k / 9.7k / -3.0k | +9k / 1.5k | +2k / 1.5k | 0/98/2 | - |
| PTR50_1 | 55 | $183k | 33% (424) | +23k / 11.2k / -3.0k | +10k / 1.5k | +1k / 1.5k | 17/67/17 | - |
| LSTK30_25 | 57 | $195k | 23% (443) | +28k / 10.0k / -3.0k | +9k / 1.5k | +2k / 1.5k | 0/98/2 | - |

**NPA04 (target distance 25 pts, stop 25)** reference = REF (inert manager = fixed bracket). ranked by DD, worst week, give-back $, L6M DD (rank sum), income last
| setting | rank sum | give-back total | % >=50% target then LOSS (n) | ALL net / DD / ww | L6M net / DD | L3M net / DD | WF better / equal / worse % | verdict |
|---|---|---|---|---|---|---|---|---|
| PG75_30_TR50 | 22 | $164k | 2% (108) | +5k / 5.9k / -2.3k | +1k / 2.9k | +2k / 1.9k | 37/34/28 | - |
| PW_G85_40 | 25 | $187k | 2% (192) | +12k / 5.4k / -2.8k | +1k / 2.5k | +1k / 2.5k | 31/40/28 | - |
| PNT_W_G75_30 | 25 | $165k | 2% (108) | +5k / 5.7k / -2.3k | +1k / 2.9k | +2k / 1.9k | 37/34/28 | - |
| PW_G75_40 | 28 | $203k | 1% (329) | +17k / 5.4k / -2.7k | +2k / 2.6k | +1k / 2.6k | 30/40/30 | - |
| PW_G75_30 | 28 | $164k | 2% (108) | +5k / 5.9k / -2.3k | +1k / 2.9k | +2k / 1.9k | 37/34/28 | - |
| PW_G67_50 | 31 | $249k | 0% (723) | +27k / 4.9k / -2.7k | +5k / 2.6k | +2k / 2.6k | 22/46/31 | - |
| PTR30_1 | 34 | $325k | 31% (711) | +29k / 5.9k / -1.9k | +6k / 3.2k | +4k / 2.4k | 19/58/22 | - |
| PW_G85_30 | 34 | $153k | 6% (35) | +1k / 7.6k / -2.4k | -0k / 3.3k | +1k / 2.3k | 37/33/30 | - |
| LCUT15_50 | 37 | $355k | 23% (818) | +49k / 7.9k / -2.4k | +13k / 2.5k | +6k / 2.3k | 1/96/3 | PASS WEAK |
| LCUT30_50 | 40 | $357k | 22% (819) | +49k / 8.7k / -2.3k | +12k / 2.7k | +6k / 2.4k | 0/100/0 | - |
| PTR50_1 | 40 | $335k | 32% (771) | +38k / 6.2k / -2.1k | +7k / 3.4k | +2k / 3.4k | 16/63/21 | - |
| PNT_W_G85_50 | 41 | $222k | 0% (715) | +19k / 5.5k / -2.6k | +4k / 3.5k | +1k / 3.5k | 24/42/34 | - |
| REF | 43 | $358k | 22% (820) | +48k / 8.5k / -2.4k | +12k / 2.7k | +5k / 2.5k | -/-/- | REFERENCE |
| PW_G75_50 | 43 | $237k | 0% (719) | +23k / 5.6k / -2.6k | +4k / 3.3k | +2k / 3.3k | 21/45/34 | - |
| PW_G85_50 | 43 | $221k | 0% (716) | +20k / 5.5k / -2.6k | +4k / 3.5k | +2k / 3.5k | 24/43/33 | - |
| PNT_TR50_1 | 44 | $479k | 32% (731) | +33k / 4.9k / -2.4k | +3k / 4.9k | +1k / 4.3k | 24/45/31 | - |
| LCUT15_75 | 46 | $358k | 22% (819) | +48k / 8.5k / -2.4k | +12k / 2.7k | +5k / 2.5k | 0/100/0 | - |
| PNT_W_G75_50 | 47 | $244k | 0% (715) | +23k / 5.6k / -2.6k | +4k / 3.4k | +2k / 3.4k | 21/45/34 | - |
| LSTK30_25 | 54 | $358k | 22% (818) | +47k / 8.5k / -2.4k | +12k / 2.7k | +5k / 2.5k | 0/100/0 | - |
| LCUT30_75 | 55 | $359k | 22% (819) | +46k / 9.2k / -2.4k | +12k / 2.7k | +5k / 2.5k | 0/100/0 | - |
Caveats: in-sample; the walk-forward shares are on the same 42 months; no key was fitted on a held-out split here; REF includes the re-entry rule.
