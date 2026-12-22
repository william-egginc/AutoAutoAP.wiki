# Tables and the route finder

How the precomputed table behind the instant answer is built, named, checked and shipped, and how `findRoutes` turns it into a route for every number of ascensions in a second or two.

All paths are relative to `wasmegg/ascension-planner`. Constants are quoted as they are in the code today. Player pages that cover the same ground in plain words: [[Instant answer]], [[Fast and Exact|Search nearby]], [[By Egg Day|Highest TE by a date]].

## 1. Why a table works

The simulator plays a fresh ascension in two parts (`src/search/precomputedLeg.ts`, header comment; `PRECOMPUTE.md`):

1. **The build.** C1 to R1, then the 1-, 2- and 3-sale C3 variants (with tier-13 variants), then H1 and K3's vehicle purchases. This is the expensive part. It depends only on the start TE and the Pacific hour of the week, because the weekly Research Sale and the Monday earnings boost sit at fixed Pacific times.
2. **The tail.** K3 waits for the later of the sale ending and kindness's share of the goal, then C4, I2, R2 and H2 wait for their shares, all at the build's peak delivery rate. This is arithmetic.

So the table stores each start's builds, and the tail to any stop is worked out on the spot. `tailTo` replays it with the simulator's own helpers (`distributeTargetTE`, `timeToEarnTE`, `computeTEEarned`). `sweepTails` does every stop from one build in one pass, the same numbers to the bit (checked in `src/search/precomputedLeg.spec.ts`).

The searches use the same split in another way since release 4: a worker keeps the build to C3 and reuses it for every target tried from the same start (`legBuild` in `src/search/leg.ts`; see [[Architecture]]). That is a search-side cache only. `tableBuild.ts`, `precomputedLeg.ts` and the simulator hash did not change, so no table needed rebuilding.

## 2. How a cell is built

