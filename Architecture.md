# Architecture

How the planner is put together: Joo's simulator underneath, the AutoAutoAP search layer on top, the workers, the precomputed table behind the instant answer, and the collector. Paths are relative to `wasmegg/ascension-planner` unless they start with `lib/`.

This is an unofficial fan tool, built on Joo's Auto Ascension Planner and the wasmegg tools, and not affiliated with Auxbrain.

## Two layers: whose code is whose

The repo is a fork of `wasmegg-carpet/egg` (Carpet's fork of the original `fanaticscripter/egg`). The planner README says the tool "is built on **Joo's Auto Ascension Planner** (the simulator) and the **wasmegg tools** by **Carpet**", and that upstream is `wasmegg-carpet/egg`, whose `ascension-planner` branch carries Joo's planner, merged in (`README.md`, the opening and "Repo map and branches").

What `git log` and `git log --diff-filter=A` show:

| Layer | Directories | Origin |
|---|---|---|
| Engine | `src/engine/` (`compute.ts`, `simulate.ts`, `apply/`, `adapter.ts`, `types.ts`) | Upstream. Came in with the original planner merge on Feb 28, 2026 (`b2366be6`, Joo's PR #477). Since then nearly all commits are Joo's. |
| Auto Ascension Planner | `src/auto/` (`ascension.ts`, `shifts/*`, `useAscensionGenerator.ts`, `te-thresholds.ts`, `export.ts`, `loadout/`, ...) | Joo's. Added May 26, 2026 (`PLAN.md`, `AGENT.md`, `IMPLEMENTATION.md` are his design notes). Joo has 78 non-merge commits to `src/auto` and `src/engine`; AutoAutoAP has about 12, plus the conflict resolutions in its merge commits. His planner is merged up to upstream `39261255` (merge `905333b2`, Oct 21, 2026). |
| Single run UI (Joo's Classic planner) | `src/stores/autoPlanner.ts`, `src/components/auto/AutomaticPlanner.vue`, `AutoLoadoutEditor.vue`, the manual planner | Upstream. The site shows Joo's Classic planner as **Single run** (`NAMES.classic`; called Your plan until Oct 15, 2026). This page calls it Single run. Since the Oct 21 merge it includes Joo's artifacts-and-stones editor (`AutoLoadoutEditor.vue`, `src/auto/loadout/`, `SimulationContext.loadoutInputs`). The search layer does not set `loadoutInputs`, so searches read the gear from the save. |
| AutoAutoAP's hooks into the simulator | `src/auto/hold.ts`, `src/auto/buildUp.ts`, `src/auto/lowTeOpening.ts`, plus small edits (below) | AutoAutoAP, Oct 2026. |
| Search layer | `src/search/`, `src/stores/chainSearch.ts`, `src/stores/stronger.ts`, `src/stores/follow.ts`, `src/lib/searchOption.ts`, `src/lib/follow*.ts`, `src/workers/chainSearch.*`, `src/workers/routeFinder.*` | AutoAutoAP. The first commit is `0527db42` (Sep 10, 2026, subject `chain search over prestige checkpoints`). Upstream's own route tools (Joo's Chain Finder and Table Builder tabs) were left out of the Oct 21 merge, so this build has neither. |
| Table generator and CLI | `scripts/precompute.ts`, `scripts/fastsearch.ts`, `scripts/siteRun.ts`, `scripts/node-*.ts`, `vite.search.config.ts` | AutoAutoAP. |
| Collector | `collector/` (Cloudflare Worker: `worker.js`, `watch.js`, `wrangler.toml`, `migrations/`) | AutoAutoAP. First commit `f0dc5392` (Sep 13, 2026). |

### How the search relates to the planner's own simulator

The search does not have its own model of the game. Each ascension (`leg` in code) is simulated by Joo's code, called the same way the Auto Planner tab calls it. `src/search/leg.ts` says so:

> The call sequence -- `runUntilShift('C3')` once, then `runC3Variants`, then `runAscensionFromC3Variant` per surviving variant, then the app's own `pickVariant` -- is deliberately identical, because the whole point of the exercise is that the search scores chains with the SAME code path the Auto Planner tab does. Any divergence here is a bug, not an optimisation.

The one structural change: Joo's code reads its inputs from Pinia (`getSimulationContext()`, `createBaseEngineState()` in `src/engine/adapter.ts`), and a Web Worker has no Pinia. So `src/search/types.ts` defines `SearchInputs`, which the store resolves once on the main thread (`chainSearch.ts` `collectInputs()`) and posts to each worker. Everything the simulation itself calls is already Pinia-free (`src/stores/chainSearch.ts` header).

Measured cost, from the `leg.ts` header: about 2.5 s per ascension on a 20-core Windows box through the CLI, so a 6-ascension route is about 15 s. `runC3Variants` (in particular `evaluateStones` inside it) is the hotspot.

### The build to C3, shared across targets (release 4)

Since commit `e76cd462` (Oct 16, 2026), a worker keeps the fresh build it just made and reuses it for the next ascension from the same start (`legBuild` in `src/search/leg.ts`). A fresh ascension is the C1 to R1 build, then C3's sale variants, then each variant's K3 to H2 tail to its target. The commit message puts the build and the variants at 99.5% of an ascension's time, and none of it reads the target. Before this, every target tried from one start (each last stop the Highest TE by a date search brackets, each value a sweep gives the next stop) simulated the build again.

- **Cache:** `LEG_BUILD_CACHE` = 8 builds per worker, least recently used dropped first. The key (`legBuildKey`) is everything the build reads: the save by identity, the rest of the `SimulationContext` by value, the player's Awake hours and `deferShifts`, the start TE and the start state.
- **Why the hits come in a row:** The Highest TE by a date search already sends a set of early stops back to the worker that priced it, with each new last stop (`src/search/stickyDealer.ts`), and other searches cut their batches on whole prefix subtrees (`src/search/batch.ts` `splitByPrefix`). So the targets tried from one start reach the same worker one after another.
- **Kept small:** each build action carries a whole state (about 22 MB as JSON for one build). Only the shifts and the waits held for the player are kept (`keptActions`), on every ascension, shared or not, so the two paths cannot differ. The tail clones the state it resumes from, so a shared build is never changed by one target and read by the next.
- **Simulator untouched:** no edit to `src/engine` or `src/auto`, so `SIM_VERSION` and `SIM_SOURCE_HASH` stayed as they were. `setLegBuildSharing(false)` turns it off for the specs that compare the two; `legBuildStats()` counts hits and misses.
- **Measured** (commit message, one test account's Oct 10 save, one Mac laptop): one start with 6 targets went from 50.6 s to 7.1 s, and 3 targets from 11.0 s to 3.7 s, every ascension identical as JSON (`leg.shareBuild.save.spec.ts`, which runs only with `AAP_SLOW_SPECS=1`). A CLI Highest TE by a date run over a small fixed box with 3 jobs went from 171 s to 49 s wall clock, with peak memory unchanged and the same `run.csv` apart from its generated time.
- **On the Leaderboard** (commit `e32c3a9e`, two long Highest TE by a date Custom runs (then called Exhaustive) on one 19-worker PC, one before the change and one after, on different boxes): 947 routes and 1,948 ascensions per worker-hour with sharing, against 768 and 983 without. Each ascension was about twice as fast; routes were only 23% faster because the box with sharing needed 2.06 ascensions per route against 1.28. Two runs, so treat it as one data point each.

## Layer diagram

```
                       Player's browser (Vue 3 + Pinia)
 +--------------------------------------------------------------------------------+
 |  UI: components/auto/*  (InstantRoute.vue, SearchPanel.vue, StrongerBox.vue,   |
 |      LongerRouteHint.vue, ChainSearchPanel.vue, InsanePanel.vue,               |
 |      DeadlinePanel.vue, ...)                                                   |
 +--------------------------------------------------------------------------------+
 |  Stores:  stores/chainSearch.ts (runs, pool, persistence, sends)               |
 |           stores/stronger.ts (Fast or Exact level)  stores/autoPlanner.ts      |
 |           stores/follow.ts (followed route)  stores/initialState.ts (save)     |
 +--------------------------------------------------------------------------------+
 |  AUTOAUTOAP SEARCH LAYER  src/search/*  (pure TS: page, workers and Node)      |
 |   driver.ts  effort.ts  exhaustive.ts  deadline.ts  strongerCheck.ts           |
 |   noPrestige.ts  chain.ts (prefix memo)  leg.ts (one ascension)                |
 |   routeFinder.ts  precomputedLeg.ts  precomputedTable.ts  tableBuild.ts        |
 |   availability.ts  timeOff.ts  milestones.ts  firstAscension.ts  rules.ts      |
 |   persistence.ts  submission.ts  csv.ts  instantRecord.ts  simVersion.ts ...   |
 |   autoWiden.ts  preferFewer.ts  delays.ts  bigBox.ts  searched.ts  cliHeap.ts  |
 +----------------------------+---------------------------------------------------+
 |  Worker pools              |  routePool.ts -> workers/routeFinder.worker.ts     |
 |  (search/pool.ts,          |     (each holds a decoded table, does the route    |
 |   search/routePool.ts)     |      finder's heavy steps)                         |
 |                            |  pool.ts -> workers/chainSearch.worker.ts          |
 |                            |     (stateful: SearchInputs + prefix memo; prices  |
 |                            |      routes with the full simulator)               |
 +----------------------------+---------------------------------------------------+
 |  AUTOAUTOAP HOOKS (in src/auto, inside the simulator hash):                    |
 |   hold.ts (Awake hours)            buildUp.ts (Continue my build-up)           |
 |   lowTeOpening.ts (opening switch: PR 717 rounds/v2)  C3Params.stayOnCuriosity|
 +--------------------------------------------------------------------------------+
 |  JOO'S SIMULATOR  src/auto/* (ascension.ts, shifts/c1..h1, te-wait,            |
 |                   useAscensionGenerator.ts)  +  src/engine/* (compute, apply)  |
 +--------------------------------------------------------------------------------+
 |  lib/ (workspace package: proto, artifacts, colleggtibles, API)                |
 +--------------------------------------------------------------------------------+
            |  fetch tables (public/precompute/*.bin[.gz], tables.json)
            |  POST /submit, /csv, /csvd, /instant, /hide, /claim, /v;
            |  /watch; GET/PUT /follow, GET/PUT /prefs, GET/PUT /answers
            v
 +----------------------------------+     +------------------------------------+
 | Static site (dist/), tables      |     | collector/ (Cloudflare Worker, KV; |
 | built offline by                 |     | D1 for /watch, /follow, /prefs,    |
 | scripts/precompute.ts            |     | /v): rows, CSVs, instant records,  |
 |                                  |     | followed routes, choices, Setup    |
 +----------------------------------+     +------------------------------------+
```

The same `src/search` code also runs under Node for the CLI: `vite.search.config.ts` bundles `scripts/fastsearch.ts` and the worker into `dist-search/`, and `scripts/siteRun.ts` drives the real `chainSearch` store with the browser's worker module on Node worker threads (`README.md`, "The command line (`fastsearch`)").

## Where AutoAutoAP hooks into the simulator

All of these live in `src/auto` or `src/engine`, so all of them are covered by the simulator hash (see "SIM_VERSION" below).

### Awake hours: `src/auto/hold.ts`

- The hook is an optional field on Joo's context: `SimulationContext.holdUntil?: (unixSeconds) => number` (`src/engine/types.ts`).
- Only the search sets it: `src/search/leg.ts` `legContext()` adds `holdUntil: t => nextAvailable(t, hours)` when the player has set Awake hours (`inputs.availability` with `deferShifts`, and `isConstrained()`). The manual planner, Single run, the precomputed tables and every run without Awake hours never reach the code (`hold.ts` header).
- `holdForPlayer(state, context, startTime, elapsedSeconds, toEgg)` runs before each egg shift. If the player is not around, the shift waits and the farm keeps laying the egg it is on: eggs, TE and the bank's offline earnings are all credited. It records the wait as a `wait_for_te` action marked `heldForPlayer: true`.
- Called from `ascension.ts` (each visit of the opening in `continueOpening`, `runUntilShift`, `runAscension`, which `runAscensionFromC3Variant` goes through, and `runContinueCurrent`), from `buildUp.ts`, and from `search/leg.ts` before C3's shift. A hold before a shift that is then dropped (it bought nothing) is dropped with it. `heldSecondsOf()` adds the waits up.
- The Oct 21, 2026 merge took Joo's restructured `ascension.ts` and put these calls back into it. Before that they sat in the older `ascension.ts` and in `lowTeOpening.ts`.
- The design comment states the limit: inside the build phase the farm is credited at its rate at that moment and does not grow while held, so a hold there is "if anything, slightly under-credited".
- The schedule model itself (sleep is one preset of a weekly calendar) is `src/search/availability.ts` and `availabilitySchedule.ts`. The instant answer's "Works inside my awake hours" filter is done by the route finder (`routeFinder.ts` `FindOptions.hours`).

A prestige waits for the Awake hours too, but that is the route evaluator's doing, not the hook's: `chain.ts` starts the next ascension at the first moment inside the hours (`nextAvailable`), or past the no-prestige days when they are set (`nextPrestigeAt`).

This is different from Time off (off the virtue farm, on the home farm), which ends the ascension when it starts and credits nothing while away, and from No prestige days (the player stays on virtue; shifts still happen and only a prestige waits). All three are compared on [[Searches in detail]].

### "Continue my build-up": `src/auto/buildUp.ts`

- Added Oct 10, 2026 (`0059d471`). It runs the standard build (C1 to R1, then C3 on) from the farm in the save, part-way through an ascension, instead of from a fresh prestige.
- Each step is first tried in place, on the egg the farm is on, without a shift. If its purchases take at most `IN_PLACE_SECONDS` (1800 s), they are kept and the shift is dropped (no reset, no soul-egg cost). Otherwise the step runs as the standard build runs it, shift and all.
- C1 only runs on a farm still in C1 (`stillInC1()`: one starter hab, one starter vehicle). K1/I1 order is fixed (K1 then I1).
- `runBuildUpUntilC3()` returns a `BuildUpPre` that plugs into `runC3Variants` and `runAscensionFromC3Variant`, as `runUntilShift(.., 'C3')` does for a fresh build.
- The search side is `src/search/leg.ts` (`buildUpBuild()`, cached per run and plan start; `buildUpTailParams()` for the instant answer's first ascensions) and `src/search/instantFirstLegs.ts`.
- Single run has no Continue my build-up. A route whose first ascension was a build-up is passed to it as is, and Single run prices that ascension as a fresh build or a continue (`src/search/byDateSimulate.ts`).

### The C3 `stayOnCuriosity` parameter

- Where: `C3Params.stayOnCuriosity?: boolean` in `src/auto/shifts/c3.ts`, added by the same commit as `buildUp.ts` (`0059d471`). `runC3Variants(..., base)` passes it to every `runC3` call.
- What it does: C3's step 1 normally shifts to Curiosity. With `stayOnCuriosity` and a farm already on Curiosity, C3 skips the shift and only syncs the research sale (`syncResearchSale`). The reason, from the comment: "a shift resets the farm's chickens and cash, and a player already on Curiosity has no reason to shift". A farm on any other egg shifts as usual.
- Who sets it: only `src/search/leg.ts` `buildUpBuild()`, from `BuildUpPre.stayOnCuriosity` (true when the build-up ends on Curiosity). When it is false, leg.ts first holds for the player before C3's shift.
- Status: AutoAutoAP's, not upstream. The default is `false`, so every fresh build (Single run, the tables, the search) still shifts exactly as before. Nothing in the code refers to an upstream PR for it, unlike the opening rounds (PR 717, below).

### The opening switch: `src/auto/lowTeOpening.ts`

Since the Oct 21, 2026 merge of Joo's planner (upstream `39261255`, merge `905333b2`), every fresh build opens the same way, at any TE:

1. **One capped first pass** (Joo's): C1 (research, 30 min), K1 (vehicles), I1 (habs, capped at `I1_TIME_LIMIT_SECONDS` = 4 h, `shifts/i1.ts`). This is `runC1K1I1Segment` in `ascension.ts`. If the habs are maxed after it, that pass is the opening.
2. **If not, the opening switch decides** (`openingFallback(context)`, default `DEFAULT_OPENING_FALLBACK`):
   - `'rounds'` (the default): PR 717's rounds (`c6a8e406`, "cki cki start") continue from the first pass. More C1, K1, I1 rounds, each I1 capped at 4 h, until an I1 ends with every hab a Chicken Universe (`continueOpeningRounds`). `MAX_OPENING_ROUNDS` = 10 is a backstop, and that round's I1 is uncapped, so the opening always ends with maxed habs.
   - `'v2'`: Joo's own fallback (`1571a70a`). The first pass is thrown away and eight two-round openings (CKI or CIK, twice, with a 30-minute or 4-hour second C1, final I1 capped at 2 days) are simulated from the empty farm. The best by hab capacity, then shipping capacity, then the earliest end of C2 wins (`compareOpenings`).
3. Inside the opening, a visit that buys nothing is dropped (apart from the first C1). After it, C2, K2 and R1 are dropped when they would buy nothing (`SKIP_WHEN_NO_PURCHASES`, Joo's `5b7c01b2`), and a shift to the egg the farm is already on is skipped (`applyShiftIfNeeded`). This applies to every build.

Other details:

- Why `'rounds'` is the default, from the file's header: on one maxed-gear cell at TE 75, v2 picked an opening that reached C2 sooner but skipped C2's research, and TE 75 to 120 took 95.1 days with v2 against 83.3 with rounds. Measurements with the merged code on one test account's gear found the two close almost everywhere, neither faster in every cell (see [[Analytics and open questions]]).
- `SimulationContext.openingFallback` overrides the default per run. Only specs and the `precompute.ts` probes (`--lowte-probe`, `--lowte-route`, `--mode rounds|v2`) set it.
- A build whose opening needed more than one round is marked on the state: `EngineState.lowTeOpening` holds the round count (2 for a v2 opening).
- Continue my build-up always uses the rounds when its I1 can't max the habs, whichever opening fresh builds take, because v2 restarts from an empty farm and a build-up has a farm (`buildUp.ts` header).
- C3 unlocks Tier 12 if C1 and C2 never did, for every build (Joo's `85dd6af2`, in `shifts/c3.ts` step 1b).
- The search side still names the opening with `// LOW-TE OPENING (auto/lowTeOpening.ts)` comments, in `leg.ts` (`integrityCheck`, `LowTeOpeningInfo`), `pool.ts`, `instantIntegrity.ts` (`lowTeOpeningNote`), `stores/chainSearch.ts` (`integrityLowTe`), `InstantRoute.vue` and the chainSearch worker and protocol.

**Before Oct 21, 2026** the same file held the low-TE gate (`7fb46bb9`, `44cc7f03`, Oct 13, 2026), a port of PR 717 made before Joo merged it. It used the rounds only when a fresh build started below `LOW_TE_TABLE_FLOOR` (TE 120) and the old opening's I1, which was uncapped then, would take over 4 hours. The old opening was C1, then I1 before K1 when I1 took under an hour. C2/K2 were dropped and the Tier 12 step ran only on that path. Every build at or above TE 120 ran exactly as before, which is why the tables then were bit-identical (195 of 195). Joo's code now runs the capped first pass for every build, so the gate, its TE floor and its own Tier 12 step are gone. This changed results at every TE, so `SIM_VERSION` moved (below).

Player-facing explanation: [[Build-up and low-TE accounts]].

### Time off

- `SearchInputs.timeOff` (`src/search/types.ts`): sorted, non-overlapping windows in unix seconds. "The ascension in progress ENDS when the time off begins -- it keeps the TE it reached -- nothing happens while away, and the player comes back to a complete rebuild: a fresh ascension toward the same checkpoint."
- It is applied in the route evaluator, not the simulator: `src/search/chain.ts` splits an ascension into `stopped` and `restarted` segments. `src/search/timeOff.ts` turns typed dates into whole local days in the plan's timezone.
- Coming back is a rebuild, and a rebuild starts with a prestige, so it waits for the Awake hours and past the no-prestige days too (`chain.ts`).
- On the Single run side, `useAscensionGenerator.ts` was changed to carry the search's time-off cuts into a plan (`c6453eac`, `afe07874`, `a7d70e4f`).

### No prestige days

- `SearchInputs.noPrestige` (`src/search/types.ts`): whole local dates in the plan's time zone, entered like time off and turned into windows the same way (`timeOffWindows`). Applied in the route evaluator and the route finder, not the simulator, so `SIM_VERSION` did not move for it.
- `src/search/noPrestige.ts`: `nextPrestigeAt` (the next moment not on such a day and inside the Awake hours), `prestigeHoldOf` (the route finder's hold) and `creditedWaitSeconds` (the farm lays while a prestige waits, up to its silo time; a wait for the hours alone is credited in full).

### First ascension choices

- `src/search/firstAscension.ts`: `FirstAscension = 'auto' | 'buildup' | 'continue' | 'fresh'`, default `'auto'`. It "follows the Classic planner (Joo's)": Single run works out the fresh builds and "continue current" for A1 and takes the fastest unless the dropdown picks one.
  - `auto`: fastest of continue, Continue my build-up and fresh.
  - `buildup`: Continue my build-up.
  - `continue`: Finish without buying (the farm frozen as it is; the old `forceContinue: true`).
  - `fresh`: Prestige now.
- The continue rule's thresholds are `CONTINUE_PIN_MAX_SECONDS` and `CONTINUE_MAX_SECONDS` in `src/search/rules.ts`. In words (from `leg.ts`): taken outright under a week, compared with the fresh starts up to six months, not a candidate past six months.
- `readFirstAscension()` is the one place that reads either the new field or the old boolean, for stored runs, Leaderboard rows and CLI flags.
- Simulator side: `d36cdbe5` changed `useAscensionGenerator.ts` so Single run keeps the chosen first ascension when regenerating. An earlier change (`0527db42`) scores Single run's continue variant against `getOptimalELRSet` rather than whatever set is equipped.

### Dated milestones

- `src/search/milestones.ts`: "be at 248 TE by the first of June". A route meets a milestone when some ascension ends at or above that TE at or before the deadline.
- Implementation: `chain.ts` returns `null` for a route that misses one, and the driver already treats null as "not a candidate". So milestones needed no change to `driver.ts` (whose header begins "READ THIS BEFORE CHANGING ANY OF IT").

## The search layer in brief

Details are on [[Searches in detail]] and [[Tables and the route finder]].

- **Route evaluator** (`chain.ts`): walks a route one ascension at a time. The prefix memo is "the single biggest saving in the whole search": routes form a trie, so routes with the same first stops share those ascensions. It also applies Time off and No prestige days (`src/search/noPrestige.ts`: a prestige that would land on such a day waits for the next allowed time, the farm laying up to what its silos hold). `HandoffChoice` is `'now' | 'hour' | 'sooner'`: a fresh ascension starts at once, on the next whole hour (how the table was simulated), or whichever is sooner.
- **Driver** (`driver.ts`): a port of the staged recipe in `scripts/autoplan.py`: `resolveLast`, coordinate `descent` (radius 8), `slices` (pairs, and triples on `thorough`), `countProbe`, and `otherCounts` (Fast only). It never prunes by prefix cost, because "a prefix that arrives later can arrive with a higher delivery rate and win overall".
- **Effort tiers** (`effort.ts`, `EFFORT`): `quick` (Fast), `normal` (Exact), `thorough` (once Very high; not offered since Oct 22, 2026, `src/lib/veryHigh.ts` `SHOW_VERY_HIGH = false`). The retired Balanced tier maps to Exact (`offline.ts`).
- **The Search card** (`components/auto/SearchPanel.vue`, since Oct 22, 2026): one card under the instant answer, a 3-way choice Fast | Exact | Custom (`src/lib/searchOption.ts`: effort `quick`, `normal` or `boxes`; the pick remembered per screen under `aap.searchOption.<screen>`, Fast before the first pick). Fast and Exact are `StrongerBox.vue` over the `nearby` slot; Custom (in code: the exhaustive search, `InsanePanel.vue`, Highest TE by a date's in `DeadlinePanel.vue`) is the `exhaustive` slot (`src/lib/searchTab.ts`). `stores/stronger.ts` keeps the Fast or Exact level (`aap-stronger-level`) and the comparison data (`SearchCompare.vue`). Nothing runs until Run is pressed. Details: [[Searches in detail]].
- **Removed in Release 6:** Check exactly and Light (commits `5fe965a0`, `fe20f9e6`). `strongerCheck.ts` stays as a pure module whose comparison helpers (`beats`, `SAME_DEADLINE_SECONDS`, `TOP_TE`) the follow code uses; its earlier-routes, Refine and one-TE-lower functions have no caller outside its spec.
- **Custom** (`exhaustive.ts`): every strictly increasing route over the boxes. It is "the only reason this project can say 'rank 1 of 4913' about anything".
- **Highest TE by a date** (`deadline.ts`, `deadlineStore.ts`, `simpleByDate.ts`, `stickyDealer.ts`). With no instant answer for the player's TE, `autoWiden.ts` runs the fallback behind **Get a quick estimate**: a quick scan, Fast and Exact's search in boxes around its routes, then at most one widening round, all held to about 15 minutes (see [[Searches in detail]]).
- **Prefer fewer ascensions** (`preferFewer.ts`, release 4): picks which route the instant answer's green box leads with. It never changes what is searched or priced.
- **Try waiting before each prestige** (`delays.ts`, release 4; on a finished Fast, Exact or Custom result since Release 6): prices one route with a wait of whole hours before each prestige, through `chain.ts`'s `delays` option and the pool's `evaluateDelays`.
- **Big boxes** (`bigBox.ts`, release 4): the note above 300,000 routes and the confirmations above 100,000 and 500,000, one wording for the site and the CLI.
- **What was searched** (`searched.ts`, release 4): one line of text for the boxes a run looked at, written to the CSV, the submission and the run details.
- **Worker pool** (`pool.ts`): the workers that price routes on the full simulator (`workers/chainSearch.worker.ts`). The default count is half the logical cores, capped at `DEFAULT_WORKER_CAP` = 12 (`batch.ts`). `maxPoolSize()` is cores minus one. Route workers (`routePool.ts` `poolSize()`): `min(4, cores - 1)`.

## What `src/stores/chainSearch.ts` owns

It is about 8,500 lines, the largest file in the app. Its header gives two rules:

1. **It owns the worker pool.** A search runs for hours, so the pool's lifetime belongs to the run, not to a component: it is created in `start()` and ended in `stop()` or on completion.
2. **All Pinia reads happen here, on the main thread, once** (`collectInputs()`).

What it holds, grouped by area (function names are from the store):

- **Run lifecycle:** `start`, `stop`, `stopRun`, `startExhaustive`, `startDeadline`, `prepareDeadline`, `runDeadline`, `resumeDeadline`, `findBestStart`, `benchmarkMachine`, `applyChain` (hands a route to Single run).
- **Inputs and settings:** `collectInputs`, `firstAscension` (`setFirstAscension`, `firstAscensionFor`), plan start (`pinPlanStart`, `resetPlanStartTo`), availability, time off, milestones, effort, limits, `seedChain`, `instantSeed` and `instantCountSeeds` (Fast and Exact start from the instant answer's route), No prestige days (`noPrestige`).
- **Instant-answer hooks:** `instantRoutes`, `buildUpTails`, `liveFreshBuilds`, `integrityBlocked` (`probeIntegrity`, `gateIntegrity`), and keeping the instant answer's workers off while a run sends (`beginResultSend`).
- **Workers and memory:** `workerBudget`, `setWorkersByHand`, `fitWorkersToRun`, `applyWorkerBudget`, `memoryTight`, `pruneLegDetail`, worker faults.
- **Persistence:** a run's saved progress (`persist`, via `search/persistence.ts`), the run library (`saveCurrentRun`, `openSavedRun`), saves kept per run (`storeRunSave`, `loadOlderSave`, `useEntrySave`), carry-on after a crash (`resumeCrashedRun`, `checkResumable`), sweep queues (`persistQueue`).
- **Sending:** `buildRunSubmission`, `buildDeadlineSubmission`, `sendSubmission`, CSV upload (`postTable`, `sendCsvSoFar`, `sendCsvDeltas`), progress sends (`autoTick`, `sendBestSoFar`), pending sends (`keepFinishedResult`, `sendPending`), `claimName`, rechecks of earlier plans (`computeRechecks`).
- **Diagnostics:** black box (`blackBoxBeat`, `blackBoxMark`), run timeline, speed learning (`noteRate`, `noteDeadlineSpeed`), run locks (`holdRunLock`, `holdSaveLock`, `holdScreenLock`).
- **Charts and results:** shortlist, heat-map data, CSV export (`exportCsv`, `deadlineCsv`).

## The precomputed table

- Built offline by `scripts/precompute.ts --generate`. Every start TE (default 100 to 489) at each of the 168 Pacific hours of the week, simulated once in `REFERENCE_WEEK` (Monday Jan 11, 2027, midnight Pacific; `src/search/tableBuild.ts`). The build code is shared with the page through `tableBuild.ts`.
- Why one build covers every stop: after the build (C1 to R1 plus the C3 sale variants), the rest of an ascension is waiting at the build's peak delivery rate, which is arithmetic (`precomputedLeg.ts`, "THE SPLIT").
- File format (`precomputedTable.ts`): a uint32 header length, a JSON header, then float64 cells. Each cell holds 9 numbers: `[sales + 8 if tier 13, waitStart, saleEnd, peakELR, delivered x 5]`.
- Served gzipped (`tableFetch.ts`). Per-account tables are named by PBKDF2-SHA256 of the id (`tableGear.ts`), so the file name does not reveal the id. `tableBracket.ts` uses the nearest tables above and below. `tablePrefetch.ts` fetches in the background.
- Above `USEFUL_STOP_MAX` (360, `routeFinder.ts`) the fastest route is one ascension straight to the target. `liveCell.ts` simulates that one cell live, so tables need not be built above the useful stops.
- Stamped with `SIM_VERSION` (next section).

More: [[Tables and the route finder]], [[Instant answer]].

## SIM_VERSION and the hash guard

`src/search/simVersion.ts`:

- `SIM_VERSION` (currently `'2026-10-21-egg-beta2'`; `'2026-10-13-lowte-gate'` before Oct 21, 2026) is **set by hand**. It names the simulator a table's cells came from. "The rule: never deploy cells built with a different engine than the page." The Oct 21 merge of Joo's planner changed results, so it was bumped. A table stamped with another simulator is still shown, with a note (`InstantRoute.vue`, `data-testid="instant-sim-version"`): "This instant answer was made with simulator 2026-10-13-lowte-gate, not the simulator this page runs. Where one round of research, vehicles and habs (C1, K1, I1) maxes the habs, its times are expected to move only a little. Where it does not, often at low TE on weaker gear, its routes and dates can move a lot. Fast, Exact or Custom below prices them on your account." Since instant answer v2 (Release 6) an own or gear table from another simulator is not used at all: the maxed table moved to the player's gear (form G, `src/search/instantGear.ts`) takes its place (see [[Tables and the route finder]]).
- `SIM_SOURCES = ['src/engine', 'src/auto', 'src/search/tableBuild.ts', 'src/search/precomputedLeg.ts']`. Directories are taken whole: every `.ts` file except `*.spec.ts`.
- `SIM_SOURCE_HASH`: sha256 over each file's repo-relative path and bytes, sorted by path, computed in `src/search/simVersion.spec.ts` (`simSourceHash()`).
- The spec fails whenever that code changes. Someone then has to decide which case it is:
  - **Results changed** (any table cell can move): bump `SIM_VERSION` (format: a date and a word), then regenerate the tables or restamp them after a bitcheck shows they are identical, then paste the new hash into `SIM_SOURCE_HASH`.
  - **Refactor or comment only** (bitcheck identical): paste the new hash into `SIM_SOURCE_HASH` only.
- Why not a pure content hash: "a comment or a refactor would then disown every table although no cell moved". The bitcheck script (`~/code/aaap-tools/bitcheck-head.sh`, outside the repo) is what proves cells unchanged.
- Coverage limit: `lib/` and `src/calculations/` are not hashed. A change there that moves results "still needs a bump by hand".
- Where the stamp goes: `precompute.ts` writes it into `meta.json` (`--generate`) and the table header (`--pack`), and `--manifest` copies it into `tables.json`. `--generate` refuses to add cells to a directory stamped with a different simulator unless `--allow-sim-change` is passed. The page compares at load (`tableSimMismatch()`) and says so on the instant answer. The stamp also goes in the CSV header and the instant record. A joined table keeps a stamp only if both parts agree (`jointSimVersion()`).
- Leaderboard runs carry the stamp of the code that priced them (`simVersion`, sent since Oct 13, 2026). The Leaderboard labels each run with a simulator chip (`src/lib/simLabel.ts` `KNOWN_SIMS`, `SimChip.vue`), and **Show runs from older simulators** (`src/composables/useShowOlderSims.ts`, on by default, kept per browser) hides older runs when turned off. My runs always shows them. A new stamp needs one line in `KNOWN_SIMS`.

## Data flow of one Fastest request

1. **Save load.** The save comes in by player ID through the CORS proxy, or from a backup file, into `stores/initialState.ts`. The plan start defaults to now (never earlier than the save), and the farm is caught up from its last sync at its current rate, capped at what the silos hold (`c4f48b52`, `src/lib/saveAge.ts`).
2. **Instant answer** (`components/auto/InstantRoute.vue`):
   - It picks the table (`chooseInstantTable` in `src/search/instantCompute.ts`, shared with My runs): the player's own table or a matching gear table, if one is deployed and stamped with this page's `SIM_VERSION`; else the maxed table moved to the player's gear (form G, `src/search/instantGear.ts`, since Release 6), or the maxed table itself when the gear is as good as maxed (`nearMaxedGear`). It checks `tableSimMismatch(header)`.
   - It builds the first ascensions (`instantFirstLegs.ts`): continue, Continue my build-up (simulated on a worker via `store.buildUpTails()`), or a fresh build from the table. Above the table's top it uses `liveCell.ts`.
   - `findRoutes()` (`routeFinder.ts`) runs, split across the route workers (`routePool.ts`, `workers/routeFinder.worker.ts`).
   - Then a background polish, the nearest tables above and below (`tableBracket.ts`), and the Prestige by line (experimental, off for players). Since Release 6 nothing re-prices the instant card on the full simulator. A finished Fast, Exact or Custom result for the same goal on this save adds one pointer line (for example "Fast found 312 TE on your account. See it").
   - The answer is cached in `instantSnapshot.ts` (localStorage) and published to `store.instantRoutes` for the searches.
   - With no table for the player's TE (below the table's lowest TE, or no table at all), the slot shows `NoInstantAnswer.vue` instead. On Fastest it points to Highest TE by a date; on Highest TE by a date it holds **Get a quick estimate** (`DeadlinePanel.vue`, `src/search/autoWiden.ts`).
   - **Prefer fewer ascensions** (`PreferFewerControl.vue`, `src/search/preferFewer.ts`, stored in this browser under `aap-prefer-fewer-v2`; on by default since Release 6: within 12 h on Fastest, same TE on a date): the green box leads with the fewest-ascensions row within the margin, using the instant answer's own times.
3. **Search** (`SearchPanel.vue`): the player picks Fast, Exact or Custom and presses Run (Run Fast, Run Exact or Run Custom; `FindBar.vue`). The tick under it, "Send the result to the Leaderboard when it finishes" (`src/lib/runSends.ts`), decides whether the finished run is sent (step 6). Fast and Exact (`StrongerBox.vue`): `store.start()` runs `runChainSearch()` (`driver.ts`) at effort `quick` or `normal`, seeded from `instantSeed` (the instant answer's fastest route inside the limits) and, for Fast's `otherCounts`, `instantCountSeeds`. It is priced by the chain-search pool (`pool.ts`, `workers/chainSearch.worker.ts`, `chain.ts`, `leg.ts` and Joo's simulator), its progress saved to IndexedDB (`persistence.ts`). Each worker reuses its last builds to C3 across the targets tried from one start (`legBuild`, above).
   - **Custom** (`InsanePanel.vue`, and Highest TE by a date's in `DeadlinePanel.vue`; `startExhaustive`) first goes through `useBigBoxConfirm.ts`: above 100,000 routes `BigBoxConfirm.vue` asks once, above 500,000 twice, and a no starts nothing (`src/search/bigBox.ts` `confirmBigBoxFlow`). Above 300,000 routes `BigBoxNote.vue` shows the note under the estimate.
   - **Price this route** (`LongerRouteHint.vue`, under a finished Fastest result): when the instant answer has a route at another count that may be faster, the button fills Custom's first box with that route and opens Custom; nothing runs until Run Custom.
   - **Try waiting before each prestige** (`WaitBeforePrestige.vue`, on the result): prices the result's route with waits before each prestige, on request only, through the pool's `evaluateDelays` (handoff `'hour'`).
4. **Removed in Release 6:** Check exactly (`runExact()`, which priced the shown routes with the full simulator after the polish, handoff `'hour'`, at most 4 workers) and Light (`StrongerCheck.vue`, `lightAtOnce.ts`, which then priced them ascending at once and re-priced the player's earlier routes). Old Check exactly results stay in `checkHistory.ts` (IndexedDB, local only) and My runs still reads them. `lightResult.ts` and the store's `buildLightSubmission` / `sendLightResult` remain without a caller. Leaderboard rows Light sent before then keep `level: 'light'` (see [[Collector]]).
5. **Following a route:** Follow this route keeps the route per goal in this browser and saves it online (next section).
6. **Submission:**
   - A finished run with the Leaderboard tick on (until Release 6, Find and submit) sends its result, built by `submission.ts`. It uses a whitelist, never a scrubber: "a field added to the CSV tomorrow cannot leak by default". It is sent by `store.sendSubmission()` to `POST /submit`, then the gzipped CSV to `POST /csv` with the returned `uploadToken`. On Fastest that CSV has per-ascension rows for the top 20,000 routes, read from the leg spill (`fastestUploadCsv`; see [[Reliability]]).
   - Separately, if the player ticked **Share this result** (at the bottom of the Search card, `InstantShareCheck.vue`; "Share this check" until Release 6), the search's result is sent as one private instant record to `POST /instant` (`instantRecord.ts`): `exact` is the search's best route with the full simulator's times, `exactFrom` is `fast`, `exact` or `custom`, beside the instant answer's rows for the same goal. Until Release 6 `exact` was Check exactly's price of the instant answer's routes.
   - Unsent results are kept in `pendingSends.ts`.
   - Since release 4 the result carries `searched`, one line saying which boxes and ascension counts the run looked at (`src/search/searched.ts`). The same text goes into the CSV header as `# searched:` and `# ascensions:` lines, and the run details show it as **What was searched** (`LeaderboardRunDetail.vue`). A Highest TE by a date CSV also gets a `# workers:` line from the run timeline (`src/search/runTimeline.ts` `workersSummary`).

More: [[Instant answer]], [[Fast and Exact|Search nearby]], [[Custom|Exhaustive]], [[Reliability]], [[Collector]].

## The followed route, saved online

Added in Release 6. **Follow this route** (on the instant answer and on result cards; the button then reads "Following") keeps one route per goal. My runs › Right now shows it.

- **In this browser** (`src/stores/follow.ts`, `src/lib/follow.ts`): kept under the account's partition hash (`aap-follow:<sha-256>`, `src/lib/accountHash.ts`), never under the player ID.
- **Online** (`src/lib/followCloud.ts`): with a collector set, a Follow press also saves the route under a follow key, SHA-256 of `aaap-follow-v1:` plus the player ID in upper case (`followKey`). The collector never sees the ID, and `hasPlayerId` refuses a value that holds one. Anyone who knows the ID can work out the same key and read or change the route; that is accepted, and `public/about.html` says so. Loading an account reads the saved routes back once; for each goal the newer of this browser's and the saved one (by when Follow was pressed) is followed.
- **What a value holds** (`CloudValue`): the route, plan start, source (`instant`, `fast`, `exact`, `custom` or `manual`), when Follow was pressed, finish, end TE, time to spare, the Awake hours window, save time, simulator and build stamps. Never the player ID or a name. Days, Time off and No prestige days are not stored with the route; they are part of the Setup saved online (next section).
- **The first answer becomes the follow** (`src/lib/followPolicy.ts`, `AUTO_FOLLOW_FIRST = true`), only for `fastest-490` and `eggday-2027` (`AUTO_FOLLOW_GOALS`): when the account follows nothing for that goal, the first instant answer, or a Fast, Exact or Custom result that takes over Right now, becomes the follow and is saved once. Never before the saved routes were read on this load (`autoReady`). After that a better answer only asks (**Follow it** or **Keep mine**, `BetterRoutePrompt.vue`). Every other goal is saved only on a Follow press.
- **Not saved yet:** a press that did not get through (offline, a server error, the hour's limit) stays pending and is saved once on the next load, unless something newer is saved online by then (`syncPending`). Meanwhile Right now says "Not saved online yet: your other devices don't see this route." with **Save it online**.
- **Earlier versions** (`components/myruns/FollowHistory.vue`, `GET /follow/history`): the last 5 versions of a goal (`FOLLOW_VERSIONS`), each with its route, finish, source and when set. **Restore** puts one back as a new write.
- **Collector side** (`collector/follow.js`, D1 tables `follows` and `follow_rate`, `migrations/0002_follow.sql`): `GET /follow?k=` returns every goal's latest value, `PUT /follow` (`{k, goal, value}`) stores one, `GET /follow/history?k=&goal=` returns the last 5 versions. Limits: 30 writes an hour per key, 8 goals per key, 4 KB a value, 6 KB a body, 20,000 keys in all, and an optional per-address limit. There is no delete: un-following is kept in this browser only.

## Sharing choices and Setup, saved online

Added in Release 6 (`src/lib/prefsCloud.ts`, `src/stores/prefs.ts`; collector side `collector/prefs.js`, see [[Collector]]). Each account's sharing choices and its Setup are kept on the collector too, so a new browser or a private window has them once the player enters their ID.

- **Key:** the followed route's (`prefsKey` = `followKey`): SHA-256 of `aaap-follow-v1:` plus the player ID in upper case. A value with `EI` + 16 digits is never built or sent.
- **consent:** when the player answered, the "Help improve the planner" answer (yes, no or later), the sharing ticks `leaderboard`, `sendCsv`, `diagnosticsDefault`, `keepSharingChecks` and `shareBaseline` (`SYNCED_CONSENTS`), the credit (name or anonymous) and the nickname (only with credit by name). "Submit anonymously" / "Credit me as" is one setting for the Help box, Before you send and the send (`stores/shareName.ts`).
- **setup:** the Awake hours (start, end, days, and whether they are on), Time off and No prestige days (up to 16 stretches each), the target TE and the time zone.
- **Not saved:** This computer (workers, memory and the per-ascension detail setting), the Stepping away? consents, and Prefer fewer ascensions.
- **Read and write:** read once per account load, and the newer `at` wins. Written only on a real change, 2 s after the last edit (`PREFS_DEBOUNCE_MS`), never on a load. A Setup read back is checked before use (an unknown time zone, an hour out of range or a bad day is left out) and applied all at once, time zone first. Failures are quiet, and a `404` (a collector without `/prefs`) shows nothing.
- **No switch.** Setup › Sharing and the About page say that the choices and Setup are saved online and that anyone who knows the player ID can read and change them.

## The collector

`collector/` is a standalone Cloudflare Worker with no build step. Its specs (`collector/*.spec.js`) run in the planner's `pnpm test` (`vitest.config.ts` `include`).

- `worker.js`: `POST /submit`, `/claim`, `/hide`, `/csv` (POST and GET), `/csvd` (CSV deltas), `/instant`; `GET /leaderboard`, `/all`, `/mine`, `/flagged`, `/`.
- `watch.js`: `POST/GET /watch`, the end-to-end-encrypted "watch from your phone" heartbeat, stored in D1 (`migrations/0001_watch.sql`).
- `follow.js`: `GET`/`PUT /follow` and `GET /follow/history`, the followed routes (above), in D1 (`migrations/0002_follow.sql`).
- `prefs.js`: `GET`/`PUT /prefs` and `GET /prefs/history`, the sharing choices and Setup (above), in D1 (`migrations/0004_prefs.sql`).
- `answers.js`: `GET`/`PUT`/`DELETE /answers` and `GET /answers/get`, each account's newest instant answers (up to 8, gzipped and scrubbed of player IDs by the app, `src/lib/answersCloud.ts`), in D1 (`migrations/0006_answers.sql`).
- `buildcount.js`: `POST /v`, a daily count per page build and nothing else (D1 `build_counts`, `migrations/0003_buildcount.sql`; the page side is `src/lib/buildCount.ts`).
- Submissions and CSVs are kept in one KV namespace (`collector/README.md`, "The collector").
- Insights (`explorer.html`, `src/explorer/`; once called the Chain Explorer) is a static reader of the collector's public endpoints.

Details: [[Collector]], [[Privacy and security]].

## Main modules

| File | Purpose |
|---|---|
| `src/engine/compute.ts` | Joo/upstream: `computeSnapshot`, the farm's rates and capacities from an `EngineState`. |
| `src/engine/apply.ts` (`apply/`) | Upstream: applying one action to the state. |
| `src/engine/simulate.ts` | Upstream: stepping actions and passive egg delivery through time. |
| `src/engine/adapter.ts` | Upstream: builds `SimulationContext` and the base state from Pinia (main thread only). |
| `src/engine/types.ts` | `EngineState`, `SimulationContext`; AutoAutoAP's `holdUntil`, `openingFallback` and `lowTeOpening` fields; Joo's `loadoutInputs`. |
| `src/auto/ascension.ts` | Joo: `runUntilShift`, `runAscensionFromC3Variant`, `runContinueCurrent`, `deriveNextStartState`, the opening (`runC1K1I1Segment`, `compareOpenings`); AutoAutoAP's `continueOpeningRounds` and hold calls. |
| `src/auto/shifts/c3.ts` | Joo: C3 and its sale variants (`runC3Variants`); AutoAutoAP's `stayOnCuriosity`. |
| `src/auto/useAscensionGenerator.ts` | Joo: Single run's plan generator (his Classic planner). |
| `src/auto/hold.ts` | AutoAutoAP: waits for the player's Awake hours before an egg shift, crediting what the farm lays. |
| `src/auto/buildUp.ts` | AutoAutoAP: Continue my build-up, the standard build from the farm in the save. |
| `src/auto/lowTeOpening.ts` | AutoAutoAP: the opening switch (`DEFAULT_OPENING_FALLBACK`: `'rounds'`, PR 717's rounds, or `'v2'`, Joo's openings) for any build whose first capped pass can't max the habs. Held the low-TE gate before Oct 21, 2026. |
| `src/search/leg.ts` | One ascension via Joo's code path, plus the continue rule, build-up caching and the shared build to C3 (`legBuild`, `LEG_BUILD_CACHE`). |
| `src/search/chain.ts` | Route evaluator: prefix memo, handoff, Time off, No prestige days, milestones. |
| `src/search/driver.ts` | Staged search behind Fast and Exact on Fastest: resolveLast, descent, slices, count probe, other counts. |
| `src/search/effort.ts` | Effort tiers (`quick` Fast, `normal` Exact, `thorough` not offered) and their measured accuracy notes. |
| `src/search/coarse.ts` | Finding a starting route from nothing and fixing the ascension count. |
| `src/search/seedChain.ts` | The route the search starts from, and why a typed one will not work. |
| `src/search/exhaustive.ts` | Custom: every strictly increasing route in the boxes. |
| `src/search/deadline.ts` | Highest TE by a date's search. |
| `src/search/deadlineStore.ts` | Keeping a Highest TE by a date run across reloads (replay of priced routes). |
| `src/search/simpleByDate.ts` | Fast and Exact on Highest TE by a date: boxes around the instant answer's routes. |
| `src/search/strongerCheck.ts` | Pure helpers left from the removed Light (`beats`, `SAME_DEADLINE_SECONDS`, `TOP_TE`, used by the follow code); its earlier-routes, Refine and one-TE-lower code has no caller. |
| `src/search/noPrestige.ts` | No prestige days: when a prestige may happen (`nextPrestigeAt`, `prestigeHoldOf`) and how much laying a held prestige is credited (`creditedWaitSeconds`). |
| `src/search/instantGear.ts` | Instant answer v2: the maxed table moved to the player's gear (form G) and the instant answer's held tails (`instantTail`). |
| `src/search/routeFinder.ts` | Fastest route from the precomputed table (`findRoutes`, `USEFUL_STOP_MAX`). |
| `src/search/routePool.ts` | The route workers and how each step is split among them. |
| `src/search/precomputedLeg.ts` | One precomputed ascension as a few numbers, and the exact tail arithmetic. |
| `src/search/precomputedTable.ts` | The packed table file format, read by the site. |
| `src/search/tableBuild.ts` | One table build, shared by generator and page; `REFERENCE_WEEK`. |
| `src/search/tableGear.ts` | Per-account table names (PBKDF2) and gear stamps. |
| `src/search/tableBracket.ts` | Nearest deployed tables above and below the player's gear. |
| `src/search/liveCell.ts` | One table cell simulated live for players above the table. |
| `src/search/instantFirstLegs.ts` | The instant answer's first-ascensions request, shared by page and CLI. |
| `src/search/simVersion.ts` | `SIM_VERSION`, `SIM_SOURCES`, `SIM_SOURCE_HASH`, `tableSimMismatch`. |
| `src/search/availability.ts` | Awake hours: next available instant, schedule logic. |
| `src/search/timeOff.ts` | Time off as typed dates, turned into windows. |
| `src/search/milestones.ts` | Dated TE milestones as a filter on routes. |
| `src/search/firstAscension.ts` | The first ascension setting (auto, buildup, continue, fresh). |
| `src/search/rules.ts` | Policy thresholds (continue rule, integrity warnings) with player wording. |
| `src/search/pool.ts` | Chain-search worker pool (`createChainSearchPool`). |
| `src/search/batch.ts` | Worker counts and how a batch is split (`DEFAULT_WORKER_CAP`). |
| `src/search/persistence.ts` | Checkpointing a run to IndexedDB. |
| `src/search/submission.ts` | Whitelisted submission payload for the Leaderboard. |
| `src/search/csv.ts` | Per-ascension CSV of everything a run priced: the full file from the leg spill, and the upload's top 20,000 routes (`DEADLINE_LEG_ROUTES`). |
| `src/search/legSpill.ts`, `src/lib/legSpillOpfs.ts`, `src/workers/legSpill.worker.ts`, `src/lib/legSpillText.ts`, `scripts/nodeLegSpill.ts` | The leg spill: every priced route's per-ascension detail on disk (OPFS in the browser, a file for the CLI), Setup's Memory line. |
| `src/search/instantRecord.ts` | Opt-in private instant answer records with a search's result ("Share this result", `POST /instant`). |
| `src/search/blackBox.ts` | Flight recorder for tabs the browser kills. |
| `src/search/autoWiden.ts` | Highest TE by a date with no instant answer: quick scan, boxes around its routes, one widening round, about 15 minutes in all (`FALLBACK_BUDGET_SECONDS`). |
| `src/search/preferFewer.ts` | Prefer fewer ascensions: which row the green box leads with, its words and its stored setting. |
| `src/search/delays.ts` | Try waiting before each prestige: the search over waits (`searchWaits`) and when a wait is suggested (`waitVerdict`). |
| `src/search/bigBox.ts` | The big-box note and the one or two confirmations, shared by site and CLI. |
| `src/search/searched.ts` | What a run looked at, as one line: CSV lines, the `searched` field, the run details' words. |
| `src/search/runTimeline.ts` | The run timeline; `workersSummary` writes the Highest TE by a date CSV's `# workers:` line. |
| `src/search/cliHeap.ts` | The CLI's heap readout, the stop at 80% of Node's heap limit, each worker thread's heap ceiling. |
| `src/search/stopNote.ts` | `STOPPING_NOTE`, the one line shown while a search is stopping. |
| `src/lib/routeScatter.ts` | My runs' "Your routes at a glance": the routes from Leaderboard rows and runs saved here (pure). |
| `src/lib/perfectSet.ts` | My runs' "Missing for a perfect set": the save's sets against T4 Legendary with tier-4 stones (pure). |
| `src/lib/follow.ts`, `src/lib/followPrice.ts`, `src/stores/follow.ts` | Follow this route: the route My runs follows per goal, and its times from what is saved. |
| `src/lib/followCloud.ts`, `src/lib/followPolicy.ts` (`src/components/myruns/FollowHistory.vue`) | The followed route saved online (`/follow`), the first answer becoming the follow for two goals, Earlier versions and Restore. |
| `src/lib/searchOption.ts`, `src/lib/searchTab.ts`, `src/lib/veryHigh.ts` | The Search card's Fast, Exact and Custom choice, which slot shows, and the switch that keeps `thorough` off. |
| `src/lib/planGoals.ts`, `src/lib/recalc.ts`, `src/lib/nowPhase.ts`, `src/lib/nowStart.ts`, `src/lib/gearMatch.ts` | My runs' Right now: the plan switch, opening a goal's screen on Fast (`recalc.ts`; was Recalculate), Building or Producing, not on virtue yet, which set is equipped. |
| `src/lib/followSim.ts`, `src/composables/useCurrentSim.ts`, `src/lib/nextAction.ts` | My runs' simulation of the ascension the player is in (time off included), and the Next step and Next shifts worded from it. |
| `src/search/instantCompute.ts`, `src/composables/useInstantCompute.ts`, `src/lib/followEstimate.ts` | The instant answer's table choice and pricing inputs, shared by the instant card and My runs, which prices a followed route itself (it finds no routes). |
| `src/lib/prefsCloud.ts`, `src/stores/prefs.ts` | Sharing choices and Setup saved online (`/prefs`). |
| `src/lib/planPace.ts` (`src/components/myruns/PaceBadge.vue`) | Hours ahead of or behind a plan: when the plan reaches the progress the latest save shows. One module for My runs' pills and Right now's chip, so they agree. "On schedule (within an hour)" inside `ON_SCHEDULE_HOURS` = 1. |
| `src/lib/simLabel.ts` (`src/components/auto/SimChip.vue`), `src/composables/useShowOlderSims.ts` | The Leaderboard's simulator chip and the Show runs from older simulators toggle. |
| `src/composables/useTabPrefs.ts` (`src/components/auto/TabsToggle.vue`) | Leaderboard and Science are optional tabs, off by default, turned on per browser in Setup (`aap.tabs`). A build with no collector never shows them. Manual Planner, Auto Planner and My runs always show. |
| `src/lib/study.ts`, `src/composables/useStudy.ts` (`src/components/StudyBox.vue`) | "Help improve the planner": one question per browser that ticks the site's existing sharing choices for the account on screen. Nothing new is sent. The browser record (`aap.study`) holds partition hashes and ticks, no player ID or name. Shown only when a collector is set. |
| `src/workers/chainSearch.worker.ts` | Stateful worker that prices batches of routes. |
| `src/workers/routeFinder.worker.ts` | Worker holding a decoded table for the route finder. |
| `src/stores/chainSearch.ts` | The run store: pool, inputs, persistence, sends. |
| `src/stores/stronger.ts` | The Fast or Exact level (`aap-stronger-level`) and the comparison data. |
| `src/components/auto/InstantRoute.vue` | Instant answer (table choice, form G, polish, Prestige by), the pointer to a search's result, Share this result, Prefer fewer ascensions. Check exactly and Light rows were removed in Release 6. |
| `src/components/auto/SearchPanel.vue`, `StrongerBox.vue` | The Search card and its Fast and Exact content. |
| `src/components/auto/LongerRouteHint.vue` | The note under a Fastest result when another count may be faster, with Price this route. |
| `src/components/auto/WaitBeforePrestige.vue` | Try waiting before each prestige, on a finished result. |
| `src/components/auto/NoInstantAnswer.vue` | What shows where the instant answer would be when there is none for the player's TE. |
| `src/components/auto/BigBoxConfirm.vue` (`src/composables/useBigBoxConfirm.ts`) | The site's big-box questions, mounted once in `App.vue`. |
| `src/components/myruns/RouteScatter.vue`, `PerfectSetGaps.vue` | My runs' "Your routes at a glance" (a heat map, `src/lib/heatBins.ts`) and the perfect-set list. |
| `scripts/precompute.ts` | Table generator, verifier, packer, stamper, manifest. |
| `scripts/fastsearch.ts` / `scripts/siteRun.ts` | The CLI and the site's searches on Node. `siteRun.ts` also holds the worker-exit guard, the heap check and `last-progress.txt`. |
| `collector/worker.js` | The Leaderboard rows, CSVs, instant records, quarantine. |
| `collector/follow.js` | The followed routes (`/follow`, `/follow/history`), D1. |

## See also

[[Technical overview]] · [[Tables and the route finder]] · [[Searches in detail]] · [[Reliability]] · [[Collector]] · [[Contributing and upstream sync]] · [[Instant answer]] · [[My runs]] · [[Build-up and low-TE accounts]]
