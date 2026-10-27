How each search works in the code: the **Search** card's three choices (Fast, Exact and Custom) and its one Run button, the stages behind Fast and Exact, how Custom splits a box, how Highest TE by a date finds the last stop to the exact TE, the release 4 additions (the quick estimate with no instant answer, big boxes, Prefer fewer ascensions, Try waiting before each prestige, what a CSV records), Awake hours, No prestige days and Time off, what each of them costs, and what Check exactly and Light did before they were removed on Oct 23, 2026.

This is the technical layer under [[Fast and Exact|Search nearby]], [[Custom|Exhaustive]], [[Highest TE by a date]] and [[Long runs]]. Paths are relative to `wasmegg/ascension-planner`. The search is a port of the staged recipe in `scripts/autoplan.py`. Measured numbers carry their source and sample. Treat everything from players' runs as a small sample.

## The words used here

- **route**: one list of stops ending at the target, e.g. `195 219 248 286 327 490`. Code names it `chain` (`number[]`, final included).
- **stop**: a TE you ascend at. Code names it `checkpoint` (`minCheckpoints`, `maxCheckpoints`).
- **box**: a set of ranges, one per stop, that holds many routes (`bands` in code).
- **ascension**: the unit the simulator prices (code: `leg`, `src/search/leg.ts`). A route of n stops is n ascensions.
- **shape** (Highest TE by a date): the early stops of a route, everything but the last stop.

## The Search card (`components/auto/SearchPanel.vue`)

Since Oct 22, 2026 one card sits under the instant answer on Fastest to 490 TE and on Highest TE by a date. Its heading is **Search**, with "How it works ›" and the intro "Checks the instant answer harder, with the full simulator on your save. Pick how hard to look; your choice is remembered." It replaced the two tabs (the search around the instant answer, and the exhaustive search) and the level bar above them.

- **The choice.** A 3-way radio group, "How to search": **Fast** (its time on this computer · "usually close to the best"), **Exact** ("a second opinion") and **Custom** ("you set the boxes" · "to prove it in your boxes"). Arrow keys, Home and End move between them.
- **What each runs** (`src/lib/searchOption.ts` `effortFor`): Fast is effort `quick`, Exact is `normal`, Custom is `boxes`. Fast and Exact are two strengths of one search around the instant answer (`StrongerBox.vue`; on Fastest `driver.ts`, on Highest TE by a date `simpleByDate.ts`). Custom (in code: the exhaustive search, `InsanePanel.vue` on Fastest and `DeadlinePanel.vue` on Highest TE by a date) is unchanged. The panel shows one of two slots, `nearby` (Fast and Exact) or `exhaustive` (Custom), from `src/lib/searchTab.ts`. Both slots stay mounted and the hidden one is only `display: none`, so a run, its watchers and its progress block live on while the other is shown.
- **`thorough`.** The third strength, once called Very high, is switched off: `src/lib/veryHigh.ts` `SHOW_VERY_HIGH = false` (since Oct 22, 2026; on the Leaderboard it never found a faster route than Exact from the same start, 5 like-for-like pairs, at 3 to 10 times the work). With it off, Exact shows "For a full sweep, use Custom." A stored or linked `thorough` run still opens, on Exact, and says "This run used Very high."
- **Remembered.** The pick is kept per screen in this browser under `aap.searchOption.fastest` and `aap.searchOption.by-date` (`fast`, `exact`, `custom`, or `veryhigh`, read as plain Exact while `thorough` is off). Before the first pick it is Fast (`DEFAULT_SEARCH_OPTION`). The Fast or Exact strength itself also sits in `src/stores/stronger.ts` `level`, under localStorage `aap-stronger-level`; a stored `light` or the old `around` shows as Fast. An unfinished run, or My runs' Next step (`openOn`), opens the screen on its own option without changing what is remembered.
- **Locked while running.** While a search runs the other options are disabled and a line says "The choice is locked while a search runs. Stop it to change." The heading gets a Running pill, which turns to Stopping once Stop is pressed.
- **Nothing runs by itself.** The player presses **Run**. The button is named after the option picked: Run Fast, Run Exact or Run Custom (`FindBar.vue` `runLabel`; a screen can pass its own `findLabel`). The bar is the same on all three: Run, the tick under it, Send best so far while running, **Stop & keep best**.
- **One button and the Leaderboard tick** (since Oct 25, 2026; until then there were two buttons, Find and Find and submit). The tick reads "Send the result to the Leaderboard when it finishes". Ticked, Run does what Find and submit did; unticked, it only finds. What is sent, and when, did not change (`src/lib/runSends.ts`).
  - Before the player touches it, the tick is on when the account's sharing is on (the `leaderboard` consent) and off otherwise. The player's own tick or untick is remembered in this browser (`aap.runSends`) and other tabs follow it at once.
  - It never sends with sharing off: ticking it, or pressing Run with it ticked, opens **Before you send** (the acknowledgement, its ticks, the name and the note) instead of starting the run. For a player who already said yes, Before you send stays folded as "Sharing: on, anonymous · Change" (or "as <name>"), and shows "ticks needed" in amber only while the send is ticked without them.
  - **Yes to all** in "Help improve the planner" also turns the tick on and remembers it (`composables/useStudy.ts` `yesToAll`).
