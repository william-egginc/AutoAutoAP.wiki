# By Egg Day (Highest TE by a date)

By Egg Day finds the highest TE you can reach by a date you pick (Egg Day by default), from your save and Setup.

## What it answers

Target TE asks when you get there. By Egg Day asks how far you can get by then. The finish line is a date, and the answer is the highest TE reached by it, then the most time to spare at that TE.

Plans include the weekly Research Sale and the Monday 2× earnings boost, the same as Single run (Joo's Classic planner). Other game events aren't simulated. Like any run, it uses the plan start, Awake hours, No prestige days, Time off and computer settings in Setup.

Near the end of a route, one more TE is worth about two days at TE 240-340. So a few hours either way can decide whether you make a TE.

## The instant answer's line

At the top is the [[Instant answer]], in a folding section titled "Instant answer". Its green card is headed "Highest TE by" your date:

- the TE you reach and the time to spare, marked **tight** when it's under a day. With under about 2 days to spare, and the note that the quick estimate can be late showing, the tag says **close call** and a line says the TE may miss the date and to run Custom to confirm. If a Custom search has already found a lower TE for that date, the line says so and calls it confirmed;
- the route and when it gets there, with a folded **When each step happens** (when each prestige and stop falls, to the hour);
- **Simulate this plan** and **Follow this route**;
- under it, **Every number of ascensions**: one row for each count near the best, each with the instant answer's TE and spare, when it is reached, the route, and the same two buttons.

These are the instant answer's own numbers, and they never change by themselves. For a TE priced on your account, run a search below (see "The search: Fast, Exact or Custom"). Once one has a finished result for the same date on this save, one line at the top of the section points to it, for example "Fast found 312 TE on your account. See it ↓". Until Release 6 a Check exactly button priced the rows on your account; it is gone.

With Awake hours set, the instant answer waits for them at each prestige ("Works inside my awake hours", ticked by default). Your No prestige days are always kept: a prestige that would land on one waits for the next allowed time. Time off is not in it. More on [[Instant answer]].

With Awake hours set, the screen also has **I need to ascend at the last stop before the deadline** (ticked by default then): it counts the wait until your awake hours after you reach the last stop, so you reach it in time to act on it.

The card has **Prefer fewer ascensions** (explained on [[Instant answer]]): lead with the route with the fewest ascensions within a margin in TE of the highest. The choices are **Off**, **same TE**, **within 1 TE**, **within 2 TE** and **custom…**. It starts at **same TE**, which means the fewest ascensions that still reach the highest TE, with time to spare; your own pick is remembered in this browser. It only changes which route the card shows.

## The answer card

When a search (Fast, Exact or Custom) finishes, its best route shows in a green card:

- **"Highest by" your date**, the route, the TE, when it's reached and the time to spare. If you can ascend before you reach the last stop, it says from when.
- **TE per egg at the end:** each egg's TE, how many eggs its next TE needs, and in the **Next TE** column the date it would arrive. Only the egg the farm is on at the end gets a date. The others say "after a shift", because moving to another egg starts the farm again from one chicken.
- **The next-TE line** shows only when that next TE would come after your date: "Laying on after the last stop, your next TE (…) would come about …, after the deadline, so it isn't counted." It counts only the egg being laid. If laying on would reach the next TE before the date, the search should have found that route (it prices the last stop one TE higher), so the card shows no line and notes it in the black box instead.
- **One more TE (n):** under the card, how much later one more TE would come, from the run's own pricing or, failing that, by laying on the same egg at the final rate.
- **Simulate this plan** opens the route in Single run (Joo's Classic planner) and simulates every shift on your save. Share, CSV and Save answer sit beside it (the CSV is the full file: where this browser can keep detail on this computer's disk, it ends with a section listing every priced route's ascensions), and **Follow this route** makes it the route [[My runs]] follows.
- **Try waiting before each prestige** prices this route with a wait of 1 to 24 hours before each prestige, on your Awake hours from Setup, and shows the spare at your date. It suggests a wait only when it is worth it and safe. It runs only when you press it (it sat on the instant answer's card until Release 6). See [[Instant answer]].
- **The ascension table** has an arrow on each ascension that opens its steps in order (C1, I1, K1, C2 and so on, each with its egg, start, length and TE), then each egg's first and last time. H1 usually shows 0 seconds: it is the artifact swap. See "What the shift codes mean" on [[Instant answer]].
- **Dig deeper into your plan ›** under the card opens [[My runs]] at Your runs. Press **Latest Egg Day run** (or **Latest By Egg Day run**) there if it opens on Fastest; it shows the timeline of each of the run's top routes.

**Best for each stop count**, under the card, has the same arrow on each row whose times were kept. The run's top routes are on [[My runs]] › Your runs, also with an arrow on each row; a row whose times weren't kept has a **Work them out** button there (one route on one worker, about half a minute, with Cancel).

## "A better route may exist"

Sometimes a run may not have searched as far as it could. This hint shows when the run stopped early, its boxes were narrow, or its best route sits on the edge of a box. It also needs the route to have more time to spare than one more TE costs.

What one more TE costs comes from the run's own numbers where it can (its last TE against the TE below). Otherwise it uses measured figures: about 51 hours at TE 239-248 and about 45 hours at TE 327-338, measured on two accounts. Outside those TEs it falls back on when the route's own next TE would come by laying on the same egg after the last stop, an upper bound. A finished search over its whole space with its best route inside its boxes already tried the last stop one TE higher, so the hint doesn't show then.

It says, for example, "A better route may exist: this run stopped early with … spare, more than one TE's worth. Let it finish, or widen the boxes."

## The search: Fast, Exact or Custom

Under the instant answer is one **Search** card with three choices under "How to search". Each says what it does, how long it should take on your computer, and what it can miss. Fast is picked until you pick another; your pick is remembered on this screen in this browser, and locks while a search runs. Nothing runs by itself: press **Run** (it reads Run Fast, Run Exact or Run Custom). Tick **Send the result to the Leaderboard when it finishes** under it to send the result too.

- **Fast.** For each number of ascensions the instant answer has, it tries every route with each early stop up to **3 TE** either side of the answer's route. The last stop is found to the exact TE. Sized to stay under about **25 minutes** on a typical 8-core computer.
- **Exact.** "A wider search than Fast; its times are priced the same way, with the full simulator." The same as Fast with **4 TE** either side, sized to stay under about **2 hours**.
- **Custom.** Every route in boxes you set (see "Custom here" below).

Those widths are for routes of up to 3 stops. Longer routes get one or two TE less, because the number of routes grows fast with each stop. If a search would still take too long, it narrows the biggest set first. The instant answer's own route is always tried. The times are caps, not measurements: only one timed run of this search on this screen exists (7 minutes for 1,184 routes on a 20-thread PC).

Fast and Exact have **Ascensions** from … to … (3 to one more than the instant answer's count until you set them), **Use the instant answer's range**, and **Open in Custom**, which opens Custom with these boxes filled in.

While the instant answer is still being worked out, Run waits for it ("Checking for an instant answer…", at most 10 seconds). With no instant answer for your TE, Run Fast or Run Exact runs the quick estimate (see "No instant answer: Get a quick estimate" below).

The search prices your Awake hours, No prestige days and Time off in full: each prestige and egg shift waits for your Awake hours, and the farm keeps laying while it waits; a prestige also waits past No prestige days; and Time off ends the ascension in progress, with a complete rebuild when you come back.

Until Oct 22, 2026 this was the Stronger check, with four levels (Light, Fast, Exact, Very high), beside the Nearby routes and Exhaustive tabs. Light, which ran by itself, is gone since Release 6, and Very high is switched off; an older run that used it is labelled Exact (wider) and says "This run used Exact (wider)." More on [[Fast and Exact|Search nearby]].

## No instant answer: Get a quick estimate

Below TE 120, or when no instant answer exists for your TE yet, the card says "No instant answer below TE 120." (or "No instant answer for your TE yet.") and offers **Get a quick estimate (about 10-15 min)** in its place. Pick a date first. It does what you would otherwise do by hand:

1. **A quick scan:** a rough first look at 1 to 5 ascensions, on a wide grid, with each last stop found to the exact TE.
2. **A Fast search** around the scan's best route for each count, in boxes sized to what is left of about 15 minutes on your machine.
3. **One small widening round,** only if the best route sits on an edge of its box that can move and the time left allows it.

If an earlier By Egg Day answer exists for the same date, priced from within 3 TE of your TE now, it starts from that instead of a scan. **Stop & keep best** ends it at any point. The best route then shows in the card with "This is a quick estimate: Widen and run again looks further." (or "Custom looks further, in boxes you set."). Run Fast or Run Exact runs the same thing. Tested on one save lowered to TE 90, 100 and 115, it took about 12 minutes on 5 workers.

## Custom here

In Custom (called Exhaustive until Oct 22, 2026) you set the early stops yourself, as boxes (ranges of TEs). It tries every set of early stops in the boxes, and for each one finds the highest last stop that still makes the date: step up, step down, then halve the gap. The last stop isn't held to a box. Its winner is the best route in your boxes, and only in them. One 12-hour run of this search on Oct 10 simulated 153,785 routes.

- Suggest a space never builds more than 20,000 sets of early stops (about 80,000 routes); with no instant answer it centres on the quick estimate's best route.
- Boxes above 300,000 routes get a note with the estimated hours, and starting one above 100,000 routes (and again above 500,000) asks first.
- Searches here now build each ascension once for all the last stops tried from the same start, which makes Fast, Exact and Custom faster with the same results.
- The edge warning only shows for an edge that Widen and run again can move, not your own TE plus one.

See [[Custom|Exhaustive]] and [[Long runs]].

## What players' runs show so far

From the analytics of Oct 13, 2026, a small sample:

- 22 search runs could be paired with an instant answer for the same save. They came from 11 saves, only 4 of them from real players, and none was above TE 250.
- **No search has beaten the instant answer's TE by a date yet.** On the one save with like-for-like runs, a 43.7-hour run and a 7-minute run of the search around the instant answer found the same route. Both reached the same TE as the instant answer priced on the account (by Check exactly, as it was then), 17 minutes sooner and with one ascension fewer. That small gain came from ascending at once rather than on the hour.
- Runs that searched fewer numbers of ascensions finished 2 to 3 TE below the instant answer.

So a long search here mostly confirms the instant answer. That may change as more players, and higher-TE accounts, send runs.

## Prestige by (experimental)

**What it estimates.** How long your next prestige can wait before you lose a TE. It shows as one line under the instant answer, for example: "Prestige by Fri Nov 27, 2:00 PM to keep 248 TE", then what you'd get after that. On Target TE the same line says how long you can wait before your finish date slips by more than an hour.

**How.** It prices your routes again from each later whole hour, up to 8 days ahead. The farm keeps laying while you wait, for as long as its silos hold. Then it confirms the hour the answer drops with the route finder itself. The time it gives is a whole hour, one before the last start that keeps it. It only shows when your next prestige is within about a week, or the window is short. It is worked out on the route the green card shows, so with Prefer fewer ascensions on it is for the route with fewer ascensions. It doesn't know your no-prestige days ("Fast, Exact or Custom do").

**Where it is.** Turn it on in Setup › Experimental, or add `?prestigeBy=1` to the address for one visit (`?prestigeBy=0` turns it off for one visit). On this build it is **off by default on the live site** and on by default on the beta site.

**What research is behind it.** It was checked on five test cases. In four, its cutoff matched the full simulator to within an hour. In the fifth it was two hours early.

**Treat it as a hint.** Five cases are too few to trust. Leave yourself a margin, and work it out again from your new save after you prestige. A badly timed prestige near the weekly sale can cost up to a week.

## See also

- [[Instant answer]]
- [[Fast and Exact|Search nearby]]
- [[Custom|Exhaustive]]
- [[Long runs]]
- [[Build-up and low-TE accounts]]
- [[Leaderboard]]
- [[My runs]]
- [[FAQ]]
