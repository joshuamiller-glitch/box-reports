# IR5_SLEEVE_VS_BUILD_DD (W-IR5) 28 Nov 21:56Z: does the inverted-R sleeve help during the build's drawdowns?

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

### IRAS01 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $28,850, max DD -$2,253, worst week -$1,559, worst day -$1,715.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $6,058 (1% offset), negative in 1 of 10. 20 worst days: candidate $596 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $1,394 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS01 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS01 |  | build + 1x | $83,180 | -$30,524 | -$13,872 | -$16,263 | 74% |
| IRAS01 |  | build + 2x | $87,534 | -$29,757 | -$13,566 | -$16,263 | 72% |
| IRAS01 |  | build + 3x | $91,889 | -$28,990 | -$13,260 | -$16,263 | 71% |
| IRAS01 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS01 |  | build + 1x | $452,408 | -$30,524 | -$13,872 | -$16,263 | 60% |
| IRAS01 |  | build + 2x | $461,893 | -$29,757 | -$13,566 | -$16,263 | 58% |
| IRAS01 |  | build + 3x | $471,379 | -$28,990 | -$13,260 | -$16,263 | 57% |
| IRAS01 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS01 |  | build + 1x | $288,430 | -$51,125 | -$30,515 | -$17,616 | 84% |
| IRAS01 |  | build + 2x | $296,161 | -$51,133 | -$30,364 | -$17,616 | 83% |
| IRAS01 |  | build + 3x | $303,893 | -$51,141 | -$30,214 | -$17,616 | 82% |
| IRAS01 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS01 |  | build + 1x | $806,773 | -$49,901 | -$36,512 | -$17,121 | 76% |
| IRAS01 |  | build + 2x | $827,892 | -$48,698 | -$36,512 | -$17,121 | 75% |
| IRAS01 |  | build + 3x | $849,011 | -$47,669 | -$36,512 | -$17,121 | 74% |
| IRAS01 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS01 |  | build + 1x | $1,095,203 | -$51,125 | -$36,512 | -$17,616 | 81% |
| IRAS01 |  | build + 2x | $1,124,053 | -$51,133 | -$36,512 | -$17,616 | 79% |
| IRAS01 |  | build + 3x | $1,152,904 | -$51,141 | -$36,512 | -$17,616 | 79% |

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

### IRAS02 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $24,050, max DD -$5,829, worst week -$5,534, worst day -$5,829.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $1,802 (0% offset), negative in 3 of 10. 20 worst days: candidate $1,208 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $254 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS02 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS02 |  | build + 1x | $80,374 | -$31,203 | -$14,022 | -$16,263 | 72% |
| IRAS02 |  | build + 2x | $81,923 | -$31,116 | -$13,867 | -$16,263 | 72% |
| IRAS02 |  | build + 3x | $83,472 | -$31,028 | -$14,278 | -$16,263 | 72% |
| IRAS02 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS02 |  | build + 1x | $451,106 | -$31,203 | -$14,022 | -$16,263 | 59% |
| IRAS02 |  | build + 2x | $459,289 | -$31,116 | -$13,867 | -$16,263 | 57% |
| IRAS02 |  | build + 3x | $467,472 | -$31,028 | -$14,278 | -$16,263 | 57% |
| IRAS02 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS02 |  | build + 1x | $290,267 | -$50,708 | -$30,665 | -$17,461 | 83% |
| IRAS02 |  | build + 2x | $299,835 | -$52,077 | -$30,665 | -$17,306 | 83% |
| IRAS02 |  | build + 3x | $309,403 | -$53,955 | -$30,665 | -$17,150 | 83% |
| IRAS02 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS02 |  | build + 1x | $800,136 | -$50,207 | -$36,362 | -$16,976 | 76% |
| IRAS02 |  | build + 2x | $814,618 | -$49,310 | -$36,211 | -$21,629 | 75% |
| IRAS02 |  | build + 3x | $829,100 | -$48,615 | -$36,061 | -$27,458 | 74% |
| IRAS02 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS02 |  | build + 1x | $1,090,403 | -$50,708 | -$36,362 | -$17,461 | 80% |
| IRAS02 |  | build + 2x | $1,114,453 | -$52,077 | -$36,211 | -$21,629 | 79% |
| IRAS02 |  | build + 3x | $1,138,503 | -$53,955 | -$36,061 | -$27,458 | 79% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $155 |
| 2 | 2025-05-20 | -$17,121 | $145 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $155 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $150 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $155 |

### IRAS03 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income -$66,892, max DD -$74,691, worst week -$13,019, worst day -$13,600.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made -$9,317 (-2% offset), negative in 3 of 10. 20 worst days: candidate -$13,983 on build -$301,758 (negative on 2 of 20). 10 worst weeks: candidate -$1,747 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS03 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS03 |  | build + 1x | $67,852 | -$31,247 | -$14,032 | -$27,360 | 78% |
| IRAS03 |  | build + 2x | $56,879 | -$44,159 | -$21,832 | -$40,960 | 80% |
| IRAS03 |  | build + 3x | $45,906 | -$57,072 | -$34,841 | -$54,560 | 82% |
| IRAS03 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS03 |  | build + 1x | $424,119 | -$31,247 | -$14,032 | -$27,360 | 62% |
| IRAS03 |  | build + 2x | $405,315 | -$44,159 | -$21,832 | -$40,960 | 63% |
| IRAS03 |  | build + 3x | $386,511 | -$57,072 | -$34,841 | -$54,560 | 64% |
| IRAS03 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS03 |  | build + 1x | $282,524 | -$49,871 | -$30,510 | -$17,616 | 84% |
| IRAS03 |  | build + 2x | $284,350 | -$51,420 | -$30,354 | -$17,616 | 84% |
| IRAS03 |  | build + 3x | $286,175 | -$52,969 | -$30,199 | -$17,616 | 83% |
| IRAS03 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS03 |  | build + 1x | $716,936 | -$68,260 | -$36,512 | -$27,360 | 79% |
| IRAS03 |  | build + 2x | $648,218 | -$87,897 | -$36,512 | -$40,960 | 82% |
| IRAS03 |  | build + 3x | $579,501 | -$107,535 | -$41,953 | -$54,560 | 84% |
| IRAS03 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS03 |  | build + 1x | $999,460 | -$68,260 | -$36,512 | -$27,360 | 82% |
| IRAS03 |  | build + 2x | $932,568 | -$87,897 | -$36,512 | -$40,960 | 83% |
| IRAS03 |  | build + 3x | $865,676 | -$107,535 | -$41,953 | -$54,560 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $301 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $155 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $145 |

### IRAS04 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $21,775, max DD -$10,104, worst week -$5,709, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $9,171 (2% offset), negative in 3 of 10. 20 worst days: candidate $3,152 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $2,854 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS04 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS04 |  | build + 1x | $74,189 | -$28,274 | -$12,669 | -$15,962 | 77% |
| IRAS04 |  | build + 2x | $69,552 | -$29,041 | -$11,323 | -$15,661 | 78% |
| IRAS04 |  | build + 3x | $64,916 | -$31,438 | -$10,872 | -$15,361 | 82% |
| IRAS04 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS04 |  | build + 1x | $444,661 | -$28,274 | -$12,669 | -$16,150 | 62% |
| IRAS04 |  | build + 2x | $446,400 | -$29,041 | -$11,323 | -$16,000 | 63% |
| IRAS04 |  | build + 3x | $448,138 | -$31,438 | -$10,872 | -$15,849 | 64% |
| IRAS04 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS04 |  | build + 1x | $285,601 | -$50,783 | -$30,059 | -$17,461 | 84% |
| IRAS04 |  | build + 2x | $290,503 | -$53,243 | -$29,452 | -$17,306 | 84% |
| IRAS04 |  | build + 3x | $295,404 | -$55,703 | -$28,846 | -$17,150 | 84% |
| IRAS04 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS04 |  | build + 1x | $802,527 | -$48,630 | -$35,916 | -$16,971 | 76% |
| IRAS04 |  | build + 2x | $819,400 | -$46,671 | -$35,320 | -$16,820 | 76% |
| IRAS04 |  | build + 3x | $836,274 | -$44,711 | -$34,723 | -$16,670 | 76% |
| IRAS04 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS04 |  | build + 1x | $1,088,128 | -$50,783 | -$35,916 | -$17,461 | 81% |
| IRAS04 |  | build + 2x | $1,109,903 | -$53,243 | -$35,320 | -$17,306 | 81% |
| IRAS04 |  | build + 3x | $1,131,678 | -$55,703 | -$34,723 | -$17,150 | 81% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $155 |
| 2 | 2025-05-20 | -$17,121 | $150 |
| 3 | 2025-04-14 | -$16,765 | $451 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $301 |
| 6 | 2025-12-17 | -$16,190 | $155 |
| 7 | 2026-02-05 | -$15,482 | $301 |
| 8 | 2026-03-19 | -$15,245 | $150 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $301 |

### IRAS05 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $21,775, max DD -$10,104, worst week -$5,709, worst day -$6,020.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $9,171 (2% offset), negative in 3 of 10. 20 worst days: candidate $3,152 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $2,854 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS05 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS05 |  | build + 1x | $74,189 | -$28,274 | -$12,669 | -$15,962 | 77% |
| IRAS05 |  | build + 2x | $69,552 | -$29,041 | -$11,323 | -$15,661 | 78% |
| IRAS05 |  | build + 3x | $64,916 | -$31,438 | -$10,872 | -$15,361 | 82% |
| IRAS05 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS05 |  | build + 1x | $444,661 | -$28,274 | -$12,669 | -$16,150 | 62% |
| IRAS05 |  | build + 2x | $446,400 | -$29,041 | -$11,323 | -$16,000 | 63% |
| IRAS05 |  | build + 3x | $448,138 | -$31,438 | -$10,872 | -$15,849 | 64% |
| IRAS05 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS05 |  | build + 1x | $285,601 | -$50,783 | -$30,059 | -$17,461 | 84% |
| IRAS05 |  | build + 2x | $290,503 | -$53,243 | -$29,452 | -$17,306 | 84% |
| IRAS05 |  | build + 3x | $295,404 | -$55,703 | -$28,846 | -$17,150 | 84% |
| IRAS05 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS05 |  | build + 1x | $802,527 | -$48,630 | -$35,916 | -$16,971 | 76% |
| IRAS05 |  | build + 2x | $819,400 | -$46,671 | -$35,320 | -$16,820 | 76% |
| IRAS05 |  | build + 3x | $836,274 | -$44,711 | -$34,723 | -$16,670 | 76% |
| IRAS05 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS05 |  | build + 1x | $1,088,128 | -$50,783 | -$35,916 | -$17,461 | 81% |
| IRAS05 |  | build + 2x | $1,109,903 | -$53,243 | -$35,320 | -$17,306 | 81% |
| IRAS05 |  | build + 3x | $1,131,678 | -$55,703 | -$34,723 | -$17,150 | 81% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $155 |
| 2 | 2025-05-20 | -$17,121 | $150 |
| 3 | 2025-04-14 | -$16,765 | $451 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $301 |
| 6 | 2025-12-17 | -$16,190 | $155 |
| 7 | 2026-02-05 | -$15,482 | $301 |
| 8 | 2026-03-19 | -$15,245 | $150 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $301 |

### IRAS06 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $15,396, max DD -$7,785, worst week -$5,819, worst day -$5,819.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made -$5,331 (-1% offset), negative in 5 of 10. 20 worst days: candidate $1,188 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $1,179 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS06 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS06 |  | build + 1x | $81,271 | -$31,130 | -$13,433 | -$16,263 | 75% |
| IRAS06 |  | build + 2x | $83,715 | -$30,971 | -$14,641 | -$16,263 | 75% |
| IRAS06 |  | build + 3x | $86,160 | -$30,811 | -$15,849 | -$19,026 | 75% |
| IRAS06 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS06 |  | build + 1x | $451,982 | -$31,130 | -$13,433 | -$16,300 | 60% |
| IRAS06 |  | build + 2x | $461,041 | -$30,971 | -$14,641 | -$16,300 | 60% |
| IRAS06 |  | build + 3x | $470,100 | -$30,811 | -$15,849 | -$19,026 | 59% |
| IRAS06 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS06 |  | build + 1x | $277,331 | -$53,030 | -$30,209 | -$17,616 | 84% |
| IRAS06 |  | build + 2x | $273,963 | -$56,945 | -$29,753 | -$17,616 | 83% |
| IRAS06 |  | build + 3x | $270,596 | -$61,256 | -$29,297 | -$17,616 | 84% |
| IRAS06 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS06 |  | build + 1x | $804,417 | -$50,015 | -$36,362 | -$16,971 | 76% |
| IRAS06 |  | build + 2x | $823,180 | -$48,926 | -$36,211 | -$16,820 | 76% |
| IRAS06 |  | build + 3x | $841,944 | -$48,010 | -$36,061 | -$19,026 | 75% |
| IRAS06 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS06 |  | build + 1x | $1,081,748 | -$53,030 | -$36,362 | -$17,616 | 80% |
| IRAS06 |  | build + 2x | $1,097,144 | -$56,945 | -$36,211 | -$17,616 | 80% |
| IRAS06 |  | build + 3x | $1,112,539 | -$61,256 | -$36,061 | -$19,026 | 80% |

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
| 10 | 2026-10-29 | -$15,013 | $155 |