| Thing | Value | Where |
|---|---|---|
| Key 1: start TE | one row per whole TE. Generator default `TABLE_FROM = 100` to `TABLE_TO = 489`. Deployed tables start at 120 (or at the account's TE for own tables). | `scripts/precompute.ts` |
| Key 2: start hour | `WEEK_HOURS = 168` Pacific hours, hour 0 = Monday 12:00 AM (midnight) Pacific | `precomputedLeg.ts` `pacificHourOfWeek` |
| Reference week | `REFERENCE_WEEK` = Monday January 11, 2027, 12:00 AM (midnight) Pacific. Clear of daylight-saving changes for the three weeks a 3-sale build can take from its last hour. `--generate` refuses to run if hour 0 of it is not Monday midnight Pacific. | `src/search/tableBuild.ts` |
| Builds per cell | every C3 variant that is not impossible: 1 to 3 sale weeks (`runC3Variants(..., 3, skipTier13)`), tier-13 attempts skipped below `TIER_13_MIN_STARTING_TE = 190` | `tableBuild.ts` `buildAt`, `src/search/leg.ts` |
| Stored per build | `BuildParams`: `sales`, `tier13`, `waitStart`, `saleEnd`, `peakELR`, `delivered[5]` (in `EGG_ORDER`: curiosity, kindness, integrity, resilience, humility) | `precomputedLeg.ts` |

A full 120-489 table is 370 × 168 = 62,160 cells.

**The canonical start state** (`startStateAt` in `tableBuild.ts`). Each cell starts as if the last ascension had just ended at that TE: permanent progress from the save, a reset farm, and the TE shared across the five eggs the way the simulator shares a goal (cheapest next TE first, from zero), with each egg exactly on its threshold (`canonicalDelivered`). The code says this is deliberate: the table is keyed by TE, and the Leaderboard's ascensions showed that the history behind a TE barely matters.

**Rebasing.** When a build is used, `rebase` moves it onto the route's real egg counts: the eggs the build itself delivers are added to the real counts. The comment says this is exact because the build is driven by earnings, not TE thresholds. Down a 7-ascension route the rebased builds matched the simulator one ascension at a time, where canonical counts were up to two days out (`scripts/precompute.ts --debug-chain`).

**Each cell from a fresh copy of the save.** `getOptimalELRSet` caches the first artifact structure it finds per backup object (`lib/artifacts/virtue.ts`). In a long-running generator worker, a cell's delivery set could depend on which cells that worker built before it. `buildAt` passes `sanitizeLongs(rawBackup)` so every cell is a cache miss. This was fixed on Oct 5 after a fresh process on the same machine disagreed with a stored table.

**Peak and waiting research.** `paramsOf` takes `peakELR` from `computeRealisticELR` at the K3 state's research and loadout. `k3Of` in `scripts/precompute.ts` records the research and delivery set a build waits with, from TE 400 at the reference week's hour 0 (`PEAK_TE = 400`), into `DIR/k3.json`. `--pack` also writes the table's own peak at that cell as `k3.peak`.

## 3. The file format

From `src/search/precomputedTable.ts`:

- A little-endian uint32 header length, the header as UTF-8 JSON, padding to 8 bytes, then float64s.
- For each start TE `from..to`, each of 168 hours, `slots` builds of `FIELDS = 9` numbers: `[sales + 8 if tier 13 (0 = empty slot), waitStart, saleEnd, peakELR, delivered × 5]`.
- Float64 throughout, on purpose: the tail compares egg counts with TE thresholds exactly, and a count rounded to just under its threshold would lose a whole TE.
- **Header** (`TableHeader`): `version` (1, or 2 below), `referenceWeek`, `cteBonus`, `deliveryScore`, `from`, `to`, `slots`, `builtAt`, `k3` (research, delivery, peak), `fake` (rows filled by `--fake-below`, never a real answer), `gear` (the gear stamp, on own and gear tables), `gearTo` (on a composite), `simVersion`.
- `readTable` refuses a file that is not exactly as long as the header says, so a truncated download can't quietly read as empty cells.
- **Version 2** (`src/search/tableV2.ts`, instant answer v2, Release 6): the same layout with more numbers per build, version 1's nine first, then what the page needs to replay a build's tail under the player's hours without simulating it again (`V2_FIELDS`): the K3 farm's lay and shipping rates (`layRate`, `shipRate`), when H1's and K3's shifts happen and the rate the farm lays at then (`h1At`, `h1Rate`, `k3At`, `k3Rate`), and `waitEgg`. The header names them in order (`fields`) and carries the TE thresholds (`teThresholds`); `version` is 1 or 2. `lookup` reads version 1's nine from either, so every reader works on both. What is not stored: the later shifts' times and egg counts, which depend on the target and are worked out per target (the file's header).
- Decoded cells are kept in an LRU cache of `DECODED_CELLS = 4096` per table (about 5 MB). A cell is about 1.3 KB decoded, so keeping every cell would be about 78 MB of heap per route worker.

**Sizes.** About 13 MB per full table. The gzipped copy is about a quarter: 13.4 MB to 3.2 MB (`src/search/tableFetch.ts`).

## 4. Gear keys and names

Which table a player gets is decided by the gear stamp (`src/search/tableGear.ts`).

**The gear stamp** (`gearStamp`, type `TableGear`) records what a table's builds depend on besides the start:

- the earnings set;
- the delivery set the optimizer picks with no common research (`deliveryBare`) and at the table's waiting research (`deliveryFull`);
- the waiting research itself;
- epic research and colleggtibles.

It records the sets the optimizer chooses, not the raw inventory. A new artifact that changes no choice leaves the table exact.

**File names**

| Kind | Name | How it is made |
|---|---|---|
| Maxed | `table-v2.bin` (version 2); `table.bin` (version 1) | fixed (`MAXED_TABLE_FILE`, `LEGACY_MAXED_TABLE_FILE` in `src/search/tableBracket.ts`) |
| Own account | `acct-<24 hex>.bin` | PBKDF2-SHA256 of the player ID, salt `egg-precompute-table-v1`, 200,000 iterations, 96 bits (`tableName`). The ID itself is not sent to fetch the file. |
| Gear, v3 (looked up first) | `gear-<24 hex>.bin` | first 12 bytes of SHA-256 of `canonicalGearV3(stamp)` |
| Gear, v2 canonical | same form | `canonicalGear`, `v: 2` |
| Gear, legacy | same form | the stamp as worn, minus research (before Oct 11, 2026) |

`gearTableNames` returns v3, v2, legacy, de-duplicated, and the page tries them in that order.

**Version 2 names** (Release 6, `v2TableName`, `gearTableFiles`). Pages from before instant answer v2 refuse a version 2 file, so a version 2 table never goes under a name they read: the maxed one is `table-v2.bin`, and an own or gear table is `acct-<hex>.v2.bin` / `gear-<hex>.v2.bin` (and `.v2.bin.gz`). The page tries every `.v2` name first, then the plain ones; it reads either version under either name, and a file it can't read counts as no table. The version 1 `table.bin` stays deployed for older pages and is never read by this one.

**What the key encodes.** `asWorn` turns each set into sorted artifacts and pooled, sorted stones, because each artifact's effect and each stone's effect is its own factor, whichever artifact the stone sits in. So slot order and stone split don't change the name. v3 also keeps only what the simulator reads:

- `simEpicResearch`: only the epic research in `epicResearchDefs`, each at the save's level or 0. Silo quality and warp shift are in saves but never modelled, and they split v2 names between otherwise identical accounts.
- `colleggtibleEffects`: the multipliers from `modifiersFromColleggtibleTiers`, rounded to 12 significant digits, not which eggs at which tier.

`gearChanges` compares a table's stamp with the player's by the same rules (`GEAR_RULE = 4`). An own table is used only when nothing differs.

## 5. Aliases and the manifest

- **Aliases.** A deployed gear table is copied under its newer names so a player whose stamp hashes to the v2 or v3 name finds it. The maintainer's local scripts `alias-gear-tables.sh` (v2) and `alias-gear-tables-v3.sh` (v3) do this. Both are named in `tableGear.ts` comments and live outside the repo. They copy `gear-<old>.bin` and `.bin.gz` to the new name and record the pair in `aliases.json`. The maintainer's notes say both were applied by Oct 12.
- **`tables.json`** is written by `scripts/precompute.ts --manifest`. Each entry has `file`, `bonus` (Clothed TE bonus), `k`, `from`, `simVersion`, a gear `label` (`src/search/tableLabel.ts`) and `aliases`. The maxed table's entry also carries `k3` (both `table-v2.bin`'s and `table.bin`'s when both are deployed: older pages read `table.bin`'s), so the page can work out a player's gear stamp and k before downloading any table. A delivery-set table's entry also carries `formGHeader` (the header fields the form G reads: Clothed-TE bonus, epic research, colleggtible effects, `formG`), so the page can score every delivery-set table without downloading it (Release 10, section 7). An alias file is not listed as a table of its own.
- **Readers.** `src/search/tablePrefetch.ts` (`prefetchPlan`, `gearCoverage`) and `src/search/tableBracket.ts` (`TableEntry.aliases`) treat a file and its aliases as one table.

## 6. k and scale: running on your own delivery rate

Two numbers measure delivery against another table, both from `computeRealisticELR` at a table's waiting research (`k3.research`):

- **k** (manifest, `scripts/precompute.ts` `manifest`): `rate(table's k3 delivery set) / rate(maxed table's k3 delivery set)`, both at the maxed table's waiting research and the manifest save's epic research and colleggtibles. Rounded to 4 places. The maxed table is 1.
- **scale** (`src/search/leg.ts` `instantDeliveryScale`): `rate(the best set the player's inventory can wear at k3.research) / rate(the table's k3 delivery set)`. Both use the player's own epic research and colleggtibles, so the ratio is mainly about the delivery set. It is 1 without a save.

**How scale is applied.** The finder multiplies every build's `peakELR` by `deliveryScale` (`routeFinder.ts` `scaled`) before rebasing. On a composite the high half is scaled inside `compositeTable` and the finder runs at 1. An own table, or a gear table that matches, uses scale 1 (`InstantRoute.vue` `deliveryScale`), and so does the form G (section 7), which is at the player's delivery already.

**Why this works, and where it stops.** Every wait in the tail runs at `peakELR`, so a different delivery rate changes only the arithmetic, never the build. From about TE 340 every build reaches full research, so scaling is exact there. Below that, the earnings set changes how much research a build gets through, which a rate can't capture. The page sets `FULL_RESEARCH_TE = 340` and warns when the player's bonus is more than 0.05 short or the scale is more than 0.5% from 1. A weaker earnings set is not taken off, and neither are unmaxed epic research or colleggtibles (the `progressionShort` note).

`--measured-k` on `--route` is an alternative for comparison: `buildPeak` of the player's own build at `PEAK_TE`, divided by the table's cell there. The page does not use it.

## 7. Which table a player gets

`chooseInstantTable` in `src/search/instantCompute.ts` (since Release 6 shared by the instant card, `InstantRoute.vue`, and My runs, `composables/useInstantCompute.ts`, so both read the same table), in this order:

1. **Own table**, if `acct-<name>` exists (the `.v2` name first), `gearChanges` finds nothing different, and it is stamped with this page's `SIM_VERSION`. Used whole, scale 1.
2. **Gear table** under any of `gearTableFiles`, joined to the maxed table by `compositeTable(low, high, GEAR_TABLE_TO = 340, scale)` (`GEAR_TABLE_TO` is in `instantCompute.ts`), if it is stamped with this page's simulator. The gear stamp must match exactly; there is no nearest gear table here (the nearest delivery-set table in step 3, and the gear bracket below, are separate). Every row the gear table has is used (`top = max(split − 1, low.to)`). Above that, the maxed table's rows have `peakELR × scale`. The comment cites a collector-analysis finding (B2, Oct 1) that from 340 the maxed table is exact for any gear seen on the Leaderboard. So a new gear table only needs TE up to 339.
3. **A delivery-set table moved to the player's gear** (Release 10, `src/search/nearestTable.ts`, chosen in `chooseInstantTable`; the joined answer is a `delivery:` URL, `deliveryUrl` in `precomputedTable.ts`). With no own or gear table, the page scores each listed delivery-set table that is stamped with this page's simulator and has a `formGHeader` in `tables.json` (the header fields the form G reads, so choosing downloads nothing). The score is `|ln geo|`, where `geo` is the form G's delivery move from that table for this player (`instantGearShift`). Among the tables covering the player's TE the lowest score wins; scores within 0.005 tie, and a tie goes to the table of the player's own delivery set (`deliveryTableFile`), then the one reaching higher, then the file name. The maxed table is a candidate scored the same way. When the winner's last TE is below the route's, the next winner is picked for the TE after it, and so on until the maxed table is the nearest or the only one left; the answer joins them at each `to + 1`, every part moved by its own form G. Earnings (`g`) are not in the score: the delivery tables share the earnings artifacts, and the measured picks held without it. In the notes' measurements (8 saves, 43 save by TE rows) the pick was the table nearest the exact one, or within about a point of it; weak delivery sets (the T3 metronome sets) went from +10 to +16% on the maxed table to +1.6 to +8%. Without `formGHeader` fields in `tables.json`, the older rule applies: the table for the player's own delivery set, if listed and covering the TE, then the maxed table above its last TE.
4. **The maxed table moved to the player's gear** (form G, instant answer v2, Release 6; `src/search/instantGear.ts` `instantGearShift`, `src/search/precomputedTable.ts` `gearShiftTable`, named by a `gearshift:` URL). Used when there is no own or gear table of this simulator, and no delivery-set table covers the player's TE (step 3): an own or gear table made by an older simulator gives way to it. Earnings are a row shift: a set `g` Clothed-TE points weaker earns what the maxed set earns `g` TE lower, so a build at (TE, weaker set) is read from the maxed build at TE − `g`. Delivery is scaled by the square root of the player's lay and shipping multipliers over the table's, capped at the player's own full-research peak, with a further correction below TE 300 for delivery epic research and colleggtibles (`src/search/formG.ts`). Rows that would shift below the table's first fall back to the old single scale. The form G runs at scale 1. The `instantGear.ts` header records the check behind it: per-ascension |error| p90 0.5-2.8% against nine gear tables' own cells, where the single delivery scale had been 6-42%. The measurement itself is not in the repository, so treat the figures as quoted.
5. **Maxed table** at the player's scale, only when the player's gear is as good as maxed (`nearMaxedGear`: `g` under 0.05, and the delivery scales `geo`, `k` and `kFull` each within 0.5% of 1).

A player above a table's top gets their one fresh ascension simulated live (`src/search/liveCell.ts` `liveFreshBuilds`, the generator's own `buildAt`/`paramsOf`). A player below its `from` gets no instant answer; see "No instant answer: the fallback" below.

