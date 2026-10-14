Load your save, find your way around the screens, set up Your setup, and get your first route on Fastest to 490 TE.

The planner is an unofficial fan tool, built on Joo's Auto Ascension Planner and the wasmegg tools. It is not affiliated with Auxbrain.

> **Beta site now, live site soon:** Light pricing at once, the About and privacy link in the footer, and Hide from the public are on the beta site now and are coming to the live site soon.

## Loading your save

1. Type your player ID into the box at the top of the page and press **Load Player Data**. The "Where do I find my ID?" tip under the box says where the game shows it (Settings, then Privacy & Data, at the very bottom). The ID is case-sensitive.
2. The planner asks the game's server for your save. It goes through a small relay, because a web page can't call the game's server directly. The planner makes no other call to the game.
3. The save is kept in your browser (IndexedDB), and your player ID is remembered in this browser's local storage, so the next visit opens on your account. Nothing here sends your save to the leaderboard. See [[Privacy and security]] for exactly what is stored and what is sent.

The top of the page shows "Player Backup From" with the time of the save it loaded.

### Keep your save fresh

The planner can only see what the game last synced. A plan starts **now** by default, and the planner catches your farm up from the save's time to now at its current rate, the same credit the game gives for time away. That catch-up stops at what your silos hold.

- If the save is older than your silos hold, the planner says so in red: the answers won't be accurate.
- If you bought anything since the save, it isn't in the plan.
- To refresh: open Egg, Inc., let it sync, then come back and press **Load latest save** (in Your setup, under Your save) or reload the page.

On **Your plan**, the button that rebuilds the plan is **Generate Plan**, or **Update Plan** once a plan is there. It always rebuilds from scratch.

## The screens

The tabs at the top are the same everywhere:

