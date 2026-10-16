# What our Single run adds to Joo's Auto AP

Single run is Joo's Auto Ascension Planner, running inside our site with a short list of additions around it and a few small, marked edits to his simulator.

Single run was called Your plan until 15 Oct 2026, and Classic before that. The code still says `classic` everywhere (`src/lib/siteNav.ts`: `NAMES.classic = 'Single run'`, route `#/auto/classic`). Joo wrote the planner, the shift logic (C1, K1, I1, C2, K2, R1, C3, H1, K3, C4 / I2 / R2 / H2), the build variants, the plan library and the JSON export. This page lists only what this fork changed, with the commit for each item, so Joo, Carpet and testers can tell his code from ours.

## How this was worked out

- Upstream reference: the latest upstream commit in our history is `d06c7e05` (1 Oct 2026). It is the merge-base of HEAD with `upstream/main`, `upstream/ascension-planner` and `carpet/pr717`. Joo's Auto AP code arrived through upstream (`40b7df99` "Add auto AP planner" and his later commits), not through the old `carpet/ascension-planner` branch. That branch's merge-base with us (`f2be719f`) is older than Joo's Auto AP and does not contain `src/auto` at all.
- Each item below comes from `git diff d06c7e05 HEAD` and `git log d06c7e05..HEAD` on `src/auto`, `src/engine`, `src/components/auto/AutomaticPlanner.vue`, `AscensionOverview.vue`, `ShiftSummary.vue` and `src/stores/autoPlanner.ts`. One commit in that range is Joo's own: `fc826760` ("fix ELR/Earnings sets, improve AAP shift summaries", merged in `283ffa8c`). It covers the earnings-set equip at the start of C1, the `eggsLaid` attachment change in `ascension.ts`, `auto/engine/eggs.ts` and most of the `ShiftSummary.vue` diff. Those are his work and are not listed as ours.

## What it is

- The first of the Auto Planner's three screens (`src/App.vue`, `autoView === 'classic'`). The screen's intro says: "Single run (was Your plan) is Joo's Auto AP: type the TE you want to ascend at and it lays out every ascension from your start, with the weekly Research Sale and the Monday 2× earnings boost in it."
- You type one or more target TEs (Target TE box), press Generate Plan, and it simulates every shift of every ascension on your save. It works out the build variants for each ascension and, for A1, also "continue current" when that is possible.
- The other two screens, Fastest to 490 TE and Highest TE by a date, find the stops for you. Single run only simulates the stops you give it. See [[Getting started]].

## What is the same as Joo's