- **Share this result** sits at the bottom of the card once a search has a result (`InstantShareCheck.vue`, teleported into `#search-share-<screen>`). It sends one private instant record for that result (`src/search/instantRecord.ts`: `exact` is the search's best route, `exactFrom` is `fast`, `exact` or `custom`).

### Price this route (`components/auto/LongerRouteHint.vue`)

Under a finished Fastest result, an amber note says when another number of ascensions may be faster: the instant answer has a faster route at another count, or the best route uses the most ascensions that were searched. Each note has a button that sets up that count. The instant answer's note also has **Price this route**: it fills Custom's first box with that route's stops and opens Custom, and the note then says the first box is set to this route and to press Run to price it with the full simulator. Nothing runs until Run Custom is pressed. This is the nearest thing to the old Check exactly.

## Removed on Oct 23, 2026: Check exactly and Light

Commit `5fe965a0` made the instant answer instant only. Older runs and saved answers can still show these names.

- **Check exactly** (`runExact()` in `InstantRoute.vue`) priced the instant answer's routes with the full simulator, at most 4 workers, each fresh ascension on the next whole hour (handoff `'hour'`, as the table was simulated). It started by itself after the polish on desktops and only when pressed on a phone or small machine. A median run took 45 s (20 instant-answer records, Oct 10-13; middle half 31-79 s; `analytics-2026-10-13.md`, part 2). With the player's Awake hours on and shifts held, it also priced the table's runner-up for each count (`hoursRunnerUp.ts`, live with release 3), because the table could not see the shifts held for the Awake hours. Since instant answer v2 (also Oct 23, 2026), with "Works inside my awake hours" and held shifts on, the instant answer holds the shifts of each table ascension and of the first one for the player's Awake hours itself (`src/search/instantGear.ts` `instantTail`).
- **Light** (`StrongerCheck.vue`, `lightAtOnce.ts`) ran by itself after Check exactly: the same routes ascending at once (handoff `'now'`), then up to `MAX_EARLIER = 6` of the player's earlier routes priced on this save, and, on Highest TE by a date, one or two TE lower (`STEP_DOWN_MAX = 2`). Its best could be sent to the Leaderboard with `level: 'light'`.
- **Gone with them:** `hoursRunnerUp.ts`, `dateRowCheck.ts`, `lightAtOnce.ts`, `StrongerCheck.vue`, `StrongerCheckView.vue`, `LightShare.vue`, `LightStatus.vue` and `lib/boxPick.ts`. Commit `fe20f9e6` then removed the store's dead parts (`stores/stronger.ts` lost Light's status, at-once prices and result, Check exactly's progress and the earlier routes).
- **Still in the code:** `src/search/strongerCheck.ts` stays as a pure module. `beats`, `BETTER_BY_SECONDS`, `SAME_DEADLINE_SECONDS` and `TOP_TE` are used by `lib/follow.ts`, `lib/followPrice.ts`, `BetterRoutePrompt.vue` and `src/search/lightResult.ts`. Its `earlierRoutes`, `priceEarlier`, `stepDown`, `refine` and `nearbyChains` have no caller outside its spec. `lightResult.ts` and the store's `beginLight`, `buildLightSubmission` and `sendLightResult` remain, with no component calling them. `src/search/checkHistory.ts` still reads old Check exactly results kept in this browser (My runs, `useNowPage.ts`).
- **Old labels:** a saved Light result reads "Checked at once" and an old Check exactly snapshot "simulator check" (`lib/savedTiles.ts`, `lib/howSure.ts`). The CSV token `routes: 8 instant answer, 3 earlier, 1 one TE lower` (below) appears only on older Light runs.
- **Retired earlier: Refine** (Oct 12, 2026), a small search within `RADIUS = 2` TE of each stop of the best route, capped at `REFINE_BUDGET_SECONDS = 600`. Fast and Exact do that job. Its code is still in `strongerCheck.ts`.

## Fast and Exact on Fastest (`src/search/driver.ts`)

### Effort tiers

`src/search/effort.ts` `EFFORT`. The code names are `quick`, `normal` and `thorough`. `normalizeEffort` reads the retired `balanced` as `normal`, which ran the same steps.

| Tier (site name) | `slices2` | `slices3` | `radius` | `radius3` | `countProbe` | `otherCounts` |
|---|---|---|---|---|---|---|
| `quick` (Fast) | false | false | 8 | 0 | false | true |
| `normal` (Exact) | true | false | 8 | 0 | true | false |
| `thorough` (not offered, see above) | true | true | 8 | 6 | true | false |

`DEFAULT_EFFORT = 'quick'`. It was Exact until Oct 9, when the maintainer asked for a fast default with the deeper levels one click away. The `thorough` row stays in the code, and older runs that used it still open.

### Stages, in the order `runChainSearch` runs them

`src/search/driver.ts`. The stage label is the string the progress line shows. `lastCompletedStage` records the last stage that finished, which is what the answer is backed by.

| # | Stage label in code | Runs when | What it does |
|---|---|---|---|
| 4a | `stage 4a: solving the last stop` | always | `resolveLast`: every value for the last stop in a window of ±12 around it, step 1. The window widens by 12 (to at most ±36) only while the winner sits on an edge it can still move past. The centre never moves. The seed rides in this first sweep (`extra`), so it is not priced alone on one worker. |
| 4 | `stage 4: coordinate descent` | always | Up to 6 passes. Each pass moves every stop from `pin` to the second-last one, one at a time, ±`radius` (8). After any accepted move, the last stop is solved again. Stops early when a pass moves nothing. The last stop is left to `resolveLast`. |
| 4c | `stage 4c: other ascension counts` | Fast only (`otherCounts`) | Checks every other count inside the limits that the instant answer has a route for, plus one either side of the seed (`plannedCountChecks`, never below 2). Each starts from the instant answer's route at that count (`countSeeds`), or else a drop/insert of a neighbouring count's best (`neighbourStart`). Its last stop is solved; if it is then within 2 days of the leader (`OTHER_COUNT_CUTOFF_SECONDS`), it gets one descent pass. Then it walks outward while the edge count keeps winning. |
| 4d | `stage 4d: fine-tuning N ascensions` | Fast, only if another count won 4c | 5 more descent passes on the winning count, six in all, as the seed's count had. |
| 5 | `stage 5: exhaustive 2-D slices` | Exact, `thorough` | For each adjacent pair from `pin`, every combination at ±8 (17 × 17). The loop bound is `len - 2`, so the last adjacent pair is swept too, with its upper value capped at `maxLast`. Then the last stop is solved again. |
| 6 | `stage 6: exhaustive 3-D slices` | `thorough` only | Each adjacent triple at ±`radius3` (6), 13 × 13 × 13, last triple first. There are `n - 2` triples, so four on a 7-ascension route. |
| 7 | `stage 7: prestige-count probe` | Exact, `thorough` | Candidates: drop one stop, or insert the midpoint of a gap (capped at `maxLast`), within `minCheckpoints`-`maxCheckpoints`. Each length is priced as one Cartesian product of the per-stop value sets, a superset of the candidates. A winner gets its last stop solved, then `stage 7b: re-polishing the new count` (3 descent passes). Repeats up to `max(1, maxLen - minLen)` rounds while the count keeps changing. |

**Not run any more: the coarse scan** (`src/search/coarse.ts` `findStartingChain`, `planCoarseGrid`). It priced a grid from current TE + 8 to `min(final - 100, current + 220)`, at step 15, coarsened by 5 until under 1,200 routes. A ladder rule then picked the count. It measured 12.0 and 8.6 days off the final answer on two accounts. Its checkbox was removed on Oct 12 (`ChainSearchPanel.vue` forces `store.findSeedFirst = false`), because the instant answer now gives the start. The store code path is still present.

**Stopping and nesting.** `shouldStop` is checked between batches, so the routes already handed to the workers finish first. Since release 4 every stopping button shows `STOPPING_NOTE` (`src/search/stopNote.ts`), now: "Stopping: finishing the routes the workers already have. This can take a few minutes, longer on a phone or on Fastest, where each route is long. Your best so far is kept." Its comment (Oct 23, 2026) says the earlier "up to about a minute" was wrong: each worker prices its whole share of the batch before it answers, so the wait is the slowest worker's remaining routes, measured at 35 to 121 s on a computer and over 180 s on a phone on Fastest. A stop returns the best route priced anywhere so far within the count limits (`noteBestSeen`, `ChainCache.bestSeen`), not only the current stage's best. Higher tiers are not strictly nested: `thorough` runs the triples before the count probe that Exact ends with. So a stopped `thorough` run holds the pairs' answer plus whatever the triples found, without the count check (header of `effort.ts`). `FOR_MATH_NERDS.md` calls the stages "strictly nested". The code comment is the more precise one.

**No pruning.** Prefix cost is not a safe bound, because a prefix that arrives later can arrive with a higher delivery rate and win. A branch-and-bound version pruned 0 of 69 routes on a real run (`driver.ts` header, `FOR_MATH_NERDS.md` §2).

### Why radius 8

An ascension's build phase ends on a Research Sale end, Saturday 9:00 am Pacific. Sweeping one stop at step 1 gives falling runs of 3-5 values, separated by jumps of about +3.15 days. That was verified 462/462 over the fully swept prefixes of one 490 box (`SAWTOOTH_STATS`, `src/lib/charts/chainSearchMath.ts`). A replay of the search over a 4,913-route exhaustive box put the knee at radius 4 and exactness at 7, so the code uses 8 (`effort.ts`).

### Routes priced per tier

`estimateChains(n, cfg, otherCounts)` in `effort.ts`, with n = stops before the target:

- descent: `(2r+1)·n·3 + 25·n·2`
- pairs: `+ (2r+1)²·max(n-1, 1)`
- triples: `+ (2r3+1)³·max(n-2, 1)`
- probe: `+ floor(3^(n-1)/2) + (2r+1)·n`
- other counts: `+ Σ [25 + (len-2)·(2r+1+25) + 2·len]` over the counts 4c plans

For a 7-ascension route (n = 6):

| Tier | Descent | Pairs | Triples | Probe | Total |
|---|---|---|---|---|---|
| Fast | 606 | | | | 606 + other counts |
| Exact | 606 | 1,445 | | 223 | 2,274 |
| `thorough` | 606 | 1,445 | 8,788 | 223 | 11,062 |

These match `FOR_MATH_NERDS.md` §3: Fast 606 (before 4c), Exact 2,274, `thorough` 11,062, of which 8,788 are triples (79%). The estimate is an upper bound, because descent stops once nothing moves.

- **Fast's extra counts:** each other count adds about 25 + 42 per movable stop + 2 × the route length. On 7 ascensions that is 249 (`estimateOtherCountChains` doc comment). The walk past the planned counts and the 4d polish are not in the estimate.
- **Real runs:** priced fewer than the estimate. Exact on 7 ascensions had a median of 1,869 (n = 7, range 1,295-2,260). `thorough` (then offered as Very high) on 7 ascensions priced 5,200-10,300 (`analytics-2026-10-13.md`).

### Where it starts (the seed)

`src/stores/chainSearch.ts` `seedChain`, in priority order:

1. A route the player picked or typed under "Start from a different route" (`seedOverride`).
2. `instantSeed`: the instant answer's fastest route inside the limits that ends at the target.
3. The Auto Planner's target field.
4. `defaultSeedChain` (`src/search/seedChain.ts`). This is a geometric spread of `clamp(6, min, max)` ascensions. The first stop is at current TE + 8 (`FIRST_GAP`). The last stop is capped at `final - MAX_LAST_GAP` (150). On a 490 target it is pulled to the measured last stop for that length (`MEASURED_LAST_CHECKPOINT_490`: 2→280, 3→284, 4→292, 5→310, 6→322).

Typed values are sorted, repeats are dropped, and anything at or below current TE or at or above the target is removed (`usableCheckpoints`). Fast's 4c also gets `instantCountSeeds`: the instant answer's route at each count.

The seed's length matters. Descent only moves stops. The probe and 4c reach one count either side per step. `seedChainIssue` warns when the seed cannot reach the limits.

### Limits and locks

| Setting | Code | Default | Notes |
|---|---|---|---|
| Fewest / Most ascensions | `minCheckpoints` / `maxCheckpoints` (store `minPrestiges`, `maxPrestiges`) | driver: seed length ± 1 | Bounds the count probe and 4c. Stages 4a-6 run at the seed's length. |
| Lock the first N stops | `pin` | 0 | Descent, slices and the probe start at index `pin`. In 4c, a count seed whose first `pin` stops differ is skipped. Moving the first stop re-simulates every later ascension, so locking it is also the cheapest speed-up. |
| Last stop cap | `maxLast` | `final - 150` | `resolveLast` uses `top = min(maxLast, final - 2)` and clamps an out-of-range centre into the legal range. Without the clamp, a run once settled at 742.378 d while 741.500 d sat 31 TE lower. Measured optima are about 330 (main) and about 289 (alt) on 490, so this is a cap chosen from two observations. The store passes `maxLastOverride` when set. |
| Minimum gap | `minGap` | n/a | Custom only, not Fast or Exact. |

### Memo and prefix sharing

- **The prefix memo** (`src/search/chain.ts` `createChainEvaluator`). Each worker keeps a map keyed on the route prefix (`'195,219,248'`), holding each ascension's summary and the `EngineState` the next one starts from. Routes sharing a start share those ascensions. The memo is capped at `DEFAULT_MEMO_CAPACITY = 3000` entries; at the cap, the least recently used quarter is dropped in one pass. Highest TE by a date sets its own capacity and `keepLast: false`.
- **Batches cut on whole prefix subtrees** (`src/search/batch.ts` `splitByPrefix`). The cut depth is the shallowest that gives at least as many groups as workers. Groups are dealt round-robin as whole subtrees. A batch uses at most `ceil(batch / MIN_CHAINS_PER_WORKER)` workers (2 routes each). Example from the comment: a 17-value sweep of one stop on a 6-ascension route costs 2 + 17 × 4 = 70 ascension simulations in one worker, against 17 × 6 = 102 spread over 17. A measured 6/12/17-way split of a 152-route batch differed by only 7.9%, and the perfectly balanced one was slowest.
- **The build to C3, shared across targets** (release 4, `legBuild` in `src/search/leg.ts`, commit `e76cd462`). The prefix memo shares whole ascensions. Inside one, the C1 to R1 build and C3's variants (99.5% of an ascension's time, per the commit) do not depend on its target, so each worker keeps its last `LEG_BUILD_CACHE` = 8 builds and reuses one for every target tried from the same start: each last stop the Highest TE by a date search brackets, and each value a sweep gives the next stop. The key is everything the build reads (save, context, hours, start state and TE). Results are identical; details and timings on [[Architecture]].
- **The driver's own cache** (`ChainCache` in `driver.ts`). Every stage builds its sweep as one `run(groups)` call, a Cartesian product filtered to strictly increasing routes above current TE. Anything already priced is skipped. Failed routes are not cached as bad.