### No instant answer: the fallback

When the route finder has nothing for the player's TE, the slot where the answer would be shows `src/components/auto/NoInstantAnswer.vue` (release 4) instead of the old amber note:

- **When it appears:** the instant answer has settled with none. Either the player's TE is below the table's lowest start ("No instant answer below TE 120.", with "Your route starts at TE N." under it), or there is no table at all ("No instant answer for your TE yet.", `noInstantHeading(null)` in `src/search/autoWiden.ts`). The folded section's summary reads "none for your TE".
- **On By Egg Day:** one button, **Get a quick estimate (about 10-15 min)** (`QUICK_ESTIMATE_LABEL`), with the line "A quick scan of 1 to 5 ascensions, then Fast and Exact near its best, held to about 15 min on this phone or computer. Stop keeps the best route so far." It runs the same fallback as Run Fast or Run Exact with no instant answer: the quick scan places a box per count around its best route, Fast and Exact's search covers those boxes, and at most one small widening round follows (`FALLBACK_BUDGET_SECONDS` = 900). While it runs, the card shows its status, **Stop & keep best**, and "Show its progress"; afterwards "See it under Fast and Exact". The button is greyed, with the reason, while Setup is still loading, another run is going, the save has a problem, or Run Fast or Run Exact would refuse (`quickEstimateIssue`). Details: [[Searches in detail]].
- **On Fastest:** there is no quick estimate of its own, because Fastest's coarse scan was retired on Oct 12. The card says the quick estimate is on By Egg Day, with **Open By Egg Day**, and that Fast and Exact still runs here, "starting from a route spaced out from your TE".
- The By Egg Day edge warning after such a run adds a line saying the search started from a rough guess (`bandCheck.ts` `noInstantAnswerText`).

