*This page was formerly called "Exhaustive". Old links to it still work.*

Custom simulates every route in the boxes you set, so its winner is the proven best inside those boxes, though not the best overall.

## When to use it

Custom's intro says it plainly: **for proving an answer, not for finding a much better one.** It tries every route in the boxes you set, and nothing outside them. In players' runs so far it found routes minutes to hours sooner than the instant answer, not days. To find a faster route, start with Fast (see [[Fast and Exact|Search nearby]]). Use Custom when you want to know that nothing inside a region beats your route.

## Where it is

On Fastest to 490 TE and on [[Highest TE by a date]], the **Search** card under the instant answer has three choices: Fast, Exact and **Custom** (tagged "you set the boxes", "to prove it in your boxes"). Pick Custom to see its boxes. Older pages and older runs call it Exhaustive (and before that, Advanced); the search itself is unchanged.

Other ways in:

- **Price this route**, in the amber "a longer route might win" note after a search, puts the instant answer's route into Box 1 and opens Custom. Press **Run Custom** to price it.
- On Highest TE by a date, **Open in Custom** (under Fast and Exact) opens Custom with the boxes Fast or Exact would use filled in.
- A Science sweep link opens Custom with everything filled in (see Science sweeps below).

## Boxes: one range of TEs per stop

A **stop** is a TE you ascend at. A **route** is one chain of stops ending at your target. A **box** is a set of ranges, one per stop, that holds many routes.

You type a box in "Ranges, one per stop", separated by semicolons:

```
185-200:5; 210-240:10; 250-290:20
```

That means the first ascension lands between 185 and 200 (every 5th TE), the second between 210 and 240 (every 10th), the third between 250 and 290 (every 20th), then the target.

- The final target is added to every route for you. Don't type it.
- A range with no `:step` uses every 5th TE. A single number is allowed, and commas join pieces into one range (`185-200:5, 210`).
- Ranges may overlap. Routes still have to go up at every stop.
- Values at or below your TE now, or at or above the target, are dropped.
- A checker under the box points out ranges it can't read, reversed ranges, and steps wider than the range.

## Route length

The number of ascensions counts the final target, so 3 ranges make 4 ascensions. The **Ascensions** box beside the ranges only chooses what Suggest a space fills in. If it no longer matches your ranges, the page says so and Run Custom stays blocked until you change one of them.

## Grid steps

A step of 5 means the box tries 185, 190, 195… and never 187. The page says so under the ranges: the winner is the best on this grid, and a route between grid points can be faster.

The step matters a lot. Ranges multiply, so halving the step in each does far more than double the work. Choosing 6 stops freely from 185 to 390 at every TE would be about 82 billion routes.

## What "every route in the boxes you set" means

Every route that can actually be played: each stop above the one before it (and at least the minimum gap above it), with the target added at the end. The numbers above the Run Custom button:

- **Values tried:** stop values across all the ranges, after anything out of range is dropped.
- **Routes it will run:** that count. Combinations that go down or stand still aren't counted or run. The page counts them without building a list, so it can warn you before a box is too big for memory.
- There is no pruning. Skipping routes that start slowly is not safe: a route that arrives later can arrive with a stronger farm and still win. When it was tried, it cut 0 of 69 routes on a real run.

## Suggest a space

**Suggest a space** fills the boxes for you. It picks, in order:

1. **The complete sweep** when the whole reachable range fits: every TE at step 1. That happens at 2 ascensions, and at 3 on most accounts. The run then proves the best of every route of that length.
2. Otherwise, **a box centred on the instant answer's route** for that number of ascensions.
3. With no instant route for that count, **the measured shape**: where near-best routes landed in this project's earlier runs.

Two sliders size it: **± TE around each stop** (3, 5, 8, 10, 15, 20 or 30) and **every N TE** (1, 2, 3, 5 or 10). The first stop is always tried at every TE. Suggest sizes the box to fit up to 75,000 routes. Moving a slider is still a suggestion, so it is held to the same size: if the width and step you pick would go over, Suggest uses coarser steps and says "Coarse steps so this stays small; narrow them where you want to look closer." Beside the button it says how many routes it would fill in and about how long that takes here. A box you type yourself is never capped.

Suggest also adds a box for one ascension fewer and one more, each at half the size, so a sweep covers three counts for about twice the cost of one. Remove them if you only want one count. When you first open Custom, Box 1 is filled by Suggest for the instant answer's count. A box you typed yourself is never overwritten by a slider.

## Adding boxes: the queue