## Custom: every route in the boxes you set (`src/search/exhaustive.ts`)

Custom is the exhaustive search under a new name (`EXHAUSTIVE_TITLE` in `src/lib/siteNav.ts`: "Custom: every route in boxes you set"), unchanged in code: `InsanePanel.vue` on Fastest, `DeadlinePanel.vue` on Highest TE by a date, `startExhaustive` in the store, effort `boxes`. Its per-browser list of runs (up to `MAX_RUNS` = 20, `src/search/runLibrary.ts`) is headed "Saved runs" (`SavedRuns.vue`); the panel's own text calls it Saved for later.

- **Spaces** (`src/search/exhaustive.ts`). Either a pool (`buildPool` from `lo:hi:step`, then `exhaustiveChains`) or per-stop ranges (`bandedChains`). `countChains` and `countBanded` (a DP) count routes without building them, so a box too big for memory is caught first. Choosing 6 stops from 185-390 at step 1 is C(206,6) ≈ 8.2 × 10¹⁰.
- **Minimum gap** (`exhaustiveChainsWithGap`, `bandedChains`). Skips routes where two stops in a row are closer than `minGap`. It does not apply to the last jump to the target. The panel's default is 0. A "Run this sweep" link from Insights (`explorer.html`) defaults to 10 when it names no gap (`src/search/sweepRequest.ts`). `SMALLEST_MEASURED_GAP = 15`: the best 7-ascension route found on one account had gaps of 15.
- **Grid** (`src/search/grid.ts`). `gridIsComplete` and `gridStepLabel` tell the player what grid the box covers. The winner is only the best on that grid.
- **Order and chunking** (`chainSearch.ts` `buildChainsForSpec`, `startExhaustive`). Routes are `sortByPrefix`-ed so siblings sit together. They are priced in chunks of `max(pool.size × 2, 32)`, re-read every chunk because the worker count can change. The pool then splits each chunk by prefix subtree, so a worker gets a family of related routes. `× 2` rather than the CLI's `jobs × 8` keeps the progress counter and the stop check moving: at 19 workers, `× 8` was about two minutes per chunk.
- **Queue** (`src/search/sweepQueueRun.ts`). Several boxes run one after another. Each is its own run with its own saved progress and result, saved to the run library as it finishes. The queue rides in the running box's saved progress, so a carry-on runs the rest.
- **Suggest a space** (`src/search/deadlineSuggest.ts` `routeSpace`, `spaceBySliders`, `stopsByWidth`). It centres on the instant answer's route for that count. Unmoved sliders size the box to the budget, preferring step 1 with at least ±5 TE. Sliders: `SPACE_WIDTHS = [3, 5, 8, 10, 15, 20, 30]` and `SPACE_STEPS = [1, 2, 3, 5, 10]`. The first stop is always tried at every TE. `exhaustive.ts` `suggestBands` holds the older fallbacks: the complete sweep at step 1 or 2 when it fits `SUGGESTION_CHAIN_BUDGET = 75,000`, else `MEASURED_BANDS` from 490-target corpus runs, used only for targets 420-560.
- **Suggested boxes are capped** (release 4, commit `84d6e2e5`). Highest TE by a date's Custom never suggests more than `MAX_SUGGESTED_SETS` = 20,000 sets of early stops (Suggest a space, the default box and the sliders; `cappedStopsByWidth` in `deadlineSuggest.ts`). Each set is about log2(span) + 2 routes, so that is about 80,000 routes, a few hours on a typical machine. Over the cap it keeps the ± and moves to the next coarser step (1, 2, 3, 5, 10, 15, 20, 30, 60) and says "Coarse steps so this stays small; narrow them where you want to look closer." Only if every later stop at its centre is still too many does the ± narrow. A box the player types is never capped. On Fastest's Custom, moved sliders are held to the same route budget as unmoved ones, coarser steps first, with the same note (`spaceBySliders`). Why, from the comment: on a beta test at TE 93 with no instant answer, a 6-ascension suggestion at ±30 came out at about 57.7 million sets (about 230 million routes), and Find (now Run) started it with no warning at the time. With no instant answer the box is centred on the quick scan's best route for that count (`suggestBase`, "answer").
- **Estimate** (`src/search/speed.ts`). Seconds = routes × worker-seconds per route × `contention(workers)` ÷ workers. `contention` is flat to 9 workers, then +3% per extra worker. Worker-seconds come from this machine's own measured rate when there is one, else the Leaderboard's median for that length, else `FALLBACK` (re-measured Oct 7: 6 s for 2-3 ascensions, 5.5 for 4, 6.5 for 5, 7 for 6, 10 for 7, 9.5 for 8). The time left during a run (`src/search/sweepEstimate.ts`) uses only freshly priced routes, not replayed ones, over the last 12 minutes. It says "measuring" for the first 2 minutes.
- **Benchmark my PC** (`chainSearch.ts` `benchmarkMachine`). Prices the first `max(workers × 2, 32)` routes of the space as a throwaway run and stores the rate (`saveChainBenchmark`). A live run's first chunk replaces it.
- **Memo:** the default 3,000 entries per worker.
- **Big boxes** (release 4, `src/search/bigBox.ts`). One wording for the site and the CLI, so they cannot drift.
  - Above `BIG_BOX_ROUTES` (300,000 routes) the box gets a note under its estimate (`BigBoxNote.vue`, on Custom on both screens): "Big box: N routes, about H hours on this computer (estimated from about R routes an hour on W workers, …)", then a pointer to the command line. It reuses the count and the estimate the screen already shows; with no estimate it says "many hours".
  - Above `BIG_BOX_CONFIRM_ROUTES` (100,000) starting the box asks once, with the note's words. Above `BIG_BOX_SECOND_CONFIRM_ROUTES` (500,000) it asks a second time after the first yes: "This is a very big box: about H hours. Are you sure?" A no to either starts nothing (`confirmBigBoxFlow`). Exactly 100,000 or 500,000 asks one time fewer.
  - On the site the dialog is `BigBoxConfirm.vue` (through `useBigBoxConfirm.ts`), with Cancel focused; Esc and a click outside are Cancel. Run, a sweep link's Start, a queue of boxes, and Widen and run again all go through it.
  - On the CLI (`scripts/siteRun.ts`, `cliConfirmBigBox`) it is `Continue? [y/N]`, once over the run's whole box (every queued box added up). `--yes` skips it, `--dry-run` never asks, and with no terminal to answer and no `--yes` it refuses (`CLI_NEEDS_YES`).

