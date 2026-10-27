# Analytics and open questions

What the collector's data said on Oct 13, 2026 about how close the instant answer is and how long searches really take, followed by the questions that are still open, each with what is known and what would settle it.

The numbers come from one read-only analysis of the collector, made on Oct 13, 2026 (about 1:20 pm MDT) from the public Leaderboard (233 rows), private diagnostics, instant answer records and CSV headers. No Leaderboard row was written or changed. How the data is stored is on [[Collector]]; the player view of these results is in [[Instant answer]] and [[Fast and Exact|Search nearby]]. The search levels named below are the ones the app had on Oct 13: Fast and Exact are still on the Search card; Very high was switched off on Oct 22, 2026 (`SHOW_VERY_HIGH = false` in `src/lib/veryHigh.ts`); Full sweep is today's Custom; Light and Check exactly were removed in Release 6.

## Part 1: how close is the instant answer?

### Method

- **Scope.** Of the 233 Leaderboard rows, only real searches made after the instant answer reached the live site (Oct 7, 2026) count: Fast, Exact and Very high runs (efforts `quick`, `normal`, `thorough`), Full sweeps (rows with `space`), and Highest TE by a date runs (effort `deadline`). Retired Balanced rows, offline and science rows, 185 rows from before Oct 7 and 9 rows built on the morning of Oct 7 (whose seed may not be the instant answer) are left out. That leaves **39 rows: 23 Highest TE by a date and 16 Fastest**.
- **What "the instant answer" means here:** the route the app showed, priced by the full simulator with the old Check exactly (the `exact` block of an instant answer record). Finishes are compared as dates within one save (same backup time, within 9 minutes) and, unless noted, the same plan start. Total days across different plan starts are never compared.
- **Pairing, strongest first:**
  1. Instant answer records (20 records, Oct 10 to 13), matched on `acct`, mode, current TE, target or deadline, backup time and plan start. The same save priced by the same simulator.
  2. The seed route in a Fast, Exact or Very high search's CSV header. That search starts from the instant answer's route and prices it, so the seed's finish and the best route's finish come from one file. Highest TE by a date CSVs have no seed line.
- **Developer saves** are counted apart. Anonymous rows count as developer rows when their inventory, Clothed TE and delivery match a developer save exactly.
- **22 of the 39 rows could be paired**, covering 11 saves. **Only 4 of those saves belong to real players.**

### Results

- **Highest TE by a date: no search beat the instant answer on TE.** There are 2 like-for-like runs, both on one save of a developer account. Both reached the same 248 TE as the checked instant answer, 17 minutes sooner and with one ascension fewer. One was the 43.7-hour PC run; the other a 7-minute Simple search that found the identical route. Three runs restricted to fewer ascension counts finished 2 to 3 TE below the instant answer.
- **The PC 42-hour run.** 347,174 routes priced (93,038 in the last session, 254,136 replayed after a crash and carry-on), 2,621 active minutes. It found 161 198 218 248, reaching 248 on Jul 13, 2027 at 5:14 pm MDT. The old Check exactly on the same save and plan start priced the instant answer's 5-ascension route at 5:31 pm. **The like-for-like gap is 17 minutes, not 34.** The 34 came from comparing with a check whose plan start was 7.7 hours earlier. The search found no route the instant answer lacked: the instant answer's own 4-ascension row was the same route, checked at 6:49 pm on the hour; the difference is ascending at once rather than on the whole hour.
- **Fastest to 490 TE: short searches often finished days sooner, on paper.** In 9 of 12 like-for-like runs (7 of 8 saves) a 1- to 29-minute Fast, Exact or Very high search finished at least a day before the instant answer's route. Median gap about 87 hours (3.6 days), largest 259 hours (10.8 days, on one player's account). The two Full sweeps that pair cleanly gained 41 to 47 minutes; one partial sweep gained 12 hours. Every Fastest search used the same ascension count as the instant answer or more; none used fewer.
- **Long searches never added anything over a short one on the same save.** On one developer save Fast, Exact and Very high (664, 1,805 and 5,237 routes) gave the same route; on another, 1,184 and 347,174 routes gave the same answer. On one save a 300-route Fast search finished 5.6 days sooner than a 4,330-route partial sweep.
- **"Was a long search worth it?"** (threshold: at least 1 TE for Highest TE by a date, at least 1 day sooner for Fastest): Highest TE by a date 0 of 2 like-for-like runs (0 of 5 with the restricted ones); Fastest 9 of 12, or 7 of 10 without two likely pricing artifacts. In this sample a short Fast or Exact search was usually worth it on Fastest, and a long search never was.

