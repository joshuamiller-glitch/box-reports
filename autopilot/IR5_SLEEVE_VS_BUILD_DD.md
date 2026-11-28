# IR5_SLEEVE_VS_BUILD_DD (W-IR5) 28 Nov 21:13Z: does the inverted-R sleeve help during the build's drawdowns?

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

No candidate has all 42 months DONE yet.
### Selection row per candidate (rule chosen on fold A, tested on fold B)

| candidate | session | fold A: mean on build worst-decile days | p | rule (A > 0) | fold B mean | B same sign | corr(daily, build) A / B |
|---|---|---|---|---|---|---|---|


## 5. Honesty notes
- The picks of the KEY form and the 85% rule use fold A only; fold B is the test. Nothing here is a fitted result for the future; the episodes are 10 and 20 samples of a 42-month history, and the sample sizes of the full-stop day tables (9 to 185 days) differ a lot.
- The stand-in duplicates build signals, so a negative offset is expected by construction; it says that adding more copies of those books does not hedge, not that inverted-R as a family cannot hedge.
- 2x and 3x are linear scalings; the worst-case sizing slippage at larger lots is not priced.
- Per session pairing: NY = NODE; NP = MACD + YM; LO = CRUDE + ZB; whole day = all five against the four-session build. Asia is untested (no stand-in).
- No luck correction for the book picks beyond the fold-A / fold-B split and the day-shuffle p values above.

## 6. Status of the other items
- Candidates (W-PLAN-AS): IR_NY01..03, IR_NP01..03, IR_LO01..03, IR_AS01..03 sets TL3_DX_<S>_IRM_IRnn_x1_{none,A,S}_M are registered but 0 of 42 months done at 28 Nov 21:13Z; `python3 -I code/ir5/IR5_run.py` then `IR5_ana.py` picks them up (IR1 stream) when the months land. Requested from W-PLAN-AS: the manifest and an ETA (about 21:30Z) and a quick-sim daily P&L file if exact rows are late.
- Non-NQ instruments (IR4): ETA requested; the same tables run on their daily P&L files when wave 1 lands.
