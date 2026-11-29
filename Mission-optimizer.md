The mission optimizer plans the rocket missions for a Humility stop. You pick the legendary artifacts you want, say how long you will stay on Humility, and it finds the ships to launch, and when, with the best chance of getting all of them. It is PipSqueak's tool, built into the planner.

**Releases.** It arrived in Release 10 (Nov 26, 2026), and the awake-hours handling below is part of it. See [[Releases]].

## Where it is

- **Manual Planner, Rockets tab:** a **Mission optimizer** box, closed to start, with **Optimize this visit**. It works on the Humility visit the plan is on (the box says "H2 of 3" for the second of three). Until the plan shifts to Humility it says "Shift to Humility to plan this visit's missions." Here it can **Stage into plan**: the launch, its fuel and the wait for the ships go into the plan's action history. Staging again replaces what was staged for that visit.
- **My runs:** under Next step, a row, **Plan the rockets for your Humility stop**, for the Humility stop of the ascension you follow (the one you are on, or the next to come). Tap **Plan the rockets** to open it. It is read-only: a plan to follow, with nothing staged, and a link, **Open the Manual Planner to stage it**. If the stop's dates come from a table rather than a simulation of your save, the row says "about". See [[My runs]].
- **Not for Standard permit saves.** The optimizer plans for the Pro permit (three mission slots, every ship), so a save with the Standard permit does not get the Manual Planner box or the My runs row.

The optimizer, its drop data and the solver are loaded the first time you open it, not with the page.

## What you tell it

