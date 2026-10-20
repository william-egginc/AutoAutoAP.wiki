How each search level works in the code: what Light prices, the stages Nearby routes runs at Fast, Exact and Very high, how Exhaustive splits a box, how By a date finds the last stop to the exact TE, the release 4 additions (the quick estimate with no instant answer, big boxes, Prefer fewer ascensions, Try waiting before each prestige, what a CSV records), and what each of them costs.

This is the technical layer under [[Search nearby]], [[Exhaustive]], [[Highest TE by a date]] and [[Long runs]]. Paths are relative to `wasmegg/ascension-planner`. The search is a port of the staged recipe in `scripts/autoplan.py`. Measured numbers carry their source and sample. Treat everything from players' runs as a small sample.

## The words used here

- **route**: one list of stops ending at the target, e.g. `195 219 248 286 327 490`. Code calls it a chain (`number[]`, final included).
- **stop**: a TE you ascend at. Code calls it a checkpoint.
- **box**: a set of value lists, one per stop, that holds many routes (`bands` in code).
- **leg**: one ascension, the unit the simulator prices. A route of n stops is n legs.
- **shape** (By a date): the early stops of a route, everything but the last stop.

## Light (the stronger check alone)

Light is not a search. It runs by itself after Check exactly finishes, and only while no search is running (`components/auto/StrongerCheck.vue`, the `watch` on `exactStatus`, `exactDone`, `runBusy`). The level is remembered in localStorage under `aap-stronger-level` (`src/stores/stronger.ts`). An old stored value `around` reads as Fast.

What it prices, in order (`StrongerCheck.vue` `runAuto`):