### IRAS07 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $23,774, max DD -$6,861, worst week -$5,058, worst day -$5,804.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $9,713 (2% offset), negative in 1 of 10. 20 worst days: candidate $1,363 on build -$301,758 (negative on 0 of 20). 10 worst weeks: candidate $1,954 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS07 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS07 |  | build + 1x | $77,407 | -$35,125 | -$14,022 | -$16,263 | 77% |
| IRAS07 |  | build + 2x | $75,988 | -$38,961 | -$13,867 | -$16,263 | 78% |
| IRAS07 |  | build + 3x | $74,569 | -$42,796 | -$17,615 | -$16,263 | 78% |
| IRAS07 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS07 |  | build + 1x | $448,897 | -$35,125 | -$14,022 | -$16,263 | 61% |
| IRAS07 |  | build + 2x | $454,870 | -$38,961 | -$13,867 | -$16,263 | 61% |
| IRAS07 |  | build + 3x | $460,843 | -$42,796 | -$17,615 | -$16,263 | 61% |
| IRAS07 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS07 |  | build + 1x | $291,119 | -$50,392 | -$30,665 | -$17,466 | 84% |
| IRAS07 |  | build + 2x | $301,540 | -$49,668 | -$30,665 | -$17,316 | 83% |
| IRAS07 |  | build + 3x | $311,960 | -$48,943 | -$30,665 | -$17,165 | 83% |
| IRAS07 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS07 |  | build + 1x | $799,007 | -$49,310 | -$36,362 | -$16,815 | 77% |
| IRAS07 |  | build + 2x | $812,361 | -$47,689 | -$36,211 | -$16,765 | 76% |
| IRAS07 |  | build + 3x | $825,715 | -$46,346 | -$36,061 | -$16,765 | 75% |
| IRAS07 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS07 |  | build + 1x | $1,090,127 | -$50,392 | -$36,362 | -$17,466 | 81% |
| IRAS07 |  | build + 2x | $1,113,901 | -$49,668 | -$36,211 | -$17,316 | 80% |
| IRAS07 |  | build + 3x | $1,137,675 | -$48,943 | -$36,061 | -$17,165 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $150 |
| 2 | 2025-05-20 | -$17,121 | $306 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $461 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $145 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS08 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $15,676, max DD -$5,794, worst week -$5,058, worst day -$5,794.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $5,147 (1% offset), negative in 1 of 10. 20 worst days: candidate -$4,892 on build -$301,758 (negative on 1 of 20). 10 worst weeks: candidate $2,120 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS08 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS08 |  | build + 1x | $78,603 | -$30,083 | -$13,431 | -$22,057 | 75% |
| IRAS08 |  | build + 2x | $78,381 | -$33,107 | -$12,684 | -$27,851 | 74% |
| IRAS08 |  | build + 3x | $78,158 | -$38,901 | -$12,655 | -$33,646 | 74% |
| IRAS08 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS08 |  | build + 1x | $448,107 | -$30,083 | -$13,431 | -$22,057 | 60% |
| IRAS08 |  | build + 2x | $453,291 | -$33,107 | -$12,684 | -$27,851 | 60% |
| IRAS08 |  | build + 3x | $458,475 | -$38,901 | -$12,655 | -$33,646 | 60% |
| IRAS08 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS08 |  | build + 1x | $288,273 | -$53,393 | -$30,665 | -$17,616 | 84% |
| IRAS08 |  | build + 2x | $295,847 | -$55,670 | -$30,665 | -$17,616 | 83% |
| IRAS08 |  | build + 3x | $303,421 | -$57,946 | -$30,665 | -$17,616 | 82% |
| IRAS08 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS08 |  | build + 1x | $793,755 | -$50,207 | -$36,362 | -$22,057 | 76% |
| IRAS08 |  | build + 2x | $801,857 | -$51,437 | -$36,211 | -$27,851 | 77% |
| IRAS08 |  | build + 3x | $809,959 | -$52,845 | -$36,061 | -$33,646 | 77% |
| IRAS08 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS08 |  | build + 1x | $1,082,029 | -$53,393 | -$36,362 | -$22,057 | 81% |
| IRAS08 |  | build + 2x | $1,097,705 | -$55,670 | -$36,211 | -$27,851 | 80% |
| IRAS08 |  | build + 3x | $1,113,381 | -$57,946 | -$36,061 | -$33,646 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $0 |
| 5 | 2026-10-15 | -$16,263 | -$5,794 |
| 6 | 2025-12-17 | -$16,190 | $0 |
| 7 | 2026-02-05 | -$15,482 | $0 |
| 8 | 2026-03-19 | -$15,245 | $0 |
| 9 | 2025-03-05 | -$15,156 | $0 |
| 10 | 2026-10-29 | -$15,013 | $155 |

### IRAS09 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $45,909, max DD -$7,673, worst week -$5,904, worst day -$5,830.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $6,230 (1% offset), negative in 2 of 10. 20 worst days: candidate $5,414 on build -$301,758 (negative on 1 of 20). 10 worst weeks: candidate -$2,617 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS09 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS09 |  | build + 1x | $91,646 | -$27,201 | -$13,275 | -$16,263 | 69% |
| IRAS09 |  | build + 2x | $104,466 | -$26,446 | -$12,373 | -$16,263 | 68% |
| IRAS09 |  | build + 3x | $117,286 | -$28,910 | -$11,471 | -$16,263 | 65% |
| IRAS09 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS09 |  | build + 1x | $468,624 | -$27,201 | -$13,275 | -$16,263 | 56% |
| IRAS09 |  | build + 2x | $494,325 | -$26,446 | -$12,373 | -$16,263 | 56% |
| IRAS09 |  | build + 3x | $520,026 | -$28,910 | -$11,471 | -$16,263 | 53% |
| IRAS09 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS09 |  | build + 1x | $290,578 | -$51,776 | -$30,530 | -$17,616 | 84% |
| IRAS09 |  | build + 2x | $300,457 | -$55,229 | -$30,395 | -$17,616 | 83% |
| IRAS09 |  | build + 3x | $310,335 | -$58,682 | -$31,233 | -$17,616 | 82% |
| IRAS09 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS09 |  | build + 1x | $821,683 | -$48,854 | -$35,761 | -$17,121 | 75% |
| IRAS09 |  | build + 2x | $857,713 | -$46,981 | -$35,009 | -$17,121 | 73% |
| IRAS09 |  | build + 3x | $893,743 | -$45,177 | -$34,257 | -$19,195 | 72% |
| IRAS09 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS09 |  | build + 1x | $1,112,261 | -$51,776 | -$35,761 | -$17,616 | 80% |
| IRAS09 |  | build + 2x | $1,158,170 | -$55,229 | -$35,009 | -$17,616 | 79% |
| IRAS09 |  | build + 3x | $1,204,079 | -$58,682 | -$34,257 | -$19,195 | 78% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $1,047 |
| 7 | 2026-02-05 | -$15,482 | $747 |
| 8 | 2026-03-19 | -$15,245 | $762 |
| 9 | 2025-03-05 | -$15,156 | $141 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRAS10 (AS session build) - exact engine, alone 2 lots; Asia: above shuffled-timing chance
Candidate alone (x1): income $45,763, max DD -$7,673, worst week -$5,904, worst day -$5,830.

In the build session's 10 deepest drawdowns: build lost $416,084, candidate made $6,085 (1% offset), negative in 2 of 10. 20 worst days: candidate $5,414 on build -$301,758 (negative on 1 of 20). 10 worst weeks: candidate -$2,617 on -$248,088.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRAS10 | L3M | build alone | $78,826 | -$31,290 | -$14,177 | -$16,263 | 75% |
| IRAS10 |  | build + 1x | $91,646 | -$27,201 | -$13,275 | -$16,263 | 69% |
| IRAS10 |  | build + 2x | $104,466 | -$26,446 | -$12,373 | -$16,263 | 68% |
| IRAS10 |  | build + 3x | $117,286 | -$28,910 | -$11,471 | -$16,263 | 65% |
| IRAS10 | L6M | build alone | $442,923 | -$31,290 | -$14,177 | -$16,300 | 62% |
| IRAS10 |  | build + 1x | $468,624 | -$27,201 | -$13,275 | -$16,263 | 56% |
| IRAS10 |  | build + 2x | $494,325 | -$26,446 | -$12,373 | -$16,263 | 56% |
| IRAS10 |  | build + 3x | $520,026 | -$28,910 | -$11,471 | -$16,263 | 53% |
| IRAS10 | fold A | build alone | $280,699 | -$51,117 | -$30,665 | -$17,616 | 84% |
| IRAS10 |  | build + 1x | $290,432 | -$51,776 | -$30,530 | -$17,616 | 84% |
| IRAS10 |  | build + 2x | $300,166 | -$55,229 | -$30,395 | -$17,616 | 83% |
| IRAS10 |  | build + 3x | $309,899 | -$58,682 | -$31,233 | -$17,616 | 82% |
| IRAS10 | fold B | build alone | $785,654 | -$51,104 | -$36,512 | -$17,121 | 77% |
| IRAS10 |  | build + 1x | $821,683 | -$48,854 | -$35,761 | -$17,121 | 75% |
| IRAS10 |  | build + 2x | $857,713 | -$46,981 | -$35,009 | -$17,121 | 73% |
| IRAS10 |  | build + 3x | $893,743 | -$45,177 | -$34,257 | -$19,195 | 72% |
| IRAS10 | all 42 months | build alone | $1,066,353 | -$51,117 | -$36,512 | -$17,616 | 81% |
| IRAS10 |  | build + 1x | $1,112,116 | -$51,776 | -$35,761 | -$17,616 | 80% |
| IRAS10 |  | build + 2x | $1,157,879 | -$55,229 | -$35,009 | -$17,616 | 79% |
| IRAS10 |  | build + 3x | $1,203,643 | -$58,682 | -$34,257 | -$19,195 | 78% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-03-19 | -$17,616 | $0 |
| 2 | 2025-05-20 | -$17,121 | $0 |
| 3 | 2025-04-14 | -$16,765 | $0 |
| 4 | 2026-06-29 | -$16,300 | $150 |
| 5 | 2026-10-15 | -$16,263 | $0 |
| 6 | 2025-12-17 | -$16,190 | $1,047 |
| 7 | 2026-02-05 | -$15,482 | $747 |
| 8 | 2026-03-19 | -$15,245 | $762 |
| 9 | 2025-03-05 | -$15,156 | $141 |
| 10 | 2026-10-29 | -$15,013 | $0 |

### IRLO01 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $1,822, max DD -$16,057, worst week -$5,569, worst day -$5,849.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$1,126 (-0% offset), negative in 3 of 10. 20 worst days: candidate -$4,638 on build -$439,309 (negative on 2 of 20). 10 worst weeks: candidate -$1,951 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO01 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO01 |  | build + 1x | $153,070 | -$36,445 | -$18,271 | -$17,368 | 71% |
| IRLO01 |  | build + 2x | $157,055 | -$34,947 | -$17,384 | -$17,213 | 69% |
| IRLO01 |  | build + 3x | $161,041 | -$33,449 | -$16,497 | -$17,057 | 68% |
| IRLO01 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO01 |  | build + 1x | $222,649 | -$40,730 | -$20,316 | -$32,988 | 73% |
| IRLO01 |  | build + 2x | $231,445 | -$40,575 | -$20,316 | -$32,988 | 72% |
| IRLO01 |  | build + 3x | $240,241 | -$40,420 | -$20,316 | -$32,988 | 71% |
| IRLO01 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO01 |  | build + 1x | $172,141 | -$83,363 | -$32,558 | -$31,113 | 81% |
| IRLO01 |  | build + 2x | $165,428 | -$87,296 | -$32,102 | -$30,967 | 82% |
| IRLO01 |  | build + 3x | $158,716 | -$91,301 | -$31,646 | -$30,822 | 82% |
| IRLO01 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO01 |  | build + 1x | $316,281 | -$78,744 | -$76,358 | -$42,397 | 85% |
| IRLO01 |  | build + 2x | $324,815 | -$82,638 | -$76,213 | -$42,397 | 84% |
| IRLO01 |  | build + 3x | $333,350 | -$86,532 | -$76,067 | -$42,397 | 84% |
| IRLO01 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO01 |  | build + 1x | $488,422 | -$115,984 | -$76,358 | -$42,397 | 85% |
| IRLO01 |  | build + 2x | $490,244 | -$125,557 | -$76,213 | -$42,397 | 85% |
| IRLO01 |  | build + 3x | $492,065 | -$135,130 | -$76,067 | -$42,397 | 85% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $145 |
| 4 | 2025-10-14 | -$26,713 | $291 |
| 5 | 2024-08-05 | -$25,152 | $150 |
| 6 | 2024-12-20 | -$23,920 | $145 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $306 |
| 9 | 2026-01-21 | -$20,097 | $145 |
| 10 | 2025-03-06 | -$19,751 | $145 |

