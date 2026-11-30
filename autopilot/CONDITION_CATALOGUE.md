# CONDITION_CATALOGUE (EX-CAT, generated 2026-11-30 by code/hf/cat/cat_catalogue.py; research only; every row below is produced mechanically from the name lists in cat_names.py and the registry in cat_reg.py)

## ANSWER FIRST
- **949 catalogue rows** from 11 sources; **910 BUILT / RUN-NOW (96%)**; the rest are NEEDS-LIB (deep models: torch not installed) or NEEDS-DEFINITION (drawing tools, discretionary constructions, data not held), each with the reason.
- **285 implemented measures (596 parameter sets), 15337 item-form columns per bar row per role** (own row; the same set is generated on slower / faster companion rows and on ES, RTY, CL, GC, ZN). Forms per directional measure output (21): agree, cross, turn, breakout x3 quantile levels, re-entry x3, zone REQUIRE x3, zone VETO x3, strong x3, slope, acceleration, divergence; per magnitude output (8): high x3, low x3, rising, falling; per event output (3): trigger, hold-5, veto-3; seasonality categories: in / out per bucket.
- Libraries: talib, pandas_ta, ta, torch, pywt, statsmodels, jax, arch, ruptures are NOT installed on box 1, A, B or server 2 (checked); every indicator is re-implemented from its standard definition (numpy / numba / pandas) and is therefore NOT bit-identical to the C library. Validation: hand computation of RSI / SMA / EMA / MACD / ATR / Bollinger / Stochastic against independent loops (section Validation) and a prefix (no look-ahead) test on 3 cuts for every measure family.
- No look-ahead: the state at bar i uses bars <= i; quantile thresholds for bar block j come from the PRIOR 40,000 bars before the block start (2,000-bar blocks); companion rows are aligned by known_ts (last COMPLETED companion bar); the HMM is the forward filter only; Hilbert / wavelet / pivot constructions are trailing or confirm-delayed.
- In the stack menu today: 13 word bits + agree states of 146 registry modules (21 with a real state function) + L2 bits: column "in menu" says yes only for the agree form; zone / veto / divergence / slope forms of EVERY item are new.

## Sources and counts
| source | rows | BUILT | NEEDS-DEFINITION | NEEDS-LIB |
|---|---|---|---|---|
| TA-Lib | 158 | 158 | 0 | 0 |
| pandas-ta | 148 | 148 | 0 | 0 |
| ta (bukosabino) | 44 | 44 | 0 | 0 |
| NinjaTrader 8 built-in | 116 | 108 | 8 | 0 |
| TradingView built-in | 101 | 97 | 4 | 0 |
| third-party / order flow / profile | 54 | 50 | 4 | 0 |
| statistical / signal-processing | 99 | 88 | 11 | 0 |
| box L2 1-s table (own) | 34 | 34 | 0 | 0 |
| cross-instrument (own) | 4 | 4 | 0 | 0 |
| box registry (th_grid) | 146 | 146 | 0 | 0 |
| models | 45 | 33 | 0 | 12 |