1. **The instant answer's routes, ascending at once** (since 14 Oct, `src/search/lightAtOnce.ts`). Check exactly prices each fresh ascension on the next whole hour (`HandoffChoice` `'hour'`, `src/search/chain.ts`). Light prices the same routes with handoff `'now'`, on the player's hours and time off (`store.collectInputs`). `atOnceQueue` puts the lead (Check exactly's answer) first, then the counts table's other rows. `runAtOnce` prices the lead alone so its line paints first, then the rest, one route per worker (`workerOf: i % workers`, `piece: 1`).
2. **The player's earlier routes** (`src/search/strongerCheck.ts` `earlierRoutes`), at most `MAX_EARLIER = 6`, priced on the save loaded now. Order: the last search on this page, the account's board rows as My runs counts them (since 15 Oct 2026: `/mine` with this browser's owner code merged with `/all` rows that look like the account's from another browser or site, by account key and names; `readMyBoardRows` in `src/search/myBoardRows.ts`, 10 s timeout, `/all` reused for a minute after the board read it; `/mine` alone missed runs sent from another browser), saved searches or answers, then earlier Check exactly results. Stops already passed are cut off (`cutRoute`). Routes the instant answer already priced are skipped.
3. **By a date only, one TE lower** (`stepDown`). If the top instant route misses the date on the player's account, the route finder is asked again for the fastest routes to one TE lower (`STEP_DOWN_MAX = 2`, so two lower if needed). Earlier routes that miss get their last stop lowered by one or two (`lowerLastStops`).

Other details:

- **Pool:** one pool for the whole Light run, `Math.max(1, Math.min(store.workerBudget, 4))` workers (`lightPool`).
- **Better means:** a route has to finish at least `BETTER_BY_SECONDS = 60` s sooner to count. By a date, it needs a higher end TE that still makes the date, or the same TE with more to spare (`beats`).
- **What stops it:** a new instant answer, Check exactly starting, a search starting, or leaving the screen (the generation counter `autoGen` and `pool.terminate()`).
- **Hours:** there are no timed Light runs. Check exactly itself took a median of 45 s (20 instant-answer records, 10-13 Oct; middle half 31-79 s; one 84-minute outlier, almost certainly a hidden tab). Source: `analytics-2026-10-13.md`, part 2.
- **Hours runner-up (HOURS FIX B, commit `444c9728`, live with release 3).** When `isConstrained(store.availability) && store.deferShifts` (the player's hours on, shifts held for them), each row's `AtOnceItem` carries an `alt`: the table's pick when its runner-up won Check exactly, else `nextBest` over the count's `alternatives` (`src/search/hoursRunnerUp.ts`). `atOnceQueue` appends the alts after every row's own route, flagged `extra`, and `lookingText` names them ("next-best route"). `rowAtOnce` shows whichever of the two `beats` the other. With hours off there is no `alt` and nothing changes. See the next section for why.
- **Retired:** Refine. It was a small search within `RADIUS = 2` TE of each stop of the best route, capped at `REFINE_BUDGET_SECONDS = 600`. Its code is still in `strongerCheck.ts`, but the UI was retired on 12 Oct (comment in `StrongerCheckView.vue`). Nearby routes does that job now.

## Nearby routes (Fast, Exact, Very high)

### Effort tiers

`src/search/effort.ts` `EFFORT`. The code names are `quick`, `normal` and `thorough`. `normalizeEffort` reads the retired `balanced` as `normal`, which ran the same steps.

| Tier (site name) | `slices2` | `slices3` | `radius` | `radius3` | `countProbe` | `otherCounts` |
|---|---|---|---|---|---|---|
| `quick` (Fast) | false | false | 8 | 0 | false | true |
| `normal` (Exact) | true | false | 8 | 0 | true | false |
| `thorough` (Very high) | true | true | 8 | 6 | true | false |

`DEFAULT_EFFORT = 'quick'`. It was Exact until 9 Oct, when the maintainer asked for a fast default with the deeper levels one click away.

### Stages, in the order `runChainSearch` runs them

`src/search/driver.ts`. The stage label is the string the progress line shows. `lastCompletedStage` records the last stage that finished, which is what the answer is backed by.

| # | Stage label in code | Runs when | What it does |
|---|---|---|---|
| 4a | `stage 4a: solving the last stop` | always | `resolveLast`: every value for the last stop in a window of ±12 around it, step 1. The window widens by 12 (to at most ±36) only while the winner sits on an edge it can still move past. The centre never moves. The seed rides in this first sweep (`extra`), so it is not priced alone on one worker. |
| 4 | `stage 4: coordinate descent` | always | Up to 6 passes. Each pass moves every stop from `pin` to the second-last one, one at a time, ±`radius` (8). After any accepted move, the last stop is solved again. Stops early when a pass moves nothing. The last stop is left to `resolveLast`. |
| 4c | `stage 4c: other ascension counts` | Fast only (`otherCounts`) | Checks every other count inside the limits that the instant answer has a route for, plus one either side of the seed (`plannedCountChecks`, never below 2). Each starts from the instant answer's route at that count (`countSeeds`), or else a drop/insert of a neighbouring count's best (`neighbourStart`). Its last stop is solved; if it is then within 2 days of the leader (`OTHER_COUNT_CUTOFF_SECONDS`), it gets one descent pass. Then it walks outward while the edge count keeps winning. |
| 4d | `stage 4d: fine-tuning N ascensions` | Fast, only if another count won 4c | 5 more descent passes on the winning count, six in all, as the seed's count had. |
| 5 | `stage 5: exhaustive 2-D slices` | Exact, Very high | For each adjacent pair from `pin`, every combination at ±8 (17 × 17). The loop bound is `len - 2`, so the last adjacent pair is swept too, with its upper value capped at `maxLast`. Then the last stop is solved again. |
| 6 | `stage 6: exhaustive 3-D slices` | Very high | Each adjacent triple at ±`radius3` (6), 13 × 13 × 13, last triple first. There are `n - 2` triples, so four on a 7-ascension route. |
| 7 | `stage 7: prestige-count probe` | Exact, Very high | Candidates: drop one stop, or insert the midpoint of a gap (capped at `maxLast`), within `minCheckpoints`-`maxCheckpoints`. Each length is priced as one Cartesian product of the per-stop value sets, a superset of the candidates. A winner gets its last stop solved, then `stage 7b: re-polishing the new count` (3 descent passes). Repeats up to `max(1, maxLen - minLen)` rounds while the count keeps changing. |

**Not run any more: the coarse scan** (`src/search/coarse.ts` `findStartingChain`, `planCoarseGrid`). It priced a grid from current TE + 8 to `min(final - 100, current + 220)`, at step 15, coarsened by 5 until under 1,200 routes. A ladder rule then picked the count. It measured 12.0 and 8.6 days off the final answer on two accounts. Its checkbox was removed on 12 Oct (`ChainSearchPanel.vue` forces `store.findSeedFirst = false`), because the instant answer now gives the start. The store code path is still present.

**Stopping and nesting.** `shouldStop` is checked between batches, so the routes already handed to the workers finish first. Since release 4 every stopping button shows `STOPPING_NOTE` (`src/search/stopNote.ts`): "Stopping: finishing the routes already started (up to about a minute)." Its comment gives about 15 s mid-run, and a minute or more early in a run or on a phone. A stop returns the best route priced anywhere so far within the count limits (`noteBestSeen`, `ChainCache.bestSeen`), not only the current stage's best. Higher tiers are not strictly nested: Very high runs the triples before the count probe that Exact ends with. So a stopped Very high run holds the pairs' answer plus whatever the triples found, without the count check (header of `effort.ts`). `FOR_MATH_NERDS.md` calls the stages "strictly nested". The code comment is the more precise one.

**No pruning.** Prefix cost is not a safe bound, because a prefix that arrives later can arrive with a higher delivery rate and win. A branch-and-bound version pruned 0 of 69 routes on a real run (`driver.ts` header, `FOR_MATH_NERDS.md` §2).

### Why radius 8

A leg's build phase ends on a Research Sale end, Saturday 9:00 am Pacific. Sweeping one stop at step 1 gives falling runs of 3-5 values, separated by jumps of about +3.15 days. That was verified 462/462 over the fully swept prefixes of one 490 box (`SAWTOOTH_STATS`, `src/lib/charts/chainSearchMath.ts`). A replay of the search over a 4,913-route exhaustive box put the knee at radius 4 and exactness at 7, so the code uses 8 (`effort.ts`).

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
| Very high | 606 | 1,445 | 8,788 | 223 | 11,062 |

These match `FOR_MATH_NERDS.md` §3: Fast 606 (before 4c), Exact 2,274, Very high 11,062, of which 8,788 are triples (79%). The estimate is an upper bound, because descent stops once nothing moves.

- **Fast's extra counts:** each other count adds about 25 + 42 per movable stop + 2 × the route length. On 7 ascensions that is 249 (`estimateOtherCountChains` doc comment). The walk past the planned counts and the 4d polish are not in the estimate.
- **Real runs:** priced fewer than the estimate. Exact on 7 ascensions had a median of 1,869 (n = 7, range 1,295-2,260). Very high on 7 ascensions priced 5,200-10,300 (`analytics-2026-10-13.md`).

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
| Lock the first N stops | `pin` | 0 | Descent, slices and the probe start at index `pin`. In 4c, a count seed whose first `pin` stops differ is skipped. Moving the first stop re-simulates every later leg, so locking it is also the cheapest speed-up. |
| Last stop cap | `maxLast` | `final - 150` | `resolveLast` uses `top = min(maxLast, final - 2)` and clamps an out-of-range centre into the legal range. Without the clamp, a run once settled at 742.378 d while 741.500 d sat 31 TE lower. Measured optima are about 330 (main) and about 289 (alt) on 490, so this is a cap chosen from two observations. The store passes `maxLastOverride` when set. |
| Minimum gap | `minGap` | n/a | Exhaustive only, not Nearby routes. |

### Memo and prefix sharing

- **The prefix memo** (`src/search/chain.ts` `createChainEvaluator`). Each worker keeps a map keyed on the route prefix (`'195,219,248'`), holding each leg's summary and the `EngineState` the next leg starts from. Routes sharing a start share those legs. The memo is capped at `DEFAULT_MEMO_CAPACITY = 3000` entries; at the cap, the least recently used quarter is dropped in one pass. By a date sets its own capacity and `keepLast: false`.
- **Batches cut on whole prefix subtrees** (`src/search/batch.ts` `splitByPrefix`). The cut depth is the shallowest that gives at least as many groups as workers. Groups are dealt round-robin as whole subtrees. A batch uses at most `ceil(batch / MIN_CHAINS_PER_WORKER)` workers (2 routes each). Example from the comment: a 17-value sweep of one stop on a 6-leg route costs 2 + 17 × 4 = 70 leg simulations in one worker, against 17 × 6 = 102 spread over 17. A measured 6/12/17-way split of a 152-route batch differed by only 7.9%, and the perfectly balanced one was slowest.
- **The build to C3, shared across targets** (release 4, `legBuild` in `src/search/leg.ts`, commit `e76cd462`). The prefix memo shares whole legs. Inside a leg, the C1 to R1 build and C3's variants (99.5% of a leg's time, per the commit) do not depend on the leg's target, so each worker keeps its last `LEG_BUILD_CACHE` = 8 builds and reuses one for every target tried from the same start: each last stop By a date brackets, and each value a sweep gives the next stop. The key is everything the build reads (save, context, hours, start state and TE). Results are identical; details and timings on [[Architecture]].
- **The driver's own cache** (`ChainCache` in `driver.ts`). Every stage builds its sweep as one `run(groups)` call, a Cartesian product filtered to strictly increasing routes above current TE. Anything already priced is skipped. Failed routes are not cached as bad.

## Exhaustive (every route in the boxes you set)

- **Spaces** (`src/search/exhaustive.ts`). Either a pool (`buildPool` from `lo:hi:step`, then `exhaustiveChains`) or per-stop bands (`bandedChains`). `countChains` and `countBanded` (a DP) count routes without building them, so a box too big for memory is caught first. Choosing 6 stops from 185-390 at step 1 is C(206,6) ≈ 8.2 × 10¹⁰.
- **Minimum gap** (`exhaustiveChainsWithGap`, `bandedChains`). Skips routes where two stops in a row are closer than `minGap`. It does not apply to the last jump to the target. The panel's default is 0. A "Run this sweep" link from the Explorer defaults to 10 when it names no gap (`src/search/sweepRequest.ts`). `SMALLEST_MEASURED_GAP = 15`: the best 7-ascension route found on one account had gaps of 15.
- **Grid** (`src/search/grid.ts`). `gridIsComplete` and `gridStepLabel` tell the player what grid the box covers. The winner is only the best on that grid.
- **Order and chunking** (`chainSearch.ts` `buildChainsForSpec`, `startExhaustive`). Routes are `sortByPrefix`-ed so siblings sit together. They are priced in chunks of `max(pool.size × 2, 32)`, re-read every chunk because the worker count can change. The pool then splits each chunk by prefix subtree, so a worker gets a family of related routes. `× 2` rather than the CLI's `jobs × 8` keeps the progress counter and the stop check moving: at 19 workers, `× 8` was about two minutes per chunk.
- **Queue** (`src/search/sweepQueueRun.ts`). Several boxes run one after another. Each is its own run with its own saved progress and result, saved to the run library as it finishes. The queue rides in the running box's checkpoint, so a carry-on runs the rest.
- **Suggest a space** (`src/search/deadlineSuggest.ts` `routeSpace`, `spaceBySliders`, `stopsByWidth`). It centres on the instant answer's route for that count. Unmoved sliders size the box to the budget, preferring step 1 with at least ±5 TE. Sliders: `SPACE_WIDTHS = [3, 5, 8, 10, 15, 20, 30]` and `SPACE_STEPS = [1, 2, 3, 5, 10]`. The first stop is always tried at every TE. `exhaustive.ts` `suggestBands` holds the older fallbacks: the complete sweep at step 1 or 2 when it fits `SUGGESTION_CHAIN_BUDGET = 75,000`, else `MEASURED_BANDS` from 490-target corpus runs, used only for targets 420-560.
- **Suggested boxes are capped** (release 4, commit `84d6e2e5`). By a date's Exhaustive never suggests more than `MAX_SUGGESTED_SETS` = 20,000 sets of early stops (Suggest a space, the default box and the sliders; `cappedStopsByWidth` in `deadlineSuggest.ts`). Each set is about log2(span) + 2 routes, so that is about 80,000 routes, a few hours on a typical machine. Over the cap it keeps the ± and moves to the next coarser step (1, 2, 3, 5, 10, 15, 20, 30, 60) and says "Coarse steps so this stays small; narrow them where you want to look closer." Only if every later stop at its centre is still too many does the ± narrow. A box the player types is never capped. On Fastest's Exhaustive, moved sliders are held to the same route budget as unmoved ones, coarser steps first, with the same note (`spaceBySliders`). Why, from the comment: on a beta test at TE 93 with no instant answer, a 6-ascension suggestion at ±30 came out at about 57.7 million sets (about 230 million routes), and Find started it with no warning. With no instant answer the box is centred on the quick scan's best route for that count (`suggestBase`, "answer").
- **Estimate** (`src/search/speed.ts`). Seconds = routes × worker-seconds per route × `contention(workers)` ÷ workers. `contention` is flat to 9 workers, then +3% per extra worker. Worker-seconds come from this machine's own measured rate when there is one, else the board's median for that length, else `FALLBACK` (re-measured 7 Oct: 6 s for 2-3 ascensions, 5.5 for 4, 6.5 for 5, 7 for 6, 10 for 7, 9.5 for 8). The time left during a run (`src/search/sweepEstimate.ts`) uses only freshly priced routes, not replayed ones, over the last 12 minutes. It says "measuring" for the first 2 minutes.
- **Benchmark my PC** (`chainSearch.ts` `benchmarkMachine`). Prices the first `max(workers × 2, 32)` routes of the space as a throwaway run and stores the rate (`saveChainBenchmark`). A live run's first chunk replaces it.
- **Memo:** the default 3,000 entries per worker.
- **Big boxes** (release 4, `src/search/bigBox.ts`). One wording for the site and the CLI, so they cannot drift.
  - Above `BIG_BOX_ROUTES` (300,000 routes) the box gets a note under its estimate (`BigBoxNote.vue`, on Fastest's Exhaustive and By a date's): "Big box: N routes, about H hours on this computer (estimated from about R routes an hour on W workers, …)", then a pointer to the command line. It reuses the count and the estimate the screen already shows; with no estimate it says "many hours".
  - Above `BIG_BOX_CONFIRM_ROUTES` (100,000) starting the box asks once, with the note's words. Above `BIG_BOX_SECOND_CONFIRM_ROUTES` (500,000) it asks a second time after the first yes: "This is a very big box: about H hours. Are you sure?" A no to either starts nothing (`confirmBigBoxFlow`). Exactly 100,000 or 500,000 asks one time fewer.
  - On the site the dialog is `BigBoxConfirm.vue` (through `useBigBoxConfirm.ts`), with Cancel focused; Esc and a click outside are Cancel. Find, Find and submit, a sweep link's Start, a queue of boxes, and Widen and run again all go through it.
  - On the CLI (`scripts/siteRun.ts`, `cliConfirmBigBox`) it is `Continue? [y/N]`, once over the run's whole box (every queued box added up). `--yes` skips it, `--dry-run` never asks, and with no terminal to answer and no `--yes` it refuses (`CLI_NEEDS_YES`).

## Check exactly with hours on: the runner-up (`src/search/hoursRunnerUp.ts`)

Not a search, but it changes which route Check exactly reports, so it is listed here.

**Why.** The precomputed table behind the instant answer is simulated at any hour. With the player's hours on and each shift held (`store.deferShifts`, set whenever "Let me pick my hours" is switched on, `YourSetup.vue`), Joo's simulator holds the shifts inside each leg until the window (`src/auto/hold.ts`). The table cannot see that. The module header gives one case (an Oct 10 save, Egg Day, 7:00 am to 11:00 pm): per-route errors of 4 to 7 h, and the table's pick `161 198 224 248` had 10.4 h to spare on the account while the route the table ranked second, `161 198 218 248`, had 16.8 h. One example, not a measured rate. With the hold off, shifts go at once and only the prestige waits, which the instant answer's own estimate already includes, so nothing is done then (`hoursMoveShifts` in `InstantRoute.vue`).

**What it does** (`InstantRoute.vue` `runExact`, through `priceWithRunnerUps`):

| Step | Function | Rule |
|---|---|---|
| Pick the runner-up | `nextBest(pick, alternatives[k])` | First of the finder's other kept routes for count k (`FoundRoutes.alternatives`, By a date `dateAlternatives`) that is not the row's route |
| Price both | `routesToPrice` | Row's route plus the runner-up in one `price` call, one route per worker; about one extra exact route per count |
| Winner, Fastest | `exactWinner` | Runner-up only if it ends more than `BETTER_BY_SECONDS` (60 s) sooner; ties stay with the pick |
| Winner, By a date | `exactWinner` | Runner-up if it makes the date and the pick misses (`makes`), else higher end TE (`higher`), else same TE and over 60 s more to spare (`spare`) |
| Swap in | `withWinners` / `withPicks` | Fastest: the winner replaces `byAscensions[k]`; `best` stays the table's own. A check run again starts from the table's picks |
| Row note | `secondNote` | "A route the instant answer ranked second finishes sooner with your hours (its pick … is N days later)", or makes the date / reaches more TE / has more to spare |

By a date tries lower last stops for a count only when neither route makes the date (`hi > floor && !made && !altMade`). The winner leads the row, Simulate this plan, the timeline, the kept snapshot (`secondWins`) and Light. A muted line (`data-testid="hours-shifts-note"`) under each counts table says hours move shifts and that Check exactly decides. `instantFilters.ts` `atMostAscensions` now keeps the alternatives for the counts it keeps. Specs: `hoursRunnerUp.spec.ts`, `lightAtOnce.spec.ts`, `InstantRoute.hoursB.spec.ts`.

## Prefer fewer ascensions (`src/search/preferFewer.ts`)

Not a search: a setting in the instant answer's counts card on Fastest and By a date (`PreferFewerControl.vue`), added in release 4. With it on, the green box leads with the route with the **fewest ascensions** that is still within a margin of the best. It changes only which route the box shows. It never changes what is searched or priced, never Right now (except through the box's own Follow this route button), and Nearby routes, Exhaustive and Check exactly keep their own best.

