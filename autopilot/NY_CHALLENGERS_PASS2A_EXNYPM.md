# NY challengers pass 2a: per-book and per-regime models before the half (EX-NYPM, 13 Dec 2026). Same scoring as pass 1 (exact K10, rolling 2026, dial LOW 5% / MEDIUM 10% of the group's training scores). book = one model per book; regime = one model per tercile of the 60 s range (N12_rng60R). kinds: stopclf = boosted classifier on "ends in a full stop", knn = 60 look-alikes.

| session | action | kind | LOW gain (months+) | last8 | MEDIUM gain (months+) | last8 |
|---|---|---|---|---|---|---|
| NYAM | tighten_pre_m50 | stopclf_book | -78295 (4/11) | 46/-2725 | -129250 (3/11) | 74/-1795 |
| NYAM | tighten_pre_m50 | knn_book | 16465 (7/11) | 25/-12275 | 1455 (6/11) | 51/-17020 |
| NYAM | tighten_pre_m50 | stopclf_regime | -41405 (4/11) | 34/21010 | -101820 (3/11) | 52/16450 |
| NYAM | tighten_pre_m50 | knn_regime | -20670 (8/11) | 16/3350 | -35425 (6/11) | 38/-8835 |
| NYAM | tighten_pre_m25 | stopclf_book | -68370 (6/11) | 41/11475 | -125375 (3/11) | 69/3030 |
| NYAM | tighten_pre_m25 | knn_book | -23710 (5/11) | 19/16275 | -74150 (3/11) | 32/14425 |
| NYAM | tighten_pre_m25 | stopclf_regime | -54610 (3/11) | 32/19090 | -191750 (1/11) | 45/26090 |
| NYAM | tighten_pre_m25 | knn_regime | -29885 (4/11) | 14/20675 | -58580 (5/11) | 31/19655 |
| NYAM | cut_half | stopclf_book | -37715 (5/11) | 44/-580 | -64345 (3/11) | 75/2520 |
| NYAM | cut_half | knn_book | -35205 (4/11) | 22/-1395 | -32875 (3/11) | 45/-6185 |
| NYAM | cut_half | stopclf_regime | -27600 (4/11) | 31/2675 | -77770 (2/11) | 47/8490 |
| NYAM | cut_half | knn_regime | -7350 (4/11) | 15/8470 | 2925 (5/11) | 38/5365 |
| NYPM | tighten_pre_m50 | stopclf_book | 13128 (7/11) | 24/-21175 | 6755 (6/11) | 44/-30403 |
| NYPM | tighten_pre_m50 | knn_book | -14915 (6/11) | 14/-14195 | -20643 (6/11) | 23/-19060 |
| NYPM | tighten_pre_m50 | stopclf_regime | 12362 (8/11) | 21/-10503 | -13803 (5/11) | 33/-10613 |
| NYPM | tighten_pre_m50 | knn_regime | -12991 (4/11) | 17/-2988 | -22477 (6/11) | 25/-3963 |
| NYPM | tighten_pre_m25 | stopclf_book | 31826 (8/11) | 24/-17925 | 30874 (7/11) | 43/-33853 |
| NYPM | tighten_pre_m25 | knn_book | 10459 (6/11) | 22/-45665 | -29065 (6/11) | 33/-61845 |
| NYPM | tighten_pre_m25 | stopclf_regime | -20931 (4/11) | 18/-6828 | 1232 (6/11) | 34/-2868 |
| NYPM | tighten_pre_m25 | knn_regime | -5379 (5/11) | 14/-10585 | -10618 (6/11) | 30/-115 |
| NYPM | cut_half | stopclf_book | 18334 (8/11) | 25/-12995 | 4348 (7/11) | 42/-13977 |
| NYPM | cut_half | knn_book | -2724 (6/11) | 17/-15145 | 1301 (5/11) | 42/-40600 |
| NYPM | cut_half | stopclf_regime | 6226 (5/11) | 19/-6592 | -5030 (5/11) | 31/-3502 |
| NYPM | cut_half | knn_regime | 6592 (5/11) | 14/-10140 | -29511 (5/11) | 25/-13370 |
