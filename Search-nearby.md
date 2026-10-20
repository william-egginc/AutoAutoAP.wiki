The Search nearby tab under the instant answer re-checks it on your own save and, from Fast up, looks for faster routes close to the instant answer's route.

## Where it is

On Fastest to 490 TE and [[Highest TE by a date]], two tabs sit under the instant answer: **Search nearby** (the default) and **Exhaustive** (see [[Exhaustive]]). One search runs at a time.

Search nearby holds the **Stronger check**. Its level bar, "How hard to look", has four levels: **Light**, **Fast**, **Exact** and **Very high**. Light is the stronger check on its own. Fast, Exact and Very high do the same and then run **Nearby routes** (it used to be called Simple), a search of the routes near the instant answer's route.

For the level you pick, the page shows three lines: what it does, how long it should take on this computer, and what it can find. Under them is an amber box, "What this does and does not promise", which is open until you close it.

## The four levels at a glance

These are the Fastest to 490 TE versions. By a date is covered further down.

| Level | What it's for (the page's tag) | What it adds | Reference time |
|---|---|---|---|
| Light | Ascending at once, and your own routes | Prices routes you already have, on your hours | Seconds to a few minutes, after Check exactly |
| Fast | Where nearly all the gain is | Moves one stop at a time, up to 8 TE either way, then tries the other ascension counts | About 5-10 min on 8 cores, a few on 16 |
| Exact | If you're curious | Neighbouring stops moved in pairs, then one ascension more or fewer | About 20-30 min on 8 cores, 10-20 on 16 or more |
| Very high | If you're curious | Groups of three neighbouring stops | About 1.5-2.5 h on 8 cores, 45 min to 1.5 h on 16 |

Each level runs everything the level below it runs, then adds its own step.

## Light

Light runs by itself once Check exactly has finished. There is nothing to start, so there is no Find button. A status sign shows where it is: waiting for Check exactly, then "Searching…" with what it's on, then "Done at 12:31 pm: priced…".

What it does:

- **Prices the instant answer's routes ascending at once.** Each fresh ascension starts the moment the one before ends, not on the next hour. Those times show under each row of the instant answer, next to the on-the-hour times.
- **Prices routes you have already found** for this target, on your save as it is now. That means your searches here, your saved runs and answers, your earlier checks, and your runs on the board, read the way [[My runs]] reads them (so runs this account sent from another browser count too, and the status line says so).
- **Uses your hours and time off.** With "Let me pick my hours", each prestige and egg switch waits for your awake window. The instant answer's own estimate leaves these out.
- **By a date only:** if the instant answer's top route misses the date on your account, Light also tries that route one TE lower (two if needed).
- **With your hours on, each row's other route too.** That is the route the instant answer ranked second for that number of ascensions, or the instant answer's own pick when the second route won Check exactly. The better of the two leads the row's at-once line. The status counts these extra routes ("Looking at 7 ascensions, next-best route (6 of 10)"). Why: see "With your hours on, the next-best route is checked too" on [[Instant answer]].

If one of these beats the answer, it shows as "Best now". Light does not look for new routes. How often it finds something better hasn't been measured yet. Check exactly itself took a median of 45 seconds in 20 recorded checks.

**Sharing Light's result.** Under Light's results there is a **Share this result** box, the same consent box, name, CSV and diagnostics choices as a search's. Its button reads **Send this route (Light)** on Fastest, or **Send 248 TE by this date (Light)** on By a date (with your TE). It sends Light's best route, from the instant answer's routes priced at once, your earlier routes, or (By a date) the route one TE lower, and the board row says it was found by Light and where the route came from. Nothing is sent until you press it.

On the [[Leaderboard]], a Light row and a searched row of the same plan never replace each other. Light prices a route at once, a search prices what it found, and the two prices differ, so each keeps its own row. A newer row of the same kind still replaces the older one.

## Fast (the default search)

Fast is Light, then Nearby routes:

1. **Fine-tune the last stop.** Try every TE for the last stop in a window 12 TE either side, widened 12 at a time (up to 36) while the best sits on the edge.
2. **Nudge each stop.** Move one stop at a time, up to 8 TE either way, and fine-tune the last stop again after every move that helps. Repeat until nothing moves, for at most 6 passes.
3. **Try the other ascension counts.** Every other count inside your limits that the instant answer has a route for starts from that route. Its last stop is fine-tuned and, unless it is more than two days behind by then, it gets one pass of nudges. The winning count is then fine-tuned in full.

