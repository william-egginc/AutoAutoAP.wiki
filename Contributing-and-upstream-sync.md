# Contributing and upstream sync

How to build and test the planner, how the repo is laid out, and how to take changes from Joo's simulator upstream without silently changing results. Paths are relative to `wasmegg/ascension-planner` unless they start with `lib/` or name the repo root.

Anything marked **Suggestion** is not written down in the repo. Everything else is quoted or derived from files and git history in the repo.

## Repo layout

The repo (`william-egginc/AutoAutoAP`) is a pnpm monorepo forked from `wasmegg-carpet/egg`, Carpet's fork of `fanaticscripter/egg`. In the local clone, `git remote -v` names that fork `upstream`.

| Path | What it is |
|---|---|
| `package.json` (root) | Workspace list, shared dev tools (eslint, prettier, typescript), `"packageManager": "pnpm@11.11.0"` |
| `pnpm-workspace.yaml` | Workspace packages (`lib`, `ui`, `eicoop`, every `wasmegg/*` tool); `minimumReleaseAge: 2880` |
| `protobuf/` | The game's `.proto` files |
| `lib/` | Shared workspace package (`lib` in imports): API, proto, artifacts, colleggtibles |
| `ui/` | Shared UI workspace package |
| `wasmegg/ascension-planner/` | This app |
| `wasmegg/ascension-planner/collector/` | The collector, a Cloudflare Worker with no build step |
| `wasmegg/ascension-planner/scripts/` | CLI (`fastsearch.ts`, `siteRun.ts`), table generator (`precompute.ts`), Node shims, `pc/` run scripts |

### Generated files you must build first

Two pairs of files in `lib/` are generated and gitignored (`lib/proto/.gitignore`, `lib/sandbox/.gitignore`):

| File | Made by (`lib/Makefile`) |
|---|---|
| `lib/proto/index.js`, `lib/proto/index.d.ts` | `pnpm pbjs -p protobuf -t static-module -w es6 --force-number -o proto/index.js ../protobuf/*.proto`, then `node proto/patch-missioninfo.js`, then `pnpm pbts` |
| `lib/sandbox/schema.js`, `lib/sandbox/schema.d.ts` | `pnpm pbjs ... -o sandbox/schema.js sandbox/schema.proto`, then `pnpm pbts` |

Run `make` in `lib/` (the root `README.md` says `make init` and then `make`). The root README also lists protoc, pnpm, ets and make as requirements. Without the proto output, `vue-tsc` reports "71 errors across 29 files, every one of them 'Cannot find module ../proto'" (`netlify.toml`). That is why the Netlify command is `make -C ../../lib && pnpm build`.

Also gitignored: `dist/`, `dist-search/` (CLI build), `.env.local`, and every `*.json` in this folder except `package.json` and `tsconfig.json`. That folder is where player backups go, so they are never committed (root `.gitignore`). Release notes live in `release.ts`, not JSON, for this reason.

## Build and test

### Versions

- **pnpm**: the root `packageManager` pins `pnpm@11.11.0`. `netlify.toml` says why the pin is load-bearing: "pnpm 8 resolves two copies of vue and the built app silently drops the ui/ components". `scripts/pc/README.md` also uses pnpm 11 (`npx -y pnpm@11.11.0 ...`). The planner README's "pnpm 8+" requirement is older than that.
- **Node**: `netlify.toml` pins `NODE_VERSION = "24"`. The README says Node 24+ (26 works) for the CLI. A built `dist-search/` needs Node 22 or newer.

### Commands

From the repo root, once:

```bash
pnpm install          # workspace install, at the root (README: "not here")
make -C lib           # generates lib/proto and lib/sandbox
```

In `wasmegg/ascension-planner` (scripts from its `package.json`):

