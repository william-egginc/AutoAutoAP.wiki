# Technical overview

For developers and testers who read code. These pages describe how the planner is built, with file paths (relative to `wasmegg/ascension-planner`), constants and measured costs. The player pages ([[Home]]) explain what the tool does; these explain why and how.

The planner is an unofficial fan tool built on **Joo's** Auto Ascension Planner (the simulator) and the **wasmegg** tools by **Carpet**. It is not affiliated with Auxbrain. The maintainer is **Williamthe5thc**.

## Pages

| Page | What it covers |
|---|---|
| [[Architecture]] | Joo's simulator versus the AutoAutoAP layer, where AutoAutoAP hooks into the simulator, the shared build to C3, the SIM_VERSION guard, the data flow of one request, a module map |
| [[Tables and the route finder]] | How the precomputed tables are built, gear keys and aliases, the k and scale correction, the bit-check, the generator, the route finder, what happens with no table for a TE, known errors |
| [[Helping build tables]] | The steps for a player lending a Windows PC to build instant-answer tables: Node, the kit, the run script, stopping and resuming, what is sent back and how it is checked |
| [[Searches in detail]] | The Run button and its Leaderboard tick, Fast and Exact and their stages, Custom (in code: the exhaustive search) and big boxes, By Egg Day and its no-instant-answer fallback, Prefer fewer ascensions, Awake hours, No prestige days and Time off, Try waiting before each prestige, Prestige by, what a CSV records, measured costs |
| [[Reliability]] | The worker pool and memory, the per-ascension detail kept on disk (the leg spill), carry-on, the black box, delta CSVs, progress sends, the phone watch, hidden tabs |
| [[Collector]] | The Cloudflare Worker: endpoints (including `/follow` and `/prefs`), keys, retention, the stored fields, quarantine, hidden rows, the hourly sweep |
| [[Analytics and open questions]] | What the Leaderboard data shows so far, with its limits, and what is still open |
| [[Contributing and upstream sync]] | Building and testing, repo layout, code style and type, the update banner, keeping the simulator in step with Joo's repository |

## How the pieces fit

1. The browser loads your save (through a small relay) and runs everything locally: the **instant answer** from a precomputed table, then, only when you press Run on the Search card, a **Fast**, **Exact** or **Custom** search that prices routes with the full simulator in web workers.
2. The simulator itself (`src/auto`, `src/engine`) is Joo's. The AutoAutoAP layer (`src/search`, `src/stores/chainSearch.ts`, the workers, the tables) sits on top and calls it.
3. A result row (and optionally a CSV) goes to the **collector**, a Cloudflare Worker with KV and D1 storage, only when the player sends it: Run with "Send the result to the Leaderboard when it finishes" ticked, or a send button. The collector also keeps each account's followed route (`/follow`) and its sharing choices and Setup (`/prefs`), under a key made from the player ID, never the ID itself.
4. A guard (`src/search/simVersion.spec.ts`) hashes the simulator sources, so a change that could alter results cannot slip past the tables built from it.
5. The same search code runs on Node for the command line (`scripts/fastsearch.ts`, `scripts/siteRun.ts`), for runs too long for a browser tab.

## Release 4 in the code

Release 4 is commit `5040dc75` (Oct 19, 2026). What it added, by where it lives:

| Change | Main files | Page |
|---|---|---|
| The build to C3 shared across the targets tried from one start | `src/search/leg.ts` (`legBuild`) | [[Architecture]] |
| Get a quick estimate when there is no instant answer (By Egg Day, about 15 minutes) | `src/search/autoWiden.ts`, `src/components/auto/NoInstantAnswer.vue`, `DeadlinePanel.vue` | [[Searches in detail]] |
| Suggested By Egg Day Custom boxes (then called Exhaustive) held to 20,000 sets of early stops | `src/search/deadlineSuggest.ts` (`MAX_SUGGESTED_SETS`) | [[Searches in detail]] |
| Edge warnings only for edges Widen and run again can move | `src/search/bandCheck.ts` (`findBandEdges`) | [[Searches in detail]] |
| Big-box note above 300,000 routes, confirmations above 100,000 and 500,000 | `src/search/bigBox.ts`, `BigBoxConfirm.vue`, `BigBoxNote.vue` | [[Searches in detail]], [[Long runs]] |
| Prefer fewer ascensions | `src/search/preferFewer.ts`, `PreferFewerControl.vue`, `PreferFewerNote.vue` | [[Searches in detail]] |
| Try waiting before each prestige (CLI `--try-delays`) | `src/search/delays.ts`, `src/search/chain.ts` (`delays`), `WaitBeforePrestige.vue` | [[Searches in detail]] |
| What was searched: CSV `# searched:` / `# ascensions:` lines, the `searched` field, the run details | `src/search/searched.ts`, `src/search/csv.ts`, `collector/worker.js` | [[Collector]], [[Searches in detail]] |
| `# workers:` line in By Egg Day CSVs | `src/search/runTimeline.ts` (`workersSummary`) | [[Searches in detail]] |
| CLI heap readout, clean stop near the heap limit, worker-exit guard, `last-progress.txt` | `src/search/cliHeap.ts`, `scripts/siteRun.ts` | [[Long runs]] |
| My runs: Your routes at a glance, Missing for a perfect set | `src/lib/routeScatter.ts`, `src/lib/perfectSet.ts` | [[My runs]] |

## Where the numbers come from

Measured figures carry their date, sample and method. Most are from the Leaderboard's runs so far and the samples are small; the [[Analytics and open questions]] page lists the limits. For the search math see `FOR_MATH_NERDS.md` in the repository.

## See also

[[Instant answer]], [[Fast and Exact|Search nearby]], [[Custom|Exhaustive]], [[Long runs]], [[My runs]], [[Privacy and security]]