**Gear bracket** (`src/search/tableBracket.ts`). Only when the player has no own or gear table, and not on small devices or for a player as good as maxed. Since Release 6 it uses only tables stamped with this page's simulator, because an older one's price is not comparable with the answer on screen. Each table is a point (bonus, k). `pickBracket` takes:

- `above`: the nearest table at least as strong on both, or the maxed table (`MAXED_TABLE_FILE`);
- `below`: the nearest table no stronger on both.

Distance is `|Δbonus| / 13.4 + |Δk| / 0.29`, with ties at `EPS_BONUS = 0.01` and `EPS_K = 0.001`. A table stronger on one number and weaker on the other is neither. Each side runs as a composite at its own `k`, and the page says the real date likely falls between the two.

## 8. Fetching and caching in the browser

- **`tableFetch.ts` `fetchTable`** fetches `NAME.bin.gz` with `cache: 'no-cache'`, so a table replaced on the server is revalidated (a 304 if unchanged). If the bytes still start with the gzip magic, `DecompressionStream` unpacks them. Anything wrong (missing, an HTML page, cut short, no `DecompressionStream`) falls back to `NAME.bin`.
- **`tablePrefetch.ts`** fetches ahead while the player is elsewhere on the site:
  - `prefetchPlan` picks the files: own table; else gear table plus the maxed table; else the table for the player's own delivery set plus the maxed table; else the maxed table plus the bracket's above and below. It does not yet fetch ahead the closest delivery-set table of step 3 of section 7 when that is not the player's own set's, so that one is fetched when the answer is worked out.
  - `prefetchFiles` fetches each `.gz` one at a time at `priority: 'low'`, reads the bytes and drops them, so they land in the HTTP cache for the workers.
  - `prefetchAllowed` skips this on Save-Data, 2G and small devices. Failures are ignored.
