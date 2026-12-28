omitted: not applicable (decode note only; research only)

# BASE64 DECODE NOTE, version 1: anchored decode form (new file; corrects the older decode instruction)
## The problem
A line of base64 text can contain the letters END or BEGIN inside it. The decode form `sed -n '/^BEGIN/,/^END/p' | grep -v -e BEGIN -e END | base64 -d` (printed in the header of the ASIA_ENTRY_PARITY_B64_EXGATE_v2 parts) removes EVERY line that contains those letters anywhere, not only the two marker lines; the stream then no longer decodes to a valid gzip file. The same hazard applies to any decode that implements the header text "lines between BEGIN and END" by a substring filter. A line that STARTS with END (4 cases below) also ends the `sed` range early.
## The corrected decode (anchored; use this for every package that has BEGIN and END marker lines)
sed -n '/^BEGIN$/,/^END$/p' PART_FILE | grep -v -x -e BEGIN -e END | base64 -d | tar xzf -
For a package in several parts: cat the parts in order first, then the same pipeline. Check the result against the sha256 of the whole decoded file where the top file gives one.
Detection for any single part (prints the number of base64 lines that the old form would drop; 0 means the old form also works): sed -n '/^BEGIN$/,/^END$/p' PART_FILE | grep -v -x -e BEGIN -e END | grep -c -e END -e BEGIN
## Result of the check of the paged base64 packages (autopilot folder, 4 package families with BEGIN and END marker lines (no file named PRODUCT_BOOKS was found in that folder); the other BUNDLE_B64 bundles (about 400 parts) are plain base64 lines under a one-line header with no BEGIN and END markers, decode by skipping line 1 and are NOT affected)
Test: every part decoded both ways and the gzip stream checked. The anchored form decodes every part. The old substring form fails (corrupt gzip) on the parts listed.
- ASIA_ENTRY_PARITY_B64_EXGATE_v2 (32 parts incl. cases; header gives the sed and grep substring form): 29 parts affected, 113 lines would be dropped; 3 parts not affected.
- BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b (32 parts; header says lines between BEGIN and END): 29 parts affected, 102 lines; 1 part also has a line starting with END.
- BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2 (38 parts; same header text): 35 parts affected, 87 lines; 3 parts also have a line starting with END.
- V228_ADAPTIVE_S37_SHADOW_PACKAGE_v1 (3 parts): 1 line in the whole; the top file already gives the anchored form.
Packages affected only if the reader uses the substring form; with the anchored form above none is affected. No content of any package changed; only the decode instruction.
## Parts with a line that STARTS with END or BEGIN (also break a range ending at ^END)
- BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c10_AS-RSI.md
- BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c08_NYEMA.md
- BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c14_KONK2.md
- BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c16_konma04.md

## Affected parts (old substring form fails)
- ASIA_ENTRY_PARITY_B64_EXGATE_v2: 29 parts
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c01_AS-FADE.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c02_AS-FADE.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c04_AS-FADE.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c05_AS-PNF.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c06_AS-PNF.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c07_AS-PNF.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c08_AS-PNF.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c09_AS-RSI.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c10_AS-RSI.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c11_AS-RSI.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c12_AS-RSI.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c13_KO-FADE.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c14_KO-FADE.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c15_KO-FADE.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c16_KO-FADE.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c18_KO-FIB.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c19_KO-FIB.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c20_KO-FIB.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c21_KO-RVWB.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c22_KO-RVWB.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c23_KO-RVWB.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c24_KO-RVWB.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c25_KO-V3B16.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c26_KO-V3B16.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c27_KO-V3B16.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c28_KO-V3B16.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c29_AS-FADE.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c31_KO-V3B16.md
  - ASIA_ENTRY_PARITY_B64_EXGATE_v2_c32_KO-RVWB.md
- BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b: 29 parts
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c01_AS-FADE.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c02_AS-FADE.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c04_AS-FADE.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c05_AS-PNF.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c06_AS-PNF.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c07_AS-PNF.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c08_AS-PNF.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c09_AS-RSI.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c10_AS-RSI.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c11_AS-RSI.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c12_AS-RSI.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c13_KO-FADE.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c14_KO-FADE.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c15_KO-FADE.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c16_KO-FADE.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c18_KO-FIB.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c19_KO-FIB.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c20_KO-FIB.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c21_KO-RVWB.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c22_KO-RVWB.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c23_KO-RVWB.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c24_KO-RVWB.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c25_KO-V3B16.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c26_KO-V3B16.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c27_KO-V3B16.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c28_KO-V3B16.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c29_AS-FADE.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c31_KO-V3B16.md
  - BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_c32_KO-RVWB.md
- BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2: 35 parts
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c01_NYOFI.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c02_NYOFI.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c04_NYOFI.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c05_NYOFI.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c06_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c07_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c08_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c09_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c10_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c11_KONK2.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c12_KONK2.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c13_KONK2.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c14_KONK2.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c16_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c18_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c19_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c20_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c21_konmc01.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c22_konmc01.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c23_konmc01.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c24_konmc01.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c25_konmc01.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c26_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c27_NYOFI.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c28_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c29_konmc01.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c30_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c31_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c32_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c33_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c34_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c35_konmc01.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c36_NYEMA.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c37_konma04.md
  - BUNDLE_B64_NYAM_ENTRY_PARITY_EXNYPM_v2_c38_konma04.md