Why 8 TE: as you move a stop one TE at a time, the finish improves for 3 to 5 TE and then jumps about 3 days later when the build misses the weekly Research Sale (Saturday 9:00 am Pacific). An 8 TE window covers a whole run of good values and the jump that ends it. When the search was replayed over a 4,913-route box where every route's time was known, 4 TE either side was nearly enough and 7 was exact.

## Exact

Fast, plus:

- **Pairs.** For each pair of neighbouring stops, every combination of the two (17 × 17), for moves that only pay off together.
- **One more or one fewer.** Drop a stop or add one, within your limits, then fine-tune and nudge again. If the count changed, it does it again from the new count, until the count stops changing or reaches your limits. This adds roughly 10 to 15% more routes. (Fast skips this step and does its quick pass over the other counts instead.)

Measured accuracy: on 1 account, Exact matched the best of all 4,913 routes tested in full around it. The other accounts have no proven answer to check against.

## Very high

Exact, plus **triples**: every combination of each group of three neighbouring stops (13 × 13 × 13). Most of the level's time goes here: about 8,788 of the 11,062 routes it prices on a 7-ascension route.

One catch: the triples run before the one-more-or-fewer step. If you stop Very high early, you get the pairs' answer plus whatever the triples found, without the count check.

Measured accuracy: on one account the triples found a route 1.7 days (40 hours) faster than pairs alone; on another they added nothing. A later fix to the pairs step may have taken some of that gain.

## How long it takes

The reference times in the table come from players' runs up to 13 Oct 2026. The page also works out an estimate for your own computer and shows it under each level's name.

- Fast rests on 3 runs (all 8-core Macs), and Very high on 4. The 8-core and 16-core figures are estimates fitted from all the timed runs, not measured on those machines.
- Speed was about 70 routes a minute on 8 cores (7 workers), about 100 on 12 workers, and 120 to 140 on 16 to 19. Machines vary by about 30% either way.
- On a 7-ascension route, Fast prices about 606 routes before its other-count pass (each other count adds a few hundred), Exact about 2,274, and Very high about 11,062.
- **Keep the tab in front.** A hidden tab runs several times slower. On one Edge run it went from about 125 routes a minute to 10-20 while hidden. See [[Long runs]].
- **Shared builds (since release 4).** Most of an ascension's time is its build, up to and through the C3 research phase, and that part doesn't depend on the TE you stop at. So when a search tries several last stops from the same start, it now builds once and reuses it for each one. The results don't change: on a test save every ascension came out identical with and without it. It helps most on Highest TE by a date, which tries many last stops for each set of early stops, and on [[Exhaustive]]. On one test save, pricing 6 last stops from one start went from 50.6 to 7.1 seconds. The reference times above were measured before this change.

## What players' runs have shown so far

From the analytics of 13 Oct 2026: 39 real-search rows since 7 Oct, 22 of them paired with an instant answer check on the same save, from only 4 real players. That is a small sample.

- **On Fastest, Fast is where the gain is.** A short Nearby search (1 to 29 minutes) found a route at least a day sooner than the instant answer's in 9 of 12 like-for-like runs. The median gap was about 87 hours.
- **Treat that as an upper bound.** The search prices the instant answer's route ascending at once, and Check exactly usually prices it on the hour. In two runs, an exact check of the same route came out about 5 days better than the search's price, because the route sat just past a sale cutoff. Leaving those two out, it was 7 of 10.
- **Exact and Very high rarely added more.** On one save, Fast, Exact and Very high (664, 1,805 and 5,237 routes) all ended on the same route.
- **By a date: none beat the instant answer's TE.** No search has beaten it yet (22 paired runs, 4 real players, none above TE 250), so expect a search to confirm it.

## Where it starts, and why

The search starts from the instant answer's fastest route inside your limits. The instant answer has already looked at every route, so starting there puts the search on the right "hill" far more often than a rough guess. It matters: on one test, the best route reachable from different first stops varied by days, and the penalty was jagged, with nothing to follow downhill.