- The simulator and every shift (`src/auto/shifts/*`, `src/auto/ascension.ts`), apart from the marked edits listed under "What we changed in Joo's code".
- The generator (`src/auto/useAscensionGenerator.ts`): build variants by sale count and Tier 13, the variant comparison, end-time overrides, the per-ascension dropdown (Continue Asc. / builds), Generate Plan / Update Plan.
- The ascension cards and shift summaries (`AscensionOverview.vue`, `ShiftSummary.vue`), including Joo's own September changes from `fc826760`.
- Save to library, Export (JSON, `src/auto/export.ts` `triggerPlanExport`), import (`AutoPlanImportDialog.vue`), Copy summary.
- The catch-up of the farm from its last sync to the plan start at its current rate (`computeSnapshot` in `src/engine/compute.ts`, and `runContinueCurrent`). We only capped it (see below).
- The warnings before you generate (full habs, artifacts don't improve, no downtime, "You never sleep", the below-200-Clothed-TE note) are Joo's. We reworded them (`5d894448`, `2b3adb90`) and added one sentence about time off.

## What we added

- **One shared Your setup.** Single run's own start-time form became the shared Your setup dock (`<YourSetup screen="classic" />` in `AutomaticPlanner.vue`, `src/components/auto/YourSetup.vue`; `c8ca6cbd`, `1b0598b7`). Single run reads its save, the plan start and time zone, and the first ascension from it. Each card says whether Single run uses it. "When you can play" and "This computer" are greyed out on Single run. The hours card says "Single run doesn't plan around awake hours yet. The two searches do." Single run doesn't wait for your hours, but when you open an answer priced with your hours ("Simulate this plan"), it uses that answer's start and first-ascension build, so its first ascension can match the search's.
- **Plan start: now, never before the save.** On an empty form the start is set to now, or to the save's own time if that is later. A start before the save (a stale form from an earlier visit) is replaced. A later start you typed is kept. Code: `resolvePlanStart` in `src/lib/planStartTime.ts`, `src/composables/useBackupPlanStart.ts`, and `src/composables/usePlanStartForm.ts` (run from `App.vue` so every screen gets it). First the default was the backup's timestamp (`7dbb3e44`, 14 Sep). It became "now" plus catch-up in `c4f48b52` (24 Sep).
- **Catch-up capped at the silos.** The game only credits time away up to what your silos hold, so the catch-up now stops there too (`catchUpSeconds` and `siloSeconds` in `src/lib/saveAge.ts`, used in `engine/compute.ts` and `runContinueCurrent`; `c4f48b52`). Under the start boxes, a note says how old the save is compared with the start, in red past the silos (`describeSaveAge`, shown by `SchedulingInputs.vue`; `256375a6`).
- **First ascension, shared with A1's dropdown.** Your setup's First ascension (Fastest / Continue my build-up / Finish without buying / Prestige now, `FIRST_ASCENSION_CHOICES` in `src/search/firstAscension.ts`) and Joo's A1 dropdown are one setting. Picking Continue Asc. in A1 shows Finish without buying in Your setup, and the other way round. A build picked in A1 reads as Prestige now. Fastest clears the pick. Changing it in Your setup rebuilds a plan already on Single run from A2 on (`setFirstAscension`, `classicFirstPick`, `classicFirstPickChanged` in `src/stores/chainSearch.ts`; `generate(..., { dirtyFrom: 1 })` in `useAscensionGenerator.ts`; `d36cdbe5`). Generate keeps that pick instead of clearing it (`regeneratePlan(onComplete, keep)`).
- **Remembered setup per account.** Your setup's hours, hold shifts, time off and first ascension are kept in this browser under a hash of the account, never the player ID (`src/lib/setupMemory.ts`, `65ebc2e0`). Of these, Single run only uses the first ascension. The Target TE and time zone stay in Single run's own form cache (`src/lib/autoPlannerFormCache.ts`).
- **Time off in plans built from a search.** Single run's store gained `timeOffCuts` (`src/stores/autoPlanner.ts`; `c6453eac`, `a7d70e4f`). When a plan comes from a search, the ascension the time off cuts short ends when the time off starts, keeping its TE. The next one starts when it is over (`endTimes()` and `notBefore` in `useAscensionGenerator.ts`). The cuts are kept apart from your own end-time overrides, so Generate does not drop your days off. They only apply while the Target TE and the start are the ones they were worked out for. A blue "Includes your time off." box lists them. An amber "Time off left out." box shows when the start moved (`AutomaticPlanner.vue`). With time off moving A1's start, A1 does not offer continue (`afe07874`). A route you type yourself farms straight through time off, and Your setup says so.
- **Simulate this plan.** The button on the instant answer, Check exactly / Stronger check, and By a date's answer and best so far (`InstantRoute.vue`, `StrongerCheck.vue`, `DeadlinePanel.vue`) calls `simulateRoute` (`src/search/simulateRoute.ts`; `9d2f7b37`, `ffc7eae4`). It passes the route, the plan start it was priced from, its simulated legs when it has them (for time off), and for By a date the first-ascension setting the run used. It does not pass hours. `applyChain` in `stores/chainSearch.ts` sets the Target TE, pins the start, writes the time-off cuts and sets A1's pick. Single run then generates and scrolls to the plan. A green banner says "Simulated … from the instant answer", with Back to the answer.
- **Other ways in.** The route searches' "Use this chain and generate" and Exhaustive's Build this plan land on Single run and generate (`generateRequested`, `generateWhenPlannerOpens`). Taking a route off the Leaderboard fills the Target TE without generating (`useLeaderboardChain` in `App.vue`). If the results came from an older save and the latest save is loaded, an amber note says the plan is built on the latest save and its dates can differ (`olderSaveNote`).
- **Continue scored on the best delivery set.** For A1's continue, Joo's generator used whatever was equipped as the ELR set. We use the best ELR set you own (`getOptimalELRSet`), because a player parked in an earnings set had continue scored at about half its real rate (`useAscensionGenerator.ts`, `0527db42`).
- **Integrity and save notices.** Single run shows the shared `IntegrityNotice.vue`: a stale-save box when the latest save failed to load, and "This account stalls" / "This account can't be planned yet" from the integrity check. On Single run the notice is information only. Generate Plan is not disabled by it. `RunSaveNotice.vue` shows when an older save is loaded on purpose ("Use the save from…", a save file, or a carried-on run), with Load my latest save (`85defedf`).
- **Greyed out while a search runs.** A search running on another Auto Planner screen greys Single run out (`blockedBy` in `App.vue`).
- **Library and export carry time off.** An exported or saved plan includes its time-off cuts (`timeOffCuts` in `ExportedPlan`, `src/auto/export.ts`). Importing one rebuilds around them rather than only replaying them, and opens Single run, since the Auto Planner now has three screens (`PlanLibrary.vue`; `a7d70e4f`, `1463cc97`).
- **Low-TE shift names.** A low-TE plan (below) titles its shifts by name with the round, such as "I1 Shift (round 2)" (`AscensionOverview.vue`, `579a3f8a`).

## What we changed in Joo's code

Every edit is small and keeps the old behaviour when the new input is absent. The low-TE edits are tagged `// LOW-TE GATE (temporary until Joo's PR 717 merges)`. `grep -rn "LOW-TE GATE" src` lists them. [[Contributing and upstream sync]] has the merge procedure.

- **`holdUntil` and `holdForPlayer`** (`cf5aca19`). New optional `SimulationContext.holdUntil` (`src/engine/types.ts`) and `src/auto/hold.ts`. Before each egg shift, `runC1K1I1Segment`, `runUntilShift`, `runAscension` and `runContinueCurrent` in `ascension.ts` call `holdForPlayer`. It waits for your hours and credits what the farm lays meanwhile. Only `search/leg.ts` `legContext` sets the hook, and only when hours are picked, so in Single run every call does nothing.
- **`stayOnCuriosity`** (`0059d471`). New `C3Params.stayOnCuriosity` in `shifts/c3.ts`. When the farm is already on Curiosity, C3 skips the shift and only syncs the research sale. `syncResearchSale` was factored out of `applyShiftAction` (`shifts/helpers/actionHelpers.ts`). `runC3Variants` takes a `base` params argument and attaches `eggsLaid` to each variant. Only Continue my build-up (`src/auto/buildUp.ts`, called from `search/leg.ts`) passes `stayOnCuriosity`. Single run never does.
- **The low-TE gate** (`7fb46bb9`, `44cc7f03`, `579a3f8a`). This ports Joo's PR 717 (`c6a8e406` "cki cki start", `85dd6af2` "unlock T12 on C3"). It is used only when a fresh build starts below TE 120 (`LOW_TE_TABLE_FLOOR`) and its I1 takes over 4 hours (`LOW_TE_STALL_SECONDS`). In that case the build is rerun with Joo's C1 → K1 → I1 rounds (`src/auto/lowTeOpening.ts`, hooked in `runC1K1I1Segment`). On that path only, C2 / K2 are dropped when they buy nothing, C3 unlocks Tier 12 if needed, and shifts carry `autoShiftName` (`src/types/actions/core.ts`). Other edits: a `runC1(..., equipEarningsSet)` parameter, `EngineState.lowTeOpening`, and `SimulationContext.lowTeOpening` for tests. Single run uses `runUntilShift`, so its low-TE plans get the gate too. See [[Build-up and low-TE accounts]].
- **Catch-up cap** (`c4f48b52`). `computeSnapshot` (`engine/compute.ts`) and `runContinueCurrent` cap the time-away credit at `siloSeconds`.
- **Time-off cuts in the generator** (`c6453eac`, `afe07874`, `a7d70e4f`). `endTimes()` merges cuts under your overrides. The A1 start moves to `notBefore`. Continue is skipped when time off moves A1. The export carries `timeOffCuts`.
- **First ascension** (`d36cdbe5`). `generate` takes `dirtyFrom`, and `regeneratePlan` takes `keep`. `VariantKey` gains `'buildup'` (`0059d471`), which only the search's leg 1 produces. The store's comment says "the Classic planner never produces it".
- **Continue ELR set** (`0527db42`). `getOptimalELRSet` for the continue variant's loadout.

The repo's guard `src/search/simVersion.spec.ts` hashes `src/engine` and `src/auto`, so any of these edits changes `SIM_SOURCE_HASH`. See [[Architecture]].

## What Single run does not do

- **Your hours.** "Let me pick my hours" is not used. Shifts and prestiges happen the moment they are due. Only the searches set `holdUntil`.
- **Continue my build-up.** Choosing it in Your setup clears A1's pick, the same as Fastest (`setFirstAscension`). Single run then compares continue and the fresh builds as before. The build-up is only in the searches (`search/leg.ts`).
- **Time off on a route you type.** It applies only to a plan sent from a search.
- **Finding stops.** No instant answer, Check exactly, Nearby routes or Exhaustive. The instant-answer summaries (`src/stores/instantSummary.ts`) feed Fastest's cards and "When should I start?", not Single run.
- **CSV and the board.** Single run exports JSON and copies a text summary. CSV files and Leaderboard sends come from the searches.

## See also

[[Getting started]] · [[Build-up and low-TE accounts]] · [[Architecture]] · [[Contributing and upstream sync]] · [[Instant answer]] · [[Home]]

## Open questions

- I compared against `d06c7e05`, not the tip of `carpet/ascension-planner` as the brief asked: that branch predates Joo's Auto AP (no `src/auto`). `upstream/main` has 4 newer Joo commits we do not have, including `d29a440a` (lookaheads for earnings optimizations on C2 and C3) and `dd3f0f97`, which has the same title as `fc826760` but a different hash. I did not check whether they differ.
- I did not find a separate "Integrity wait handling" in Single run beyond the shared notice, which does not block Generate there. If the brief meant something else (for example the integrity-check ladder in `search/rules.ts`), it belongs on the search pages.
- I did not find "instant-answer-driven target helpers" in Single run's code. They seem to be Fastest's (`LongerRouteHint.vue`, `StartTimeCard.vue`).
- "My plans" moved to the My runs tab in `34ed3293`. I did not check whether Single run's library plans are listed there. Getting started says they live in the plan library on the Manual Planner.
- I did not check `ShiftSummary.vue` line by line against `fc826760`. The whole diff since `d06c7e05` comes from that one commit by Joo, so none of it is listed as ours.
- I did not run anything, so the behaviour above is read from the code and comments, not seen on screen.
