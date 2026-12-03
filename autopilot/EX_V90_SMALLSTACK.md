# EX_V90_SMALLSTACK (EX-FIT, 3 Dec 2026): pre-named small stack on v90 TG, exact, caps scaled

v90 TG base: +4,034k / DD 29.9k / ww -21.4k / wd -24.7k / L13 DD 14.2k / score 135.1. Pre-named changes (no search): (a) LNA03 4->3 (London, TL3_EXF_R82_LO_a3_TG, London caps x13/14), (b) NP-BOND x0.75 (TL3_EXF_R82_NP_b75_TG), (c) MX16 give-back keep 75% arm 50% (TL3_EXF_R82_AS_m16_TG), (d) MX02 give-back keep 75% arm 50% (TL3_EXF_R82_AS_m02_TG); (c)+(d) = EX-NYPM J1 = TL3_EXS_SN1_AS_K_J1_TG (read, not rebuilt); (e) LEAD's MX16 N=1 halt (TL3_EXS_SN1_AS_B_m16_c1 alone; TL3_EXF_R85_AS_ce / de / cde_TG built by me: MX16 moved from the N=3 halt to N=1). Whole book = sum of the independent exact session sets (Asia + London + NY AM v90 + NY PM). All sets size-neutral fills + target. Code code/ex_fit/r82_sets.py, r83_ladder.py, r85_sets.py, r84_wf.py, r86_nested.py. Row label = letters of the changes applied (income % of v90 in the text below).

## Headline (income >= 97% of v90 = 3,913k)
* each alone: a +4,023k / 29.7k (barely a cut); b +4,023k / 28.5k; c +4,049k / 28.5k; d +3,955k (98.0%) / 27.7k.
* pairs / triples (no e): bd 27.3k; abd +3,933k (97.5%) / 26.7k; **abcd all four +3,948k (97.9%) / 26.7k (-10.7%) / ww -22.7k (1.3k WORSE) / wd -23.1k (better) / L13 DD 14.4k (same) / L26 DD 26.7k / score 147.8**; held-out 8/10 score, 9/10 DD; WF (a) all 51% / L26 62% / L13 69%; strict 16%.
* with (e): be +3,920k (97.2%) / 25.6k; bce +3,948k (97.9%) / 25.6k / ww -21.1k / wd -23.5k / score 154.2 but L13 DD 21.4k (v90 14.2k: the halt costs the recent window); any row with d and e falls below 97% income (abcde 95.7%).
## Per row (recent windows first)