Under "Start from a different route" you can pick another of the instant answer's routes, one of your earlier routes, or type one (leave the final target off; it is added for you). A route you pick wins over the default. With no instant answer for your TE, Fastest's Nearby routes starts from a route spaced out from your TE (the quick estimate is on Highest TE by a date; see below). The search moves stops and changes the count only a step at a time, so a route with far too few stops can't reach a much longer answer.

Limits, in the search settings:

- **Fewest ascensions** and **Most ascensions** (2 to 12, counting the final target). They bound Fast's check of other counts and Exact's one-more-or-fewer step.
- **Lock the first** N stops, for stops you have already committed to in the game. It is also the cheapest speedup, since moving the first stop re-simulates every leg after it.
- The search keeps the last stop at least 150 TE below the target. A very short final leg pays for a full rebuild with little time to earn.

## What a search can miss

- It is a strong nearby answer, never a proven best. It never scans every route.
- Fast can miss a better route where several stops have to move together, or one far from the instant answer's.
- Exact can still miss one where three or more stops have to move together.
- A poor starting route can leave it near a poor answer, and it can't tell. To check, run twice from different starting routes and compare, or prove a region with [[Exhaustive]].
- The accuracy figures come from 3 accounts, and only one has a proven best to check against. That's why the site gives no confidence percentages.

## Find, Stop, and the best so far

- At Light there is no Find. A button, "Search with Fast", switches to Fast, and then Find appears.
- **Find** runs the level you picked. **Find and submit** also sends the result to the [[Leaderboard]] when it finishes (you tick the consent box first).
- While it runs, the level can't change, and the other search on the screen waits.
- **Stop & keep best** stops it at any point. You keep the best route priced so far, with what the finished steps found. While it stops, a line says "Stopping: finishing the routes already started (up to about a minute)."
- **Send best so far** can post the best route to the board as an "in progress" row. The final result replaces it.
- Every route shown is priced with the full simulator on your save, the same as Check exactly.
- A finished result says which hours and time off it was priced with, for example "Priced with your hours 9 am to 11 pm on Mon–Fri, no time off" or "Priced with any hour, no time off". It names the run's own settings, not what Your setup says now, since you may have changed those since. The instant answer's Check exactly says the same.
- Every row sent to the board records the level that found it: Light, Fast, Exact, Very high, or Exhaustive.

## Refresh, crash and Saved runs

- **A refresh is safe.** Progress is saved as it goes. When you come back, "Carry on" replays every route already priced without simulating it again, then continues.
- **Saved runs** keeps up to 20 runs in this browser, per player, for both Nearby routes and Exhaustive. A saved run keeps the save it was priced from, so you can go back to it after the game has moved on.
- For overnight runs, crash recovery and watching from your phone, see [[Long runs]].
- **Dig deeper into your plan ›** under the result card opens [[My runs]] at Your runs, where the latest run shows each of its routes' timelines, step by step (see "The route timeline" on [[Instant answer]]).

## On Highest TE by a date

The same four levels, sized differently. For each number of ascensions the instant answer has, Fast tries every route with each early stop up to 3 TE either side of the answer's route (fewer on long routes). Exact uses 4 TE, Very high 5. Each last stop is found to the exact TE.

Fast is sized to stay under about 25 minutes, Exact about 2 hours, Very high about 8 hours. These are caps, not measurements, and the search narrows if it would take longer. Fast's tag there is "A quick second opinion". More on [[Highest TE by a date]].

**With no instant answer for your TE** (below TE 120, for example), Find on Nearby routes there runs the same quick estimate as the **Get a quick estimate** button: a quick scan of 1 to 5 ascensions places the boxes, Nearby routes checks the routes near its best, and one small widening round follows if the best sits on an edge and time is left. The whole thing is held to about 15 minutes on your machine. The result says, for example, "No instant answer for your TE yet: started from a quick scan and widened automatically." See [[Build-up and low-TE accounts]].

## See also

[[Instant answer]] · [[Exhaustive]] · [[Highest TE by a date]] · [[Long runs]] · [[Leaderboard]] · [[My runs]] · [[FAQ]] · [[Home]]