## The catalogue (one row per item)
| family | source | item | implemented as | in the menu today | forms built | date | status | note |
|---|---|---|---|---|---|---|---|---|
| overlap | TA-Lib | BBANDS | BBANDS | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | DEMA | DEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | EMA | EMA | yes (agree only: bits1-3 EMA100/200/500 side + ema20 agree) | 126 cols/role (6 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | HT_TRENDLINE | HT_TRENDLINE | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | KAMA | KAMA | yes (agree only: B-state) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | MA | SMA | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | MAMA | MAMA | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | MAVP | MAVP | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | MIDPOINT | MIDPOINT | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | MIDPRICE | MIDPRICE | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | SAR | SAR | yes (agree only: B-state psar) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | SAREXT | SAR | yes (agree only: B-state psar) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | SMA | SMA | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | T3 | T3 | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | TEMA | TEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | TRIMA | TRIMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | TA-Lib | WMA | WMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | ADX | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | ADXR | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | APO | PPO | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | AROON | AROON | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | AROONOSC | AROON | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | BOP | BOP | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | CCI | CCI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | CMO | CMO | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | DX | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | MACD | MACD | yes (agree only: B-state) | 168 cols/role (4 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | MACDEXT | MACD | yes (agree only: B-state) | 168 cols/role (4 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | MACDFIX | MACD | yes (agree only: B-state) | 168 cols/role (4 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | MFI | MFI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | MINUS_DI | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | MINUS_DM | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | MOM | MOM | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | PLUS_DI | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | PLUS_DM | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | PPO | PPO | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | ROC | ROC | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | ROCP | ROC | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | ROCR | ROC | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | ROCR100 | ROC | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | RSI | RSI | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | STOCH | STOCH | no | 252 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | STOCHF | STOCH | no | 252 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | STOCHRSI | STOCHRSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | TRIX | TRIX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | ULTOSC | ULTOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | TA-Lib | WILLR | WILLR | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | TA-Lib | AD | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | TA-Lib | ADOSC | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | TA-Lib | OBV | OBV | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | TA-Lib | ATR | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | TA-Lib | NATR | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | TA-Lib | TRANGE | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| price transform | TA-Lib | AVGPRICE | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| price transform | TA-Lib | MEDPRICE | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| price transform | TA-Lib | TYPPRICE | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| price transform | TA-Lib | WCLPRICE | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| cycle | TA-Lib | HT_DCPERIOD | HT_DCPERIOD | no | 8 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| cycle | TA-Lib | HT_DCPHASE | HT_DCPHASE | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| cycle | TA-Lib | HT_PHASOR | HT_PHASOR | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| cycle | TA-Lib | HT_SINE | HT_SINE | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| cycle | TA-Lib | HT_TRENDMODE | HT_TRENDMODE | no | 8 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | BETA | CORREL_BETA | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | CORREL | CORREL_BETA | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | LINEARREG | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | LINEARREG_ANGLE | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | LINEARREG_INTERCEPT | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | LINEARREG_SLOPE | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | STDDEV | STDDEV | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | TSF | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistic | TA-Lib | VAR | STDDEV | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | ACOS | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | ASIN | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | ATAN | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | CEIL | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | COS | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | COSH | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | EXP | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | FLOOR | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | LN | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | LOG10 | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | SIN | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | SINH | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | SQRT | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | TAN | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math transform | TA-Lib | TANH | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | ADD | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | DIV | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | MULT | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | SUB | MATHTX | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | MAX | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | MAXINDEX | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | MIN | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | MININDEX | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | MINMAX | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | MINMAXINDEX | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| math operator | TA-Lib | SUM | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDL2CROWS | CDL2CROWS | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDL3BLACKCROWS | CDL3BLACKCROWS | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDL3INSIDE | CDL3INSIDE | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDL3LINESTRIKE | CDL3LINESTRIKE | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDL3OUTSIDE | CDL3OUTSIDE | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDL3STARSINSOUTH | CDL3STARSINSOUTH | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDL3WHITESOLDIERS | CDL3WHITESOLDIERS | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLABANDONEDBABY | CDLABANDONEDBABY | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLADVANCEBLOCK | CDLADVANCEBLOCK | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLBELTHOLD | CDLBELTHOLD | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLBREAKAWAY | CDLBREAKAWAY | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLCLOSINGMARUBOZU | CDLCLOSINGMARUBOZU | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLCONCEALBABYSWALL | CDLCONCEALBABYSWALL | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLCOUNTERATTACK | CDLCOUNTERATTACK | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLDARKCLOUDCOVER | CDLDARKCLOUDCOVER | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLDOJI | CDLDOJI | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLDOJISTAR | CDLDOJISTAR | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLDRAGONFLYDOJI | CDLDRAGONFLYDOJI | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLENGULFING | CDLENGULFING | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLEVENINGDOJISTAR | CDLEVENINGDOJISTAR | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLEVENINGSTAR | CDLEVENINGSTAR | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLGAPSIDESIDEWHITE | CDLGAPSIDESIDEWHITE | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLGRAVESTONEDOJI | CDLGRAVESTONEDOJI | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLHAMMER | CDLHAMMER | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLHANGINGMAN | CDLHANGINGMAN | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLHARAMI | CDLHARAMI | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLHARAMICROSS | CDLHARAMICROSS | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLHIGHWAVE | CDLHIGHWAVE | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLHIKKAKE | CDLHIKKAKE | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLHIKKAKEMOD | CDLHIKKAKEMOD | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLHOMINGPIGEON | CDLHOMINGPIGEON | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLIDENTICAL3CROWS | CDLIDENTICAL3CROWS | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLINNECK | CDLINNECK | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLINVERTEDHAMMER | CDLINVERTEDHAMMER | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLKICKING | CDLKICKING | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLKICKINGBYLENGTH | CDLKICKINGBYLENGTH | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLLADDERBOTTOM | CDLLADDERBOTTOM | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLLONGLEGGEDDOJI | CDLLONGLEGGEDDOJI | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLLONGLINE | CDLLONGLINE | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLMARUBOZU | CDLMARUBOZU | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLMATCHINGLOW | CDLMATCHINGLOW | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLMATHOLD | CDLMATHOLD | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLMORNINGDOJISTAR | CDLMORNINGDOJISTAR | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLMORNINGSTAR | CDLMORNINGSTAR | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLONNECK | CDLONNECK | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLPIERCING | CDLPIERCING | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLRICKSHAWMAN | CDLRICKSHAWMAN | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLRISEFALL3METHODS | CDLRISEFALL3METHODS | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLSEPARATINGLINES | CDLSEPARATINGLINES | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLSHOOTINGSTAR | CDLSHOOTINGSTAR | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLSHORTLINE | CDLSHORTLINE | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLSPINNINGTOP | CDLSPINNINGTOP | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLSTALLEDPATTERN | CDLSTALLEDPATTERN | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLSTICKSANDWICH | CDLSTICKSANDWICH | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLTAKURI | CDLTAKURI | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLTASUKIGAP | CDLTASUKIGAP | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLTHRUSTING | CDLTHRUSTING | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLTRISTAR | CDLTRISTAR | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLUNIQUE3RIVER | CDLUNIQUE3RIVER | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLUPSIDEGAP2CROWS | CDLUPSIDEGAP2CROWS | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| pattern recognition | TA-Lib | CDLXSIDEGAP3METHODS | CDLXSIDEGAP3METHODS | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| cycles | pandas-ta | ebsw | EBSW_EHLERS | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | ao | AO | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | apo | PPO | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | bias | BIAS | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | bop | BOP | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | brar | BRAR | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | cci | CCI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | cfo | CFO_CTI | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | cg | CG | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | cmo | CMO | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | coppock | COPPOCK | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | cti | CFO_CTI | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | dm | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | er | ER_KAUFMAN | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | eri | ERI_ELDER | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | fisher | FISHER | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | inertia | INERTIA_RVI | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | kdj | KDJ | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | kst | KST | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | macd | MACD | yes (agree only: B-state) | 168 cols/role (4 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | mom | MOM | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | pgo | PGO | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | ppo | PPO | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | psl | PSL | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | pvo | PVO_VOLOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | qqe | QQE | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | roc | ROC | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | rsi | RSI | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | rsx | RSX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | rvgi | RVGI | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | slope | SLOPE | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | smi | SMI_ERGODIC | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | squeeze | SQUEEZE_TTM | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | squeeze_pro | SQUEEZE_TTM | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | stc | STC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | stoch | STOCH | no | 252 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | stochrsi | STOCHRSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | td_seq | TD_SEQUENTIAL | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | trix | TRIX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | tsi | TSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | uo | ULTOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | pandas-ta | willr | WILLR | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | alma | ALMA | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | dema | DEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | ema | EMA | yes (agree only: bits1-3 EMA100/200/500 side + ema20 agree) | 126 cols/role (6 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | fwma | FWMA_PWMA_SWMA_SINWMA | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | hilo | HILO_GANN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | hl2 | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | hlc3 | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | hma | HMA | yes (agree only: B-state hma_turn) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | hwma | HWMA | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | ichimoku | ICHIMOKU | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | jma | JMA_SSF | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | kama | KAMA | yes (agree only: B-state) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | linreg | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | mcgd | MCGINLEY | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | midpoint | MIDPOINT | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | midprice | MIDPRICE | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | ohlc4 | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | pwma | FWMA_PWMA_SWMA_SINWMA | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | rma | RMA_SMMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | sinwma | FWMA_PWMA_SWMA_SINWMA | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | sma | SMA | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | ssf | JMA_SSF | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | ssf3 | JMA_SSF | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | supertrend | SUPERTREND | yes (agree only: B-state) | 168 cols/role (4 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | swma | FWMA_PWMA_SWMA_SINWMA | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | t3 | T3 | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | tema | TEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | trima | TRIMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | vidya | VIDYA | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | vwap | VWAP_SESS | yes (agree only: bit0 VWAP side) | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | vwma | VWMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | wcp | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | wma | WMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| overlap | pandas-ta | zlma | ZLEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| performance | pandas-ta | log_return | PERF_RETURNS | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| performance | pandas-ta | percent_return | PERF_RETURNS | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| performance | pandas-ta | drawdown | PERF_RETURNS | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | entropy | TSF_BINNED_ENTROPY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | kurtosis | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | mad | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | median | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | quantile | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | skew | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | stdev | STDDEV | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | tos_stdevall | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | variance | STDDEV | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| statistics | pandas-ta | zscore | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | adx | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | amat | AMAT_TTM_TREND | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | aroon | AROON | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | chop | CHOP | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | cksp | CHANDE_KROLL | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | decay | INCDEC_LONGSHORT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | decreasing | INCDEC_LONGSHORT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | dpo | DPO | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | increasing | INCDEC_LONGSHORT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | long_run | INCDEC_LONGSHORT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | psar | SAR | yes (agree only: B-state psar) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | qstick | QSTICK | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | short_run | INCDEC_LONGSHORT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | trendflex | EHL_REFLEX_TRENDFLEX | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | tsignals | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | signal utility: the form generator IS the tsignals/xsignals engine (cross above/below thresholds) |
| trend | pandas-ta | ttm_trend | AMAT_TTM_TREND | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | vhf | VHF | no | 8 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | vortex | VORTEX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | pandas-ta | xsignals | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | signal utility: see tsignals |
| utility | pandas-ta | cross | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | utility (crossover) used by every trigger form |
| utility | pandas-ta | cross_value | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | utility used by every trigger form |
| utility | pandas-ta | above | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | utility used by every agree form |
| utility | pandas-ta | above_value | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | utility |
| utility | pandas-ta | below | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | utility |
| utility | pandas-ta | below_value | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | utility |
| volatility | pandas-ta | aberration | ACCBANDS_ABERR_HWC | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | accbands | ACCBANDS_ABERR_HWC | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | atr | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | bbands | BBANDS | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | donchian | DONCHIAN | yes (agree only: bits4-5 lookback break) | 150 cols/role (3 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | hwc | ACCBANDS_ABERR_HWC | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | kc | KELTNER | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | massi | MASS_INDEX | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | natr | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | pdist | THERMO_PDIST | no | 16 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | rvi | INERTIA_RVI | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | thermo | THERMO_PDIST | no | 16 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | true_range | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | pandas-ta | ui | ULCER | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | ad | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | adosc | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | aobv | PVOL_PVR_AOBV | no | 50 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | cmf | CHAIKIN_MF | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | efi | EFI | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | eom | EOM | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | kvo | KVO | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | mfi | MFI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | nvi | NVI_PVI | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | obv | OBV | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | pvi | NVI_PVI | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | pvol | PVOL_PVR_AOBV | no | 50 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | pvr | PVOL_PVR_AOBV | no | 50 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | pvt | PVT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | pandas-ta | vp | SESSION_PROFILE_PROXY | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| candles | pandas-ta | ha | HEIKIN_ASHI | yes (agree only: B-state) | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| candles | pandas-ta | cdl_doji | CDLDOJI | no | 3 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| candles | pandas-ta | cdl_inside | INSIDE_OUTSIDE_NBAR | no | 28 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| candles | pandas-ta | cdl_z | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| candles | pandas-ta | cdl_pattern(61 TA-Lib names) | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | all 61 TA-Lib patterns listed under TA-Lib |
| volume | ta (bukosabino) | AccDistIndexIndicator | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | OnBalanceVolumeIndicator | OBV | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | ChaikinMoneyFlowIndicator | CHAIKIN_MF | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | ForceIndexIndicator | EFI | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | EaseOfMovementIndicator | EOM | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | SMAEaseOfMovementIndicator | EOM | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | VolumePriceTrendIndicator | PVT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | NegativeVolumeIndexIndicator | NVI_PVI | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | VolumeWeightedAveragePrice | VWAP_SESS | yes (agree only: bit0 VWAP side) | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | ta (bukosabino) | MFIIndicator | MFI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | ta (bukosabino) | AverageTrueRange | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | ta (bukosabino) | BollingerBands (mavg/hband/lband/wband/pband/h-l indicators) | BBANDS | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | ta (bukosabino) | KeltnerChannel | KELTNER | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | ta (bukosabino) | DonchianChannel | DONCHIAN | yes (agree only: bits4-5 lookback break) | 150 cols/role (3 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volatility | ta (bukosabino) | UlcerIndex | ULCER | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | SMAIndicator | SMA | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | EMAIndicator | EMA | yes (agree only: bits1-3 EMA100/200/500 side + ema20 agree) | 126 cols/role (6 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | WMAIndicator | WMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | MACD | MACD | yes (agree only: B-state) | 168 cols/role (4 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | TRIXIndicator | TRIX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | MassIndex | MASS_INDEX | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | IchimokuIndicator | ICHIMOKU | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | KSTIndicator | KST | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | DPOIndicator | DPO | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | CCIIndicator | CCI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | ADXIndicator | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | VortexIndicator | VORTEX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | PSARIndicator | SAR | yes (agree only: B-state psar) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | STCIndicator | STC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| trend | ta (bukosabino) | AroonIndicator | AROON | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | RSIIndicator | RSI | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | StochRSIIndicator | STOCHRSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | TSIIndicator | TSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | UltimateOscillator | ULTOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | StochasticOscillator | STOCH | no | 252 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | KAMAIndicator | KAMA | yes (agree only: B-state) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | ROCIndicator | ROC | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | AwesomeOscillatorIndicator | AO | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | WilliamsRIndicator | WILLR | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | PercentagePriceOscillator | PPO | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| momentum | ta (bukosabino) | PercentageVolumeOscillator | PVO_VOLOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| others | ta (bukosabino) | DailyReturnIndicator | PERF_RETURNS | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| others | ta (bukosabino) | DailyLogReturnIndicator | PERF_RETURNS | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| others | ta (bukosabino) | CumulativeReturnIndicator | PERF_RETURNS | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT | standard definition, not bit-identical to the library |
| volume | NinjaTrader 8 built-in | ADL | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | ADX | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | ADXR | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | APZ | PFE_RIND_RSS | no | 142 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | Aroon | AROON | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | AroonOscillator | AROON | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volatility | NinjaTrader 8 built-in | ATR | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| display | NinjaTrader 8 built-in | BarTimer | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | display-only (bar countdown); the bar duration is the row's own spb, used by OF_INTENSITY |
| volume | NinjaTrader 8 built-in | BlockVolume | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | needs the print table per bar (large-lot prints): covered by L2 big-print delta (L2_BIGD1..3) and the tape modules trig_tape_block |
| volatility | NinjaTrader 8 built-in | Bollinger | BBANDS | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | BOP | BOP | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | BuySellPressure | OF_DELTA | yes (agree only: bit12 bar delta) | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | BuySellVolume | OF_DELTA | yes (agree only: bit12 bar delta) | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| levels | NinjaTrader 8 built-in | CamarillaPivots | PIVOTS_DAILY | no | 63 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| pattern | NinjaTrader 8 built-in | CandlestickPattern | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | 61 TA-Lib patterns (see TA-Lib list) |
| momentum | NinjaTrader 8 built-in | CCI | CCI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | ChaikinMoneyFlow | CHAIKIN_MF | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | ChaikinOscillator | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volatility | NinjaTrader 8 built-in | ChaikinVolatility | CHAIKIN_VOL | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | NinjaTrader 8 built-in | ChoppinessIndex | CHOP | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | CMO | CMO | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| display | NinjaTrader 8 built-in | ConstantLines | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | display-only (fixed price lines) |
| statistic | NinjaTrader 8 built-in | CorrelationIndicator | CORREL_BETA | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| data | NinjaTrader 8 built-in | COT | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | weekly Commitments-of-Traders is not held on the box (outside data; no purchase allowed) |
| levels | NinjaTrader 8 built-in | CurrentDayOHL | ADR_RANGE_SESSION | no | 29 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | DEMA | DEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | DisparityIndex | BIAS | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | DM | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | DMI | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| volatility | NinjaTrader 8 built-in | DonchianChannel | DONCHIAN | yes (agree only: bits4-5 lookback break) | 150 cols/role (3 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | DoubleStochastics | DOUBLE_STOCH_RMI_TII | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | DynamicMomentumIndex | DOUBLE_STOCH_RMI_TII | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | EaseOfMovement | EOM | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | EMA | EMA | yes (agree only: bits1-3 EMA100/200/500 side + ema20 agree) | 126 cols/role (6 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| levels | NinjaTrader 8 built-in | FibonacciPivots | PIVOTS_DAILY | no | 63 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | FisherTransform | FISHER | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | FOSC | CFO_CTI | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | HMA | HMA | yes (agree only: B-state hma_turn) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | KAMA | KAMA | yes (agree only: B-state) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volatility | NinjaTrader 8 built-in | KeltnerChannel | KELTNER | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| pattern | NinjaTrader 8 built-in | KeyReversalDown | INSIDE_OUTSIDE_NBAR | no | 28 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| pattern | NinjaTrader 8 built-in | KeyReversalUp | INSIDE_OUTSIDE_NBAR | no | 28 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| statistic | NinjaTrader 8 built-in | LinReg | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| statistic | NinjaTrader 8 built-in | LinRegIntercept | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| statistic | NinjaTrader 8 built-in | LinRegSlope | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | MACD | MACD | yes (agree only: B-state) | 168 cols/role (4 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | MAEnvelopes | MA_ENVELOPE_REGCHAN | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | MAMA | MAMA | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| math | NinjaTrader 8 built-in | MAX | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| breadth | NinjaTrader 8 built-in | McClellanOscillator | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | needs NYSE advance/decline breadth; the box holds NYSE TICK (T-TICK) but not A/D issues: data not held |
| volume | NinjaTrader 8 built-in | MFI | MFI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| math | NinjaTrader 8 built-in | MIN | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | Momentum | MOM | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | MoneyFlowOscillator | PFE_RIND_RSS | no | 142 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | MovingAverageRibbon | GUPPY | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| pattern | NinjaTrader 8 built-in | NBarsDown | INSIDE_OUTSIDE_NBAR | no | 28 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| pattern | NinjaTrader 8 built-in | NBarsUp | INSIDE_OUTSIDE_NBAR | no | 28 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| display | NinjaTrader 8 built-in | NetChangeDisplay | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | display-only |
| volume | NinjaTrader 8 built-in | OBV | OBV | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| levels | NinjaTrader 8 built-in | OpeningRange | OPENING_RANGE_IB | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | ParabolicSAR | SAR | yes (agree only: B-state psar) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | PFE | PFE_RIND_RSS | no | 142 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| levels | NinjaTrader 8 built-in | PivotPoints | PIVOTS_DAILY | no | 63 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | PPO | PPO | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | PriceOscillator | PPO | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| levels | NinjaTrader 8 built-in | PriorDayOHLC | PIVOTS_DAILY | no | 63 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | PsychologicalLine | PSL | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| display | NinjaTrader 8 built-in | RangeCounter | SUMMATION_VOLMA | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volatility | NinjaTrader 8 built-in | Range | OF_RANGE_VOL_SPIKE | no | 32 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| statistic | NinjaTrader 8 built-in | RegressionChannel | MA_ENVELOPE_REGCHAN | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | RelativeVigorIndex | RVGI | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volatility | NinjaTrader 8 built-in | RIND | PFE_RIND_RSS | no | 142 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | ROC | ROC | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | RSI | RSI | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| statistic | NinjaTrader 8 built-in | RSquared | RSQUARED_STDERR | no | 32 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | RSS | PFE_RIND_RSS | no | 142 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | RVI | INERTIA_RVI | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | SMA | SMA | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| statistic | NinjaTrader 8 built-in | StdDev | STDDEV | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| statistic | NinjaTrader 8 built-in | StdError | RSQUARED_STDERR | no | 32 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | Stochastics | STOCH | no | 252 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | StochasticsFast | STOCH | no | 252 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | StochRSI | STOCHRSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| math | NinjaTrader 8 built-in | Sum | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| structure | NinjaTrader 8 built-in | Swing | FRACTALS | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | T3 | T3 | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | TEMA | TEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| display | NinjaTrader 8 built-in | TickCounter | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | tick-count bars exist as rows (tick_*) |
| overlap | NinjaTrader 8 built-in | TMA | TRIMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| drawing | NinjaTrader 8 built-in | TrendLines | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | discretionary drawing tool: no machine definition (auto trendline modules trig_levels_trendline exist in the registry) |
| momentum | NinjaTrader 8 built-in | TRIX | TRIX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| statistic | NinjaTrader 8 built-in | TSF | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | TSI | TSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | UltimateOscillator | ULTOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | VOL | PVOL_PVR_AOBV | no | 50 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | VOLMA | SUMMATION_VOLMA | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | VolumeCounter | OF_INTENSITY | no | 48 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | VolumeOscillator | PVO_VOLOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| profile | NinjaTrader 8 built-in | VolumeProfile | SESSION_PROFILE_PROXY | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | VolumeUpDown | NET_VOLUME | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | NinjaTrader 8 built-in | VortexIndicator | VORTEX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | NinjaTrader 8 built-in | VROC | VROC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | VWMA | VWMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | WilliamsR | WILLR | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | WMA | WMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | NinjaTrader 8 built-in | WoodiesCCI | CCI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| levels | NinjaTrader 8 built-in | WoodiesPivots | PIVOTS_DAILY | no | 63 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| structure | NinjaTrader 8 built-in | ZigZag | FRACTALS | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | NinjaTrader 8 built-in | ZLEMA | ZLEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| orderflow | NinjaTrader 8 built-in | OrderFlow.Delta (Volumetric bars) | OF_DELTA | yes (agree only: bit12 bar delta) | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| orderflow | NinjaTrader 8 built-in | OrderFlow.CumulativeDelta | OF_CUMDELTA_SESSION | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| orderflow | NinjaTrader 8 built-in | OrderFlow.DeltaPercent | OF_DELTA | yes (agree only: bit12 bar delta) | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| orderflow | NinjaTrader 8 built-in | OrderFlow.POC / VAH / VAL | SESSION_PROFILE_PROXY | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| orderflow | NinjaTrader 8 built-in | OrderFlow.Footprint imbalance / stacked imbalance | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | needs price-level bid/ask volume per bar: derivable from the print table (tables/NQ/tape) - not yet built for the row set (data join per bar, heavy); bar-level delta/absorption proxies are built |
| orderflow | NinjaTrader 8 built-in | OrderFlow.Absorption / Exhaustion | OF_ABSORPTION | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| orderflow | NinjaTrader 8 built-in | OrderFlow.TradeCount / TradeSize | OF_INTENSITY | no | 48 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Accumulation/Distribution | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| breadth | TradingView built-in | Advance/Decline | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | A/D issues not held |
| trend | TradingView built-in | Aroon | AROON | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Average Day Range | ADR_RANGE_SESSION | no | 29 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Average True Range | ATR | yes (agree only: bits6-11 ATR14/slow ATR regime) | 96 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Awesome Oscillator | AO | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Balance of Power | BOP | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Bollinger Bands | BBANDS | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Bollinger BB %B | BBANDS | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Bollinger BandWidth | BBANDS | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Bull Bear Power | ERI_ELDER | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Chaikin Money Flow | CHAIKIN_MF | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Chaikin Oscillator | AD | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Chande Kroll Stop | CHANDE_KROLL | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Chande Momentum Oscillator | CMO | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Chop Zone | CHOP | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Choppiness Index | CHOP | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Commodity Channel Index | CCI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Connors RSI | CONNORS_RSI | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Coppock Curve | COPPOCK | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| statistic | TradingView built-in | Correlation Coefficient | CORREL_BETA | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| orderflow | TradingView built-in | Cumulative Volume Delta | OF_CUMDELTA_SESSION | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Detrended Price Oscillator | DPO | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Directional Movement Index | DMI | yes (agree only: B-state adx_di) | 198 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Donchian Channels | DONCHIAN | yes (agree only: bits4-5 lookback break) | 150 cols/role (3 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Double EMA | DEMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | EMA Cross | AMAT_TTM_TREND | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Ease of Movement | EOM | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Elder Force Index | EFI | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Elder Impulse | ELDER_IMPULSE_ZLMACD_VWMACD | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Envelopes | MA_ENVELOPE_REGCHAN | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Fisher Transform | FISHER | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Guppy Multiple Moving Average | GUPPY | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Historical Volatility | HISTVOL | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Hull MA | HMA | yes (agree only: B-state hma_turn) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Ichimoku Cloud | ICHIMOKU | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Keltner Channels | KELTNER | no | 87 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Klinger Oscillator | KVO | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Know Sure Thing | KST | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Least Squares Moving Average | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| statistic | TradingView built-in | Linear Regression Channel | MA_ENVELOPE_REGCHAN | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | MA Cross | AMAT_TTM_TREND | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | MA with Bands | MA_ENVELOPE_REGCHAN | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| composite | TradingView built-in | Majority Rule | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | composite vote of MA/oscillator ratings: the box has trig_momentum_mvote and the k-of-n agreement search (hf_stack deep) - treated as a stack, not a measure |
| overlap | TradingView built-in | McGinley Dynamic | MCGINLEY | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Median Price | PRICETX | no | 252 cols/role (3 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Momentum | MOM | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Money Flow Index | MFI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Moving Average Adaptive | KAMA | yes (agree only: B-state) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Moving Average Exponential | EMA | yes (agree only: bits1-3 EMA100/200/500 side + ema20 agree) | 126 cols/role (6 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Moving Average Hamming | FWMA_PWMA_SWMA_SINWMA | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Moving Average Multiple | SMA | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Moving Average Weighted | WMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Net Volume | NET_VOLUME | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | On Balance Volume | OBV | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| data | TradingView built-in | Open Interest | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | open interest not held per bar (CME daily OI only) |
| trend | TradingView built-in | Parabolic SAR | SAR | yes (agree only: B-state psar) | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| levels | TradingView built-in | Pivot Points Standard | PIVOTS_DAILY | no | 63 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| levels | TradingView built-in | Pivot Points High Low | FRACTALS | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Price Channel | DONCHIAN | yes (agree only: bits4-5 lookback break) | 150 cols/role (3 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Price Oscillator | PPO | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Price Volume Trend | PVT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| statistic | TradingView built-in | Rank Correlation Index | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Rate of Change | ROC | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Relative Strength Index | RSI | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Relative Vigor Index | RVGI | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Relative Volatility Index | INERTIA_RVI | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | SMI Ergodic Indicator/Oscillator | SMI_ERGODIC | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Smoothed Moving Average | RMA_SMMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| cross | TradingView built-in | Spread / Ratio | X_RATIO_Z | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| statistic | TradingView built-in | Standard Error Bands | RSQUARED_STDERR | no | 32 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Stochastic | STOCH | no | 252 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Stochastic RSI | STOCHRSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | SuperTrend | SUPERTREND | yes (agree only: B-state) | 168 cols/role (4 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| composite | TradingView built-in | Technical Ratings | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | composite of 26 MA/oscillator votes (TradingView proprietary weighting): treated as a stack (k-of-n), not a measure |
| momentum | TradingView built-in | TRIX | TRIX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | True Strength Index | TSI | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Ultimate Oscillator | ULTOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Up/Down Volume | NET_VOLUME | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Volatility Stop | CHANDELIER_VOLSTOP | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Volume | PVOL_PVR_AOBV | no | 50 cols/role (1 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| orderflow | TradingView built-in | Volume Delta | OF_DELTA | yes (agree only: bit12 bar delta) | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| volume | TradingView built-in | Volume Oscillator | PVO_VOLOSC | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| profile | TradingView built-in | Volume Profile (visible/fixed/session) | SESSION_PROFILE_PROXY | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Vortex Indicator | VORTEX | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | VWAP | VWAP_SESS | yes (agree only: bit0 VWAP side) | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | Anchored VWAP | VWAP_SESS | yes (agree only: bit0 VWAP side) | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| overlap | TradingView built-in | VWMA | VWMA | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Williams %R | WILLR | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Williams Alligator | WILLIAMS_ALLIGATOR | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| structure | TradingView built-in | Williams Fractals | FRACTALS | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| structure | TradingView built-in | Zig Zag | FRACTALS | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| volatility | TradingView built-in | Mass Index | MASS_INDEX | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Ultimate/UT Bot Alerts | CHANDELIER_VOLSTOP | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Range Filter | PIVOT_REVERSAL_RANGEFILT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| structure | TradingView built-in | Pivot Reversal | PIVOT_REVERSAL_RANGEFILT | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Supertrend Heikin Ashi | HEIKIN_ASHI | yes (agree only: B-state) | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | Trend Detection Index | RAVI_TDI_CMT | no | 58 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | TradingView built-in | RAVI | RAVI_TDI_CMT | no | 58 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Zero Lag MACD | ELDER_IMPULSE_ZLMACD_VWMACD | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| momentum | TradingView built-in | Volume Weighted MACD | ELDER_IMPULSE_ZLMACD_VWMACD | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| squeeze family | third-party / order flow / profile | TTM Squeeze | SQUEEZE_TTM | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| squeeze family | third-party / order flow / profile | Squeeze Momentum (LazyBear) | SQUEEZE_TTM | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| squeeze family | third-party / order flow / profile | Squeeze Pro (Carter) | SQUEEZE_TTM | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| squeeze family | third-party / order flow / profile | Keltner-inside-Bollinger squeeze fired | SQUEEZE_TTM | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| wave trend | third-party / order flow / profile | WaveTrend (LazyBear) | WAVETREND | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers SuperSmoother | JMA_SSF | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Roofing Filter | EHL_ROOFING | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Decycler / Decycler Oscillator | EHL_DECYCLER | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Laguerre RSI / Filter | EHL_LAGUERRE | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Cyber Cycle | EHL_CYBER_STOCHCG | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Stochastic CG / Center of Gravity | CG | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Inverse Fisher Transform | EHL_CYBER_STOCHCG | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Even Better Sinewave | EBSW_EHLERS | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Reflex / Trendflex | EHL_REFLEX_TRENDFLEX | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Autocorrelation Periodogram | EHL_AUTOCORR_PERIOD | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers MESA Adaptive MA (MAMA/FAMA) | MAMA | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Hilbert dominant cycle / sine / phase | HT_DCPERIOD | no | 8 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Instantaneous Trendline | HT_TRENDLINE | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Adaptive RSI / Adaptive Stochastic (needs DC) | MAVP | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| Ehlers | third-party / order flow / profile | Ehlers Bandpass filter / Griffiths dominant cycle / Adaptive CCI | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | no single standard definition in the public sources used here (several variants): Roofing + AutocorrPeriodogram + sinewave cover the family; a specific variant needs the book formula from Josh |
| Connors | third-party / order flow / profile | Connors RSI | CONNORS_RSI | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| Connors | third-party / order flow / profile | Connors RSI(2) / cumulative RSI | CONNORS_IBS_NR7_HILO | no | 142 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| Connors | third-party / order flow / profile | Connors IBS / NR7 / 3-day high-low | CONNORS_IBS_NR7_HILO | no | 142 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| Connors | third-party / order flow / profile | Connors streak RSI / percent rank | CONNORS_RSI | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| DeMark | third-party / order flow / profile | DeMark TD Setup / Countdown / Sequential 9-13 | TD_SEQUENTIAL | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| DeMark | third-party / order flow / profile | DeMark DeMarker / TD REI | TD_DEMARKER_REI | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| DeMark | third-party / order flow / profile | DeMark TD Pressure / Clop / Camouflage / Differential | TD_PRESSURE_CLOP_POQ | no | 84 cols/role (1 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| DeMark | third-party / order flow / profile | DeMark TD Combo / TD Lines / TD Range Projection / TD Risk Level | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | TD Combo, TD Risk Level, TD Lines and TD Range Projection are proprietary/discretionary constructions with several published variants: TD Setup + Countdown + Pressure + Clop + Camouflage + DeMarker + REI are built |
| Ichimoku | third-party / order flow / profile | Ichimoku Kinko Hyo (tenkan / kijun / senkou / chikou) | ICHIMOKU | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| profile | third-party / order flow / profile | Market Profile value area / POC / TPO count (bar proxy) | SESSION_PROFILE_PROXY | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| profile | third-party / order flow / profile | Market Profile initial balance | OPENING_RANGE_IB | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| profile | third-party / order flow / profile | Market Profile poor high/low, single prints, TPO shape | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | needs per-30-minute letter structure (TPO) from price-time bins: the bar-proxy profile (volume per 1-point bin over the last n bars: POC, VA, skew) is built; true TPO letters need a time-sliced build |
| profile | third-party / order flow / profile | Volume Profile HVN/LVN, POC distance | SESSION_PROFILE_PROXY | no | 126 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Delta / bar delta | OF_DELTA | yes (agree only: bit12 bar delta) | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Cumulative delta (session) | OF_CUMDELTA_SESSION | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Footprint stacked imbalance | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | needs price-level bid/ask volumes per bar from the print table (see NT8 footprint row) |
| order flow | third-party / order flow / profile | Absorption / exhaustion (bar proxy) | OF_ABSORPTION | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | VPIN (bar buckets) | OF_VPIN_KYLE | no | 48 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Kyle lambda / Amihud | OF_VPIN_KYLE | no | 48 cols/role (2 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | OFI at depth 1 and 5, several windows (1 s table) | L2_OFI1 | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Queue imbalance / depth imbalance / microprice | L2_QIMB1 | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Trade-sign runs | OF_SIGN_RUNS | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Sweep detection (volume and count) | L2_SWPD | yes (agree only: L2 bit sweep delta) | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Iceberg detection (refill proxy) | L2_REFILL | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Spoof/pull (cancel imbalance) | L2_CAN_IMB1 | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Book depletion | L2_DEPL_IMB | no | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| order flow | third-party / order flow / profile | Large-print (tiered) delta | L2_BIGD1 | yes (agree only: L2 bit big-print delta) | 84 cols/role (4 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | third-party / order flow / profile | Heikin-Ashi run | HEIKIN_ASHI | yes (agree only: B-state) | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | third-party / order flow / profile | Gann HiLo Activator | HILO_GANN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| trend | third-party / order flow / profile | Kaufman efficiency ratio / adaptive | ER_KAUFMAN | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | third-party / order flow / profile | Elder Ray / Impulse | ERI_ELDER | no | 42 cols/role (1 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| trend | third-party / order flow / profile | Chandelier exit | CHANDELIER_VOLSTOP | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| momentum | third-party / order flow / profile | Trend intensity / RMI / dynamic momentum | DOUBLE_STOCH_RMI_TII | no | 168 cols/role (2 param sets x 4 outputs) | 2026-11-30 | BUILT |  |
| trend | third-party / order flow / profile | Williams %R / Alligator / Fractals | WILLIAMS_ALLIGATOR | no | 21 cols/role (1 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh abs_energy | TSF_ABS_ENERGY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh absolute_maximum | TSF_MOMENTS | no | 226 cols/role (2 param sets x 6 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh absolute_sum_of_changes | TSF_MEAN_ABS_CHANGE | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh agg_autocorrelation | TSF_AUTOCORR_L1 | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh agg_linear_trend | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh approximate_entropy | TSF_SAMPLE_ENTROPY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh ar_coefficient | TSF_AUTOCORR_L1 | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh augmented_dickey_fuller | TSF_VARIANCE_RATIO | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh autocorrelation | TSF_AUTOCORR_L2 | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh benford_correlation | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | Benford digit distribution of prices: no trading meaning; not built |
| tsfresh | statistical / signal-processing | tsfresh binned_entropy | TSF_BINNED_ENTROPY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh c3 | TSF_C3_L1 | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh change_quantiles | TSF_MOMENTS | no | 226 cols/role (2 param sets x 6 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh cid_ce | TSF_CID_CE | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh count_above | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh count_above_mean | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh count_below | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh count_below_mean | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh cwt_coefficients | WAVELET_DETAIL | no | 348 cols/role (12 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh energy_ratio_by_chunks | TSF_MOMENTS | no | 226 cols/role (2 param sets x 6 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh fft_aggregated | TSF_FFT_LOW_SHARE | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh fft_coefficient | TSF_FFT_LOW_SHARE | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh first_location_of_maximum | TSF_LAST_LOC_MAX | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh first_location_of_minimum | TSF_LAST_LOC_MIN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh fourier_entropy | TSF_FFT_LOW_SHARE | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh friedrich_coefficients | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | Langevin-model polynomial fit: not built (no trading use found); definition available in tsfresh docs, can be added |
| tsfresh | statistical / signal-processing | tsfresh has_duplicate / has_duplicate_max / has_duplicate_min | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | constant-in-window flags: redundant with count / strike features |
| tsfresh | statistical / signal-processing | tsfresh index_mass_quantile | TSF_LAST_LOC_MAX | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh kurtosis | TSF_MOMENTS | no | 226 cols/role (2 param sets x 6 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh large_standard_deviation | TSF_RATIO_BEYOND_R_SIGMA | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh last_location_of_maximum | TSF_LAST_LOC_MAX | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh last_location_of_minimum | TSF_LAST_LOC_MIN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh lempel_ziv_complexity | TSF_LZ_COMPLEXITY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh length | - | n/a | inherited | 2026-11-30 | BUILT (utility/primitive) | constant (window length) |
| tsfresh | statistical / signal-processing | tsfresh linear_trend | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh linear_trend_timewise | LINREG | no | 368 cols/role (4 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh longest_strike_above_mean | TSF_STRIKE_ABOVE | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh longest_strike_below_mean | TSF_STRIKE_BELOW | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh matrix_profile | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | matrix profile (stumpy) is O(n^2) per window: not built; needs a library or a dedicated numba kernel |
| tsfresh | statistical / signal-processing | tsfresh max_langevin_fixed_point | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | as friedrich_coefficients |
| tsfresh | statistical / signal-processing | tsfresh maximum | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh mean | SMA | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh mean_abs_change | TSF_MEAN_ABS_CHANGE | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh mean_change | TSF_MEAN_CHANGE | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh mean_n_absolute_max | TSF_MOMENTS | no | 226 cols/role (2 param sets x 6 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh mean_second_derivative_central | TSF_MEAN_CHANGE | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh median | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh minimum | MINMAX | no | 200 cols/role (4 param sets x 3 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh number_crossing_m | TSF_NUM_PEAKS | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh number_cwt_peaks | TSF_NUM_PEAKS | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh number_peaks | TSF_NUM_PEAKS | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh partial_autocorrelation | TSF_AUTOCORR_L1 | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh percentage_of_reoccurring_datapoints_to_all_datapoints | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh percentage_of_reoccurring_values_to_all_values | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh permutation_entropy | TSF_PERM_ENTROPY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh quantile | ZSCORE_STATS | no | 276 cols/role (3 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh query_similarity_count | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | needs a query subsequence: replaced by the k-NN similarity model rows |
| tsfresh | statistical / signal-processing | tsfresh range_count | TSF_RATIO_BEYOND_R_SIGMA | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh ratio_beyond_r_sigma | TSF_RATIO_BEYOND_R_SIGMA | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh ratio_value_number_to_time_series_length | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh root_mean_square | TSF_ABS_ENERGY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh sample_entropy | TSF_SAMPLE_ENTROPY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh skewness | TSF_MOMENTS | no | 226 cols/role (2 param sets x 6 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh spkt_welch_density | TSF_FFT_LOW_SHARE | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh standard_deviation | STDDEV | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh sum_of_reoccurring_data_points | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh sum_of_reoccurring_values | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh sum_values | SMA | no | 105 cols/role (5 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh symmetry_looking | TSF_RATIO_BEYOND_R_SIGMA | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh time_reversal_asymmetry_statistic | TSF_TRA_L1 | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh value_count | TSF_COUNT_ABOVE_MEAN | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh variance | STDDEV | no | 24 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh variance_larger_than_standard_deviation | TSF_ABS_ENERGY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| tsfresh | statistical / signal-processing | tsfresh variation_coefficient | TSF_VARIATION_COEFF | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| stat | statistical / signal-processing | Fractional differencing (fixed-window, d=0.3/0.5/0.7) | FRACDIFF_FFD | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| entropy | statistical / signal-processing | Shannon entropy of return signs / binned | TSF_BINNED_ENTROPY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| entropy | statistical / signal-processing | Approximate / sample entropy | TSF_SAMPLE_ENTROPY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| entropy | statistical / signal-processing | Permutation entropy | TSF_PERM_ENTROPY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| entropy | statistical / signal-processing | Lempel-Ziv complexity | TSF_LZ_COMPLEXITY | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| hurst | statistical / signal-processing | Hurst exponent (R/S) | TSF_HURST_RS | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| hurst | statistical / signal-processing | Hurst exponent (DFA) | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | DFA implemented as the variance-ratio family (Lo-MacKinlay q=2,5,10) which tests the same scaling; a separate DFA-1 slope is a TODO |
| hurst | statistical / signal-processing | Variance ratio (Lo-MacKinlay) | TSF_VARIANCE_RATIO | no | 63 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| wavelet | statistical / signal-processing | Wavelet Haar detail / energy (scales 1-4) | WAVELET_DETAIL | no | 348 cols/role (12 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| wavelet | statistical / signal-processing | Wavelet Daubechies db2 / db4 detail / energy | WAVELET_DETAIL | no | 348 cols/role (12 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| wavelet | statistical / signal-processing | Wavelet packet / continuous (Morlet) wavelet | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | CWT/packet need the full decomposition; stationary DWT scales 1-4 for Haar/db2/db4 built (causal a-trous) |
| statespace | statistical / signal-processing | Kalman local-linear-trend (level, slope) | KALMAN_TREND | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| statespace | statistical / signal-processing | Kalman regression hedge (time-varying beta NQ vs X) | X_COINT_RESID_Z | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| regime | statistical / signal-processing | HMM 2- and 3-state regime (filtered probability) | HMM_REGIME | no | 84 cols/role (2 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| regime | statistical / signal-processing | Markov-switching regression / GARCH regime | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | statsmodels / arch not installed; GARCH(1,1) filter and Hamilton filter are hand-codable (EWMA variance ratio is built as ATR ratio / HV); build TODO |
| changepoint | statistical / signal-processing | Changepoint CUSUM / Page-Hinkley | CUSUM_CHANGEPOINT | no | 9 cols/role (3 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| changepoint | statistical / signal-processing | Bayesian online changepoint (Adams-MacKay) | BOCPD | no | 16 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| cross | statistical / signal-processing | Cointegration / hedge-residual z (NQ vs ES, RTY, CL, GC, ZN) | X_COINT_RESID_Z | no | 42 cols/role (2 param sets x 1 outputs) | 2026-11-30 | BUILT |  |
| cross | statistical / signal-processing | Lead-lag catch-up / correlation (NQ vs ES, RTY, CL, GC, ZN) | X_LEADLAG | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| cross | statistical / signal-processing | Relative strength / ratio z (NQ vs ES, RTY, CL, GC, ZN) | X_RELSTR | no | 126 cols/role (3 param sets x 2 outputs) | 2026-11-30 | BUILT |  |
| cross | statistical / signal-processing | Cross-instrument: YM (Dow) bars | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | YM is not held on the box (instr_1s: CL ES GC NQ RTY ZN; ES/RTY have L2): no data, no purchase allowed |
| seasonality | statistical / signal-processing | Seasonality time of day (hour, half-hour, bar-in-session) | SEASON_TOD_DOW | no | 0 cols/role (1 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| seasonality | statistical / signal-processing | Seasonality day of week / week of month | SEASON_TOD_DOW | no | 0 cols/role (1 param sets x 5 outputs) | 2026-11-30 | BUILT |  |
| seasonality | statistical / signal-processing | Event calendar (FOMC, CPI, NFP, opex, month end) | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | the event calendar lives in /mnt/l2/l2vast/_calendar and the UW/CME event tables; per-bar flag join is a TODO (NEEDS-DEFINITION of the day-flag format with EX-HF) |
| options | statistical / signal-processing | Options-derived states (gamma/dealer positioning, IV, skew, 0DTE) | - | no | 0 | 2026-11-30 | NEEDS-DEFINITION | NQ options data exist (UW, CME options pulls) per day; per-bar join not built; dealer-direction screens were closed by order 'UW 3-part' (DS3_UW*) |
| l2state | box L2 1-s table (own) | L2_IMB1 | L2_IMB1 | no | 21 cols/role | 2026-11-30 | BUILT | L2:imbalance depth1 (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_IMB3 | L2_IMB3 | no | 21 cols/role | 2026-11-30 | BUILT | L2:imbalance depth3 (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_IMB5 | L2_IMB5 | yes (agree only: L2 bit imb5>0.15) | 21 cols/role | 2026-11-30 | BUILT | L2:imbalance depth5 (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_IMB10 | L2_IMB10 | no | 21 cols/role | 2026-11-30 | BUILT | L2:imbalance depth10 (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_IMB5_EMA10S | L2_IMB5_EMA10S | no | 21 cols/role | 2026-11-30 | BUILT | L2:imb5 ema 10s (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_MICMID | L2_MICMID | yes (agree only: L2 bit micro-mid) | 21 cols/role | 2026-11-30 | BUILT | L2:microprice minus mid (ticks) (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_QIMB1 | L2_QIMB1 | no | 21 cols/role | 2026-11-30 | BUILT | L2:queue imbalance level 1 (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_DIMB3 | L2_DIMB3 | no | 21 cols/role | 2026-11-30 | BUILT | L2:depth imbalance 1-3 (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_DIMB10 | L2_DIMB10 | no | 21 cols/role | 2026-11-30 | BUILT | L2:depth imbalance 1-10 (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_SLOPE_DIFF | L2_SLOPE_DIFF | no | 21 cols/role | 2026-11-30 | BUILT | L2:book slope bid-ask (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_LIQ1 | L2_LIQ1 | no | 21 cols/role | 2026-11-30 | BUILT | L2:time-to-clear liquidity imbalance 1t (own); NT8/Bookmap:depth imbalance |
| l2state | box L2 1-s table (own) | L2_LIQ4 | L2_LIQ4 | no | 21 cols/role | 2026-11-30 | BUILT | L2:liquidity imbalance 4t (own); NT8/Bookmap:depth imbalance |
| l2flow | box L2 1-s table (own) | L2_OFI1 | L2_OFI1 | no | 84 cols/role | 2026-11-30 | BUILT | L2:order-flow imbalance level1 (Cont-Kukanov-Stoikov) |
| l2flow | box L2 1-s table (own) | L2_OFI5 | L2_OFI5 | yes (agree only: L2 bit ofi5) | 84 cols/role | 2026-11-30 | BUILT | L2:OFI depth5 |
| l2flow | box L2 1-s table (own) | L2_BIGD1 | L2_BIGD1 | yes (agree only: L2 bit big-print delta) | 84 cols/role | 2026-11-30 | BUILT | L2:big print delta tier1 |
| l2flow | box L2 1-s table (own) | L2_BIGD2 | L2_BIGD2 | no | 84 cols/role | 2026-11-30 | BUILT | L2:big print delta tier2 |
| l2flow | box L2 1-s table (own) | L2_BIGD3 | L2_BIGD3 | no | 84 cols/role | 2026-11-30 | BUILT | L2:big print delta tier3 |
| l2flow | box L2 1-s table (own) | L2_SWPD | L2_SWPD | yes (agree only: L2 bit sweep delta) | 84 cols/role | 2026-11-30 | BUILT | L2:sweep volume delta |
| l2flow | box L2 1-s table (own) | L2_SWPN | L2_SWPN | no | 84 cols/role | 2026-11-30 | BUILT | L2:sweep count delta |
| l2flow | box L2 1-s table (own) | L2_TAPE_DELTA | L2_TAPE_DELTA | no | 84 cols/role | 2026-11-30 | BUILT | L2:tape delta (1s table) |
| l2flow | box L2 1-s table (own) | L2_ADD_IMB1 | L2_ADD_IMB1 | no | 84 cols/role | 2026-11-30 | BUILT | L2:added size imbalance L1 |
| l2flow | box L2 1-s table (own) | L2_ADD_IMB23 | L2_ADD_IMB23 | no | 84 cols/role | 2026-11-30 | BUILT | L2:added size L2-3 |
| l2flow | box L2 1-s table (own) | L2_ADD_IMB410 | L2_ADD_IMB410 | no | 84 cols/role | 2026-11-30 | BUILT | L2:added size L4-10 |
| l2flow | box L2 1-s table (own) | L2_CAN_IMB1 | L2_CAN_IMB1 | no | 84 cols/role | 2026-11-30 | BUILT | L2:cancel imbalance L1 (spoof/pull) |
| l2flow | box L2 1-s table (own) | L2_CAN_IMB23 | L2_CAN_IMB23 | no | 84 cols/role | 2026-11-30 | BUILT | L2:cancel imbalance L2-3 |
| l2flow | box L2 1-s table (own) | L2_CAN_IMB410 | L2_CAN_IMB410 | no | 84 cols/role | 2026-11-30 | BUILT | L2:cancel imbalance L4-10 |
| l2flow | box L2 1-s table (own) | L2_DEPL_IMB | L2_DEPL_IMB | no | 84 cols/role | 2026-11-30 | BUILT | L2:depletion by trades imbalance |
| l2flow | box L2 1-s table (own) | L2_DEPL_CAN | L2_DEPL_CAN | no | 84 cols/role | 2026-11-30 | BUILT | L2:depletion by cancels imbalance |
| l2flow | box L2 1-s table (own) | L2_CLR_IMB | L2_CLR_IMB | no | 84 cols/role | 2026-11-30 | BUILT | L2:level-clear imbalance |
| l2flow | box L2 1-s table (own) | L2_REFILL | L2_REFILL | no | 84 cols/role | 2026-11-30 | BUILT | L2:iceberg proxy: refills |
| l2flow | box L2 1-s table (own) | L2_REFILLFAIL | L2_REFILLFAIL | no | 84 cols/role | 2026-11-30 | BUILT | L2:refill failures |
| l2state | box L2 1-s table (own) | L2_SPREAD | L2_SPREAD | no | 21 cols/role | 2026-11-30 | BUILT | L2:spread |
| l2state | box L2 1-s table (own) | L2_AGE | L2_AGE | no | 21 cols/role | 2026-11-30 | BUILT | L2:book staleness |
| l2state | box L2 1-s table (own) | L2_TRD_VOL | L2_TRD_VOL | no | 84 cols/role | 2026-11-30 | BUILT | L2:trade volume rate |
| cross | cross-instrument (own) | X_RATIO_Z | X_RATIO_Z | no | 42 cols/role x instruments 5 | 2026-11-30 | BUILT | Cross:NQ/X log-ratio z-score (relative value) |
| cross | cross-instrument (own) | X_COINT_RESID_Z | X_COINT_RESID_Z | no | 42 cols/role x instruments 5 | 2026-11-30 | BUILT | Cross:Engle-Granger style rolling hedge residual z (cointegration proxy) |
| cross | cross-instrument (own) | X_LEADLAG | X_LEADLAG | no | 126 cols/role x instruments 5 | 2026-11-30 | BUILT | Cross:lead-lag catch-up (X return minus beta*NQ return over k bars) |
| cross | cross-instrument (own) | X_RELSTR | X_RELSTR | no | 126 cols/role x instruments 5 | 2026-11-30 | BUILT | Cross:relative strength NQ minus X over k bars |
| registry module | box registry (th_grid) | trig_bands_atrchan | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_bands_avwap0830 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_bands_avwap0930 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_bands_bollinger | BBANDS | yes (agree: side of last signal carried 20 bars) | measure forms of BBANDS + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_bands_donchian | DONCHIAN | yes (agree: side of last signal carried 20 bars) | measure forms of DONCHIAN + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_bands_envelope | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_bands_keltner | KELTNER | yes (agree: side of last signal carried 20 bars) | measure forms of KELTNER + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_bands_regchan | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_bands_vwap | VWAP_SESS | yes (agree: side of last signal carried 20 bars) | measure forms of VWAP_SESS + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_barnative_absorb | OF_ABSORPTION | yes (agree: side of last signal carried 20 bars) | measure forms of OF_ABSORPTION + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_barnative_avwap | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_barnative_delta | OF_DELTA | yes (agree: side of last signal carried 20 bars) | measure forms of OF_DELTA + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_barnative_footprint | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_barnative_profile | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_barnative_run | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_barnative_speed | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_book_cancel | L2_CAN_IMB1 | yes (agree: side of last signal carried 20 bars) | measure forms of L2_CAN_IMB1 + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_book_dwm | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_book_ice | L2_REFILL | yes (agree: side of last signal carried 20 bars) | measure forms of L2_REFILL + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_book_imb | L2_IMB5 | yes (agree: side of last signal carried 20 bars) | measure forms of L2_IMB5 + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_book_micro | L2_MICMID | yes (agree: side of last signal carried 20 bars) | measure forms of L2_MICMID + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_book_ofi | L2_OFI5 | yes (agree: side of last signal carried 20 bars) | measure forms of L2_OFI5 + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_book_pslope | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_book_queue | L2_QIMB1 | yes (agree: side of last signal carried 20 bars) | measure forms of L2_QIMB1 + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_book_sweep | L2_SWPD | yes (agree: side of last signal carried 20 bars) | measure forms of L2_SWPD + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_book_thin | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_book_wall | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_confluence_user | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_confluence_xfam | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_book_walls | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_book_walls_loose | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_channel | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fib15 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fib5 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fib60 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fibr_dev | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fibr_ib | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fibr_on | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fibr_or | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fibr_pd | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fvg15 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_fvg5 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_gaps | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_mmove | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_ob15 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_ob5 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_open_range | OPENING_RANGE_IB | yes (agree: side of last signal carried 20 bars) | measure forms of OPENING_RANGE_IB + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_levels_opens | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_piv_cama | PIVOTS_DAILY | yes (agree: side of last signal carried 20 bars) | measure forms of PIVOTS_DAILY + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_levels_piv_floor | PIVOTS_DAILY | yes (agree: side of last signal carried 20 bars) | measure forms of PIVOTS_DAILY + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_levels_piv_wf | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_prior_day | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_profile_nodes | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_profile_va | SESSION_PROFILE_PROXY | yes (agree: side of last signal carried 20 bars) | measure forms of SESSION_PROFILE_PROXY + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_levels_round | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sd15 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sd5 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sd60 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sdx15 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sdx3 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sdx30 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sdx5 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sdx60 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sdx_renko28 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sdx_rng28 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_sdx_vol1100 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_session_hl | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_stack | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_swcluster | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_swsr15 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_swsr5 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_swsr60 | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_trendline | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_uw_dp | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_uw_ndx | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_uw_qqq | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_vwap | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_vwap_bands | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_week_month | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_levels_zones | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_live_seven | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_manual_cci | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_manual_macd | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_manual_sesslevel | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_manual_squeeze | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_manual_volprofile | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_momentum_cci | CCI | yes (agree: real state fn) | measure forms of CCI + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_momentum_er | ER_KAUFMAN | yes (agree: real state fn) | measure forms of ER_KAUFMAN + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_momentum_libosc | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_momentum_mvote | EVENT-WRAP | yes (agree: real state fn) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_momentum_roc | ROC | yes (agree: real state fn) | measure forms of ROC + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_momentum_rsi | RSI | yes (agree: real state fn) | measure forms of RSI + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_momentum_squeeze | SQUEEZE_TTM | yes (agree: real state fn) | measure forms of SQUEEZE_TTM + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_momentum_stoch | STOCH | yes (agree: real state fn) | measure forms of STOCH + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_momentum_willr | WILLR | yes (agree: real state fn) | measure forms of WILLR + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_pullback_brick | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_pullback_ema | EMA | yes (agree: side of last signal carried 20 bars) | measure forms of EMA + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_pullback_st | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_structure_breakout | DONCHIAN | yes (agree: side of last signal carried 20 bars) | measure forms of DONCHIAN + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_structure_fvg | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_structure_inside | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_structure_level | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_structure_libpattern | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_structure_orb | OPENING_RANGE_IB | yes (agree: side of last signal carried 20 bars) | measure forms of OPENING_RANGE_IB + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_structure_swing | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_absorb | OF_ABSORPTION | yes (agree: side of last signal carried 20 bars) | measure forms of OF_ABSORPTION + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_tape_block | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_delta | OF_DELTA | yes (agree: side of last signal carried 20 bars) | measure forms of OF_DELTA + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_tape_div | OF_CUMDELTA_SESSION | yes (agree: side of last signal carried 20 bars) | measure forms of OF_CUMDELTA_SESSION + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_tape_exhaust | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_libvol | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_run | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_sizemix | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_speed | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_stack | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_stoprun | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_unfinished | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_tape_vpin | OF_VPIN_KYLE | yes (agree: side of last signal carried 20 bars) | measure forms of OF_VPIN_KYLE + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_adx_di | DMI | yes (agree: real state fn) | measure forms of DMI + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_heikin | HEIKIN_ASHI | yes (agree: real state fn) | measure forms of HEIKIN_ASHI + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_hma_turn | HMA | yes (agree: real state fn) | measure forms of HMA + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_ichimoku | ICHIMOKU | yes (agree: real state fn) | measure forms of ICHIMOKU + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_libstack | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_trend_linreg | LINREG | yes (agree: real state fn) | measure forms of LINREG + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_ma_ema | EMA | yes (agree: real state fn) | measure forms of EMA + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_ma_hma | HMA | yes (agree: real state fn) | measure forms of HMA + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_ma_kama | KAMA | yes (agree: real state fn) | measure forms of KAMA + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_ma_sma | SMA | yes (agree: real state fn) | measure forms of SMA + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_ma_t3 | T3 | yes (agree: real state fn) | measure forms of T3 + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_macd | MACD | yes (agree: real state fn) | measure forms of MACD + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_psar | SAR | yes (agree: real state fn) | measure forms of SAR + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_trend_supertrend | SUPERTREND | yes (agree: real state fn) | measure forms of SUPERTREND + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_xmarket_commod | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_es | X_RELSTR | yes (agree: side of last signal carried 20 bars) | measure forms of X_RELSTR + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_xmarket_etf | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_fast | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_fx | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_leaders | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_mega | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_nkd | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_optflow | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_rates | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_rty | X_RELSTR | yes (agree: side of last signal carried 20 bars) | measure forms of X_RELSTR + event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT | zone/veto/divergence forms exist only through the equivalent measure |
| registry module | box registry (th_grid) | trig_xmarket_tick | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_tide | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| registry module | box registry (th_grid) | trig_xmarket_ym | EVENT-WRAP | yes (agree: side of last signal carried 20 bars) | event forms (trigger / hold5 / veto3) from signal_fn | 2026-11-30 | BUILT (event wrapper: cat_modules) | no scalar measure: only trigger / hold / veto of its own signals |
| model | Logistic regression (L2/L1) | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Elastic net (logistic and linear) | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Ridge / Lasso regression | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | LDA / QDA | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Naive Bayes (Gaussian) | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Quantile regression (linear) | sklearn QuantileRegressor | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | slow beyond ~50k rows: subsample |
| model | LightGBM (binary, regression, lambdarank) | lightgbm | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | XGBoost | xgboost | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | CatBoost | catboost | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Random forest | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Extra trees | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | HistGradientBoosting / GradientBoosting / AdaBoost / Bagging | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Single decision tree / rule list (depth<=4: codable as plain rules) | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | used to turn model importance into plain rules |
| model | SVM (linear: LinearSVC; RBF SVC on <=30k-row subsamples) | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | RBF is O(n^2): subsample |
| model | Gaussian process classifier / regression (exact on <=5k rows; inducing-point approx by hand beyond) | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | GP beyond 5k rows needs a sparse approximation written by hand |
| model | k-NN / similarity search over the state vector | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Analog / pattern matching (DTW on windows) | hand-written numba | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | DTW kernel to write |
| model | MLP (feed-forward) classifier / regressor | sklearn MLP | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | CPU, small nets |
| model | Shallow autoencoder / PCA reconstruction error (anomaly score) | sklearn MLPRegressor, PCA | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Isolation forest / one-class SVM / LOF / Mahalanobis | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Gaussian HMM (2-4 states), filtered | hmmlearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | forward filter only (no smoothing) |
| model | Gaussian mixture / k-means regime | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Markov-switching / GARCH | statsmodels / arch (not installed) | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | hand-code Hamilton filter / GARCH(1,1) filter; no pip allowed |
| model | Online logistic / SGD / passive-aggressive / perceptron (partial_fit) | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Recursive least squares / Kalman regression / LinUCB bandit | hand-written numpy | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | to write (short) |
| model | River-style streaming learners (Hoeffding trees, ARF) | river (not installed) | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | not installed; no pip; LightGBM refit on a rolling window is the substitute |
| model | Meta-labelling: LightGBM / RF on top of each base trigger (side from the trigger, label = win/loss of the bracket) | lightgbm | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | purged walk-forward; every base cell |
| model | Triple-barrier labels + sample weights (uniqueness), purged k-fold / embargo | hand-written | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Voting / stacking / blending of the above | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Conformal / calibrated probabilities (isotonic, Platt) | sklearn | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | LSTM / GRU | torch / tensorflow / jax | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | torch (CPU is enough for <=200k-parameter nets on 1e6 bars; GPU for wide ones); not installed; an install/purchase goes to Josh at the lead |
| model | Temporal convolutional network (TCN) / WaveNet | torch | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | as above |
| model | Transformer encoder / Informer | torch | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | GPU recommended |
| model | Temporal Fusion Transformer (TFT) | torch + pytorch-forecasting | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | GPU recommended |
| model | Momentum Transformer (Wood, Giegerich, Roberts, Zohren; changepoint-aware) | torch | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | GPU recommended; CPD module can use BOCPD/CUSUM built here as input features |
| model | Deep momentum networks / LSTM Sharpe-loss (Lim, Zohren, Roberts) and vol-scaled TSMOM | torch (TSMOM itself is plain: built as ROC / vol-scaled return z-scores) | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | network part; the TSMOM rule itself RUN-NOW |
| model | DeepLOB (CNN + inception + LSTM on 10-level book snapshots) | torch | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | GPU strongly recommended (1e8 snapshots); 10-level 1 s book is held for NQ/ES/RTY |
| model | DeepOF / order-flow networks / BDLOB / TransLOB | torch | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | as above |
| model | Linear / boosted models on book features (OFI, imbalance, queue) | sklearn / lightgbm | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | baseline for DeepLOB: built features cat_l2 |
| model | Variational / sequence autoencoder, contrastive embeddings | torch | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB |  |
| model | Tabular Q-learning / contextual bandits for entry / exit | hand-written numpy / lightgbm | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | small discretised state space |
| model | Deep RL entry/exit policies (DQN, PPO, SAC) | torch (+ gymnasium) | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | NEEDS-LIB | GPU recommended |
| model | Bayesian structural / state-space (Kalman) forecasts | hand-written | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | KALMAN_TREND built |
| model | Bayesian linear / ridge with posterior | sklearn BayesianRidge | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW |  |
| model | Symbolic regression / learned rule search (LRS) | hand-written (th LRS) | - | no | walk-forward score as filter / sizer / trigger | 2026-11-30 | RUN-NOW | already run on ZL-1 / instr2 |

## Roles, forms, thresholds
- Roles per bar row: own; slower companion row 3-5x (time row nearest 4x the row median bar duration); slower 10-20x (nearest 15x); faster (nearest 0.33x, only if the row bar is >= 8 s); ES, RTY, CL, GC, ZN measures computed on that instrument cut on the SAME bar boundaries as the book row (YM not held); cross-instrument pair measures (ratio z, cointegration residual z, lead-lag catch-up, relative strength) vs each of the five.
- Companion alignment: for each book bar, the last companion bar whose known_ts <= the book bar known_ts (completed bars only).
- Thresholds: quantile levels (10/90, 20/80, 30/70) of the measure computed from the prior 40,000 bars before each 2,000-bar block (never the block itself); centre = natural centre (0, 50, 0.5) or the prior median.
- Column pruning at materialisation: drop columns active < 0.05% of bars, constant-true columns and exact duplicates (md5), all recorded in REGISTRY_*.csv with their status; nothing is silently removed.

## Validation
- Hand computation (cat_validate.py: independent plain-python loops on real RV bars): SMA20, EMA20, RSI14, MACD line+hist, ATR14, Bollinger %B, Stochastic %K, Williams %R, CCI20, MFI14, OBV slope, Heikin-Ashi colour, Supertrend direction: all match (max abs diff <= 1e-9); engulfing toy sequence check passes. ALL_PASS.
- No look-ahead, per measure on 3 cuts (40/60/80% of 69,163 rv_12_8 bars, June 2026): 245 measures / 12943 item-form columns compared, 0 mismatching (cat_test.py; a measure with any mismatching column is excluded). End-to-end prefix test of the builder (own row + companion + instrument roles): cat_prefix_e2e.py: 1,215 columns, 0 mismatching.
- Standard-definition caveats: Hilbert-transform functions (HT_*, MAMA), Candlestick patterns, SAREXT/MACDEXT/MACDFIX/MAVP variants are written from the textbook definitions with TA-Lib-style relative thresholds, not bit-identical to the C library; JMA is proprietary (double-EMA stand-in labelled jma_like); pandas-ta DPO uses a centred shift (look-ahead): the causal lagged form is built.

## Files
- Code: code/hf/cat/ (cat_reg, cat_ind1..4, cat_candles, cat_stat, cat_l2, cat_forms, cat_build, cat_features, cat_names, cat_models, cat_catalogue, cat_validate, cat_test, cat_prefix_e2e). Measure table: code/hf/cat/CAT_MEASURES.csv.
- States (servers C and D): /mnt/l2/l2vast/_hf/states/<row>/<role>__<family>.npy uint8 [kept bars, columns] (bit0 LONG passes, bit1 SHORT passes), sel_idx.npy (indices into the chronological order of gjob.load_bars(row) of the kept Asia bars), REGISTRY_<role>__<family>.csv (col, name = role|item|param|output|form, status, activation rates). Feature matrix for models: FEATS_<role>.npy / .csv from cat_features.py.
