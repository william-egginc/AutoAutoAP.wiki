# Technical overview

For developers and testers who read code. These pages describe how the planner is built, with file paths (relative to `wasmegg/ascension-planner`), constants and measured costs. The player pages ([[Home]]) explain what the tool does; these explain why and how.

> **Beta site now, live site soon:** Hide from the public, Light's at-once pricing, search limits that follow the instant answer and the hours-filter fix are on the beta site now and are coming to the live site soon.

The planner is an unofficial fan tool built on **Joo's** Auto Ascension Planner (the simulator) and the **wasmegg** tools by **Carpet**. It is not affiliated with Auxbrain. The maintainer is **Williamthe5thc**.

## Pages

| Page | What it covers |
|---|---|
| [[Architecture]] | Joo's simulator versus our layer, where we hook into the simulator, the SIM_VERSION guard, the data flow of one request, a module map |
| [[Tables and the route finder]] | How the precomputed tables are built, gear keys and aliases, the k and scale correction, the bit-check, the generator, the route finder, known errors |
| [[Searches in detail]] | Light, Fast / Exact / Very high stages, Exhaustive, By a date, Prestige by, measured costs |
| [[Reliability]] | The worker pool and memory, carry-on, the black box, delta CSVs, progress sends, the phone watch, hidden tabs |
| [[Collector]] | The Cloudflare Worker: endpoints, keys, retention, quarantine, hidden rows, the hourly sweep |
| [[Analytics and open questions]] | What the board data shows so far, with its limits, and what is still open |
| [[Contributing and upstream sync]] | Building and testing, repo layout, keeping the simulator in step with Joo's repository |

## How the pieces fit

1. The browser loads your save (through a small relay) and runs everything locally: the **instant answer** from a precomputed table, **Check exactly** with the full simulator, then searches in web workers.
2. The simulator itself (`src/auto`, `src/engine`) is Joo's. Our layer (`src/search`, `src/stores/chainSearch.ts`, the workers, the tables) sits on top and calls it.
3. Only when you press a send button, a result row (and optionally a CSV and private diagnostics) goes to the **collector**, a Cloudflare Worker with KV and D1 storage.
4. A guard (`src/search/simVersion.spec.ts`) hashes the simulator sources, so a change that could alter results cannot slip past the tables built from it.

## Where the numbers come from

Measured figures carry their date, sample and method. Most are from the board's runs so far and the samples are small; the [[Analytics and open questions]] page lists the limits. For the search math see `FOR_MATH_NERDS.md` in the repository.

## See also

[[Instant answer]], [[Search nearby]], [[Exhaustive]], [[Long runs]], [[Privacy and security]]