- **Manual Planner.** Plan an ascension step by step yourself: research, habs, vehicles, egg shifts. It also has Plan Future Ascension, Continue Current Ascension and Reconcile Plan.
- **Auto Planner.** Three screens:
  - **Your plan** (Joo's Classic planner). Type the TEs you want to ascend at and it lays out every ascension from your start, with the weekly Research Sale and the Monday 2× earnings boost in it.
  - **Fastest to 490 TE.** Finds the stops that get you to your target soonest. The name follows your Final target TE, so it reads "Fastest to 400 TE" if you set 400.
  - **Highest TE by a date.** The highest TE you can reach by a date you pick. See [[Highest TE by a date]].
- **Compare.** The leaderboard: Egg Day, Race, My plans, All runs, By a date, and Insights (charts from everybody's shared runs). See [[Leaderboard]].
- **Science.** How it works (how the planner finds routes and how we checked it), What we need to check (runs the board still needs), Submit a sweep (upload a sweep's files), and When should I start? (one route priced from every hour of the next week).

Fastest and Highest TE by a date have the same layout: the [[Instant answer]] first, then two ways to search, one shown at a time: **Nearby routes** (see [[Search nearby]]) and **Exhaustive** (see [[Exhaustive]]).

## Your setup and the dock

On every Auto Planner screen there is a floating **Setup** button at the bottom right. You can drag it anywhere; double-click the handle to put it back. The gear opens Your setup. The **−** and **+** beside it change the number of workers without opening anything.

There is one setup for all three Auto Planner screens. Change it once and Your plan, Fastest and Highest TE by a date all use it. While a search runs, the plan start, your hours and time off are locked, because they change which route is fastest. Stop the search (your best so far is kept), change them, and start again.

What is in it:

- **Your save.** Your TE, save age, soul eggs, epic research and colleggtibles, and **Load latest save**.
- **When the plan starts.** If you don't set a start, the plan is timed from right now, which moves every time you reload. Set a date and time before a long run.
- **First ascension.** What happens to the ascension you are in now: Fastest (the default; it tries the others and takes the quickest), Continue my build-up, Finish without buying, or Prestige now. See [[Build-up and low-TE accounts]].
- **When you can play.** "Any hour" (the default) prestiges the moment each stop is reached, day or night. **Let me pick my hours** sets a daily window (7:00 am to 11:00 pm to start with) and the days you play. Each prestige and egg switch then waits for your window. The farm keeps laying while it waits, and the wait counts in that ascension's time. Your plan doesn't plan around hours yet; the two searches do.
- **Time off from virtue.** Up to 8 stretches of days off the virtue farm (Egg Day is the usual one). The ascension you are in ends when time off starts and keeps its TE, and coming back is a complete rebuild. The searches price every route with the time off in it.
- **This computer.** Workers (half your cores, at most 12, until you pick a number; your pick is remembered), presets (Background, Balanced, Overnight), what to do when the tab is in the background, and **Keep my computer awake while a search runs** (on by default). See [[Long runs]].
- **Artifacts** the plan uses, and **Sharing** (Keep sharing my checks, off by default).
- **Experimental.** **Prestige by…**: a line under the instant answer saying how long your next prestige can wait before the answer gets worse. Still being checked, so treat it as a hint.
- **How the site shows things.** **Show dates as**: your browser's format, or year-month-day.

Two settings live outside the dock:

- **Final target TE** (490 unless you change it). On the Nearby routes tab, pick Fast or higher and open **Search settings**; it is under **Start from a different route**. Exhaustive's settings have it too.
- **Limits.** The instant answer has an **At most N ascensions** filter (any number by default). Nearby routes' **Search settings** has **Fewest ascensions** and **Most ascensions** (5 and 8 to start with), counted including your final target. See the [[FAQ]].

## Your first run on Fastest

1. Open **Auto Planner**, then **Fastest to 490 TE**.
2. **The instant answer** appears within a few seconds. It looks your routes up in ascensions simulated ahead of time, so it covers every number of ascensions at once. It shows the fastest route and a row for each number of ascensions.
3. **Check exactly** starts by itself once the instant answer is ready. It runs the shown routes through the full simulator on your save, about 10 to 40 seconds a route, and fills in the "Exact, your account" column. That is the number to plan around. The button reads **Check all again** when it's done.
4. **Stronger check** (the Nearby routes tab) has four levels:
   - **Light** runs by itself after Check exactly. It prices the instant answer's routes ascending at once, on your hours, then your own earlier routes for the same target. It doesn't look for new routes, so it has no Find button.
   - **Fast**, **Exact** and **Very high** do the same, then search the routes near the instant answer's. Pick one and press **Find**. In players' runs so far, Fast took about 5 to 10 minutes on an 8-core computer. Each level says how long it should take on your computer.
5. **Simulate this plan** opens a route in **Your plan**, simulated step by step on your save: each ascension, its dates and purchases.
6. Ascend at the times the plan shows. A few hours either side of the weekly Research Sale (it ends Saturday 9:00 am Pacific) can move a route by days.

After each real ascension, load your latest save and run it again. Several routes are often near-ties, and the best pick can change.

## Where your saved runs and answers live

Everything below is kept in this browser, for each player ID. Clearing site data deletes it.

- **Saved runs** (Nearby routes and Exhaustive runs): the list is on the Exhaustive tab. Up to 20; past that, the oldest is dropped. Each keeps the save it was priced from, and an unfinished Exhaustive run can carry on.
- **Saved answers** (Highest TE by a date): **Save this answer** next to the result, then Open or Delete from the list.
- **The last checked instant answer** for the same save and setup shows at once on your next visit ("Saved from …"), with **Work it out again**.
- **Your plan**'s plans are in the plan library on the Manual Planner.

## See also

- [[Home]]
- [[Instant answer]]
- [[Search nearby]]
- [[Exhaustive]]
- [[Highest TE by a date]]
- [[Build-up and low-TE accounts]]
- [[Long runs]]
- [[Leaderboard]]
- [[Privacy and security]]
- [[FAQ]]