- **No table on the site** (missing, an HTML page in its place, or cut short): every search works without it (`PRECOMPUTE.md`). Since release 4 the instant answer's section shows the No instant answer card (above) in that case too (`InstantRoute.vue`, `data-testid="instant-no-table"`).
- **Stale simulator.** `tableSimMismatch(header)` compares the header's `simVersion` with `SIM_VERSION`. An own or gear table that differs is not used (section 7). When the table in use still differs, the instant answer says so and ends "Fast, Exact or Custom below prices them on your account." A composite keeps a stamp only if both halves agree (`jointSimVersion`).

## 9. The route finder (`src/search/routeFinder.ts`)

`findRoutes` is a label-setting search over (number of ascensions, TE), one pass upward. It returns the fastest route for every count at once.

**State and dominance.** An arrival is (TE, time, egg counts). `dominates(a, b)`: `a` is no later and has at least as many eggs on every egg. Then `a` can do anything `b` can, as soon or sooner, because a later start never ends sooner and more eggs never make a wait longer. The slack is `TIME_SLACK = 60` s and `EGG_SLACK = 1e14` eggs. Without it, near-copies that differ by the millisecond threshold buffer would never prune, and the search would do many times the work for answers seconds apart.

**Keeping arrivals.** `keepUnbeaten` keeps, per (k, TE), the unbeaten arrivals, earliest first, at most `DEFAULT_KEEP = 6`. With room for all of them the result would be the best route under the table's model. The cap is where it can miss one (see Polish).

**One step** (`expandArrivals`, split across workers by `src/search/routePool.ts`):

1. Each arrival starts its next ascension at `nextHour(time)`, the hour the table was simulated at.
2. The cell's builds are scaled, rebased onto the arrival's eggs and swept to every stop above.
3. Each stop takes the fastest build, as the simulator's `pickVariant` does.
4. Sweeps are cached by (TE, start, counts) in `SweepCache` (budget `SWEEP_BUDGET = 2048 MB` across a pool, `SAFARI_SWEEP_BUDGET = 256 MB` in Safari on a computer, `SMALL_SWEEP_BUDGET = 384 MB` on small devices; `src/search/sweepCache.ts`).

**Starting inside the sale** (`startInSale`). Inside the weekly sale, a start is also priced from its own hour's cell with `lateBy` seconds subtracted from `saleEnd`, for each build whose purchases finish at least `SALE_MARGIN = 60` s before the sale ends. The comment explains why this is exact: such a build lies wholly inside one sale window, where nothing depends on the clock but the sale's end. Whichever of on-the-hour and at-once ends sooner is kept.

**First ascension.** `firstLegOptions` prices the player's own first ascension to every stop:

- continue (`continueTailParams`);
- build-up (`buildUpTailParams`);
- a fresh build on their real eggs.

The first-ascension setting and the continue rule (`pinSeconds`, `maxContinueSeconds`) decide between them, with ties broken as `runLeg` breaks them.

**`USEFUL_STOP_MAX = 360`.** No route continues from a stop above 360, though a route can end above it. The reason in the code comment (Carpet, Oct 14): past about TE 340 a build already reaches the full laying rate, so another ascension there only adds a prestige and a rebuild. Over 650 routes on four deployed tables (start TEs 120-460, up to 10 ascensions), no fastest route had a stop above 338. The 8-10 ascension routes with stops like "318 423 475 490" were near-ties that never won. 360 leaves margin over 338. By Egg Day (`keepHighEnds`) keeps arrivals above the cap that end there. `--stop-max N|none` overrides it on the CLI.

**What it returns.**

- `best`, and `byAscensions[k]` for k up to `maxAscensions` (the page uses `MAX_ASCENSIONS = 12`).
- With a deadline: `byDate` / `byDateByAscensions`, the highest TE whose earliest arrival is in time.
- With Awake hours: `outOfHours`. An arrival whose prestige falls outside the player's Awake hours is dropped as it is made.
- `alternatives` and `dateAlternatives`: the other kept routes, which the background polish uses. (Until Release 6 Check exactly also priced a count's runner-up from them when the player's Awake hours were on.)

**Rows shown.** `fastestRowsOf` keeps counts up to `max(10, best + 2)`. `countsShown` (`src/search/instantCounts.ts`) shows counts up to the best count + 1 and puts the rest behind "Show more ascension counts". With `USEFUL_STOP_MAX`, higher counts only add stops that no longer help.

### Polish

The finder can prune a route that a later, better-aligned start would have made faster. The code's example is a Leaderboard run on Oct 6, where `164 199 223 256` lost to `165 199 223 256` mid-search and ended 12 h later. So:

