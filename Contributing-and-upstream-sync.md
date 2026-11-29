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

- **pnpm 11.11.0** exactly: the root `packageManager` pins `pnpm@11.11.0`, and the planner README's Requirements say to use exactly this (`corepack` or `npx -y pnpm@11.11.0 ...`). `netlify.toml` says why the pin is load-bearing: "pnpm 8 resolves two copies of vue and the built app silently drops the ui/ components". The README also warns against `pnpm self-update` or following pnpm's "update available" banner: it rewrites `package.json` and `pnpm-lock.yaml`, and plain `pnpm` then breaks.
- **Node**: `netlify.toml` pins `NODE_VERSION = "24"`, and the README asks for Node 24. A built `dist-search/` runs on Node 22 or newer (README, Requirements).

### Commands

From the repo root, once:

```bash
pnpm install          # at the repo root: it is a workspace install (README, "Install and generated files")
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

`pnpm build` also warns when `src/` has commits since `release.ts`'s last commit (`vite.config.ts` `warnIfReleaseStale`, with `src/lib/releaseNoteWarning.ts` since Release 7). The count is `git rev-list --count --no-merges` from that commit to `HEAD` over `src`, and the warning is a box whose first line starts with `RELEASE NOTE MISSING:`, so a deploy script can grep for it. Without a new note, open tabs show no update banner, so players are not told about the deploy.

## Code style

- **Prettier** (root `.prettierrc.json`): `printWidth: 120`, `singleQuote: true`, `semi: true`, `trailingComma: "es5"`, `arrowParens: "avoid"`, `tabWidth: 2`, `endOfLine: "lf"`.
- **ESLint** (root `eslint.config.mjs`): typescript-eslint, `eslint-plugin-vue` flat/recommended, `eslint-plugin-prettier/recommended`. It ignores the generated `lib/proto` and `lib/sandbox` files.
- **Type** (since Release 6). `src/styles/typeBatch1.spec.ts` and `src/styles/typeScale.spec.ts` pin these rules.
  - **Sizes:** five tokens in `tailwind.config.ts` (`theme.extend.fontSize`), the same on phone and desktop: `small` 12 px (line height 17 px), `body` 14 px (21), `title` 18 px (26), `headline` 24 px (30) and `page` 32 px (36). `headline` and `page` carry -0.02em tracking. The page title is `.heading-xl` in `src/styles/components.css`: weight 900, 28 px on a phone and 32 px from `sm`. `typeScale.spec.ts` refuses any other Tailwind text size and anything under 11 px (SVG and chart attributes aside).
  - **Caps and buttons:** one caps style, the `.label` component (`LABEL` in `tailwind.config.ts`, added as a plugin component so a scoped style can `@apply` it): 11 px, weight 700, 0.08em, upper case, for section labels, column heads, tabs and badges. No `uppercase` class is used anywhere else. Buttons are sentence case at 14 px bold (`BUTTON_TEXT` = `text-body font-bold` in `src/components/auto/resultCardStyle.ts`).
  - **Weights and tracking:** weights 400, 700 and 900 only (900 for the big answer numbers, screen titles and the page title); tracking 0, 0.08em (the label) and -0.02em (headline and page) only.
  - **No monospace font anywhere.** `tailwind.config.ts` sets `fontFamily.mono` to `inherit`, and `components.css` gives `pre`, `code`, `kbd` and `samp` the body font with `font-variant-numeric: tabular-nums`, so route chains and numbers use the body font with same-width figures. Every table cell (`td, th`) has tabular figures; a cell can opt out with `normal-nums`.
  - **Fields on phones:** below `sm` (`max-width: 639.98px`) every text-like input, select and textarea is 16 px, so iOS Safari does not zoom in on focus; checkboxes, radios, ranges, colour pickers and button inputs keep their size. That rule sits outside `@layer`, so it wins over a single utility without `!important`.
- **Vue 3** with `<script setup lang="ts">`. **Pinia** stores in `src/stores/`. Composables in `src/composables/`. The action executor pattern is in `src/lib/actions/executors/` (`CLAUDE.md`).
- `DESIGN.md` (upstream's component architecture) asks for "No Logic in Components": math and calculations go in separate `.ts` files. The search layer follows this. `src/search/*` is pure TS with specs next to each file, and components such as `InstantRoute.vue` own only workers and state.
- The house habit in `src/search/*` is to explain WHY at the top of each module, often with the measurement behind it. `driver.ts` begins "READ THIS BEFORE CHANGING ANY OF IT".
- Commit messages in this fork start with the area (`ascension-planner: ...`, `Low-TE gate: ...`) and explain the reason and the measurement in the body. See `git log` for examples.

## Branches and worktrees

What the repo itself shows (`README.md`, `git branch`, merge history):

- The site is built from the **`ascension-chain-search`** branch (`README.md`, "Repo map and branches": "`ascension-chain-search` is the main line; the site is built from it").
- The **`precompute`** branch held the instant answer and `PRECOMPUTE.md`. It has since been merged into `ascension-chain-search`.
- Work happens on short-lived topic branches (`lowte-gate`, `buildup`, `prestige-by`, `spec-words`, `spec-ui`, ...) that are merged back with `Merge branch '<topic>' into ascension-chain-search`. Several of these are checked out as git worktrees under `.claude/worktrees/` in the maintainer's clone.
- Upstream syncs come in as merge commits, for example `283ffa8c` (upstream's `ascension-planner` branch, to take Joo's ELR/earnings-set fix), `2be051c8` "Merge upstream's automatic data updates ... up to d06c7e05; not Joo's d29a440a lookahead", and `905333b2` (Oct 21, 2026) "Merge upstream/ascension-planner (Joo, 39261255) into egg-beta2: planner and engine, not the Chain Finder or Table Builder". Release candidates are put together on an integration branch (`egg-beta2-int`) that merges the topic branches before they go to `ascension-chain-search`.

There is no written branch policy beyond this.

## What mirrors upstream, and what was changed

### Directories that come from upstream

| Directory | Upstream owner | Notes |
|---|---|---|
| `src/engine/` | Joo / Carpet's tree | Arrived with the planner merge (`b2366be6`, Feb 28, 2026). |
| `src/auto/` (except three AutoAutoAP files) | Joo | Auto Ascension Planner, added May 26, 2026. |
| `src/stores/autoPlanner.ts`, `src/stores/initialState.ts`, `src/calculations/`, `src/lib/`, most of `src/components/` | Joo / upstream | Single run (once called Classic), the manual planner, the game formulas. |
| `lib/`, `ui/`, other `wasmegg/*` tools, generated game data | Carpet's tree | Upstream's GitHub Actions commit data updates (events, contracts, loot). |

AutoAutoAP's alone: `src/search/`, `src/stores/chainSearch.ts`, `src/stores/stronger.ts`, `src/workers/chainSearch.*`, `src/workers/routeFinder.*`, `src/explorer/`, `src/watch/`, `collector/`, `scripts/precompute.ts`, `scripts/fastsearch.ts`, `scripts/siteRun.ts`, `scripts/node-*.ts`, `vite.search.config.ts`, `release.ts`.

### AutoAutoAP's commits to `src/auto` and `src/engine`

From `git log --stat -- src/auto src/engine`, excluding Joo's and Carpet's own commits, newest first:

| Commit | Date | Files | Change |
|---|---|---|---|
| `905333b2` (merge) | Oct 21, 2026 | 41 files in `src/auto` and `engine/types.ts` (Joo's side plus the conflict resolutions; AutoAutoAP's edits are in `ascension.ts`, `buildUp.ts`, `lowTeOpening.ts`, `useAscensionGenerator.ts` and the specs) | Joo's planner up to `39261255`. Conflicts resolved in favour of his structure, with AutoAutoAP's holds, silo cap and continue delivery set put back on top. The low-TE gate became the opening switch (`DEFAULT_OPENING_FALLBACK = 'rounds'`, `continueOpeningRounds`). `SIM_VERSION` bumped to `2026-10-21-egg-beta2`. |
| `44cc7f03` | Oct 13, 2026 | `lowTeOpening.save.spec.ts`, `lowTeOpening.spec.ts` | Specs only: the low-TE gate on a real save, and its integrity measurement. |
| `7fb46bb9` | Oct 13, 2026 | `ascension.ts`, `buildUp.ts`, `lowTeOpening.ts` (new), `shifts/c1.ts`, `shifts/c3.ts`, `engine/types.ts`, `buildUp.lowTe.spec.ts` | The low-TE gate: Joo's PR 717 C1/K1/I1 rounds, only for builds below TE 120 whose I1 stalls past 4 h. Replaced by the opening switch in `905333b2`. |
| `0059d471` | Oct 10, 2026 | `buildUp.ts` (new), `shifts/c3.ts`, `shifts/helpers/actionHelpers.ts`, `buildUp.spec.ts` | Continue my build-up, and `C3Params.stayOnCuriosity`. |
| `d36cdbe5` | Oct 9, 2026 | `useAscensionGenerator.ts` | First ascension follows Single run (then called Classic): `auto` / `continue` / `fresh` replaces `forceContinue`; Single run keeps the pick when regenerating. |
| `cf5aca19` | Oct 5, 2026 | `hold.ts` (new), `ascension.ts`, `engine/types.ts`, `hold.spec.ts` | Optional hold for the player's hours before each egg shift (`SimulationContext.holdUntil`), crediting what the farm lays. |
| `a7d70e4f` | Sep 29, 2026 | `export.ts`, `useAscensionGenerator.ts` | Exported plans carry the search's time-off cuts (`timeOffCuts`), tied to the plan start. |
| `afe07874` | Sep 29, 2026 | `useAscensionGenerator.ts` | No continue for A1 when time off moves A1's start. |
| `c6453eac` | Sep 29, 2026 | `useAscensionGenerator.ts` | Plans built from a search include its time off (cuts act as end-time overrides). |
| `c4f48b52` | Sep 24, 2026 | `ascension.ts`, `engine/compute.ts` | Plan start defaults to now; catch-up from the save's last sync was capped at what the silos hold (`src/lib/saveAge.ts`); the cap was dropped on Nov 10, 2026. |
| `ba999eb7` | Sep 22, 2026 | `shifts/helpers/earningsSet.ts` (deleted) | Removed an orphaned `ensureEarningsSetEquipped`, made redundant by upstream's C1 fix. |
| `0eb38338` | Sep 20, 2026 | `shifts/c1.ts`, `shifts/helpers/earningsSet.ts` | Equip the earnings set before C1 buys. Superseded two days later by Joo's `fc826760`, taken in merge `283ffa8c`. |
| `0527db42` | Sep 10, 2026 | `useAscensionGenerator.ts` | Single run's continue variant is scored on `getOptimalELRSet`, not the equipped set. |
| `5e931fad` | Jun 16, 2026 | `engine/types.ts` | Carpet: a type import fix after a lib update (upstream, listed for completeness). |

The upstream files AutoAutoAP touches are `ascension.ts`, `shifts/c1.ts`, `shifts/c3.ts`, `shifts/helpers/actionHelpers.ts`, `useAscensionGenerator.ts`, `export.ts`, `engine/compute.ts` and `engine/types.ts`. Expect merge conflicts there; the Oct 21 merge had 20. Outside `src/auto`, `src/lib/artifacts/virtue.ts` carries AutoAutoAP's ELR structure cache (`2bc85621`, and `64f09e7d` for Joo's loadout-input pools), which is not covered by the simulator hash. The search side marks its use of the opening with `// LOW-TE OPENING (auto/lowTeOpening.ts)`, so `grep -rn "LOW-TE OPENING" src` lists those lines. The old `// LOW-TE GATE` markers are gone.

### Upstream work and the AutoAutoAP branch (as of the local refs)

Based on the last fetched refs (Oct 21, 2026), not a live check:

- `upstream/ascension-planner` at `39261255` is merged (`905333b2`). That brought in Joo's own merge of PR 717 (`c6a8e406` "test out the cki cki start for AAP", `892e5f63`, `85dd6af2` "unlock T12 on C3"), his v2 low-TE opening (`1571a70a`), the C2 and C3 earnings lookaheads (`d29a440a`, left out of earlier syncs until then), empty-shift dropping (`5b7c01b2`), the artifacts-and-stones editor (`2da01de4`), the wasted-H2 fix (`78ec357a`) and the "remove casts" commits (`44195ebc`, `957f9d99`).
- `upstream/main` at `934d0dc2` (data updates: loot, events, donors) is merged in `8fd474e0`. It touched no file in this app.
- Left out on purpose: Joo's Chain Finder and Table Builder tabs, with their workers, stores and `scripts/buildTable.ts`, and his `980d31e1` wait after the last TE, which only the Chain Finder used. **Try waiting before each prestige** (`WaitBeforePrestige.vue`, `src/search/delays.ts`) covers the same idea on this site, on request, for a finished search result. `src/auto/startingTE.ts` and `src/buildTable/cell.ts` and `maxedAccount.ts` came in unused; the last two are kept because one of Joo's `ascension.spec.ts` tests builds its state with them.

## Merging upstream safely

The guard and the specs below are in the repo. The order is a **suggestion** built from them.

1. **Fetch and look first.** For example, run `git log --stat HEAD..upstream/main -- wasmegg/ascension-planner/src/auto wasmegg/ascension-planner/src/engine`. Data-only commits (events, contracts, loot) have been merged on their own before (`2be051c8`).
2. **Merge into a topic branch**, not `ascension-chain-search` directly (this matches the history).
3. **Resolve conflicts against AutoAutoAP's hooks.** The Oct 21 merge kept these on top of Joo's code, and a later merge should check each survives:
   - the `holdForPlayer` calls in `ascension.ts` (`continueOpening`, `runUntilShift`, `runAscension`, `runContinueCurrent`), with the hold dropped when its shift is dropped;
   - the opening switch: the `openingFallback(context) === 'rounds'` line in `runC1K1I1Segment` and `continueOpeningRounds`, which `buildUp.ts` also calls;
   - the `stayOnCuriosity` branch in C3's step 1;
   - the catch-up capped at the silos (`c4f48b52`; dropped on Nov 10, 2026);
   - Continue scored on the best delivery set (`getOptimalELRSet`), applied after Joo's `makeContinueState` in `useAscensionGenerator.ts`;
   - the ELR structure cache in `src/lib/artifacts/virtue.ts`.
   - Check for both copies surviving. In `283ffa8c` git auto-merged `c1.ts` "without a conflict and kept BOTH implementations".
4. **Run the full suite:** `pnpm test`, `pnpm lint`, `pnpm build` (type check included).
5. **The SIM hash guard** (`src/search/simVersion.spec.ts`) will fail if anything in `src/engine`, `src/auto`, `src/search/tableBuild.ts` or `src/search/precomputedLeg.ts` changed. Decide which case it is (`src/search/simVersion.ts`):
   - **Results changed** (any table cell can move): bump `SIM_VERSION` (a date and a word, like `2026-10-21-egg-beta2`) and update `SIM_SOURCE_HASH`. The tables need regenerating, or restamping after a bitcheck shows them identical.
   - **Refactor or comment only**, with the bitcheck identical: paste the new hash into `SIM_SOURCE_HASH` only.
   - Not covered by the hash: `lib/` and `src/calculations/`. An upstream change there that moves results "still needs a bump by hand".
6. **Consistency checks that exist:**
   - `src/auto/lowTeOpening.save.spec.ts`: the opening switch on a real save, the full simulator end to end. From TE 75, 93 and 105 it checks that both `rounds` and `v2` reach the goal, that the rounds keep the player's hours, and that the integrity check measures the rounds. At TE 200, 300 and 400, where the first pass maxes the habs, it pins the merged simulator's numbers (`PINNED`), with what the code before the merge gave kept beside them (`BEFORE_EGG_BETA2`). It reads a private save (`LOWTE_SAVE` env var) and runs only with `AAP_SLOW_SPECS=1`, so a plain `pnpm test` does not run it. It is the only spec that exercises Joo's v2 openings on a real account.
   - `src/auto/buildUp.lowTe.spec.ts` (the rounds at any TE), `buildUp.spec.ts`, `hold.spec.ts`, `lowTeOpening.spec.ts` (the switch's default and override): AutoAutoAP's hooks.
   - Other slow specs behind `AAP_SLOW_SPECS=1`: `leg.shareBuild.save.spec.ts`, `workerBackup.spec.ts`, and one of Joo's `shifts/c2.spec.ts` tests (it timed out on slower machines).
   - `src/auto/shifts/c1.spec.ts`, `k3.spec.ts`, `te-wait.spec.ts`: Joo's shift specs.
   - `src/search/precomputedLeg.spec.ts`: `sweepTails` against `tailTo` on random builds. `src/search/chain*.spec.ts`: the evaluator (handoff, holds, hours, time off, first ascension).
   - `scripts/precompute.ts --verify`, `--verify-continue`, `--verify-table`, `--verify-cells` and `--route ... --check --brute`: table against simulator. These are heavy; run them on a machine set aside for it.
   - The reproduction check in `src/search/chain.spec.ts`: one named route on a private reference backup must come out at `741d 23h` through the search's evaluator, the same as the CLI command in the spec's header. It is skipped without that backup, which is not in the repo.
   - There is **no spec that compares the simulator with the game itself**. Accuracy against real play is measured from Leaderboard data, not in tests (see [[Reliability]]).
7. **Tell the table generator** (`scripts/precompute.ts`, header "MODES"), if `SIM_VERSION` was bumped:
   - Regenerate into a new `--out` directory. `--generate` refuses to add cells to a directory stamped with another simulator unless `--allow-sim-change` is passed "once a bitcheck shows the cells are identical".
   - Or, if a bitcheck shows the cells identical: `--stamp-sim --dir DIR --write`, then `--manifest` so `tables.json` carries the stamp.
   - `--verify-cells --table DIR` rebuilds a few cells with the current code and compares them to the bit.
   - Until the tables carry the new stamp, the page says so on the instant answer (`tableSimMismatch`).

The bitcheck script (`bitcheck-head.sh`) lives outside the repo, in the maintainer's tools folder.

## Release process

Visible in `release.ts` (its header comment), `vite.config.ts`, `src/lib/updateNotes.ts` and `src/components/NewVersionBanner.vue`:

- `release.ts` exports `{ reloadIfBuiltBefore, note, history }`. `vite.config.ts` writes it into `version.json`, `src/composables/useNewVersion.ts` reads it, and `src/components/NewVersionBanner.vue` shows it. Since Release 6 the top-level `note` in `version.json` is written empty and never shown.
- **`history`**: one entry per deploy players will notice, **newest first**, one line each, at most about 8. Each has `at` (deploy time, ISO UTC), `note` (cut at 200 chars) and an optional `level`.
- **Levels**: small (default; a quiet corner note); `level: 'big'` (a banner, "New on the planner: ...", for a new view, a new way to search, or a change in what the planner does); essential (asks the player to reload).
- **Which notes a tab lists** (`src/lib/updateNotes.ts` `notesNewerThan`, since Release 6): only the `history` entries new to the tab's own build, newest first, at most 3 (`MAX_SHOWN`, 5 until Release 7), then "+N more" (new notes only). Notes the tab already carries are not listed. Each note is cut at 200 characters. A note's identity is its `at`. Two values are baked into each build by `vite.config.ts` `define`: `__BUILD_TIME__` and `__BUILD_NOTE_ATS__` (the `at` of every note in that build's own `release.ts`). A note counts as new only when its `at` is later than the build time **and** the build does not already carry it; the second test is needed because `at` is the go-live time, usually set after the build was made. Missing build info means no list.
  - Small: "Small update available." and the list, then "No need to reload: you'll get it on your next visit." Buttons: Reload anyway (quiet) and Dismiss. Since Release 7, with no note new to the tab there is no small banner at all (`useNewVersion.ts` `bannerFor`); a later build with a new note still shows one.
  - Big: "New on the planner:" and the list, then "You’ll get it next time you open the page, or reload when convenient." Buttons: Dismiss, Reload.
  - Essential: "Please reload: this tab is missing a fix from a newer version.", then "Also new:" and the list.
  - `release.ts`'s own header still describes the older wording ("(and N earlier updates)"); the banner follows `updateNotes.ts`.
- **`reloadIfBuiltBefore`** drives essential and nothing else. Use it only for a fix an open tab could trip over (for example the collector now refuses what old tabs send, or a bug that corrupts saved runs or submissions). Never use it for features. The file says: "Ask the user before using it". In practice that means only with Williamthe5thc's OK. It currently reads `2026-10-17T23:00:00Z`.
- A running search carries on from its saved progress after a reload or a crash (`src/search/persistence.ts`; see [[Reliability]]). The CLI does the same when the same command is run again in the same `--out` directory (README, "The command line (`fastsearch`)").
- Deploy target: `netlify.toml` builds this workspace alone (base directory `wasmegg/ascension-planner`, command `make -C ../../lib && pnpm build`, publish `dist`). `vite.config.ts` keeps the previous builds' chunks, so a tab opened before a deploy can still load its lazy chunks.

**Suggestion** (not written in the repo): before a deploy, run `pnpm test` and `pnpm build`, add the `release.ts` entry in the same commit as the change, and say in the commit body whether `SIM_VERSION` moved.

## See also

[[Architecture]] · [[Technical overview]] · [[Tables and the route finder]] · [[Reliability]] · [[Collector]] · [[Build-up and low-TE accounts]] · [[Home]]
