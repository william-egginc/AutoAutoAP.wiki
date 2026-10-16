Exhaustive simulates every route in the boxes you set, so its winner is the proven best inside those boxes, though not the best overall.

## When to use it

The tab says it plainly: **for proving an answer, not for finding a much better one.** In players' runs so far it added minutes to hours over the instant answer, not days. To find a faster route, start with [[Search nearby]]. Use Exhaustive when you want to know that nothing inside a region beats your route.

It sits next to Search nearby under the instant answer, on Fastest to 490 TE and on [[Highest TE by a date]]. It used to be called Advanced.

## Boxes: one range of TEs per stop

A **stop** is a TE you ascend at. A **route** is one chain of stops ending at your target. A **box** is a set of ranges, one per stop, that holds many routes.

You type a box in "Bands, one per stop", separated by semicolons:

```
185-200:5; 210-240:10; 250-290:20
```

That means the first ascension lands between 185 and 200 (every 5th TE), the second between 210 and 240 (every 10th), the third between 250 and 290 (every 20th), then the target.

- The final target is added to every route for you. Don't type it.
- A range with no `:step` uses every 5th TE. A single number is allowed, and commas join pieces into one range (`185-200:5, 210`).
- Ranges may overlap. Routes still have to go up at every stop.
- Values at or below your TE now, or at or above the target, are dropped.
- A band checker under the box points out ranges it can't read, reversed ranges, and steps wider than the range.

## Route length

The number of ascensions counts the final target, so 3 bands make 4 ascensions. The **Ascensions** box beside the bands only chooses what Suggest a space fills in. If it no longer matches your bands, the page says so and Start stays blocked until you change one of them.

## Grid steps

A step of 5 means the box tries 185, 190, 195… and never 187. The page says so under the bands: the winner is the best on this grid, and a route between grid points can be faster.

The step matters a lot. Bands multiply, so halving the step in each does far more than double the work. Choosing 6 stops freely from 185 to 390 at every TE would be about 82 billion routes.

## What "every route in the boxes you set" means

Every route that can actually be played: each stop above the one before it (and at least the minimum gap above it), with the target added at the end. The numbers above the Find button:

- **Values tried:** stop values across all the bands, after anything out of range is dropped.
- **Routes it will run:** that count. Combinations that go down or stand still aren't counted or run. The page counts them without building a list, so it can warn you before a box is too big for memory.
- There is no pruning. Skipping routes that start slowly is not safe: a route that arrives later can arrive with a stronger farm and still win. When it was tried, it cut 0 of 69 routes on a real run.

## Suggest a space

**Suggest a space** fills the boxes for you. It picks, in order:

1. **The complete sweep** when the whole reachable range fits: every TE at step 1. That happens at 2 ascensions, and at 3 on most accounts. The run then proves the best of every route of that length.
2. Otherwise, **a box centred on the instant answer's route** for that number of ascensions.
3. With no instant route for that count, **the measured shape**: where near-best routes landed in this project's earlier runs.

Two sliders size it: **± TE around each stop** (3, 5, 8, 10, 15, 20 or 30) and **every N TE** (1, 2, 3, 5 or 10). The first stop is always tried at every TE. Until you move a slider, Suggest sizes the box to fit up to 75,000 routes. Beside the button it says how many routes it would fill in and about how long that takes here.

Suggest also adds a box for one ascension fewer and one more, each at half the size, so a sweep covers three counts for about twice the cost of one. Remove them if you only want one count. When you first open the tab, Box 1 is filled by Suggest for the instant answer's count. A box you typed yourself is never overwritten by a slider.

## Adding boxes: the queue

Under "The routes to try" you can add more boxes, each with its own ascension count (up to 12) and its own Suggest. One press of Find runs them all, one after another. A table shows which box is running and what each finished box found. Each finished box is saved under Saved runs. Compare boxes by finish date.

## Minimum gap

"Keep stops at least this many TE apart" skips routes where two stops in a row are closer than this. The default is 0, no limit. It never applies to the last jump up to the target.

Be careful raising it. On one account the best 7-ascension route found was `185 200 215 230 290 380 490`, with stops only 15 TE apart. Any gap above 15 would have skipped it.

## Last stop

Exhaustive has no separate cap on the last stop: your last band is the limit. (Nearby routes keeps the last stop at least 150 TE below the target by default. A box that reaches higher is allowed here.)

## What it costs