- **`polishFound`, always** (every device), right after the finder. For each count, `polishRoute` moves each stop before the last by up to `reach = 2` TE, then each neighbouring pair by ±1 together. It keeps only routes more than 60 s sooner, up to 20 rounds until nothing improves. On By Egg Day, a move must stay in time at the same TE or higher, and inside the player's Awake hours. Prefixes are memoised (`priceChain` memo).
- **Background polish** (`STRONG_POLISH = { wide: 8, candidates: 3 }` in `InstantRoute.vue`), after the answer is shown, on one worker. It is skipped on small devices.
  - It takes up to 3 of the finder's kept routes per count.
  - `widenRoute` searches the first two stops together, ±8 TE each, then runs the local search.
  - A row is swapped only if the new route is sooner, or by a date a higher TE or more to spare (`polishGains`), with a note saying what improved.
  - Measured on `--prune-bench --wide 8 --candidates 3`: misses of over an hour fell from 7 to 5 of 1,408, and it was never worse. It costs about 0.5 s a count in the browser (comment on `STRONG_POLISH`).
- **Benchmark** (`PRECOMPUTE.md`; `--prune-bench`): 11 tables, 352 random starts, 1-4 ascensions, every route enumerated. The finder alone was more than an hour behind the best route in 0.8% of cases, worst 27 h on routes of hundreds of days.

## 10. instantIntegrity

`src/search/instantIntegrity.ts` makes sure the instant answer never shows routes for an account that stalls on its first Integrity shift. It uses the store's own measurement and the thresholds in `src/search/rules.ts`:

| Wait on first Integrity shift | What the panel does |
|---|---|
| check still running | routes held back (`holdsRoutes`) |
| over `INTEGRITY_WARN_SECONDS` (3600 s) | routes shown, amber note. On the maxed or gear table it adds that the instant answer's dates may leave the wait out. |
| over `INTEGRITY_BLOCK_SECONDS` (7 days) | no routes, Clothed TE advice against `CTE_CLEARS = 225` |

`lowTeOpeningNote` covers the opening rounds. Since Oct 21, 2026 every fresh build starts with one C1, K1, I1 pass (I1 capped at 4 h), and a build whose pass can't max the habs takes more rounds, at any TE (`src/auto/lowTeOpening.ts`, the opening switch; see [[Architecture]]). The store measures this with the same integrity check (`integrityCheck` in `src/search/leg.ts`, `LowTeOpeningInfo`: rounds and how long until the habs are maxed). When the account's fresh build needs more than one round, the note says so and that the instant answer's dates for those ascensions are rough, ending "a Fast search prices the low-TE opening." With the rounds, the first Integrity shift is not a stall, so the wait measured is 0 unless the opening ran into its backstop (round `MAX_OPENING_ROUNDS` = 10, whose I1 is uncapped).

Tables stamped `2026-10-13-lowte-gate` come from the simulator before Oct 21, 2026. Its low-TE gate used the rounds only below TE 120, the lowest start those tables cover, so none of their cells take the rounds. A table rebuilt with the current simulator can: a weak-gear cell whose first pass can't max the habs now takes the rounds.

## 11. The generator CLI (`scripts/precompute.ts`)

This is a Node CLI, bundled by `vite.search.config.ts` (`npx vite build --config vite.search.config.ts --outDir DIR`). It loads a save with `--backup FILE.json` the way the site does. The main options for tables:

| Option | What it does |
|---|---|
| `--generate --out DIR` | Build every start TE × 168 hours, one `DIR/te-NNN.jsonl` per TE (lines `{te, h, builds}`), plus `meta.json` and `k3.json`. Top down, because a route climbs through every TE, so the table is usable from the top first. Resumable: finished TEs are skipped. |
| `--v2` | With `--generate`: version 2 cells (each build also carries its extras); `--pack` then writes version 2. With `--table-name` or `--gear-name`: the `.v2` file name. A folder holds one kind only. |
| `--v2-check --backup SAVE --cells TE:H,…` | Version 2 cells against the simulator (`v2Check`). |
| `--from TE` / `--to TE` | Range. Defaults `TABLE_FROM = 100`, `TABLE_TO = 489`. |
| `--max-start-te N` | Build no start TE above N (`to = min(--to, --max-start-te)`). Comment: the next rebuild stops at 339, because above the useful stops the page simulates a player's one ascension live (`liveCell.ts`). |
| `--jobs N` | Child processes (`fork`, `--generate-worker`). Default 4. |
| `--allow-sim-change` | Let `--generate` add to a DIR whose cells came from another `SIM_VERSION`. Only after a bit-check shows the cells identical. |
| `--reference` | Build on a perfect maxed account: `REFERENCE_ADDITIONS` adds a T4L quantum metronome and T4 stones to the save's owned artifacts. |
| `--combos FILE --combo NAME` | Put a gear combination in place of the save's inventory. |
| `--k3 --table DIR` | Write `DIR/k3.json` (waiting research and delivery set). |
| `--verify-cells --table DIR [--tes …] [--hours …] [--show-diff]` | The bit-check (section 12). Default TEs: lowest, highest and three between; default hours `0,83,167`. |
| `--pack --table DIR --out FILE [--fake-below TE]` | Pack the longest contiguous run of TEs ending at the top into one `.bin`. `--fake-below` fills lower rows from the lowest real one, marked `fake`. |
| `--manifest --backup FILE [--dir public/precompute]` | Write `tables.json` (section 5). |
| `--stamp-sim --dir DIR [--sim-version V] [--write]` | Set `simVersion` in every header in DIR. Cells are copied byte for byte and read back to check. Dry run unless `--write`, which also remakes `.bin.gz`. |
| `--table-name --backup FILE` | An own table's file name. |
| `--gear-name` (`--legacy`, `--v3`), `--gear-check`, `--v3-name FILE`, `--own-check FILE`, `--restamp` | Gear names, checks, and rewriting an own table's stamp in `meta.json`. |
| `--verify`, `--verify-continue`, `--verify-table`, `--check`, `--profile` | Tail against the simulator; continue tail; table against simulator at random times (`--samples 60`, `--seed 7`, `--sale-hours H`); account summary; timing. |
| `--grid-error --table DIR` | How well an hour's builds predict a later hour's with `lateBy` (the case against a coarser grid). |
| `--route …`, `--route-bin FILE …` | The finder from the CLI (`--check`, `--brute`, `--player`, `--scaled`, `--measured-k`, `--deadline`, `--keep`, `--max-asc`, `--stop-max`, `--strong-polish`). |
| `--polish …`, `--prune-bench …` (`--starts`, `--seed`, `--wide`, `--candidates`, `--wide-all`, `--brute-from`) | Polish on one start; finder against brute force. |
| `--prestige-by …` | The experimental Prestige by line, as the page works it out. |