## Prefer fewer ascensions (`src/search/preferFewer.ts`)

Not a search: a setting in the instant answer's counts card on Fastest and Highest TE by a date (`PreferFewerControl.vue`), added in release 4. With it on, the green box leads with the route with the **fewest ascensions** that is still within a margin of the best. It changes only which route the box shows (and the "Prestige by" line, which is worked out on the route the box shows). It never changes what is searched or priced, never Right now (except through the box's own Follow this route button), and Fast, Exact and Custom keep their own best.

| Screen | Margin is in | Ready-made choices (`FASTEST_PRESETS`, `DATE_PRESETS`) |
|---|---|---|
| Fastest | time after the fastest finish | Off, within 12 h, within 1 day, within 2 days, or custom |
| Highest TE by a date | TE below the highest | Off, same TE, within 1 TE, within 2 TE, or custom |

- **Which routes** (`choosePreferFewer`): the counts card's rows, one per number of ascensions, with the instant answer's own times (`InstantRoute.vue`; until Oct 23, 2026 the rows used Check exactly's times once it had run). Among the rows with fewer ascensions than the best and inside the margin, the fewest ascensions wins; a tie on the count goes to the sooner route (Fastest) or the higher TE, then more to spare (Highest TE by a date).
- **Highest TE by a date** needs time to spare above 0: a route that only just misses, or makes it with none left, is not offered. "Same TE" is a margin of 0 TE.
- **What it says** (`preferFewerCopy`, `PreferFewerNote.vue`): the cost, then the saving, for example "About a day slower than the fastest (…), and 2 fewer ascensions: 2 fewer prestiges". Shifts are counted only when both routes' simulated ascensions kept their shifts, never guessed. The instant answer passes none (`shifts: null`), so since Check exactly was removed the note names ascensions and prestiges only. "Show the fastest instead ›" shows the best for now without changing the setting. When nothing fits, nothing is shown (the muted "No route with fewer ascensions is within …" line is hidden since Oct 26, 2026; its words are still in `preferFewerCopy`).
- **Defaults** (`PREFER_DEFAULTS`, since Oct 26, 2026): on for a screen the player has never set. Fastest to 490 TE (and any other target) is "within 12 h"; Highest TE by a date (Egg Day too) is "same TE". Until then the default was Off on both.
- **Stored** in localStorage under `aap-prefer-fewer-v2` (`PREFER_KEY`), one value per screen, and only the screen the player picks on is remembered, so the other keeps its default. It is kept in this browser only, not saved online.
- **One-time reset.** Before the defaults, picking on one screen also saved Off for the other, so a real Off could not be told apart from that. The old key `aap-prefer-fewer` is never read and is deleted (`dropOldPreferKeys`), so everyone starts from the new defaults once, including players who had picked Off.

## Try waiting before each prestige (`src/search/delays.ts`)

Added in release 4 (commits `d847cbed`, `f408e4bb`). A button on a finished Fast, Exact or Custom result, on request only (`WaitBeforePrestige.vue`): on Fastest under the result in `ChainSearchPanel.vue` (when no run is going and the route has more than one stop), on Highest TE by a date in the result card's extras (`DeadlinePanel.vue`). Until Oct 23, 2026 it sat under Check exactly on the instant card (commit `13b5c672` moved it). It prices one route, the result's best, with a wait of whole hours before each prestige, the old farm laying the egg it ended on meanwhile.

**Why.** Stops stay whole TE: a build's earnings and hatch rate grow 1.1x per whole TE, so stopping short of one always lost in the tests behind it. But a fresh build ends at its last sale's end however early it starts, so its first hours earn little while the old farm is at its peak. A wait of a few hours can finish sooner. It is also needle-sharp: the next waits along could lose a day or more when a later prestige landed on the wrong side of a sale. So waits are priced on the whole route, never chosen by a rule. The player-facing reasoning is on [[Why stops are whole TE]].

**What is computed** (`searchWaits`):

1. **One prestige at a time.** The route at once, then each prestige waited 1 to `maxHours` (24) whole hours with the others at once, in one batch. For each prestige: the best wait, its gain, and the needle warning, the worst loss within `near` (3) hours of it ("2 h later costs 40 h").
2. **Together.** Greedy is fooled (waiting after one stop can make the next ascension end sooner and the route later), so it runs coordinate descent on the whole route. It starts from the better of the best single wait and every winning single wait together, then sweeps each prestige's wait 0 to 24 h with the others held, in route order, for up to `passes` (2) passes or until a pass changes nothing.
3. Every set of waits is priced once (a cache), so the cost is bounded: `waitSearchBound`, at most (n-1) × 24 + 1 + passes × (n-1) × 25 + the risk windows, for n stops. The panel's title gives the estimate in ascensions (`waitSearchLegs`).

**How it is priced.** `chain.ts` takes `delays` (seconds before each prestige). The wait is credited the same way as a wait for the player's Awake hours, and the Awake hours then apply from the end of the wait; the memo key carries the waits before each step. The site uses the pool's `evaluateDelays`, which deals the wait sets round-robin so each worker simulates the part before the waits once. On the site it is priced with handoff `'hour'` (each fresh ascension on the next whole hour, as the table was simulated), on the player's Awake hours from Setup (`store.collectInputs`), with `store.workerBudget` workers.

**When a wait is suggested** (`waitVerdict`): only when it gains more than `WAIT_MIN_GAIN_SECONDS` (30 minutes) and the worst loss within `WAIT_RISK_HOURS` (2 h) either side is under `WAIT_RISK_RATIO` (3) times the gain. Otherwise the answer is "prestige as soon as you reach it", with why. Suggestions are clock times with the slip warning. When no Awake hours are set, or the shifts do not wait for them, a warning sits above the suggestions (`ANY_HOUR_WARNING`): waits priced at any hour usually lose once the shifts wait for real Awake hours. The commit message's one test: with the player's Awake hours, the best waits gained 44 minutes and a wait 2 h off cost 17-92 h; priced at any hour, the waits gained 8.9 h and lost all of it once the shifts waited for the Awake hours. One account, so take it as an example.

**CLI:** `--try-delays` with `--stages "197;222;247;285" --final 313` (one value per stop) prices one route the same way, with `--delay-max`, `--delay-near`, `--delay-passes`, `--singles-only`, `--egg-day` / `--by-date` for the spare at a date, and `--handoff now|hour` (default `now`, as the searches). It uses the same rule and words, and warns without `--sleep-from` / `--sleep-until`.

## Awake hours, No prestige days and Time off

Three kinds of "not now", each with one name in Setup (`YourSetup.vue`, the list under the Setup heading) and in the code. Setup words them as: **Awake hours**: on the virtue farm, but shifts and prestiges wait for them; the farm keeps laying while they wait. **No prestige days**: stay on virtue; a prestige waits for the next allowed time; shifts still happen. **Time off**: off the virtue farm, on the home farm, nothing earned on virtue; rebuild when you return.

### Awake hours (`src/auto/hold.ts`, `src/search/availability.ts`)

- A shift is done by hand, so a shift that falls outside the Awake hours waits until the player is back. The player is still on the virtue farm, so the farm keeps laying the egg it is on, and those eggs (and any TE they pass) count (`holdForPlayer`).
- A prestige waits for the hours too: the route evaluator starts the next ascension at the first moment inside them (`chain.ts`, `nextAvailable`).
- Only the search sets the hold (`src/search/leg.ts` `legContext`, `holdUntil`), so Single run, the manual planner, the precomputed tables and runs without Awake hours never use it. Details: [[Architecture]].

### No prestige days (`src/search/noPrestige.ts`)

Added Oct 24, 2026. In Setup, **No prestige days** (**Add days**, `TimeOffEditor.vue` `kind="noPrestige"`) lists whole local dates in the plan's time zone, typed like time off and turned into windows the same way (`timeOffWindows`). They reach the searches as `SearchInputs.noPrestige` (`src/search/types.ts`).

- **The rule** (`nextPrestigeAt`): the player stays on the virtue farm. A prestige that would land on one of these days waits for the next allowed moment: not on such a day, and inside the Awake hours when they are set. Shifts are not affected: they still happen on those days, inside the Awake hours.
- **Laying while held** (`creditedWaitSeconds`): a wait for the Awake hours alone is credited in full, as before. A wait that a no-prestige day made longer may be a day or more with the player away, so the farm lays only until its silos are full (`saveSiloSeconds` in `chain.ts`), and never less than the Awake hours' own part.
- **The first ascension** (`chain.ts`): when the plan starts on a no-prestige day, continuing the ascension in progress needs no prestige, so the first ascension is the sooner of continuing (or Continue my build-up) and a fresh start held to the next allowed time, with the farm laying meanwhile.
- `noPrestigeKey` adds them to saved-answer keys, so a setup without them keys as before.

### Time off (`src/search/timeOff.ts`, `src/search/chain.ts`)

- Whole local dates in the plan's time zone, from the start of the first day to the start of the day after the last (`SearchInputs.timeOff`).
- The player leaves the virtue farm (going to the home farm is a prestige). The ascension in progress ends when the time off begins and keeps the TE it reached. Nothing happens while away, and coming back is a complete rebuild toward the same stop. The rebuild starts with a prestige, so it is held to the Awake hours and the no-prestige days too.
- It is applied in the route evaluator, not the simulator: `chain.ts` splits an ascension into a `stopped` and a `restarted` part. A leg that cannot finish its build before the time off gains nothing, and the rebuild starts after it.

### Where each one counts

| Where | Awake hours | No prestige days | Time off |
|---|---|---|---|
| Fast, Exact, Custom (`chain.ts`), Highest TE by a date included | yes | yes | yes |
| Instant answer (`routeFinder.ts` `TailOptions`) | yes: each prestige waits, and table ascensions' shifts are held with "Works inside my awake hours" and held shifts on (`instantTail`) | yes (`prestigeHoldOf`) | no: the card says "Not in the instant answer's routes: your time off … Fast, Exact and Custom include them." |
| Prestige by (`prestigeBy.ts`) | yes | no: the card says "The “Prestige by” line doesn't know your no-prestige days; Fast, Exact or Custom do." | no |
| Single run | no hold (`hold.ts`) | not found in its code | carries a search's time-off cuts into a plan (`useAscensionGenerator.ts`) |
| My runs, the ascension the player is in | yes | yes | yes: the ascension ends when the time off starts and is built again after it |

**Saved online:** the Awake hours (start, end, days, and whether they are on), Time off and No prestige days (up to 16 stretches each) are part of the Setup saved with `/prefs` (see [[Collector]]), so another browser that enters the player ID has them. They are not stored with a followed route (see [[Architecture]]).

## Highest TE by a date

### The search (`src/search/deadline.ts`)

The score is the highest last stop reached by the date, with time to spare as the tie-break. A route's early ascensions take the same time whatever comes after, so trying many last stops costs one extra ascension each.

1. **Coarse pass.** Every shape on a grid, for each stop count. The step comes from `STEP_LADDER` and is raised to fit `DEFAULT_MAX_SHAPES = 3000`. The first stop is also tried at every TE up to 5 above current TE (`firstStopFine`).
2. **Bracketing the last stop**, for each shape (`bracketAll`). It starts near the best last stop found so far. While the route makes the date it steps up; while it misses, it steps down. Each step out doubles in size: a gallop starting at `max(1, step)`, or `max(4, step)` with `extend`. Once it has one route that makes it and one that misses, it halves the gap to the exact TE. All open shapes advance one round per batch. With `parallel` > 1, each shape gets several guesses a round.
3. **Pattern search** (`refine`, on unless false). From the best `refineFrom` (5) routes and the best of each count, every early stop moves by half the grid, a quarter, then 2, then 1 TE, re-bracketing each time, until nothing moves at 1 TE.

The search assumes that, for one shape, a higher last stop is never reached sooner. With `extend`, the last stop may leave its box: down to one above the last early stop, and up to `MAX_LAST_STOP = 490`. Priced routes are kept compactly in `PricedRoutes`, about 100 bytes each. Keeping whole results cost most of a gigabyte at 131,000 routes.

### Fast and Exact on Highest TE by a date (`src/search/simpleByDate.ts`)

For each count the instant answer has a route for, one box is centred on that route. Each early stop gets ±W at step 1, and the last stop is found by the bracketing above. The instant route itself is always tried too.

| Option | W per early stop (`widthForLevel`) | `maxSetsPerRow` | `maxSeconds` (typical 8-core) |
|---|---|---|---|
| Fast | 3 for ≤ 3 stops, 2 for 4-5, 1 for 6+ | 1,000 | 25 min |
| Exact | W + 1 | 5,000 | 2 h |
| `thorough` (not offered) | W + 2 | 20,000 | 8 h |

A box over `maxSetsPerRow` narrows until it fits, down to W = 0. Then the whole space narrows, largest box first, until the estimate is under `maxSeconds`. These are caps, not measurements. There is no one-more-or-fewer step here, because every count the instant answer has is already tried. Only one timed Fast or Exact Highest TE by a date run exists: 7 min for 1,184 routes on 19 workers (`analytics-2026-10-13.md`).

### No instant answer: Get a quick estimate (`src/search/autoWiden.ts`)

When the instant answer settles with none for the player's TE (below the table's lowest TE, or no table at all), the slot where it would be shows `NoInstantAnswer.vue`: "No instant answer below TE N." (or "No instant answer for your TE yet."). On Highest TE by a date it holds one button, `QUICK_ESTIMATE_LABEL` = **Get a quick estimate (about 10-15 min)**, which runs the same path as Run Fast or Run Exact with no instant answer (`DeadlinePanel.vue` `findWithoutInstant`). The card's line reads "A quick scan of 1 to 5 ascensions, then Fast and Exact near its best, held to about 15 min on this device. Stop keeps the best route so far." Fastest has no quick estimate of its own (its coarse scan was retired on Oct 12), so its card points to Highest TE by a date and says Fast and Exact still runs there, "starting from a route spaced out from your TE".