| row | income | max DD | score | held-out score>base | held-out DD<=base | (a) L13 | (a) L26 | (a) all | (a-strict) all | (b) L13 | (b) L26 | (b) all | periods |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| c | +4049k | 28.5k | 142.0 | 7/10 | 8/10 | 77% | 58% | 33% | 22% | 38% | 38% | 25% | 67 |
| d | +3955k | 27.7k | 142.6 | 9/10 | 9/10 | 62% | 50% | 55% | 15% | 38% | 35% | 31% | 67 |
| cd | +3970k | 27.9k | 142.4 | 9/10 | 9/10 | 54% | 50% | 55% | 16% | 31% | 35% | 31% | 67 |
| e | +3931k | 26.4k | 148.9 | 9/10 | 10/10 | 62% | 54% | 55% | 24% | 62% | 54% | 52% | 67 |
| ce | +3958k | 26.4k | 149.9 | 10/10 | 10/10 | 62% | 58% | 54% | 22% | 62% | 58% | 49% | 67 |
| de | +3851k | 27.6k | 139.7 | 7/10 | 9/10 | 46% | 54% | 55% | 24% | 62% | 50% | 43% | 67 |
| cde | +3879k | 27.6k | 140.7 | 7/10 | 9/10 | 46% | 54% | 52% | 21% | 54% | 46% | 40% | 67 |
| b | +4023k | 28.5k | 141.1 | 6/10 | 8/10 | 92% | 58% | 37% | 22% | 31% | 27% | 25% | 67 |
| bc | +4039k | 28.5k | 141.7 | 7/10 | 8/10 | 77% | 69% | 45% | 30% | 38% | 46% | 33% | 67 |
| bd | +3944k | 27.3k | 144.4 | 9/10 | 9/10 | 62% | 46% | 51% | 19% | 38% | 35% | 34% | 67 |
| bcd | +3959k | 28.1k | 141.0 | 9/10 | 9/10 | 54% | 54% | 49% | 18% | 31% | 38% | 37% | 67 |
| be | +3920k | 25.6k | 153.1 | 9/10 | 10/10 | 62% | 62% | 58% | 27% | 54% | 42% | 43% | 67 |
| bce | +3948k | 25.6k | 154.2 | 9/10 | 10/10 | 69% | 65% | 58% | 31% | 62% | 46% | 45% | 67 |
| bde | +3841k | 26.6k | 144.5 | 7/10 | 9/10 | 62% | 62% | 57% | 25% | 54% | 42% | 42% | 67 |
| bcde | +3869k | 26.6k | 145.5 | 7/10 | 9/10 | 69% | 69% | 57% | 21% | 54% | 42% | 42% | 67 |
| a | +4023k | 29.7k | 135.5 | 4/10 | 6/10 | 77% | 50% | 43% | 15% | 31% | 23% | 31% | 67 |
| ac | +4038k | 28.6k | 141.3 | 6/10 | 4/10 | 85% | 62% | 39% | 15% | 46% | 38% | 27% | 67 |
| ad | +3944k | 27.7k | 142.2 | 8/10 | 9/10 | 69% | 54% | 60% | 15% | 38% | 35% | 30% | 67 |
| acd | +3959k | 27.9k | 142.0 | 8/10 | 9/10 | 62% | 58% | 57% | 18% | 38% | 42% | 34% | 67 |
| ae | +3920k | 26.4k | 148.5 | 8/10 | 9/10 | 62% | 54% | 57% | 21% | 62% | 50% | 46% | 67 |
| ace | +3948k | 26.4k | 149.5 | 8/10 | 9/10 | 69% | 62% | 57% | 21% | 62% | 54% | 46% | 67 |
| ade | +3841k | 27.6k | 139.3 | 7/10 | 9/10 | 46% | 54% | 58% | 24% | 62% | 50% | 42% | 67 |
| acde | +3868k | 27.6k | 140.3 | 7/10 | 9/10 | 46% | 58% | 54% | 22% | 54% | 46% | 40% | 67 |
| ab | +4012k | 28.6k | 140.4 | 4/10 | 4/10 | 92% | 62% | 46% | 21% | 31% | 27% | 34% | 67 |
| abc | +4028k | 28.6k | 140.9 | 6/10 | 4/10 | 92% | 77% | 42% | 19% | 46% | 50% | 31% | 67 |
| abd | +3933k | 26.7k | 147.5 | 8/10 | 9/10 | 77% | 54% | 52% | 15% | 38% | 35% | 33% | 67 |
| abcd | +3948k | 26.7k | 147.8 | 8/10 | 9/10 | 69% | 62% | 51% | 16% | 38% | 42% | 37% | 67 |
| abe | +3909k | 26.3k | 148.6 | 8/10 | 9/10 | 62% | 58% | 55% | 22% | 54% | 46% | 40% | 67 |
| abce | +3937k | 26.3k | 149.6 | 8/10 | 9/10 | 69% | 65% | 57% | 24% | 62% | 50% | 42% | 67 |
| abde | +3830k | 26.7k | 143.6 | 7/10 | 9/10 | 62% | 62% | 57% | 21% | 54% | 46% | 43% | 67 |
| abcde | +3858k | 26.7k | 144.6 | 7/10 | 9/10 | 69% | 69% | 57% | 19% | 54% | 46% | 43% | 67 |

## Weekly / L13 / L26 numbers (size-neutral, exact)