| Command | What it runs |
|---|---|
| `pnpm dev` | `vite` dev server |
| `pnpm build` | `vue-tsc --noEmit && vite build`: type check, then build to `dist/` (vite's default `outDir`; `netlify.toml` publishes `dist`) |
| `pnpm fastbuild` | `vite build` without the type check |
| `pnpm vue-tsc --noEmit` | type check only (`CLAUDE.md`) |
| `pnpm test` | `vitest run`: every `src/**/*.{test,spec}.ts` and `collector/**/*.spec.js` |
| `pnpm test:watch` / `pnpm coverage` | vitest watch / v8 coverage |
| `pnpm lint` | `eslint --ext .js,.ts,.vue src` |
| `pnpm format` | `prettier --write "src/**/*.{js,ts,vue}"` |
| `pnpm search:build` | `vite build --config vite.search.config.ts` to `dist-search/` (`fastsearch.js`, `chain-worker.js`) |
| `pnpm fastsearch` | `node dist-search/fastsearch.js` |
| `make` | `clean` then `dist`: `pnpm build` and `../_tools/build.py dist ...` (`Makefile`) |

Notes from `vitest.config.ts`:

- The environment is `node`. Component specs render with `vue/server-renderer`, so no DOM library is needed.
- `VITE_SUBMIT_URL` is forced to `''` in tests, so no spec reaches a real collector even if `.env.local` sets one.
- `testTimeout` is 20 s, because simulator specs (`src/auto/shifts/c1.spec.ts` and others) run real builds of 4-5 s.
- The collector's specs run here "so `pnpm test` is still the one thing that has to pass".

`pnpm build` also warns when `src/` has commits newer than `release.ts`'s last commit (`vite.config.ts` `warnIfReleaseStale`).

## Code style

- **Prettier** (root `.prettierrc.json`): `printWidth: 120`, `singleQuote: true`, `semi: true`, `trailingComma: "es5"`, `arrowParens: "avoid"`, `tabWidth: 2`, `endOfLine: "lf"`.
- **ESLint** (root `eslint.config.mjs`): typescript-eslint, `eslint-plugin-vue` flat/recommended, `eslint-plugin-prettier/recommended`. It ignores the generated `lib/proto` and `lib/sandbox` files.
- **Vue 3** with `<script setup lang="ts">`. **Pinia** stores in `src/stores/`. Composables in `src/composables/`. The action executor pattern is in `src/lib/actions/executors/` (`CLAUDE.md`).
- `DESIGN.md` (upstream's component architecture) asks for "No Logic in Components": math and calculations go in separate `.ts` files. The search layer follows this. `src/search/*` is pure TS with specs next to each file, and components such as `InstantRoute.vue` own only workers and state.
- The house habit in `src/search/*` is to explain WHY at the top of each module, often with the measurement behind it. `driver.ts` begins "READ THIS BEFORE CHANGING ANY OF IT".
- Commit messages in this fork start with the area (`ascension-planner: ...`, `Low-TE gate: ...`) and explain the reason and the measurement in the body. See `git log` for examples.

## Branches and worktrees

What the repo itself shows (`README.md`, `git branch`, merge history):

- The site is built from the **`ascension-chain-search`** branch (`README.md`: "this README covers the site on the `ascension-chain-search` branch").
- The **`precompute`** branch held the instant answer and `PRECOMPUTE.md`. It has since been merged into `ascension-chain-search`.
- Work happens on short-lived topic branches (`lowte-gate`, `buildup`, `prestige-by`, `spec-words`, `spec-ui`, ...) that are merged back with `Merge branch '<topic>' into ascension-chain-search`. Several of these are checked out as git worktrees under `.claude/worktrees/` in the maintainer's clone.
- Upstream syncs come in as merge commits, for example `283ffa8c` (upstream's `ascension-planner` branch, to take Joo's ELR/earnings-set fix) and `2be051c8` "Merge upstream's automatic data updates ... up to d06c7e05; not Joo's d29a440a lookahead".

There is no written branch policy beyond this.

## What mirrors upstream, and what was changed

### Directories that come from upstream

| Directory | Upstream owner | Notes |
|---|---|---|
| `src/engine/` | Joo / Carpet's tree | Arrived with the planner merge (`b2366be6`, 28 Feb 2026). |
| `src/auto/` (except three AutoAutoAP files) | Joo | Auto Ascension Planner, added 26 May 2026. |
| `src/stores/autoPlanner.ts`, `src/stores/initialState.ts`, `src/calculations/`, `src/lib/`, most of `src/components/` | Joo / upstream | Classic, the manual planner, the game formulas. |
| `lib/`, `ui/`, other `wasmegg/*` tools, generated game data | Carpet's tree | Upstream's GitHub Actions commit data updates (events, contracts, loot). |

Ours alone: `src/search/`, `src/stores/chainSearch.ts`, `src/stores/stronger.ts`, `src/workers/chainSearch.*`, `src/workers/routeFinder.*`, `src/explorer/`, `src/watch/`, `collector/`, `scripts/precompute.ts`, `scripts/fastsearch.ts`, `scripts/siteRun.ts`, `scripts/node-*.ts`, `vite.search.config.ts`, `release.ts`.

### AutoAutoAP's commits to `src/auto` and `src/engine`

From `git log --stat -- src/auto src/engine`, excluding Joo's and Carpet's own commits, newest first:

| Commit | Date | Files | Change |
|---|---|---|---|
| `44cc7f03` | 13 Oct 2026 | `lowTeOpening.save.spec.ts`, `lowTeOpening.spec.ts` | Specs only: the low-TE gate on a real save, and its integrity measurement. |
| `7fb46bb9` | 13 Oct 2026 | `ascension.ts`, `buildUp.ts`, `lowTeOpening.ts` (new), `shifts/c1.ts`, `shifts/c3.ts`, `engine/types.ts`, `buildUp.lowTe.spec.ts` | The low-TE gate: Joo's PR 717 C1/K1/I1 rounds, only for builds below TE 120 whose I1 stalls past 4 h. |
| `0059d471` | 10 Oct 2026 | `buildUp.ts` (new), `shifts/c3.ts`, `shifts/helpers/actionHelpers.ts`, `buildUp.spec.ts` | Continue my build-up, and `C3Params.stayOnCuriosity`. |
| `d36cdbe5` | 9 Oct 2026 | `useAscensionGenerator.ts` | First ascension follows Classic: `auto` / `continue` / `fresh` replaces `forceContinue`; Classic keeps the pick when regenerating. |
| `cf5aca19` | 5 Oct 2026 | `hold.ts` (new), `ascension.ts`, `engine/types.ts`, `hold.spec.ts` | Optional hold for the player's hours before each egg shift (`SimulationContext.holdUntil`), crediting what the farm lays. |
| `a7d70e4f` | 29 Sep 2026 | `export.ts`, `useAscensionGenerator.ts` | Exported plans carry the search's time-off cuts (`timeOffCuts`), tied to the plan start. |
| `afe07874` | 29 Sep 2026 | `useAscensionGenerator.ts` | No continue for A1 when time off moves A1's start. |
| `c6453eac` | 29 Sep 2026 | `useAscensionGenerator.ts` | Plans built from a search include its time off (cuts act as end-time overrides). |
| `c4f48b52` | 24 Sep 2026 | `ascension.ts`, `engine/compute.ts` | Plan start defaults to now; catch-up from the save's last sync is capped at what the silos hold (`src/lib/saveAge.ts`). |
| `ba999eb7` | 22 Sep 2026 | `shifts/helpers/earningsSet.ts` (deleted) | Removed an orphaned `ensureEarningsSetEquipped`, made redundant by upstream's C1 fix. |
| `0eb38338` | 20 Sep 2026 | `shifts/c1.ts`, `shifts/helpers/earningsSet.ts` | Equip the earnings set before C1 buys. Superseded two days later by Joo's `fc826760`, taken in merge `283ffa8c`. |
| `0527db42` | 10 Sep 2026 | `useAscensionGenerator.ts` | Classic's continue variant is scored on `getOptimalELRSet`, not the equipped set. The README calls this a "do not skip" change. |
| `5e931fad` | 16 Jun 2026 | `engine/types.ts` | Carpet: a type import fix after a lib update (upstream, listed for completeness). |

The upstream files AutoAutoAP touches are `ascension.ts`, `shifts/c1.ts`, `shifts/c3.ts`, `shifts/helpers/actionHelpers.ts`, `useAscensionGenerator.ts`, `export.ts`, `engine/compute.ts` and `engine/types.ts`. Expect merge conflicts there. Every low-TE edit is marked `// LOW-TE GATE (temporary until Joo's PR 717 merges)`, so `grep -rn "LOW-TE GATE" src` lists them all.

### Upstream work not in the AutoAutoAP branch (as of the local refs)

Based on the last fetched refs, not a live check:

- `carpet/pr717`: `c6a8e406` "test out the cki cki start for AAP", `892e5f63`, `85dd6af2` "unlock T12 on C3". We carry a gated port of these (`lowTeOpening.ts`).
- `upstream/main` (last commit 13 Oct 2026) has ascension-planner commits not yet merged:
  - `d29a440a` "add AAP code to do lookaheads for earnings optimizations on c2 and c3". Explicitly left out in `2be051c8` and `4c8c3e48` ("not Joo's d29a440a lookahead"). It is left out on purpose: it changes results for every account below TE 340, and so every table built from the simulator. It waits for Joo's PR 717 to merge, then one full merge and a full table rebuild.
  - `44195ebc`, `957f9d99` "remove casts" (touch `ascension.ts`, `c3.ts`, `advanceTime.ts`, `ShiftSummary.vue`).
  - `dd3f0f97`, which looks like a rebased copy of `fc826760` (the ELR/earnings fix already merged).

## Merging upstream safely

The guard and the specs below are in the repo. The order is a **suggestion** built from them.

1. **Fetch and look first.** For example, run `git log --stat HEAD..upstream/main -- wasmegg/ascension-planner/src/auto wasmegg/ascension-planner/src/engine`. Data-only commits (events, contracts, loot) have been merged on their own before (`2be051c8`).
2. **Merge into a topic branch**, not `ascension-chain-search` directly (this matches the history).
3. **Resolve conflicts against AutoAutoAP's hooks.** Keep the `holdForPlayer` calls (`ascension.ts`), the `stayOnCuriosity` branch in C3's step 1, and the LOW-TE GATE blocks. If upstream now contains PR 717, the gate's own comment says it is "temporary until Joo's PR 717 merges": take Joo's version and remove `lowTeOpening.ts` and the marked blocks. That is a results change (step 5).
   - Check for both copies surviving. In `283ffa8c` git auto-merged `c1.ts` "without a conflict and kept BOTH implementations".
4. **Run the full suite:** `pnpm test`, `pnpm lint`, `pnpm build` (type check included).
5. **The SIM hash guard** (`src/search/simVersion.spec.ts`) will fail if anything in `src/engine`, `src/auto`, `src/search/tableBuild.ts` or `src/search/precomputedLeg.ts` changed. Decide which case it is (`src/search/simVersion.ts`):
   - **Results changed** (any table cell can move): bump `SIM_VERSION` (a date and a word, like `2026-10-13-lowte-gate`) and update `SIM_SOURCE_HASH`. The tables need regenerating, or restamping after a bitcheck shows them identical.
   - **Refactor or comment only**, with the bitcheck identical: paste the new hash into `SIM_SOURCE_HASH` only.
   - Not covered by the hash: `lib/` and `src/calculations/`. An upstream change there that moves results "still needs a bump by hand".
6. **Consistency checks that exist:**
   - `src/auto/lowTeOpening.save.spec.ts`: the full simulator on a real save. At TE 200, 300 and 400 it pins the numbers the code gave before the gate (from build `c97f2423`), so any drift above the cutoff fails. It reads a private save (`LOWTE_SAVE` env var) and is **skipped when the save is absent**, so a plain `pnpm test` on a fresh clone does not run it.
   - `src/auto/buildUp.lowTe.spec.ts`, `buildUp.spec.ts`, `hold.spec.ts`, `lowTeOpening.spec.ts`: AutoAutoAP's hooks.
   - `src/auto/shifts/c1.spec.ts`, `k3.spec.ts`, `te-wait.spec.ts`: Joo's shift specs.
   - `src/search/precomputedLeg.spec.ts`: `sweepTails` against `tailTo` on random builds. `src/search/chain*.spec.ts`: the evaluator (handoff, holds, hours, time off, first leg).
   - `scripts/precompute.ts --verify`, `--verify-continue`, `--verify-table`, `--verify-cells` and `--route ... --check --brute`: table against simulator. These are heavy; run them on a machine set aside for it.
   - The README's reproduction check: a named route on a reference backup "must print `741d 23h`". It needs that backup, which is not in the repo.
   - There is **no spec that compares the simulator with the game itself**. Accuracy against real play is measured from board data, not in tests (see [[Reliability]]).
7. **Tell the table generator** (`scripts/precompute.ts`, header "MODES"), if `SIM_VERSION` was bumped:
   - Regenerate into a new `--out` directory. `--generate` refuses to add cells to a directory stamped with another simulator unless `--allow-sim-change` is passed "once a bitcheck shows the cells are identical".
   - Or, if a bitcheck shows the cells identical: `--stamp-sim --dir DIR --write`, then `--manifest` so `tables.json` carries the stamp.
   - `--verify-cells --table DIR` rebuilds a few cells with the current code and compares them to the bit.
   - Until the tables carry the new stamp, the page says so on the instant answer (`tableSimMismatch`).

The bitcheck script (`bitcheck-head.sh`) lives outside the repo, in the maintainer's tools folder.

## Release process

Visible in `release.ts` and `README.md` ("Update notes", "Loud or quiet"):

- `release.ts` exports `{ reloadIfBuiltBefore, note, history }`. `vite.config.ts` writes it into `version.json`, `src/composables/useNewVersion.ts` reads it, and `src/components/NewVersionBanner.vue` shows it.
- **`history`**: one entry per deploy players will notice, **newest first**, one line each, at most about 8. Each has `at` (deploy time, ISO UTC), `note` (cut at 200 chars) and an optional `level`.
- **Levels**: small (default; a quiet corner note); `level: 'big'` (a banner, "New on the planner: ...", for a new view, a new way to search, or a change in what the planner does); essential (asks the player to reload).
- **`reloadIfBuiltBefore`** drives essential and nothing else. Use it only for a fix an open tab could trip over (for example the collector now refuses what old tabs send, or a bug that corrupts saved runs or submissions). Never use it for features. The file says: "Ask the user before using it". In practice that means only with Williamthe5thc's OK. It currently reads `2026-10-05T06:22:00Z`.
- A running search resumes from its checkpoint after a reload (`README.md`).
- Deploy target: `netlify.toml` builds this workspace alone (base directory `wasmegg/ascension-planner`, command `make -C ../../lib && pnpm build`, publish `dist`). `vite.config.ts` keeps the previous builds' chunks, so a tab opened before a deploy can still load its lazy chunks.

**Suggestion** (not written in the repo): before a deploy, run `pnpm test` and `pnpm build`, add the `release.ts` entry in the same commit as the change, and say in the commit body whether `SIM_VERSION` moved.

## See also

[[Architecture]] · [[Technical overview]] · [[Tables and the route finder]] · [[Reliability]] · [[Collector]] · [[Build-up and low-TE accounts]] · [[Home]]