Gotcha from the maintainer's notes: `meta.json` keeps the last run's `from`/`to`, so set it to the full range before `--pack`.

**Tables built by helpers.** Players who lend a PC don't build from git. They get a **kit** (a zip of about 1.7 MB), install only Node v23.10.0, and run `run-list.ps1`, which calls the generator once per job:

```powershell
node dist-nc\precompute.js --backup tables\sim5\start-state.json --combos tables\sim5\stage_combos3.json --combo <c> --generate --v2 --out out\<name> --from <a> --to <b> --jobs <n>
```

`dist-nc` is the sim5 bundle from commit `f50d32e04` (on the `sim5-tables` branch) with one cache, the structure cache in `virtue.ts`, switched off by a hand edit to the compiled file (7 Dec 2026). No branch reproduces it, so a build from the repository gives slightly different numbers until the cache patch lands. `pnpm tables:build` and `pnpm tables:verify` (on the `sim5-tables` branch only) are no longer the helper route. The helper's steps are on [[Helping build tables]]. Returned folders are checked with `--check-bin` on two machines before they go to the beta site.

## 12. The bit-check

**What it verifies.** `--verify-cells` rebuilds sample cells with the code as it is now and compares `JSON.stringify` of the builds with the stored line. The files hold `JSON.stringify` of the same objects, so equal strings mean equal to the bit. It refuses a table built on another reference week, or with `--reference` given wrongly.

**The guard.** `src/search/simVersion.spec.ts` hashes `SIM_SOURCES` (`src/engine`, `src/auto`, `tableBuild.ts`, `precomputedLeg.ts`; every `.ts` except specs) and compares the hash with `SIM_SOURCE_HASH`. When it fails, someone decides which case it is (`simVersion.ts`):

- **Results changed:** bump `SIM_VERSION` (now `2026-11-14-sim5`; `2026-10-21-egg-beta2` from Oct 21 to Nov 14, 2026; `2026-10-13-lowte-gate` from Oct 13 to 21, 2026). Then regenerate the tables, or restamp them after a bit-check shows they are identical, and update the hash.
- **Results unchanged** (bit-check all identical): update `SIM_SOURCE_HASH` only.

Not everything a cell touches (`lib/`, `calculations/`) is hashed, so a change there needs a manual bump.

**When it runs.** By hand, after a simulator change or a merge. Cells made on another machine are also checked before packing. The maintainer's `bitcheck-head.sh` (outside the repo) runs `--verify-cells --hours 0,40,128` at five TEs on each deployed table with a CLI build of the commit under test, at `nice 15`. Measured in the maintainer's notes: about 6 s a cell on a Mac (Oct 11). The last full bit-check was on Oct 13, 2026 at 6:44 PM, on the merged low-TE build: 13 tables × 15 cells, 195 of 195 identical. (An earlier one on Oct 11 also came out 195 of 195.) That check covers `2026-10-13-lowte-gate`. The Oct 21 merge of Joo's planner changed results, so `SIM_VERSION` was bumped to `2026-10-21-egg-beta2` without a bit-check. A table still carrying the old stamp is shown with a note that it "was made with simulator 2026-10-13-lowte-gate, not the simulator this page runs"; since instant answer v2 an own or gear table with the old stamp is not used, and the form G (section 7) takes its place.

## 13. Cost model

These are estimates from the maintainer's notes (tables report of Oct 10 and the tables-and-PC notes of Oct 11), not code constants.