### IRLO02 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income -$23,307, max DD -$30,686, worst week -$7,723, worst day -$8,324.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$16,138 (-3% offset), negative in 3 of 10. 20 worst days: candidate $916 on build -$439,309 (negative on 2 of 20). 10 worst weeks: candidate -$7,419 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO02 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO02 |  | build + 1x | $149,253 | -$37,578 | -$17,494 | -$17,378 | 69% |
| IRLO02 |  | build + 2x | $149,423 | -$42,266 | -$15,831 | -$17,233 | 71% |
| IRLO02 |  | build + 3x | $149,592 | -$48,276 | -$14,167 | -$18,879 | 74% |
| IRLO02 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO02 |  | build + 1x | $207,168 | -$45,721 | -$21,304 | -$32,838 | 73% |
| IRLO02 |  | build + 2x | $200,483 | -$56,035 | -$22,293 | -$32,688 | 79% |
| IRLO02 |  | build + 3x | $193,797 | -$66,756 | -$23,282 | -$32,537 | 81% |
| IRLO02 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO02 |  | build + 1x | $159,206 | -$91,512 | -$38,193 | -$31,258 | 83% |
| IRLO02 |  | build + 2x | $139,559 | -$104,385 | -$43,372 | -$31,258 | 85% |
| IRLO02 |  | build + 3x | $119,912 | -$118,135 | -$48,551 | -$31,258 | 85% |
| IRLO02 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO02 |  | build + 1x | $304,087 | -$76,959 | -$75,757 | -$42,102 | 85% |
| IRLO02 |  | build + 2x | $300,427 | -$76,663 | -$75,010 | -$41,806 | 86% |
| IRLO02 |  | build + 3x | $296,767 | -$76,367 | -$74,263 | -$41,510 | 87% |
| IRLO02 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO02 |  | build + 1x | $463,293 | -$119,655 | -$75,757 | -$42,102 | 87% |
| IRLO02 |  | build + 2x | $439,986 | -$133,719 | -$75,010 | -$41,806 | 88% |
| IRLO02 |  | build + 3x | $416,679 | -$150,236 | -$74,263 | -$41,510 | 89% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $296 |
| 2 | 2026-06-12 | -$32,988 | $150 |
| 3 | 2025-03-20 | -$31,258 | $0 |
| 4 | 2025-10-14 | -$26,713 | $606 |
| 5 | 2024-08-05 | -$25,152 | $1,047 |
| 6 | 2024-12-20 | -$23,920 | $0 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $150 |
| 9 | 2026-01-21 | -$20,097 | $0 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO03 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $38,476, max DD -$12,847, worst week -$5,468, worst day -$4,560.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $5,101 (1% offset), negative in 4 of 10. 20 worst days: candidate $4,324 on build -$439,309 (negative on 0 of 20). 10 worst weeks: candidate $7,319 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO03 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO03 |  | build + 1x | $159,246 | -$36,076 | -$17,907 | -$17,208 | 68% |
| IRLO03 |  | build + 2x | $169,407 | -$34,209 | -$16,655 | -$17,198 | 66% |
| IRLO03 |  | build + 3x | $179,569 | -$32,342 | -$15,404 | -$17,198 | 66% |
| IRLO03 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO03 |  | build + 1x | $230,290 | -$40,886 | -$20,316 | -$32,988 | 73% |
| IRLO03 |  | build + 2x | $246,727 | -$40,886 | -$20,316 | -$32,988 | 72% |
| IRLO03 |  | build + 3x | $263,164 | -$40,886 | -$20,316 | -$32,988 | 71% |
| IRLO03 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO03 |  | build + 1x | $186,123 | -$81,575 | -$32,083 | -$31,258 | 81% |
| IRLO03 |  | build + 2x | $193,394 | -$79,708 | -$31,152 | -$31,258 | 81% |
| IRLO03 |  | build + 3x | $200,664 | -$77,841 | -$30,221 | -$31,258 | 81% |
| IRLO03 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO03 |  | build + 1x | $338,953 | -$79,412 | -$75,893 | -$42,092 | 84% |
| IRLO03 |  | build + 2x | $370,159 | -$82,571 | -$75,282 | -$41,787 | 82% |
| IRLO03 |  | build + 3x | $401,365 | -$85,730 | -$74,671 | -$41,481 | 81% |
| IRLO03 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO03 |  | build + 1x | $525,076 | -$103,524 | -$75,893 | -$42,092 | 84% |
| IRLO03 |  | build + 2x | $563,553 | -$99,180 | -$75,282 | -$41,787 | 83% |
| IRLO03 |  | build + 3x | $602,029 | -$94,835 | -$74,671 | -$41,481 | 82% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $305 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $0 |
| 4 | 2025-10-14 | -$26,713 | $621 |
| 5 | 2024-08-05 | -$25,152 | $310 |
| 6 | 2024-12-20 | -$23,920 | $611 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $0 |
| 9 | 2026-01-21 | -$20,097 | $305 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO04 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $24,793, max DD -$12,213, worst week -$5,063, worst day -$5,213.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $73 (0% offset), negative in 2 of 10. 20 worst days: candidate -$1,960 on build -$439,309 (negative on 1 of 20). 10 worst weeks: candidate -$1,534 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO04 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO04 |  | build + 1x | $156,771 | -$37,192 | -$18,707 | -$17,373 | 68% |
| IRLO04 |  | build + 2x | $164,457 | -$36,440 | -$18,256 | -$17,223 | 68% |
| IRLO04 |  | build + 3x | $172,143 | -$35,688 | -$17,805 | -$17,198 | 68% |
| IRLO04 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO04 |  | build + 1x | $229,522 | -$40,740 | -$20,165 | -$32,988 | 72% |
| IRLO04 |  | build + 2x | $245,190 | -$40,595 | -$20,015 | -$32,988 | 71% |
| IRLO04 |  | build + 3x | $260,858 | -$40,450 | -$19,865 | -$32,988 | 70% |
| IRLO04 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO04 |  | build + 1x | $180,712 | -$87,876 | -$32,698 | -$31,103 | 81% |
| IRLO04 |  | build + 2x | $182,570 | -$93,767 | -$37,098 | -$30,947 | 80% |
| IRLO04 |  | build + 3x | $184,429 | -$99,659 | -$41,498 | -$32,039 | 81% |
| IRLO04 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO04 |  | build + 1x | $330,681 | -$76,643 | -$75,892 | -$42,397 | 84% |
| IRLO04 |  | build + 2x | $353,615 | -$76,032 | -$75,281 | -$42,397 | 83% |
| IRLO04 |  | build + 3x | $376,549 | -$75,420 | -$74,669 | -$42,397 | 83% |
| IRLO04 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO04 |  | build + 1x | $511,393 | -$111,847 | -$75,892 | -$42,397 | 85% |
| IRLO04 |  | build + 2x | $536,185 | -$117,283 | -$75,281 | -$42,397 | 84% |
| IRLO04 |  | build + 3x | $560,978 | -$122,719 | -$74,669 | -$42,397 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $155 |
| 4 | 2025-10-14 | -$26,713 | $155 |
| 5 | 2024-08-05 | -$25,152 | $155 |
| 6 | 2024-12-20 | -$23,920 | $456 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $150 |
| 9 | 2026-01-21 | -$20,097 | $456 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO05 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $12,199, max DD -$24,073, worst week -$8,533, worst day -$5,915.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $8,258 (1% offset), negative in 2 of 10. 20 worst days: candidate $1,935 on build -$439,309 (negative on 1 of 20). 10 worst weeks: candidate -$2,570 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO05 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO05 |  | build + 1x | $151,925 | -$37,105 | -$18,237 | -$17,523 | 72% |
| IRLO05 |  | build + 2x | $154,766 | -$36,267 | -$17,315 | -$17,523 | 74% |
| IRLO05 |  | build + 3x | $157,607 | -$35,763 | -$16,394 | -$17,523 | 74% |
| IRLO05 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO05 |  | build + 1x | $230,499 | -$40,195 | -$19,630 | -$32,763 | 73% |
| IRLO05 |  | build + 2x | $247,144 | -$39,504 | -$18,944 | -$32,538 | 73% |
| IRLO05 |  | build + 3x | $263,789 | -$38,813 | -$18,258 | -$32,312 | 72% |
| IRLO05 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO05 |  | build + 1x | $175,975 | -$81,359 | -$31,622 | -$31,028 | 82% |
| IRLO05 |  | build + 2x | $173,097 | -$79,276 | -$30,230 | -$30,797 | 83% |
| IRLO05 |  | build + 3x | $170,219 | -$77,193 | -$30,045 | -$30,567 | 85% |
| IRLO05 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO05 |  | build + 1x | $322,824 | -$76,799 | -$75,582 | -$42,172 | 86% |
| IRLO05 |  | build + 2x | $337,901 | -$76,343 | -$74,661 | -$41,947 | 87% |
| IRLO05 |  | build + 3x | $352,978 | -$83,773 | -$73,739 | -$41,721 | 87% |
| IRLO05 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO05 |  | build + 1x | $498,799 | -$104,169 | -$75,582 | -$42,172 | 86% |
| IRLO05 |  | build + 2x | $510,998 | -$100,469 | -$74,661 | -$41,947 | 86% |
| IRLO05 |  | build + 3x | $523,197 | -$96,769 | -$73,739 | -$41,721 | 87% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $225 |
| 2 | 2026-06-12 | -$32,988 | $225 |
| 3 | 2025-03-20 | -$31,258 | $230 |
| 4 | 2025-10-14 | -$26,713 | -$1,735 |
| 5 | 2024-08-05 | -$25,152 | $461 |
| 6 | 2024-12-20 | -$23,920 | $230 |
| 7 | 2024-12-23 | -$20,566 | $230 |
| 8 | 2025-05-12 | -$20,430 | $0 |
| 9 | 2026-01-21 | -$20,097 | $230 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO06 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $27,285, max DD -$21,965, worst week -$5,838, worst day -$6,439.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$1,473 (-0% offset), negative in 3 of 10. 20 worst days: candidate -$12,109 on build -$439,309 (negative on 4 of 20). 10 worst weeks: candidate -$4,634 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO06 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO06 |  | build + 1x | $156,874 | -$36,129 | -$18,401 | -$17,223 | 69% |
| IRLO06 |  | build + 2x | $164,664 | -$34,316 | -$17,645 | -$16,922 | 68% |
| IRLO06 |  | build + 3x | $172,454 | -$32,502 | -$16,888 | -$16,621 | 66% |
| IRLO06 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO06 |  | build + 1x | $227,299 | -$40,289 | -$19,128 | -$32,688 | 73% |
| IRLO06 |  | build + 2x | $240,744 | -$39,693 | -$17,941 | -$32,387 | 70% |
| IRLO06 |  | build + 3x | $254,190 | -$39,277 | -$16,888 | -$32,087 | 71% |
| IRLO06 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO06 |  | build + 1x | $208,978 | -$84,148 | -$32,263 | -$31,108 | 80% |
| IRLO06 |  | build + 2x | $239,103 | -$87,551 | -$34,233 | -$30,957 | 79% |
| IRLO06 |  | build + 3x | $269,228 | -$90,954 | -$40,071 | -$35,936 | 77% |
| IRLO06 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO06 |  | build + 1x | $304,907 | -$82,809 | -$81,757 | -$42,397 | 86% |
| IRLO06 |  | build + 2x | $302,067 | -$88,363 | -$87,011 | -$42,397 | 85% |
| IRLO06 |  | build + 3x | $299,227 | -$93,917 | -$92,264 | -$42,397 | 87% |
| IRLO06 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO06 |  | build + 1x | $513,885 | -$109,618 | -$81,757 | -$42,397 | 85% |
| IRLO06 |  | build + 2x | $541,170 | -$111,368 | -$87,011 | -$42,397 | 84% |
| IRLO06 |  | build + 3x | $568,455 | -$113,117 | -$92,264 | -$42,397 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $301 |
| 3 | 2025-03-20 | -$31,258 | $150 |
| 4 | 2025-10-14 | -$26,713 | $0 |
| 5 | 2024-08-05 | -$25,152 | $1,057 |
| 6 | 2024-12-20 | -$23,920 | $0 |
| 7 | 2024-12-23 | -$20,566 | $301 |
| 8 | 2025-05-12 | -$20,430 | $306 |
| 9 | 2026-01-21 | -$20,097 | -$5,700 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO07 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $27,868, max DD -$17,659, worst week -$10,581, worst day -$11,168.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$2,151 (-0% offset), negative in 4 of 10. 20 worst days: candidate -$1,810 on build -$439,309 (negative on 4 of 20). 10 worst weeks: candidate $34 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO07 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO07 |  | build + 1x | $155,254 | -$39,011 | -$21,916 | -$16,777 | 71% |
| IRLO07 |  | build + 2x | $161,423 | -$40,080 | -$24,673 | -$16,030 | 71% |
| IRLO07 |  | build + 3x | $167,593 | -$41,482 | -$27,431 | -$20,307 | 71% |
| IRLO07 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO07 |  | build + 1x | $232,066 | -$40,129 | -$21,916 | -$32,833 | 73% |
| IRLO07 |  | build + 2x | $250,278 | -$40,080 | -$24,673 | -$32,678 | 73% |
| IRLO07 |  | build + 3x | $268,491 | -$41,482 | -$27,431 | -$32,522 | 72% |
| IRLO07 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO07 |  | build + 1x | $185,191 | -$91,850 | -$32,209 | -$37,497 | 82% |
| IRLO07 |  | build + 2x | $191,528 | -$101,715 | -$36,939 | -$43,737 | 82% |
| IRLO07 |  | build + 3x | $197,866 | -$111,581 | -$47,521 | -$49,976 | 83% |
| IRLO07 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO07 |  | build + 1x | $329,277 | -$77,185 | -$76,861 | -$40,396 | 86% |
| IRLO07 |  | build + 2x | $350,808 | -$78,488 | -$77,220 | -$38,396 | 86% |
| IRLO07 |  | build + 3x | $372,338 | -$79,791 | -$77,578 | -$36,395 | 86% |
| IRLO07 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO07 |  | build + 1x | $514,468 | -$111,309 | -$76,861 | -$40,396 | 86% |
| IRLO07 |  | build + 2x | $542,336 | -$116,208 | -$77,220 | -$43,737 | 86% |
| IRLO07 |  | build + 3x | $570,204 | -$121,106 | -$77,578 | -$49,976 | 86% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $2,001 |
| 2 | 2026-06-12 | -$32,988 | $155 |
| 3 | 2025-03-20 | -$31,258 | -$6,239 |
| 4 | 2025-10-14 | -$26,713 | $1,047 |
| 5 | 2024-08-05 | -$25,152 | $301 |
| 6 | 2024-12-20 | -$23,920 | $155 |
| 7 | 2024-12-23 | -$20,566 | $291 |
| 8 | 2025-05-12 | -$20,430 | $604 |
| 9 | 2026-01-21 | -$20,097 | $1,042 |
| 10 | 2025-03-06 | -$19,751 | $155 |