Under "The space to search" ("The routes to try" on Highest TE by a date) you can add more boxes, each with its own ascension count (up to 12) and its own Suggest. One press of Run Custom runs them all, one after another. A table shows which box is running and what each finished box found. Each finished box is saved under Saved for later. Compare boxes by finish date.

## Minimum gap

"Keep stops at least this many TE apart" skips routes where two stops in a row are closer than this. The default is 0, no limit. It never applies to the last jump up to the target.

Be careful raising it. On one account the best 7-ascension route found was `185 200 215 230 290 380 490`, with stops only 15 TE apart. Any gap above 15 would have skipped it.

## Last stop

Custom has no separate cap on the last stop: your last range is the limit. (Fast and Exact keep the last stop at least 150 TE below a 490 target. A box that reaches higher is allowed here.)

## What it costs

- **The page's own estimate.** "Est. time" is routes × assumed cost ÷ workers. It errs high on purpose, because routes that share a start cost much less than a full simulation. The assumed cost starts at a typical figure from players' runs and switches to your machine's own rate once the first chunk lands.
- **Benchmark my PC** measures that rate right away. It prices the first chunk (your workers × 2, at least 32 routes) as a throwaway run.
- **From players' runs (up to Oct 13, 2026):** about 1 minute per 70 routes on an 8-core computer, and per 120 on 16. So 1,000 routes is about a quarter of an hour, and 10,000 about two and a half hours. Across 58 clean sweeps the median was 22 minutes and the longest 8.5 hours.
- A box you type is never capped. If a box can't finish, the numbers turn red and say so.
- A hidden tab runs several times slower. For overnight sweeps, see [[Long runs]].

### Big boxes: the note and the confirm pop-ups

- **Above 300,000 routes,** an amber note under the estimate gives the size, about how many hours it takes on this computer, and where that speed came from, for example: "Big box: 400,000 routes, about 63 hours on this computer (estimated from about 6,300 routes an hour on 8 workers, measured on this computer). The command line runs the same search without keeping a browser tab open: see the README (The command line)." With no estimate yet it says "This will take many hours."
- **Above 100,000 routes,** pressing Run Custom asks first, in a pop-up headed "Start this big box?" with the same words. **Cancel** has the focus, and Esc or a click outside is Cancel too. Only **Start** starts the box.
- **Above 500,000 routes,** a second pop-up follows the first yes: "A very big box", "This is a very big box: about N hours. Are you sure?", with **Yes, start it**.
- The same questions come before **Widen and run again** and before a Science sweep run in place. Carrying on a run you already started (Carry on, Resume) doesn't ask again.
- **On the command line,** the same note prints before a run, and a box above 100,000 routes asks `Continue? [y/N]` (twice above 500,000). `--yes` skips the questions, `--dry-run` only prints, and a command whose input isn't a terminal needs `--yes` to start a big box. See [[Long runs]].

## How the work is split

The expensive unit is the **ascension**, not the route. Two routes that share their first three stops share those three ascension simulations exactly.

- Routes are sorted so ones with the same start sit together.
- They are cut into chunks (workers × 2) and each chunk is split across workers by shared start, so each worker gets a family of related routes and its memory of ascensions pays off.
- A sweep of 17 values for one stop costs about 70 ascension simulations in one worker, against 102 if spread over 17 workers.
- **Shared builds (since release 4).** Most of an ascension's time is its build, up to and through the C3 research phase, and that part doesn't depend on the TE the ascension stops at. A worker now keeps its last few builds, so routes that try different values for a stop from the same start build once and reuse it. Results are unchanged. On one test save, a small command-line Highest TE by a date sweep went from 171 to 49 seconds. Two long Custom runs on the Leaderboard, one without shared builds and one with, priced 983 and 1,948 ascensions per worker-hour; they were different boxes, so take that as a rough guide.
- **Stop** is checked between chunks. While it stops, a line says "Stopping: finishing the routes the workers already have. This can take a few minutes, longer on a phone or on Fastest, where each route is long. Your best so far is kept." Nothing is lost: everything priced so far stays, and the best of it is your answer.

## What it proves

The winner is the best route **in the boxes you set, on their grid**. It says nothing about routes outside them.

Example: on one account a box of 4,913 routes (three stops at 17 values each, 17 × 17 × 17, with the first two stops, the target and the count fixed) was priced in full. Only 21 of the 4,913 routes (0.43%) finished within a day of the best. Exact (see [[Fast and Exact|Search nearby]]) found that same best route.

After a run:

