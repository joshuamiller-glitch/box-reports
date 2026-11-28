# IR5_SLEEVE_VS_BUILD_DD (W-IR5) 28 Nov 21:16Z: does the inverted-R sleeve help during the build's drawdowns?

**LEAD NOTE.** On the only sleeve that exists in exact rows today (the five live inverted-R test books NY-NODE, LO-CRUDE, NP-MACD, NP-YM, LO-ZB, with their cheap loser keys) the answer is NO, it does not help: in the build's 10 deepest whole-day drawdowns the sleeve at 1x made -$156,130 while the build lost $891,601 (-18% "offset", i.e. it added to the loss), it was negative in 6 of the 10 episodes, and on the build's 20 worst days it lost -$326,396 on -$768,251 (negative on 17 of 20 days). Added to the build at 1x the whole-day max DD goes from -$112,255 to -$194,723 and the worst week from -$72,317 to -$134,749 (income $4,745,617 -> $6,191,235); at 2x and 3x it is worse. Reason: this stand-in is NOT a diverse sleeve: four of the five books are the same signals the build already trades (NY-NODE, LO-CRUDE, NP-YM, LO-ZB are build books on a 30/90-type bracket), so the sleeve is a second, differently exited copy of the build's own bet and loses on the same days (daily correlation with the build 0.05 to 0.42, 0.4 in the build's worst decile for NY-NODE). The W-PLAN-AS candidates (different triggers) are NOT scored yet: their exact sets show 0 of 42 months done. The analysis is built and re-runs on them in one command.

**LEAD TO JOSH:** Josh, we checked the five inverted-R books we already run as a sleeve against the build's worst drawdowns: no help, they lose on the same bad days (they are mostly the same signals as the build); the new inverted-R candidates (different triggers) are not run yet and are the real test, next.

