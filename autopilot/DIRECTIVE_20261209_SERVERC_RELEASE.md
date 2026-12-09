# ORDER from Josh, typed with the watchdog paste of 9 Dec ~18:35Z (verbatim)

I am releasing serverC. Do the steps below in order and stop where it says STOP. Do not release anything yourself; I will do that at the provider after your final line.

1. Automate the full nightly rebuild on the lead (raw pull, bars, stats, level lines, events, bar scale), so nothing in it is run by hand. Show me one night's run log when it works.

2. Free space on the lead: list the folders you propose to remove, each with its size and whether it can be regenerated or also exists on serverC. Target at least 150 GB free. STOP and wait for my "yes" before deleting anything.

3. After my yes: free that space, then copy back from serverC what the lead needs to run alone (forward store, working sets, anything else in your 260 GB keep-set that is only on serverC). Verify file by file.

4. Cold storage for everything else on serverC (about 9 TB): use Backblaze B2. Get the provider's own current price and give me the monthly cost and any transfer cost. I approve up to $100 per month. STOP and wait: I will create the account and type the storage key at the lead myself as an environment variable. Never print it or write it into a file or report.

5. After the key is set: upload, then verify every file by count and size against serverC. Give me per-folder counts and say "ARCHIVE VERIFIED" only when all match.

6. Run one exact whole-book row for v116 on the lead alone and one nightly rebuild, to prove the lead works without serverC. Then post "SAFE TO RELEASE serverC" and the provider hostname.

Delete nothing on serverC at any point. Research orders continue on the lead only from step 6.
