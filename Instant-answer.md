# Instant answer

The instant answer prices every route from your TE to your goal in a second or two, using ascensions that were simulated ahead of time. Its numbers never change by themselves. To price routes with the full simulator on your own save, run a search under it: Fast, Exact or Custom.

AutoAutoAP is an unofficial fan tool built on Joo's Auto Ascension Planner and the wasmegg tools. It is not affiliated with Auxbrain. Every number comes from Joo's simulator; the planner's job is choosing which TEs to ascend at.

## How it is built

A fresh ascension depends on two things: the TE you start from and the hour of the week you start, because the weekly Research Sale always ends Saturday 9:00 AM Pacific. So the precomputed table behind the instant answer holds one simulated fresh ascension for every start TE from 120 to 489 and every one of the 168 hours of the Pacific week, each with its build options (1, 2 or 3 sale weeks, with and without tier 13). That is 62,160 starts per gear set.

Only the build is simulated. The waiting after it is the simulator's own arithmetic, replayed exactly, so one start gives the time to every TE above it.

A route is a list of stops (the TEs you ascend at). The instant answer prices a route by joining these lookups, one ascension after another:

- Your first ascension comes from your save (see [[Build-up and low-TE accounts]]).
- Each later ascension starts at the next whole hour and is looked up for its start TE and hour of the week. Inside the weekly sale it can also start at once, when that ends sooner. With Awake hours set, a fresh ascension starts on the first whole hour from which its opening shifts fit inside your hours, and the card says so. (Measured on one account's own instant answer, hours 7:00 AM to 11:00 PM, ascensions started at 7:00 PM or later: 31 of 56 were within an hour of the simulator before this rule, 52 after.)
- Your real egg counts are carried from one ascension to the next, so where each egg stands is kept exact.
- At each stop it takes the fastest of the build options for that stop, the way the simulator does.

## Does the instant answer check every option?

Not literally every one, but a very wide range. Here is exactly what it covers and what it leaves out.

**What it covers**

- **Every stop at every whole TE.** From each arrival it tries every TE above it, one TE at a time, up to the goal.
- **Up to 12 ascensions.** The finder works out the best route for each number of ascensions from 1 to 12 in the same pass.
- **Every build option** it has: 1, 2 or 3 sale weeks, with or without tier 13, picked per stop.
- **Your own first ascension**, in whichever of the four ways Setup says.
- **Start TEs from 120 to 489.** Above 489 there is no row, so your one ascension to the goal is simulated live instead.

**How it keeps the work small**

The finder walks up through the TEs once. At each TE, for each number of ascensions, it keeps only the arrivals that nothing else beats on both time and eggs delivered (up to 6 of them). A route that is later with fewer eggs can never catch up, so dropping it loses nothing. The cap of 6 can drop a good one in rare cases. A polish then moves each stop by up to 2 TE, and neighbouring pairs by 1 TE together. On a computer that isn't a phone or small machine, a stronger polish runs in the background: it takes 3 of the finder's routes for each count, moves the first two stops up to 8 TE either way together, then polishes again.

**What it leaves out**

- **Stops above about 360 TE that aren't the end.** A route never continues from a stop above 360. Past about TE 340 a build already lays at its full rate, so an extra stop only adds a prestige. In 650 tested routes no fastest route had a stop above 338. A route can still end above 360, and By a date routes can end there.
- **Waiting to prestige.** Every fresh ascension starts on the next whole hour, never hours later on purpose (apart from waiting for your Awake hours or your No prestige days, see below). **Try waiting before each prestige** (see below) prices waits on request, and Prestige by (experimental) looks at later starts; see [[By Egg Day|Highest TE by a date]].
- **Starting at once, outside the sale.** Fast, Exact and Custom start each ascension at once (see "On the hour or at once" below).
- **A fourth sale week** in one build. Neither the instant answer nor the searches try it.
- **Start TEs below 120.** There is no instant answer there. By Egg Day offers **Get a quick estimate** instead (see "No instant answer for your TE" below).
- **Time off and dates to hit** (see "Awake hours, No prestige days, Time off and dates to hit" below).

**How well it finds the best:** in a brute-force check of every route up to 4 ascensions (2.5 million ascensions priced), the finder had the same best TE for every number of ascensions. At that TE it landed 1 to 3 hours behind the best route before its polish. In a Oct 6 benchmark it was more than an hour behind brute force in 0.8% of cases.

## Whose gear

There are four kinds of instant answer. The page takes the first that fits:

- **Your own gear,** when one has been built for gear exactly like yours: the same artifacts and stones, epic research and colleggtibles. The page checks this every time. If your gear has changed since, it says so and goes on to the next. Some are built for a gear combination seen on the Leaderboard, used below TE 340, with the maxed one above that.
- **A delivery-set table moved to your gear** (since Release 10). Tables are built for 13 delivery sets (metronome, compass and gusset; the fourth slot does not matter). Among the ones that cover your TE, the page picks the one whose gear is closest to yours, moves it to your gear, and tells you which. If it ends below your route's TE, the next closest table above it carries on, and the chain finishes on the maxed table. If your own delivery set has a table, it wins a tie. From the top down, the sets are (T4 unless marked): TE 150-339, Legendary / Legendary / Epic; Legendary / Epic / Epic; Legendary / Epic / Legendary; Epic / Epic / Legendary. TE 75-339: Epic / Legendary / Legendary; Epic / Rare / Common; Rare / Rare / Common; Epic / Rare / T2 Epic; T3 Epic / Epic / T4 Epic; T3 Epic / Rare / Epic; T3 Epic / Epic / T2 Epic; T3 Epic / no compass / T2 Epic. TE 75-149: T3 Rare / T4 Rare / T2 Epic. Science > Help check says which case you are in.
- **Fully maxed gear, adjusted to yours,** when no delivery-set table covers your TE. The page moves the maxed instant answer to your gear: weaker earnings gear counts as starting a few TE lower, and delivery is scaled to your own rate. One amber note says so: "Your gear isn't one the instant answers were built for, so this answer is the fully maxed one adjusted to your gear's rate (about 1–2% off per ascension). Over a whole route that adds up: in checks on one account, the route it picked finished up to about 5 days later than shown. Fast gives your real date." Before Release 10 this was the answer for everyone without a table of their own.
- **Nearby gear,** used as a bracket on maxed gear: the page also prices your route on the nearest stronger and the nearest weaker gear set it has, and says your date likely falls between them. Not on phones or small machines.

Which kind answered is also what the "which table answered" count in Setup › Sharing reports, anonymously and once a day: see [[Privacy and security]].

The files are named by a scrambled code made in your browser, so nobody can tell whose gear a file was built from, and fetching one sends no player ID. (Your player ID does go to the game's server, through a relay, to load your save.) See [[Privacy and security]].

**Where the adjustment is weakest.** From about TE 340 every build reaches full research, so only your delivery rate matters. Below that, your earnings set changes how much research a build gets through, so the adjusted answer is rougher there. Run a Fast search for your own times.

## What you see

The instant answer sits in a folding section titled **Instant answer**, at the top of Target TE and By Egg Day. Everything on it is the instant answer's own estimate: nothing on the card prices a route on your account.

- **The green card.** On Target TE it shows when the fastest route reaches your goal, how many days and ascensions it takes, and the route. On By Egg Day it shows the highest TE by your date, the time to spare (marked **tight** under a day), the route and when it gets there. Both are labelled "instant answer".
- **When each step happens,** a folded line in the green card: for each ascension, when you prestige and when its stop is reached, to the hour. A prestige that waits says so: it waits for your Awake hours, or past your No prestige days. Each egg shift is in Simulate this plan.
- **One line under the card:** "These are instant answers, worked out ahead of time. For an answer priced on your account (your awake hours, your current ascension, your gear), run Fast, Exact or Custom below."
- **Every number of ascensions,** a table under the card. On Fastest each row has the count, when it reaches the target, how far behind the fastest it is, and the route. On By Egg Day each row has the count, the TE and time to spare, when it is reached, and the route. Rows show up to one count past the best. "Show more ascension counts" opens the rest. A row can say "about the same: one more prestige for no gain". On a phone, each row is a block and each value carries its name (Ascensions, Reaches N, Behind, Route; or TE · spare, Reached).
- **Filters:** "Ascensions from … to …" (blank is any number; it was "At most N ascensions" until Release 6), and "Works inside my awake hours" when you have set Awake hours. Both are remembered in this browser.
- **Prefer fewer ascensions,** a line above the rows (see below).
- **Follow this route**, on the green card and on each row, makes [[My runs]]' Right now follow that route for this goal. It shows "Following ✓" on the route you follow. With the planner's server reachable, the route you follow is also saved online, so your other devices see it, and My runs keeps its earlier versions with **Restore**. See [[My runs]].
- **Simulate this plan**, on the green card and on each row, opens the route in Single run (Joo's Classic planner, which was called Your plan) and simulates every shift on your save, from the plan start the answer was worked out from and with your time off. The route is only the instant answer's estimate, so Single run can finish it later than the card says; see [[FAQ]]. For a route priced on your account, run a search and use its result.
- **What if you had maxed gear? (all legendary + T4 stones)**, a folded line under the rows. Open it and the page finds your route again on the maxed instant answer, from your own start and first ascension, and says it in one line: on Fastest, for example, "With maxed gear: 490 on [date], [n] d sooner than your gear"; on By Egg Day, the TE you'd reach by then instead of yours. It's a ballpark: it assumes you have the gear from your next prestige and uses the maxed instant answer, with maxed epic research and colleggtibles. If your gear is already maxed, it says so.
- **A pointer to a search's result.** Once a Fast, Exact or Custom search has a finished result for the same goal on this save, one line at the top of the section says so, for example "Fast found 312 TE on your account. See it ↓". It is the only thing on the card a search changes.
- **The last instant answer** for the same save, setup and filters shows at once on your next visit ("Saved from …"), with **Work it out again**.
- **After an update.** Since Release 7 each kept answer carries a code for the version of the planner's code that worked it out. When an update changes that code, a kept answer is not reused: the page works it out again, and meanwhile shows the old one marked "From … (older version), checking…". The same holds for an answer read back from the planner's server. On [[My runs]], How sure for such an answer is Low ("worked out by an older version of this page") until the new one is in.

## Prefer fewer ascensions

Some players would rather do one or two fewer prestiges for a small cost. **Prefer fewer ascensions** lets the green card lead with the route with the fewest ascensions that is still within a margin of the best. It is on by default: **within 12 h** on Target TE (any target) and **same TE** on By Egg Day (Egg Day too). Your own pick, Off included, is remembered in this browser, one for each screen. With Release 6 the defaults changed from Off, and every earlier pick was reset once, Off included.

- **Target TE:** a margin in time: **Off**, **within 12 h**, **within 1 day**, **within 2 days**, or **custom…** (hours or days).
- **By Egg Day:** a margin in TE: **Off**, **same TE**, **within 1 TE**, **within 2 TE**, or **custom…**. "Same TE" means the fewest ascensions that still reach the highest TE, with some time to spare.

The help line under it says: "Picks the route with the fewest ascensions that is still within that margin of the fastest. It only changes which route the green box shows." (On By Egg Day it says "highest TE".) A tie on the count goes to the better route.

When the card leads with a shorter route, a sentence says so, for example "The box shows the route with the fewest ascensions that finishes within 12 h of the fastest." Then a line says what it costs and saves, for example "~3 h slower than the fastest ([date]), and 1 fewer ascension: 1 fewer prestige." On By Egg Day it reads like "1 TE below the highest (248, 6 ascensions), and 1 fewer ascension." **Show the fastest instead ›** (on By Egg Day, "Show the highest TE instead ›") switches back for now without changing the setting ("Showing the fastest for now; Prefer fewer ascensions is still on.", with **Show the fewest-ascensions route ›** to go back). When nothing with fewer ascensions fits, the card shows the best route and says nothing about it.

It only changes which route the card shows. Fast, Exact and Custom keep their own best. A few things follow the card's route: until you set them yourself, the search's ascension limits run from 3 to one more than the count the card leads with; the "Prestige by" line is worked out on it; and [[My runs]]' Right now, while it shows the instant answer, uses it too, as does the instant answer shared with your runs.

## The route timeline

The arrow on a priced route opens its timeline. It is the same on a search's results (Fastest's ascension table, By Egg Day's result card) and on [[My runs]] (Right now and the latest run). The instant answer's own rows have no timeline, because nothing on them was simulated; its green card has "When each step happens" instead. Nothing is worked out for the timeline: it reads the ascensions the simulator kept.

Each ascension is one line: "A2 → 230 TE · reached Nov 5 at 4:00 PM". Open it and it lists every step of that ascension in order, the way Single run labels them:

- `C1 · Curiosity · Oct 29 at 7:00 PM · 29 min · 28 TE`

That is the step's code, the egg, when the farm moves onto it, how long it is laid, and the egg's TE when the farm moves off it. A typical ascension reads C1, I1, K1 (or K1, I1), C2, K2, R1, C3, H1, K3, C4, I2, R2, H2. Under the list, one small line gives each egg's first and last time in that ascension, with its TE.

A step with nothing laid says "(no laying: artifact swap / build step)". The usual one is **H1, 0 seconds**: the plan shifts to Humility only to swap to the production artifact set, and shifts straight on to Kindness (K3) in the same instant. Shifting and swapping artifacts take no time in the simulator. Both shifts are real and both are paid for. With Awake hours set, K3 can wait for your window, and then H1 lasts that wait instead.

If the ascensions were priced before the planner kept each egg's TE, the timeline shows the times without the TE. If the route's ascensions weren't kept at all, it says so, and on My runs a **Work them out** button prices that one route (about half a minute).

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

## It is an estimate

Under the date in the green box the card says: "An estimate worked out ahead of time: a Fast search on your save often lands a few days either side." The instant answer comes from tables worked out ahead of time, not from your save, so a search on your own save can land earlier or later.

## Notes under the answer

The instant answer shows one line under the answer for the most important caveat in effect, with **Why? ›** listing them all. Notes it can give:

- **This account stalls.** The page measures how long a fresh ascension on your save sits on its first Integrity shift, the same check every search runs before it starts. Over an hour, the routes show with a note that their times include that wait. Over a week, no routes are shown, because every date would be that wait and not a plan. It shows your Clothed TE against the roughly 225 that accounts get through at.
- **Gear differs:** your earnings set or delivery is not the gear it was built on, and the route starts below about TE 340.
- **Epic research or colleggtibles not maxed** (on the maxed instant answer).
- **Not in the instant answer's routes:** your time off or dates to hit, when you have set any ("Fast, Exact and Custom include them"). Your Awake hours and No prestige days are in it (see below).
- **Low-TE opening,** for accounts below TE 120 (see [[Build-up and low-TE accounts]]).
- **No instant answer,** below TE 120 or when none exists for your TE yet (see "No instant answer for your TE" below).
- **An older simulator:** when the instant answer was simulated with an older version of the simulator than the page runs.
- **It couldn't be loaded:** "The instant answer couldn't be loaded." with **Retry**, or, when the site was updated while the tab was open, a message to reload the page.
- **It couldn't be shown:** "The instant answer couldn't be shown: something went wrong drawing it on this page. Show it again, or use Fast, Exact or Custom below." with **Show it again** and a closed **Details** fold (the error, with any ID and address query removed).

Search results (Fast, Exact and Custom) have their own health box: a red "This result contradicts itself" box when the numbers can't be right, or an amber "Worth checking" box for warnings. See [[Fast and Exact|Search nearby]].

## Pricing a route on your account

The instant answer is an estimate. To price routes with the full simulator on your own save, run a search in the **Search** card under it (see "The search under it" below). Fast, Exact and Custom run each route they try through the full simulator, ascending at once, on your Awake hours. That takes about 10 to 40 seconds of one processor core a route.

Until Release 6 a **Check exactly** button priced the instant answer's own rows on your save and filled in an "Exact, your account" column. It is gone, and the instant answer's numbers no longer change. Older saved results may still show "simulator check" for it.

A search's result says which Awake hours and Time off it priced with, for example "Priced with any hour, no time off". Under the result, a **One more TE (n)** line says how much later the next TE would come: from what the run itself priced, or else "if you keep laying the same egg at the final rate". Another egg would need a shift, which starts the farm again from one chicken, so it only counts the egg being laid.

**Why a search's result can differ from the estimate:**

- Your gear isn't the gear the instant answer was built on (see above).
- Your time off and dates to hit go into the searches but not into the instant answer.
- With Awake hours, an ascension's first shifts can wait in ways the instant answer can't time. A search simulates them.
- Your first ascension and any low-TE opening are simulated in full.
- A search starts each ascension at once (see the next paragraph).

**On the hour or at once.** The instant answer starts each fresh ascension on the next whole hour (inside the sale, at once when that ends sooner). A search starts it the moment the last one ends. Most of the time that's a fraction of an hour. But a start just before or after a sale deadline can move a single route by days. So ascend at the times the plan shows.

## Try waiting before each prestige

A search's result card has a **Try waiting before each prestige** button, on Target TE (under a Fast or Exact result) and on By Egg Day. Until Release 6 it sat on the instant answer's card. It runs only when you press it, because it prices the route a few hundred times on the full simulator (several minutes or more). Stops stay whole TE; this only asks whether to prestige a few hours after you reach a stop, with the old farm laying meanwhile.

- It prices the route with a wait of 1 to 24 hours before each prestige, one prestige at a time, then the waits together.
- It uses the Awake hours in Setup. With none set (or with egg shifts that don't wait for them) it warns: "These waits assume you can shift eggs at any hour. Set your awake hours in Setup first: with real awake hours, long waits usually lose."
- It suggests only safe waits. A wait is suggested only when it gains more than half an hour **and** being 2 hours off costs less than three times the gain. Otherwise the line reads "prestige as soon as you reach it", with why.
- A suggestion is a clock time, for example "After 222 (reached [date]): prestige at [date], 10:34 PM (wait 1 h). Finishes 1.5 h sooner." A wait held back says why, for example "After 222 (reached [date]): prestige as soon as you reach it. (Waiting 1 h gains 44 min, but 2 h later costs 92 h.)"
- **Stop** keeps what was priced so far.

Why so careful: waits are needle-sharp. On one test save with the player's Awake hours, the best waits gained 44 minutes, while a wait 2 hours off cost 17 to 92 hours. Waits priced at any hour gained 8.9 hours there and lost it all once the shifts waited for the player's Awake hours. That is one account, so treat a suggested wait as a hint, and set your Awake hours first.

The command line has the same check: `--try-delays` prices one route (`--stages` and `--final`) with the same rule and the same words. Give it your Awake hours (`--sleep-from`, `--sleep-until`), or it warns. See [[Long runs]].

## No instant answer for your TE

Below TE 120 (or when no instant answer exists for your TE yet), the card says "No instant answer below TE 120." or "No instant answer for your TE yet." and offers what to do instead.

- **On By Egg Day:** a **Get a quick estimate (about 10-15 min)** button. It runs a quick scan of 1 to 5 ascensions, then a Fast search near its best, held to about 15 minutes on your machine. If the best route sits on the edge of a box and time is left, it widens that box once by itself. Stop keeps the best route so far. Afterwards a note says "This is a quick estimate" and points to **Widen and run again** or Custom to look further.
- **On Target TE:** the quick estimate is on By Egg Day, and an **Open By Egg Day** button takes you there. Fast and Exact still run on Fastest, from a route spaced out from your TE.

More on low-TE accounts: [[Build-up and low-TE accounts]].

## Awake hours, No prestige days, Time off and dates to hit

Setup has three kinds of "not now", one name each:

- **Awake hours.** You are on the virtue farm but can shift or prestige only inside these hours. When you set them, **Works inside my awake hours** is ticked by default (once you untick it yourself, it stays unticked). Ticked, each prestige waits for your Awake hours and the times shown include the wait; the farm keeps laying meanwhile. With Setup's shifts waiting for your Awake hours too (the default), the egg shifts inside each ascension wait as well. A stop reached late in your day can wait for the next morning to prestige, and the card says so. When an ascension's first shifts take longer than your Awake hours last, it says the answer is less certain: a search simulates them.
- **No prestige days.** Days you stay on the virtue farm but won't prestige. Egg shifts still happen on them. The instant answer keeps them, ticked box or not: a prestige that would land on one waits for the next allowed time, and the farm keeps laying until its silos run out (the times shown include the wait). The "Prestige by" line doesn't know them; Fast, Exact and Custom do.
- **Time off.** Days off the virtue farm, on the home farm. Nothing is earned on virtue while you are away: the ascension in progress ends when the time off starts, keeping the TE it reached, and coming back is a complete rebuild. Time off is not in the instant answer, and neither are dates to hit. A note says so, and Fast, Exact and Custom include them.

With Awake hours that limit when you can prestige, a line under the card says: "With awake hours on, a prestige even a few minutes off the time shown can move your finish by days, so prestige at the time shown."

Until Release 6, with Awake hours on, Check exactly also priced each row's next-best route, because held shifts could swap two nearly tied routes. On one tester's save (Egg Day, 7:00 AM to 11:00 PM), held shifts moved routes by 4 to 7 hours, and the route the instant answer ranked second had 16.8 hours to spare on the account against its pick's 10.4. That is one example, not a measured rate. A search prices your Awake hours in full, so run one when routes are close.

## The search under it

Under the instant answer is one **Search** card. It says: "Checks the instant answer harder, with the full simulator on your save. Pick how hard to look; your choice is remembered." Pick one of three under "How to search":

- **Fast** ("usually close to the best"): a search around the instant answer's route. It is picked before your first choice.
- **Exact** ("a second opinion"): a wider search around it, priced the same way.
- **Custom** ("to prove it in your boxes"): every route in boxes you set.

Your pick is remembered for each screen in this browser, and it locks while a search runs. Nothing runs by itself: press **Run** (it reads Run Fast, Run Exact or Run Custom). Tick **Send the result to the Leaderboard when it finishes** under it to send the result too; until Release 6 that was a second button, Find and submit. Each option says what it does, how long it should take on your computer, and what it can miss. See [[Fast and Exact|Search nearby]] and [[Custom|Exhaustive]].

On Fastest, after a search, an amber note can say the instant answer has a route with a different number of ascensions that may finish sooner. Its **Price this route** button fills Custom's first box with that route's stops and opens Custom; press **Run Custom** to price it with the full simulator.

The four-level bar (Light, Fast, Exact, Very high) and the Nearby routes and Exhaustive tabs were replaced by this card on Oct 22 and 23, 2026. Light, which ran by itself after Check exactly, is gone. Older runs may be labelled "Instant answer" (the retired Light level) or "Exact (wider)" (the retired Very high, which says "This run used Exact (wider).").

## How accurate it is

From Science › How it works (updated Oct 13, 2026). Every sample here is small.

- **Whole routes on the gear they were built for:** the same as the simulator to the second when ascending on the hour. Checked on routes of 1 to 10 ascensions (Oct 1).
- **Real ascensions from the Leaderboard, from TE 300 up:** median error 0.00%, 99 in 100 within 0.69%, worst 1.13% (4,367 ascensions, priced the site's way, Oct 1).
- **Real ascensions on gear matched to the player:** median within 0.15% in every TE range, for ten accounts' instant answers (Oct 2-7).
- **Against the full simulator on the account (then called Check exactly), same save:** each ascension within 0.09%, each route within 1.5 hours, and the same best route and TE by Egg Day every time. That's three checks from one test account on Oct 10.
- **Against long searches:** the best TE for each number of ascensions (1 to 4) matched in every run with comparable settings. Whole routes were a median 1 to 1.5 hours apart, but 3 to 5 days apart on 1 to 3% of routes (a test account's 11 search CSVs, Oct 10).
- **Against players' own searches:** on 36 submitted runs, the instant answer found a route at least as fast as the run's best every time (Oct 2-7). One miss is known, where brute force found a route 12 hours better.

**Below about TE 340 on maxed gear,** it can be a day or more out over a long route, and off by a TE on a date. Run a Fast search, or look at the Nearby gear bracket.

## Why a Fast search can still beat it

The instant answer is very good at finding the right stops, but a short Fast search can still finish sooner because it:

- prices the exact setup with the full simulator, not the instant answer's estimate;
- tries routes the instant answer didn't list, including stops moved by a TE or a few;
- tries other numbers of ascensions within your limits;
- starts each ascension at once, not on the hour.

In players' runs before Oct 23, 2026, on about 5 accounts, a short Fast search on Target TE often found a route at least a day sooner than the instant answer's. Treat that as an upper bound: part of the gap came from how the old instant answer's route was priced (the search priced it ascending at once, and near a sale deadline that can cost days), and it has not been measured again since. Longer searches (Exact, the old Very high, and Custom) rarely added more. That sample is small.

On By Egg Day, no search up to Oct 13, 2026 beat the instant answer's TE, but that rests on only 2 like-for-like runs from one save starting below TE 150. Both reached the same TE; one was a 43.7-hour search, and a 7-minute one found the same route. That sample is very small.

## See also

- [[Getting started]]
- [[Fast and Exact|Search nearby]]
- [[Custom|Exhaustive]]
- [[By Egg Day|Highest TE by a date]]
- [[Build-up and low-TE accounts]]
- [[Privacy and security]]
- [[My runs]]
- [[Long runs]]
- [[FAQ]]

## Changes since Release 10.3 (live as of Release 11.1)

Instant answers cover more gear at lower TE, including weaker earnings sets from TE 60 (Release 10.12). They match your gear the same way every time, and some gear sets get more accurate dates (Release 10.14). With **Wait for ships, then shift** or **Next TE, then leave** set on [[My runs]], instant answers are off and the page works the route out exactly.