- **Your save.** It needs your ship levels, inventory and crafting level. A line says "Using your loaded save from <time> for your ship levels, inventory and crafting level." with **Load a newer copy**. With no save loaded it asks for one.
- **Legendaries to aim for.** Pick one or more artifacts.
- **Time on Humility.** How long the three mission slots may be kept busy, typed as `3d` or `36h`, or a preset (1d, 3d, 7d, 14d). In the Manual Planner it starts from the stop's own closing wait when the plan has one (Auto Planner plans do), and on My runs from the stop's length (what is left of it when you are on it), in whole hours and at least 1h. What you type stays.
- **How often I will launch** (Low, Medium, High, Max). Low is one launch per slot per day, Medium two per slot per day, High one per slot per hour, Max no limit. The note under it says "Your preference, not a game rule: how often you are willing to relaunch." Until you pick one it is Max while the plan is made around your awake hours, and Medium without them.
- **In the Manual Planner only:** **Fuel** (**Banked fuel**, only what the tank holds here, or **Full tank**, which assumes a full tank and has staging add the fuel stores to your earlier visits), **Ship price limit** (**What this visit earns**, only ships the visit's earnings can pay for in that time, or **No limit**), and **Keep the crafting within my golden eggs**. On My runs the price limit is off and the fuel is the save's tank as it is, because what the stop earns is not known there.
- **Sleep and the 2× capacity event.** The same two settings as the artifact explorer: hours of sleep a day (launches are forbidden while you sleep, ships still fly and land), hours since you woke, and time left in a 2× mission capacity event (at most 48 hours, starting now). When your awake hours from Setup are in use, the sleep box is hidden.

## Your awake hours

When Setup has awake hours on, the box shows **Plan around my awake hours**, ticked to start, with "Your hours from Setup: ...". Launches go up only while you are awake; a ship that lands at night waits for you.

When your hours change the plan, you get two answers side by side:

- **Best:** the best ship set with no regard to your hours. It can arrive a moment after the other, and the card says "Finding the best ship set without your hours" until it is there.
- **Fits your awake hours:** the best ship set that sends no launch in your hours off. Under each answer a line says "Every launch is in your awake hours" or how many launches are in your hours off. When both chances read the same, Fits says **Same chance as Best**.

Tap one to see it in full below; that is the one staging uses. A visit that stays inside your awake hours has one answer, and the box says "This visit fits inside your awake hours, so there is no night to plan around."

If the plan starts in your hours off, nothing can be launched before you wake. The Fits answer starts then, and a line says so: "Your plan starts at 1:04 AM, in your hours off. The Fits answer's first launch is at 7:00 AM, when your awake hours next begin." The Best answer does not wait.

Your weekly hours can differ from day to day, so the optimizer is given one daily sleep window. The notes say how it was made:

- **Same hours every day of the visit:** the window is exactly your hours.
- **Hours differ from day to day:** the window is the stretch you are awake on every day of the visit, so a launch it allows is a launch your real hours allow. The note reads "Your hours differ from day to day, so the plan uses only the hours you are awake on every day of this visit."
- **The clocks change during the visit:** "The clocks change during this visit. The plan stays clear of the hour that moves, so every launch still falls in your awake hours."
- **You are awake under 8 hours a day:** the optimizer plans for at most 16 hours of sleep a day, so "A launch can still land in your hours off."

## Ships you already have out

Each ship out on the Path keeps its slot busy until it returns, but the optimizer plans all three slots as free from the start. When ships are still out when the stop starts, an amber line says how many, when they return, and which return after the stop ends, and ends: "The plan below treats all three ship slots as free from the start, so its first launches may be earlier than your ships allow." It is said only for a plan that starts about when the save was taken.

## What the answer shows

- The chance of a legendary of the artifact you picked, or the joint chance of all of them, and each one's own chance.
- A timeline of the launches (with real times when your awake hours are in use), then Ships, Busiest slot, Ship cost and Fuel.
- Fuel the ships need that is not in the tank yet, and whether the tank has room, with what staging does about it (Manual Planner).
- On a second or later Humility visit: "Solved on its own: drops and crafts from earlier Humility visits are not counted, so this may ask for more than you still need."
- **Full breakdown: odds, crafts and expected drops.**

## What it does not know

- **The chances are the model's, not a measured game rate.** Mission yields are treated as expected supply rather than random drops, craft counts as continuous, direct legendary drops as random with the expected mean, and the artifacts as independent of each other.
- Your ships that are out, as above.
- It plans one Humility visit at a time, from your save's tank and inventory.

## How it works (technical)

- **Code.** The solver is `lib/mission-optimizer/` (`OPTIMIZER.md` and `solver/SPEC.md` are the design record). The planner's side is `src/lib/humilityOptimizer.ts` (which visit and what it has to spend), `src/lib/optimizerHours.ts` (awake hours as a sleep window), `src/lib/optimizerWords.ts` (the card's words), `src/lib/missionsOut.ts` (ships still out), `src/lib/humilityStop.ts` and `src/lib/optimizerStop.ts` (My runs), and the panel `HumilityOptimizerPanel.vue`.
- **The goal.** It maximises the chance of a legendary of every artifact you picked. Each artifact has a score from the crafts the plan supports and its expected direct legendary drops, and the sum of the log-chances is the quantity searched, so the best plan for that sum is the best plan for the joint chance, under the model above.
- **The search.** The whole problem (mission counts per slot, crafts, fuel, packing) is one mixed-integer linear program, solved by HiGHS compiled to WebAssembly in a Web Worker. The log-chance curve is replaced by tangent lines, which slightly over-estimate it, so the chosen plan is re-scored against the exact objective and the chances shown come from that re-score, never from the approximation. A solve takes about a second on a typical instance. The search budget is a node count, not a clock, so the same question gives the same plan however busy the machine is.
- **Sleep.** A day is a waking window then a sleep window, and sleep forbids launching and nothing else (`sleep.ts`). The longest sleep window planned is 16 hours a day (`MAX_SLEEP_SECONDS`).
- **Awake hours.** `awakeWindowFor` samples your hours hour by hour over the visit, takes the longest stretch awake at that hour of the day on every sampled day (the earliest on a tie), and hands the solver that sleep window and the hours since you woke at the start. The start is rounded down to the minute so the first launch of a day is never a minute before you wake. After the solve, launches are checked against your real hours (`launchesInBlockedHours`), which is the count under each answer. A plan that starts in the hours off is started at the wake-up (`startDelaySeconds`).
- **Known weakness.** In the design notes, a few comparisons where a more constrained problem scored better than a looser one are small and not fully explained.

## See also

- [[My runs]]
- [[Releases]]
- [[Build-up tracker]]