| Screen | Margin is in | Ready-made choices (`FASTEST_PRESETS`, `DATE_PRESETS`) |
|---|---|---|
| Fastest | time after the fastest finish | Off, within 12 h, within 1 day, within 2 days, or custom |
| By a date | TE below the highest | Off, same TE, within 1 TE, within 2 TE, or custom |

- **Which routes** (`choosePreferFewer`): the counts card's rows, one per number of ascensions. After Check exactly has run, each row uses Check exactly's times (on Fastest a row it did not price is left out); before, the table's times. Among the rows with fewer ascensions than the best and inside the margin, the fewest ascensions wins; a tie on the count goes to the sooner route (Fastest) or the higher TE, then more to spare (By a date).
- **By a date** needs time to spare above 0: a route that only just misses, or makes it with none left, is not offered. "Same TE" is a margin of 0 TE.
- **What it says** (`preferFewerCopy`, `PreferFewerNote.vue`): the cost, then the saving, for example "About a day slower than the fastest (…), and 2 fewer ascensions: 2 fewer prestiges". Shifts are counted only when both routes' simulated legs kept their shifts (Check exactly's), never guessed. "Show the fastest instead ›" shows the best for now without changing the setting. When nothing fits, a muted line says "No route with fewer ascensions is within …".
- **Stored** in localStorage under `aap-prefer-fewer`, one value per screen; default Off on both.