### IRLO08 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $20,807, max DD -$19,805, worst week -$9,891, worst day -$5,834.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made $3,938 (1% offset), negative in 3 of 10. 20 worst days: candidate $444 on build -$439,309 (negative on 2 of 20). 10 worst weeks: candidate $5,076 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO08 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO08 |  | build + 1x | $155,188 | -$36,280 | -$18,401 | -$17,523 | 74% |
| IRLO08 |  | build + 2x | $161,292 | -$34,616 | -$20,344 | -$17,523 | 72% |
| IRLO08 |  | build + 3x | $167,396 | -$33,257 | -$22,357 | -$17,523 | 72% |
| IRLO08 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO08 |  | build + 1x | $222,391 | -$40,590 | -$19,870 | -$32,843 | 76% |
| IRLO08 |  | build + 2x | $230,929 | -$40,294 | -$20,344 | -$32,698 | 74% |
| IRLO08 |  | build + 3x | $239,467 | -$41,175 | -$22,357 | -$32,552 | 75% |
| IRLO08 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO08 |  | build + 1x | $182,446 | -$79,814 | -$32,268 | -$30,957 | 82% |
| IRLO08 |  | build + 2x | $186,039 | -$76,186 | -$31,521 | -$30,657 | 83% |
| IRLO08 |  | build + 3x | $189,632 | -$72,559 | -$35,334 | -$30,356 | 83% |
| IRLO08 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO08 |  | build + 1x | $324,961 | -$76,954 | -$75,757 | -$42,252 | 86% |
| IRLO08 |  | build + 2x | $342,175 | -$76,653 | -$75,010 | -$42,107 | 85% |
| IRLO08 |  | build + 3x | $359,390 | -$76,352 | -$74,263 | -$41,961 | 84% |
| IRLO08 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO08 |  | build + 1x | $507,407 | -$102,277 | -$75,757 | -$42,252 | 85% |
| IRLO08 |  | build + 2x | $528,215 | -$105,046 | -$75,010 | -$42,107 | 85% |
| IRLO08 |  | build + 3x | $549,022 | -$110,552 | -$74,263 | -$41,961 | 85% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $145 |
| 2 | 2026-06-12 | -$32,988 | $145 |
| 3 | 2025-03-20 | -$31,258 | $301 |
| 4 | 2025-10-14 | -$26,713 | $446 |
| 5 | 2024-08-05 | -$25,152 | $301 |
| 6 | 2024-12-20 | -$23,920 | $306 |
| 7 | 2024-12-23 | -$20,566 | $306 |
| 8 | 2025-05-12 | -$20,430 | -$49 |
| 9 | 2026-01-21 | -$20,097 | $155 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO09 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $34,902, max DD -$10,581, worst week -$5,314, worst day -$5,549.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$1,168 (-0% offset), negative in 3 of 10. 20 worst days: candidate $3,204 on build -$439,309 (negative on 0 of 20). 10 worst weeks: candidate -$8,275 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO09 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO09 |  | build + 1x | $151,658 | -$36,797 | -$20,927 | -$17,063 | 71% |
| IRLO09 |  | build + 2x | $154,232 | -$35,650 | -$25,535 | -$20,262 | 71% |
| IRLO09 |  | build + 3x | $156,806 | -$39,405 | -$30,143 | -$25,561 | 71% |
| IRLO09 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO09 |  | build + 1x | $221,668 | -$40,886 | -$20,927 | -$32,988 | 74% |
| IRLO09 |  | build + 2x | $229,482 | -$40,886 | -$25,535 | -$32,988 | 73% |
| IRLO09 |  | build + 3x | $237,297 | -$40,886 | -$30,143 | -$32,988 | 72% |
| IRLO09 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO09 |  | build + 1x | $191,778 | -$84,688 | -$34,521 | -$30,802 | 81% |
| IRLO09 |  | build + 2x | $204,702 | -$85,935 | -$38,709 | -$30,347 | 82% |
| IRLO09 |  | build + 3x | $217,627 | -$87,182 | -$42,897 | -$29,891 | 82% |
| IRLO09 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO09 |  | build + 1x | $329,724 | -$77,029 | -$75,812 | -$42,397 | 84% |
| IRLO09 |  | build + 2x | $351,702 | -$76,804 | -$75,121 | -$42,397 | 82% |
| IRLO09 |  | build + 3x | $373,679 | -$76,578 | -$74,430 | -$42,397 | 81% |
| IRLO09 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO09 |  | build + 1x | $521,502 | -$106,807 | -$75,812 | -$42,397 | 85% |
| IRLO09 |  | build + 2x | $556,404 | -$105,746 | -$75,121 | -$42,397 | 84% |
| IRLO09 |  | build + 3x | $591,306 | -$104,685 | -$74,430 | -$42,397 | 83% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $456 |
| 4 | 2025-10-14 | -$26,713 | $0 |
| 5 | 2024-08-05 | -$25,152 | $0 |
| 6 | 2024-12-20 | -$23,920 | $0 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $0 |
| 9 | 2026-01-21 | -$20,097 | $225 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRLO10 (LO session build) - exact engine, alone 2 lots; London: at chance
Candidate alone (x1): income $32,308, max DD -$14,323, worst week -$6,428, worst day -$5,549.

In the build session's 10 deepest drawdowns: build lost $565,492, candidate made -$187 (-0% offset), negative in 3 of 10. 20 worst days: candidate $3,204 on build -$439,309 (negative on 0 of 20). 10 worst weeks: candidate -$8,885 on -$350,409.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRLO10 | L3M | build alone | $149,084 | -$37,943 | -$19,158 | -$17,523 | 72% |
| IRLO10 |  | build + 1x | $151,083 | -$36,797 | -$20,927 | -$17,063 | 72% |
| IRLO10 |  | build + 2x | $153,082 | -$35,650 | -$25,535 | -$20,262 | 72% |
| IRLO10 |  | build + 3x | $155,081 | -$39,405 | -$30,143 | -$25,561 | 72% |
| IRLO10 | L6M | build alone | $213,853 | -$40,886 | -$20,316 | -$32,988 | 75% |
| IRLO10 |  | build + 1x | $221,093 | -$40,886 | -$20,927 | -$32,988 | 75% |
| IRLO10 |  | build + 2x | $228,332 | -$40,886 | -$25,535 | -$32,988 | 74% |
| IRLO10 |  | build + 3x | $235,572 | -$40,886 | -$30,143 | -$32,988 | 73% |
| IRLO10 | fold A | build alone | $178,853 | -$83,442 | -$33,014 | -$31,258 | 81% |
| IRLO10 |  | build + 1x | $190,315 | -$84,688 | -$34,521 | -$30,802 | 82% |
| IRLO10 |  | build + 2x | $201,777 | -$85,935 | -$38,709 | -$30,347 | 83% |
| IRLO10 |  | build + 3x | $213,238 | -$87,182 | -$42,897 | -$29,891 | 83% |
| IRLO10 | fold B | build alone | $307,747 | -$77,254 | -$76,503 | -$42,397 | 85% |
| IRLO10 |  | build + 1x | $328,594 | -$77,029 | -$75,812 | -$42,397 | 84% |
| IRLO10 |  | build + 2x | $349,440 | -$76,804 | -$75,121 | -$42,397 | 82% |
| IRLO10 |  | build + 3x | $370,287 | -$76,578 | -$74,430 | -$42,397 | 81% |
| IRLO10 | all 42 months | build alone | $486,600 | -$107,869 | -$76,503 | -$42,397 | 85% |
| IRLO10 |  | build + 1x | $518,908 | -$106,807 | -$75,812 | -$42,397 | 85% |
| IRLO10 |  | build + 2x | $551,217 | -$105,746 | -$75,121 | -$42,397 | 85% |
| IRLO10 |  | build + 3x | $583,525 | -$104,685 | -$74,430 | -$42,397 | 84% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2026-01-20 | -$42,397 | $0 |
| 2 | 2026-06-12 | -$32,988 | $0 |
| 3 | 2025-03-20 | -$31,258 | $456 |
| 4 | 2025-10-14 | -$26,713 | $0 |
| 5 | 2024-08-05 | -$25,152 | $0 |
| 6 | 2024-12-20 | -$23,920 | $0 |
| 7 | 2024-12-23 | -$20,566 | $0 |
| 8 | 2025-05-12 | -$20,430 | $0 |
| 9 | 2026-01-21 | -$20,097 | $225 |
| 10 | 2025-03-06 | -$19,751 | $0 |

### IRNP01 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income $50,341, max DD -$12,346, worst week -$6,010, worst day -$6,010.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $14,843 (4% offset), negative in 0 of 10. 20 worst days: candidate -$2,501 on build -$291,707 (negative on 1 of 20). 10 worst weeks: candidate $3,029 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP01 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP01 |  | build + 1x | $150,363 | -$11,502 | -$2,979 | -$6,718 | 48% |
| IRNP01 |  | build + 2x | $154,912 | -$13,127 | -$2,753 | -$8,342 | 45% |
| IRNP01 |  | build + 3x | $159,462 | -$14,751 | -$2,528 | -$9,967 | 45% |
| IRNP01 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP01 |  | build + 1x | $208,571 | -$47,590 | -$13,482 | -$20,482 | 64% |
| IRNP01 |  | build + 2x | $221,274 | -$43,439 | -$13,247 | -$20,482 | 61% |
| IRNP01 |  | build + 3x | $233,976 | -$39,288 | -$13,011 | -$20,482 | 61% |
| IRNP01 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP01 |  | build + 1x | $508,078 | -$37,754 | -$16,065 | -$20,852 | 70% |
| IRNP01 |  | build + 2x | $522,021 | -$37,487 | -$15,144 | -$20,852 | 71% |
| IRNP01 |  | build + 3x | $535,965 | -$45,453 | -$17,265 | -$23,897 | 70% |
| IRNP01 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP01 |  | build + 1x | $396,735 | -$55,785 | -$32,692 | -$28,640 | 74% |
| IRNP01 |  | build + 2x | $433,133 | -$55,175 | -$32,646 | -$28,640 | 72% |
| IRNP01 |  | build + 3x | $469,531 | -$55,175 | -$32,600 | -$28,640 | 71% |
| IRNP01 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP01 |  | build + 1x | $904,813 | -$55,785 | -$32,692 | -$28,640 | 72% |
| IRNP01 |  | build + 2x | $955,154 | -$55,175 | -$32,646 | -$28,640 | 72% |
| IRNP01 |  | build + 3x | $1,005,495 | -$55,175 | -$32,600 | -$28,640 | 71% |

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
| 8 | 2025-05-30 | -$14,249 | $225 |
| 9 | 2025-04-02 | -$12,753 | $461 |
| 10 | 2023-09-22 | -$12,364 | $225 |

