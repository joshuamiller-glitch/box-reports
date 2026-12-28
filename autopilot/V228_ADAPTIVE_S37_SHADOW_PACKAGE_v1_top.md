omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 missing

# V228_ADAPTIVE_S37_SHADOW_PACKAGE_v1_top: one small package for the sidecar and the line-for-line playback check (research only; points and contracts only; NO DEMONSTRATED SKILL)
Model HVE_S37_BAG5_v1 (hold versus exit-all, five bagged LightGBM text models on 60 inputs), one golden day (2026-09-25, NY AM), draft 10 of the interface. Self-sufficient: model, calibration, input order and scaling, event codes, definitions, request and answer lines, input vectors and expected outputs, the specification, and the consistency check. Superseded versions are excluded.

## Parts and hashes (sha256 of each paged part file; the whole package is the concatenation of the three parts)
- V228_ADAPTIVE_S37_SHADOW_PACKAGE_v1_p1.md  7e6682298776def05b500816117bfa90e79029483ece1817984e9a13d2812c4e  (131188 bytes)
- V228_ADAPTIVE_S37_SHADOW_PACKAGE_v1_p2.md  f14e39e993ea900a908b893c076b99f117a77e1a0f5fb6aa6fa7837ad81f3550  (131188 bytes)
- V228_ADAPTIVE_S37_SHADOW_PACKAGE_v1_p3.md  e38d49b3873d10692a455e51e6df86a9a6d5d5e30cb9cbbb2bab6413f92dc7a4  (131087 bytes)
- WHOLE (the decoded file S37_SHADOW_PACKAGE_v1.tar.gz, 290,795 bytes): 6da7db3ed30cb7762344cc31ee038666a93a924ab4846e1977bb62b21ba75adc

## Decode (exact; use the anchored form: a base64 line can contain the letters END, so do not drop lines by substring)
cat V228_ADAPTIVE_S37_SHADOW_PACKAGE_v1_p1.md V228_ADAPTIVE_S37_SHADOW_PACKAGE_v1_p2.md V228_ADAPTIVE_S37_SHADOW_PACKAGE_v1_p3.md | sed -n '/^BEGIN$/,/^END$/p' | grep -v -x -e BEGIN -e END | base64 -d > S37_SHADOW_PACKAGE_v1.tar.gz
then check its sha256 against WHOLE above, and: tar xzf S37_SHADOW_PACKAGE_v1.tar.gz   (creates the folder S37_SHADOW_PACKAGE_v1 with the 14 files below; start with 00_README_CONSISTENCY_AND_USE.md)

## Files inside the package (sha256 of each)
- 00_README_CONSISTENCY_AND_USE.md  5d193f12d70149461ba6acea2edaf3b8c98020d5171600e78d1056fc80c7e7a7
- 01_MODEL_CARD_v2.txt  6addd379ca034d0b2888054cbc8f555a920565cf1c3ef17125a9f2d0b9995dba
- 02_INPUT_LIST_ORDER_SCALING_v2.csv  0925f34245a245e759ce101354f48fb55e6365789cf2a281a8ab8d5606989863
- 03_MODEL_BAGGED_LIGHTGBM_TEXT.txt  0910c67afc8dae69571ff9530cb089ae04943cf7df42d2bbe3d3573d54b2b88c
- 04_CALIBRATOR_KNOTS.csv  f8db63616d66823e01010bc1ad38adba5c543f1e57381e58bc6d62b4e2c10992
- 05_BOOK_CODES.csv  fa871af895de2cef29b72fca4d0a5c63f73d4eeef1bcf1508959040a4efba25a
- 06_EVENT_CODE_LIST.csv  cb8c8bca31e16b2fc8e133e27918fca3ed597a964dd0ce9efdd7f81f305559a1
- 07_DEPLOYABLE_37_INPUTS_DEFINITIONS.md  20c643777d144d1d977f2f107fb48345893f4355be04a881ade29aef092e29a0
- 08_GOLDEN_DAY_REQUEST_ANSWER_LINES.txt  ec6e142553bb6f6b2b71ea9dad7a9c575c8b7788135ce5d6788ba3ba85bada0a
- 09_GOLDEN_DAY_MODEL_INPUT_VECTORS_AND_EXPECTED_OUTPUTS.csv  d488f6e0753d039df7a93a3364e1b9bfe3e8c09cd3db659ee233501036110025
- 10_INTERFACE_SPEC_draft10_FINAL_CANDIDATE.md  56fa75a87a9ac9b3b50abf1bec15a668f63098ca7dc40a59d5eb8753dfbef395
- 11_DECISION_DB_DICTIONARY_v2.csv  64da012e6986e85b3fe3166dc7b0f2e497a716fdfad0b58e68267e85ad6cb49b
- 12_INPUT_ORDER.csv  9c58de216901c9ef874e0aa4bc905555c81538373d1b3bb3b5a2b8685370c586
- 13_INPUT_SCALING_v2.csv  7e32f6733f07105aac228d4fe6f3744b5f3c1a82a906342ec4e2800e4e6bb837

## Summary of the consistency check (full text in file 00)
Superseded and excluded: model card v1, golden-day predictions v1, input list v1, replay v3 and request and answer lines v1, interface drafts 5 to 9. Contradictions found and resolved: missing codes (-32768 for the three prior-session integer inputs: card v2 and the scaling table v2 govern), z_NQ_15m (already signed, not clipped), float16 count (card text says 31, the scaling table lists 34: the table governs), event code 20 (never sent), the data cut and dsec convention (draft 10 and the lines file govern until the relay confirms), session code numbering (model numbering 0 Asia, 1 London, 2 NY AM, 3 NY PM; the relay must map), book index (placeholder in the lines). Independent reproduction: the expected outputs of the golden day are reproduced to 1e-13 from the model text and the input vectors.
Scan note: the three parts are base64 text; a case-insensitive substring scan finds a few random letter groups (not words) in them; the visible text of this top file is clean.