## Try waiting before each prestige (`src/search/delays.ts`)

Added in release 4 (commits `d847cbed`, `f408e4bb`). A button under the instant answer's green box on Fastest and By a date, shown once Check exactly is done, on request only (`WaitBeforePrestige.vue`). It prices one route, the one the box shows (By a date: Check exactly's route), with a wait of whole hours before each prestige, the old farm laying the egg it ended on meanwhile.

**Why.** Stops stay whole TE: a build's earnings and hatch rate grow 1.1x per whole TE, so stopping short of one always lost in the tests behind it. But a fresh build ends at its last sale's end however early it starts, so its first hours earn little while the old farm is at its peak. A wait of a few hours can finish sooner. It is also needle-sharp: the next waits along could lose a day or more when a later prestige landed on the wrong side of a sale. So waits are priced on the whole route, never chosen by a rule. The player-facing reasoning is on [[Why stops are whole TE]].

**What is computed** (`searchWaits`):

1. **One prestige at a time.** The route at once, then each prestige waited 1 to `maxHours` (24) whole hours with the others at once, in one batch. For each prestige: the best wait, its gain, and the needle warning, the worst loss within `near` (3) hours of it ("2 h later costs 40 h").
2. **Together.** Greedy is fooled (waiting after one stop can make the next ascension end sooner and the route later), so it runs coordinate descent on the whole route. It starts from the better of the best single wait and every winning single wait together, then sweeps each prestige's wait 0 to 24 h with the others held, in route order, for up to `passes` (2) passes or until a pass changes nothing.
3. Every set of waits is priced once (a cache), so the cost is bounded: `waitSearchBound`, at most (n-1) × 24 + 1 + passes × (n-1) × 25 + the risk windows, for n stops. The panel's title gives the estimate in ascensions (`waitSearchLegs`).