### IRNP02 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income $15,557, max DD -$16,396, worst week -$5,859, worst day -$6,005.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made -$4,538 (-1% offset), negative in 3 of 10. 20 worst days: candidate -$3,712 on build -$291,707 (negative on 1 of 20). 10 worst weeks: candidate $942 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP02 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP02 |  | build + 1x | $149,895 | -$10,655 | -$2,598 | -$5,602 | 48% |
| IRNP02 |  | build + 2x | $153,976 | -$10,349 | -$1,991 | -$5,602 | 48% |
| IRNP02 |  | build + 3x | $158,058 | -$10,326 | -$1,385 | -$5,602 | 42% |
| IRNP02 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP02 |  | build + 1x | $204,634 | -$50,805 | -$13,276 | -$20,482 | 65% |
| IRNP02 |  | build + 2x | $213,399 | -$49,869 | -$13,829 | -$20,482 | 64% |
| IRNP02 |  | build + 3x | $222,164 | -$48,933 | -$14,993 | -$20,482 | 61% |
| IRNP02 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP02 |  | build + 1x | $511,205 | -$38,150 | -$16,380 | -$20,852 | 69% |
| IRNP02 |  | build + 2x | $528,276 | -$37,849 | -$15,774 | -$20,852 | 69% |
| IRNP02 |  | build + 3x | $545,348 | -$37,548 | -$18,338 | -$20,852 | 70% |
| IRNP02 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP02 |  | build + 1x | $358,823 | -$63,567 | -$32,292 | -$28,640 | 77% |
| IRNP02 |  | build + 2x | $357,309 | -$67,910 | -$31,846 | -$28,640 | 77% |
| IRNP02 |  | build + 3x | $355,795 | -$72,252 | -$31,400 | -$28,640 | 77% |
| IRNP02 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP02 |  | build + 1x | $870,029 | -$63,567 | -$32,292 | -$28,640 | 73% |
| IRNP02 |  | build + 2x | $885,585 | -$67,910 | -$31,846 | -$28,640 | 73% |
| IRNP02 |  | build + 3x | $901,142 | -$72,252 | -$31,400 | -$28,640 | 73% |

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
| 8 | 2025-05-30 | -$14,249 | $296 |
| 9 | 2025-04-02 | -$12,753 | $150 |
| 10 | 2023-09-22 | -$12,364 | $0 |

### IRNP03 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income $5,914, max DD -$11,257, worst week -$5,699, worst day -$6,005.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made -$1,294 (-0% offset), negative in 3 of 10. 20 worst days: candidate $1,513 on build -$291,707 (negative on 0 of 20). 10 worst weeks: candidate -$3,129 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP03 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP03 |  | build + 1x | $150,501 | -$10,510 | -$2,753 | -$5,301 | 46% |
| IRNP03 |  | build + 2x | $155,189 | -$10,059 | -$2,302 | -$5,000 | 43% |
| IRNP03 |  | build + 3x | $159,876 | -$9,608 | -$1,851 | -$4,785 | 43% |
| IRNP03 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP03 |  | build + 1x | $198,986 | -$56,157 | -$17,121 | -$20,482 | 66% |
| IRNP03 |  | build + 2x | $202,103 | -$60,573 | -$22,740 | -$20,482 | 64% |
| IRNP03 |  | build + 3x | $205,220 | -$64,990 | -$28,359 | -$21,494 | 64% |
| IRNP03 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP03 |  | build + 1x | $499,025 | -$37,689 | -$16,686 | -$20,852 | 70% |
| IRNP03 |  | build + 2x | $503,915 | -$36,927 | -$16,385 | -$20,852 | 72% |
| IRNP03 |  | build + 3x | $508,805 | -$36,166 | -$16,084 | -$21,442 | 72% |
| IRNP03 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP03 |  | build + 1x | $361,361 | -$57,414 | -$32,438 | -$28,640 | 75% |
| IRNP03 |  | build + 2x | $362,385 | -$60,573 | -$32,137 | -$28,640 | 75% |
| IRNP03 |  | build + 3x | $363,409 | -$64,990 | -$36,963 | -$28,640 | 76% |
| IRNP03 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP03 |  | build + 1x | $860,386 | -$57,414 | -$32,438 | -$28,640 | 73% |
| IRNP03 |  | build + 2x | $866,300 | -$60,573 | -$32,137 | -$28,640 | 74% |
| IRNP03 |  | build + 3x | $872,214 | -$64,990 | -$36,963 | -$28,640 | 74% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $0 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $150 |
| 6 | 2024-04-04 | -$15,393 | $150 |
| 7 | 2025-05-15 | -$14,830 | $306 |
| 8 | 2025-05-30 | -$14,249 | $150 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $155 |

### IRNP04 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income $5,914, max DD -$11,257, worst week -$5,699, worst day -$6,005.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made -$1,294 (-0% offset), negative in 3 of 10. 20 worst days: candidate $1,513 on build -$291,707 (negative on 0 of 20). 10 worst weeks: candidate -$3,129 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP04 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP04 |  | build + 1x | $150,501 | -$10,510 | -$2,753 | -$5,301 | 46% |
| IRNP04 |  | build + 2x | $155,189 | -$10,059 | -$2,302 | -$5,000 | 43% |
| IRNP04 |  | build + 3x | $159,876 | -$9,608 | -$1,851 | -$4,785 | 43% |
| IRNP04 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP04 |  | build + 1x | $198,986 | -$56,157 | -$17,121 | -$20,482 | 66% |
| IRNP04 |  | build + 2x | $202,103 | -$60,573 | -$22,740 | -$20,482 | 64% |
| IRNP04 |  | build + 3x | $205,220 | -$64,990 | -$28,359 | -$21,494 | 64% |
| IRNP04 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP04 |  | build + 1x | $499,025 | -$37,689 | -$16,686 | -$20,852 | 70% |
| IRNP04 |  | build + 2x | $503,915 | -$36,927 | -$16,385 | -$20,852 | 72% |
| IRNP04 |  | build + 3x | $508,805 | -$36,166 | -$16,084 | -$21,442 | 72% |
| IRNP04 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP04 |  | build + 1x | $361,361 | -$57,414 | -$32,438 | -$28,640 | 75% |
| IRNP04 |  | build + 2x | $362,385 | -$60,573 | -$32,137 | -$28,640 | 75% |
| IRNP04 |  | build + 3x | $363,409 | -$64,990 | -$36,963 | -$28,640 | 76% |
| IRNP04 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP04 |  | build + 1x | $860,386 | -$57,414 | -$32,438 | -$28,640 | 73% |
| IRNP04 |  | build + 2x | $866,300 | -$60,573 | -$32,137 | -$28,640 | 74% |
| IRNP04 |  | build + 3x | $872,214 | -$64,990 | -$36,963 | -$28,640 | 74% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $0 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $150 |
| 6 | 2024-04-04 | -$15,393 | $150 |
| 7 | 2025-05-15 | -$14,830 | $306 |
| 8 | 2025-05-30 | -$14,249 | $150 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $155 |

### IRNP05 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income -$4,096, max DD -$28,076, worst week -$5,849, worst day -$6,005.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made -$8,383 (-2% offset), negative in 5 of 10. 20 worst days: candidate -$8,022 on build -$291,707 (negative on 3 of 20). 10 worst weeks: candidate -$4,800 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP05 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP05 |  | build + 1x | $150,507 | -$10,665 | -$2,758 | -$5,456 | 46% |
| IRNP05 |  | build + 2x | $155,200 | -$10,369 | -$2,312 | -$6,089 | 42% |
| IRNP05 |  | build + 3x | $159,894 | -$10,074 | -$1,866 | -$9,133 | 40% |
| IRNP05 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP05 |  | build + 1x | $200,426 | -$54,122 | -$19,567 | -$20,482 | 66% |
| IRNP05 |  | build + 2x | $204,982 | -$56,504 | -$25,416 | -$20,482 | 63% |
| IRNP05 |  | build + 3x | $209,539 | -$58,886 | -$31,265 | -$20,482 | 63% |
| IRNP05 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP05 |  | build + 1x | $494,174 | -$36,772 | -$15,934 | -$20,396 | 70% |
| IRNP05 |  | build + 2x | $494,214 | -$35,093 | -$16,189 | -$20,839 | 71% |
| IRNP05 |  | build + 3x | $494,254 | -$43,554 | -$21,743 | -$25,819 | 73% |
| IRNP05 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP05 |  | build + 1x | $356,202 | -$63,053 | -$32,452 | -$28,489 | 76% |
| IRNP05 |  | build + 2x | $352,066 | -$70,930 | -$32,165 | -$33,881 | 75% |
| IRNP05 |  | build + 3x | $347,930 | -$78,808 | -$31,878 | -$39,630 | 76% |
| IRNP05 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP05 |  | build + 1x | $850,376 | -$63,053 | -$32,452 | -$28,489 | 73% |
| IRNP05 |  | build + 2x | $846,280 | -$70,930 | -$32,165 | -$33,881 | 73% |
| IRNP05 |  | build + 3x | $842,183 | -$78,808 | -$31,878 | -$39,630 | 74% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $150 |
| 2 | 2025-07-31 | -$22,382 | -$5,749 |
| 3 | 2024-07-18 | -$20,852 | $456 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $150 |
| 6 | 2024-04-04 | -$15,393 | $155 |
| 7 | 2025-05-15 | -$14,830 | $150 |
| 8 | 2025-05-30 | -$14,249 | -$19 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $301 |

### IRNP06 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income $55,559, max DD -$10,640, worst week -$5,925, worst day -$5,925.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $3,439 (1% offset), negative in 4 of 10. 20 worst days: candidate -$11,346 on build -$291,707 (negative on 4 of 20). 10 worst weeks: candidate -$1,110 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP06 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP06 |  | build + 1x | $155,129 | -$10,069 | -$789 | -$5,161 | 43% |
| IRNP06 |  | build + 2x | $164,444 | -$9,878 | $1,626 | -$5,094 | 42% |
| IRNP06 |  | build + 3x | $173,758 | -$9,878 | $3,088 | -$5,094 | 40% |
| IRNP06 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP06 |  | build + 1x | $207,942 | -$55,115 | -$17,427 | -$20,482 | 64% |
| IRNP06 |  | build + 2x | $220,016 | -$58,489 | -$23,351 | -$20,482 | 63% |
| IRNP06 |  | build + 3x | $232,089 | -$62,055 | -$29,276 | -$21,960 | 62% |
| IRNP06 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP06 |  | build + 1x | $519,351 | -$38,004 | -$18,224 | -$20,852 | 70% |
| IRNP06 |  | build + 2x | $544,568 | -$37,825 | -$19,462 | -$22,957 | 70% |
| IRNP06 |  | build + 3x | $569,786 | -$40,319 | -$20,700 | -$28,501 | 70% |
| IRNP06 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP06 |  | build + 1x | $390,679 | -$60,235 | -$30,764 | -$27,878 | 74% |
| IRNP06 |  | build + 2x | $421,021 | -$65,295 | -$28,790 | -$27,116 | 73% |
| IRNP06 |  | build + 3x | $451,362 | -$70,355 | -$32,727 | -$26,355 | 72% |
| IRNP06 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP06 |  | build + 1x | $910,031 | -$60,235 | -$30,764 | -$27,878 | 72% |
| IRNP06 |  | build + 2x | $965,589 | -$65,295 | -$28,790 | -$27,116 | 72% |
| IRNP06 |  | build + 3x | $1,021,148 | -$70,355 | -$32,727 | -$28,501 | 71% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $762 |
| 2 | 2025-07-31 | -$22,382 | $451 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | -$1,839 |
| 6 | 2024-04-04 | -$15,393 | $150 |
| 7 | 2025-05-15 | -$14,830 | $737 |
| 8 | 2025-05-30 | -$14,249 | $606 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $150 |

### IRNP07 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income $36,017, max DD -$8,839, worst week -$7,471, worst day -$5,990.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $3,309 (1% offset), negative in 3 of 10. 20 worst days: candidate $444 on build -$291,707 (negative on 2 of 20). 10 worst weeks: candidate $3,078 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP07 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP07 |  | build + 1x | $141,709 | -$11,164 | -$2,661 | -$6,807 | 46% |
| IRNP07 |  | build + 2x | $137,605 | -$17,618 | -$2,117 | -$12,191 | 49% |
| IRNP07 |  | build + 3x | $133,500 | -$25,443 | -$7,895 | -$17,574 | 52% |
| IRNP07 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP07 |  | build + 1x | $190,445 | -$55,636 | -$16,745 | -$20,177 | 66% |
| IRNP07 |  | build + 2x | $185,021 | -$59,531 | -$21,988 | -$19,871 | 68% |
| IRNP07 |  | build + 3x | $179,597 | -$63,426 | -$27,231 | -$19,566 | 69% |
| IRNP07 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP07 |  | build + 1x | $515,538 | -$40,618 | -$18,381 | -$23,621 | 71% |
| IRNP07 |  | build + 2x | $536,942 | -$42,786 | -$21,000 | -$26,390 | 70% |
| IRNP07 |  | build + 3x | $558,346 | -$44,954 | -$23,619 | -$29,159 | 69% |
| IRNP07 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP07 |  | build + 1x | $374,951 | -$60,002 | -$31,846 | -$28,339 | 75% |
| IRNP07 |  | build + 2x | $389,564 | -$60,778 | -$30,954 | -$28,038 | 75% |
| IRNP07 |  | build + 3x | $404,178 | -$63,426 | -$30,062 | -$27,738 | 75% |
| IRNP07 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP07 |  | build + 1x | $890,489 | -$60,002 | -$31,846 | -$28,339 | 73% |
| IRNP07 |  | build + 2x | $926,507 | -$60,778 | -$30,954 | -$28,038 | 72% |
| IRNP07 |  | build + 3x | $962,524 | -$63,426 | -$30,062 | -$29,159 | 72% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $301 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | -$2,769 |
| 4 | 2026-07-02 | -$20,482 | $306 |
| 5 | 2024-05-23 | -$16,485 | $301 |
| 6 | 2024-04-04 | -$15,393 | $596 |
| 7 | 2025-05-15 | -$14,830 | $0 |
| 8 | 2025-05-30 | -$14,249 | $441 |
| 9 | 2025-04-02 | -$12,753 | $0 |
| 10 | 2023-09-22 | -$12,364 | $451 |