- **The page's own estimate.** "Est. wall clock" is routes × assumed cost ÷ workers. It errs high on purpose, because routes that share a start cost much less than a full simulation. The assumed cost starts at a typical figure from players' runs and switches to your machine's own rate once the first chunk lands.
- **Benchmark my PC** measures that rate right away. It prices the first chunk (your workers × 2, at least 32 routes) as a throwaway run.
- **From players' runs (up to 13 Oct 2026):** about 1 minute per 70 routes on an 8-core computer, and per 120 on 16. So 1,000 routes is about a quarter of an hour, and 10,000 about two and a half hours. Across 58 clean sweeps the median was 22 minutes and the longest 8.5 hours.
- Nothing is capped, and nothing asks you to confirm. If a box can't finish, the numbers turn red and say so.
- A hidden tab runs several times slower. For overnight sweeps, see [[Long runs]].

## How the work is split

The expensive unit is the **leg** (one ascension), not the route. Two routes that share their first three stops share those three leg simulations exactly.

- Routes are sorted so ones with the same start sit together.
- They are cut into chunks (workers × 2) and each chunk is split across workers by shared start, so each worker gets a family of related routes and its memory of legs pays off.
- A sweep of 17 values for one stop costs about 70 leg simulations in one worker, against 102 if spread over 17 workers.
- **Stop** is checked between chunks, so "Stopping…" can take a minute or two. Nothing is lost: everything priced so far stays, and the best of it is your answer.

## What it proves

The winner is the best route **in the boxes you set, on their grid**. It says nothing about routes outside them.

Example: on one account a box of 4,913 routes (three stops at 17 values each, 17 × 17 × 17, with the first two stops, the target and the count fixed) was priced in full. Only 21 of the 4,913 routes (0.43%) finished within a day of the best. Exact on [[Search nearby]] found that same best route.

After a run:

- If the winner sits on the **edge** of a box, the page says so and offers to widen that box and run again. Routes already priced are reused if your setup hasn't changed.
- If you stopped early, the card says it's the best of what was priced, not the best of the box.
- If no route in the box reaches the target at all, the page says so. That is usually earnings on a low-TE account, not the box.

**In players' runs so far:** the two Exhaustive sweeps that pair cleanly with an instant answer gained 41 and 47 minutes, from ascending at once rather than on the hour. A partial sweep gained 12 hours. On By a date, no search has beaten the instant answer's TE (22 paired runs, 4 real players, none above TE 250). These are small samples.

## Results, CSV and the leaderboard

- **Download CSV:** every route priced, one row per leg. Safe to download mid-run.
- **Download diagnostics:** a small JSON file of what the run was given (save age, TE, research, gear). No save and no player ID.
- **Find and submit,** or **Share this result** afterwards, sends the result to the [[Leaderboard]] with the space it covered, the runners-up, the best route at each ascension count and the spread. "Send my CSV too" adds the CSV, compressed. The board keeps each space you prove as its own row.
- The result card can open the route in Single run (**Build this plan**; on By a date, **Simulate this plan**), and, for a save not on virtue yet, "Check start times for this route" opens Science › When should I start?.
- The result says which hours and time off it was priced with, and **Dig deeper into your plan ›** opens [[My runs]] at Your runs, on the latest run.
- What is sent, and what never is, is on [[Privacy and security]].

## Science sweeps

**What we need to check** (on the Science tab) lists the sweeps the board still needs: Egg Day runs that check the instant answer ascension by ascension, and gear nobody on the board has yet. Each is fitted to your TE, with a route count and rough times. "Run this sweep" opens a window with everything filled in: the routes, an estimate for this computer, a workers slider, and a box to tick. It runs the same Exhaustive sweep, tagged, and sends the result to the board automatically when it finishes, or what it priced, marked partial, if you stop it. A sweep like this fills a gap in the shared data. It isn't tuned to find your best route.

**Submit a sweep** is for a sweep you already ran. Pick the two files from Exhaustive (Download CSV and Download diagnostics). The page reads and checks them in your browser and shows everything that will be sent before the button is live. You type the cores, RAM and workers the run used, since a browser can't tell RAM reliably.

## On Highest TE by a date

The bands are for the early stops. For each set of early stops, the last stop is found to the exact TE that still makes the date, so it isn't held to a box. One 12-hour run there on 10 Oct simulated 153,785 routes. More on [[Highest TE by a date]].

## See also

[[Search nearby]] · [[Instant answer]] · [[Highest TE by a date]] · [[Long runs]] · [[Leaderboard]] · [[Privacy and security]] · [[Home]]
