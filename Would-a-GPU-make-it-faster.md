A graphics card would not make the planner faster in any useful way; more CPU cores help now, and a change to how searches reuse work (not built yet) should help much more.

A volunteer with a gaming PC (an RTX 3090 graphics card and an i9-14900K processor) asked whether the card could speed up long searches. This page explains the answer. It comes from a research note written on 16 Oct 2026. The note read the code and profiled the simulator; nothing in the planner was changed.

## The short answer

No, not as things stand.

- The slow part is Joo's simulator, which plays out each ascension step by step. That kind of code is close to the worst fit for a graphics card: long, one step after another, full of decisions, and with very little plain arithmetic.
- The part that does look like graphics-card work (the instant answer's route sweeps) already takes only a few seconds on one laptop thread.
- In the browser it could not match the game's numbers anyway, because the browser's graphics interface (WebGPU) has no 64-bit numbers.
- The volunteer's processor does help, as more cores: about 1.7x the PC used for the longest test runs (an estimate from public benchmarks, not measured here).

## Where a leg's time goes

A **leg** is one ascension in a route: the build from C1 up to C3, then the sale-week variants, then the waits to the target TE.

**How it was measured.** One full leg was simulated on one thread of a 4-core, 8-thread Intel laptop, from a test account's save, with a CPU profiler sampling every 200 microseconds. Five legs were timed, starting from TE 161 to TE 400. It is a small sample from one save on one machine.

- A whole leg took from 3.5 seconds (start TE 400) to 13.2 seconds (start TE 161). Low TEs are the slow ones.
- **99.5% to 99.8% of each leg was the build up to C3.** The rest (the waits to the target, 5 to 10 ms per variant) is almost free.
- The build to C3 is 3,000 to 5,000 actions in a row, and each one depends on the one before. So a single leg can't be split up and run in parallel.

What the time is spent on, across the five legs (42.3 seconds sampled):

| Share | What it is |
|---|---|
| 33.1% | deciding what to buy next: research ranking, artifact sets, milestones, shift rules |
| 32.2% | bookkeeping for earnings boosts and time-to-save, mostly re-sorting the same list of about 300 entries on every call |
| 13.6% | farm formulas: egg value, habs, lay rate, shipping, internal hatchery |
| 12.7% | building and copying state objects |
| 4.0% | memory clean-up (garbage collection) |
| 0.5% | the growth maths itself |

So the note's reading is that **roughly 80% of a leg is branchy decision logic**, and **well under 15% is the plain number crunching a graphics card is good at.**

## Why graphics cards don't fit

- **The planner needs exact 64-bit numbers.** The simulator uses ordinary 64-bit floating point, the same kind the game's numbers need. Egg counts are compared against TE thresholds that start at 5e7 and go far above what 32-bit numbers hold exactly. A count rounded to just under its threshold would lose a whole TE. The precomputed table behind the instant answer is checked bit for bit against the simulator (195 of 195 cells identical on 11 Oct).
- **Consumer cards are slow at 64-bit maths.** A 3090 runs 64-bit maths at 1/64 of its 32-bit rate: about 0.56 TFLOPS against about 35. The 14900K's own 64-bit peak is about 1 TFLOPS (an estimate from core counts and clock speeds, not measured). For this kind of maths the card has no headroom over the processor.
- **The browser can't do it at all.** WebGPU has 32-bit and 16-bit numbers only. Anything that must match the planner's results can't run on the graphics card inside the page. It would have to be a separate program for volunteers' machines.
- **Branches.** A graphics card runs its lanes in groups of 32 that move in lockstep. Legs split apart at once: different TEs buy different research in a different order, and leg lengths vary. When lanes in a group take different branches, they wait for each other, losing up to 32x.
- **Memory.** Each leg carries a few KB of state plus scratch space. That doesn't fit in the card's fast on-chip memory, so lanes wait on memory rather than doing maths. The card's 24 GB is plenty of room; the delay is the problem.
- **ROPs and TMUs** (two numbers often quoted for graphics cards) are graphics units. They draw pixels and textures and do no simulation work.
- Even if the arithmetic part became free, a leg would be at most about 1.15x faster, because that part is under 15% of the time.

## What a port would cost

| Option | Rough speedup | Confidence | Cost |
|---|---|---|---|
| Simulator on the graphics card (CUDA) | 0.3x to 2x of the 14900K alone (a guess) | low | months, plus a second copy of the simulator to keep exact; impossible in the browser |
| Only the instant answer's sweeps on the card | sweeps 3x to 10x faster, saving under about 3 seconds per answer | medium | weeks, separate program only, impossible in the browser |
| Share the C3 build across targets (not built yet) | about 6x measured on one leg with 6 targets; about 8-9x estimated for a long Highest TE by a date run | high on exactness, medium on the factor | days, in the search code, no simulator change |
| Speed up the simulator's slow spots | 1.2x to 1.4x per leg (a guess) | medium | days, in Joo's code, needs re-checking |
| Use the 14900K's 32 threads | about 1.7x the current test PC (estimate) | medium | none; just run it |
| Rewrite the simulator for WebAssembly | 1.5x to 3x (a guess) | low | close to a full rewrite |

A full port means rewriting about 17,700 lines of the simulator and the code it calls, then porting and re-checking every future change Joo makes. The note's view: not worth it.

## What actually helps now

### More CPU threads

Every search runs in your browser on your computer's cores, one **worker** per core you give it. Set the count with the slider "How much of this computer to use" in Your setup › This computer. See [[Long runs]] for the default, presets and memory limits.

More is not always faster. On the one 20-thread PC measured, 12 workers were as fast as 19 (about 120 to 140 routes a minute either way). Each tab's workers share one memory budget, so very high counts can crash a long run.

For the volunteer's 14900K (32 threads), the note estimates:

- Searches: about 1.6x to 1.8x the test PC. A run that took 42 hours there might take about 25 hours.
- Building tables: roughly 3 to 3.5 hours each, against about 5 to 6 hours on the test PC.
- Memory: about 5 GB for a 32-worker tab, scaled up from 2.4 to 3.3 GB measured at 19 workers.

These are estimates, not measurements on that machine.

### Share the C3 build (NOT BUILT YET)

The build up to C3 depends on where and when a leg starts, never on its target TE. Yet searches redo it for every target they try from the same start. The code says so itself: in Highest TE by a date, "trying many last stops costs one extra leg each".

- **Measured once:** a test account at TE 250, 6 targets from 265 to 290. Six separate legs took 26.5 seconds. One shared build plus six short finishes took 4.4 seconds. The results were byte for byte the same: 6.1x faster.
- **Estimated** for the 42-hour Highest TE by a date run: about 95 worker-hours instead of about 840, roughly 8-9x less work. The real gain depends on how often work is reused.
- Together with the 14900K, that 42-hour run might take about 3 hours (estimate).

What exists today: only **Continue my build-up** reuses its build to C3 across the targets it prices, for a couple of start times per run. Fresh ascensions in searches still rebuild it for every target. The shared version for those has not been written. The open problem is memory: one build with its actions is about 22 MB, so it can't simply be kept for every start.

## See also

- [[Long runs]]
- [[Searches in detail]]
- [[Reliability]]
- [[FAQ]]

## Open questions

- The worker default ("half your cores, at most 12") is taken from [[Long runs]]; I did not re-check it in the code. The `pool.ts` header comment still says `navigator.hardwareConcurrency` workers.
- The 14900K figures (1.7x, 25 hours, 3 to 3.5 hours per table, 5 GB) are the note's estimates from public benchmarks and scaling. None were measured on that machine.
- The note profiled at the `spec-reliability` worktree; I checked only the `spec-words` code for the build-up reuse (`buildUpCache` in `src/search/leg.ts`) and the "one extra leg each" comment (`src/search/deadline.ts`). Both are present here.
