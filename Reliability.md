How the planner keeps long runs alive and loses as little as possible when they die: the worker pool and its memory, the per-ascension detail kept on disk, the watchdog, saved progress and carry-on, the black box, progress sends, the phone watch, the watcher tab, and what hidden tabs and Safari do to a run.

Every search runs in the player's browser. The collector only stores results, progress sends and the phone watch's sealed heartbeats. Paths are relative to `wasmegg/ascension-planner`. The player's view of all this is on [[Long runs]].

## The worker pool

`src/search/pool.ts` `createChainSearchPool`, and `src/search/batch.ts`.

### How many workers

| Constant / function | Value | Where | Meaning |
|---|---|---|---|
| `defaultWorkerCount` | `min(DEFAULT_WORKER_CAP, floor(threads / 2))`, at least 1 | `batch.ts` | What a player starts with, since Oct 11 |
| `DEFAULT_WORKER_CAP` | 12 | `batch.ts` | On the 20-thread PC, 19 workers were no faster than 12, and the long runs that ran out of memory were at 19 (Oct 13) |
| `clampPoolSize` | 1 to every logical core | `batch.ts` | The slider's ceiling. A count set by hand is remembered, above 12 too |
| `maxPoolSize` | cores - 1 | `batch.ts` | The pool's own default when no size is passed |
| `MANY_WORKERS` | 16 | `batch.ts` | Above this, a long run shows `MANY_WORKERS_TEXT` beside Run. A warning, never a block |
| `LONG_RUN_SECONDS` / `LONG_RUN_WORKERS` | 2 h / 12 | `stores/chainSearch.ts` | By Egg Day holds a default count to 12 for a run estimated over 2 h (`fitWorkersToRun`) |
| `DEFAULT_CONCURRENCY` | 4 | `batch.ts` | Used when `navigator.hardwareConcurrency` is missing |

### How the pool behaves

- **Workers start on demand.** Spawning all of them up front used to start 19 workers on a 20-core machine at once. Each imports the simulator and gets a copy of the inputs, and most were never used by the 13-17 route sweeps.
- **Worker 0 starts first** (`await workerAt(0)`), so a broken bundle or a clone failure shows up when Run is pressed, not an hour later. `warm(n)` starts the next workers while worker 0 runs the integrity check.
- **A worker keeps its evaluator, and so its prefix memo, for the whole run** (`src/workers/chainSearch.worker.ts`).
- **The inputs are trimmed before sending** (`src/search/workerBackup.ts` `inputsForWorkers`). The save is cut down to the parts the simulator reads, then cleaned once with `sanitizeLongs`. Two problems are solved that way: protobuf `Long` values and Vue reactive proxies don't survive `structuredClone`.
- **The pool resizes live** (`resize`). A new size takes effect at the next batch. Workers above a smaller size are let go once idle, so no route in progress is lost. In the store, slider moves are debounced by 400 ms (`applyWorkerBudget`), and the rate measurement starts over after a change.

### Memory