**Why.** Without an instant answer the boxes used to be centred on a guess fitted to the TE, each early stop ±3 TE or less. On one low-TE player's Fast run every early stop of the best route sat on the low edge of its box, so the real best was outside every box.

**What it runs**, in order, held to about `FALLBACK_BUDGET_SECONDS` (15 minutes) on the player's own machine:

| Step | What | Limits |
|---|---|---|
| 1. Quick scan | Every set of early stops on a wide grid, 1 to 5 ascensions (`QUICK_SCAN_MAX_STOPS`), the last stop bracketed to the exact TE: `deadline.ts` without boxes and with its fine pass off | `QUICK_SCAN_SHAPES` = 100 sets of early stops (250 until Oct 18). Skipped when an earlier Highest TE by a date answer for the same date, priced from within `CENTRE_TE_SLACK` = 3 TE of the save's TE, can centre the boxes |
| 2. Fast and Exact's search | One box per count, centred on the scan's best route for that count (`deadlineSuggest.ts` `suggestBase`, "answer") | Boxes sized to what is left of the 15 minutes (`nearbyBudgetSeconds`), never under `NEARBY_MIN_SECONDS` = 60 s |
| 3. Widening | While the best route sits on an edge of its box that can move (`bandCheck.ts` `findBandEdges`), that box is widened toward the edge (`widenEdges`) and run again; every other count keeps its best route | `AUTO_WIDEN_ROUNDS` = 1 round, at most `WIDEN_MAX_SETS` = 36 sets, and only when its estimate fits what is left (`roundFits`). Widen and run again under the answer goes further by hand |

