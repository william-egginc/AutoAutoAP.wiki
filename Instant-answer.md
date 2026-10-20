# Instant answer

The instant answer prices every route from your TE to your goal in a second or two, using ascensions that were simulated ahead of time, then checks its routes against the full simulator on your own save.

AutoAutoAP is an unofficial fan tool built on Joo's Auto Ascension Planner and the wasmegg tools. It is not affiliated with Auxbrain. Every number comes from Joo's simulator; the planner's job is choosing which TEs to ascend at.

## How it is built

A fresh ascension depends on two things: the TE you start from and the hour of the week you start, because the weekly Research Sale always ends Saturday 9:00 am Pacific. So the precomputed table behind the instant answer holds one simulated fresh ascension for every start TE from 120 to 489 and every one of the 168 hours of the Pacific week, each with its build options (1, 2 or 3 sale weeks, with and without tier 13). That is 62,160 starts per gear set.

Only the build is simulated. The waiting after it is the simulator's own arithmetic, replayed exactly, so one start gives the time to every TE above it.

A route is a chain of stops (the TEs you ascend at). The instant answer prices a route by chaining these lookups:

- Your first ascension comes from your save (see [[Build-up and low-TE accounts]]).
- Each later ascension starts at the next whole hour and is looked up for its start TE and hour of the week. Inside the weekly sale it can also start at once, when that ends sooner.
- Your real egg counts are carried from one ascension to the next, so where each egg stands is kept exact.
- At each stop it takes the fastest of the build options for that stop, the way the simulator does.

## Does the instant answer check every option?

Not literally every one, but a very wide range. Here is exactly what it covers and what it leaves out.

**What it covers**

- **Every stop at every whole TE.** From each arrival it tries every TE above it, one TE at a time, up to the goal.
- **Up to 12 ascensions.** The finder works out the best route for each number of ascensions from 1 to 12 in the same pass.
- **Every build option** it has: 1, 2 or 3 sale weeks, with or without tier 13, picked per stop.
- **Your own first ascension**, in whichever of the four ways Your setup says.
- **Start TEs from 120 to 489.** Above 489 there is no row, so your one ascension to the goal is simulated live instead.

**How it keeps the work small**

The finder walks up through the TEs once. At each TE, for each number of ascensions, it keeps only the arrivals that nothing else beats on both time and eggs delivered (up to 6 of them). A route that is later with fewer eggs can never catch up, so dropping it loses nothing. The cap of 6 can drop a good one in rare cases. A polish then moves each stop by up to 2 TE, and neighbouring pairs by 1 TE together. On a computer that isn't a phone or small machine, a stronger polish runs in the background: it takes 3 of the finder's routes for each count, moves the first two stops up to 8 TE either way together, then polishes again.

**What it leaves out**

- **Stops above about 360 TE that aren't the end.** A route never continues from a stop above 360. Past about TE 340 a build already lays at its full rate, so an extra stop only adds a prestige. In 650 tested routes no fastest route had a stop above 338. A route can still end above 360, and By a date routes can end there.
- **Waiting to prestige.** Every fresh ascension starts on the next whole hour, never hours later on purpose. **Try waiting before each prestige** (see below) prices waits on request, and Prestige by (experimental) looks at later starts; see [[Highest TE by a date]].
- **Starting at once, outside the sale.** Light prices that (see below).
- **A fourth sale week** in one build. Neither the instant answer nor the searches try it.
- **Start TEs below 120.** There is no instant answer there. Highest TE by a date offers **Get a quick estimate** instead (see "No instant answer for your TE" below).
- **Your hours, time off and dates to hit** (see below).

**How well it finds the best:** in a brute-force check of every route up to 4 ascensions (2.5 million ascensions priced), the finder had the same best TE for every number of ascensions. At that TE it landed 1 to 3 hours behind the best route before its polish. In a 6 Oct benchmark it was more than an hour behind brute force in 0.8% of cases.

## Whose gear

There are three kinds of instant answer:

- **Your own gear,** when one has been built for gear exactly like yours: the same artifacts and stones, epic research and colleggtibles. The page checks this every time. If your gear has changed since, it says so and uses the fully maxed one. Some are built for a gear combination seen on the board, used below TE 340, with the maxed one above that.
- **Fully maxed gear,** for everyone else. Its waits run at your own peak delivery rate (the best delivery set your inventory can wear at full research). It assumes maxed epic research and colleggtibles, and says so if yours aren't.
- **Nearby gear,** used as a bracket on maxed gear: the page also prices your route on the nearest stronger and the nearest weaker gear set it has, and says your date likely falls between them. Not on phones or small machines.