**How it is priced.** `chain.ts` takes `delays` (seconds before each prestige). The wait is credited the same way as a wait for the player's hours, and the player's hours then apply from the end of the wait; the memo key carries the waits before each step. The site uses the pool's `evaluateDelays`, which deals the wait sets round-robin so each worker simulates the part before the waits once. On the site it is priced with handoff `'hour'`, as Check exactly prices, on the player's hours from Your setup (`store.collectInputs`), with `store.workerBudget` workers.

**When a wait is suggested** (`waitVerdict`): only when it gains more than `WAIT_MIN_GAIN_SECONDS` (30 minutes) and the worst loss within `WAIT_RISK_HOURS` (2 h) either side is under `WAIT_RISK_RATIO` (3) times the gain. Otherwise the answer is "prestige as soon as you reach it", with why. Suggestions are clock times with the slip warning. When no hours are set, or the shifts do not wait for them, a warning sits above the suggestions (`ANY_HOUR_WARNING`): waits priced at any hour usually lose once the shifts wait for real hours. The commit message's one test: with the player's hours, the best waits gained 44 minutes and a wait 2 h off cost 17-92 h; priced at any hour, the waits gained 8.9 h and lost all of it once the shifts waited for the hours. One account, so take it as an example.

**CLI:** `--try-delays` with `--stages "197;222;247;285" --final 313` (one value per stop) prices one route the same way, with `--delay-max`, `--delay-near`, `--delay-passes`, `--singles-only`, `--egg-day` / `--by-date` for the spare at a date, and `--handoff now|hour` (default `now`, as the searches). It uses the same rule and words, and warns without `--sleep-from` / `--sleep-until`.