| Range | Thread-hours (estimate) |
|---|---|
| Full 120-489 | about 90 (HowItWorks: "about 90 hours of one processor core") |
| 120-339 | about 70 |
| 340-489 | about 20 |
| 190-339 | about 45 |

- Low TEs are slower: about 25 min per TE per worker at TE 250, about 7.5 min at 385.
- A 16-worker PC does about 16 thread-hours an hour: a full table in about 5-6 h.
- HowItWorks says regenerating every table for Joo's newer simulator changes would take about 55 to 70 hours on a 16-core PC.

## 14. Known errors and their size

The figures below are dated measurements quoted on Science › How it works (`HowItWorks.vue`, now `UPDATED = 'Oct 21, 2026'`) and the Oct 10 tables report. Samples are mostly one or a few accounts.

- **Exact where it should be.**
  - The tail matches the simulator to within a millionth of a second on 14,160 cases (Oct 1).
  - Whole routes on the gear a table was built for match to the second on the hour (Oct 1).
  - The instant answer against Check exactly (the full simulator on the same save; removed in Release 6): each ascension within 0.09%, each route within 1.5 h (3 shared checks, Oct 10).
- **Maxed table at scale, below TE 340.** On a test account with slightly weaker gear: median 0.48% at TE 200-299 (worst 10.8%) and 0.97% at 120-199 (1 in 10 over 6%). One record from before the Oct 10 gear-name fix claimed TE 248 by Egg Day; Check exactly (then on the instant card) gave 246-247.
- **The second ascension after a fresh first one.** In the Oct 10 analysis of 11 search CSVs:
  - Ascension 2 after a fresh ascension 1: median +3.8 h, p90 49 h, over 1% on 15% of 1,646 ascensions.
  - Ascension 2 after a build-up: median +0.07 h.
  - Ascensions 3 and later: median +0.24 h (+0.017%).

  The report puts the bias on ascension 2 down to its method: those ascensions start from the save's real eggs, which that offline method could not rebase. The site does rebase, and its exact checks were 0.000-0.002% on ascension 2.
- **On the hour against at once.**
  - Searches start the moment an ascension ends; the table starts on the next hour. On most routes the two agree within hours (the median for ascensions 3 and later above is about half the mean half-hour wait).
  - On Oct 1, ascending at once was at most 0.07% sooner on whole routes.
  - Against long searches (Oct 10): routes a median 1-1.5 h apart, but 3-5 days on 1-3% of routes. One route made its date with 9.5 h to spare on the hour and missed by 1.7 days at once.
- **Sale-timing cliffs.** Near the sale, an hour can decide between catching it and waiting a week. The `startInSale` comment's example is a Leaderboard ascension 487 to 490 from Saturday 8:03 AM Pacific: 8.96 days on the Leaderboard, a week more from the 9:00 AM cell. `startInSale` fixes that case. `--grid-error` measures the rest. The worst CSV ascensions in the Oct 10 report (+195-234 h, −92 h) were sale-boundary effects of on-the-hour against at once.
- **Finder misses.** Covered under Polish: 0.8% over an hour before polish; the background polish took misses of over an hour from 7 to 5 of 1,408.

## 15. How to regenerate and verify tables after a simulator change

What the repo documents (`simVersion.ts`, `scripts/precompute.ts`, `PRECOMPUTE.md`):

1. If `simVersion.spec.ts` fails, decide whether results changed.
2. Build the CLI from the commit under test into a scratch dir: `npx vite build --config vite.search.config.ts --outDir DIR --emptyOutDir`.
3. **Bit-check** each deployed table's source dir with `--verify-cells`. Use the same `--backup`, the same `--reference` or `--combos/--combo` as the table was built with, and a spread of `--tes` and `--hours`.
4. **All identical:** update `SIM_SOURCE_HASH` only. If `SIM_VERSION` was bumped anyway, run `--stamp-sim --dir DIR --write`, then `--manifest`.
5. **Any difference:** bump `SIM_VERSION` and regenerate. `--generate` refuses to mix simulators in one `--out` without `--allow-sim-change`. Then:
   - `--generate --v2 --out NEW --from … --to … --jobs N` (gear tables need only up to 339; `--max-start-te` caps it);
   - `--verify-cells` on a sample, on another machine if possible;
   - fix `meta.json`'s `from`/`to`, then `--pack`;
   - `gzip -k -9 -n NAME.bin` (a version 2 own or gear table goes under its `.v2.bin` name, `PRECOMPUTE.md`);
   - `--manifest`.
6. Never deploy cells built with a different engine than the page runs (`simVersion.ts`).

Suggestions (not documented as rules):

- Run `--verify-table` and `--prune-bench` on the new maxed table and compare with the figures in section 14.
- Run a Fast search on one save and compare its times with the instant answer's before deploying.
- Update the dated figures in `HowItWorks.vue` if anything moves.

## See also

[[Technical overview]] · [[Architecture]] · [[Searches in detail]] · [[Reliability]] · [[Analytics and open questions]] · [[Contributing and upstream sync]] · [[Instant answer]] · [[Fast and Exact|Search nearby]] · [[By Egg Day|Highest TE by a date]]