### IRNP08 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income $65,543, max DD -$8,639, worst week -$5,148, worst day -$5,974.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $19,027 (5% offset), negative in 1 of 10. 20 worst days: candidate $1,799 on build -$291,707 (negative on 0 of 20). 10 worst weeks: candidate $6,053 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP08 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP08 |  | build + 1x | $150,619 | -$10,655 | -$2,898 | -$5,446 | 45% |
| IRNP08 |  | build + 2x | $155,424 | -$10,349 | -$2,593 | -$5,291 | 45% |
| IRNP08 |  | build + 3x | $160,230 | -$10,044 | -$2,287 | -$5,136 | 43% |
| IRNP08 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP08 |  | build + 1x | $207,599 | -$46,925 | -$12,656 | -$20,482 | 63% |
| IRNP08 |  | build + 2x | $219,329 | -$42,110 | -$12,656 | -$20,482 | 61% |
| IRNP08 |  | build + 3x | $231,059 | -$37,295 | -$12,656 | -$20,482 | 60% |
| IRNP08 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP08 |  | build + 1x | $519,415 | -$38,519 | -$16,530 | -$20,701 | 70% |
| IRNP08 |  | build + 2x | $544,696 | -$38,665 | -$16,074 | -$20,551 | 70% |
| IRNP08 |  | build + 3x | $569,977 | -$39,067 | -$15,618 | -$20,401 | 69% |
| IRNP08 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP08 |  | build + 1x | $400,600 | -$54,569 | -$32,443 | -$28,640 | 74% |
| IRNP08 |  | build + 2x | $440,862 | -$53,962 | -$32,147 | -$28,640 | 72% |
| IRNP08 |  | build + 3x | $481,124 | -$53,356 | -$31,851 | -$28,640 | 70% |
| IRNP08 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP08 |  | build + 1x | $920,015 | -$54,569 | -$32,443 | -$28,640 | 72% |
| IRNP08 |  | build + 2x | $985,558 | -$53,962 | -$32,147 | -$28,640 | 71% |
| IRNP08 |  | build + 3x | $1,051,102 | -$53,356 | -$31,851 | -$28,640 | 69% |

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
| 10 | 2023-09-22 | -$12,364 | $145 |

### IRNP09 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income -$7,012, max DD -$19,579, worst week -$7,822, worst day -$6,050.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $6,929 (2% offset), negative in 1 of 10. 20 worst days: candidate -$10,127 on build -$291,707 (negative on 3 of 20). 10 worst weeks: candidate $133 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP09 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP09 |  | build + 1x | $146,871 | -$10,815 | -$2,758 | -$5,456 | 48% |
| IRNP09 |  | build + 2x | $147,928 | -$10,670 | -$2,312 | -$5,311 | 43% |
| IRNP09 |  | build + 3x | $148,984 | -$10,525 | -$1,866 | -$7,703 | 42% |
| IRNP09 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP09 |  | build + 1x | $201,387 | -$51,202 | -$13,562 | -$20,482 | 65% |
| IRNP09 |  | build + 2x | $206,906 | -$50,663 | -$14,014 | -$20,482 | 62% |
| IRNP09 |  | build + 3x | $212,425 | -$50,125 | -$14,693 | -$20,482 | 60% |
| IRNP09 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP09 |  | build + 1x | $499,966 | -$37,238 | -$16,084 | -$21,152 | 70% |
| IRNP09 |  | build + 2x | $505,797 | -$36,025 | -$23,215 | -$26,912 | 70% |
| IRNP09 |  | build + 3x | $511,628 | -$36,750 | -$31,038 | -$32,671 | 70% |
| IRNP09 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP09 |  | build + 1x | $347,495 | -$55,317 | -$32,127 | -$28,489 | 77% |
| IRNP09 |  | build + 2x | $334,652 | -$53,381 | -$31,516 | -$28,339 | 78% |
| IRNP09 |  | build + 3x | $321,809 | -$54,508 | -$36,217 | -$31,597 | 79% |
| IRNP09 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP09 |  | build + 1x | $847,460 | -$55,317 | -$32,127 | -$28,489 | 74% |
| IRNP09 |  | build + 2x | $840,449 | -$53,381 | -$31,516 | -$28,339 | 74% |
| IRNP09 |  | build + 3x | $833,437 | -$54,508 | -$36,217 | -$32,671 | 74% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $150 |
| 2 | 2025-07-31 | -$22,382 | $0 |
| 3 | 2024-07-18 | -$20,852 | $606 |
| 4 | 2026-07-02 | -$20,482 | $0 |
| 5 | 2024-05-23 | -$16,485 | $301 |
| 6 | 2024-04-04 | -$15,393 | -$5,759 |
| 7 | 2025-05-15 | -$14,830 | -$5,589 |
| 8 | 2025-05-30 | -$14,249 | $155 |
| 9 | 2025-04-02 | -$12,753 | $155 |
| 10 | 2023-09-22 | -$12,364 | -$1,194 |

### IRNP10 (NP session build) - exact engine, alone 2 lots; NY PM: at chance
Candidate alone (x1): income $20,107, max DD -$23,161, worst week -$8,919, worst day -$6,010.

In the build session's 10 deepest drawdowns: build lost $384,495, candidate made $8,933 (2% offset), negative in 5 of 10. 20 worst days: candidate -$9,298 on build -$291,707 (negative on 3 of 20). 10 worst weeks: candidate $2,246 on -$199,948.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNP10 | L3M | build alone | $145,814 | -$10,961 | -$3,204 | -$5,602 | 48% |
| IRNP10 |  | build + 1x | $151,922 | -$11,730 | -$3,658 | -$6,991 | 40% |
| IRNP10 |  | build + 2x | $158,030 | -$13,171 | -$4,111 | -$8,381 | 37% |
| IRNP10 |  | build + 3x | $164,137 | -$18,240 | -$4,565 | -$9,771 | 38% |
| IRNP10 | L6M | build alone | $195,869 | -$51,740 | -$13,717 | -$20,482 | 66% |
| IRNP10 |  | build + 1x | $205,041 | -$53,020 | -$17,121 | -$20,167 | 63% |
| IRNP10 |  | build + 2x | $214,214 | -$54,300 | -$22,741 | -$19,852 | 60% |
| IRNP10 |  | build + 3x | $223,386 | -$55,580 | -$28,360 | -$21,960 | 60% |
| IRNP10 | fold A | build alone | $494,134 | -$38,450 | -$16,986 | -$20,852 | 70% |
| IRNP10 |  | build + 1x | $489,356 | -$38,184 | -$18,210 | -$21,398 | 72% |
| IRNP10 |  | build + 2x | $484,577 | -$37,918 | -$19,434 | -$27,402 | 73% |
| IRNP10 |  | build + 3x | $479,798 | -$39,552 | -$24,653 | -$33,407 | 72% |
| IRNP10 | fold B | build alone | $360,338 | -$59,225 | -$32,738 | -$28,640 | 75% |
| IRNP10 |  | build + 1x | $385,223 | -$55,532 | -$34,426 | -$28,014 | 74% |
| IRNP10 |  | build + 2x | $410,109 | -$55,890 | -$38,289 | -$27,388 | 72% |
| IRNP10 |  | build + 3x | $434,995 | -$56,247 | -$42,153 | -$26,763 | 72% |
| IRNP10 | all 42 months | build alone | $854,472 | -$59,225 | -$32,738 | -$28,640 | 73% |
| IRNP10 |  | build + 1x | $874,579 | -$55,532 | -$34,426 | -$28,014 | 73% |
| IRNP10 |  | build + 2x | $894,686 | -$55,890 | -$38,289 | -$27,402 | 73% |
| IRNP10 |  | build + 3x | $914,793 | -$56,247 | -$42,153 | -$33,407 | 72% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-10-31 | -$28,640 | $626 |
| 2 | 2025-07-31 | -$22,382 | $621 |
| 3 | 2024-07-18 | -$20,852 | $0 |
| 4 | 2026-07-02 | -$20,482 | $315 |
| 5 | 2024-05-23 | -$16,485 | $310 |
| 6 | 2024-04-04 | -$15,393 | -$6,005 |
| 7 | 2025-05-15 | -$14,830 | $310 |
| 8 | 2025-05-30 | -$14,249 | $315 |
| 9 | 2025-04-02 | -$12,753 | $626 |
| 10 | 2023-09-22 | -$12,364 | $315 |