- **The 4 GB budget.** A tab's workers share one memory budget of about 4 GB. That is the figure in `MANY_WORKERS_TEXT`, and `blackBox.ts` `MEMORY_EVIDENCE_MB = 3072` is set just under it. Every worker holds its own copy of the simulator and its own memo.
- **What the code does about it:**
  - **Search memo:** at most `DEFAULT_MEMO_CAPACITY = 3000` prefixes per worker (`src/search/chain.ts`). By Egg Day sizes its own memo and does not keep each route's last ascension in it (`keepLast: false`).
  - **Per-ascension detail in memory:** kept only for the fastest N routes (`src/search/legBudget.ts`). Every route keeps its total time. Since Release 6 the rest of the detail goes to disk instead (the leg spill, below), so the downloaded CSV still has it.
  - **By Egg Day:** keeps priced routes in typed arrays, about 100 bytes each (`PricedRoutes`, `deadline.ts`).
  - **Instant answer's sweep cache:** `src/search/sweepCache.ts`. 2 GB across the instant answer's route workers on a computer, 256 MB in Safari on a computer (`SAFARI_SWEEP_BUDGET`: Safari reloads the tab at a much lower memory level; the file's comment records a WebKit test where 1 GB let the tab reach 10-16 GB and reload, and 256 MB peaked at 1.0 GB), 384 MB on a phone or small device, split evenly among those workers. There are up to 4 of them, 2 on a small device (`routeWorkers`). Until Oct 12 a worker kept up to 60,000 sweeps, about 2.3 GB each, and an iPhone page died on reload. The search workers never keep sweeps.

**Removed on Oct 12.** Commit `6bd6788c` added a memory guard (`cageGuard.ts`) and cross-origin isolation headers (COOP + COEP) to measure whole-page memory. Commit `1299420e`, the same day, removed both. The maintainer preferred no guard, and the headers were not worth the risk without it. `src/lib/securityHeaders.ts` adds that they broke a player's workers. The 64K CSV chunks, the background-tab fixes and the delta CSV were kept. With the headers gone, `crossOriginIsolated` is false, so `measureUserAgentSpecificMemory` in the black box normally records nothing.

### The leg spill: every route's detail on disk

`src/search/legSpill.ts` (Release 6). A run used to keep each route's per-ascension detail (start, build end, end, strategy, peak, shifts, time off) only for the fastest N routes held in memory; past N, the CSV had the route's total and blank leg cells. Now each priced route's leg cells are also appended to a file as the run goes, one line per route, with a small index in memory (one key and two numbers a route). The full CSV reads them back route by route.

- **Where the file is:**
  - **Browser:** OPFS (the browser's private file storage), one file per account and screen, `aaap-legs/legs-<fastest|deadline>-<hash>.spill`. The name uses the account's partition hash, never the player ID (`src/lib/legSpillOpfs.ts` `legSpillName`). A worker holds the file (`src/workers/legSpill.worker.ts`). It is emptied when a fresh run starts.
  - **CLI:** `DIR/legs.spill` with `--out`, otherwise a temporary file deleted at the end (`scripts/siteRun.ts`, `scripts/nodeLegSpill.ts`).
- **Crash and carry-on.** Each checkpoint stores the file's length. A carry-on cuts the file back to that length and rebuilds the index from it, so routes priced after the checkpoint are priced again, not counted twice.
- **No spill.** Where the browser has no OPFS sync access (an old browser, some private windows) or another tab holds the file, the run has no spill and its CSV has detail for the routes memory kept, as before.
- **Disk full.** A write that fails stops the spill for the rest of the run; routes priced after that have detail only if they are among the fastest N. The CSV says so.
- **The setting:** Setup › This computer › the fold "Memory · detail kept for N routes", with the field "Keep per-ascension detail for [N] fastest routes" (0 means all). The default depends on the machine: `navigator.deviceMemory` × 500, from 500 to 8,000, or 2,000 where the browser does not report memory (Safari, Firefox) (`stores/chainSearch.ts`). It is remembered per browser under `aap-leg-detail` (`src/lib/legSpillText.ts`) and is not saved online. The fold's line (`spillNote`) says whether the downloaded CSV has every route's detail, whether the disk filled, or why this browser cannot keep it (no private file storage, a private window, or another tab holding the file: "Run big searches in one tab.").
- **Downloads.** Download CSV is the full file: with a spill it has every route's legs. It is written into an OPFS file by the same worker and saved from there, so a very big file never sits in the page's memory (`src/composables/useRunDownloads.ts`); that copy is deleted 10 minutes after the save (`DOWNLOAD_FILE_TTL_MS`). Without OPFS the download is the file as before. What a send uploads is capped (see Progress sends below).
- **Measured** (commit bodies, not re-run): 4,500 routes with a detail setting of 500 kept the main heap at 34-47 MB while the spill grew to 7.6 MB; in headless Chrome, 20,000 routes were stored in 1.5 s and read back in 0.15 s, and a 20 MB download was written through OPFS in 0.3 s; a run killed mid-way and carried on gave the same file as a clean run.

## The watchdog

`pool.ts`. A worker that is killed (for memory, or with a frozen or discarded tab) fires no `onerror`. Its pending promise would then never settle. In one case a run at the old Very high level (switched off since Oct 22, 2026) sat on `7634 / ~8865 chains` for eight and a half hours at 3% CPU.

| Constant | Value | Meaning |
|---|---|---|
| heartbeat | one `progress` message per route | Proves the worker is alive. It does not settle the request |
| `STALL_MS` | 10 min | No message for this long: the request fails with "stopped responding…", the worker is terminated, and its slot is freed for a fresh one |
| `WATCHDOG_INTERVAL_MS` | 30 s | How often it checks. Armed once and left running until `terminate()` |
| `SUSPEND_GAP_MS` | 90 s (3 checks) | A gap between checks longer than this means the page itself was suspended. Every pending request is credited with the gap, it is added to `suspendedSeconds`, and `onSuspend` is told. Nothing is killed |

The suspend rule exists because an overnight run once reported "no progress for 290 minutes". The tab had been frozen, and the first check after it woke killed a worker that was only paused.

**Faults** (`onFault`: `crash` from `onerror`, `stall` from the watchdog) go into the run log, the black box (`blackBox.note`) and By Egg Day's run timeline (`src/search/runTimeline.ts`). An `onerror` with no message means the worker died without saying why, often an out-of-memory kill.

## Saved progress and carry-on

### What is saved

- **Fastest's Fast, Exact and Custom** (`src/search/persistence.ts`, IndexedDB `metadata` store, partitioned by hashed player ID). Saved: the route → duration cache for every priced route, per-ascension detail for the best route only, settings, fingerprint and stage.
  - **How often:** at most every `CHECKPOINT_INTERVAL_MS = 20 s`, spaced out to 2 ms per cached route as the cache grows (about 80 s at 40,000 routes) (`chainSearch.ts` `persist`).
  - **Resuming** replays the driver from the top against the restored cache. Known routes are cache hits with no simulation, so it continues exactly where the run stopped.
  - **Mismatches:** a different `RECORD_VERSION` or fingerprint discards the saved progress rather than resume onto stale numbers.
  - **Moved aside:** up to `MAX_INTERRUPTED = 3` unfinished runs are kept when a new run takes the slot.
- **By Egg Day** saves its own progress in parts (`src/search/deadlineStore.ts`), including the CSV delta state.
- **The run's own save** (`src/search/runSaves.ts`). The exact inputs the workers got are stored under a hash, so a carry-on is priced on the same farm, not whatever save is loaded now.
  - **Account check:** `accountOf` hashes the game's user ID, so another account's run is never offered.
  - **Pruning:** a save is dropped once nothing refers to it. A running run holds a shared Web Lock on its save (`holdRunSave`). The index is written under `ascension-planner:run-save-index:<partition>`.
- **Results not yet sent** (`src/search/pendingSends.ts`). The payload, the gzipped CSV and the consent are kept in IndexedDB, at most `MAX_PENDING_SENDS = 3`. This exists because a 19.5-hour By Egg Day run on Oct 9 crashed during its final send, and a reload then lost the answer.
- **Consent is read live** (Oct 15, 2026). Consent is per account (`src/composables/useConsent.ts`, records under `aap-consent:<sha-256 of the player ID>`). Withdrawing the leaderboard or sweep consent calls `withdrawShareConsent` (`stores/chainSearch.ts`), and every send gate reads the live choice (`consentDeclined`): the final send of a Run with the Leaderboard tick on (Find and submit until Release 6), Send best so far, automatic progress sends, an owed final send, a carried-on run's recorded yes and a kept unsent result's yes all stop at once (`chainSearch.withdraw.spec.ts`). A no is stored even when "Remember my choice" is off, so a run carried on from before it does not send. A remembered yes sends nothing by itself: `prepareRechecks` waits for a yes given this visit. Since Release 6 the sharing choices are also saved online and read back on another browser (`src/lib/prefsCloud.ts`, `/prefs` on the [[Collector]]); the newer of this browser's and the saved one wins.

### Runs in two tabs

A run holds the Web Lock `ascension-planner:chain-search` for its whole life (`holdRunLock`). Every 15 s, and on every `storage` event for the run mark, other tabs check `runAliveElsewhere` (`src/search/stepAway.ts`). That way a second tab says "running in another tab" instead of offering Carry on and running the same search twice. Where Web Locks exist, the lock decides on its own. Without them, a heartbeat fresher than 2 minutes counts as alive.

### Automatic carry-on ("Stepping away?" option 1)

The rules are in `stepAway.ts`, applied by `src/composables/useStepAway.ts` and `components/auto/StepAwayOptions.vue`.

`autoCarryOnVerdict` decides on page load. The run carries on only if all of these hold:

- the option is on;
- the run mark says `running` or `failed`;
- the black box shows an unfinished beat that was not a deliberate close (`pageClosed`);
- it is the same run kind and the same account;
- the last beat is under `AUTO_CARRY_ON_MAX_AGE_MS` (24 h) old;
- no other tab holds the run lock;
- the run can be carried on;
- fewer than `MAX_REOPENS_PER_HOUR = 3` automatic carry-ons in the last hour.

When it carries on:

- **Countdown:** `COUNTDOWN_SECONDS = 10`, with Cancel.
- **Workers:** one notch fewer (`carryOnWorkers` → `stepDown`): `max(1, min(n - 1, floor(n × 0.75)))`. That cap holds for the whole carried-on run. The player's own count comes back when it ends, unless they moved the slider.

A `failed` run (it ended with an error while the page lived on) counts as a crash.

Option 3, "Use fewer workers", was retired on Oct 11. `readOptions` always reads it as off. Its memory and speed step-down rules (`stepDownDecision`, `memoryHigh`, `rateSlow`) are still in the code but never fire.

## The black box

`src/search/blackBox.ts`. A flight recorder in localStorage (`aap.blackBox`). It uses localStorage because its writes are synchronous, so the last beat before a crash is on disk.

- **When it writes.** Every 15 s while a run goes (`chainSearch.ts` `blackBoxTimer`), on each tab hide or show, and around risky steps like building a submission (`blackBoxMark`). Chromium runs a hidden tab's timer about once a minute.
- **What each beat holds:**
  - progress: phase, detail, done/total, workers, cached routes;
  - whether the tab was hidden;
  - main-thread heap and its limit (Chromium only);
  - the workers' heaps, as each reports it (often none: `performance.memory` is usually missing in a worker);
  - the workers' memo sizes and capacity (the stand-in when heaps are missing);
  - whole-page memory (only when cross-origin isolated, normally never now);
  - `pageClosed` once `pagehide` fires.
- **Size.** The last `HISTORY = 40` beats plus the one open beat, and machine facts once per box (`deviceMemoryGB`, `crossOriginIsolated`). A few KB.
- **Read at load.** `readUnfinished` returns the open beat if the last page died mid-phase. `stopCause` (Oct 13) blames memory only on evidence: the main heap at 80% of its limit, or 3 GB or more in the workers or the page. Otherwise the notice says the browser or computer closed it. That change came after a Windows blue screen mid-run was reported as a memory crash.
- **Across a reload and a carry-on.** From Nov 13 the box also keeps a **page load** entry (how the page was opened, and how long since the last beat it found) and a **carry on** entry (Stepping away?'s countdown carried the run on, or the player did), with the save the run carried on from. The second-tab watcher notes how it reopened the page. The download shows the box as it is now (live) and the last save in the beats, so a page that died, reloaded and carried on no longer reads as one long stall. These live in `lib/blackBoxDiag.ts`, outside the result code hash.
- **Sent?** Never by itself. "Download the black box" saves the full report.

**Diagnostics.** (No longer sent: the "Also send diagnostics" choice was removed in Dec 2026, and ones sent before are kept until they expire.) It sent `diagnosticsSummary`, which held:

- browser family and OS, cores, workers, carry-ons;
- whether the last visit crashed, and the crash beat, trimmed;
- this run's peak memory figures, and its last 10 beats as `[minutes, heap MB, workers]` (`SUMMARY_BEATS`);
- run facts (`load` = navigation type).

Never in it: player ID, save, run note or user-agent string. The collector stores it privately under `extra:<id>` with a 180-day TTL (`collector/worker.js` `EXTRA_TTL_SECONDS`), and drops a `diagnostics` over 4 KB whole.

## Progress sends

"Send best so far" and "Send my progress every N hours" (`src/search/progressSend.ts`, `src/search/bestSoFarAuto.ts`, `src/search/submission.ts` `asProvisional`).

- **The row.** A progress send posts a provisional row (`provisional: true`, `progress: {done, total}`), plus the CSV so far. A later send or the final row replaces it (`replaces: <id>`). A Custom run's (in code: a full sweep's) provisional row is marked `stoppedEarly`, with no `proof` and no `rechecks`.
- **Spacing:**
  - The app waits `BEST_SO_FAR_GAP_MS = 30 min` between sends.
  - The automatic interval is 1-6 h (`AUTO_EVERY_MIN`, default 60 min), checked on a 15-s ticker.
  - The collector refuses a provisional send under `PROVISIONAL_GAP_MS = 25 min` after the sender's last, and more than `PROVISIONAL_PER_DAY = 48` per owner code per UTC day.
  - A final row is never held back.
- **Who may replace a row.** Only the sender, proven by the owner code, and only a row that is itself provisional. `PROVISIONAL_HOPS = 4` lets a stale `replaces` (the page died before saving the new ID) be followed forward through the rows it replaced (`collector/worker.js`, "provisional rows").
- **The CSV so far.** It is gzipped chunk by chunk (`gzipChunksCapped`), and only the compressed bytes are kept, about 23× smaller. Between chunks it yields with a `MessageChannel` message (`breathe`) rather than `setTimeout`, because Chromium throttles chained timers in a hidden tab to once a minute after 5 minutes. That throttling broke a carried-on run's send on Oct 12. Limits: `PROGRESS_CSV_TIMEOUT_MS = 5 min`, and parts of `CSV_PART_BYTES = 8 MB`, at most 8 (64 MB compressed).
- **The final send's CSV on Fastest** (`fastestUploadCsv` in `stores/chainSearch.ts`). With a leg spill it is read from the spill with per-ascension rows for the top 20,000 routes (`DEADLINE_LEG_ROUTES` in `src/search/csv.ts`, the rule By Egg Day already used), gzipped and scrubbed. If that is over the 64 MB limit it tries 5,000 routes, then none. Without a spill it is the CSV as before. Download CSV, by contrast, is the full file (above).

### Delta CSV uploads (By Egg Day)

`src/search/csvDelta.ts`, collector "the CSV so far in deltas" (Oct 12). Each progress send now uploads only the routes priced since the last send that landed, plus a small head.

- **Delta:** posted to `csvd:<run>:<seq>`, write-once.
- **Head:** the header, per-ascension rows for the top `DELTA_HEAD_LEG_ROUTES = 500` routes, and the summary header, posted to `csv:<row id>`.
- **Format:** each piece is raw DEFLATE ending in a sync flush. `GET /csv?id=` lays head and deltas end to end, adds the gzip header, an empty final block and a CRC combined from each piece's CRC, and serves one valid gzip file without recompressing.
- **Limits:** at most `MAX_DELTAS = 256` deltas per run.
- **Carry-on check:** the delta state (`run`, `seq`, `sent`, `hash`) rides in the run's saved progress. If a carry-on's priced routes hash differently at `sent`, it starts a fresh run key.
- **Cleanup:** the final send takes the run's deltas off the collector. The garbage sweep removes orphaned `csvd:` keys at UTC hours 11 and 23, after a 24-h grace.

Only By Egg Day runs use deltas. Fastest's Fast, Exact and Custom runs send their CSV whole, capped as above.

## The phone watch

`src/search/watchLink.ts` (rules and crypto), `src/composables/useWatchLink.ts` (the run side), `src/watch/phone.ts` (the page), `collector/watch.js` and `collector/migrations/0001_watch.sql`.

### The link

`watch.html#<id>.<secret>`:

- **`id`:** 16 random bytes, 22 base64url characters. The collector's lookup key.
- **`secret`:** 32 random bytes, an AES-256-GCM key. It lives only in the fragment, which browsers never send.
- **Carry-on:** the id and secret are kept in the run's saved progress, so a carry-on keeps the link.

### What gets sent

The whole heartbeat is encrypted with a fresh 12-byte IV each time: status, mode, progress, time left, best so far, label. Only `{ id, iv, ct, status }` is posted. The status stays readable so the collector can tell a quiet running run.

### Timing

| Constant | Value | Where |
|---|---|---|
| `WATCH_EVERY_MS` | 5 min, plus at once on start, end, stop or failure | `watchLink.ts` |
| `WATCH_REFRESH_MS` | the phone page reads every 60 s | `watchLink.ts` |
| `WATCH_STALE_MS` | 15 min with no report while running: the page shows the stale note, and the cron sends one ntfy alert | both |
| `WATCH_MIN_GAP_MS` | 1 write a minute per id; a status change gets through after 2 s (`WATCH_STATUS_GAP_MS`) | both |
| `WATCH_MAX_BYTES` | 2 KB body cap | `watch.js` |
| `WATCH_KEEP_MS` | rows not updated in 7 days are deleted by the cron | `watch.js` |
| `MAX_ROWS` | 5,000 watched runs at once | `watch.js` |

### Storage and notifications

- **Storage:** D1, not KV. A run posts about 290 times a day, and KV's free plan allows 1,000 writes a day for the whole account. The table is `watch(key, data, updated, notify, alerted)`, `WITHOUT ROWID`. One SQL statement does the insert or the gated update, so the rate limit costs no read. An optional `WATCH_LIMIT` binding adds a per-IP limit.
- **ntfy.sh (optional):**
  - Progress notes come every 3 h by default (`NTFY_EVERY_MIN`, 0 or 1-6 h), and contain no results unless "include results" is ticked.
  - The cron's stale alert is generic, with no link or details. The collector has nothing readable to put in it.
  - The topic is long and random, and is never served back.

## The watcher tab

`watch.html` without a fragment loads `src/watch/local.ts`. With a fragment it loads the phone page (`src/watch/main.ts`). The watcher imports only `stepAway.ts`: no Vue, no stores, no simulator, so it stays a few KB.

- **What it reads.** The run page writes a run mark (`aap.stepAway.run`) on every black-box beat and posts on the `BroadcastChannel` `aap-step-away`. The watcher checks every 30 s, and also wakes on a channel message or a storage event.
- **When it reopens.** `watchVerdict` reopens the run's page when the run is marked `running` and the heartbeat is over `STALE_MS = 2 min` old, or the run is marked `failed`. Limits:
  - at most `MAX_REOPENS_PER_HOUR = 3`;
  - a reopened page gets `REOPEN_GRACE_MS = 3 min` before it counts as stale again;
  - a run already quiet when the watcher started is treated as an old crash and left alone.
- **Separate processes.** Both tabs open each other with `noopener`, so they don't share a renderer and die together. `vite.config.ts` `watcherIsolation` also sets `Cross-Origin-Opener-Policy: same-origin` on `watch.html` alone, in dev and preview (the live site is served by `vite preview`). COOP/COEP on every page was the Oct 12 isolation that was removed.
- **Blocked pop-ups.** With `noopener`, `window.open` returns null either way. So the reopened page writes `aap.stepAway.runPageAt` when it loads. If that doesn't appear within `REOPEN_CONFIRM_MS = 20 s`, the watcher navigates to the run itself. The run page waits `WATCHER_CONFIRM_MS = 5 s` for a new watcher to check in.

## Hidden tabs and background workers

- **The page never pauses itself.** The browser may throttle or freeze a hidden tab.
- **Measured** (`analytics-2026-10-13.md`):
  - Edge/Windows: 6-12 times slower while hidden (10.6-20.6 against 109-133 routes/min).
  - Safari: 4 of 9 runs that report it lost 22-59% of wall time frozen.
- **"When this tab is in the background"** (`components/auto/BackgroundSpeed.vue`). Stores `backgroundWorkers` (localStorage `aap-background-workers`, 0 means "same as in front"). While the tab is hidden, the pool resizes to `targetWorkerCount(budget, background, hidden)`, within about a minute. This applies to the By Egg Day pool too.
- **Suspended time.** It comes from the watchdog's gaps (`suspendedSeconds`). It is reported as `run.suspendedMinutes` and taken out of `run.minutes` (`chainSearch.ts` `runMinutes`, `runCost`), so frozen time doesn't read as a slow machine. `longestStallMinutes` is the longest single gap.
- **Keep my computer awake** (`holdScreenLock`). Asks for a screen Wake Lock while the tab is visible and asks again after it is released. It can't stop a laptop sleeping when the lid closes.

## Safari

- **No memory figures.** Safari reports none, so the page can't warn before memory runs short.
- **The white page.** Running out can look like a white page with the workers still busy.
- **`SafariNotice.vue`** suggests at most `min(DEFAULT_WORKER_CAP, ceil(threads × 0.6))` workers for long runs, turning off extensions that change web pages, keeping the window open, and keeping the Mac plugged in and awake. Its "progress is saved every minute or two" fits the 20-s minimum interval, spaced out on big caches.
- **`navigationType()`** in the black box separates Safari's own "this webpage was reloaded" (`reload`) from the watcher's new tab (`navigate`).
- **Frozen time** shows up as `suspendedMinutes` on the public row.

## Results kept from an older build

Since Release 7, results the page keeps in the browser carry the identity of the code that worked them out, so an update that changes that code makes the page work them out again instead of showing old numbers as current.

- **The code identity.** At build time `src/lib/resultCodeHash.ts` takes a SHA-256 over the path and text of every input file, cut to 12 hex characters, and `vite.config.ts` defines it as `__RESULT_CODE_HASH__`. The page reads it with `resultCode()` (`src/lib/resultCode.ts`), which gives `'dev'` where nothing defines it (specs, the command line). The inputs are `src/search`, `src/auto`, `src/engine`, `src/calculations` and `src/workers`, a few named composables and `src/lib` files (the follow simulation, pricing and estimate, the build-up tracker, the A1 choice, the Right now plan), and whatever they import from `src/lib`, `src/types` and `src/calculations`. Specs, fixtures, release notes, words files and all of `src/components` and `src/stores` are left out. The build prints the hash and the file count (293 files on the Release 7 branch, Nov 1, 2026).
- **What carries it.** As part of the key: the ascension simulation (`aap-follow-sim`), its raw build-up plan (`aap-buildup-plan`) and the instant answer's pricing (`aap-follow-pricing`), so another build's record is simply not found. As an `rc` field: the held estimate (`aap-follow-estimate-held`), the tracker's kept plan (`aap.buildup.plan.<account hash>`) and the instant answer's snapshot (`aap-instant-snap:`), plus the code part of the online answers' key and payload. A missing `rc` counts as older code.
- **What happens.** An older record is shown only as stale ("From <time> (older version), checking…") while the new one is worked out; How sure is Low for it. A tracker plan is dropped once and planned again from the save loaded when the tracker next opens. Ticks, saved runs and saved answers, follows, the A1 pick, Setup and consent are never wiped.
- **Known gaps.** The stores the simulator reads (`stores/autoPlanner`, `silos`, `initialState`, `virtue` and others) and non-`.ts` data (`lib/pacificTimeTable.json`) are not in the hash, so a change there that moves results does not trigger this. My runs can't work out a whole instant answer itself: a goal whose only snapshot is an older build's is still drawn (How sure Low) until the instant answer is opened. Followed routes are priced again. The dev server works out the hash once, at start.

`SIM_SOURCE_HASH` (the simulator guard) is separate and unchanged by this.

## See also

[[Long runs]] · [[Searches in detail]] · [[Collector]] · [[Architecture]] · [[Privacy and security]] · [[Leaderboard]] · [[Technical overview]] · [[Analytics and open questions]]
