# Highest TE by a date

Highest TE by a date finds the highest TE you can reach by a date you pick (Egg Day by default), from your save and Your setup.

## What it answers

Fastest to 490 TE asks "when do I get there?". Highest TE by a date asks "how far can I get by then?". The finish line is a date, and the answer is the highest TE reached by it, then the most time to spare at that TE.

Plans include the weekly Research Sale and the Monday 2× earnings boost, the same as Single run (Joo's Classic planner). Other game events aren't simulated. Like any run, it uses the plan start, hours, time off and computer settings in Your setup.

Near the end of a route, one more TE is worth about two days at TE 240-340. So a few hours either way can decide whether you make a TE.

## The instant answer's line

At the top is the [[Instant answer]], in a green card headed "Highest TE by" your date:

- the TE you reach and the time to spare, marked **tight** when it's under a day;
- the route and when it gets there;
- one row for each number of ascensions near the best (up to two more than the best), each with the instant answer's TE, the exact TE on your account once Check exactly has run, the spare time and a Simulate this plan button.

Check exactly fills in the exact column by itself. If a route misses the date on your account, it tries the same stops with a lower last stop, so each row ends on a route that really makes it. If the exact answer differs, the card says what the instant answer said.

Two settings and one button sit with the card (all explained on [[Instant answer]]):

- **Prefer fewer ascensions** (off by default): lead with the route with the fewest ascensions within a margin in TE of the highest. The choices are **Off**, **same TE**, **within 1 TE**, **within 2 TE** and **custom…**. "Same TE" means the fewest ascensions that still reach the highest TE, with time to spare. It only changes which route the card shows.
- **Try waiting before each prestige**, after Check exactly: prices the checked route with a wait of 1 to 24 hours before each prestige, on your Setup hours, and shows the spare at your date. It suggests a wait only when it is worth it and safe.

Under each Simulate this plan button, a small note says when the route it opens is only the instant answer's estimate: "Instant answer's estimate on standard gear; press Check exactly first" before Check exactly has priced it, and "This route misses the date on your account" on a row the exact check found misses it. A checked row has no note. Each row's arrow opens its timeline, every ascension step by step (see "The route timeline" on [[Instant answer]]).

## The answer card

When a search (Nearby routes or Exhaustive) finishes, its best route shows in a green card:

- **"Highest by" your date**, the route, the TE, when it's reached and the time to spare. If you can ascend before you reach the last stop, it says from when.
- **TE per egg at the end:** each egg's TE, how many eggs its next TE needs, and in the **Next TE** column the date it would arrive. Only the egg the farm is on at the end gets a date. The others say "after a shift", because moving to another egg starts the farm again from one chicken.
- **The next-TE line** shows only when that next TE would come after your date: "Laying on after the last stop, your next TE (…) would come about …, after the deadline, so it isn't counted." It counts only the egg being laid. If laying on would reach the next TE before the date, the search should have found that route (it prices the last stop one TE higher), so the card shows no line and notes it in the black box instead.
- **One more TE (n):** under the card, how much later one more TE would come, from the run's own pricing or, failing that, by laying on the same egg at the final rate.
- **Simulate this plan** opens the route in Single run (Joo's Classic planner) and simulates every shift on your save. Share, CSV and Save answer sit beside it.
- **The leg table** has an arrow on each ascension that opens its steps in order (C1, I1, K1, C2 and so on, each with its egg, start, length and TE), then each egg's first and last time. H1 usually shows 0 seconds: it is the artifact swap. See "What the shift codes mean" on [[Instant answer]].
- **Dig deeper into your plan ›** under the card opens [[My runs]] at Your runs. Press **Latest Egg Day run** (or **Latest Highest TE by a date run**) there if it opens on Fastest; it shows the timeline of each of the run's top routes.

**Best for each stop count**, under the card, has the same arrow on each row whose times were kept. The run's top routes are on [[My runs]] › Your runs, also with an arrow on each row; a row whose times weren't kept has a **Work them out** button there (one route on one worker, about half a minute, with Cancel).

## "A better route may exist"

Sometimes a run may not have searched as far as it could. This hint shows when the run stopped early, its boxes were narrow, or its best route sits on the edge of a box. It also needs the route to have more time to spare than one more TE costs.

What one more TE costs comes from the run's own numbers where it can (its last TE against the TE below). Otherwise it uses measured figures: about 51 hours at TE 239-248 and about 45 hours at TE 327-338, measured on two accounts. Outside those TEs it falls back on when the route's own next TE would come by laying on the same egg after the last stop, an upper bound. A finished search over its whole space with its best route inside its boxes already tried the last stop one TE higher, so the hint doesn't show then.

It says, for example, "A better route may exist: this run stopped early with … spare, more than one TE's worth. Let it finish, or widen the boxes."

## With your hours on

When you pick your hours, the egg shifts inside each ascension wait for them too, and the instant answer can't see that. So Check exactly also prices each row's next-best route: the route the instant answer ranked second for that number of ascensions. The second route leads the row when it makes the date and the pick misses it, reaches more TE, or has the same TE with more time to spare. A small grey note under the row then says which and names the pick it replaced. A tie stays with the pick.

Check exactly only tries lower last stops for a row when neither route makes the date. With any hour, nothing changes. It costs about one more route per row. More on why on [[Instant answer]].

## Stronger check: Light, Fast, Exact, Very high

The Stronger check box sits under the instant answer. Each level says what it does, how long it should take on your computer, and what it can miss.

- **Light** runs by itself after Check exactly. It prices the instant answer's routes ascending at once, on your hours, and prices your own earlier routes for this date on your save. If the instant answer's top route misses the date on your account, it also tries that route one TE lower (two if needed). With your hours on, it also prices each row's other route (see below). It doesn't look for new routes.
- **Fast** does Light, then Nearby routes. For each number of ascensions the instant answer has, it tries every route with each early stop within **3 TE** of the instant answer's route. The last stop is found to the exact TE. Sized to stay under about **25 minutes** on a typical 8-core computer.
- **Exact** is the same with **4 TE** either side, sized to stay under about **2 hours**.
- **Very high** is the same with **5 TE** either side, sized to stay under about **8 hours**.

Those widths are for routes of up to 3 stops. Longer routes get one or two TE less, because the number of routes grows fast with each stop. If a search would still take too long, it narrows the biggest set first. The instant answer's own route is always tried. The times are caps, not measurements: only one timed Nearby run on this screen exists (7 minutes for 1,184 routes on a 20-thread PC).

While the instant answer is still being worked out, Find waits for it ("Checking for an instant answer…", at most 10 seconds). With no instant answer for your TE, Find runs the quick estimate (see "No instant answer: Get a quick estimate" below).

More on these levels: [[Search nearby]].

## No instant answer: Get a quick estimate

Below TE 120, or when no instant answer exists for your TE yet, the card says "No instant answer below TE 120." (or "No instant answer for your TE yet.") and offers **Get a quick estimate (about 10-15 min)** in its place. Pick a date first. It does what you would otherwise do by hand:

1. **A quick scan:** a rough first look at 1 to 5 ascensions, on a wide grid, with each last stop found to the exact TE.
2. **Nearby routes** around the scan's best route for each count, in boxes sized to what is left of about 15 minutes on your machine.
3. **One small widening round,** only if the best route sits on an edge of its box that can move and the time left allows it.

If an earlier By a date answer exists for the same date, priced from within 3 TE of your TE now, it starts from that instead of a scan. **Stop and keep the best** ends it at any point. The best route then shows in the card with "This is a quick estimate: Widen and run again looks further." (or "Exhaustive looks further, in boxes you set."). Find on Nearby routes runs the same thing. Tested on one save lowered to TE 90, 100 and 115, it took about 12 minutes on 5 workers.

## Exhaustive here

In Exhaustive you set the early stops yourself, as boxes (ranges of TEs). It tries every set of early stops in the boxes, and for each one finds the highest last stop that still makes the date: step up, step down, then halve the gap. The last stop isn't held to a box. Its winner is the best route in your boxes, and only in them. One 12-hour Exhaustive run on 10 Oct simulated 153,785 routes.

- Suggest a space never builds more than 20,000 sets of early stops (about 80,000 routes); with no instant answer it centres on the quick estimate's best route.
- Boxes above 300,000 routes get a note with the estimated hours, and starting one above 100,000 routes (and again above 500,000) asks first.
- Searches here now build each ascension once for all the last stops tried from the same start, which makes both Nearby routes and Exhaustive faster with the same results.
- The edge warning only shows for an edge that Widen and run again can move, not your own TE plus one.

See [[Exhaustive]] and [[Long runs]].

## What players' runs show so far

From the analytics of 13 Oct 2026, a small sample:

- 22 search runs could be paired with an instant answer for the same save. They came from 11 saves, only 4 of them from real players, and none was above TE 250.
- **No search has beaten the instant answer's TE by a date yet.** On the one save with like-for-like runs, a 43.7-hour run and a 7-minute Nearby run found the same route. Both reached the same TE as the checked instant answer, 17 minutes sooner and with one ascension fewer. That small gain came from ascending at once rather than on the hour.
- Runs that searched fewer numbers of ascensions finished 2 to 3 TE below the instant answer.

So a long search here mostly confirms the instant answer. That may change as more players, and higher-TE accounts, send runs.

## Prestige by (experimental)

**What it estimates.** How long your next prestige can wait before you lose a TE. It shows as one line under the instant answer, for example: "Prestige by Fri Nov 27, 2 pm to keep 248 TE", then what you'd get after that. On Fastest to 490 TE the same line says how long you can wait before your finish date slips by more than an hour.

**How.** It prices your routes again from each later whole hour, up to 8 days ahead. The farm keeps laying while you wait, for as long as its silos hold. Then it confirms the hour the answer drops with the route finder itself. The time it gives is a whole hour, one before the last start that keeps it. It only shows when your next prestige is within about a week, or the window is short.

**Where it is.** Turn it on in Your setup › Experimental, or add `?prestigeBy=1` to the address for one visit (`?prestigeBy=0` turns it off for one visit). On this build it is **off by default on the live site** and on by default on the beta site.

**What research is behind it.** It was checked on five test cases. In four, its cutoff matched the full simulator to within an hour. In the fifth it was two hours early. If Check exactly gives a different answer from the instant answer the line was worked out on, it warns you.

**Treat it as a hint.** Five cases are too few to trust. Leave yourself a margin, and work it out again from your new save after you prestige. A badly timed prestige near the weekly sale can cost up to a week.

## See also

- [[Instant answer]]
- [[Search nearby]]
- [[Exhaustive]]
- [[Long runs]]
- [[Build-up and low-TE accounts]]
- [[Leaderboard]]
- [[My runs]]
- [[FAQ]]