### IRNY01 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $38,899, max DD -$10,777, worst week -$5,529, worst day -$5,829.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,070 (1% offset), negative in 1 of 10. 20 worst days: candidate -$861 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,510 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY01 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY01 |  | build + 1x | $237,786 | -$81,076 | -$44,588 | -$40,235 | 65% |
| IRNY01 |  | build + 2x | $242,746 | -$80,630 | -$44,292 | -$40,235 | 65% |
| IRNY01 |  | build + 3x | $247,707 | -$80,184 | -$43,997 | -$40,235 | 65% |
| IRNY01 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY01 |  | build + 1x | $852,359 | -$81,076 | -$44,588 | -$40,235 | 61% |
| IRNY01 |  | build + 2x | $864,205 | -$80,630 | -$44,292 | -$40,235 | 61% |
| IRNY01 |  | build + 3x | $876,050 | -$80,184 | -$43,997 | -$40,235 | 60% |
| IRNY01 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY01 |  | build + 1x | $1,026,407 | -$122,663 | -$56,587 | -$39,202 | 82% |
| IRNY01 |  | build + 2x | $1,041,096 | -$121,315 | -$56,291 | -$39,202 | 81% |
| IRNY01 |  | build + 3x | $1,055,784 | -$119,967 | -$55,995 | -$39,202 | 81% |
| IRNY01 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY01 |  | build + 1x | $1,350,684 | -$123,048 | -$70,035 | -$45,848 | 79% |
| IRNY01 |  | build + 2x | $1,374,894 | -$125,424 | -$69,574 | -$45,697 | 79% |
| IRNY01 |  | build + 3x | $1,399,104 | -$127,800 | -$69,113 | -$45,547 | 78% |
| IRNY01 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY01 |  | build + 1x | $2,377,091 | -$123,048 | -$70,035 | -$45,848 | 81% |
| IRNY01 |  | build + 2x | $2,415,990 | -$125,424 | -$69,574 | -$45,697 | 80% |
| IRNY01 |  | build + 3x | $2,454,889 | -$127,800 | -$69,113 | -$45,547 | 79% |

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
| 8 | 2026-08-05 | -$36,065 | $145 |
| 9 | 2026-03-24 | -$35,987 | $155 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY02 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $38,899, max DD -$10,777, worst week -$5,529, worst day -$5,829.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,070 (1% offset), negative in 1 of 10. 20 worst days: candidate -$861 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,510 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY02 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY02 |  | build + 1x | $237,786 | -$81,076 | -$44,588 | -$40,235 | 65% |
| IRNY02 |  | build + 2x | $242,746 | -$80,630 | -$44,292 | -$40,235 | 65% |
| IRNY02 |  | build + 3x | $247,707 | -$80,184 | -$43,997 | -$40,235 | 65% |
| IRNY02 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY02 |  | build + 1x | $852,359 | -$81,076 | -$44,588 | -$40,235 | 61% |
| IRNY02 |  | build + 2x | $864,205 | -$80,630 | -$44,292 | -$40,235 | 61% |
| IRNY02 |  | build + 3x | $876,050 | -$80,184 | -$43,997 | -$40,235 | 60% |
| IRNY02 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY02 |  | build + 1x | $1,026,407 | -$122,663 | -$56,587 | -$39,202 | 82% |
| IRNY02 |  | build + 2x | $1,041,096 | -$121,315 | -$56,291 | -$39,202 | 81% |
| IRNY02 |  | build + 3x | $1,055,784 | -$119,967 | -$55,995 | -$39,202 | 81% |
| IRNY02 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY02 |  | build + 1x | $1,350,684 | -$123,048 | -$70,035 | -$45,848 | 79% |
| IRNY02 |  | build + 2x | $1,374,894 | -$125,424 | -$69,574 | -$45,697 | 79% |
| IRNY02 |  | build + 3x | $1,399,104 | -$127,800 | -$69,113 | -$45,547 | 78% |
| IRNY02 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY02 |  | build + 1x | $2,377,091 | -$123,048 | -$70,035 | -$45,848 | 81% |
| IRNY02 |  | build + 2x | $2,415,990 | -$125,424 | -$69,574 | -$45,697 | 80% |
| IRNY02 |  | build + 3x | $2,454,889 | -$127,800 | -$69,113 | -$45,547 | 79% |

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
| 8 | 2026-08-05 | -$36,065 | $145 |
| 9 | 2026-03-24 | -$35,987 | $155 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY03 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $38,899, max DD -$10,777, worst week -$5,529, worst day -$5,829.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,070 (1% offset), negative in 1 of 10. 20 worst days: candidate -$861 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,510 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY03 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY03 |  | build + 1x | $237,786 | -$81,076 | -$44,588 | -$40,235 | 65% |
| IRNY03 |  | build + 2x | $242,746 | -$80,630 | -$44,292 | -$40,235 | 65% |
| IRNY03 |  | build + 3x | $247,707 | -$80,184 | -$43,997 | -$40,235 | 65% |
| IRNY03 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY03 |  | build + 1x | $852,359 | -$81,076 | -$44,588 | -$40,235 | 61% |
| IRNY03 |  | build + 2x | $864,205 | -$80,630 | -$44,292 | -$40,235 | 61% |
| IRNY03 |  | build + 3x | $876,050 | -$80,184 | -$43,997 | -$40,235 | 60% |
| IRNY03 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY03 |  | build + 1x | $1,026,407 | -$122,663 | -$56,587 | -$39,202 | 82% |
| IRNY03 |  | build + 2x | $1,041,096 | -$121,315 | -$56,291 | -$39,202 | 81% |
| IRNY03 |  | build + 3x | $1,055,784 | -$119,967 | -$55,995 | -$39,202 | 81% |
| IRNY03 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY03 |  | build + 1x | $1,350,684 | -$123,048 | -$70,035 | -$45,848 | 79% |
| IRNY03 |  | build + 2x | $1,374,894 | -$125,424 | -$69,574 | -$45,697 | 79% |
| IRNY03 |  | build + 3x | $1,399,104 | -$127,800 | -$69,113 | -$45,547 | 78% |
| IRNY03 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY03 |  | build + 1x | $2,377,091 | -$123,048 | -$70,035 | -$45,848 | 81% |
| IRNY03 |  | build + 2x | $2,415,990 | -$125,424 | -$69,574 | -$45,697 | 80% |
| IRNY03 |  | build + 3x | $2,454,889 | -$127,800 | -$69,113 | -$45,547 | 79% |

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
| 8 | 2026-08-05 | -$36,065 | $145 |
| 9 | 2026-03-24 | -$35,987 | $155 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY04 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $38,899, max DD -$10,777, worst week -$5,529, worst day -$5,829.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $12,070 (1% offset), negative in 1 of 10. 20 worst days: candidate -$861 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,510 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY04 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY04 |  | build + 1x | $237,786 | -$81,076 | -$44,588 | -$40,235 | 65% |
| IRNY04 |  | build + 2x | $242,746 | -$80,630 | -$44,292 | -$40,235 | 65% |
| IRNY04 |  | build + 3x | $247,707 | -$80,184 | -$43,997 | -$40,235 | 65% |
| IRNY04 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY04 |  | build + 1x | $852,359 | -$81,076 | -$44,588 | -$40,235 | 61% |
| IRNY04 |  | build + 2x | $864,205 | -$80,630 | -$44,292 | -$40,235 | 61% |
| IRNY04 |  | build + 3x | $876,050 | -$80,184 | -$43,997 | -$40,235 | 60% |
| IRNY04 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY04 |  | build + 1x | $1,026,407 | -$122,663 | -$56,587 | -$39,202 | 82% |
| IRNY04 |  | build + 2x | $1,041,096 | -$121,315 | -$56,291 | -$39,202 | 81% |
| IRNY04 |  | build + 3x | $1,055,784 | -$119,967 | -$55,995 | -$39,202 | 81% |
| IRNY04 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY04 |  | build + 1x | $1,350,684 | -$123,048 | -$70,035 | -$45,848 | 79% |
| IRNY04 |  | build + 2x | $1,374,894 | -$125,424 | -$69,574 | -$45,697 | 79% |
| IRNY04 |  | build + 3x | $1,399,104 | -$127,800 | -$69,113 | -$45,547 | 78% |
| IRNY04 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY04 |  | build + 1x | $2,377,091 | -$123,048 | -$70,035 | -$45,848 | 81% |
| IRNY04 |  | build + 2x | $2,415,990 | -$125,424 | -$69,574 | -$45,697 | 80% |
| IRNY04 |  | build + 3x | $2,454,889 | -$127,800 | -$69,113 | -$45,547 | 79% |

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
| 8 | 2026-08-05 | -$36,065 | $145 |
| 9 | 2026-03-24 | -$35,987 | $155 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY05 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $63,201, max DD -$11,469, worst week -$6,038, worst day -$5,790.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $17,263 (2% offset), negative in 2 of 10. 20 worst days: candidate $289 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $536 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY05 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY05 |  | build + 1x | $246,705 | -$80,153 | -$43,515 | -$40,235 | 65% |
| IRNY05 |  | build + 2x | $260,584 | -$78,785 | -$42,146 | -$40,235 | 65% |
| IRNY05 |  | build + 3x | $274,464 | -$77,416 | -$40,778 | -$40,235 | 63% |
| IRNY05 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY05 |  | build + 1x | $856,795 | -$80,153 | -$44,817 | -$40,235 | 62% |
| IRNY05 |  | build + 2x | $873,076 | -$78,785 | -$50,260 | -$40,235 | 62% |
| IRNY05 |  | build + 3x | $889,357 | -$77,416 | -$55,704 | -$40,235 | 61% |
| IRNY05 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY05 |  | build + 1x | $1,045,471 | -$124,089 | -$54,584 | -$42,746 | 81% |
| IRNY05 |  | build + 2x | $1,079,224 | -$124,167 | -$52,286 | -$48,536 | 82% |
| IRNY05 |  | build + 3x | $1,112,977 | -$124,245 | -$52,285 | -$54,325 | 81% |
| IRNY05 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY05 |  | build + 1x | $1,355,923 | -$122,609 | -$71,360 | -$45,642 | 79% |
| IRNY05 |  | build + 2x | $1,385,371 | -$124,547 | -$72,223 | -$45,286 | 78% |
| IRNY05 |  | build + 3x | $1,414,820 | -$126,485 | -$73,087 | -$44,930 | 77% |
| IRNY05 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY05 |  | build + 1x | $2,401,394 | -$124,089 | -$71,360 | -$45,642 | 80% |
| IRNY05 |  | build + 2x | $2,464,595 | -$124,547 | -$72,223 | -$48,536 | 80% |
| IRNY05 |  | build + 3x | $2,527,796 | -$126,485 | -$73,087 | -$54,325 | 79% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $356 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $0 |
| 4 | 2024-10-04 | -$39,202 | $0 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | -$5,790 |
| 7 | 2026-09-25 | -$36,638 | $0 |
| 8 | 2026-08-05 | -$36,065 | $911 |
| 9 | 2026-03-24 | -$35,987 | $230 |
| 10 | 2026-02-20 | -$35,159 | $230 |

### IRNY06 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $71,520, max DD -$6,669, worst week -$5,378, worst day -$5,829.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $20,094 (2% offset), negative in 1 of 10. 20 worst days: candidate $4,372 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $7,210 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY06 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY06 |  | build + 1x | $237,408 | -$79,868 | -$44,137 | -$40,080 | 65% |
| IRNY06 |  | build + 2x | $241,990 | -$78,215 | -$43,390 | -$39,924 | 65% |
| IRNY06 |  | build + 3x | $246,573 | -$76,561 | -$42,644 | -$39,769 | 63% |
| IRNY06 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY06 |  | build + 1x | $851,207 | -$79,868 | -$44,137 | -$40,080 | 61% |
| IRNY06 |  | build + 2x | $861,899 | -$78,215 | -$43,390 | -$39,924 | 61% |
| IRNY06 |  | build + 3x | $872,592 | -$76,561 | -$42,644 | -$39,769 | 60% |
| IRNY06 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY06 |  | build + 1x | $1,040,781 | -$122,227 | -$56,136 | -$38,751 | 81% |
| IRNY06 |  | build + 2x | $1,069,845 | -$120,442 | -$55,389 | -$38,300 | 81% |
| IRNY06 |  | build + 3x | $1,098,908 | -$118,658 | -$54,643 | -$37,849 | 80% |
| IRNY06 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY06 |  | build + 1x | $1,368,931 | -$118,111 | -$70,045 | -$45,547 | 78% |
| IRNY06 |  | build + 2x | $1,411,387 | -$115,551 | -$69,594 | -$45,096 | 77% |
| IRNY06 |  | build + 3x | $1,453,843 | -$112,990 | -$69,143 | -$44,645 | 76% |
| IRNY06 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY06 |  | build + 1x | $2,409,712 | -$122,227 | -$70,045 | -$45,547 | 80% |
| IRNY06 |  | build + 2x | $2,481,232 | -$120,442 | -$69,594 | -$45,096 | 79% |
| IRNY06 |  | build + 3x | $2,552,751 | -$118,658 | -$69,143 | -$44,645 | 78% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $451 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $155 |
| 4 | 2024-10-04 | -$39,202 | $451 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | $451 |
| 7 | 2026-09-25 | -$36,638 | $907 |
| 8 | 2026-08-05 | -$36,065 | -$905 |
| 9 | 2026-03-24 | -$35,987 | $0 |
| 10 | 2026-02-20 | -$35,159 | $150 |

### IRNY07 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $30,758, max DD -$8,397, worst week -$6,989, worst day -$5,990.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $5,939 (1% offset), negative in 2 of 10. 20 worst days: candidate -$49 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate -$1,268 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY07 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY07 |  | build + 1x | $241,691 | -$79,297 | -$42,954 | -$40,085 | 66% |
| IRNY07 |  | build + 2x | $250,557 | -$77,072 | -$41,025 | -$39,934 | 65% |
| IRNY07 |  | build + 3x | $259,423 | -$74,847 | -$39,096 | -$39,784 | 63% |
| IRNY07 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY07 |  | build + 1x | $846,230 | -$79,297 | -$48,749 | -$40,085 | 62% |
| IRNY07 |  | build + 2x | $851,945 | -$77,072 | -$54,458 | -$39,934 | 61% |
| IRNY07 |  | build + 3x | $857,661 | -$79,253 | -$60,167 | -$39,784 | 60% |
| IRNY07 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY07 |  | build + 1x | $1,023,606 | -$122,964 | -$56,732 | -$39,052 | 82% |
| IRNY07 |  | build + 2x | $1,035,494 | -$121,917 | -$56,582 | -$39,966 | 81% |
| IRNY07 |  | build + 3x | $1,047,382 | -$120,869 | -$56,431 | -$42,536 | 81% |
| IRNY07 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY07 |  | build + 1x | $1,345,345 | -$120,089 | -$70,351 | -$45,848 | 79% |
| IRNY07 |  | build + 2x | $1,364,215 | -$119,507 | -$70,205 | -$45,697 | 79% |
| IRNY07 |  | build + 3x | $1,383,086 | -$118,925 | -$70,060 | -$45,547 | 78% |
| IRNY07 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY07 |  | build + 1x | $2,368,951 | -$122,964 | -$70,351 | -$45,848 | 80% |
| IRNY07 |  | build + 2x | $2,399,709 | -$121,917 | -$70,205 | -$45,697 | 80% |
| IRNY07 |  | build + 3x | $2,430,468 | -$120,869 | -$70,060 | -$45,547 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $150 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $150 |
| 4 | 2024-10-04 | -$39,202 | $150 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | $0 |
| 7 | 2026-09-25 | -$36,638 | $296 |
| 8 | 2026-08-05 | -$36,065 | $0 |
| 9 | 2026-03-24 | -$35,987 | $0 |
| 10 | 2026-02-20 | -$35,159 | $0 |

### IRNY08 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $74,431, max DD -$19,526, worst week -$5,990, worst day -$5,990.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $18,723 (2% offset), negative in 2 of 10. 20 worst days: candidate $4,670 on build -$708,761 (negative on 0 of 20). 10 worst weeks: candidate -$1,907 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY08 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY08 |  | build + 1x | $243,814 | -$80,324 | -$43,831 | -$39,774 | 65% |
| IRNY08 |  | build + 2x | $254,802 | -$79,127 | -$42,779 | -$39,313 | 62% |
| IRNY08 |  | build + 3x | $265,790 | -$77,929 | -$41,727 | -$38,852 | 60% |
| IRNY08 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY08 |  | build + 1x | $853,024 | -$80,324 | -$43,831 | -$39,774 | 61% |
| IRNY08 |  | build + 2x | $865,533 | -$79,127 | -$42,779 | -$41,058 | 60% |
| IRNY08 |  | build + 3x | $878,043 | -$77,929 | -$41,727 | -$46,552 | 59% |
| IRNY08 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY08 |  | build + 1x | $1,034,225 | -$127,731 | -$62,872 | -$38,902 | 82% |
| IRNY08 |  | build + 2x | $1,056,732 | -$131,451 | -$68,862 | -$38,601 | 82% |
| IRNY08 |  | build + 3x | $1,079,240 | -$138,043 | -$74,851 | -$38,300 | 81% |
| IRNY08 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY08 |  | build + 1x | $1,378,398 | -$118,281 | -$69,138 | -$45,542 | 78% |
| IRNY08 |  | build + 2x | $1,430,322 | -$115,891 | -$67,780 | -$45,086 | 77% |
| IRNY08 |  | build + 3x | $1,482,246 | -$113,501 | -$66,422 | -$46,552 | 76% |
| IRNY08 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY08 |  | build + 1x | $2,412,623 | -$127,731 | -$69,138 | -$45,542 | 80% |
| IRNY08 |  | build + 2x | $2,487,054 | -$131,451 | -$68,862 | -$45,086 | 79% |
| IRNY08 |  | build + 3x | $2,561,485 | -$138,043 | -$74,851 | -$46,552 | 79% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $456 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $461 |
| 4 | 2024-10-04 | -$39,202 | $301 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | $296 |
| 7 | 2026-09-25 | -$36,638 | $145 |
| 8 | 2026-08-05 | -$36,065 | $0 |
| 9 | 2026-03-24 | -$35,987 | $0 |
| 10 | 2026-02-20 | -$35,159 | $451 |