## 1. What was run
- Build = exact daily P&L (p484: gross - 4.84 x lots, engine trades, trading date = ET exit time + 7 h) of the final-draft rows: NY AM TL3_DX_NY_V40C_C, NY PM TL3_DX_NP_V40C_C, Asia TL3_DX_AS_R6_BUILD_ONE, London TL3_DX_LO_R6_Cpl60k50_Mtr50_Zg75a50 (SUNDAY_BUILD_KEYS_FINAL.md). Incomes reproduce that page: $2,338,192 / $1,066,353 / $854,472 / $486,600 = $4,745,617 whole day; 42 months (Nov 2025 missing in the engine = zero days); layer caps not re-fitted.
- Sleeve stand-in, two forms, all 42 months: LIVE = each book on its live bracket as run; KEY = the cheap loser key picked on FOLD A only (fewest full stops among keys keeping >= 85% of the live book's fold-A income; MACD has negative fold A so it stays live). Picks: NY-NODE tstop, LO-CRUDE scr, NP-YM spd, LO-ZB spd, NP-MACD live. Books are the managed stream of the exact sets TL3_DX_<S>_<book>_ir_<key>_M (live mix with that stream changed; book filtered). 2x and 3x = P&L times 2 and 3 (linear scaling of lots, an approximation; slippage per lot is not re-priced). Asia has no stand-in book (candidates only).
- Sleeve alone (KEY, all five): income $1,445,618 (fold A $692,425, fold B $753,193), max DD -$151,738, worst week -$84,568, worst day -$58,163. The sleeve alone is profitable; the question here is only its timing against the build.
- Episodes: peak-to-trough on the cumulative daily P&L from a flat start; start = first day below the peak, recovery = first day back at the peak. Offset share = sleeve P&L from episode start to trough / build depth (negative = sleeve made it worse).
- Code: code/ir5/IR5_lib.py, IR5_run.py, IR5_ana.py, IR5_page.py (research only, reads exact rows; derived data in server memory only).

## 2. Build drawdown episodes, worst days, worst weeks, and what the sleeve did in them
Whole day, sleeve form KEY (full day / week listings), then pooled lines for each session and for the LIVE form.

### ALL, sleeve form KEY
| # | start | trough | recovery | build depth | days | sleeve start->trough | share offset | sleeve start->recovery | NY-NODE | LO-CRUDE | NP-MACD | NP-YM | LO-ZB |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-03-17 | 2026-03-25 | 2026-04-16 | -$112,255 | 9 | -$19,205 | -17% | -$51,520 | -$15,563 | $15,148 | $2,809 | -$6,560 | -$15,039 |
| 2 | 2026-01-13 | 2026-01-21 | 2026-02-02 | -$112,120 | 9 | -$73,714 | -66% | -$30,538 | -$35,472 | -$19,873 | $393 | $7,088 | -$25,850 |
| 3 | 2025-09-17 | 2025-09-30 | 2025-10-10 | -$101,504 | 14 | -$43,183 | -43% | -$19,119 | -$31,236 | $11,368 | -$11,037 | -$6,238 | -$6,040 |
| 4 | 2025-03-19 | 2025-03-27 | 2025-04-07 | -$97,525 | 9 | $25,522 | 26% | -$65,963 | $47,423 | -$22,256 | -$4,384 | $10,914 | -$6,174 |
| 5 | 2023-06-12 | 2023-07-05 | 2023-08-08 | -$89,209 | 24 | $11,464 | 13% | -$16,365 | $16,942 | $711 | -$4,092 | -$8,844 | $6,747 |
| 6 | 2026-02-19 | 2026-02-23 | 2026-03-02 | -$84,082 | 5 | -$88,664 | -105% | -$13,852 | -$51,785 | -$14,839 | -$8,895 | -$7,588 | -$5,558 |
| 7 | 2026-02-04 | 2026-02-06 | 2026-02-17 | -$83,143 | 3 | -$39,183 | -47% | -$3,947 | -$11,245 | -$39,278 | $7,138 | $2,402 | $1,801 |
| 8 | 2024-03-08 | 2024-03-27 | 2024-04-19 | -$73,200 | 20 | $2,570 | 4% | $28,995 | -$15,093 | -$2,409 | $5,854 | $13,833 | $386 |
| 9 | 2025-05-12 | 2025-05-16 | 2025-05-21 | -$70,806 | 5 | -$63,944 | -90% | -$17,381 | -$7,388 | -$38,577 | -$5,289 | -$7,020 | -$5,670 |
| 10 | 2024-08-23 | 2024-09-24 | 2024-10-22 | -$67,758 | 33 | $132,207 | 195% | $158,790 | $69,790 | $80,913 | $14,283 | -$17,987 | -$14,793 |

Pooled over these 10 episodes: build lost $891,601 start->trough; sleeve made -$156,130 in the same windows = **-18% of the drawdown offset**; sleeve was NEGATIVE (made it worse) in 6 of 10 episodes.

**20 worst days of the build** (sleeve P&L the same day): sleeve total -$326,396 on build -$768,251 = -42% offset; sleeve negative on 17 of 20 days; sleeve positive on 3.

| # | day | build | sleeve total | NY-NODE | LO-CRUDE | NP-MACD | NP-YM | LO-ZB |
|---|---|---|---|---|---|---|---|---|
| 1 | 2025-07-14 | -$64,631 | -$35,065 | -$18,138 | -$13,569 | $2,161 | -$2,154 | -$3,365 |
| 2 | 2026-02-20 | -$56,321 | -$42,966 | -$19,980 | -$14,629 | $82 | -$2,334 | -$6,104 |
| 3 | 2026-03-17 | -$48,049 | -$27,514 | -$21,373 | $2,178 | $0 | -$1,065 | -$7,254 |
| 4 | 2025-03-21 | -$42,204 | -$1,157 | $4,669 | $4,781 | -$1,774 | -$3,494 | -$5,339 |
| 5 | 2025-10-31 | -$40,553 | -$16,087 | -$9,327 | $4,766 | -$5,398 | -$1,345 | -$4,785 |
| 6 | 2026-01-20 | -$38,068 | -$29,212 | -$11,724 | -$10,971 | -$1,089 | $1,491 | -$6,919 |
| 7 | 2024-08-05 | -$37,307 | -$22,017 | $0 | -$27,116 | $3,276 | $0 | $1,822 |
| 8 | 2023-06-14 | -$36,230 | -$7,744 | -$10,829 | $1,201 | -$1,519 | $211 | $3,191 |
| 9 | 2025-03-06 | -$35,741 | -$32,003 | -$158 | -$15,462 | -$22,746 | $2,385 | $3,977 |
| 10 | 2025-05-15 | -$35,712 | -$27,648 | $5,018 | -$21,646 | -$7,283 | -$4,858 | $1,121 |
| 11 | 2026-03-05 | -$35,322 | -$11,207 | -$9,988 | $4,771 | $3,581 | -$4,413 | -$5,158 |
| 12 | 2024-10-04 | -$35,232 | -$23,675 | -$14,298 | -$2,319 | -$5,385 | $1,281 | -$2,955 |
| 13 | 2026-08-13 | -$35,076 | $8,983 | $5,351 | $0 | $2,381 | $2,385 | -$1,135 |
| 14 | 2024-10-23 | -$33,378 | -$22,097 | -$18,047 | $0 | -$10,452 | $7,166 | -$765 |
| 15 | 2025-01-02 | -$33,099 | -$25,222 | -$13,072 | -$16,092 | $3,571 | -$1,400 | $1,771 |
| 16 | 2026-09-25 | -$32,822 | -$3,121 | -$1,835 | -$1,559 | $761 | -$1,854 | $1,366 |
| 17 | 2026-03-25 | -$32,761 | $2,197 | $3,581 | $4,746 | -$2,529 | -$1,625 | -$1,977 |
| 18 | 2026-04-20 | -$32,304 | -$18,981 | -$12,858 | $0 | -$1,080 | -$899 | -$4,144 |
| 19 | 2025-01-14 | -$31,840 | $11,344 | $2,833 | $4,776 | $8,932 | -$5,574 | $376 |
| 20 | 2024-04-12 | -$31,601 | -$3,203 | -$4,071 | $0 | $1,436 | -$3,454 | $2,886 |

**10 worst weeks of the build** (week starting Monday): sleeve total -$220,845 on build -$564,428 = -39% offset; sleeve negative in 7 of 10.

| # | week of | build | sleeve total | NY-NODE | LO-CRUDE | NP-MACD | NP-YM | LO-ZB |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-01-19 | -$72,317 | -$28,525 | -$4,698 | -$24,580 | $7,204 | $9,173 | -$15,625 |
| 2 | 2025-05-12 | -$70,806 | -$63,944 | -$7,388 | -$38,577 | -$5,289 | -$7,020 | -$5,670 |
| 3 | 2023-06-12 | -$62,588 | -$24,489 | -$14,191 | -$5,836 | -$2,225 | -$6,160 | $3,922 |
| 4 | 2025-09-22 | -$58,550 | -$25,522 | -$15,627 | -$255 | $2,663 | -$3,850 | -$8,453 |
| 5 | 2025-10-27 | -$53,193 | $4,336 | $9,081 | $1,071 | -$7,557 | -$2,377 | $4,117 |
| 6 | 2024-09-16 | -$52,523 | $18,582 | $13,429 | $10,410 | $2,557 | -$1,096 | -$6,718 |
| 7 | 2025-07-14 | -$52,394 | -$41,884 | -$25,986 | -$9,319 | -$1,989 | -$3,502 | -$1,088 |
| 8 | 2025-03-03 | -$47,832 | -$46,735 | -$12,332 | -$5,766 | -$28,318 | $3,968 | -$4,288 |
| 9 | 2026-03-16 | -$47,364 | -$22,013 | -$9,166 | $10,402 | $1,746 | -$3,957 | -$21,038 |
| 10 | 2026-03-23 | -$46,863 | $9,350 | $3,472 | $9,503 | $2,431 | -$13,579 | $7,523 |


### NY, sleeve form KEY
| # | start | trough | recovery | build depth | days | sleeve start->trough | share offset | sleeve start->recovery | NY-NODE |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2024-03-04 | 2024-04-02 | 2024-07-24 | -$124,011 | 30 | -$21,735 | -18% | -$47,389 | -$21,735 |
| 2 | 2025-09-03 | 2025-09-30 | 2025-12-17 | -$120,672 | 28 | -$27,920 | -23% | -$4,745 | -$27,920 |
| 3 | 2026-01-02 | 2026-02-23 | 2026-04-16 | -$108,342 | 53 | -$35,608 | -33% | -$5,656 | -$35,608 |
| 4 | 2023-05-30 | 2023-07-24 | 2023-08-22 | -$96,958 | 56 | $27,998 | 29% | $43,891 | $27,998 |
| 5 | 2024-08-23 | 2024-10-07 | 2024-11-07 | -$93,854 | 46 | $36,645 | 39% | $76,206 | $36,645 |
| 6 | 2026-09-25 | 2026-10-02 | 2026-10-23 | -$81,522 | 8 | -$29,030 | -36% | $34,601 | -$29,030 |
| 7 | 2025-04-08 | 2025-04-17 | 2025-04-24 | -$74,754 | 10 | -$10,694 | -14% | -$5,788 | -$10,694 |
| 8 | 2026-05-12 | 2026-05-25 | 2026-05-27 | -$65,689 | 14 | -$337 | -1% | $11,739 | -$337 |
| 9 | 2024-12-17 | 2024-12-19 | 2025-01-03 | -$55,639 | 3 | $2,091 | 4% | -$13,463 | $2,091 |
| 10 | 2024-01-15 | 2024-02-01 | 2024-02-16 | -$54,418 | 18 | $10,169 | 19% | $5,363 | $10,169 |

Pooled over these 10 episodes: build lost $875,858 start->trough; sleeve made -$48,422 in the same windows = **-6% of the drawdown offset**; sleeve was NEGATIVE (made it worse) in 6 of 10 episodes.

**20 worst days of the build** (sleeve P&L the same day): sleeve total -$188,893 on build -$708,761 = -27% offset; sleeve negative on 17 of 20 days; sleeve positive on 2.

**10 worst weeks of the build** (week starting Monday): sleeve total -$176,448 on build -$488,202 = -36% offset; sleeve negative in 10 of 10.


### NP, sleeve form KEY
| # | start | trough | recovery | build depth | days | sleeve start->trough | share offset | sleeve start->recovery | NP-MACD | NP-YM |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-02-13 | 2026-04-08 | 2026-05-13 | -$59,225 | 55 | -$59,216 | -100% | -$76,908 | -$37,688 | -$21,528 |
| 2 | 2025-07-31 | 2025-08-12 | 2025-10-15 | -$55,175 | 13 | -$35,734 | -65% | -$44,941 | -$32,994 | -$2,739 |
| 3 | 2026-05-26 | 2026-07-07 | 2026-08-05 | -$51,740 | 43 | $17,253 | 33% | $62,490 | $19,209 | -$1,956 |
| 4 | 2025-05-14 | 2025-06-02 | 2025-06-11 | -$41,814 | 20 | $9,525 | 23% | $53,893 | $25,307 | -$15,782 |
| 5 | 2024-07-18 | 2024-07-25 | 2024-08-14 | -$38,450 | 8 | -$1,798 | -5% | $5,923 | $8,797 | -$10,595 |
| 6 | 2025-10-28 | 2025-10-31 | 2025-12-18 | -$33,123 | 4 | -$11,225 | -34% | $23,104 | -$4,077 | -$7,148 |
| 7 | 2024-05-21 | 2024-05-29 | 2024-05-31 | -$29,148 | 9 | -$13,749 | -47% | -$4,603 | $956 | -$14,705 |
| 8 | 2024-08-27 | 2024-09-30 | 2024-10-09 | -$26,906 | 35 | $5,949 | 22% | $26,989 | $26,864 | -$20,915 |
| 9 | 2023-07-27 | 2023-08-10 | 2023-08-22 | -$24,538 | 15 | $5,135 | 21% | $26,839 | -$2,081 | $7,216 |
| 10 | 2025-03-18 | 2025-04-02 | 2025-04-16 | -$24,375 | 16 | $5,547 | 23% | $11,136 | -$10,477 | $16,023 |

Pooled over these 10 episodes: build lost $384,495 start->trough; sleeve made -$78,312 in the same windows = **-20% of the drawdown offset**; sleeve was NEGATIVE (made it worse) in 5 of 10 episodes.

**20 worst days of the build** (sleeve P&L the same day): sleeve total -$105,007 on build -$291,707 = -36% offset; sleeve negative on 16 of 20 days; sleeve positive on 4.

**10 worst weeks of the build** (week starting Monday): sleeve total -$51,355 on build -$199,948 = -26% offset; sleeve negative in 8 of 10.


### LO, sleeve form KEY
| # | start | trough | recovery | build depth | days | sleeve start->trough | share offset | sleeve start->recovery | LO-CRUDE | LO-ZB |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2025-03-04 | 2025-04-04 | 2025-12-10 | -$107,869 | 32 | -$88,248 | -82% | -$79,218 | -$94,075 | $5,826 |
| 2 | 2026-01-19 | 2026-01-21 | 2026-03-09 | -$77,254 | 3 | -$50,319 | -65% | -$4,563 | -$34,122 | -$16,197 |
| 3 | 2024-12-20 | 2025-01-02 | 2025-03-03 | -$69,257 | 14 | -$50,082 | -72% | $60,377 | -$55,333 | $5,251 |
| 4 | 2023-04-04 | 2023-04-28 | 2023-05-30 | -$52,329 | 25 | -$45,029 | -86% | -$3,961 | -$41,286 | -$3,743 |
| 5 | 2023-08-08 | 2023-08-22 | 2023-10-18 | -$49,068 | 15 | -$57,806 | -118% | $20,148 | -$41,157 | -$16,649 |
| 6 | 2024-01-29 | 2024-02-21 | 2024-03-12 | -$48,792 | 24 | -$50,797 | -104% | -$39,773 | -$56,395 | $5,598 |
| 7 | 2026-03-10 | 2026-03-27 | 2026-04-07 | -$42,800 | 18 | $8,260 | 19% | $42,975 | $19,904 | -$11,644 |
| 8 | 2026-06-11 | 2026-06-16 | 2026-07-24 | -$40,886 | 6 | -$37,305 | -91% | $6,199 | -$24,281 | -$13,024 |
| 9 | 2024-09-16 | 2024-09-27 | 2024-11-12 | -$39,294 | 12 | -$12,061 | -31% | $46,489 | -$71 | -$11,990 |
| 10 | 2026-09-18 | 2026-09-30 | 2026-10-06 | -$37,943 | 13 | -$24,606 | -65% | $14,317 | -$17,932 | -$6,674 |

Pooled over these 10 episodes: build lost $565,492 start->trough; sleeve made -$407,993 in the same windows = **-72% of the drawdown offset**; sleeve was NEGATIVE (made it worse) in 9 of 10 episodes.

**20 worst days of the build** (sleeve P&L the same day): sleeve total -$325,644 on build -$439,309 = -74% offset; sleeve negative on 20 of 20 days; sleeve positive on 0.

**10 worst weeks of the build** (week starting Monday): sleeve total -$270,308 on build -$350,409 = -77% offset; sleeve negative in 10 of 10.


### ALL, sleeve form LIVE
| # | start | trough | recovery | build depth | days | sleeve start->trough | share offset | sleeve start->recovery | NY-NODE | LO-CRUDE | NP-MACD | NP-YM | LO-ZB |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-03-17 | 2026-03-25 | 2026-04-16 | -$112,255 | 9 | -$49,588 | -44% | -$121,092 | -$15,563 | -$7,020 | $2,809 | -$9,290 | -$20,524 |
| 2 | 2026-01-13 | 2026-01-21 | 2026-02-02 | -$112,120 | 9 | -$79,627 | -71% | -$58,781 | -$35,472 | -$42,181 | $393 | $12,353 | -$14,721 |
| 3 | 2025-09-17 | 2025-09-30 | 2025-10-10 | -$101,504 | 14 | -$21,915 | -22% | $15,443 | -$22,259 | $8,280 | -$11,037 | $9,056 | -$5,956 |
| 4 | 2025-03-19 | 2025-03-27 | 2025-04-07 | -$97,525 | 9 | $23,431 | 24% | -$81,814 | $52,557 | -$22,256 | -$4,384 | $2,619 | -$5,105 |
| 5 | 2023-06-12 | 2023-07-05 | 2023-08-08 | -$89,209 | 24 | -$5,082 | -6% | -$61,698 | $14,439 | -$4,886 | -$4,092 | -$17,291 | $6,747 |
| 6 | 2026-02-19 | 2026-02-23 | 2026-03-02 | -$84,082 | 5 | -$87,910 | -105% | -$9,111 | -$51,785 | -$14,839 | -$8,895 | -$5,843 | -$6,548 |
| 7 | 2026-02-04 | 2026-02-06 | 2026-02-17 | -$83,143 | 3 | -$60,775 | -73% | -$8,241 | -$11,245 | -$52,493 | $7,138 | -$3,238 | -$936 |
| 8 | 2024-03-08 | 2024-03-27 | 2024-04-19 | -$73,200 | 20 | $3,791 | 5% | $3,777 | -$18,212 | $10,176 | $5,854 | $5,588 | $386 |
| 9 | 2025-05-12 | 2025-05-16 | 2025-05-21 | -$70,806 | 5 | -$54,201 | -77% | $12,565 | -$10,854 | -$37,712 | -$5,289 | -$1,261 | $915 |
| 10 | 2024-08-23 | 2024-09-24 | 2024-10-22 | -$67,758 | 33 | $115,901 | 171% | $132,882 | $72,074 | $52,325 | $14,283 | -$2,988 | -$19,793 |

Pooled over these 10 episodes: build lost $891,601 start->trough; sleeve made -$215,974 in the same windows = **-24% of the drawdown offset**; sleeve was NEGATIVE (made it worse) in 7 of 10 episodes.

**20 worst days of the build** (sleeve P&L the same day): sleeve total -$357,511 on build -$768,251 = -47% offset; sleeve negative on 15 of 20 days; sleeve positive on 5.

**10 worst weeks of the build** (week starting Monday): sleeve total -$249,129 on build -$564,428 = -44% offset; sleeve negative in 7 of 10.


### NY, sleeve form LIVE
| # | start | trough | recovery | build depth | days | sleeve start->trough | share offset | sleeve start->recovery | NY-NODE |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2024-03-04 | 2024-04-02 | 2024-07-24 | -$124,011 | 30 | -$22,871 | -18% | -$48,950 | -$22,871 |
| 2 | 2025-09-03 | 2025-09-30 | 2025-12-17 | -$120,672 | 28 | -$27,814 | -23% | -$6,805 | -$27,814 |
| 3 | 2026-01-02 | 2026-02-23 | 2026-04-16 | -$108,342 | 53 | -$31,445 | -29% | $1,276 | -$31,445 |
| 4 | 2023-05-30 | 2023-07-24 | 2023-08-22 | -$96,958 | 56 | $12,012 | 12% | $14,814 | $12,012 |
| 5 | 2024-08-23 | 2024-10-07 | 2024-11-07 | -$93,854 | 46 | $33,849 | 36% | $67,388 | $33,849 |
| 6 | 2026-09-25 | 2026-10-02 | 2026-10-23 | -$81,522 | 8 | -$29,030 | -36% | $34,291 | -$29,030 |
| 7 | 2025-04-08 | 2025-04-17 | 2025-04-24 | -$74,754 | 10 | -$10,694 | -14% | -$5,788 | -$10,694 |
| 8 | 2026-05-12 | 2026-05-25 | 2026-05-27 | -$65,689 | 14 | -$337 | -1% | $11,739 | -$337 |
| 9 | 2024-12-17 | 2024-12-19 | 2025-01-03 | -$55,639 | 3 | $2,091 | 4% | -$15,728 | $2,091 |
| 10 | 2024-01-15 | 2024-02-01 | 2024-02-16 | -$54,418 | 18 | $2,665 | 5% | -$9,507 | $2,665 |

Pooled over these 10 episodes: build lost $875,858 start->trough; sleeve made -$71,576 in the same windows = **-8% of the drawdown offset**; sleeve was NEGATIVE (made it worse) in 6 of 10 episodes.

**20 worst days of the build** (sleeve P&L the same day): sleeve total -$188,893 on build -$708,761 = -27% offset; sleeve negative on 17 of 20 days; sleeve positive on 2.

**10 worst weeks of the build** (week starting Monday): sleeve total -$165,063 on build -$488,202 = -34% offset; sleeve negative in 10 of 10.


### NP, sleeve form LIVE
| # | start | trough | recovery | build depth | days | sleeve start->trough | share offset | sleeve start->recovery | NP-MACD | NP-YM |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-02-13 | 2026-04-08 | 2026-05-13 | -$59,225 | 55 | -$35,160 | -59% | -$45,103 | -$37,688 | $2,528 |
| 2 | 2025-07-31 | 2025-08-12 | 2025-10-15 | -$55,175 | 13 | -$50,099 | -91% | -$26,410 | -$32,994 | -$17,104 |
| 3 | 2026-05-26 | 2026-07-07 | 2026-08-05 | -$51,740 | 43 | $29,470 | 57% | $75,391 | $19,209 | $10,261 |
| 4 | 2025-05-14 | 2025-06-02 | 2025-06-11 | -$41,814 | 20 | $23,739 | 57% | $76,132 | $25,307 | -$1,568 |
| 5 | 2024-07-18 | 2024-07-25 | 2024-08-14 | -$38,450 | 8 | $252 | 1% | $17,733 | $8,797 | -$8,545 |
| 6 | 2025-10-28 | 2025-10-31 | 2025-12-18 | -$33,123 | 4 | -$8,775 | -26% | $38,798 | -$4,077 | -$4,698 |
| 7 | 2024-05-21 | 2024-05-29 | 2024-05-31 | -$29,148 | 9 | -$29,591 | -102% | -$20,445 | $956 | -$30,546 |
| 8 | 2024-08-27 | 2024-09-30 | 2024-10-09 | -$26,906 | 35 | $17,459 | 65% | $38,518 | $26,864 | -$9,406 |
| 9 | 2023-07-27 | 2023-08-10 | 2023-08-22 | -$24,538 | 15 | $3,060 | 12% | $24,764 | -$2,081 | $5,141 |
| 10 | 2025-03-18 | 2025-04-02 | 2025-04-16 | -$24,375 | 16 | -$15,760 | -65% | -$6,955 | -$10,477 | -$5,283 |

Pooled over these 10 episodes: build lost $384,495 start->trough; sleeve made -$65,405 in the same windows = **-17% of the drawdown offset**; sleeve was NEGATIVE (made it worse) in 5 of 10 episodes.

**20 worst days of the build** (sleeve P&L the same day): sleeve total -$162,955 on build -$291,707 = -56% offset; sleeve negative on 17 of 20 days; sleeve positive on 3.

**10 worst weeks of the build** (week starting Monday): sleeve total -$79,508 on build -$199,948 = -40% offset; sleeve negative in 9 of 10.


### LO, sleeve form LIVE
| # | start | trough | recovery | build depth | days | sleeve start->trough | share offset | sleeve start->recovery | LO-CRUDE | LO-ZB |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2025-03-04 | 2025-04-04 | 2025-12-10 | -$107,869 | 32 | -$109,503 | -102% | $14,677 | -$91,557 | -$17,945 |
| 2 | 2026-01-19 | 2026-01-21 | 2026-03-09 | -$77,254 | 3 | -$67,192 | -87% | -$70,186 | -$56,430 | -$10,762 |
| 3 | 2024-12-20 | 2025-01-02 | 2025-03-03 | -$69,257 | 14 | -$67,771 | -98% | $15,108 | -$71,922 | $4,151 |
| 4 | 2023-04-04 | 2023-04-28 | 2023-05-30 | -$52,329 | 25 | -$46,614 | -89% | $2,777 | -$42,871 | -$3,743 |
| 5 | 2023-08-08 | 2023-08-22 | 2023-10-18 | -$49,068 | 15 | -$55,656 | -113% | $24,566 | -$34,742 | -$20,914 |
| 6 | 2024-01-29 | 2024-02-21 | 2024-03-12 | -$48,792 | 24 | -$39,013 | -80% | -$12,576 | -$44,611 | $5,598 |
| 7 | 2026-03-10 | 2026-03-27 | 2026-04-07 | -$42,800 | 18 | -$11,013 | -26% | $7,313 | -$2,263 | -$8,749 |
| 8 | 2026-06-11 | 2026-06-16 | 2026-07-24 | -$40,886 | 6 | -$34,887 | -85% | $94,313 | -$31,796 | -$3,091 |
| 9 | 2024-09-16 | 2024-09-27 | 2024-11-12 | -$39,294 | 12 | -$41,618 | -106% | $2,649 | -$28,978 | -$12,640 |
| 10 | 2026-09-18 | 2026-09-30 | 2026-10-06 | -$37,943 | 13 | -$6,625 | -17% | $36,452 | -$10,208 | $3,583 |

Pooled over these 10 episodes: build lost $565,492 start->trough; sleeve made -$479,892 in the same windows = **-85% of the drawdown offset**; sleeve was NEGATIVE (made it worse) in 10 of 10 episodes.

**20 worst days of the build** (sleeve P&L the same day): sleeve total -$386,345 on build -$439,309 = -88% offset; sleeve negative on 20 of 20 days; sleeve positive on 0.

**10 worst weeks of the build** (week starting Monday): sleeve total -$300,024 on build -$350,409 = -86% offset; sleeve negative in 10 of 10.



## 3. Combined curve: build alone vs build + sleeve at 1x, 2x, 3x
Periods: L3M = 2026-08..10, L6M = 2026-05..10, fold A = 2023-04..2025-03, fold B = 2025-04..2026-10, all 42 months (one continuous curve across the seam; max DD of the sub-periods starts flat at the period start). % days under water = share of weekdays below the running peak.

### ALL, sleeve form KEY
| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| L3M | build alone | $606,549 | -$53,696 | -$6,602 | -$35,076 | 54% |
|  | build + 1x | $933,975 | -$52,922 | -$19,546 | -$38,286 | 43% |
|  | build + 2x | $1,261,400 | -$66,814 | -$33,374 | -$54,436 | 45% |
|  | build + 3x | $1,588,825 | -$92,942 | -$58,261 | -$72,004 | 46% |
| L6M | build alone | $1,693,159 | -$53,696 | -$27,660 | -$35,076 | 48% |
|  | build + 1x | $2,440,917 | -$52,922 | -$19,546 | -$49,781 | 37% |
|  | build + 2x | $3,188,675 | -$74,295 | -$33,374 | -$74,295 | 36% |
|  | build + 3x | $3,936,433 | -$98,809 | -$58,261 | -$98,809 | 40% |
| fold A | build alone | $1,965,405 | -$97,525 | -$62,588 | -$42,204 | 68% |
|  | build + 1x | $2,657,830 | -$109,528 | -$94,567 | -$67,745 | 71% |
|  | build + 2x | $3,350,255 | -$178,011 | -$150,852 | -$99,748 | 70% |
|  | build + 3x | $4,042,681 | -$246,495 | -$223,276 | -$131,752 | 73% |
| fold B | build alone | $2,780,212 | -$112,255 | -$72,317 | -$64,631 | 67% |
|  | build + 1x | $3,533,405 | -$194,723 | -$134,749 | -$99,695 | 66% |
|  | build + 2x | $4,286,599 | -$300,325 | -$198,693 | -$142,252 | 71% |
|  | build + 3x | $5,039,792 | -$444,713 | -$262,637 | -$185,217 | 73% |
| all 42 months | build alone | $4,745,617 | -$112,255 | -$72,317 | -$64,631 | 67% |
|  | build + 1x | $6,191,235 | -$194,723 | -$134,749 | -$99,695 | 69% |
|  | build + 2x | $7,636,854 | -$300,325 | -$198,693 | -$142,252 | 70% |
|  | build + 3x | $9,082,473 | -$444,713 | -$262,637 | -$185,217 | 73% |

### NY, sleeve form KEY
| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
|  | build + 1x | $352,490 | -$110,552 | -$72,079 | -$60,547 | 62% |
|  | build + 2x | $472,155 | -$139,582 | -$99,274 | -$87,369 | 63% |
|  | build + 3x | $591,820 | -$168,611 | -$126,469 | -$114,190 | 63% |
| L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
|  | build + 1x | $1,208,753 | -$110,552 | -$72,079 | -$60,547 | 58% |
|  | build + 2x | $1,576,992 | -$139,582 | -$99,274 | -$87,369 | 57% |
|  | build + 3x | $1,945,231 | -$168,611 | -$127,941 | -$114,190 | 56% |
| fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
|  | build + 1x | $1,246,266 | -$147,884 | -$73,075 | -$55,003 | 80% |
|  | build + 2x | $1,480,813 | -$179,749 | -$102,744 | -$73,050 | 82% |
|  | build + 3x | $1,715,361 | -$238,255 | -$138,114 | -$95,747 | 84% |
| fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
|  | build + 1x | $1,682,545 | -$154,367 | -$95,138 | -$64,136 | 79% |
|  | build + 2x | $2,038,616 | -$225,792 | -$119,780 | -$87,369 | 80% |
|  | build + 3x | $2,394,686 | -$297,217 | -$144,422 | -$114,190 | 81% |
| all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
|  | build + 1x | $2,928,810 | -$154,367 | -$95,138 | -$64,136 | 80% |
|  | build + 2x | $3,519,429 | -$225,792 | -$119,780 | -$87,369 | 81% |
|  | build + 3x | $4,110,047 | -$297,217 | -$144,422 | -$114,190 | 82% |

### NP, sleeve form KEY
| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
|  | build + 1x | $212,491 | -$17,910 | -$1,411 | -$12,229 | 54% |
|  | build + 2x | $279,167 | -$34,181 | -$4,594 | -$23,200 | 55% |
|  | build + 3x | $345,844 | -$50,451 | -$12,022 | -$34,171 | 57% |
| L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
|  | build + 1x | $374,656 | -$58,522 | -$32,410 | -$25,603 | 61% |
|  | build + 2x | $553,443 | -$84,100 | -$53,318 | -$39,970 | 63% |
|  | build + 3x | $732,230 | -$109,930 | -$74,226 | -$54,499 | 64% |
| fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
|  | build + 1x | $613,480 | -$78,210 | -$34,235 | -$34,976 | 81% |
|  | build + 2x | $732,826 | -$143,289 | -$63,299 | -$63,730 | 85% |
|  | build + 3x | $852,172 | -$208,369 | -$92,364 | -$92,485 | 88% |
| fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
|  | build + 1x | $519,558 | -$150,052 | -$40,496 | -$35,382 | 83% |
|  | build + 2x | $678,778 | -$285,026 | -$67,732 | -$43,706 | 84% |
|  | build + 3x | $837,999 | -$426,546 | -$105,806 | -$60,768 | 85% |
| all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
|  | build + 1x | $1,133,038 | -$150,052 | -$40,496 | -$35,382 | 82% |
|  | build + 2x | $1,411,604 | -$285,026 | -$67,732 | -$63,730 | 85% |
|  | build + 3x | $1,690,170 | -$426,546 | -$105,806 | -$92,485 | 87% |

### LO, sleeve form KEY
| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
|  | build + 1x | $290,168 | -$72,649 | -$48,307 | -$36,776 | 69% |
|  | build + 2x | $431,252 | -$108,419 | -$80,296 | -$56,354 | 68% |
|  | build + 3x | $572,335 | -$144,189 | -$112,284 | -$75,932 | 69% |
| L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
|  | build + 1x | $414,585 | -$78,191 | -$48,307 | -$48,592 | 73% |
|  | build + 2x | $615,317 | -$120,503 | -$80,296 | -$64,195 | 76% |
|  | build + 3x | $816,049 | -$163,261 | -$112,284 | -$79,798 | 76% |
| fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
|  | build + 1x | $517,385 | -$143,039 | -$68,886 | -$55,598 | 80% |
|  | build + 2x | $855,917 | -$205,162 | -$107,545 | -$79,937 | 82% |
|  | build + 3x | $1,194,450 | -$267,285 | -$147,168 | -$104,277 | 82% |
| fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
|  | build + 1x | $545,649 | -$145,600 | -$116,708 | -$60,287 | 88% |
|  | build + 2x | $783,551 | -$265,232 | -$156,913 | -$78,177 | 90% |
|  | build + 3x | $1,021,454 | -$384,865 | -$197,118 | -$99,270 | 91% |
| all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
|  | build + 1x | $1,063,034 | -$234,608 | -$116,708 | -$60,287 | 85% |
|  | build + 2x | $1,639,469 | -$383,857 | -$156,913 | -$79,937 | 86% |
|  | build + 3x | $2,215,903 | -$533,106 | -$197,118 | -$104,277 | 87% |

### ALL, sleeve form LIVE
| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| L3M | build alone | $606,549 | -$53,696 | -$6,602 | -$35,076 | 54% |
|  | build + 1x | $1,001,619 | -$54,010 | -$25,572 | -$36,075 | 43% |
|  | build + 2x | $1,396,688 | -$83,298 | -$44,543 | -$45,780 | 42% |
|  | build + 3x | $1,791,757 | -$121,150 | -$63,514 | -$56,572 | 46% |
| L6M | build alone | $1,693,159 | -$53,696 | -$27,660 | -$35,076 | 48% |
|  | build + 1x | $2,681,439 | -$54,010 | -$25,572 | -$40,309 | 37% |
|  | build + 2x | $3,669,719 | -$83,298 | -$44,543 | -$60,793 | 34% |
|  | build + 3x | $4,657,998 | -$121,150 | -$63,514 | -$81,278 | 38% |
| fold A | build alone | $1,965,405 | -$97,525 | -$62,588 | -$42,204 | 68% |
|  | build + 1x | $2,619,200 | -$118,207 | -$98,047 | -$71,405 | 70% |
|  | build + 2x | $3,272,996 | -$192,795 | -$133,979 | -$107,069 | 72% |
|  | build + 3x | $3,926,791 | -$268,671 | -$177,052 | -$142,734 | 75% |
| fold B | build alone | $2,780,212 | -$112,255 | -$72,317 | -$64,631 | 67% |
|  | build + 1x | $3,859,058 | -$193,829 | -$125,006 | -$100,436 | 66% |
|  | build + 2x | $4,937,903 | -$337,165 | -$179,207 | -$144,552 | 67% |
|  | build + 3x | $6,016,749 | -$499,972 | -$245,281 | -$188,667 | 70% |
| all 42 months | build alone | $4,745,617 | -$112,255 | -$72,317 | -$64,631 | 67% |
|  | build + 1x | $6,478,258 | -$193,829 | -$125,006 | -$100,436 | 68% |
|  | build + 2x | $8,210,899 | -$337,165 | -$179,207 | -$144,552 | 70% |
|  | build + 3x | $9,943,540 | -$499,972 | -$245,281 | -$188,667 | 73% |

### NY, sleeve form LIVE
| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
|  | build + 1x | $343,027 | -$110,552 | -$72,079 | -$60,547 | 62% |
|  | build + 2x | $453,228 | -$139,582 | -$99,274 | -$87,369 | 63% |
|  | build + 3x | $563,430 | -$168,611 | -$126,469 | -$114,190 | 62% |
| L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
|  | build + 1x | $1,205,964 | -$110,552 | -$72,079 | -$60,547 | 58% |
|  | build + 2x | $1,571,414 | -$139,582 | -$99,274 | -$87,369 | 57% |
|  | build + 3x | $1,936,864 | -$168,611 | -$127,941 | -$114,190 | 56% |
| fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
|  | build + 1x | $1,248,264 | -$149,019 | -$72,011 | -$55,003 | 81% |
|  | build + 2x | $1,484,809 | -$184,148 | -$104,434 | -$73,050 | 82% |
|  | build + 3x | $1,721,355 | -$240,747 | -$138,114 | -$95,747 | 84% |
| fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
|  | build + 1x | $1,638,985 | -$150,407 | -$93,439 | -$64,136 | 80% |
|  | build + 2x | $1,951,496 | -$217,872 | -$116,381 | -$87,369 | 81% |
|  | build + 3x | $2,264,007 | -$285,336 | -$139,899 | -$114,190 | 82% |
| all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
|  | build + 1x | $2,887,249 | -$150,407 | -$93,439 | -$64,136 | 80% |
|  | build + 2x | $3,436,305 | -$217,872 | -$116,381 | -$87,369 | 81% |
|  | build + 3x | $3,985,362 | -$285,336 | -$139,899 | -$114,190 | 83% |

### NP, sleeve form LIVE
| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
|  | build + 1x | $248,115 | -$24,920 | $2,529 | -$19,239 | 51% |
|  | build + 2x | $350,416 | -$48,201 | $466 | -$37,220 | 54% |
|  | build + 3x | $452,718 | -$71,481 | -$4,432 | -$55,201 | 55% |
| L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
|  | build + 1x | $417,766 | -$67,112 | -$25,620 | -$29,168 | 60% |
|  | build + 2x | $639,663 | -$101,280 | -$39,738 | -$39,970 | 61% |
|  | build + 3x | $861,561 | -$135,449 | -$53,856 | -$55,201 | 63% |
| fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
|  | build + 1x | $622,877 | -$95,841 | -$40,024 | -$46,656 | 80% |
|  | build + 2x | $751,620 | -$178,550 | -$63,299 | -$87,090 | 85% |
|  | build + 3x | $880,363 | -$261,260 | -$92,364 | -$127,525 | 87% |
| fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
|  | build + 1x | $703,201 | -$119,648 | -$40,109 | -$38,832 | 77% |
|  | build + 2x | $1,046,064 | -$203,365 | -$77,752 | -$62,206 | 79% |
|  | build + 3x | $1,388,927 | -$301,163 | -$120,836 | -$88,518 | 80% |
| all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
|  | build + 1x | $1,326,078 | -$119,648 | -$40,109 | -$46,656 | 79% |
|  | build + 2x | $1,797,684 | -$203,365 | -$77,752 | -$87,090 | 82% |
|  | build + 3x | $2,269,290 | -$301,163 | -$120,836 | -$127,525 | 84% |

### LO, sleeve form LIVE
| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
|  | build + 1x | $331,651 | -$68,637 | -$35,289 | -$35,062 | 63% |
|  | build + 2x | $514,217 | -$109,223 | -$54,258 | -$57,316 | 63% |
|  | build + 3x | $696,784 | -$149,809 | -$73,227 | -$81,607 | 65% |
| L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
|  | build + 1x | $614,786 | -$75,772 | -$35,289 | -$53,932 | 63% |
|  | build + 2x | $1,015,718 | -$110,659 | -$54,258 | -$74,876 | 62% |
|  | build + 3x | $1,416,650 | -$149,809 | -$73,227 | -$95,819 | 63% |
| fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
|  | build + 1x | $467,360 | -$141,598 | -$66,736 | -$55,573 | 81% |
|  | build + 2x | $755,867 | -$206,318 | -$100,458 | -$85,995 | 82% |
|  | build + 3x | $1,044,374 | -$275,168 | -$135,691 | -$116,416 | 83% |
| fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
|  | build + 1x | $731,218 | -$186,336 | -$133,581 | -$77,160 | 82% |
|  | build + 2x | $1,154,690 | -$324,306 | -$190,659 | -$111,922 | 83% |
|  | build + 3x | $1,578,161 | -$462,276 | -$247,736 | -$157,968 | 83% |
| all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
|  | build + 1x | $1,198,578 | -$226,786 | -$133,581 | -$77,160 | 83% |
|  | build + 2x | $1,910,557 | -$359,539 | -$190,659 | -$111,922 | 84% |
|  | build + 3x | $2,622,535 | -$492,292 | -$247,736 | -$157,968 | 84% |


## 4. Selection rule and reverse check
Worst decile = the 10% worst whole-day build P&L days of the fold. p = chance that the same number of random days of the fold gives a sleeve mean at least as high (low p = the book really earns on the build's bad days). Rule chosen on fold A, tested on fold B.

### selection rule (sleeve form KEY)
| book | fold | build worst-decile days: sleeve mean $/day | vs random days p | build deep-DD days (below -50% of its fold max DD): sleeve mean $/day | sleeve mean $/day all days | corr(daily, build) | corr(daily, build) on build worst decile |
|---|---|---|---|---|---|---|---|
| NY-NODE | A | -$2,359 | 1.00 | $335 | $450 | 0.25 | 0.23 |
| NY-NODE | B | -$5,670 | 1.00 | -$1,892 | $860 | 0.42 | 0.40 |
| LO-CRUDE | A | -$1,308 | 0.99 | $511 | $440 | 0.19 | 0.24 |
| LO-CRUDE | B | -$3,177 | 1.00 | -$829 | $658 | 0.15 | 0.18 |
| NP-MACD | A | -$532 | 0.79 | -$1,174 | -$62 | 0.05 | 0.16 |
| NP-MACD | B | $222 | 0.53 | -$258 | $274 | -0.01 | 0.07 |
| NP-YM | A | -$263 | 0.91 | -$347 | $291 | 0.09 | 0.00 |
| NP-YM | B | -$381 | 0.89 | -$561 | $110 | 0.08 | 0.26 |
| LO-ZB | A | -$330 | 0.95 | $120 | $210 | 0.06 | -0.04 |
| LO-ZB | B | -$1,932 | 1.00 | -$890 | -$84 | 0.05 | 0.29 |

RULE chosen on fold A: keep a book if its mean P&L on the build worst-decile days is > 0 (fold A). Result on fold B:

| book | fold A mean on build worst decile | passes A | fold B mean on build worst decile | B same sign as A |
|---|---|---|---|---|
| NY-NODE | -$2,359 | no | -$5,670 | yes |
| LO-CRUDE | -$1,308 | no | -$3,177 | yes |
| NP-MACD | -$532 | no | $222 | NO |
| NP-YM | -$263 | no | -$381 | yes |
| LO-ZB | -$330 | no | -$1,932 | yes |

### selection rule (sleeve form LIVE)
| book | fold | build worst-decile days: sleeve mean $/day | vs random days p | build deep-DD days (below -50% of its fold max DD): sleeve mean $/day | sleeve mean $/day all days | corr(daily, build) | corr(daily, build) on build worst decile |
|---|---|---|---|---|---|---|---|
| NY-NODE | A | -$2,370 | 1.00 | $229 | $454 | 0.27 | 0.29 |
| NY-NODE | B | -$5,522 | 1.00 | -$2,016 | $755 | 0.42 | 0.44 |
| LO-CRUDE | A | -$2,024 | 1.00 | $404 | $353 | 0.20 | 0.21 |
| LO-CRUDE | B | -$4,512 | 1.00 | -$1,074 | $843 | 0.21 | 0.18 |
| NP-MACD | A | -$532 | 0.79 | -$1,174 | -$62 | 0.05 | 0.16 |
| NP-MACD | B | $222 | 0.53 | -$258 | $274 | -0.01 | 0.07 |
| NP-YM | A | -$304 | 0.89 | -$750 | $309 | 0.12 | 0.12 |
| NP-YM | B | $63 | 0.82 | -$375 | $554 | 0.07 | 0.13 |
| LO-ZB | A | -$399 | 0.96 | -$5 | $201 | 0.07 | -0.00 |
| LO-ZB | B | -$1,590 | 1.00 | -$1,013 | $180 | 0.10 | 0.30 |

RULE chosen on fold A: keep a book if its mean P&L on the build worst-decile days is > 0 (fold A). Result on fold B:

| book | fold A mean on build worst decile | passes A | fold B mean on build worst decile | B same sign as A |
|---|---|---|---|---|
| NY-NODE | -$2,370 | no | -$5,522 | yes |
| LO-CRUDE | -$2,024 | no | -$4,512 | yes |
| NP-MACD | -$532 | no | $222 | NO |
| NP-YM | -$304 | no | $63 | NO |
| LO-ZB | -$399 | no | -$1,590 | yes |

### reverse: build on the sleeve full-stop days (KEY)
| sleeve book | fold | its full-stop days (n) | build whole-day P&L on those days: mean / sum | build mean on all days | sleeve 10 worst days: build mean | ratio |
|---|---|---|---|---|---|---|
| NY-NODE | A | 126 | -$1,111 / -$139,980 | $3,772 | -$4,648 | -0.29 |
| NY-NODE | B | 185 | $6,399 / $1,183,812 | $6,715 | -$8,169 | 0.95 |
| LO-CRUDE | A | 24 | -$4,900 / -$117,589 | $3,772 | -$7,591 | -1.30 |
| LO-CRUDE | B | 55 | $3,665 / $201,555 | $6,715 | $3,147 | 0.55 |
| NP-MACD | A | 122 | $4,910 / $599,052 | $3,772 | $2,860 | 1.30 |
| NP-MACD | B | 117 | $10,474 / $1,225,502 | $6,715 | $18,560 | 1.56 |
| NP-YM | A | 34 | -$128 / -$4,352 | $3,772 | -$3,461 | -0.03 |
| NP-YM | B | 9 | $3,137 / $28,235 | $6,715 | -$1,161 | 0.47 |
| LO-ZB | A | 30 | $1,999 / $59,979 | $3,772 | -$5,556 | 0.53 |
| LO-ZB | B | 68 | $4,089 / $278,084 | $6,715 | $8,153 | 0.61 |

### reverse (LIVE)
| sleeve book | fold | its full-stop days (n) | build whole-day P&L on those days: mean / sum | build mean on all days | sleeve 10 worst days: build mean | ratio |
|---|---|---|---|---|---|---|
| NY-NODE | A | 156 | $80 / $12,481 | $3,772 | -$4,438 | 0.02 |
| NY-NODE | B | 194 | $6,225 / $1,207,675 | $6,715 | -$9,775 | 0.93 |
| LO-CRUDE | A | 29 | -$4,695 / -$136,162 | $3,772 | -$7,810 | -1.24 |
| LO-CRUDE | B | 70 | $3,412 / $238,816 | $6,715 | -$748 | 0.51 |
| NP-MACD | A | 122 | $4,910 / $599,052 | $3,772 | $2,860 | 1.30 |
| NP-MACD | B | 117 | $10,474 / $1,225,502 | $6,715 | $18,560 | 1.56 |
| NP-YM | A | 114 | $1,964 / $223,931 | $3,772 | $844 | 0.52 |
| NP-YM | B | 73 | $2,985 / $217,918 | $6,715 | $3,801 | 0.44 |
| LO-ZB | A | 43 | $22 / $964 | $3,772 | -$3,849 | 0.01 |
| LO-ZB | B | 127 | $9,262 / $1,176,245 | $6,715 | -$835 | 1.38 |

### seam
build whole day: deepest episode -$112,255 (2026-03-17 to trough 2026-03-25, recovered 2026-04-16); deepest episode that is open across the seam: -$97,525 (2025-03-19 to trough 2025-03-27, recovered 2025-04-07)
build + 1x sleeve KEY: deepest episode -$194,723 (2025-12-23 to trough 2026-01-21, recovered 2026-02-17); deepest episode that is open across the seam: -$88,985 (2025-03-19 to trough 2025-03-24, recovered 2025-04-01)
build + 3x sleeve KEY: deepest episode -$444,713 (2025-12-23 to trough 2026-02-25, recovered 2026-05-06); deepest episode that is open across the seam: none
build + 1x sleeve LIVE: deepest episode -$193,829 (2025-12-23 to trough 2026-01-21, recovered 2026-03-02); deepest episode that is open across the seam: -$83,420 (2025-03-19 to trough 2025-03-24, recovered 2025-04-01)
build + 3x sleeve LIVE: deepest episode -$499,972 (2025-12-23 to trough 2026-02-25, recovered 2026-03-16); deepest episode that is open across the seam: -$101,759 (2025-03-21 to trough 2025-03-25, recovered 2025-04-01)

## 4b. Candidate rows (W-PLAN-AS; auto-filled by the watcher)

## Candidates (W-PLAN-AS, exact IR1 stream at x1, code none; x2 / x3 = linear scaling)

### IRAS01 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $29,123, max DD -$3,078, worst week -$2,000, worst day -$2,000.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $6,113 (1% offset), negative in 1 of 10. 20 worst days: candidate $601 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $1,464 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS01 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS01 |  | build + 1x | $83,035 | -$30,539 | -$13,877 | -$16,263 | 74% |
| IRAS01 |  | build + 2x | $87,244 | -$29,787 | -$13,576 | -$16,263 | 72% |
| IRAS01 |  | build + 3x | $91,453 | -$29,035 | -$13,275 | -$16,263 | 71% |
| IRAS01 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS01 |  | build + 1x | $452,243 | -$30,539 | -$13,877 | -$16,263 | 60% |
| IRAS01 |  | build + 2x | $461,563 | -$29,787 | -$13,576 | -$16,263 | 58% |
| IRAS01 |  | build + 3x | $470,883 | -$29,035 | -$13,275 | -$16,263 | 57% |
| IRAS01 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS01 |  | build + 1x | $289,250 | -$51,160 | -$30,515 | -$17,616 | 84% |
| IRAS01 |  | build + 2x | $297,800 | -$51,203 | -$30,364 | -$17,616 | 83% |
| IRAS01 |  | build + 3x | $306,351 | -$51,246 | -$30,214 | -$17,616 | 82% |
| IRAS01 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS01 |  | build + 1x | $806,226 | -$49,901 | -$36,512 | -$17,121 | 76% |
| IRAS01 |  | build + 2x | $826,798 | -$48,698 | -$36,512 | -$17,121 | 75% |
| IRAS01 |  | build + 3x | $847,371 | -$47,669 | -$36,512 | -$17,121 | 74% |
| IRAS01 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS01 |  | build + 1x | $1,095,476 | -$51,160 | -$36,512 | -$17,616 | 81% |
| IRAS01 |  | build + 2x | $1,124,599 | -$51,203 | -$36,512 | -$17,616 | 79% |
| IRAS01 |  | build + 3x | $1,153,722 | -$51,246 | -$36,512 | -$17,616 | 78% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $150 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS02 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $28,056, max DD -$5,595, worst week -$3,810, worst day -$3,810.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $1,812 (0% offset), negative in 3 of 10. 20 worst days: candidate $1,052 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $464 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS02 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS02 |  | build + 1x | $80,206 | -$31,268 | -$14,027 | -$16,263 | 72% |
| IRAS02 |  | build + 2x | $81,587 | -$31,246 | -$13,877 | -$16,263 | 72% |
| IRAS02 |  | build + 3x | $82,967 | -$31,223 | -$14,413 | -$16,263 | 72% |
| IRAS02 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS02 |  | build + 1x | $450,918 | -$31,268 | -$14,027 | -$16,263 | 59% |
| IRAS02 |  | build + 2x | $458,912 | -$31,246 | -$13,877 | -$16,263 | 57% |
| IRAS02 |  | build + 3x | $466,907 | -$31,223 | -$14,413 | -$16,263 | 57% |
| IRAS02 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS02 |  | build + 1x | $286,607 | -$50,723 | -$30,665 | -$17,466 | 83% |
| IRAS02 |  | build + 2x | $292,515 | -$52,097 | -$30,665 | -$17,316 | 83% |
| IRAS02 |  | build + 3x | $298,423 | -$53,985 | -$30,665 | -$17,165 | 83% |
| IRAS02 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS02 |  | build + 1x | $807,801 | -$50,422 | -$36,362 | -$16,971 | 76% |
| IRAS02 |  | build + 2x | $829,949 | -$49,740 | -$36,211 | -$16,820 | 74% |
| IRAS02 |  | build + 3x | $852,096 | -$49,230 | -$36,061 | -$16,765 | 74% |
| IRAS02 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS02 |  | build + 1x | $1,094,408 | -$50,723 | -$36,362 | -$17,466 | 80% |
| IRAS02 |  | build + 2x | $1,122,464 | -$52,097 | -$36,211 | -$17,316 | 79% |
| IRAS02 |  | build + 3x | $1,150,519 | -$53,985 | -$36,061 | -$17,165 | 79% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $150 |
| 2 | 2025-05-20 | -$17,121 | $150 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $150 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS03 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $11,150, max DD -$7,862, worst week -$5,569, worst day -$3,250.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $2,368 (1% offset), negative in 2 of 10. 20 worst days: candidate -$448 on build -$301,758 (negative on 1 of 20). 10 worst weeks: candidate -$1,677 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS03 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS03 |  | build + 1x | $81,231 | -$30,839 | -$14,027 | -$16,263 | 74% |
| IRAS03 |  | build + 2x | $83,637 | -$30,388 | -$13,877 | -$16,263 | 74% |
| IRAS03 |  | build + 3x | $86,042 | -$29,937 | -$13,726 | -$16,263 | 72% |
| IRAS03 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS03 |  | build + 1x | $449,763 | -$30,839 | -$14,027 | -$16,263 | 60% |
| IRAS03 |  | build + 2x | $456,603 | -$30,388 | -$13,877 | -$16,263 | 59% |
| IRAS03 |  | build + 3x | $463,444 | -$29,937 | -$13,726 | -$17,256 | 58% |
| IRAS03 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS03 |  | build + 1x | $285,370 | -$49,701 | -$30,515 | -$17,616 | 84% |
| IRAS03 |  | build + 2x | $290,041 | -$51,080 | -$30,364 | -$17,616 | 83% |
| IRAS03 |  | build + 3x | $294,712 | -$52,459 | -$30,214 | -$17,616 | 83% |
| IRAS03 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS03 |  | build + 1x | $792,132 | -$50,051 | -$36,512 | -$17,121 | 76% |
| IRAS03 |  | build + 2x | $798,611 | -$49,472 | -$36,512 | -$17,121 | 75% |
| IRAS03 |  | build + 3x | $805,089 | -$49,021 | -$36,512 | -$17,256 | 75% |
| IRAS03 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS03 |  | build + 1x | $1,077,502 | -$50,051 | -$36,512 | -$17,616 | 81% |
| IRAS03 |  | build + 2x | $1,088,652 | -$51,080 | -$36,512 | -$17,616 | 80% |
| IRAS03 |  | build + 3x | $1,099,801 | -$52,459 | -$36,512 | -$17,616 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $301 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $150 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS04 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $43,192, max DD -$6,150, worst week -$5,569, worst day -$5,869.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $7,241 (2% offset), negative in 4 of 10. 20 worst days: candidate $2,856 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $3,170 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS04 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS04 |  | build + 1x | $84,253 | -$28,434 | -$12,674 | -$15,962 | 71% |
| IRAS04 |  | build + 2x | $89,681 | -$25,578 | -$11,323 | -$15,661 | 72% |
| IRAS04 |  | build + 3x | $95,108 | -$22,722 | -$10,872 | -$15,361 | 72% |
| IRAS04 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS04 |  | build + 1x | $455,136 | -$28,434 | -$12,674 | -$16,150 | 59% |
| IRAS04 |  | build + 2x | $467,348 | -$25,578 | -$11,323 | -$16,000 | 60% |
| IRAS04 |  | build + 3x | $479,561 | -$23,137 | -$10,872 | -$15,849 | 60% |
| IRAS04 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS04 |  | build + 1x | $292,081 | -$50,668 | -$29,913 | -$17,466 | 84% |
| IRAS04 |  | build + 2x | $303,463 | -$53,013 | -$29,162 | -$17,316 | 84% |
| IRAS04 |  | build + 3x | $314,845 | -$55,358 | -$28,410 | -$17,165 | 83% |
| IRAS04 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS04 |  | build + 1x | $817,463 | -$48,635 | -$35,911 | -$16,971 | 75% |
| IRAS04 |  | build + 2x | $849,273 | -$46,681 | -$35,310 | -$16,820 | 74% |
| IRAS04 |  | build + 3x | $881,083 | -$48,093 | -$34,708 | -$21,370 | 74% |
| IRAS04 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS04 |  | build + 1x | $1,109,544 | -$50,668 | -$35,911 | -$17,466 | 80% |
| IRAS04 |  | build + 2x | $1,152,736 | -$53,013 | -$35,310 | -$17,316 | 80% |
| IRAS04 |  | build + 3x | $1,195,928 | -$55,358 | -$34,708 | -$21,370 | 79% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $150 |
| 2 | 2025-05-20 | -$17,121 | $150 |
| 3 | 2025-04-14 | -$16,765 | $451 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $301 |
| 6 | 2025-12-17 | -$16,190 | $150 |
| 7 | 2026-02-05 | -$15,482 | $301 |
| 8 | 2026-03-19 | -$15,245 | $150 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS05 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $43,192, max DD -$6,150, worst week -$5,569, worst day -$5,869.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $7,241 (2% offset), negative in 4 of 10. 20 worst days: candidate $2,856 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $3,170 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS05 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS05 |  | build + 1x | $84,253 | -$28,434 | -$12,674 | -$15,962 | 71% |
| IRAS05 |  | build + 2x | $89,681 | -$25,578 | -$11,323 | -$15,661 | 72% |
| IRAS05 |  | build + 3x | $95,108 | -$22,722 | -$10,872 | -$15,361 | 72% |
| IRAS05 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS05 |  | build + 1x | $455,136 | -$28,434 | -$12,674 | -$16,150 | 59% |
| IRAS05 |  | build + 2x | $467,348 | -$25,578 | -$11,323 | -$16,000 | 60% |
| IRAS05 |  | build + 3x | $479,561 | -$23,137 | -$10,872 | -$15,849 | 60% |
| IRAS05 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS05 |  | build + 1x | $292,081 | -$50,668 | -$29,913 | -$17,466 | 84% |
| IRAS05 |  | build + 2x | $303,463 | -$53,013 | -$29,162 | -$17,316 | 84% |
| IRAS05 |  | build + 3x | $314,845 | -$55,358 | -$28,410 | -$17,165 | 83% |
| IRAS05 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS05 |  | build + 1x | $817,463 | -$48,635 | -$35,911 | -$16,971 | 75% |
| IRAS05 |  | build + 2x | $849,273 | -$46,681 | -$35,310 | -$16,820 | 74% |
| IRAS05 |  | build + 3x | $881,083 | -$48,093 | -$34,708 | -$21,370 | 74% |
| IRAS05 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS05 |  | build + 1x | $1,109,544 | -$50,668 | -$35,911 | -$17,466 | 80% |
| IRAS05 |  | build + 2x | $1,152,736 | -$53,013 | -$35,310 | -$17,316 | 80% |
| IRAS05 |  | build + 3x | $1,195,928 | -$55,358 | -$34,708 | -$21,370 | 79% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $150 |
| 2 | 2025-05-20 | -$17,121 | $150 |
| 3 | 2025-04-14 | -$16,765 | $451 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $301 |
| 6 | 2025-12-17 | -$16,190 | $150 |
| 7 | 2026-02-05 | -$15,482 | $301 |
| 8 | 2026-03-19 | -$15,245 | $150 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS06 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $18,478, max DD -$10,969, worst week -$4,967, worst day -$5,869.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $869 (0% offset), negative in 4 of 10. 20 worst days: candidate $1,052 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate -$492 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS06 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS06 |  | build + 1x | $85,083 | -$31,045 | -$13,426 | -$16,263 | 72% |
| IRAS06 |  | build + 2x | $91,341 | -$30,801 | -$14,441 | -$16,263 | 71% |
| IRAS06 |  | build + 3x | $97,598 | -$30,556 | -$15,549 | -$16,263 | 69% |
| IRAS06 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS06 |  | build + 1x | $455,945 | -$31,045 | -$13,426 | -$16,300 | 59% |
| IRAS06 |  | build + 2x | $468,967 | -$30,801 | -$14,441 | -$16,300 | 57% |
| IRAS06 |  | build + 3x | $481,989 | -$30,556 | -$15,549 | -$16,300 | 56% |
| IRAS06 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS06 |  | build + 1x | $283,505 | -$52,900 | -$30,214 | -$17,616 | 83% |
| IRAS06 |  | build + 2x | $286,311 | -$55,618 | -$29,763 | -$17,616 | 83% |
| IRAS06 |  | build + 3x | $289,118 | -$59,063 | -$29,312 | -$17,616 | 83% |
| IRAS06 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS06 |  | build + 1x | $801,325 | -$51,730 | -$36,362 | -$16,971 | 76% |
| IRAS06 |  | build + 2x | $816,997 | -$52,356 | -$37,048 | -$16,820 | 76% |
| IRAS06 |  | build + 3x | $832,668 | -$53,156 | -$38,576 | -$16,765 | 76% |
| IRAS06 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS06 |  | build + 1x | $1,084,830 | -$52,900 | -$36,362 | -$17,616 | 80% |
| IRAS06 |  | build + 2x | $1,103,308 | -$55,618 | -$37,048 | -$17,616 | 80% |
| IRAS06 |  | build + 3x | $1,121,786 | -$59,063 | -$38,576 | -$17,616 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $150 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $0 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $150 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS07 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $14,809, max DD -$13,045, worst week -$6,020, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $5,358 (1% offset), negative in 3 of 10. 20 worst days: candidate $1,353 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $1,954 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS07 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS07 |  | build + 1x | $82,449 | -$28,885 | -$14,027 | -$16,263 | 74% |
| IRAS07 |  | build + 2x | $86,073 | -$26,480 | -$13,877 | -$16,263 | 74% |
| IRAS07 |  | build + 3x | $89,697 | -$24,192 | -$13,726 | -$16,263 | 74% |
| IRAS07 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS07 |  | build + 1x | $453,959 | -$28,885 | -$14,027 | -$16,263 | 60% |
| IRAS07 |  | build + 2x | $464,995 | -$28,144 | -$13,877 | -$16,263 | 59% |
| IRAS07 |  | build + 3x | $476,032 | -$29,062 | -$13,726 | -$16,263 | 59% |
| IRAS07 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS07 |  | build + 1x | $286,034 | -$52,173 | -$30,665 | -$17,466 | 84% |
| IRAS07 |  | build + 2x | $291,369 | -$53,228 | -$30,665 | -$17,316 | 83% |
| IRAS07 |  | build + 3x | $296,704 | -$54,284 | -$30,665 | -$17,165 | 83% |
| IRAS07 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS07 |  | build + 1x | $795,127 | -$51,690 | -$36,362 | -$16,820 | 77% |
| IRAS07 |  | build + 2x | $804,601 | -$52,276 | -$36,211 | -$16,765 | 76% |
| IRAS07 |  | build + 3x | $814,074 | -$52,862 | -$36,061 | -$18,059 | 75% |
| IRAS07 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS07 |  | build + 1x | $1,081,161 | -$52,173 | -$36,362 | -$17,466 | 81% |
| IRAS07 |  | build + 2x | $1,095,970 | -$53,228 | -$36,211 | -$17,316 | 80% |
| IRAS07 |  | build + 3x | $1,110,778 | -$54,284 | -$36,061 | -$18,059 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $150 |
| 2 | 2025-05-20 | -$17,121 | $301 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $451 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $150 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS08 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $24,805, max DD -$5,719, worst week -$5,569, worst day -$5,719.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $6,833 (2% offset), negative in 1 of 10. 20 worst days: candidate $1,203 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $2,115 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS08 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS08 |  | build + 1x | $83,937 | -$30,088 | -$13,426 | -$15,812 | 72% |
| IRAS08 |  | build + 2x | $89,047 | -$28,885 | -$12,674 | -$15,361 | 71% |
| IRAS08 |  | build + 3x | $94,158 | -$27,682 | -$11,922 | -$15,013 | 69% |
| IRAS08 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS08 |  | build + 1x | $453,746 | -$30,088 | -$13,426 | -$16,300 | 59% |
| IRAS08 |  | build + 2x | $464,569 | -$28,885 | -$12,674 | -$16,300 | 58% |
| IRAS08 |  | build + 3x | $475,392 | -$27,682 | -$11,922 | -$16,300 | 57% |
| IRAS08 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS08 |  | build + 1x | $292,995 | -$52,943 | -$30,665 | -$17,616 | 83% |
| IRAS08 |  | build + 2x | $305,291 | -$54,770 | -$30,665 | -$17,616 | 83% |
| IRAS08 |  | build + 3x | $317,587 | -$56,596 | -$30,665 | -$17,616 | 81% |
| IRAS08 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS08 |  | build + 1x | $798,162 | -$50,202 | -$36,362 | -$17,121 | 75% |
| IRAS08 |  | build + 2x | $810,671 | -$49,300 | -$36,211 | -$17,121 | 76% |
| IRAS08 |  | build + 3x | $823,180 | -$48,398 | -$36,061 | -$17,121 | 74% |
| IRAS08 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS08 |  | build + 1x | $1,091,157 | -$52,943 | -$36,362 | -$17,616 | 80% |
| IRAS08 |  | build + 2x | $1,115,962 | -$54,770 | -$36,211 | -$17,616 | 80% |
| IRAS08 |  | build + 3x | $1,140,767 | -$56,596 | -$36,061 | -$17,616 | 78% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $0 |
| 5 | 2026-10-15 | -$16,263 | $451 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $0 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS09 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $18,098, max DD -$18,217, worst week -$5,819, worst day -$5,810.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made -$5,662 (-1% offset), negative in 4 of 10. 20 worst days: candidate -$307 on build -$301,758 (negative on 2 of 20). 10 worst weeks: candidate -$12,319 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS09 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS09 |  | build + 1x | $89,035 | -$27,532 | -$13,275 | -$16,263 | 69% |
| IRAS09 |  | build + 2x | $99,245 | -$26,396 | -$12,373 | -$16,263 | 69% |
| IRAS09 |  | build + 3x | $109,454 | -$28,835 | -$11,471 | -$16,263 | 66% |
| IRAS09 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS09 |  | build + 1x | $465,903 | -$30,975 | -$13,275 | -$16,263 | 56% |
| IRAS09 |  | build + 2x | $488,883 | -$35,641 | -$12,373 | -$16,263 | 56% |
| IRAS09 |  | build + 3x | $511,862 | -$40,308 | -$16,652 | -$20,100 | 54% |
| IRAS09 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS09 |  | build + 1x | $282,405 | -$51,616 | -$30,770 | -$17,616 | 84% |
| IRAS09 |  | build + 2x | $284,110 | -$54,909 | -$30,876 | -$17,616 | 84% |
| IRAS09 |  | build + 3x | $285,816 | -$58,202 | -$30,981 | -$17,616 | 83% |
| IRAS09 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS09 |  | build + 1x | $802,046 | -$49,915 | -$38,631 | -$19,751 | 76% |
| IRAS09 |  | build + 2x | $818,438 | -$52,443 | -$42,494 | -$24,670 | 75% |
| IRAS09 |  | build + 3x | $834,831 | -$57,999 | -$47,011 | -$29,589 | 75% |
| IRAS09 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS09 |  | build + 1x | $1,084,451 | -$51,616 | -$38,631 | -$19,751 | 81% |
| IRAS09 |  | build + 2x | $1,102,549 | -$54,909 | -$42,494 | -$24,670 | 80% |
| IRAS09 |  | build + 3x | $1,120,647 | -$58,202 | -$47,011 | -$29,589 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $1,052 |
| 7 | 2026-02-05 | -$15,482 | $752 |
| 8 | 2026-03-19 | -$15,245 | $752 |
| 9 | 2025-03-05 | -$15,156 | $161 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS10 (AS session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $17,948, max DD -$18,217, worst week -$5,819, worst day -$5,810.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made -$5,812 (-1% offset), negative in 4 of 10. 20 worst days: candidate -$307 on build -$301,758 (negative on 2 of 20). 10 worst weeks: candidate -$12,319 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS10 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS10 |  | build + 1x | $89,035 | -$27,532 | -$13,275 | -$16,263 | 69% |
| IRAS10 |  | build + 2x | $99,245 | -$26,396 | -$12,373 | -$16,263 | 69% |
| IRAS10 |  | build + 3x | $109,454 | -$28,835 | -$11,471 | -$16,263 | 66% |
| IRAS10 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS10 |  | build + 1x | $465,903 | -$30,975 | -$13,275 | -$16,263 | 56% |
| IRAS10 |  | build + 2x | $488,883 | -$35,641 | -$12,373 | -$16,263 | 56% |
| IRAS10 |  | build + 3x | $511,862 | -$40,308 | -$16,652 | -$20,100 | 54% |
| IRAS10 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS10 |  | build + 1x | $282,254 | -$51,616 | -$30,770 | -$17,616 | 84% |
| IRAS10 |  | build + 2x | $283,810 | -$54,909 | -$30,876 | -$17,616 | 84% |
| IRAS10 |  | build + 3x | $285,365 | -$58,202 | -$30,981 | -$17,616 | 83% |
| IRAS10 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS10 |  | build + 1x | $802,046 | -$49,915 | -$38,631 | -$19,751 | 76% |
| IRAS10 |  | build + 2x | $818,438 | -$52,443 | -$42,494 | -$24,670 | 75% |
| IRAS10 |  | build + 3x | $834,831 | -$57,999 | -$47,011 | -$29,589 | 75% |
| IRAS10 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS10 |  | build + 1x | $1,084,300 | -$51,616 | -$38,631 | -$19,751 | 81% |
| IRAS10 |  | build + 2x | $1,102,248 | -$54,909 | -$42,494 | -$24,670 | 80% |
| IRAS10 |  | build + 3x | $1,120,196 | -$58,202 | -$47,011 | -$29,589 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $1,052 |
| 7 | 2026-02-05 | -$15,482 | $752 |
| 8 | 2026-03-19 | -$15,245 | $752 |
| 9 | 2025-03-05 | -$15,156 | $161 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRLO01 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $14,768, max DD -$10,977, worst week -$4,110, worst day -$4,110.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $3,614 (1% offset), negative in 3 of 10. 20 worst days: candidate $627 on build -$439,309 (negative on 1 of 20). 10 worst weeks: candidate $4,209 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO01 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO01 |  | build + 1x | $152,544 | -$36,440 | -$18,256 | -$17,373 | 71% |
| IRLO01 |  | build + 2x | $156,003 | -$34,937 | -$17,354 | -$17,223 | 71% |
| IRLO01 |  | build + 3x | $159,462 | -$33,434 | -$16,452 | -$17,072 | 69% |
| IRLO01 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO01 |  | build + 1x | $222,123 | -$40,735 | -$20,316 | -$32,988 | 73% |
| IRLO01 |  | build + 2x | $230,393 | -$40,585 | -$20,316 | -$32,988 | 73% |
| IRLO01 |  | build + 3x | $238,662 | -$40,435 | -$20,316 | -$32,988 | 72% |
| IRLO01 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO01 |  | build + 1x | $179,391 | -$83,073 | -$32,563 | -$31,108 | 80% |
| IRLO01 |  | build + 2x | $179,929 | -$85,401 | -$32,112 | -$30,957 | 80% |
| IRLO01 |  | build + 3x | $180,468 | -$87,729 | -$31,661 | -$30,807 | 81% |
| IRLO01 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO01 |  | build + 1x | $321,976 | -$78,659 | -$76,353 | -$42,397 | 85% |
| IRLO01 |  | build + 2x | $336,206 | -$82,468 | -$76,203 | -$42,397 | 84% |
| IRLO01 |  | build + 3x | $350,436 | -$86,277 | -$76,052 | -$42,397 | 83% |
| IRLO01 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO01 |  | build + 1x | $501,368 | -$109,595 | -$76,353 | -$42,397 | 84% |
| IRLO01 |  | build + 2x | $516,135 | -$111,322 | -$76,203 | -$42,397 | 84% |
| IRLO01 |  | build + 3x | $530,903 | -$113,048 | -$76,052 | -$42,397 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $150 |
| 4 | 2025-10-14 | -$26,713 | $301 |
| 5 | 2024-08-05 | -$25,152 | $150 |
| 6 | 2024-12-20 | -$23,920 | $150 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $301 |
| 9 | 2026-01-21 | -$20,097 | $150 |
| 10 | 2025-03-06 | -$19,751 | $150 |

### IRLO02 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $38,918, max DD -$9,641, worst week -$5,346, worst day -$5,569.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$5,282 (-1% offset), negative in 3 of 10. 20 worst days: candidate $881 on build -$439,309 (negative on 2 of 20). 10 worst weeks: candidate -$553 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO02 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO02 |  | build + 1x | $154,301 | -$37,218 | -$17,504 | -$17,373 | 71% |
| IRLO02 |  | build + 2x | $159,518 | -$36,492 | -$16,319 | -$17,223 | 71% |
| IRLO02 |  | build + 3x | $164,735 | -$35,767 | -$16,319 | -$18,234 | 71% |
| IRLO02 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO02 |  | build + 1x | $231,552 | -$40,585 | -$19,714 | -$32,838 | 73% |
| IRLO02 |  | build + 2x | $249,250 | -$40,284 | -$19,113 | -$32,688 | 71% |
| IRLO02 |  | build + 3x | $266,948 | -$39,984 | -$18,512 | -$32,537 | 69% |
| IRLO02 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO02 |  | build + 1x | $182,948 | -$83,628 | -$35,393 | -$31,258 | 82% |
| IRLO02 |  | build + 2x | $187,043 | -$86,341 | -$37,772 | -$31,258 | 83% |
| IRLO02 |  | build + 3x | $191,138 | -$89,054 | -$40,150 | -$31,258 | 83% |
| IRLO02 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO02 |  | build + 1x | $342,569 | -$76,954 | -$75,752 | -$42,097 | 84% |
| IRLO02 |  | build + 2x | $377,392 | -$76,653 | -$75,000 | -$41,796 | 82% |
| IRLO02 |  | build + 3x | $412,215 | -$76,352 | -$74,248 | -$41,495 | 79% |
| IRLO02 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO02 |  | build + 1x | $525,518 | -$111,446 | -$75,752 | -$42,097 | 85% |
| IRLO02 |  | build + 2x | $564,435 | -$115,024 | -$75,000 | -$41,796 | 85% |
| IRLO02 |  | build + 3x | $603,353 | -$118,601 | -$74,248 | -$41,495 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $301 |
| 2 | 2026-06-12 | -$32,988 | $150 |
| 3 | 2025-03-20 | -$31,258 | $0 |
| 4 | 2025-10-14 | -$26,713 | $601 |
| 5 | 2024-08-05 | -$25,152 | $1,052 |
| 6 | 2024-12-20 | -$23,920 | $0 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $150 |
| 9 | 2026-01-21 | -$20,097 | $0 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO03 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $26,538, max DD -$13,017, worst week -$5,418, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $3,671 (1% offset), negative in 3 of 10. 20 worst days: candidate $4,344 on build -$439,309 (negative on 0 of 20). 10 worst weeks: candidate $5,839 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO03 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO03 |  | build + 1x | $153,694 | -$36,081 | -$17,917 | -$17,213 | 69% |
| IRLO03 |  | build + 2x | $158,303 | -$34,219 | -$16,675 | -$17,198 | 69% |
| IRLO03 |  | build + 3x | $162,912 | -$32,357 | -$16,319 | -$17,198 | 69% |
| IRLO03 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO03 |  | build + 1x | $223,873 | -$40,886 | -$20,316 | -$32,988 | 74% |
| IRLO03 |  | build + 2x | $233,893 | -$40,886 | -$20,316 | -$32,988 | 73% |
| IRLO03 |  | build + 3x | $243,912 | -$40,886 | -$20,316 | -$32,988 | 73% |
| IRLO03 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO03 |  | build + 1x | $180,698 | -$83,410 | -$32,083 | -$31,258 | 81% |
| IRLO03 |  | build + 2x | $182,544 | -$83,378 | -$31,152 | -$31,258 | 80% |
| IRLO03 |  | build + 3x | $184,389 | -$83,346 | -$30,221 | -$31,258 | 81% |
| IRLO03 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO03 |  | build + 1x | $332,440 | -$79,452 | -$75,883 | -$42,087 | 84% |
| IRLO03 |  | build + 2x | $357,132 | -$82,651 | -$75,262 | -$41,777 | 83% |
| IRLO03 |  | build + 3x | $381,825 | -$85,850 | -$74,641 | -$41,466 | 80% |
| IRLO03 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO03 |  | build + 1x | $513,138 | -$105,354 | -$75,883 | -$42,087 | 84% |
| IRLO03 |  | build + 2x | $539,676 | -$102,840 | -$75,262 | -$41,777 | 84% |
| IRLO03 |  | build + 3x | $566,214 | -$100,325 | -$74,641 | -$41,466 | 83% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $310 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $0 |
| 4 | 2025-10-14 | -$26,713 | $621 |
| 5 | 2024-08-05 | -$25,152 | $310 |
| 6 | 2024-12-20 | -$23,920 | $621 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $0 |
| 9 | 2026-01-21 | -$20,097 | $310 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO04 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $25,474, max DD -$12,433, worst week -$5,719, worst day -$5,869.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $1,119 (0% offset), negative in 2 of 10. 20 worst days: candidate -$2,115 on build -$439,309 (negative on 1 of 20). 10 worst weeks: candidate -$1,834 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO04 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO04 |  | build + 1x | $155,548 | -$37,192 | -$18,707 | -$17,373 | 69% |
| IRLO04 |  | build + 2x | $162,012 | -$36,440 | -$18,256 | -$17,223 | 69% |
| IRLO04 |  | build + 3x | $168,476 | -$35,688 | -$17,805 | -$17,198 | 69% |
| IRLO04 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO04 |  | build + 1x | $228,284 | -$40,735 | -$20,165 | -$32,988 | 73% |
| IRLO04 |  | build + 2x | $242,715 | -$40,585 | -$20,015 | -$32,988 | 72% |
| IRLO04 |  | build + 3x | $257,146 | -$40,435 | -$19,865 | -$32,988 | 71% |
| IRLO04 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO04 |  | build + 1x | $187,947 | -$82,840 | -$32,818 | -$31,108 | 81% |
| IRLO04 |  | build + 2x | $197,041 | -$82,239 | -$37,338 | -$30,957 | 80% |
| IRLO04 |  | build + 3x | $206,135 | -$81,638 | -$41,858 | -$31,111 | 80% |
| IRLO04 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO04 |  | build + 1x | $324,127 | -$76,653 | -$75,902 | -$42,397 | 85% |
| IRLO04 |  | build + 2x | $340,507 | -$76,052 | -$75,301 | -$42,397 | 85% |
| IRLO04 |  | build + 3x | $356,887 | -$75,450 | -$74,699 | -$42,397 | 84% |
| IRLO04 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO04 |  | build + 1x | $512,074 | -$106,817 | -$75,902 | -$42,397 | 85% |
| IRLO04 |  | build + 2x | $537,548 | -$105,764 | -$75,301 | -$42,397 | 84% |
| IRLO04 |  | build + 3x | $563,022 | -$104,712 | -$74,699 | -$42,397 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $150 |
| 4 | 2025-10-14 | -$26,713 | $150 |
| 5 | 2024-08-05 | -$25,152 | $150 |
| 6 | 2024-12-20 | -$23,920 | $451 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $150 |
| 9 | 2026-01-21 | -$20,097 | $451 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO05 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $29,238, max DD -$20,479, worst week -$8,428, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $9,773 (2% offset), negative in 2 of 10. 20 worst days: candidate $2,075 on build -$439,309 (negative on 1 of 20). 10 worst weeks: candidate $865 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO05 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO05 |  | build + 1x | $151,236 | -$35,870 | -$18,237 | -$17,523 | 74% |
| IRLO05 |  | build + 2x | $153,389 | -$33,797 | -$17,315 | -$17,523 | 74% |
| IRLO05 |  | build + 3x | $155,541 | -$33,453 | -$16,394 | -$17,523 | 74% |
| IRLO05 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO05 |  | build + 1x | $229,825 | -$40,195 | -$19,625 | -$32,758 | 73% |
| IRLO05 |  | build + 2x | $245,796 | -$39,504 | -$18,934 | -$32,528 | 73% |
| IRLO05 |  | build + 3x | $261,768 | -$38,813 | -$18,243 | -$32,297 | 72% |
| IRLO05 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO05 |  | build + 1x | $181,835 | -$81,369 | -$31,632 | -$31,028 | 81% |
| IRLO05 |  | build + 2x | $184,817 | -$79,296 | -$30,250 | -$30,797 | 83% |
| IRLO05 |  | build + 3x | $187,799 | -$77,223 | -$29,580 | -$30,567 | 83% |
| IRLO05 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO05 |  | build + 1x | $334,003 | -$76,794 | -$75,582 | -$42,167 | 87% |
| IRLO05 |  | build + 2x | $360,259 | -$76,333 | -$74,661 | -$41,937 | 86% |
| IRLO05 |  | build + 3x | $386,515 | -$75,872 | -$73,739 | -$41,706 | 86% |
| IRLO05 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO05 |  | build + 1x | $515,838 | -$104,184 | -$75,582 | -$42,167 | 85% |
| IRLO05 |  | build + 2x | $545,075 | -$100,499 | -$74,661 | -$41,937 | 86% |
| IRLO05 |  | build + 3x | $574,313 | -$96,814 | -$73,739 | -$41,706 | 85% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $230 |
| 2 | 2026-06-12 | -$32,988 | $230 |
| 3 | 2025-03-20 | -$31,258 | $230 |
| 4 | 2025-10-14 | -$26,713 | -$1,610 |
| 5 | 2024-08-05 | -$25,152 | $461 |
| 6 | 2024-12-20 | -$23,920 | $230 |
| 7 | 2024-12-23 | -$20,566 | $230 |
| 8 | 2025-05-12 | -$20,430 | $0 |
| 9 | 2026-01-21 | -$20,097 | $230 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO06 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $26,815, max DD -$16,192, worst week -$5,569, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$4,114 (-1% offset), negative in 3 of 10. 20 worst days: candidate -$13,079 on build -$439,309 (negative on 5 of 20). 10 worst weeks: candidate -$8,110 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO06 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO06 |  | build + 1x | $159,907 | -$35,989 | -$18,406 | -$17,223 | 71% |
| IRLO06 |  | build + 2x | $170,730 | -$34,035 | -$17,655 | -$16,922 | 68% |
| IRLO06 |  | build + 3x | $181,553 | -$32,370 | -$16,903 | -$16,621 | 68% |
| IRLO06 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO06 |  | build + 1x | $231,277 | -$40,284 | -$19,113 | -$32,688 | 74% |
| IRLO06 |  | build + 2x | $248,700 | -$39,683 | -$17,911 | -$32,387 | 72% |
| IRLO06 |  | build + 3x | $266,123 | -$39,277 | -$16,903 | -$32,087 | 71% |
| IRLO06 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO06 |  | build + 1x | $188,304 | -$83,759 | -$32,263 | -$31,108 | 81% |
| IRLO06 |  | build + 2x | $197,756 | -$87,946 | -$33,533 | -$30,957 | 80% |
| IRLO06 |  | build + 3x | $207,207 | -$94,087 | -$39,021 | -$34,226 | 81% |
| IRLO06 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO06 |  | build + 1x | $325,111 | -$83,124 | -$82,072 | -$42,397 | 85% |
| IRLO06 |  | build + 2x | $342,475 | -$88,993 | -$87,641 | -$42,397 | 85% |
| IRLO06 |  | build + 3x | $359,839 | -$94,862 | -$93,209 | -$42,397 | 84% |
| IRLO06 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO06 |  | build + 1x | $513,415 | -$110,629 | -$82,072 | -$42,397 | 85% |
| IRLO06 |  | build + 2x | $540,231 | -$114,562 | -$87,641 | -$42,397 | 84% |
| IRLO06 |  | build + 3x | $567,046 | -$120,450 | -$93,209 | -$42,397 | 85% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $301 |
| 3 | 2025-03-20 | -$31,258 | $150 |
| 4 | 2025-10-14 | -$26,713 | $0 |
| 5 | 2024-08-05 | -$25,152 | $1,052 |
| 6 | 2024-12-20 | -$23,920 | $0 |
| 7 | 2024-12-23 | -$20,566 | $301 |
| 8 | 2025-05-12 | -$20,430 | $301 |
| 9 | 2026-01-21 | -$20,097 | -$6,020 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO07 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $57,741, max DD -$12,494, worst week -$10,536, worst day -$11,137.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $161 (0% offset), negative in 5 of 10. 20 worst days: candidate -$1,280 on build -$439,309 (negative on 3 of 20). 10 worst weeks: candidate $2,118 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO07 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO07 |  | build + 1x | $161,089 | -$38,921 | -$21,871 | -$16,772 | 71% |
| IRLO07 |  | build + 2x | $173,094 | -$39,900 | -$24,583 | -$16,020 | 71% |
| IRLO07 |  | build + 3x | $185,098 | -$41,167 | -$27,296 | -$20,262 | 69% |
| IRLO07 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO07 |  | build + 1x | $237,906 | -$40,134 | -$21,871 | -$32,838 | 73% |
| IRLO07 |  | build + 2x | $261,959 | -$39,900 | -$24,583 | -$32,688 | 73% |
| IRLO07 |  | build + 3x | $286,012 | -$41,167 | -$27,296 | -$32,537 | 72% |
| IRLO07 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO07 |  | build + 1x | $194,841 | -$92,150 | -$31,994 | -$37,557 | 82% |
| IRLO07 |  | build + 2x | $210,829 | -$102,315 | -$36,849 | -$43,857 | 82% |
| IRLO07 |  | build + 3x | $226,818 | -$112,481 | -$47,385 | -$50,156 | 82% |
| IRLO07 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO07 |  | build + 1x | $349,500 | -$77,341 | -$77,092 | -$40,301 | 85% |
| IRLO07 |  | build + 2x | $391,253 | -$78,800 | -$77,681 | -$38,206 | 84% |
| IRLO07 |  | build + 3x | $433,006 | -$80,259 | -$78,271 | -$36,110 | 83% |
| IRLO07 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO07 |  | build + 1x | $544,341 | -$111,484 | -$77,092 | -$40,301 | 85% |
| IRLO07 |  | build + 2x | $602,083 | -$116,558 | -$77,681 | -$43,857 | 85% |
| IRLO07 |  | build + 3x | $659,824 | -$121,631 | -$78,271 | -$50,156 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $2,096 |
| 2 | 2026-06-12 | -$32,988 | $150 |
| 3 | 2025-03-20 | -$31,258 | -$6,299 |
| 4 | 2025-10-14 | -$26,713 | $1,052 |
| 5 | 2024-08-05 | -$25,152 | $301 |
| 6 | 2024-12-20 | -$23,920 | $150 |
| 7 | 2024-12-23 | -$20,566 | $301 |
| 8 | 2025-05-12 | -$20,430 | $644 |
| 9 | 2026-01-21 | -$20,097 | $1,052 |
| 10 | 2025-03-06 | -$19,751 | $150 |

### IRLO08 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $24,211, max DD -$15,860, worst week -$5,268, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $2,488 (0% offset), negative in 3 of 10. 20 worst days: candidate -$831 on build -$439,309 (negative on 3 of 20). 10 worst weeks: candidate -$4,249 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO08 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO08 |  | build + 1x | $155,492 | -$36,290 | -$18,406 | -$17,523 | 74% |
| IRLO08 |  | build + 2x | $161,900 | -$34,636 | -$17,655 | -$17,523 | 72% |
| IRLO08 |  | build + 3x | $168,308 | -$33,272 | -$16,903 | -$17,523 | 72% |
| IRLO08 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO08 |  | build + 1x | $227,385 | -$40,585 | -$19,865 | -$32,838 | 75% |
| IRLO08 |  | build + 2x | $240,917 | -$40,284 | -$19,414 | -$32,688 | 74% |
| IRLO08 |  | build + 3x | $254,449 | -$39,984 | -$18,963 | -$32,537 | 74% |
| IRLO08 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO08 |  | build + 1x | $187,426 | -$82,734 | -$32,263 | -$30,957 | 81% |
| IRLO08 |  | build + 2x | $195,999 | -$82,026 | -$31,511 | -$30,657 | 81% |
| IRLO08 |  | build + 3x | $204,572 | -$81,319 | -$31,464 | -$30,356 | 81% |
| IRLO08 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO08 |  | build + 1x | $323,385 | -$79,922 | -$79,922 | -$42,247 | 85% |
| IRLO08 |  | build + 2x | $339,022 | -$83,340 | -$83,340 | -$42,097 | 85% |
| IRLO08 |  | build + 3x | $354,660 | -$86,758 | -$86,758 | -$41,946 | 85% |
| IRLO08 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO08 |  | build + 1x | $510,811 | -$105,207 | -$79,922 | -$42,247 | 84% |
| IRLO08 |  | build + 2x | $535,022 | -$105,912 | -$83,340 | -$42,097 | 85% |
| IRLO08 |  | build + 3x | $559,233 | -$108,970 | -$86,758 | -$41,946 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $150 |
| 2 | 2026-06-12 | -$32,988 | $150 |
| 3 | 2025-03-20 | -$31,258 | $301 |
| 4 | 2025-10-14 | -$26,713 | -$1,929 |
| 5 | 2024-08-05 | -$25,152 | $301 |
| 6 | 2024-12-20 | -$23,920 | $301 |
| 7 | 2024-12-23 | -$20,566 | $301 |
| 8 | 2025-05-12 | -$20,430 | -$89 |
| 9 | 2026-01-21 | -$20,097 | $150 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO09 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $17,068, max DD -$15,881, worst week -$5,559, worst day -$5,559.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$288 (-0% offset), negative in 3 of 10. 20 worst days: candidate $3,224 on build -$439,309 (negative on 0 of 20). 10 worst weeks: candidate -$4,475 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO09 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO09 |  | build + 1x | $155,319 | -$36,792 | -$18,697 | -$17,063 | 71% |
| IRLO09 |  | build + 2x | $161,554 | -$35,640 | -$18,237 | -$16,602 | 71% |
| IRLO09 |  | build + 3x | $167,789 | -$34,488 | -$17,776 | -$16,141 | 69% |
| IRLO09 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO09 |  | build + 1x | $225,409 | -$40,886 | -$20,316 | -$32,988 | 74% |
| IRLO09 |  | build + 2x | $236,965 | -$40,886 | -$20,316 | -$32,988 | 73% |
| IRLO09 |  | build + 3x | $248,520 | -$40,886 | -$20,316 | -$32,988 | 71% |
| IRLO09 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO09 |  | build + 1x | $186,461 | -$84,638 | -$33,003 | -$30,797 | 82% |
| IRLO09 |  | build + 2x | $194,070 | -$85,835 | -$32,992 | -$30,337 | 82% |
| IRLO09 |  | build + 3x | $201,678 | -$87,032 | -$34,297 | -$29,876 | 83% |
| IRLO09 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO09 |  | build + 1x | $317,206 | -$77,024 | -$75,812 | -$42,397 | 85% |
| IRLO09 |  | build + 2x | $326,665 | -$76,794 | -$75,121 | -$42,397 | 84% |
| IRLO09 |  | build + 3x | $336,125 | -$76,563 | -$74,430 | -$42,397 | 84% |
| IRLO09 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO09 |  | build + 1x | $503,668 | -$106,762 | -$75,812 | -$42,397 | 85% |
| IRLO09 |  | build + 2x | $520,735 | -$105,656 | -$75,121 | -$42,397 | 85% |
| IRLO09 |  | build + 3x | $537,803 | -$104,550 | -$74,430 | -$42,397 | 85% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $461 |
| 4 | 2025-10-14 | -$26,713 | $0 |
| 5 | 2024-08-05 | -$25,152 | $0 |
| 6 | 2024-12-20 | -$23,920 | $0 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $0 |
| 9 | 2026-01-21 | -$20,097 | $230 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO10 (LO session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $13,054, max DD -$19,533, worst week -$6,328, worst day -$5,559.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $173 (0% offset), negative in 3 of 10. 20 worst days: candidate $3,224 on build -$439,309 (negative on 0 of 20). 10 worst weeks: candidate -$4,835 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO10 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO10 |  | build + 1x | $154,769 | -$36,792 | -$18,697 | -$17,063 | 71% |
| IRLO10 |  | build + 2x | $160,454 | -$35,640 | -$18,237 | -$16,602 | 71% |
| IRLO10 |  | build + 3x | $166,139 | -$34,488 | -$17,776 | -$16,141 | 69% |
| IRLO10 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO10 |  | build + 1x | $224,859 | -$40,886 | -$20,316 | -$32,988 | 74% |
| IRLO10 |  | build + 2x | $235,865 | -$40,886 | -$20,316 | -$32,988 | 73% |
| IRLO10 |  | build + 3x | $246,870 | -$40,886 | -$20,316 | -$32,988 | 71% |
| IRLO10 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO10 |  | build + 1x | $184,049 | -$84,638 | -$32,773 | -$30,797 | 82% |
| IRLO10 |  | build + 2x | $189,245 | -$85,835 | -$32,531 | -$30,337 | 83% |
| IRLO10 |  | build + 3x | $194,440 | -$87,032 | -$34,297 | -$29,876 | 84% |
| IRLO10 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO10 |  | build + 1x | $315,605 | -$77,024 | -$75,812 | -$42,397 | 85% |
| IRLO10 |  | build + 2x | $323,464 | -$76,794 | -$75,121 | -$42,397 | 85% |
| IRLO10 |  | build + 3x | $331,323 | -$76,563 | -$74,430 | -$42,397 | 84% |
| IRLO10 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO10 |  | build + 1x | $499,654 | -$106,762 | -$75,812 | -$42,397 | 86% |
| IRLO10 |  | build + 2x | $512,709 | -$105,656 | -$75,121 | -$42,397 | 86% |
| IRLO10 |  | build + 3x | $525,763 | -$104,550 | -$74,430 | -$42,397 | 86% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $461 |
| 4 | 2025-10-14 | -$26,713 | $0 |
| 5 | 2024-08-05 | -$25,152 | $0 |
| 6 | 2024-12-20 | -$23,920 | $0 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $0 |
| 9 | 2026-01-21 | -$20,097 | $230 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRNP01 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $43,180, max DD -$16,408, worst week -$7,618, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $17,888 (5% offset), negative in 1 of 10. 20 worst days: candidate -$2,196 on build -$291,707 (negative on 1 of 20). 10 worst weeks: candidate $1,889 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP01 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP01 |  | build + 1x | $148,671 | -$11,377 | -$2,974 | -$6,593 | 48% |
| IRNP01 |  | build + 2x | $151,528 | -$12,877 | -$2,743 | -$8,092 | 46% |
| IRNP01 |  | build + 3x | $154,385 | -$14,376 | -$2,513 | -$9,592 | 45% |
| IRNP01 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP01 |  | build + 1x | $207,329 | -$47,595 | -$13,487 | -$20,482 | 64% |
| IRNP01 |  | build + 2x | $218,790 | -$43,449 | -$13,257 | -$20,482 | 62% |
| IRNP01 |  | build + 3x | $230,250 | -$39,303 | -$13,026 | -$20,482 | 61% |
| IRNP01 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP01 |  | build + 1x | $501,172 | -$37,759 | -$18,045 | -$20,852 | 72% |
| IRNP01 |  | build + 2x | $508,209 | -$41,528 | -$19,104 | -$20,852 | 71% |
| IRNP01 |  | build + 3x | $515,246 | -$53,719 | -$20,162 | -$23,687 | 71% |
| IRNP01 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP01 |  | build + 1x | $396,480 | -$56,001 | -$31,817 | -$28,640 | 74% |
| IRNP01 |  | build + 2x | $432,623 | -$55,175 | -$30,896 | -$28,640 | 72% |
| IRNP01 |  | build + 3x | $468,766 | -$55,175 | -$29,974 | -$28,640 | 71% |
| IRNP01 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP01 |  | build + 1x | $897,652 | -$56,001 | -$31,817 | -$28,640 | 73% |
| IRNP01 |  | build + 2x | $940,832 | -$55,175 | -$30,896 | -$28,640 | 72% |
| IRNP01 |  | build + 3x | $984,012 | -$55,175 | -$29,974 | -$28,640 | 71% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $0 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $0 |
| 6 | 2024-04-04 | -$15,393 | $0 |
| 7 | 2025-05-15 | -$14,830 | $461 |
| 8 | 2025-05-30 | -$14,249 | $230 |
| 9 | 2025-04-02 | -$12,753 | $691 |
| 10 | 2023-09-22 | -$12,364 | $230 |

### IRNP02 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $32,741, max DD -$10,099, worst week -$5,418, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $802 (0% offset), negative in 2 of 10. 20 worst days: candidate -$3,737 on build -$291,707 (negative on 1 of 20). 10 worst weeks: candidate $772 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP02 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP02 |  | build + 1x | $148,913 | -$10,660 | -$2,603 | -$5,602 | 48% |
| IRNP02 |  | build + 2x | $152,012 | -$10,359 | -$2,001 | -$5,602 | 48% |
| IRNP02 |  | build + 3x | $155,111 | -$10,326 | -$1,400 | -$5,602 | 42% |
| IRNP02 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP02 |  | build + 1x | $203,891 | -$50,575 | -$13,266 | -$20,482 | 65% |
| IRNP02 |  | build + 2x | $211,914 | -$49,409 | -$13,379 | -$20,482 | 64% |
| IRNP02 |  | build + 3x | $219,937 | -$48,243 | -$14,318 | -$20,482 | 60% |
| IRNP02 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP02 |  | build + 1x | $519,204 | -$38,150 | -$16,385 | -$20,852 | 69% |
| IRNP02 |  | build + 2x | $544,273 | -$37,849 | -$15,784 | -$20,852 | 69% |
| IRNP02 |  | build + 3x | $569,343 | -$37,548 | -$18,428 | -$20,852 | 69% |
| IRNP02 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP02 |  | build + 1x | $368,010 | -$59,965 | -$32,287 | -$28,640 | 75% |
| IRNP02 |  | build + 2x | $375,681 | -$64,754 | -$31,836 | -$28,640 | 75% |
| IRNP02 |  | build + 3x | $383,353 | -$69,544 | -$31,385 | -$28,640 | 74% |
| IRNP02 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP02 |  | build + 1x | $887,213 | -$59,965 | -$32,287 | -$28,640 | 72% |
| IRNP02 |  | build + 2x | $919,955 | -$64,754 | -$31,836 | -$28,640 | 72% |
| IRNP02 |  | build + 3x | $952,696 | -$69,544 | -$31,385 | -$28,640 | 71% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $0 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $451 |
| 6 | 2024-04-04 | -$15,393 | $0 |
| 7 | 2025-05-15 | -$14,830 | $0 |
| 8 | 2025-05-30 | -$14,249 | $301 |
| 9 | 2025-04-02 | -$12,753 | $150 |
| 10 | 2023-09-22 | -$12,364 | $0 |

### IRNP03 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $29,210, max DD -$6,383, worst week -$5,719, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $4,806 (1% offset), negative in 2 of 10. 20 worst days: candidate $1,503 on build -$291,707 (negative on 0 of 20). 10 worst weeks: candidate -$3,164 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP03 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP03 |  | build + 1x | $149,624 | -$10,510 | -$2,753 | -$5,301 | 46% |
| IRNP03 |  | build + 2x | $153,435 | -$10,059 | -$2,302 | -$5,000 | 45% |
| IRNP03 |  | build + 3x | $157,246 | -$9,608 | -$1,851 | -$4,785 | 45% |
| IRNP03 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP03 |  | build + 1x | $204,189 | -$50,087 | -$12,966 | -$20,482 | 64% |
| IRNP03 |  | build + 2x | $212,509 | -$48,433 | -$12,214 | -$20,482 | 63% |
| IRNP03 |  | build + 3x | $220,829 | -$46,780 | -$11,754 | -$20,482 | 61% |
| IRNP03 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP03 |  | build + 1x | $508,105 | -$37,699 | -$16,686 | -$20,852 | 70% |
| IRNP03 |  | build + 2x | $522,075 | -$36,947 | -$16,385 | -$20,852 | 71% |
| IRNP03 |  | build + 3x | $536,045 | -$36,196 | -$16,084 | -$21,382 | 71% |
| IRNP03 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP03 |  | build + 1x | $375,577 | -$57,394 | -$32,438 | -$28,640 | 74% |
| IRNP03 |  | build + 2x | $390,817 | -$59,614 | -$32,137 | -$28,640 | 74% |
| IRNP03 |  | build + 3x | $406,056 | -$61,833 | -$37,023 | -$28,640 | 74% |
| IRNP03 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP03 |  | build + 1x | $883,682 | -$57,394 | -$32,438 | -$28,640 | 72% |
| IRNP03 |  | build + 2x | $912,891 | -$59,614 | -$32,137 | -$28,640 | 73% |
| IRNP03 |  | build + 3x | $942,101 | -$61,833 | -$37,023 | -$28,640 | 73% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $0 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $150 |
| 6 | 2024-04-04 | -$15,393 | $150 |
| 7 | 2025-05-15 | -$14,830 | $301 |
| 8 | 2025-05-30 | -$14,249 | $150 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $150 |

### IRNP04 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $29,210, max DD -$6,383, worst week -$5,719, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $4,806 (1% offset), negative in 2 of 10. 20 worst days: candidate $1,503 on build -$291,707 (negative on 0 of 20). 10 worst weeks: candidate -$3,164 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP04 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP04 |  | build + 1x | $149,624 | -$10,510 | -$2,753 | -$5,301 | 46% |
| IRNP04 |  | build + 2x | $153,435 | -$10,059 | -$2,302 | -$5,000 | 45% |
| IRNP04 |  | build + 3x | $157,246 | -$9,608 | -$1,851 | -$4,785 | 45% |
| IRNP04 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP04 |  | build + 1x | $204,189 | -$50,087 | -$12,966 | -$20,482 | 64% |
| IRNP04 |  | build + 2x | $212,509 | -$48,433 | -$12,214 | -$20,482 | 63% |
| IRNP04 |  | build + 3x | $220,829 | -$46,780 | -$11,754 | -$20,482 | 61% |
| IRNP04 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP04 |  | build + 1x | $508,105 | -$37,699 | -$16,686 | -$20,852 | 70% |
| IRNP04 |  | build + 2x | $522,075 | -$36,947 | -$16,385 | -$20,852 | 71% |
| IRNP04 |  | build + 3x | $536,045 | -$36,196 | -$16,084 | -$21,382 | 71% |
| IRNP04 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP04 |  | build + 1x | $375,577 | -$57,394 | -$32,438 | -$28,640 | 74% |
| IRNP04 |  | build + 2x | $390,817 | -$59,614 | -$32,137 | -$28,640 | 74% |
| IRNP04 |  | build + 3x | $406,056 | -$61,833 | -$37,023 | -$28,640 | 74% |
| IRNP04 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP04 |  | build + 1x | $883,682 | -$57,394 | -$32,438 | -$28,640 | 72% |
| IRNP04 |  | build + 2x | $912,891 | -$59,614 | -$32,137 | -$28,640 | 73% |
| IRNP04 |  | build + 3x | $942,101 | -$61,833 | -$37,023 | -$28,640 | 73% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $0 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $150 |
| 6 | 2024-04-04 | -$15,393 | $150 |
| 7 | 2025-05-15 | -$14,830 | $301 |
| 8 | 2025-05-30 | -$14,249 | $150 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $150 |

### IRNP05 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $9,484, max DD -$28,343, worst week -$6,428, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $3,867 (1% offset), negative in 3 of 10. 20 worst days: candidate -$7,642 on build -$291,707 (negative on 2 of 20). 10 worst weeks: candidate $1,795 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP05 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP05 |  | build + 1x | $149,428 | -$10,660 | -$2,753 | -$5,451 | 46% |
| IRNP05 |  | build + 2x | $153,043 | -$10,359 | -$2,302 | -$5,699 | 42% |
| IRNP05 |  | build + 3x | $156,657 | -$10,059 | -$1,851 | -$8,548 | 40% |
| IRNP05 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP05 |  | build + 1x | $208,202 | -$47,982 | -$13,417 | -$20,482 | 63% |
| IRNP05 |  | build + 2x | $220,535 | -$44,224 | -$13,116 | -$20,482 | 60% |
| IRNP05 |  | build + 3x | $232,868 | -$40,466 | -$12,815 | -$20,482 | 59% |
| IRNP05 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP05 |  | build + 1x | $495,518 | -$36,797 | -$15,934 | -$20,401 | 70% |
| IRNP05 |  | build + 2x | $496,901 | -$35,143 | -$15,193 | -$20,739 | 70% |
| IRNP05 |  | build + 3x | $498,285 | -$34,209 | -$18,702 | -$25,669 | 71% |
| IRNP05 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP05 |  | build + 1x | $368,439 | -$63,243 | -$31,987 | -$28,489 | 75% |
| IRNP05 |  | build + 2x | $376,540 | -$71,310 | -$31,235 | -$34,121 | 74% |
| IRNP05 |  | build + 3x | $384,640 | -$79,378 | -$30,483 | -$39,990 | 74% |
| IRNP05 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP05 |  | build + 1x | $863,956 | -$63,243 | -$31,987 | -$28,489 | 72% |
| IRNP05 |  | build + 2x | $873,441 | -$71,310 | -$31,235 | -$34,121 | 72% |
| IRNP05 |  | build + 3x | $882,925 | -$79,378 | -$30,483 | -$39,990 | 73% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $150 |
| 2 | 2025-07-31 | -$22,382 | -$5,869 |
| 3 | 2024-07-18 | -$20,852 | $451 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $150 |
| 6 | 2024-04-04 | -$15,393 | $150 |
| 7 | 2025-05-15 | -$14,830 | $150 |
| 8 | 2025-05-30 | -$14,249 | $451 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $301 |

### IRNP06 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $36,295, max DD -$14,769, worst week -$7,917, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $5,361 (1% offset), negative in 4 of 10. 20 worst days: candidate -$12,378 on build -$291,707 (negative on 4 of 20). 10 worst weeks: candidate -$3,888 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP06 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP06 |  | build + 1x | $151,588 | -$10,059 | -$1,789 | -$5,151 | 46% |
| IRNP06 |  | build + 2x | $157,362 | -$9,878 | -$374 | -$5,094 | 42% |
| IRNP06 |  | build + 3x | $163,136 | -$9,878 | $1,041 | -$5,094 | 42% |
| IRNP06 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP06 |  | build + 1x | $210,236 | -$49,310 | -$13,567 | -$20,482 | 63% |
| IRNP06 |  | build + 2x | $224,603 | -$46,881 | -$13,417 | -$20,482 | 60% |
| IRNP06 |  | build + 3x | $238,970 | -$44,451 | -$13,266 | -$20,482 | 59% |
| IRNP06 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP06 |  | build + 1x | $507,031 | -$37,999 | -$18,464 | -$20,852 | 71% |
| IRNP06 |  | build + 2x | $519,927 | -$37,548 | -$19,942 | -$23,007 | 72% |
| IRNP06 |  | build + 3x | $532,824 | -$40,918 | -$21,421 | -$28,576 | 72% |
| IRNP06 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP06 |  | build + 1x | $383,736 | -$60,360 | -$32,344 | -$28,038 | 74% |
| IRNP06 |  | build + 2x | $407,134 | -$65,545 | -$31,951 | -$27,437 | 72% |
| IRNP06 |  | build + 3x | $430,532 | -$70,730 | -$33,102 | -$26,836 | 73% |
| IRNP06 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP06 |  | build + 1x | $890,767 | -$60,360 | -$32,344 | -$28,038 | 73% |
| IRNP06 |  | build + 2x | $927,061 | -$65,545 | -$31,951 | -$27,437 | 72% |
| IRNP06 |  | build + 3x | $963,356 | -$70,730 | -$33,102 | -$28,576 | 73% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $601 |
| 2 | 2025-07-31 | -$22,382 | $451 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | -$2,079 |
| 6 | 2024-04-04 | -$15,393 | $150 |
| 7 | 2025-05-15 | -$14,830 | $301 |
| 8 | 2025-05-30 | -$14,249 | $601 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $150 |

### IRNP07 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $20,400, max DD -$13,278, worst week -$13,278, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made -$4,481 (-1% offset), negative in 4 of 10. 20 worst days: candidate $188 on build -$291,707 (negative on 2 of 20). 10 worst weeks: candidate $2,923 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP07 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP07 |  | build + 1x | $149,831 | -$11,169 | -$2,661 | -$6,261 | 46% |
| IRNP07 |  | build + 2x | $153,847 | -$11,378 | -$2,117 | -$6,920 | 45% |
| IRNP07 |  | build + 3x | $157,864 | -$11,586 | -$1,574 | -$7,580 | 38% |
| IRNP07 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP07 |  | build + 1x | $205,152 | -$49,185 | -$13,717 | -$20,182 | 64% |
| IRNP07 |  | build + 2x | $214,435 | -$46,630 | -$13,717 | -$19,881 | 62% |
| IRNP07 |  | build + 3x | $223,718 | -$44,074 | -$13,717 | -$19,581 | 59% |
| IRNP07 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP07 |  | build + 1x | $496,295 | -$40,638 | -$18,401 | -$23,641 | 72% |
| IRNP07 |  | build + 2x | $498,455 | -$42,826 | -$21,040 | -$26,430 | 72% |
| IRNP07 |  | build + 3x | $500,616 | -$45,014 | -$28,802 | -$29,219 | 73% |
| IRNP07 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP07 |  | build + 1x | $378,577 | -$66,568 | -$31,836 | -$28,339 | 75% |
| IRNP07 |  | build + 2x | $396,816 | -$73,910 | -$30,934 | -$28,038 | 74% |
| IRNP07 |  | build + 3x | $415,055 | -$81,253 | -$36,646 | -$27,738 | 73% |
| IRNP07 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP07 |  | build + 1x | $874,872 | -$66,568 | -$31,836 | -$28,339 | 73% |
| IRNP07 |  | build + 2x | $895,271 | -$73,910 | -$30,934 | -$28,038 | 73% |
| IRNP07 |  | build + 3x | $915,671 | -$81,253 | -$36,646 | -$29,219 | 73% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $301 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | -$2,789 |
| 4 | 2026-07-02 | -$20,482 | $301 |
| 5 | 2024-05-23 | -$16,485 | $301 |
| 6 | 2024-04-04 | -$15,393 | $601 |
| 7 | 2025-05-15 | -$14,830 | $0 |
| 8 | 2025-05-30 | -$14,249 | $451 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $451 |

### IRNP08 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $29,809, max DD -$18,636, worst week -$5,869, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $4,131 (1% offset), negative in 4 of 10. 20 worst days: candidate $1,654 on build -$291,707 (negative on 0 of 20). 10 worst weeks: candidate $5,862 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP08 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP08 |  | build + 1x | $149,722 | -$10,660 | -$2,903 | -$5,451 | 46% |
| IRNP08 |  | build + 2x | $153,631 | -$10,359 | -$2,603 | -$5,301 | 46% |
| IRNP08 |  | build + 3x | $157,539 | -$10,059 | -$2,302 | -$5,151 | 45% |
| IRNP08 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP08 |  | build + 1x | $204,391 | -$47,080 | -$12,665 | -$20,482 | 64% |
| IRNP08 |  | build + 2x | $212,914 | -$42,421 | -$12,656 | -$20,482 | 63% |
| IRNP08 |  | build + 3x | $221,437 | -$37,761 | -$12,656 | -$20,482 | 62% |
| IRNP08 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP08 |  | build + 1x | $496,473 | -$38,549 | -$16,535 | -$20,701 | 71% |
| IRNP08 |  | build + 2x | $498,812 | -$38,855 | -$16,084 | -$21,178 | 73% |
| IRNP08 |  | build + 3x | $501,152 | -$49,626 | -$15,633 | -$27,198 | 73% |
| IRNP08 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP08 |  | build + 1x | $387,807 | -$59,232 | -$32,588 | -$28,640 | 74% |
| IRNP08 |  | build + 2x | $415,277 | -$59,239 | -$32,438 | -$28,640 | 73% |
| IRNP08 |  | build + 3x | $442,746 | -$59,246 | -$32,287 | -$28,640 | 72% |
| IRNP08 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP08 |  | build + 1x | $884,281 | -$59,232 | -$32,588 | -$28,640 | 73% |
| IRNP08 |  | build + 2x | $914,089 | -$59,239 | -$32,438 | -$28,640 | 73% |
| IRNP08 |  | build + 3x | $943,898 | -$59,246 | -$32,287 | -$28,640 | 73% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $0 |
| 2 | 2025-07-31 | -$22,382 | $301 |
| 3 | 2024-07-18 | -$20,852 | $150 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $0 |
| 6 | 2024-04-04 | -$15,393 | $150 |
| 7 | 2025-05-15 | -$14,830 | $0 |
| 8 | 2025-05-30 | -$14,249 | $0 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $150 |

### IRNP09 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $16,524, max DD -$15,702, worst week -$7,987, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $12,454 (3% offset), negative in 0 of 10. 20 worst days: candidate -$6,003 on build -$291,707 (negative on 3 of 20). 10 worst weeks: candidate $4,343 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP09 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP09 |  | build + 1x | $149,394 | -$10,810 | -$2,753 | -$5,451 | 46% |
| IRNP09 |  | build + 2x | $152,974 | -$10,660 | -$2,302 | -$5,301 | 43% |
| IRNP09 |  | build + 3x | $156,554 | -$10,510 | -$1,851 | -$5,151 | 42% |
| IRNP09 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP09 |  | build + 1x | $205,011 | -$50,087 | -$13,567 | -$20,482 | 64% |
| IRNP09 |  | build + 2x | $214,152 | -$48,433 | -$13,417 | -$20,482 | 60% |
| IRNP09 |  | build + 3x | $223,294 | -$46,780 | -$13,266 | -$20,482 | 60% |
| IRNP09 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP09 |  | build + 1x | $499,626 | -$37,248 | -$16,084 | -$21,262 | 71% |
| IRNP09 |  | build + 2x | $505,117 | -$36,045 | -$23,545 | -$27,132 | 71% |
| IRNP09 |  | build + 3x | $510,608 | -$37,245 | -$31,533 | -$33,001 | 71% |
| IRNP09 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP09 |  | build + 1x | $371,370 | -$55,317 | -$32,137 | -$28,489 | 75% |
| IRNP09 |  | build + 2x | $382,403 | -$53,371 | -$31,536 | -$28,339 | 74% |
| IRNP09 |  | build + 3x | $393,435 | -$52,469 | -$30,934 | -$28,189 | 74% |
| IRNP09 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP09 |  | build + 1x | $870,996 | -$55,317 | -$32,137 | -$28,489 | 73% |
| IRNP09 |  | build + 2x | $887,520 | -$53,371 | -$31,536 | -$28,339 | 73% |
| IRNP09 |  | build + 3x | $904,043 | -$52,469 | -$31,533 | -$33,001 | 73% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $150 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | $601 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $301 |
| 6 | 2024-04-04 | -$15,393 | -$5,869 |
| 7 | 2025-05-15 | -$14,830 | -$1,369 |
| 8 | 2025-05-30 | -$14,249 | $150 |
| 9 | 2025-04-02 | -$12,753 | $150 |
| 10 | 2023-09-22 | -$12,364 | -$1,169 |

### IRNP10 (NP session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $36,034, max DD -$17,464, worst week -$11,419, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $13,228 (3% offset), negative in 4 of 10. 20 worst days: candidate -$2,523 on build -$291,707 (negative on 2 of 20). 10 worst weeks: candidate $2,581 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP10 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP10 |  | build + 1x | $149,014 | -$11,720 | -$3,653 | -$6,981 | 42% |
| IRNP10 |  | build + 2x | $152,214 | -$13,391 | -$4,101 | -$8,361 | 38% |
| IRNP10 |  | build + 3x | $155,414 | -$18,570 | -$4,550 | -$9,741 | 40% |
| IRNP10 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP10 |  | build + 1x | $208,378 | -$46,775 | -$13,407 | -$20,172 | 60% |
| IRNP10 |  | build + 2x | $220,888 | -$41,810 | -$13,097 | -$19,862 | 58% |
| IRNP10 |  | build + 3x | $233,397 | -$36,845 | -$12,786 | -$19,552 | 58% |
| IRNP10 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP10 |  | build + 1x | $499,881 | -$38,099 | -$18,185 | -$20,893 | 71% |
| IRNP10 |  | build + 2x | $505,627 | -$38,629 | -$19,384 | -$26,392 | 71% |
| IRNP10 |  | build + 3x | $511,374 | -$47,216 | -$23,138 | -$31,892 | 71% |
| IRNP10 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP10 |  | build + 1x | $390,625 | -$55,422 | -$34,221 | -$28,019 | 73% |
| IRNP10 |  | build + 2x | $420,912 | -$55,670 | -$37,879 | -$27,398 | 72% |
| IRNP10 |  | build + 3x | $451,199 | -$55,917 | -$41,538 | -$26,778 | 71% |
| IRNP10 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP10 |  | build + 1x | $890,506 | -$55,422 | -$34,221 | -$28,019 | 72% |
| IRNP10 |  | build + 2x | $926,539 | -$55,670 | -$37,879 | -$27,398 | 72% |
| IRNP10 |  | build + 3x | $962,573 | -$55,917 | -$41,538 | -$31,892 | 71% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $621 |
| 2 | 2025-07-31 | -$22,382 | $621 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $310 |
| 5 | 2024-05-23 | -$16,485 | $310 |
| 6 | 2024-04-04 | -$15,393 | -$5,500 |
| 7 | 2025-05-15 | -$14,830 | $310 |
| 8 | 2025-05-30 | -$14,249 | $310 |
| 9 | 2025-04-02 | -$12,753 | $621 |
| 10 | 2023-09-22 | -$12,364 | $310 |

### IRNY01 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $37,826, max DD -$10,305, worst week -$5,569, worst day -$5,869.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,045 (1% offset), negative in 1 of 10. 20 worst days: candidate -$1,177 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,530 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY01 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY01 |  | build + 1x | $236,734 | -$81,071 | -$44,583 | -$40,235 | 65% |
| IRNY01 |  | build + 2x | $240,642 | -$80,620 | -$44,282 | -$40,235 | 65% |
| IRNY01 |  | build + 3x | $244,550 | -$80,169 | -$43,982 | -$40,235 | 65% |
| IRNY01 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY01 |  | build + 1x | $851,337 | -$81,071 | -$44,583 | -$40,235 | 61% |
| IRNY01 |  | build + 2x | $862,160 | -$80,620 | -$44,282 | -$40,235 | 61% |
| IRNY01 |  | build + 3x | $872,983 | -$80,169 | -$43,982 | -$40,235 | 61% |
| IRNY01 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY01 |  | build + 1x | $1,025,122 | -$122,658 | -$56,582 | -$39,202 | 82% |
| IRNY01 |  | build + 2x | $1,038,526 | -$121,305 | -$56,281 | -$39,202 | 81% |
| IRNY01 |  | build + 3x | $1,051,929 | -$119,952 | -$55,980 | -$39,202 | 81% |
| IRNY01 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY01 |  | build + 1x | $1,350,897 | -$123,058 | -$70,045 | -$45,848 | 79% |
| IRNY01 |  | build + 2x | $1,375,319 | -$125,444 | -$69,594 | -$45,697 | 78% |
| IRNY01 |  | build + 3x | $1,399,742 | -$127,830 | -$69,143 | -$45,547 | 78% |
| IRNY01 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY01 |  | build + 1x | $2,376,019 | -$123,058 | -$70,045 | -$45,848 | 81% |
| IRNY01 |  | build + 2x | $2,413,845 | -$125,444 | -$69,594 | -$45,697 | 80% |
| IRNY01 |  | build + 3x | $2,451,671 | -$127,830 | -$69,143 | -$45,547 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $150 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $0 |
| 4 | 2024-10-04 | -$39,202 | $0 |
| 5 | 2026-06-24 | -$37,442 | $150 |
| 6 | 2024-10-23 | -$36,956 | $0 |
| 7 | 2026-09-25 | -$36,638 | $150 |
| 8 | 2026-08-05 | -$36,065 | $150 |
| 9 | 2026-03-24 | -$35,987 | $150 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY02 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $37,826, max DD -$10,305, worst week -$5,569, worst day -$5,869.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,045 (1% offset), negative in 1 of 10. 20 worst days: candidate -$1,177 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,530 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY02 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY02 |  | build + 1x | $236,734 | -$81,071 | -$44,583 | -$40,235 | 65% |
| IRNY02 |  | build + 2x | $240,642 | -$80,620 | -$44,282 | -$40,235 | 65% |
| IRNY02 |  | build + 3x | $244,550 | -$80,169 | -$43,982 | -$40,235 | 65% |
| IRNY02 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY02 |  | build + 1x | $851,337 | -$81,071 | -$44,583 | -$40,235 | 61% |
| IRNY02 |  | build + 2x | $862,160 | -$80,620 | -$44,282 | -$40,235 | 61% |
| IRNY02 |  | build + 3x | $872,983 | -$80,169 | -$43,982 | -$40,235 | 61% |
| IRNY02 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY02 |  | build + 1x | $1,025,122 | -$122,658 | -$56,582 | -$39,202 | 82% |
| IRNY02 |  | build + 2x | $1,038,526 | -$121,305 | -$56,281 | -$39,202 | 81% |
| IRNY02 |  | build + 3x | $1,051,929 | -$119,952 | -$55,980 | -$39,202 | 81% |
| IRNY02 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY02 |  | build + 1x | $1,350,897 | -$123,058 | -$70,045 | -$45,848 | 79% |
| IRNY02 |  | build + 2x | $1,375,319 | -$125,444 | -$69,594 | -$45,697 | 78% |
| IRNY02 |  | build + 3x | $1,399,742 | -$127,830 | -$69,143 | -$45,547 | 78% |
| IRNY02 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY02 |  | build + 1x | $2,376,019 | -$123,058 | -$70,045 | -$45,848 | 81% |
| IRNY02 |  | build + 2x | $2,413,845 | -$125,444 | -$69,594 | -$45,697 | 80% |
| IRNY02 |  | build + 3x | $2,451,671 | -$127,830 | -$69,143 | -$45,547 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $150 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $0 |
| 4 | 2024-10-04 | -$39,202 | $0 |
| 5 | 2026-06-24 | -$37,442 | $150 |
| 6 | 2024-10-23 | -$36,956 | $0 |
| 7 | 2026-09-25 | -$36,638 | $150 |
| 8 | 2026-08-05 | -$36,065 | $150 |
| 9 | 2026-03-24 | -$35,987 | $150 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY03 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $37,826, max DD -$10,305, worst week -$5,569, worst day -$5,869.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,045 (1% offset), negative in 1 of 10. 20 worst days: candidate -$1,177 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,530 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY03 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY03 |  | build + 1x | $236,734 | -$81,071 | -$44,583 | -$40,235 | 65% |
| IRNY03 |  | build + 2x | $240,642 | -$80,620 | -$44,282 | -$40,235 | 65% |
| IRNY03 |  | build + 3x | $244,550 | -$80,169 | -$43,982 | -$40,235 | 65% |
| IRNY03 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY03 |  | build + 1x | $851,337 | -$81,071 | -$44,583 | -$40,235 | 61% |
| IRNY03 |  | build + 2x | $862,160 | -$80,620 | -$44,282 | -$40,235 | 61% |
| IRNY03 |  | build + 3x | $872,983 | -$80,169 | -$43,982 | -$40,235 | 61% |
| IRNY03 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY03 |  | build + 1x | $1,025,122 | -$122,658 | -$56,582 | -$39,202 | 82% |
| IRNY03 |  | build + 2x | $1,038,526 | -$121,305 | -$56,281 | -$39,202 | 81% |
| IRNY03 |  | build + 3x | $1,051,929 | -$119,952 | -$55,980 | -$39,202 | 81% |
| IRNY03 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY03 |  | build + 1x | $1,350,897 | -$123,058 | -$70,045 | -$45,848 | 79% |
| IRNY03 |  | build + 2x | $1,375,319 | -$125,444 | -$69,594 | -$45,697 | 78% |
| IRNY03 |  | build + 3x | $1,399,742 | -$127,830 | -$69,143 | -$45,547 | 78% |
| IRNY03 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY03 |  | build + 1x | $2,376,019 | -$123,058 | -$70,045 | -$45,848 | 81% |
| IRNY03 |  | build + 2x | $2,413,845 | -$125,444 | -$69,594 | -$45,697 | 80% |
| IRNY03 |  | build + 3x | $2,451,671 | -$127,830 | -$69,143 | -$45,547 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $150 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $0 |
| 4 | 2024-10-04 | -$39,202 | $0 |
| 5 | 2026-06-24 | -$37,442 | $150 |
| 6 | 2024-10-23 | -$36,956 | $0 |
| 7 | 2026-09-25 | -$36,638 | $150 |
| 8 | 2026-08-05 | -$36,065 | $150 |
| 9 | 2026-03-24 | -$35,987 | $150 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY04 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $37,826, max DD -$10,305, worst week -$5,569, worst day -$5,869.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,045 (1% offset), negative in 1 of 10. 20 worst days: candidate -$1,177 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,530 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY04 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY04 |  | build + 1x | $236,734 | -$81,071 | -$44,583 | -$40,235 | 65% |
| IRNY04 |  | build + 2x | $240,642 | -$80,620 | -$44,282 | -$40,235 | 65% |
| IRNY04 |  | build + 3x | $244,550 | -$80,169 | -$43,982 | -$40,235 | 65% |
| IRNY04 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY04 |  | build + 1x | $851,337 | -$81,071 | -$44,583 | -$40,235 | 61% |
| IRNY04 |  | build + 2x | $862,160 | -$80,620 | -$44,282 | -$40,235 | 61% |
| IRNY04 |  | build + 3x | $872,983 | -$80,169 | -$43,982 | -$40,235 | 61% |
| IRNY04 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY04 |  | build + 1x | $1,025,122 | -$122,658 | -$56,582 | -$39,202 | 82% |
| IRNY04 |  | build + 2x | $1,038,526 | -$121,305 | -$56,281 | -$39,202 | 81% |
| IRNY04 |  | build + 3x | $1,051,929 | -$119,952 | -$55,980 | -$39,202 | 81% |
| IRNY04 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY04 |  | build + 1x | $1,350,897 | -$123,058 | -$70,045 | -$45,848 | 79% |
| IRNY04 |  | build + 2x | $1,375,319 | -$125,444 | -$69,594 | -$45,697 | 78% |
| IRNY04 |  | build + 3x | $1,399,742 | -$127,830 | -$69,143 | -$45,547 | 78% |
| IRNY04 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY04 |  | build + 1x | $2,376,019 | -$123,058 | -$70,045 | -$45,848 | 81% |
| IRNY04 |  | build + 2x | $2,413,845 | -$125,444 | -$69,594 | -$45,697 | 80% |
| IRNY04 |  | build + 3x | $2,451,671 | -$127,830 | -$69,143 | -$45,547 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $150 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $0 |
| 4 | 2024-10-04 | -$39,202 | $0 |
| 5 | 2026-06-24 | -$37,442 | $150 |
| 6 | 2024-10-23 | -$36,956 | $0 |
| 7 | 2026-09-25 | -$36,638 | $150 |
| 8 | 2026-08-05 | -$36,065 | $150 |
| 9 | 2026-03-24 | -$35,987 | $150 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY05 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $42,248, max DD -$11,829, worst week -$6,258, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $1,298 (0% offset), negative in 5 of 10. 20 worst days: candidate -$201 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate -$289 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY05 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY05 |  | build + 1x | $241,615 | -$81,498 | -$44,860 | -$40,235 | 65% |
| IRNY05 |  | build + 2x | $250,406 | -$81,475 | -$44,836 | -$40,235 | 65% |
| IRNY05 |  | build + 3x | $259,196 | -$81,451 | -$44,813 | -$40,235 | 65% |
| IRNY05 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY05 |  | build + 1x | $855,650 | -$81,498 | -$44,860 | -$40,235 | 61% |
| IRNY05 |  | build + 2x | $870,787 | -$81,475 | -$44,836 | -$40,235 | 61% |
| IRNY05 |  | build + 3x | $885,923 | -$81,451 | -$44,813 | -$40,235 | 61% |
| IRNY05 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY05 |  | build + 1x | $1,023,136 | -$125,584 | -$57,329 | -$42,976 | 82% |
| IRNY05 |  | build + 2x | $1,034,553 | -$127,157 | -$60,337 | -$48,996 | 83% |
| IRNY05 |  | build + 3x | $1,045,971 | -$128,730 | -$63,345 | -$55,015 | 82% |
| IRNY05 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY05 |  | build + 1x | $1,357,305 | -$122,634 | -$71,215 | -$45,707 | 78% |
| IRNY05 |  | build + 2x | $1,388,135 | -$124,597 | -$71,933 | -$45,416 | 78% |
| IRNY05 |  | build + 3x | $1,418,966 | -$126,560 | -$72,652 | -$45,125 | 78% |
| IRNY05 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY05 |  | build + 1x | $2,380,440 | -$125,584 | -$71,215 | -$45,707 | 80% |
| IRNY05 |  | build + 2x | $2,422,688 | -$127,157 | -$71,933 | -$48,996 | 80% |
| IRNY05 |  | build + 3x | $2,464,937 | -$128,730 | -$72,652 | -$55,015 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $291 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $0 |
| 4 | 2024-10-04 | -$39,202 | $0 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | -$6,020 |
| 7 | 2026-09-25 | -$36,638 | $0 |
| 8 | 2026-08-05 | -$36,065 | $921 |
| 9 | 2026-03-24 | -$35,987 | $230 |
| 10 | 2026-02-20 | -$35,159 | $230 |

### IRNY06 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $28,721, max DD -$11,746, worst week -$7,039, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $19,034 (2% offset), negative in 1 of 10. 20 worst days: candidate $2,121 on build -$708,761 (negative on 2 of 20). 10 worst weeks: candidate $6,426 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY06 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY06 |  | build + 1x | $237,232 | -$79,868 | -$44,132 | -$40,085 | 65% |
| IRNY06 |  | build + 2x | $241,639 | -$78,215 | -$43,380 | -$39,934 | 65% |
| IRNY06 |  | build + 3x | $246,046 | -$76,561 | -$42,629 | -$39,784 | 63% |
| IRNY06 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY06 |  | build + 1x | $851,347 | -$79,868 | -$44,132 | -$40,085 | 61% |
| IRNY06 |  | build + 2x | $862,179 | -$78,215 | -$43,380 | -$39,934 | 61% |
| IRNY06 |  | build + 3x | $873,012 | -$76,561 | -$42,629 | -$39,784 | 60% |
| IRNY06 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY06 |  | build + 1x | $1,018,417 | -$122,177 | -$56,131 | -$38,751 | 82% |
| IRNY06 |  | build + 2x | $1,025,115 | -$120,342 | -$55,379 | -$40,786 | 82% |
| IRNY06 |  | build + 3x | $1,031,814 | -$118,508 | -$54,628 | -$46,806 | 82% |
| IRNY06 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY06 |  | build + 1x | $1,348,497 | -$118,476 | -$70,045 | -$45,697 | 79% |
| IRNY06 |  | build + 2x | $1,370,519 | -$116,281 | -$69,594 | -$45,397 | 78% |
| IRNY06 |  | build + 3x | $1,392,542 | -$114,085 | -$69,143 | -$45,096 | 78% |
| IRNY06 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY06 |  | build + 1x | $2,366,913 | -$122,177 | -$70,045 | -$45,697 | 80% |
| IRNY06 |  | build + 2x | $2,395,635 | -$120,342 | -$69,594 | -$45,397 | 80% |
| IRNY06 |  | build + 3x | $2,424,356 | -$118,508 | -$69,143 | -$46,806 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $301 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $150 |
| 4 | 2024-10-04 | -$39,202 | $451 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | -$1,759 |
| 7 | 2026-09-25 | -$36,638 | $902 |
| 8 | 2026-08-05 | -$36,065 | -$780 |
| 9 | 2026-03-24 | -$35,987 | $0 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY07 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $46,733, max DD -$7,608, worst week -$6,969, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $11,664 (1% offset), negative in 1 of 10. 20 worst days: candidate $26 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $4,542 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY07 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY07 |  | build + 1x | $245,001 | -$79,267 | -$42,929 | -$40,085 | 65% |
| IRNY07 |  | build + 2x | $257,177 | -$77,012 | -$40,975 | -$39,934 | 63% |
| IRNY07 |  | build + 3x | $269,353 | -$74,757 | -$39,021 | -$39,784 | 62% |
| IRNY07 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY07 |  | build + 1x | $855,845 | -$79,267 | -$42,929 | -$40,085 | 61% |
| IRNY07 |  | build + 2x | $871,175 | -$77,012 | -$42,138 | -$39,934 | 60% |
| IRNY07 |  | build + 3x | $886,506 | -$74,757 | -$41,687 | -$39,784 | 60% |
| IRNY07 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY07 |  | build + 1x | $1,027,257 | -$122,959 | -$56,732 | -$39,052 | 82% |
| IRNY07 |  | build + 2x | $1,042,795 | -$121,907 | -$56,582 | -$39,886 | 81% |
| IRNY07 |  | build + 3x | $1,058,334 | -$120,854 | -$56,431 | -$42,416 | 81% |
| IRNY07 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY07 |  | build + 1x | $1,357,668 | -$120,099 | -$70,346 | -$45,848 | 79% |
| IRNY07 |  | build + 2x | $1,388,863 | -$119,527 | -$70,195 | -$45,697 | 78% |
| IRNY07 |  | build + 3x | $1,420,057 | -$118,955 | -$70,045 | -$45,547 | 77% |
| IRNY07 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY07 |  | build + 1x | $2,384,925 | -$122,959 | -$70,346 | -$45,848 | 80% |
| IRNY07 |  | build + 2x | $2,431,658 | -$121,907 | -$70,195 | -$45,697 | 80% |
| IRNY07 |  | build + 3x | $2,478,391 | -$120,854 | -$70,045 | -$45,547 | 79% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $150 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $150 |
| 4 | 2024-10-04 | -$39,202 | $150 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | $0 |
| 7 | 2026-09-25 | -$36,638 | $301 |
| 8 | 2026-08-05 | -$36,065 | $0 |
| 9 | 2026-03-24 | -$35,987 | $0 |
| 10 | 2026-02-20 | -$35,159 | $0 |

### IRNY08 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $44,534, max DD -$30,916, worst week -$6,020, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,663 (1% offset), negative in 3 of 10. 20 worst days: candidate $4,660 on build -$708,761 (negative on 0 of 20). 10 worst weeks: candidate -$1,821 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY08 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY08 |  | build + 1x | $243,197 | -$80,319 | -$43,831 | -$39,784 | 65% |
| IRNY08 |  | build + 2x | $253,569 | -$79,117 | -$42,779 | -$39,333 | 62% |
| IRNY08 |  | build + 3x | $263,941 | -$77,914 | -$41,727 | -$38,882 | 60% |
| IRNY08 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY08 |  | build + 1x | $858,552 | -$80,319 | -$43,831 | -$39,784 | 61% |
| IRNY08 |  | build + 2x | $876,591 | -$79,117 | -$42,779 | -$39,333 | 60% |
| IRNY08 |  | build + 3x | $894,629 | -$77,914 | -$41,727 | -$38,882 | 59% |
| IRNY08 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY08 |  | build + 1x | $1,016,776 | -$127,776 | -$62,902 | -$38,902 | 82% |
| IRNY08 |  | build + 2x | $1,021,834 | -$131,541 | -$68,922 | -$38,601 | 82% |
| IRNY08 |  | build + 3x | $1,026,892 | -$137,773 | -$74,941 | -$39,181 | 82% |
| IRNY08 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY08 |  | build + 1x | $1,365,950 | -$122,277 | -$69,143 | -$45,547 | 79% |
| IRNY08 |  | build + 2x | $1,405,426 | -$123,883 | -$67,790 | -$45,096 | 77% |
| IRNY08 |  | build + 3x | $1,444,902 | -$125,488 | -$66,437 | -$44,645 | 77% |
| IRNY08 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY08 |  | build + 1x | $2,382,726 | -$127,776 | -$69,143 | -$45,547 | 81% |
| IRNY08 |  | build + 2x | $2,427,260 | -$131,541 | -$68,922 | -$45,096 | 80% |
| IRNY08 |  | build + 3x | $2,471,793 | -$137,773 | -$74,941 | -$44,645 | 79% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $451 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $451 |
| 4 | 2024-10-04 | -$39,202 | $301 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | $301 |
| 7 | 2026-09-25 | -$36,638 | $150 |
| 8 | 2026-08-05 | -$36,065 | $0 |
| 9 | 2026-03-24 | -$35,987 | $0 |
| 10 | 2026-02-20 | -$35,159 | $451 |

### IRNY09 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $32,260, max DD -$8,783, worst week -$5,869, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $11,570 (1% offset), negative in 1 of 10. 20 worst days: candidate $2,856 on build -$708,761 (negative on 0 of 20). 10 worst weeks: candidate -$1,209 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY09 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY09 |  | build + 1x | $236,657 | -$80,921 | -$44,282 | -$39,934 | 65% |
| IRNY09 |  | build + 2x | $240,489 | -$80,319 | -$43,681 | -$39,634 | 66% |
| IRNY09 |  | build + 3x | $244,321 | -$79,718 | -$43,080 | -$39,333 | 65% |
| IRNY09 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY09 |  | build + 1x | $848,555 | -$80,921 | -$44,282 | -$39,934 | 61% |
| IRNY09 |  | build + 2x | $856,596 | -$80,319 | -$43,681 | -$39,634 | 62% |
| IRNY09 |  | build + 3x | $864,636 | -$79,718 | -$43,080 | -$39,333 | 61% |
| IRNY09 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY09 |  | build + 1x | $1,030,531 | -$122,207 | -$56,882 | -$38,902 | 82% |
| IRNY09 |  | build + 2x | $1,049,343 | -$120,403 | -$56,882 | -$38,601 | 81% |
| IRNY09 |  | build + 3x | $1,068,156 | -$118,599 | -$56,882 | -$39,181 | 80% |
| IRNY09 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY09 |  | build + 1x | $1,339,921 | -$120,068 | -$69,444 | -$45,697 | 79% |
| IRNY09 |  | build + 2x | $1,353,368 | -$119,465 | -$68,391 | -$45,397 | 79% |
| IRNY09 |  | build + 3x | $1,366,815 | -$123,916 | -$67,339 | -$45,096 | 79% |
| IRNY09 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY09 |  | build + 1x | $2,370,452 | -$122,207 | -$69,444 | -$45,697 | 81% |
| IRNY09 |  | build + 2x | $2,402,711 | -$120,403 | -$68,391 | -$45,397 | 80% |
| IRNY09 |  | build + 3x | $2,434,971 | -$123,916 | -$67,339 | -$45,096 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $301 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $301 |
| 4 | 2024-10-04 | -$39,202 | $301 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | $150 |
| 7 | 2026-09-25 | -$36,638 | $0 |
| 8 | 2026-08-05 | -$36,065 | $0 |
| 9 | 2026-03-24 | -$35,987 | $0 |
| 10 | 2026-02-20 | -$35,159 | $451 |

### IRNY10 (NY session build) - QUICK-SIM daily P&L at 2 lots (W-PLAN-AS 1-s sim, exact rows decide)
Candidate alone (x1): income $52,340, max DD -$14,695, worst week -$5,559, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $19,662 (2% offset), negative in 1 of 10. 20 worst days: candidate -$3,256 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $7,843 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY10 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY10 |  | build + 1x | $241,028 | -$80,140 | -$43,502 | -$40,235 | 65% |
| IRNY10 |  | build + 2x | $249,230 | -$78,758 | -$42,120 | -$40,235 | 65% |
| IRNY10 |  | build + 3x | $257,433 | -$77,376 | -$40,738 | -$40,235 | 63% |
| IRNY10 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY10 |  | build + 1x | $858,819 | -$80,140 | -$43,502 | -$40,235 | 61% |
| IRNY10 |  | build + 2x | $877,124 | -$78,758 | -$42,120 | -$40,235 | 61% |
| IRNY10 |  | build + 3x | $895,430 | -$77,376 | -$40,738 | -$40,235 | 60% |
| IRNY10 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY10 |  | build + 1x | $1,037,313 | -$121,337 | -$56,422 | -$38,972 | 82% |
| IRNY10 |  | build + 2x | $1,062,909 | -$119,592 | -$55,961 | -$38,742 | 81% |
| IRNY10 |  | build + 3x | $1,088,504 | -$122,056 | -$55,500 | -$38,511 | 81% |
| IRNY10 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY10 |  | build + 1x | $1,353,219 | -$119,295 | -$69,805 | -$45,768 | 79% |
| IRNY10 |  | build + 2x | $1,379,964 | -$117,918 | -$69,114 | -$48,026 | 79% |
| IRNY10 |  | build + 3x | $1,406,709 | -$116,541 | -$68,423 | -$54,046 | 78% |
| IRNY10 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY10 |  | build + 1x | $2,390,532 | -$121,337 | -$69,805 | -$45,768 | 80% |
| IRNY10 |  | build + 2x | $2,442,873 | -$119,592 | -$69,114 | -$48,026 | 80% |
| IRNY10 |  | build + 3x | $2,495,213 | -$122,056 | -$68,423 | -$54,046 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $230 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $0 |
| 4 | 2024-10-04 | -$39,202 | $230 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | $461 |
| 7 | 2026-09-25 | -$36,638 | $0 |
| 8 | 2026-08-05 | -$36,065 | $230 |
| 9 | 2026-03-24 | -$35,987 | -$6,020 |
| 10 | 2026-02-20 | -$35,159 | $0 |

### Selection row per candidate (rule chosen on fold A, tested on fold B)

| candidate | session | fold A: mean on build worst-decile days | p | rule (A > 0) | fold B mean | B same sign | corr(daily, build) A / B |
|---|---|---|---|---|---|---|---|
| IRAS01 | AS | $43 | 0.08 | pass | $50 | yes | 0.03 / 0.07 |
| IRAS02 | AS | -$80 | 0.98 | fail | $64 | NO | 0.11 / 0.09 |
| IRAS03 | AS | $23 | 0.45 | pass | $7 | yes | -0.02 / 0.04 |
| IRAS04 | AS | -$31 | 0.95 | fail | $108 | NO | 0.11 / 0.07 |
| IRAS05 | AS | -$31 | 0.95 | fail | $108 | NO | 0.11 / 0.07 |
| IRAS06 | AS | $43 | 0.16 | pass | $93 | yes | -0.03 / 0.06 |
| IRAS07 | AS | -$12 | 0.79 | fail | $14 | NO | 0.10 / 0.08 |
| IRAS08 | AS | $18 | 0.63 | pass | $68 | yes | 0.01 / -0.11 |
| IRAS09 | AS | $34 | 0.32 | pass | $36 | yes | -0.11 / 0.10 |
| IRAS10 | AS | $34 | 0.32 | pass | $36 | yes | -0.11 / 0.10 |
| IRLO01 | LO | -$1 | 0.58 | fail | $82 | NO | -0.02 / -0.01 |
| IRLO02 | LO | -$6 | 0.63 | fail | -$121 | yes | 0.04 / 0.07 |
| IRLO03 | LO | $195 | 0.00 | pass | $163 | yes | -0.15 / -0.03 |
| IRLO04 | LO | -$50 | 0.89 | fail | $93 | NO | 0.06 / -0.02 |
| IRLO05 | LO | -$69 | 0.81 | fail | -$3 | yes | -0.11 / 0.04 |
| IRLO06 | LO | -$161 | 0.95 | fail | -$207 | yes | 0.08 / 0.13 |
| IRLO07 | LO | -$522 | 1.00 | fail | $539 | NO | 0.26 / -0.06 |
| IRLO08 | LO | -$56 | 0.83 | fail | $99 | NO | -0.07 / -0.04 |
| IRLO09 | LO | $23 | 0.49 | pass | $74 | yes | 0.03 / -0.02 |
| IRLO10 | LO | $23 | 0.46 | pass | $55 | yes | 0.04 / -0.02 |
| IRNP01 | NP | -$93 | 0.92 | fail | $154 | NO | 0.05 / 0.02 |
| IRNP02 | NP | $62 | 0.46 | pass | -$7 | NO | 0.06 / -0.06 |
| IRNP03 | NP | $13 | 0.63 | pass | -$150 | NO | 0.00 / 0.13 |
| IRNP04 | NP | $13 | 0.63 | pass | -$150 | NO | 0.00 / 0.13 |
| IRNP05 | NP | -$12 | 0.61 | fail | -$228 | yes | -0.09 / 0.20 |
| IRNP06 | NP | -$50 | 0.78 | fail | $154 | NO | 0.05 / 0.05 |
| IRNP07 | NP | $31 | 0.44 | pass | -$32 | NO | 0.00 / 0.06 |
| IRNP08 | NP | $1 | 0.57 | pass | $157 | yes | 0.01 / 0.01 |
| IRNP09 | NP | -$82 | 0.87 | fail | -$7 | yes | 0.06 / -0.02 |
| IRNP10 | NP | -$212 | 0.98 | fail | $186 | NO | 0.11 / -0.04 |
| IRNY01 | NY | -$13 | 0.77 | fail | $22 | NO | -0.06 / 0.11 |
| IRNY02 | NY | -$13 | 0.77 | fail | $22 | NO | -0.06 / 0.11 |
| IRNY03 | NY | -$13 | 0.77 | fail | $22 | NO | -0.06 / 0.11 |
| IRNY04 | NY | -$13 | 0.77 | fail | $22 | NO | -0.06 / 0.11 |
| IRNY05 | NY | -$188 | 0.96 | fail | $65 | NO | 0.08 / 0.00 |
| IRNY06 | NY | -$20 | 0.68 | fail | $107 | NO | 0.06 / 0.05 |
| IRNY07 | NY | $15 | 0.68 | pass | -$43 | NO | 0.00 / 0.12 |
| IRNY08 | NY | -$146 | 0.93 | fail | $179 | NO | 0.05 / 0.04 |
| IRNY09 | NY | $20 | 0.65 | pass | $107 | yes | 0.03 / -0.01 |
| IRNY10 | NY | $48 | 0.54 | pass | -$182 | NO | -0.02 / 0.04 |


## 5. Honesty notes
- The picks of the KEY form and the 85% rule use fold A only; fold B is the test. Nothing here is a fitted result for the future; the episodes are 10 and 20 samples of a 42-month history, and the sample sizes of the full-stop day tables (9 to 185 days) differ a lot.
- The stand-in duplicates build signals, so a negative offset is expected by construction; it says that adding more copies of those books does not hedge, not that inverted-R as a family cannot hedge.
- 2x and 3x are linear scalings; the worst-case sizing slippage at larger lots is not priced.
- Per session pairing: NY = NODE; NP = MACD + YM; LO = CRUDE + ZB; whole day = all five against the four-session build. Asia is untested (no stand-in).
- No luck correction for the book picks beyond the fold-A / fold-B split and the day-shuffle p values above.

## 6. Status of the other items
- Candidates (W-PLAN-AS): IR_NY01..03, IR_NP01..03, IR_LO01..03, IR_AS01..03 sets TL3_DX_<S>_IRM_IRnn_x1_{none,A,S}_M are registered but 0 of 42 months done at 28 Nov 21:16Z; `python3 -I code/ir5/IR5_run.py` then `IR5_ana.py` picks them up (IR1 stream) when the months land. Requested from W-PLAN-AS: the manifest and an ETA (about 21:30Z) and a quick-sim daily P&L file if exact rows are late.
- Non-NQ instruments (IR4): ETA requested; the same tables run on their daily P&L files when wave 1 lands.

## 7. Non-NQ instruments: when wave 1 lands (IR4 status at 21:20Z)
Done: ZB, 6J, NKD, 6E, ZN (18-month window). Landing: YM about 21:45Z, NQ reference (2026-05..10) about 22:00Z, CL/GC 18-month about 22:30Z, RTY about 23:30Z, ES about 01:30Z, CL/GC/ZN full history about 00:30Z. No clean qualifier yet, so expect least-bad books. Their daily P&L (1 lot of the instrument, session date) is exported to the memory folder with an index file; the same build-drawdown tables run on them once the index shows full months. Not scored yet.