Run waits for the instant answer to settle first (`awaitInstant`, at most 10 s). The run ends at no edge, no room to widen, the last round, no time left, a stop, a failed run, or another run starting. Each round keeps the best route so far (`betterRoute`). The status line says what it is doing, including how long the boxes were sized for (`afterScanStatus`).

**Measured** (commit `650a3fe8`, Oct 18, 2026, one test account's save lowered to TE 90, 100 and 115, Egg Day 2027, 5 workers, real worker threads in a test run): before these limits, the scan took 10-13 min, the search in boxes 22-25 min, and one widening round about 110 min (one box grown to about 1,100 sets, every box re-run). After, about 12 min in all at 5 workers, with best TE 197 / 203 / 211 against 198 / 203 / 211 before. Three starts on one account, so a small sample.

### After the run

- **One more TE hint** (`src/search/oneMoreTE.ts`). Shown when the run was stopped early, its boxes were narrow, or the best route sits on a box edge, and the time to spare is more than one more TE costs. The cost comes from, in order:
  - the run's own data: the best route's reach time minus the soonest route it priced to L - 1;
  - a measured table: about 51 h at TE 244, about 45 h at 332, interpolated, only between TE 235 and 345;
  - what the farm lays after the last stop.

  No source, no hint.
- **Edge warning** (`bandCheck.ts` `findBandEdges`). It names each stop of the best route that sits on the first or last value of its box while the box could have gone further. Since commit `56b1da10` (release 4) it is shown only for an edge that **Widen and run again** can actually move (`widenBandText` returns a box), so the first stop's floor at your TE + 1, the target and a neighbouring stop are hard limits, not warnings. When the run had no instant answer to start from, a line says so (`noInstantAnswerText`): "No instant answer for your TE yet, so this search started from a rough guess; Widen and run again is worth it." (or "a wider box may find a better route" when there is no edge to widen).
- **Simulate this plan** (`src/search/byDateSimulate.ts`). Hands the route, its plan start, its ascensions and the first-ascension setting to Single run (Classic; `NAMES.classic`, was Your plan). A build-up first ascension carries a note that Single run prices it as a fresh build or continue. The button's title is `SIMULATE_TITLE` in `src/lib/siteNav.ts`.

## Prestige by (experimental)

`src/search/prestigeBy.ts`, flag in `src/composables/usePrestigeBy.ts`. Off on the live hosts unless turned on in Setup › Experimental or with `?prestigeBy=1`. On by default on the beta host and local dev.

It works out how long the next prestige can wait before the answer gets worse:

1. **Estimate.** The prestige is moved h whole hours later, up to `HORIZON_HOURS = 192`. The farm keeps laying meanwhile, capped at what its silos hold. The routes the instant answer already found are re-priced on the precomputed table (`estimateProfile`).
2. **Confirm.** The first hour the estimate drops is confirmed with the route finder itself, at most `MAX_LOOKUPS = 4`.
3. **Show.** The line is shown when the next prestige is within 7 days (`SHOW_WITHIN_SECONDS`), or the window is under 48 h (`SHOW_WINDOW_SECONDS`).

The "by" time is a whole hour: one before the last start that keeps the answer. It does not know the no-prestige days (above).

A related tool: **Science › When should I start?** (`NAMES.start`, `#/science/start`) prices one route from every hour of the next week. Since release 4 How it works describes it as a Science tab offered before your first ascension, for coming back after a break. Neither it nor Prestige by searches every route from every later start.

## What a run's CSV records

Every search's CSV (the site's Download CSV, the CLI's `run.csv.gz` and `run-full.csv.gz`, and the CSV a send uploads) starts with `#` comment lines written by `metaLines` in `src/search/csv.ts`. Release 4 added:

- **`# searched: …`** and **`# ascensions: N-M; min gap: G`**, under the "routes priced" line (`searchedCsvLines`). They say what the run looked at, in the CLI's own box notation, for example `# searched: 195-197:2; 209-240:1; 230-260:1; last 300-320`. Tokens (`src/search/searched.ts` header): `lo-hi:step` per early stop in order; ` | ` starts a new set of boxes (Highest TE by a date runs one per count, `none` for one ascension); `last LO-HI` or `last up to HI` for Highest TE by a date's last stop, with ` (could go to 490)` when it could leave the box; `plus N instant answer sets`; `grid step S` (the quick scan); `range LO-HI:S` (Custom's range mode); `around A B C` (Fast or Exact on Fastest: the route it started from; the run details show it as "Fast or Exact around …"); `counts 4 5 6`; `routes: 8 instant answer, 3 earlier, 1 one TE lower` (older Light runs only). An older run has no such lines.
- **`# workers: …`** (Highest TE by a date only, commit `e32c3a9e`): the run's worker count over its life, from the run timeline (`runTimeline.ts` `workersSummary`), for example "19 from the start; 5 from …; 19 from …. 407 worker-hours over 23.7 h; never hidden". It is written only when the stored timeline is this run's, so an older result's CSV never takes a later run's workers. The diagnostics carry the same `workerHours`, `averageWorkers` and `routesPerWorkerHour`. Why: one long run dropped from 19 workers to 5 for three hours and back, and only the timeline knew; the diagnostics' `workers` was the count at the end.
- **No commas in the header's own words.** Numbers and Excel split a line at every comma, comment lines too, so since release 4 the fixed wording uses `;` and `·` instead (a spec checks every first-ascension line and both CSV kinds). Lines that carry the player's or the run's own data, such as a note, can still hold commas.

**Which rows each file has** (since Oct 26, 2026, with the leg spill; see [[Reliability]]):

- **Download CSV** (`CsvCard.vue`, and Highest TE by a date's button in its result row), the CLI's `--csv FILE`, `run.csv` (`--plain-csv`) and `run-full.csv.gz` are the full file: with a spill, one row per ascension for every route the run priced. Highest TE by a date's full file adds a third section with every priced route's legs, rows tagged `pricedleg` (`PRICED_LEG_ROW_TAG`). It says "One row per leg for every chain priced (the legs the run kept on disk as it went)." and, if the disk filled, "Leg detail on disk stopped early: …". The page's download starts with the UTF-8 BOM, like the site's other CSV downloads (`withBom`).
- **The CSV a send uploads** and the CLI's `run.csv.gz` have per-ascension rows for the top 20,000 routes (`DEADLINE_LEG_ROUTES`); every other route has its summary row with blank leg cells. On Fastest the send steps down to 5,000 routes, then none, when the gzipped file would be over the 64 MB upload limit (`fastestUploadCsv`).
- **Without a spill** (no private file storage, or another tab holds the file), every file has per-ascension rows only for the routes memory kept (the "Keep per-ascension detail for N fastest routes" setting). That file says "Blank per-leg cells mean the chain's leg detail was not kept: it is past the 'Keep per-ascension detail for N routes' limit (Setup > Memory) or it was replayed from a saved checkpoint. The total is still exact."
- Size, from the comment on `DEADLINE_LEG_ROUTES`: a leg row is about 200 bytes, so 20,000 routes are about 25 MB raw and about 1 MB gzipped. The CLI's help says the spill file is about the size of the plain CSV.

The same `searched` text goes into the submission and is shown in the run details as **What was searched** (`LeaderboardRunDetail.vue`, on My runs and the Leaderboard; "not recorded (older run)" when absent). See [[Collector]] for how the collector stores it.

## Measured costs

From `~/code/aaap-tools/analytics-2026-10-13.md` (the collector's Leaderboard data, 233 rows, read Oct 13). Visible-tab speeds:

| Workers | Routes/min (model) | Notes |
|---|---|---|
| 4 | about 50 | |
| 7 (8-core Mac) | about 70 | |
| 12 | about 100 | |
| 16 | about 125 | |
| 19 (20-thread PC) | about 140 | The one 20-thread box measured flattened past 12: 3 workers ≈ 62, 12 and 19 both 118-125 |

- **Model:** routes/min ≈ 17.1 × workers^0.66 × 1.03^ascensions. Least squares on log rate, over 17 clean October runs of 10 minutes or more, 8 accounts. R² 0.51, median absolute error 30%. September builds were about 15% slower.
- **Hidden tab:** 6-12 times slower. On one Edge/Windows carried-on run, hidden samples ran 10.6-20.6 routes/min against 109-133 visible. On Safari, 4 of 9 runs that report it lost 22-59% of wall time frozen.
- **Per level:**
  - Fast: 3 current runs on 8-core Macs, active 3.2 / 6.1 / 10.1 min.
  - Exact: clean median 13.5 min (31 runs, mostly 2-4 workers).
  - `thorough` (offered as Very high until Oct 22, 2026): 4 clean runs, 5.3-123 min.
  - Custom (then Exhaustive): clean median 21.6 min (58 runs), longest 511 min.
  - Highest TE by a date full sweeps on the 19-worker PC: about 210 routes/min (3 runs).
- **The site's typical-time text** (`EFFORT_NOTES[*].typicalTime`) comes from this model. Fast and `thorough` rest on very few runs.
- **Older than the shared build.** These speeds were measured before release 4 shared the build to C3 across targets (above), which made each ascension about twice as fast on the two long runs compared. How much a run gains depends on how many targets it tries from each start, so the table above is likely low for Highest TE by a date and big sweeps. It has not been re-measured.

## See also

[[Fast and Exact|Search nearby]] · [[Custom|Exhaustive]] · [[Highest TE by a date]] · [[Long runs]] · [[Reliability]] · [[Tables and the route finder]] · [[Architecture]] · [[Analytics and open questions]] · [[Technical overview]]