### IRNY09 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $36,375, max DD -$10,401, worst week -$5,794, worst day -$5,985.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $6,630 (1% offset), negative in 1 of 10. 20 worst days: candidate $2,866 on build -$708,761 (negative on 0 of 20). 10 worst weeks: candidate -$1,144 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY09 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY09 |  | build + 1x | $236,988 | -$80,931 | -$44,292 | -$39,924 | 65% |
| IRNY09 |  | build + 2x | $241,150 | -$80,339 | -$43,701 | -$39,614 | 66% |
| IRNY09 |  | build + 3x | $245,313 | -$79,748 | -$43,110 | -$39,303 | 65% |
| IRNY09 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY09 |  | build + 1x | $848,850 | -$80,931 | -$44,292 | -$39,924 | 61% |
| IRNY09 |  | build + 2x | $857,187 | -$80,339 | -$43,701 | -$39,614 | 62% |
| IRNY09 |  | build + 3x | $865,523 | -$79,748 | -$43,110 | -$39,303 | 61% |
| IRNY09 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY09 |  | build + 1x | $1,036,475 | -$122,212 | -$56,882 | -$38,902 | 82% |
| IRNY09 |  | build + 2x | $1,061,232 | -$120,413 | -$56,882 | -$38,601 | 81% |
| IRNY09 |  | build + 3x | $1,085,990 | -$118,614 | -$56,882 | -$38,956 | 80% |
| IRNY09 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY09 |  | build + 1x | $1,338,092 | -$119,028 | -$69,439 | -$45,692 | 79% |
| IRNY09 |  | build + 2x | $1,349,709 | -$120,670 | -$68,381 | -$45,387 | 80% |
| IRNY09 |  | build + 3x | $1,361,327 | -$126,921 | -$67,324 | -$45,081 | 79% |
| IRNY09 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY09 |  | build + 1x | $2,374,567 | -$122,212 | -$69,439 | -$45,692 | 81% |
| IRNY09 |  | build + 2x | $2,410,942 | -$120,670 | -$68,381 | -$45,387 | 81% |
| IRNY09 |  | build + 3x | $2,447,317 | -$126,921 | -$67,324 | -$45,081 | 80% |

Worst 10 days of the build session (candidate P&L the same day):

| # | day | build | candidate |
|---|---|---|---|
| 1 | 2025-07-14 | -$45,998 | $306 |
| 2 | 2026-03-17 | -$42,459 | $0 |
| 3 | 2026-08-13 | -$40,235 | $311 |
| 4 | 2024-10-04 | -$39,202 | $301 |
| 5 | 2026-06-24 | -$37,442 | $0 |
| 6 | 2024-10-23 | -$36,956 | $145 |
| 7 | 2026-09-25 | -$36,638 | $0 |
| 8 | 2026-08-05 | -$36,065 | $0 |
| 9 | 2026-03-24 | -$35,987 | $0 |
| 10 | 2026-02-20 | -$35,159 | $456 |

### IRNY10 (NY session build) - exact engine, alone 2 lots; NY AM: above chance only with the full-stop limit
Candidate alone (x1): income $47,872, max DD -$15,701, worst week -$5,509, worst day -$5,975.

In the build session's 10 deepest drawdowns: build lost $875,858, candidate made $13,792 (2% offset), negative in 2 of 10. 20 worst days: candidate -$2,851 on build -$708,761 (negative on 1 of 20). 10 worst weeks: candidate $1,713 on -$488,202.

| period | size | income | max DD | worst week | worst day | % days under water |
|---|---|---|---|---|---|---|
| IRNY10 | L3M | build alone | $232,825 | -$81,522 | -$44,883 | -$40,235 | 65% |
| IRNY10 |  | build + 1x | $243,682 | -$80,145 | -$43,507 | -$40,235 | 65% |
| IRNY10 |  | build + 2x | $254,538 | -$78,768 | -$42,130 | -$40,235 | 65% |
| IRNY10 |  | build + 3x | $265,394 | -$77,391 | -$40,753 | -$40,235 | 63% |
| IRNY10 | L6M | build alone | $840,514 | -$81,522 | -$44,883 | -$40,235 | 62% |
| IRNY10 |  | build + 1x | $849,383 | -$80,145 | -$47,298 | -$40,235 | 61% |
| IRNY10 |  | build + 2x | $858,252 | -$78,768 | -$51,555 | -$40,235 | 61% |
| IRNY10 |  | build + 3x | $867,121 | -$77,391 | -$55,813 | -$40,235 | 60% |
| IRNY10 | fold A | build alone | $1,011,718 | -$124,011 | -$56,882 | -$39,202 | 82% |
| IRNY10 |  | build + 1x | $1,045,683 | -$121,372 | -$56,422 | -$38,972 | 81% |
| IRNY10 |  | build + 2x | $1,079,649 | -$119,602 | -$55,961 | -$38,742 | 81% |
| IRNY10 |  | build + 3x | $1,113,614 | -$122,071 | -$55,500 | -$38,511 | 81% |
| IRNY10 | fold B | build alone | $1,326,474 | -$120,672 | -$70,496 | -$45,998 | 79% |
| IRNY10 |  | build + 1x | $1,340,381 | -$119,265 | -$69,805 | -$45,768 | 79% |
| IRNY10 |  | build + 2x | $1,354,288 | -$117,858 | -$69,114 | -$47,686 | 79% |
| IRNY10 |  | build + 3x | $1,368,194 | -$116,451 | -$68,423 | -$53,536 | 79% |
| IRNY10 | all 42 months | build alone | $2,338,192 | -$124,011 | -$70,496 | -$45,998 | 81% |
| IRNY10 |  | build + 1x | $2,386,064 | -$121,372 | -$69,805 | -$45,768 | 80% |
| IRNY10 |  | build + 2x | $2,433,936 | -$119,602 | -$69,114 | -$47,686 | 80% |
| IRNY10 |  | build + 3x | $2,481,809 | -$122,071 | -$68,423 | -$53,536 | 80% |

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
| 9 | 2026-03-24 | -$35,987 | -$5,850 |
| 10 | 2026-02-20 | -$35,159 | $0 |

### Selection row per candidate (rule chosen on fold A, tested on fold B)

| candidate | session | fold A: mean on build worst-decile days | p | rule (A > 0) | fold B mean | B same sign | corr(daily, build) A / B |
|---|---|---|---|---|---|---|---|
| IRAS01 | AS | $45 | 0.07 | pass | $50 | yes | 0.02 / 0.09 |
| IRAS02 | AS | -$81 | 1.00 | fail | -$78 | yes | 0.15 / 0.11 |
| IRAS03 | AS | $10 | 0.54 | pass | -$553 | NO | 0.03 / 0.04 |
| IRAS04 | AS | -$25 | 0.82 | fail | $114 | NO | -0.00 / -0.04 |
| IRAS05 | AS | -$25 | 0.82 | fail | $114 | NO | -0.00 / -0.04 |
| IRAS06 | AS | $42 | 0.16 | pass | $96 | yes | -0.04 / 0.09 |
| IRAS07 | AS | $55 | 0.06 | pass | $104 | yes | 0.04 / 0.05 |
| IRAS08 | AS | $17 | 0.48 | pass | -$94 | NO | 0.01 / 0.08 |
| IRAS09 | AS | $35 | 0.45 | pass | $208 | yes | -0.11 / 0.01 |
| IRAS10 | AS | $35 | 0.45 | pass | $208 | yes | -0.11 / 0.01 |
| IRLO01 | LO | $14 | 0.39 | pass | -$65 | NO | -0.05 / 0.08 |
| IRLO02 | LO | -$142 | 0.92 | fail | -$144 | yes | 0.04 / -0.01 |
| IRLO03 | LO | $196 | 0.00 | pass | $170 | yes | -0.14 / -0.02 |
| IRLO04 | LO | -$185 | 0.99 | fail | $97 | NO | 0.15 / 0.01 |
| IRLO05 | LO | -$96 | 0.85 | fail | -$2 | yes | -0.10 / 0.00 |
| IRLO06 | LO | -$177 | 0.98 | fail | -$154 | yes | 0.09 / -0.12 |
| IRLO07 | LO | -$513 | 1.00 | fail | $484 | NO | 0.24 / -0.06 |
| IRLO08 | LO | -$153 | 0.97 | fail | $168 | NO | -0.04 / -0.05 |
| IRLO09 | LO | -$44 | 0.83 | fail | -$47 | yes | 0.05 / 0.09 |
| IRLO10 | LO | -$44 | 0.82 | fail | -$72 | yes | 0.06 / 0.09 |
| IRNP01 | NP | -$52 | 0.88 | fail | $154 | NO | 0.03 / 0.03 |
| IRNP02 | NP | $58 | 0.41 | pass | -$6 | NO | 0.04 / -0.06 |
| IRNP03 | NP | $13 | 0.54 | pass | -$150 | NO | -0.00 / 0.10 |
| IRNP04 | NP | $13 | 0.54 | pass | -$150 | NO | -0.00 / 0.10 |
| IRNP05 | NP | -$11 | 0.59 | fail | -$216 | yes | -0.05 / 0.12 |
| IRNP06 | NP | -$39 | 0.82 | fail | $210 | NO | 0.06 / 0.09 |
| IRNP07 | NP | $65 | 0.45 | pass | $132 | yes | 0.07 / 0.00 |
| IRNP08 | NP | $151 | 0.00 | pass | $162 | yes | -0.08 / 0.04 |
| IRNP09 | NP | -$79 | 0.87 | fail | -$107 | yes | 0.07 / -0.05 |
| IRNP10 | NP | -$332 | 1.00 | fail | $187 | NO | 0.12 / -0.00 |
| IRNY01 | NY | $44 | 0.44 | pass | $30 | yes | -0.08 / 0.11 |
| IRNY02 | NY | $44 | 0.44 | pass | $30 | yes | -0.08 / 0.11 |
| IRNY03 | NY | $44 | 0.44 | pass | $30 | yes | -0.08 / 0.11 |
| IRNY04 | NY | $44 | 0.44 | pass | $30 | yes | -0.08 / 0.11 |
| IRNY05 | NY | -$99 | 0.96 | fail | $68 | NO | 0.06 / 0.00 |
| IRNY06 | NY | $140 | 0.09 | pass | $108 | yes | 0.00 / 0.07 |
| IRNY07 | NY | $17 | 0.64 | pass | -$44 | NO | -0.06 / 0.13 |
| IRNY08 | NY | -$27 | 0.78 | fail | $33 | NO | 0.04 / 0.14 |
| IRNY09 | NY | $21 | 0.69 | pass | $107 | yes | 0.05 / 0.01 |
| IRNY10 | NY | $44 | 0.63 | pass | -$167 | NO | 0.01 / 0.01 |


## 5. Honesty notes
- The picks of the KEY form and the 85% rule use fold A only; fold B is the test. Nothing here is a fitted result for the future; the episodes are 10 and 20 samples of a 42-month history, and the sample sizes of the full-stop day tables (9 to 185 days) differ a lot.
- The stand-in duplicates build signals, so a negative offset is expected by construction; it says that adding more copies of those books does not hedge, not that inverted-R as a family cannot hedge.
- 2x and 3x are linear scalings; the worst-case sizing slippage at larger lots is not priced.
- Per session pairing: NY = NODE; NP = MACD + YM; LO = CRUDE + ZB; whole day = all five against the four-session build. Asia is untested (no stand-in).
- No luck correction for the book picks beyond the fold-A / fold-B split and the day-shuffle p values above.

## 6. Status of the other items
- Candidates (W-PLAN-AS): IR_NY01..03, IR_NP01..03, IR_LO01..03, IR_AS01..03 sets TL3_DX_<S>_IRM_IRnn_x1_{none,A,S}_M are registered but 0 of 42 months done at 28 Nov 21:56Z; `python3 -I code/ir5/IR5_run.py` then `IR5_ana.py` picks them up (IR1 stream) when the months land. Requested from W-PLAN-AS: the manifest and an ETA (about 21:30Z) and a quick-sim daily P&L file if exact rows are late.
- Non-NQ instruments (IR4): ETA requested; the same tables run on their daily P&L files when wave 1 lands.