## By a date

### The search (`src/search/deadline.ts`)

The score is the highest last stop reached by the date, with time to spare as the tie-break. A route's early legs take the same time whatever comes after, so trying many last stops costs one extra leg each.

1. **Coarse pass.** Every shape on a grid, for each stop count. The step comes from `STEP_LADDER` and is raised to fit `DEFAULT_MAX_SHAPES = 3000`. The first stop is also tried at every TE up to 5 above current TE (`firstStopFine`).
2. **Bracketing the last stop**, for each shape (`bracketAll`). It starts near the best last stop found so far. While the route makes the date it steps up; while it misses, it steps down. Each step out doubles in size: a gallop starting at `max(1, step)`, or `max(4, step)` with `extend`. Once it has one route that makes it and one that misses, it halves the gap to the exact TE. All open shapes advance one round per batch. With `parallel` > 1, each shape gets several guesses a round.
3. **Pattern search** (`refine`, on unless false). From the best `refineFrom` (5) routes and the best of each count, every early stop moves by half the grid, a quarter, then 2, then 1 TE, re-bracketing each time, until nothing moves at 1 TE.

The search assumes that, for one shape, a higher last stop is never reached sooner. With `extend`, the last stop may leave its box: down to one above the last early stop, and up to `MAX_LAST_STOP = 490`. Priced routes are kept compactly in `PricedRoutes`, about 100 bytes each. Keeping whole results cost most of a gigabyte at 131,000 routes.

### The Nearby levels on By a date (`src/search/simpleByDate.ts`)

For each count the instant answer has a route for, one box is centred on that route. Each early stop gets ±W at step 1, and the last stop is found by the bracketing above. The instant route itself is always tried too.

