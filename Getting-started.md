Load your save, find your way around the screens, set up Your setup, and get your first route on Fastest to 490 TE.

The planner is an unofficial fan tool, built on Joo's Auto Ascension Planner and the wasmegg tools. It is not affiliated with Auxbrain.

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

On **Single run**, the button that rebuilds the plan is **Generate Plan**, or **Update Plan** once a plan is there. It always rebuilds from scratch.

## The screens

Three tabs always show at the top: **Manual Planner**, **Auto Planner** and **My runs**. Two more, **Leaderboard** and **Science**, are off until you turn them on in Setup › How the site shows things (**Show the Leaderboard tab**, **Show the Science tab**). The choice is kept in this browser. A link to one of them (a shared link, or a button such as "When should I start? ›") still opens it, for that visit only.

- **Manual Planner.** Plan an ascension step by step yourself: research, habs, vehicles, egg shifts. It also has Plan Future Ascension, Continue Current Ascension and Reconcile Plan.
- **Auto Planner.** Three screens, and a shortcut to My runs at the end of its row:
  - **Single run** (Joo's Classic planner). Type the TEs you want to ascend at and it lays out every ascension from your start, with the weekly Research Sale and the Monday 2× earnings boost in it. Its **Artifacts & Stones** section lets you pick the earnings set, the delivery set and the stones to plan with, instead of what your save holds, and each ascension can take its own choice.
  - **Fastest to 490 TE.** Finds the stops that get you to your target soonest. The name follows your Final target TE, so it reads "Fastest to 400 TE" if you set 400.
  - **Highest TE by a date.** The highest TE you can reach by a date you pick. See [[Highest TE by a date]].
  - **My runs.** The same page as the My runs top tab.
- **My runs.** Where you are now (your save's age, a switch between Race to 490, Egg Day and By a date, your plan's next shifts with calendar reminders, hours ahead or behind, Building or Producing, Recalculate, your eggs and gear, your saved answers with How sure), then all your runs: the latest, the ones on the board (hidden ones too), what this browser saved, and results not sent yet. See [[My runs]].
- **Leaderboard** (when turned on). Egg Day, Race, All runs, By a date, Your latest run (now one line pointing to My runs), and Insights (charts from everybody's shared runs). See [[Leaderboard]].
- **Science** (when turned on). How it works (how the planner finds routes and how it was checked), What we need to check (runs the board still needs), Submit a sweep (upload a sweep's files), and When should I start? (one route priced from every hour of the next week).

A copy of the site with no leaderboard behind it never shows Leaderboard or Science, and their boxes in Setup are greyed out.

### Help improve the planner

Once a save is loaded, a box titled **Help improve the planner** can sit just under the tabs. It asks once in each browser. It has four ticks, all ticked when the box opens:

- Share my runs on the leaderboard when I press a share button
- Send my CSV with them (public)
- Send private diagnostics with them
- Keep sharing my checks (private, anonymous)

It also has **Credit me as** (with a name) or **Stay anonymous**. Every choice starts unticked, and **Yes, help improve it** stays off until you tick at least one (**No thanks** is always there). Yes turns on what you ticked, for the account on screen only. Anything you leave unticked stays off. **No thanks** changes nothing and the box doesn't come back in this browser. Either way, change or withdraw your answer later in Setup › Help improve the planner. See [[Privacy and security]] for what this sends.

Fastest and Highest TE by a date have the same layout: the [[Instant answer]] first, then two ways to search, one shown at a time: **Nearby routes** (see [[Search nearby]]) and **Exhaustive** (see [[Exhaustive]]).

## Your setup and the dock

On every Auto Planner screen, and on My runs, there is a floating **Setup** button at the bottom right. You can drag it anywhere; double-click the handle to put it back. The gear opens Your setup. The **−** and **+** beside it change the number of workers without opening anything.

There is one setup for all three Auto Planner screens. Change it once and Single run, Fastest and Highest TE by a date all use it. While a search runs, the plan start, your hours and time off are locked, because they change which route is fastest. Stop the search (your best so far is kept), change them, and start again.

What is in it:

- **Your save.** Your TE, save age, soul eggs, epic research and colleggtibles, and **Load latest save**.
- **When the plan starts.** If you don't set a start, the plan is timed from right now, which moves every time you reload. Set a date and time before a long run.
- **First ascension.** What happens to the ascension you are in now: Fastest (the default; it tries the others and takes the quickest), Continue my build-up, Finish without buying, or Prestige now. See [[Build-up and low-TE accounts]].
- **When you can play.** "Any hour" (the default) prestiges the moment each stop is reached, day or night. **Let me pick my hours** sets a daily window (7:00 am to 11:00 pm to start with) and the days you play. Each prestige and egg switch then waits for your window. The farm keeps laying while it waits, and the wait counts in that ascension's time. Single run doesn't plan around hours yet; the two searches do.
- **Time off from virtue.** Up to 8 stretches of days off the virtue farm (Egg Day is the usual one). The ascension you are in ends when time off starts and keeps its TE, and coming back is a complete rebuild. The searches price every route with the time off in it.
- **This computer.** Workers (half your cores, at most 12, until you pick a number; your pick is remembered), presets (Background, Balanced, Overnight), what to do when the tab is in the background, and **Keep my computer awake while a search runs** (on by default). See [[Long runs]].
- **Artifacts** the plan uses, **Help improve the planner** (your answer to the box above, with Change and Withdraw), and **Sharing** (Keep sharing my checks, off by default).
- **Experimental.** **Prestige by…**: a line under the instant answer saying how long your next prestige can wait before the answer gets worse. Still being checked, so treat it as a hint.
- **How the site shows things.** **Show dates as**: your browser's format, or year-month-day. **Show the Leaderboard tab** and **Show the Science tab** (both off to start with).

### Remembered for each account

Your hours, hold shifts, time off and first ascension are remembered in this browser **for each account**, filed under a scrambled form of the account (never the player ID). Load another account and it gets its own setup. Your setup shows "Remembered for this account" with the date, and **Reset to defaults**.

Some things are not remembered per account, on purpose: the plan start (it stays "now" or the time you set), and the workers and Stronger check level, which stay one per browser because they describe the computer, not the account. Opening a saved run or answer puts its settings back for that run without changing what is remembered.

Two settings live outside the dock:

- **Final target TE** (490 unless you change it). On the Nearby routes tab, pick Fast or higher and open **Search settings**; it is under **Start from a different route**. Exhaustive's settings have it too.
- **Limits.** The instant answer has an **At most N ascensions** filter (any number by default). Nearby routes' **Search settings** has **Fewest ascensions** and **Most ascensions** (5 and 8 to start with), counted including your final target. See the [[FAQ]].

## Your first run on Fastest

1. Open **Auto Planner**, then **Fastest to 490 TE**.
2. **The instant answer** appears within a few seconds. It looks your routes up in ascensions simulated ahead of time, so it covers every number of ascensions at once. It shows the fastest route and a row for each number of ascensions.
3. **Check exactly** starts by itself once the instant answer is ready. It runs the shown routes through the full simulator on your save, about 10 to 40 seconds a route, and fills in the "Exact, your account" column. That is the number to plan around. The button reads **Check all again** when it's done. With your hours on, it also prices each row's next-best route, because waiting for your hours can swap two close routes (see [[Instant answer]]).
4. **Stronger check** (the Nearby routes tab) has four levels:
   - **Light** runs by itself after Check exactly. It prices the instant answer's routes ascending at once, on your hours, then your own earlier routes for the same target. It doesn't look for new routes, so it has no Find button. Its best result can be sent to the [[Leaderboard]] with its own send button.
   - **Fast**, **Exact** and **Very high** do the same, then search the routes near the instant answer's. Pick one and press **Find**. In players' runs so far, Fast took about 5 to 10 minutes on an 8-core computer. Each level says how long it should take on your computer.
5. **Follow this route**, on the answer and each row, makes [[My runs]]' Right now follow that route instead of the checked one.
6. **Simulate this plan** opens a route in **Single run** (Joo's original planner) and simulates every shift on your save: when each TE arrives, and each ascension's dates and purchases.
7. Ascend at the times the plan shows. A few hours either side of the weekly Research Sale (it ends Saturday 9:00 am Pacific) can move a route by days.

Each result says which hours and time off it was priced with, for example "Priced with any hour, no time off". Under a search's result, **Dig deeper into your plan ›** opens [[My runs]] at Your runs, where the latest run shows each of its routes step by step.

### The progress bar

While a search runs, one dark progress bar sits under the tabs and stays in view as you scroll, on every tab. It is the only progress display. It shows how far the run is, about how long is left, and the best so far, with **Stop & keep best** beside it. On the run's own screen its button says **Jump to it**; elsewhere **Show it** takes you back. The details that used to sit in the page (the first guess, time per route, legs simulated) are under the bar's **Details**.

After each real ascension, load your latest save and run it again. Several routes are often near-ties, and the best pick can change.

## Where your saved runs and answers live

Everything below is kept in this browser, for each player ID. Clearing site data deletes it. [[My runs]] gathers it in one place, under Your runs: the latest run, Saved on this computer, and Not sent yet.

- **Saved runs** (Nearby routes and Exhaustive runs): the list is on the Exhaustive tab, and in My runs. Up to 20; past that, the oldest is dropped. Each keeps the save it was priced from, and an unfinished Exhaustive run can carry on.
- **Saved answers** (Highest TE by a date): **Save this answer** next to the result, then Open or Delete from the list. They are in My runs too.
- **Results not sent yet**: finished results that never reached the board, with **Send it now**, in My runs.
- **Your setup** and your consent choices: remembered for each account (see above, and [[Leaderboard]]).
- **The last checked instant answer** for the same save and setup shows at once on your next visit ("Saved from …"), with **Work it out again**.
- **Single run**'s plans are in the plan library on the Manual Planner.

## See also

- [[Home]]
- [[Instant answer]]
- [[Search nearby]]
- [[Exhaustive]]
- [[Highest TE by a date]]
- [[Build-up and low-TE accounts]]
- [[Long runs]]
- [[Leaderboard]]
- [[My runs]]
- [[Privacy and security]]
- [[FAQ]]