| Fastest, like-for-like | Runs | At least 1 day sooner | Median gap | Max gap |
|---|---|---|---|---|
| All runs | 12 (8 saves) | 9 | 86.9 h | 259.2 h |
| Best search per save | 8 | 7 | 115.5 h | 259.2 h |
| Without the 2 likely artifacts | 10 (6 saves) | 7 | 85.9 h | 259.2 h |
| Real players only (three players' accounts) | 5 (4 saves) | 3 | 87.9 h | 259.2 h |
| Developer accounts only | 7 (4 saves) | 6 | 85.9 h | 146.3 h |

### Caveats (read these with every number above)

- **Small sample.** Fastest: 12 runs on 8 saves from 5 accounts, 3 of them real players (the count of real players is uncertain by one). Highest TE by a date: like-for-like pairs exist for one save of one developer account only. **No row starts at TE 250 or above.**
- **Instant answer records are opt-in**, and 17 of the 20 came from a developer account's two browsers.
- **The Fastest day-gaps are an upper bound.** The seed method prices the instant answer's route ascending at once; the app tells the player to ascend on the hour. Near a sale-timing cliff a few hours' shift moves an ascension by days. In the one case where both sides were priced by the full simulator, the seed price matched that price to the minute; in two near-miss cases on a developer save, a full-simulator price of the same route (from a save 10 minutes earlier) finished about 5 days sooner than the seed price, which makes those two rows likely artifacts. Where both sides are exact, the gaps are under an hour.
- **Ascending at once versus on the hour** explains every Highest TE by a date and Full sweep gain where both sides are exact (17, 41 and 47 minutes).
- **Settings mismatches** are flagged in the source: one developer save's instant answer was capped by the player's own "At most 5 ascensions" filter, and some science and Highest TE by a date runs searched only 2, 3, 4 or 5 ascensions.
- 17 of the 39 rows could not be paired (no instant record for that save yet, or no seed line in a Highest TE by a date CSV).

## Part 2: real run times

### Method

- Public `run` blocks on 139 Leaderboard rows (`workers`, `cores`, active `minutes`, `suspendedMinutes`, `secondsPerChain`), deduplicated to 127 timed runs; 29 private diagnostics records (21 with a `run` block, 5 with 10-minute timing samples); `checkSeconds` from 20 instant records.
- **"Clean"** runs: no frozen time, at least 90% fresh routes (not a carry-on or a big replay), at least half a minute, and at least 0.1 s a route (drops 2 sweeps priced from cache).
- Old effort names map to today's levels: `quick` is Fast (current Fast, which also tries the other ascension counts, only from Oct 11), `normal` and `balanced` are Exact, `thorough` is Very high (switched off since Oct 22, 2026), a row with `space` is Custom (then called the Full sweep). Light sent no Leaderboard row at the time.

### Results

- **Speed:** about 70 routes a minute on an 8-core computer (7 workers), about 100 on 12 workers, 120 to 140 on 16 to 19.
- **The fitted model:** `routes/min ≈ 17.1 × workers^0.66 × 1.03^ascensions`, least squares on log speed over 17 clean October runs of 10 minutes or more (8 accounts). R² 0.51, median absolute error 30%, 80th percentile 42%. The ascension term is negligible. Fitting all 65 September and October runs gives the same exponent and about 15% lower speeds. On the one 20-thread Windows machine measured, going from 12 to 19 workers gave nothing.
- **Hidden tabs:** on one Edge/Windows run, speed fell from about 125 routes a minute to 10 to 20 while the tab was hidden (6 to 12 times slower). On Safari, 4 of 9 runs that report it lost 22 to 59% of their wall clock to a frozen tab.

| Level | What was measured | Runs |
|---|---|---|
| Light (removed in Release 6) | No timed runs. The old Check exactly itself: median 45 s (middle half 31 to 79 s) | 20 instant records |
| Fast (current, Oct 11 on) | 3, 6 and 10 active minutes on 8-core Macs, 97 to 664 routes | 3 runs, 2 accounts |
| Exact | Median 13.5 active minutes; mostly old 2-4 worker runs. Model for a 7-ascension route (about 1,900 routes): about 27 min on 7 workers, 15 on 16 | 31 clean runs, 8 accounts |
| Very high (switched off Oct 22, 2026) | 5.3 to 123 minutes for 509 to 9,919 routes; none clean on 8 cores | 4 clean runs, 2 accounts |
| Custom (then Full sweep) | Median 21.6 minutes, longest about 8.5 hours; time follows the box size | 58 clean runs, 25 accounts |
| Highest TE by a date, a search near the instant answer (now Fast or Exact) | One timed run: 7 minutes for 1,184 routes on 19 workers | 1 |

The page sentences that came out of this (now in `src/search/effort.ts` `typicalTime` and `HowItWorks.vue`): Fast about 5 to 10 minutes on 8 cores, a few on 16; Exact about 20 to 30 minutes on 8 cores, 10 to 20 on 16 or more; the retired Very high about 1.5 to 2.5 hours on 8 cores, 45 minutes to 1.5 hours on 16; Custom about 1 minute per 70 routes on 8 cores (per 120 on 16). **The Fast and Very high figures rest on 3 and 4 runs, and the 8- and 16-core figures are from the model, not measured runs.** Highest TE by a date's Fast and Exact times are the built-in caps in `simpleByDate.ts` (Fast 25 min, Exact 2 h; the switched-off Very high 8 h), not measurements.

## Open questions

Each item says what is known, what would settle it, and whether it is a **decision for the maintainer** (Williamthe5thc) rather than something more data can answer.

1. **The "Works inside my awake hours" filter on the instant answer.** Known: the box shows only when Awake hours are set in Setup. It first kept only routes whose every prestige fell inside the player's Awake hours. Since commit `e4f887d2` ("prestiges wait for the hours instead of dropping routes") each prestige waits for the player's Awake hours and the wait is priced (`src/search/routeFinder.ts` `hours`, `src/components/auto/InstantRoute.vue`). To settle: compare instant answers against a Fast search on saves with Awake hours set, to see how close the priced wait comes. **Partly a decision for the maintainer.**
2. **The 9 am start outlier in "When should I start?".** Known: a helper reproduced the same kind of jump on Oct 13, and the likely cause (about 70% sure it is the same one) is C3's greedy research ranking (`rankResearchByROI` and `walkEventCrossings`), which flips the order of two purchases when the Monday earnings boost is an hour nearer. That cascades into an 11.7-hour wait at C3's buy-until-sale-ends (`src/auto/shifts/c3.ts`, around lines 296-301). It is Joo's code and is not fixed. No code comment or commit explains it, and `stayOnCuriosity` (added with Continue my build-up, defaults to false) is not tied to it in the code. To settle: price one route from 8, 9 and 10 am starts and diff the C3 purchase logs; any fix belongs upstream. **Decision for the maintainer: raise it with Joo or leave it.**
3. **Merging Joo's PR 717 (low-TE rounds). Resolved Oct 21, 2026.** Before then a temporary low-TE gate (`7fb46bb9`, Oct 13) used Joo's C1/K1/I1 rounds only when a fresh build started below TE 120 and its I1 ran over 4 hours. What changed: Joo merged PR 717 into his planner, and the Oct 21 merge (`905333b2`, upstream `39261255`) took his code. Every fresh build now starts with one C1, K1, I1 pass with I1 capped at 4 hours. When that can't max the habs, a switch in `src/auto/lowTeOpening.ts` picks PR 717's rounds (`DEFAULT_OPENING_FALLBACK = 'rounds'`) or Joo's v2 openings (`'v2'`). The gate is gone, `SIM_VERSION` moved to `2026-10-21-egg-beta2`, and the tables still need rebuilding. How the two openings compared, measured with the merged code (`precompute.ts --lowte-probe`: one fresh ascension to the start TE plus 43 or 45, best variant):
   - On one test account's own gear, start TE 75 to 115 at 6 start hours (42 cells): equal in 27, v2 faster in 12, rounds faster in 3. The mean difference was 0.05 days in v2's favour; the largest gaps were 1.99 days (v2 faster) and 0.29 days (rounds faster).
   - On maxed reference gear, start TE 75, 85 and 100 (24 cells): equal in 15, rounds faster in 7, v2 faster in 2. At TE 75, at two start hours, the rounds were about 1.5 days faster for one ascension.
   - Small samples, one account's gear and one reference gear. Rounds were kept as the default; flipping to `'v2'` is one line. **Decision for the maintainer: which opening stays the default.**
4. **Weak gear between TE 120 and 160 still stalls. Resolved Oct 21, 2026 in the simulator; the instant answer follows when tables are rebuilt.** Before then the gate applied only below TE 120, so a weak-gear build at 120 or above ran the old opening with an uncapped I1. What changed: the capped first pass and the rounds now apply at any TE (item 3). Measured: on a synthetic test save in `leg.shiftTE.spec.ts` (TE 190 to 192), the old opening's I1 sat about 165 days waiting for habs and the ascension took 241.3 days; with the merged code I1 stops at 4 hours, a second round maxes the habs, and it takes 16.3 days. Whole routes on two test accounts whose first pass already maxes the habs (the CLI before and after the merge, one plan start) came out the same to within 0.001 days, apart from one route that took 6.9 days longer, traced to two other changes of Joo's (H1 waiting out the build on Humility, `78ec357a`, and the C2 earnings lookahead, `d29a440a`), not to the opening. Not yet measured: how much the deployed weak-gear tables move when rebuilt.
5. **Fast's accuracy since it began checking other ascension counts (stage 4c, Oct 11).** Known: `src/search/effort.ts` says "not re-measured since Fast began checking other counts"; before that, 5 h, 0 h and 61 h behind the best answer on 3 accounts, and two repeat runs about 6 days behind. Only 3 current Fast runs exist. To settle: current Fast runs paired with Exact or Custom on the same saves, from more accounts.
6. **"Prestige by" (experimental) rests on 5 cases.** Known: in 5 test cases the cutoff matched the full simulator to within an hour in 4 and was 2 hours early in the fifth (`HowItWorks.vue`). To settle: more instant records with `prestigeBy`, then prestiging and checking. **Decision for the maintainer: ask testers to send twice on egg-beta, or turn it on for everyone on live.**
7. **Ascension 2 after a fresh first ascension.** Known: in the Oct 10 table check over 11 CSVs, ascension 2 after a fresh first ascension had a median +3.8 h error (p90 49 h) against +0.24 h for ascensions 3 and up. That report calls it an artefact of its method, which could not rebase onto the save's real egg counts; the site does rebase (`rebase` in `src/search/precomputedLeg.ts`) and its full-simulator checks on ascension 2 were 0.000 to 0.002% off. To settle: rerun that comparison with the rebase.
8. **Search rows (Fast, Exact, Very high) from before the search started from the instant answer.** Known: the 185 rows from before Oct 7 and 9 from the morning of Oct 7 were seeded from the older suggestion, so their "search vs seed" gaps (0 h and 299.5 h in the two that have a priced seed) say nothing about the instant answer. They still sit on the Leaderboard and in Insights. To settle: decide how to treat them; the `build` and `seed` fields can tell them apart. **Decision for the maintainer.**
9. **More real players, and anything at TE 250 or above.** Known: 4 real players' saves in the pairing, none at 250+. To settle: rerun the analysis when more players share results.
10. **How often Light found something better. Closed in Release 6: Light was removed.** Light priced the instant answer's routes and the player's earlier routes with the full simulator, without a search. From Oct 15, 2026 its result could be shared, and those rows carry `level: 'light'` (see [[Collector]]); from Release 6 the app no longer sends them. How often it beat the instant answer was not measured before it was removed. The Light rows sent from Oct 15, 2026 on could still be counted on the Leaderboard.
11. **Very high's stage 6 after the stage 5 fix.** Very high is switched off since Oct 22, 2026 (`SHOW_VERY_HIGH = false` in `src/lib/veryHigh.ts`), so this matters only if it comes back. Known: stage 6 has one measured win (1.665 days on one account), from before stage 5 learned to sweep the last adjacent pair; `FOR_MATH_NERDS.md` says "an unknown share of those 40 h may now be caught by stage 5 alone" (and `driver.ts`'s comment on stage 6 records the one win). To settle: rerun that account's Very high with and without stage 6.
12. **The bit-check of the current simulator.** Known: `HowItWorks.vue` ("This simulator, bit for bit") says the last cell-by-cell check was on Oct 13, 2026 at 6:44 pm, 195 of 195 identical, and that the simulator changed on Oct 21, 2026, so the check has not been repeated on it. That check covers `2026-10-13-lowte-gate`; the current simulator is `2026-10-21-egg-beta2`, and a table stamped with the older simulator shows the older-simulator notice (since instant answer v2, an own or gear table with the older stamp is not used at all; see [[Tables and the route finder]]). To settle: rebuild the tables and repeat the check. **Decision for the maintainer (rebuild timing).**
13. **`simVersion` on Leaderboard rows had no reader. Resolved Oct 21, 2026.** Rows carry `simVersion` since Oct 13. Now the Leaderboard shows a simulator chip on each run (`src/lib/simLabel.ts`, `SimChip.vue`), and **Show runs from older simulators** (on by default, kept per browser, `src/composables/useShowOlderSims.ts`) hides older runs when turned off. My runs always shows them.
14. **The one known finder miss.** Known: on one player's runs at 4 ascensions, brute force found a route 12 hours better than the instant answer (`HowItWorks.vue`). To settle: a brute-force check of that case to see which pruning step dropped it.
15. **Collector housekeeping.** Known: a run's final send should delete its `csvd:` deltas (`deleteRow` in `collector/worker.js`), not yet confirmed on a live run in the maintainer's notes. (The `worker.js` header's rate-gate TTL now says 120 seconds, as the code does.) To settle: list `csvd:` after one long run finishes.

There are no `TODO` or `FIXME` comments in `src/search` or `collector/`.

## See also

- [[Collector]], for where these records live
- [[Instant answer]], [[Fast and Exact|Search nearby]], [[Custom|Exhaustive]], [[Highest TE by a date]]
- [[Build-up and low-TE accounts]], for the opening rounds
- [[Reliability]], [[Searches in detail]], [[Tables and the route finder]]
- [[Contributing and upstream sync]], for the Oct 21 merge of Joo's planner
