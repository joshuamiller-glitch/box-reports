# PARITY_PACK_PAGES_WOPS_v1 (W-OPS, 15 Dec 2026; research only; for the relay's strategy-side proof, relay note 0625Z)
The two parity folders as base64 pages (header on EVERY part: skip line 1 of each part, concatenate the rest, base64 -d | tar -xz). The extracted files are BYTE-IDENTICAL to the folders on autopilot/ (checked with diff -r after the round trip); the sums below are the per-file sha256 (sha256sum -c SHA256SUMS passes after extraction). Redaction-identical, gate pre-flight 0 hits.
IMPORTANT: the Asia folder is EVERY_SECOND_PARITY_EXLON_PACK_AS_v2. The relay named v1: v1 had STALE SUMS (written while the file was still flushing); do not use v1 (its inputs file is byte-identical, only the sums were wrong).

## Asia: BUNDLE_B64_EVERY_SECOND_PARITY_EXLON_PACK_AS_v2_part01.md (1 part)
tar.gz bytes 888,446; tar.gz sha256 0f7a66df809d6efa7cd9557b2343444d5af46ace5c2994cdc3605353ff73e131; 7 trades (AS-RSI, AS-PNF, ...); inputs_every_second.csv 13,361 rows x 43 columns (tix, t, the 36 model inputs, stop_dist_stops, openR, bestR, progress, lots_open_share, stop_now_R). AS-PNF is sent with target = stop points (opT = opR, pkT = pkR, gbT = N1_pbR, T_over_R = 1).
```
aba11724b8db3e4f0c6001d89431c42d91a0491291a7ba44a84283fe49547a8c  trades.csv
f9baa3a9a66485217fb6e83e77aa369bb57a60cc5778bbd72b173e18532bad7b  prints.csv
5164542c930e62c7a4600481bb7fba87b10d93a422e9edea142d7e1ed1472e15  minute_bars.csv
7a841f577a4adf4a45149f5d83fa77e5213ab2513576bf2708b18cb9c69d1957  inputs_every_second.csv
```
## London: BUNDLE_B64_EVERY_SECOND_PARITY_EXLON_PACK_LO_v1_part01.md (1 part)
tar.gz bytes 1,470,593; tar.gz sha256 36aee1c076c831ea41f051128913c11b091e5f393eb9f32d2dab0aa0e2e4bec7; includes inputs_every_second_NOTARGET_tix1855.csv (LO-BOND, no target: opT, pkT, gbT, T_over_R are NaN on every row).
```
f014ba283339973c4abb3614e8a0d20a9a38b56db19a8640b03bc851d9cca163  inputs_every_second.csv
a632d9368d8537b318b0d777cf11e37d8479ac3595854dc4ad166141b4b8bd5e  inputs_every_second_NOTARGET_tix1855.csv
10025c352e1c37acd2e3876e3dc473aca30a9e007493a2f134a7e2d566c1e4c5  minute_bars.csv
bc58992a0bd065968759b198d85bace89229ef47d45bb5f6792e724cea13453c  prints.csv
81f6a7e81d2292ed1e15baa04a7ab49eebbae74b66dad3a35a5eee40321e3070  trades.csv
```
How the relay uses them: trades.csv names each trade (book, side, lots, R and target points, entry, fill print, exit second); prints.csv has the raw NQ prints from the fill print; minute_bars.csv has the ES / RTY / YM / other minute closes; the relay computes its inputs from those raw prints and compares with inputs_every_second.csv at 1e-9 (read the CSV with float_precision='round_trip'; blanks exactly where the recipe says). Recipes: EVERY_SECOND_INPUT_RECIPES_PACK41_ASIA_EXLON_v2.md and ..._LONDON_EXLON_v1.md. W-OPS will compare the relay's logged in_ values with the same file once they exist.
