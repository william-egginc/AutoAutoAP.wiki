# How it works in pseudocode

*Written Oct 18, 2026; updated Oct 26, 2026.*

Paths are relative to `wasmegg/ascension-planner`. Detail: [[Tables and the route finder]], [[Architecture]], [[Instant answer]], [[Searches in detail]].

## 0. The layers

```
Joo's simulator      src/engine, src/auto      plays ONE ascension shift by shift (C1 K1 I1 C2 K2 R1 C3 H1 K3 C4 I2 R2 H2)
AutoAutoAP layer     src/search                prices routes (chains of stops) with that simulator, searches, tables
site                 src/components, stores    Vue 3 + Pinia; workers run the simulator in parallel
command line         scripts/*.ts              the same store and search in Node (fastsearch, precompute)
collector            collector/*.js            Cloudflare Worker + KV and D1: the leaderboard, CSVs, instant records,
                                               followed routes, saved sharing choices and Setup
```

## 1. Pricing one route (the core of everything)

```
priceRoute(save, start_time, stops = [197, 222, 247, 285, 313]):
    state = startStateFrom(save)                 # TE, eggs delivered per egg, research, artifacts
    t = start_time
    for each stop in stops:
        if first leg: options = [continue current ascension, build-up, fresh build]   # player's setting decides
        else:         options = [fresh build]
        for each option, for each C3 variant (1, 2, 3 sale weeks; with/without tier 13):
            leg = Joo.runAscension(state, t, target = stop, variant)    # build, then lay until stop reached
        best = the variant whose leg reaches `stop` soonest           # pickVariant
        t = best.end   (or the next whole hour; held to the Awake hours and past the No prestige days if set)
        if Time off starts before best.end: the leg ends there at the TE it reached, and a fresh
            rebuild toward the same stop starts after the Time off
        state = deriveNextStartState(best)       # eggs delivered carry over; farm resets
    return (end time of last stop, every leg's details)
```

## 2. Why a table works (the instant answer)

A fresh ascension = **build** (C1..R1, C3's sale weeks, H1, K3's vehicles) + **tail** (lay at peak delivery until each egg's share of the stop is reached).
- The build depends only on: the **start TE**, the **Pacific hour of the week** (the Research Sale and Monday 2x are at fixed Pacific times), and the **gear/epic research/colleggtibles** (fixed per table).
- The tail is arithmetic from the build's result (peak delivery rate, eggs delivered so far).

So the builds are precomputed once, and the tails are worked out on the spot.

## 3. Building a table (scripts/precompute.ts --generate)

```
for start_TE in 120..489 (top down; one file per TE; resumable; --max-start-te can stop it lower, e.g. 339):
    for hour in 0..167 (Pacific hour of week, hour 0 = Monday 12:00 am PT, in a fixed reference week Jan 11 2027):
        state = canonicalStartState(save_gear, start_TE)   # as if the last ascension just ended at that TE:
                                                           # reset farm, TE spread over the 5 eggs, each exactly on its threshold
        builds = []
        for variant in C3 variants (1-3 sales x tier 13 or not; tier 13 only from TE 190):
            run Joo's simulator through the build only (C1 .. K3 purchases)
            builds.append(BuildParams{ sales, tier13, waitStart, saleEnd, peakELR, delivered[5] })
        cell[start_TE][hour] = builds
pack all cells -> table-v2.bin  (header JSON + float64s; 9 numbers per build in version 1,
                                 16 in version 2, which adds what a held tail needs)
```

A full 120-489 table is 370 TEs × 168 hours = 62,160 cells, each with up to 6 builds. The file names are: maxed gear (`table-v2.bin`; `table.bin` is the version 1 file older pages read), common gear sets (`gear-<hash>.bin`, or `gear-<hash>.v2.bin` for version 2), and accounts' own gear (`acct-<hash>.bin` / `acct-<hash>.v2.bin`). Which of these are deployed, and over which TE range, is not recorded in the repository.

## 4. Using a table in the browser (the instant answer)

```
pick table (search/instantCompute.ts): own table if it matches your gear and this simulator,
            else a gear table built on exactly your gear (to TE 339, the maxed table above),
            else the maxed table moved to your gear (form G), else the maxed table itself
findRoutes(table, your save):                            # label-setting search over (ascensions, TE), one pass upward
    arrivals = your first leg's options to every stop
    for TE upward:
        for each arrival at this TE (keep only unbeaten: earlier AND at least as many eggs):
            cell = table[TE][pacificHour(arrival.time)]
            for each build in cell: rebase onto the arrival's real egg counts
            sweep the tail to every stop above -> new arrivals (fastest build per stop)
    return the best route for every number of ascensions (1-12), in 1-2 seconds
then a Fast, Exact or Custom search = priceRoute() on routes with the real simulator (only when you press Run)
```

## 5. The searches (when you want proof, not the table's estimate)

```
Fast/Exact on Fastest:   start from the instant answer's route; solve the last stop, then move each stop
                         ±8 TE one at a time (Exact also sweeps adjacent pairs and tries one more or fewer)
Fast/Exact on a date:    for each ascension count, every route within ±1-3 TE of the instant answer's
                         route at each early stop
Custom:                  every route inside the boxes you set ("195-197:2; 209-240:1; ...")
Highest TE by a date:    each last stop found to the exact TE (bracket: one route makes the date, the next misses)
speed-ups:  legs shared between routes with the same prefix (checkpointed);
            C3 builds shared across targets from one start (release 4)
workers:    one simulator per CPU thread; the store deals out batches; a checkpoint lets a long run resume
```

## 6. Where results go

```
CSV:        Download CSV: one row per leg of every route priced (kept on disk as the run goes);
            the CSV a send uploads: legs for the top 20,000 routes only, one summary row for the rest;
            the header says what was searched, the Awake hours, gear, simulator version, workers over time
collector:  POST /submit (summary + gzipped CSV) -> KV -> /all (the Leaderboard), /mine (your runs), /csv?id=
My runs:    reads the Leaderboard rows + this browser's saved answers; it simulates the ascension you are
            in (for Next step and Next shifts) and prices a followed route on the instant answer's table
```

## 7. What a table needs

Not end dates or routes: **one simulated build per (start TE, Pacific hour of week, C3 variant)**, from a fixed gear state. Per build the table stores: `sales`, `tier13`, `waitStart` (when the build's last purchase is done and waiting starts), `saleEnd`, `peakELR` (delivery rate at the end of the build), and `delivered[5]` (eggs delivered per egg during the build). Inputs: the account's artifacts/stones inventory, epic research, colleggtibles; start TE; start time.

A possible split with the upstream simulator: **upstream exposes `buildAt(gear, startTE, startTime) -> BuildParams[]`** (the C1..K3 build for each C3 variant), and a script that runs it over the grid whenever the simulator changes. AutoAutoAP then only reads the tables, plus the upstream tail helpers (`distributeTargetTE`, `timeToEarnTE`, `computeTEEarned`).