| Level | W per early stop (`widthForLevel`) | `maxSetsPerRow` | `maxSeconds` (typical 8-core) |
|---|---|---|---|
| Fast | 3 for ≤ 3 stops, 2 for 4-5, 1 for 6+ | 1,000 | 25 min |
| Exact | W + 1 | 5,000 | 2 h |
| Very high | W + 2 | 20,000 | 8 h |

A box over `maxSetsPerRow` narrows until it fits, down to W = 0. Then the whole space narrows, largest box first, until the estimate is under `maxSeconds`. These are caps, not measurements. There is no one-more-or-fewer step here, because every count the instant answer has is already tried. Only one timed Nearby By a date run exists: 7 min for 1,184 routes on 19 workers (`analytics-2026-10-13.md`).

### No instant answer: Get a quick estimate (`src/search/autoWiden.ts`)

When the instant answer settles with none for the player's TE (below the table's lowest TE, or no table at all), the slot where it would be shows `NoInstantAnswer.vue`: "No instant answer below TE N." (or "No instant answer for your TE yet."). On By a date it holds one button, `QUICK_ESTIMATE_LABEL` = **Get a quick estimate (about 10-15 min)**, which runs the same path as Find on Nearby routes with no instant answer (`DeadlinePanel.vue` `findWithoutInstant`). Fastest has no quick estimate of its own (its coarse scan was retired on 12 Oct), so its card points to Highest TE by a date; Nearby routes on Fastest still runs, from a route spaced out from the TE.

**Why.** Without an instant answer the boxes used to be centred on a guess fitted to the TE, each early stop ±3 TE or less. On one low-TE player's Fast run every early stop of the best route sat on the low edge of its box, so the real best was outside every box.

**What it runs**, in order, held to about `FALLBACK_BUDGET_SECONDS` (15 minutes) on the player's own machine:

| Step | What | Limits |
|---|---|---|
| 1. Quick scan | Every set of early stops on a wide grid, 1 to 5 ascensions (`QUICK_SCAN_MAX_STOPS`), the last stop bracketed to the exact TE: `deadline.ts` without boxes and with its fine pass off | `QUICK_SCAN_SHAPES` = 100 sets of early stops (250 until 18 Oct). Skipped when an earlier By a date answer for the same date, priced from within `CENTRE_TE_SLACK` = 3 TE of the save's TE, can centre the boxes |
| 2. Nearby routes | One box per count, centred on the scan's best route for that count (`deadlineSuggest.ts` `suggestBase`, "answer") | Boxes sized to what is left of the 15 minutes (`nearbyBudgetSeconds`), never under `NEARBY_MIN_SECONDS` = 60 s |
| 3. Widening | While the best route sits on an edge of its box that can move (`bandCheck.ts` `findBandEdges`), that box is widened toward the edge (`widenEdges`) and run again; every other count keeps its best route | `AUTO_WIDEN_ROUNDS` = 1 round, at most `WIDEN_MAX_SETS` = 36 sets, and only when its estimate fits what is left (`roundFits`). Widen and run again under the answer goes further by hand |

Find waits for the instant answer to settle first (`awaitInstant`, at most 10 s). The run ends at no edge, no room to widen, the last round, no time left, a stop, a failed run, or another run starting. Each round keeps the best route so far (`betterRoute`). The status line says what it is doing, including how long the boxes were sized for (`afterScanStatus`).