- If the winner sits on the **edge** of a box, the page says so and offers to widen that box and run again. Routes already priced are reused if your setup hasn't changed. It only warns about an edge that **Widen and run again** can actually move: not your own TE plus one, not the target, and not the next stop of the same route.
- If you stopped early, the card says it's the best of what was priced, not the best of the box.
- If no route in the box reaches the target at all, the page says so. That is usually earnings on a low-TE account, not the box.

**In players' runs so far:** the two Custom sweeps that pair cleanly with an instant answer gained 41 and 47 minutes, from ascending at once rather than on the hour. A partial sweep gained 12 hours. On Highest TE by a date, no search up to Oct 13, 2026 beat the instant answer's TE (only 2 like-for-like runs, from one save). These are small samples.

## Results, CSV and the Leaderboard

- **Download CSV:** every route priced, one row per ascension. Safe to download mid-run. The page keeps each route's per-ascension detail in memory only for the fastest routes (Setup › This computer › **Keep per-ascension detail for [N] fastest routes**), and writes the rest to this computer's disk (the browser's private file storage) as the run goes, so the download has every route's detail. Where the browser can't do that (a private window, an older browser, or another tab of the same account holding the file), the routes past that number have blank per-ascension cells, and Setup › Memory says so. A download of a run that hasn't priced a route yet says to try again in a few seconds. The comment lines at the top (starting with `#`) describe the run, including `# searched:` (the boxes it looked at), `# ascensions:` (the counts and the minimum gap) and, on Highest TE by a date, `# workers:` (how many workers it ran on over its life, and the worker-hours). Comment lines contain no commas, so spreadsheet programs don't split them into columns.
- **Download diagnostics:** a small JSON file of what the run was given (save age, TE, research, gear). No save and no player ID.
- **Run Custom** with **Send the result to the Leaderboard when it finishes** ticked, or **Share this result** afterwards, sends the result to the [[Leaderboard]] with the space it covered, the runners-up, the best route at each ascension count and the spread. "Send my CSV too" adds the CSV, compressed. On Fastest, the CSV a send uploads has per-ascension detail for the top 20,000 routes (fewer if it would be too big to upload); every other route keeps its one row with its total. The Leaderboard keeps each space you prove as its own row.
- The result card can open the route in Single run (**Simulate this plan**), has **Follow this route** (the route [[My runs]] follows, saved online; see [[My runs]]), and, for a save not on virtue yet, "Check start times for this route" opens Science › When should I start?.
- The result says which Awake hours and Time off it was priced with, and **Dig deeper into your plan ›** opens [[My runs]] at Your runs, on the latest run.
- On the command line, `--out DIR` writes `run.csv.gz` (what a send uploads, with detail for the top routes only) and also `run-full.csv.gz`, with every route's per-ascension detail. The detail is kept on disk as the run goes, in `DIR/legs.spill` (about the size of the plain CSV); delete it once the files are written if you need the room. `--no-submit-csv` leaves the table out of the send, and then neither CSV file is written. See [[Long runs]].
- What is sent, and what never is, is on [[Privacy and security]].

## Science sweeps

**What we need to check** (on the Science tab) lists the sweeps the Leaderboard still needs: Egg Day runs that check the instant answer ascension by ascension, and gear nobody on the Leaderboard has yet. Each is fitted to your TE, with a route count and rough times. "Run this sweep" opens a window with everything filled in: the routes, an estimate for this computer, a workers slider, and a box to tick. It runs the same Custom search, tagged, and sends the result to the Leaderboard automatically when it finishes, or what it priced, marked partial, if you stop it. A sweep like this fills a gap in the shared data. It isn't tuned to find your best route.

**Submit a sweep** is for a sweep you already ran. Pick the two files from Custom (Download CSV and Download diagnostics). The page reads and checks them in your browser and shows everything that will be sent before the button is live. You type the cores, RAM and workers the run used, since a browser can't tell RAM reliably.

## On Highest TE by a date

The ranges are for the early stops. For each set of early stops, the last stop is found to the exact TE that still makes the date, so it isn't held to a box. One 12-hour run there on Oct 10 simulated 153,785 routes.

Suggest a space there (and the default box, and the sliders) never builds more than 20,000 sets of early stops, about 80,000 routes or a few hours on a typical machine. When the width and step you pick would go over, it uses coarser steps and says so. With no instant answer for your TE, the suggested box is centred on the quick estimate's best route. A box you type is never capped, but the big-box note and pop-ups above still apply. More on [[Highest TE by a date]].

## See also

[[Fast and Exact|Search nearby]] · [[Instant answer]] · [[Highest TE by a date]] · [[Long runs]] · [[Leaderboard]] · [[Privacy and security]] · [[Home]]