| row | income | max DD | worst week | worst day | L26 weeks | L26 DD | L13 weeks | L13 DD | score |
|---|---|---|---|---|---|---|---|---|---|
| v84 base | +4034k | 29.9k | -21.4k | -24.7k | +951k | 29.9k | +476k | 14.2k | 135.1 |
| c | +4049k | 28.5k | -21.4k | -24.7k | +952k | 27.5k | +473k | 14.2k | 142.0 |
| d | +3955k | 27.7k | -21.9k | -24.5k | +943k | 27.7k | +467k | 15.6k | 142.6 |
| cd | +3970k | 27.9k | -21.9k | -24.5k | +945k | 27.9k | +464k | 14.4k | 142.4 |
| e | +3931k | 26.4k | -20.1k | -23.5k | +918k | 26.4k | +452k | 21.4k | 148.9 |
| ce | +3958k | 26.4k | -20.1k | -23.5k | +924k | 26.4k | +449k | 21.4k | 149.9 |
| de | +3851k | 27.6k | -20.7k | -21.8k | +910k | 27.6k | +443k | 20.6k | 139.7 |
| cde | +3879k | 27.6k | -20.7k | -21.8k | +916k | 27.6k | +440k | 20.6k | 140.7 |
| b | +4023k | 28.5k | -22.3k | -24.7k | +951k | 28.2k | +472k | 14.2k | 141.1 |
| bc | +4039k | 28.5k | -22.3k | -24.7k | +953k | 28.0k | +470k | 14.2k | 141.7 |
| bd | +3944k | 27.3k | -22.9k | -24.5k | +943k | 27.3k | +464k | 15.6k | 144.4 |
| bcd | +3959k | 28.1k | -22.9k | -24.5k | +945k | 28.1k | +461k | 14.4k | 141.0 |
| be | +3920k | 25.6k | -21.1k | -23.5k | +919k | 24.4k | +448k | 21.4k | 153.1 |
| bce | +3948k | 25.6k | -21.1k | -23.5k | +925k | 24.4k | +445k | 21.4k | 154.2 |
| bde | +3841k | 26.6k | -21.6k | -21.8k | +911k | 25.6k | +439k | 20.6k | 144.5 |
| bcde | +3869k | 26.6k | -21.6k | -21.8k | +917k | 25.6k | +437k | 20.6k | 145.5 |
| a | +4023k | 29.7k | -21.2k | -23.3k | +950k | 29.7k | +476k | 14.2k | 135.5 |
| ac | +4038k | 28.6k | -21.2k | -23.3k | +952k | 26.7k | +473k | 14.2k | 141.3 |
| ad | +3944k | 27.7k | -21.8k | -23.1k | +942k | 27.7k | +467k | 15.6k | 142.2 |
| acd | +3959k | 27.9k | -21.8k | -23.1k | +944k | 27.9k | +465k | 14.4k | 142.0 |
| ae | +3920k | 26.4k | -19.9k | -23.5k | +918k | 26.4k | +452k | 21.4k | 148.5 |
| ace | +3948k | 26.4k | -19.9k | -23.5k | +924k | 26.4k | +449k | 21.4k | 149.5 |
| ade | +3841k | 27.6k | -20.5k | -21.8k | +910k | 27.6k | +443k | 20.6k | 139.3 |
| acde | +3868k | 27.6k | -20.5k | -21.8k | +916k | 27.6k | +440k | 20.6k | 140.3 |
| ab | +4012k | 28.6k | -22.2k | -23.3k | +951k | 26.9k | +473k | 14.2k | 140.4 |
| abc | +4028k | 28.6k | -22.2k | -23.3k | +953k | 26.6k | +470k | 14.2k | 140.9 |
| abd | +3933k | 26.7k | -22.7k | -23.1k | +943k | 26.0k | +464k | 15.6k | 147.5 |
| abcd | +3948k | 26.7k | -22.7k | -23.1k | +945k | 26.7k | +461k | 14.4k | 147.8 |
| abe | +3909k | 26.3k | -20.9k | -23.5k | +919k | 24.4k | +448k | 21.4k | 148.6 |
| abce | +3937k | 26.3k | -20.9k | -23.5k | +925k | 24.4k | +446k | 21.4k | 149.6 |
| abde | +3830k | 26.7k | -21.5k | -21.8k | +911k | 25.6k | +440k | 20.6k | 143.6 |
| abcde | +3858k | 26.7k | -21.5k | -21.8k | +917k | 25.6k | +437k | 20.6k | 144.6 |
## Nested over the family (pick inside the 3 training blocks, read the 2 test blocks, 10 splits)
* 15 subsets of (a)-(d), pick = lowest training DD at training income >= 97%: test DD <= v90 8/10, test income >= 97% 7/10, test score > v90 7/10, mean test DD change -5.0%; picks abd x5, abc, d x4 (never abcd). Pick = best training score: DD 7/10, income 7/10, score 6/10, -3.7%.
* 31 subsets incl (e): DD-first pick: DD 9/10, income >= 97% only 4/10, score 9/10, mean -8.2% (picks be / e / ce: the halt cuts DD but loses income on the test blocks); best-score pick: DD 10/10, income 5/10, -8.9%.

## Ladder on TG (all four sessions x k, caps scaled; abcd sets TL3_EXF_R83_{LO_a3,AS_J1,NP_b75}_L{2,3,5}_TG + NY v90 ladder)
| row | x1 | x2 | x3 | x5 |
|---|---|---|---|---|
| v90 | +4,034k / 29.9k / 135.1 | +7,824k / 60.6k (x2.03) / 129.0 | +11,817k / 89.8k (x3.01) / 131.6 | +19,533k / 149.7k (x5.01) / 130.5 |
| abcd | +3,948k / 26.7k / 147.8 | +7,503k / 51.5k (x1.93) / 145.7 | +11,483k / 77.0k (x2.88) / 149.1 | +18,971k / 128.3k (x4.80) / 147.9 |
The ladder holds (DD grows slower than lots: 4.80x at x5); worst week at x5 -106.9k vs v90 -98.4k (worse), worst day -109.6k vs -121.4k (better).

## Verdict
abcd is a mostly IN-SAMPLE stack with partial validation: four pre-named changes, each with its own recent or nested signal; combined exact DD 26.7k at 97.9% income (-10.7%), held-out 8/10 and 9/10 and the ladder hold, but the nested pick over the family chooses abd / d (not abcd), income >= 97% on test only 7/10, equal-DD WF over all periods 51% (< 58% bar; L13 69% / L26 62%), and the worst week is worse (-22.7k vs -21.4k, and -106.9k vs -98.4k at x5). Not validated as one package; the DD cut is real in-sample and about half of it (d, -2.2k) survives nested. (e) adds DD cut on the old history (25.6k) but raises L13 DD to 21.4k and fails nested income: not validated.