**Measured** (commit `650a3fe8`, 18 Oct 2026, one test account's save lowered to TE 90, 100 and 115, Egg Day 2027, 5 workers, real worker threads in a test run): before these limits, the scan took 10-13 min, Nearby routes 22-25 min, and one widening round about 110 min (one box grown to about 1,100 sets, every box re-run). After, about 12 min in all at 5 workers, with best TE 197 / 203 / 211 against 198 / 203 / 211 before. Three starts on one account, so a small sample.

### After the run

- **One more TE hint** (`src/search/oneMoreTE.ts`). Shown when the run was stopped early, its boxes were narrow, or the best route sits on a box edge, and the time to spare is more than one more TE costs. The cost comes from, in order:
  - the run's own data: the best route's reach time minus the soonest route it priced to L - 1;
  - a measured table: about 51 h at TE 244, about 45 h at 332, interpolated, only between TE 235 and 345;
  - what the farm lays after the last stop.

  No source, no hint.
- **Edge warning** (`bandCheck.ts` `findBandEdges`). It names each stop of the best route that sits on the first or last value of its box while the box could have gone further. Since commit `56b1da10` (release 4) it is shown only for an edge that **Widen and run again** can actually move (`widenBandText` returns a box), so the first stop's floor at your TE + 1, the target and a neighbouring stop are hard limits, not warnings. When the run had no instant answer to start from, a line says so (`noInstantAnswerText`): "No instant answer for your TE yet, so this search started from a rough guess; Widen and run again is worth it." (or "a wider box may find a better route" when there is no edge to widen).
- **Simulate this plan** (`src/search/byDateSimulate.ts`). Hands the route, its plan start, its legs and the first-ascension setting to Single run (Classic; `NAMES.classic`, was Your plan). A build-up first leg carries a note that Single run prices it as a fresh build or continue. The button's title is `SIMULATE_TITLE` in `src/lib/siteNav.ts`.

## Prestige by (experimental)

`src/search/prestigeBy.ts`, flag in `src/composables/usePrestigeBy.ts`. Off on the live hosts unless turned on in Your setup › Experimental or with `?prestigeBy=1`. On by default on the beta host and local dev.

It works out how long the next prestige can wait before the answer gets worse:

1. **Estimate.** The prestige is moved h whole hours later, up to `HORIZON_HOURS = 192`. The farm keeps laying meanwhile, capped at what its silos hold. The routes the instant answer already found are re-priced on the precomputed table (`estimateProfile`).
2. **Confirm.** The first hour the estimate drops is confirmed with the route finder itself, at most `MAX_LOOKUPS = 4`.
3. **Show.** The line is shown when the next prestige is within 7 days (`SHOW_WITHIN_SECONDS`), or the window is under 48 h (`SHOW_WINDOW_SECONDS`).

The "by" time is a whole hour: one before the last start that keeps the answer.

A related tool: **Science › When should I start?** (`NAMES.start`, `#/science/start`) prices one route from every hour of the next week. Since release 4 How it works describes it as a Science tab offered before your first ascension, for coming back after a break. Neither it nor Prestige by searches every route from every later start.

## What a run's CSV records

Every search's CSV (the site's Download CSV, the CLI's `run.csv.gz`, and the CSV a send uploads) starts with `#` comment lines written by `metaLines` in `src/search/csv.ts`. Release 4 added:

- **`# searched: …`** and **`# ascensions: N-M; min gap: G`**, under the "routes priced" line (`searchedCsvLines`). They say what the run looked at, in the CLI's own box notation, for example `# searched: 195-197:2; 209-240:1; 230-260:1; last 300-320`. Tokens (`src/search/searched.ts` header): `lo-hi:step` per early stop in order; ` | ` starts a new set of boxes (By a date runs one per count, `none` for one ascension); `last LO-HI` or `last up to HI` for By a date's last stop, with ` (could go to 490)` when it could leave the box; `plus N instant answer sets`; `grid step S` (the quick scan); `range LO-HI:S` (Exhaustive's range mode); `around A B C` (Nearby routes on Fastest: the route it started from); `counts 4 5 6`; `routes: 8 instant answer, 3 earlier, 1 one TE lower` (Light). An older run has no such lines.
- **`# workers: …`** (By a date only, commit `e32c3a9e`): the run's worker count over its life, from the run timeline (`runTimeline.ts` `workersSummary`), for example "19 from the start; 5 from …; 19 from …. 407 worker-hours over 23.7 h; never hidden". It is written only when the stored timeline is this run's, so an older result's CSV never takes a later run's workers. The diagnostics carry the same `workerHours`, `averageWorkers` and `routesPerWorkerHour`. Why: one long run dropped from 19 workers to 5 for three hours and back, and only the timeline knew; the diagnostics' `workers` was the count at the end.
- **No commas in the header's own words.** Numbers and Excel split a line at every comma, comment lines too, so since release 4 the fixed wording uses `;` and `·` instead (a spec checks every first-leg line and both CSV kinds). Lines that carry the player's or the run's own data, such as a note, can still hold commas.

The same `searched` text goes into the submission and is shown in the run details as **What was searched** (`LeaderboardRunDetail.vue`, on My runs and the Leaderboard; "not recorded (older run)" when absent). See [[Collector]] for how the board stores it.

## Measured costs

From `~/code/aaap-tools/analytics-2026-10-13.md` (collector board, 233 rows, read 13 Oct). Visible-tab speeds:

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
  - Very high: 4 clean runs, 5.3-123 min.
  - Exhaustive: clean median 21.6 min (58 runs), longest 511 min.
  - By a date full sweeps on the 19-worker PC: about 210 routes/min (3 runs).
- **The site's typical-time text** (`EFFORT_NOTES[*].typicalTime`) comes from this model. Fast and Very high rest on very few runs.
- **Older than the shared build.** These speeds were measured before release 4 shared the build to C3 across targets (above), which made each leg about twice as fast on the two long runs compared. How much a run gains depends on how many targets it tries from each start, so the table above is likely low for By a date and big sweeps. It has not been re-measured.

## See also

[[Search nearby]] · [[Exhaustive]] · [[Highest TE by a date]] · [[Long runs]] · [[Reliability]] · [[Tables and the route finder]] · [[Architecture]] · [[Analytics and open questions]] · [[Technical overview]]