The files are named by a scrambled code made in your browser, so nobody can tell whose gear a file was built from, and fetching one sends no player ID. (Your player ID does go to the game's server, through a relay, to load your save.) See [[Privacy and security]].

**Where the delivery-rate shortcut stops working.** From about TE 340 every build reaches full research, so only your delivery rate matters and scaling by it is exact. Below 340 your earnings set changes how much research a build gets through, which a delivery rate can't capture. The page warns you when your gear differs. Measured on a test account with slightly weaker gear, priced on maxed gear: ascensions were off by a median 0.48% from TE 200-299 (worst 10.8%) and 0.97% from TE 120-199 (1 in 10 over 6%).

## What you see

- **The green card.** On Fastest to 490 TE it shows the fastest route, when it reaches your goal, and how many ascensions. On Highest TE by a date it shows the highest TE by your date and the time to spare.
- **One row per number of ascensions,** inside the card. Each row has the instant answer's date, how far behind the fastest it is, the exact date on your account once Check exactly has run, the route, and a Simulate this plan button. Rows show up to one count past the best. "Show more ascension counts" opens the rest. A row can say "about the same: one more prestige for no gain".
- **Filters:** "At most N ascensions" (any number, or 1 to 12), and "Works inside my hours" when you use Let me pick my hours. Both are remembered in this browser.
- **Prefer fewer ascensions,** a line above the rows (see below).
- **The arrow (›) on a row,** once Check exactly has priced it: it opens that route's timeline (see "The route timeline" below). The "Check exactly: each ascension on the hour" timeline comes first, then Light's "each ascension at once" when Light has priced the route.
- **Follow this route**, on the green card and on each row, makes [[My runs]]' Right now follow that route for this goal instead of the checked one. It shows "Following ✓" on the route you follow.
- **Simulate this plan** opens the route in Single run (Joo's Classic planner, which was called Your plan) and simulates every shift on your save. After Check exactly it opens the checked route (By a date, the one that really makes the date on your account) and passes along the checked legs, for your time off and the first ascension's build. Before Check exactly the route is only the estimate, and Single run can finish it days later; see [[FAQ]]. So the button says when that is the case, in a small note under it:
  - "Instant answer's estimate on standard gear; press Check exactly first", until Check exactly has priced that route (on a phone, until you press it);
  - "This route couldn't be priced on your account", when Check exactly tried and failed;
  - on Highest TE by a date, "This route misses the date on your account", on a row the exact check found misses the date.
  Once the route is priced, the note goes away.
- **What if you had maxed gear? (all legendary + T4 stones)**, a folded line under the rows. Open it and the page finds your route again on the maxed instant answer, from your own start and first ascension, and says it in one line: on Fastest, for example, "With maxed gear: 490 on [date], [n] d sooner than your gear"; By a date, the TE you'd reach by then instead of yours. Once Check exactly has run, it also gives the exact figure on your account. It's a ballpark: it assumes you have the gear from your next prestige and uses the maxed instant answer, with maxed epic research and colleggtibles. If your gear is already maxed, it says so.

## Prefer fewer ascensions

Some players would rather do one or two fewer prestiges for a small cost. **Prefer fewer ascensions** lets the green card lead with the route with the fewest ascensions that is still within a margin of the best. It is **Off** by default, and your choice is remembered in this browser, one for each screen.

- **Fastest to 490 TE:** a margin in time: **Off**, **within 12 h**, **within 1 day**, **within 2 days**, or **custom…** (hours or days).
- **Highest TE by a date:** a margin in TE: **Off**, **same TE**, **within 1 TE**, **within 2 TE**, or **custom…**. "Same TE" means the fewest ascensions that still reach the highest TE, with some time to spare.

The help line under it says: "Picks the route with the fewest ascensions that is still within that margin of the fastest. It only changes which route the green box shows." (By a date it says "highest TE".) A tie on the count goes to the better route.

When the card leads with a shorter route, a line says what it costs and saves, for example "~3 h slower than the fastest ([date]), and 1 fewer ascension: 1 fewer prestige." By a date it reads like "1 TE below the highest (248, 6 ascensions), and 1 fewer ascension." Shifts saved are counted only when Check exactly has kept both routes' shifts. **Show the fastest instead ›** (By a date, "Show the highest TE instead ›") switches back for now without changing the setting. When nothing with fewer ascensions fits, a muted line says so, for example "No route with fewer ascensions is within 1 day."

It only changes which route the card shows. What is searched and priced stays the same, and Nearby routes, Exhaustive and Check exactly keep their own best. [[My runs]]' Right now changes only if you press **Follow this route** on the card.

## The route timeline

The arrow on a route opens its timeline. It is the same on the instant answer's rows, Highest TE by a date, Fastest's leg table, [[My runs]] (Right now and the latest run) and the search results. Nothing is worked out for it: it reads the legs the simulator kept.

Each ascension is one line: "A2 → 230 TE · reached Nov 5 at 4:00 pm". Open it and it lists every step of that ascension in order, the way Single run labels them:

- `C1 · Curiosity · Oct 29 at 7:00 pm · 29 min · 28 TE`

That is the step's code, the egg, when the farm moves onto it, how long it is laid, and the egg's TE when the farm moves off it. A typical ascension reads C1, I1, K1 (or K1, I1), C2, K2, R1, C3, H1, K3, C4, I2, R2, H2. Under the list, one small line gives each egg's first and last time in that ascension, with its TE.

A step with nothing laid says "(no laying: artifact swap / build step)". The usual one is **H1, 0 seconds**: the plan shifts to Humility only to swap to the production artifact set, and shifts straight on to Kindness (K3) in the same instant. Shifting and swapping artifacts take no time in the simulator. Both shifts are real and both are paid for. With your hours set, K3 can wait for your window, and then H1 lasts that wait instead.

If the legs were priced before the planner kept each egg's TE, the timeline shows the times without the TE. If the route's legs weren't kept at all, it says so, and on My runs a **Work them out** button prices that one route (about half a minute).

### What the shift codes mean

The letter is the egg, and the number counts the times the farm has been on that egg in this ascension. The egg an ascension starts on counts as 1. So C3 is the third stretch on Curiosity.

| Letter | Egg |
|---|---|
| C | Curiosity |
| I | Integrity |
| K | Kindness |
| R | Resilience |
| H | Humility |

What each step does in Joo's simulator (`src/auto/shifts`):

| Step | What it does |
|---|---|
| C1 | Starts the ascension on Curiosity with the earnings set on. Unlocks tiers and buys the fleet-size research, then other research by best return, for up to 30 minutes. |
| I1 | Integrity: buys habs until all four are Chicken Universes. |
| K1 | Kindness: buys the best vehicles it can afford for up to 30 minutes. If I1 would take under an hour straight after C1, the order is C1, I1, K1; otherwise C1, K1, I1. |
| C2 | Curiosity: the rest of the fleet-size research and Graviton Coupling, for up to 4 hours. |
| K2 | Kindness: fills every vehicle slot with Hyperloops and maxes train length. |
| R1 | Resilience: buys as many silos as it can in an hour. |
| C3 | Curiosity: the build phase. It rides out one or more weekly Research Sales buying research (1, 2 or 3 sale weeks, with or without tier 13). |
| H1 | Humility: swaps to the production set. Takes 0 seconds. |
| K3 | Kindness: buys any vehicles and trains still missing, then lays Kindness until the build phase ends and its TE target. |
| C4, I2, R2, H2 | Each lays its egg until that egg's share of the TE target for the stop. A step whose egg already has its share is skipped, so it doesn't appear. |

The TE for a stop is shared out one TE at a time to whichever egg needs the fewest more eggs, so the last steps differ from route to route. A low-TE account's first ascension can use a different opening, with more rounds; the codes still follow the same rule.

## Notes under the answer

The instant answer tells you when something may make it less accurate:

- **This account stalls.** The page measures how long a fresh ascension on your save sits on its first Integrity shift, the same check every search runs before it starts. Over an hour, the routes show with a note that their times include that wait. Over a week, no routes are shown, because every date would be that wait and not a plan. It shows your Clothed TE against the roughly 225 that accounts get through at.
- **Gear differs:** your earnings set or delivery is not the gear it was built on, and the route starts below about TE 340.
- **Epic research or colleggtibles not maxed** (on the maxed instant answer).
- **Not in the instant answer's routes:** your playing hours, time off or dates to hit, when you have set any.
- **Low-TE opening,** for accounts below TE 120 (see [[Build-up and low-TE accounts]]).
- **No instant answer,** below TE 120 or when none exists for your TE yet (see "No instant answer for your TE" above).
- **An older simulator:** when the instant answer was simulated with an older version of the simulator than the page runs.

Search results (Nearby routes and Exhaustive) have their own health box: a red "This result contradicts itself" box when the numbers can't be right, or an amber "Worth checking" box for warnings. See [[Search nearby]].

## Check exactly

Check exactly runs the instant answer's routes through the full simulator on your save, ascending on the hour as shown. It fills in the "Exact, your account" column by itself after the answer appears (on a phone or small machine, only when you press it). It takes about 10 to 40 seconds a route. In players' records so far, a whole check took a median of 45 seconds (20 checks). That's the number to plan around.

By a date, if a route misses the date on your account, Check exactly also tries the same stops with a lower last stop.

When it's done it says which hours and time off it priced with, for example "Priced with any hour, no time off". Under the answer, a **One more TE (n)** line says how much later the next TE would come: from what the run itself priced, or else "if you keep laying the same egg at the final rate". Another egg would need a shift, which starts the farm again from one chicken, so it only counts the egg being laid.

**Why it can differ from the estimate:**

- Your gear isn't the gear the instant answer was built on (see above).
- Your hours, time off and dates to hit go into Check exactly but not into the instant answer. With your hours on, Check exactly also prices each row's next-best route (see below).
- Your first ascension and any low-TE opening are simulated in full.

**On the hour or at once.** The instant answer and Check exactly start each fresh ascension on the next whole hour (inside the sale, at once when that ends sooner). A search starts it the moment the last one ends. Most of the time that's a fraction of an hour. But a start just before or after a sale deadline can move a single route by days. So ascend at the times the plan shows.

## Try waiting before each prestige

Once Check exactly has finished, the green card has a **Try waiting before each prestige** button, on Fastest to 490 TE and on Highest TE by a date. It runs only when you press it, because it prices the route a few hundred times on the full simulator (several minutes or more). Stops stay whole TE; this only asks whether to prestige a few hours after you reach a stop, with the old farm laying meanwhile.

- It prices the route with a wait of 1 to 24 hours before each prestige, one prestige at a time, then the waits together.
- It uses the hours in Your setup. With no hours set (or with egg shifts that don't wait for them) it warns: "These waits assume you can shift eggs at any hour. Set your hours in Setup first: with real hours, long waits usually lose."
- It suggests only safe waits. A wait is suggested only when it gains more than half an hour **and** being 2 hours off costs less than three times the gain. Otherwise the line reads "prestige as soon as you reach it", with why.
- A suggestion is a clock time, for example "After 222 (reached [date]): prestige at [date], 10:34 pm (wait 1 h). Finishes 1.5 h sooner." A wait held back says why, for example "After 222 (reached [date]): prestige as soon as you reach it. (Waiting 1 h gains 44 min, but 2 h later costs 92 h.)"
- **Stop** keeps what was priced so far.

Why so careful: waits are needle-sharp. On one test save with the player's hours, the best waits gained 44 minutes, while a wait 2 hours off cost 17 to 92 hours. Waits priced at any hour gained 8.9 hours there and lost it all once the shifts waited for the player's hours. That is one account, so treat a suggested wait as a hint, and set your hours first.

The command line has the same check: `--try-delays` prices one route (`--stages` and `--final`) with the same rule and the same words. Give it your hours (`--sleep-from`, `--sleep-until`), or it warns. See [[Long runs]].

## No instant answer for your TE

Below TE 120 (or when no instant answer exists for your TE yet), the card says "No instant answer below TE 120." or "No instant answer for your TE yet." and offers what to do instead.

- **On Highest TE by a date:** a **Get a quick estimate (about 10-15 min)** button. It runs a quick scan of 1 to 5 ascensions, then Nearby routes near its best, held to about 15 minutes on your machine. If the best route sits on the edge of a box and time is left, it widens that box once by itself. Stop keeps the best route so far. Afterwards a note says "This is a quick estimate" and points to **Widen and run again** or Exhaustive to look further.
- **On Fastest to 490 TE:** the quick estimate is on Highest TE by a date, and an **Open Highest TE by a date** button takes you there. Nearby routes still runs on Fastest, from a route spaced out from your TE.

More on low-TE accounts: [[Build-up and low-TE accounts]].

## Hours, time off and dates to hit

The instant answer does not model your hours or time off. With "Works inside my hours" ticked, it only keeps routes where every prestige falls inside your hours. It doesn't add any waiting for them. It also ignores dates to hit.

Check exactly and Light do model them: each prestige and egg switch waits for your awake window, the farm keeps laying while it waits, and time off is planned the same way.

### With your hours on, the next-best route is checked too

When you pick your hours, each egg shift inside an ascension waits for them as well as each prestige. (That is the default. Only a run or link saved with shifts not waiting shows a note in Your setup with **Make them wait too**.) The instant answer can't see those held shifts, and they can move a route by several hours. That is enough to swap two routes that were nearly tied.

So with your hours on, Check exactly and Light also price each row's **next-best route**: the route the instant answer ranked second for that number of ascensions. The better of the two on your account leads the row, and Simulate this plan, the timeline and the saved plan on [[My runs]] use it.

- A muted line under the counts says: "Your hours move shifts inside each ascension, which the instant answer can't see; Check exactly decides."
- When the second route wins, a small grey note under that row says so, for example "A route the instant answer ranked second finishes sooner with your hours (its pick 161 198 224 248 is 0.27 days later)". By a date it can say the second route makes the date, reaches more TE, or has more to spare.
- Fastest needs the second route to finish more than a minute sooner. A tie stays with the instant answer's pick.
- It costs about one more route per row, so Check exactly takes a little longer. Light's progress line counts these as well ("next-best route").
- With any hour, nothing changes: only each row's own route is priced.

Why it exists: on one tester's save (Egg Day, 7:00 am to 11:00 pm), held shifts moved routes by 4 to 7 hours. The instant answer's pick had 10.4 hours to spare on the account, while the route it ranked second had 16.8 hours. That is one example, not a measured rate.

## The Stronger check

Under the answer is a box with four levels: Light, Fast, Exact and Very high.

- **Light** runs by itself after Check exactly. It prices the instant answer's routes ascending at once, on your hours, and prices your own earlier routes for the same goal on your save as it is now. It doesn't look for new routes.
- **Fast, Exact and Very high** do the same, then run Nearby routes, a search near the instant answer's route. See [[Search nearby]].

Anything that beats the instant answer shows as "Best now".

## How accurate it is

From Science › How it works (updated 13 Oct 2026). Every sample here is small.

- **Whole routes on the gear they were built for:** the same as the simulator to the second when ascending on the hour. Checked on routes of 1 to 10 ascensions (1 Oct).
- **Real ascensions from the board, from TE 300 up:** median error 0.00%, 99 in 100 within 0.69%, worst 1.13% (4,367 ascensions, priced the site's way, 1 Oct).
- **Real ascensions on gear matched to the player:** median within 0.15% in every TE band, for ten accounts' instant answers (2-7 Oct).
- **Against Check exactly, same save:** each ascension within 0.09%, each route within 1.5 hours, and the same best route and TE by Egg Day every time. That's three checks from one test account on 10 Oct.
- **Against long searches:** the best TE for each number of ascensions (1 to 4) matched in every run with comparable settings. Whole routes were a median 1 to 1.5 hours apart, but 3 to 5 days apart on 1 to 3% of routes (a test account's 11 search CSVs, 10 Oct).
- **Against players' own searches:** on 36 submitted runs, the instant answer found a route at least as fast as the run's best every time (2-7 Oct). One miss is known, where brute force found a route 12 hours better.

**Below about TE 340 on maxed gear,** it can be a day or more out over a long route, and off by a TE on a date. Use Check exactly, or the Nearby gear bracket.

## Why a Fast Nearby routes search can still beat it

The instant answer is very good at finding the right stops, but a short Nearby routes search at Fast can still finish sooner because it:

- prices the exact setup with the full simulator, not the instant answer's estimate;
- tries routes the instant answer didn't list, including stops moved by a TE or a few;
- tries other numbers of ascensions within your limits;
- starts each ascension at once, not on the hour.

In players' runs so far (13 Oct 2026, a small sample), a short Fast search on Fastest to 490 TE found a route at least a day sooner in 9 of 12 runs. Some of that gap comes from how the instant route is priced. The search priced the instant route ascending at once, and near a sale deadline that can cost days. Leaving out two likely cases of this, it was 7 of 10. In one set of runs the instant answer was capped by the player's own "At most 5" filter. Longer searches (Exact, Very high, Exhaustive) rarely added more than a short one.

On Highest TE by a date, no search has beaten the instant answer's TE yet (22 paired runs from 4 real players, none above TE 250).

## See also

- [[Getting started]]
- [[Search nearby]]
- [[Exhaustive]]
- [[Highest TE by a date]]
- [[Build-up and low-TE accounts]]
- [[Privacy and security]]
- [[My runs]]
- [[Long runs]]
- [[FAQ]]
