Load your save, find your way around the screens, fill in Setup, and get your first route on Fastest to 490 TE.

The planner is an unofficial fan tool, built on Joo's Auto Ascension Planner and the wasmegg tools. It is not affiliated with Auxbrain.

## Loading your save

1. Type your player ID into the box at the top of the page and press **Load Player Data**. The "Where do I find my ID?" tip under the box says where the game shows it (Settings, then Privacy & Data, at the very bottom). Type it as the game shows it; since Release 7 a lower-case "ei" is turned into "EI" for you.
2. The planner asks the game's server for your save. It goes through a small relay, because a web page can't call the game's server directly. The planner makes no other call to the game.
3. The save is kept in your browser (IndexedDB), and your player ID is remembered in this browser's local storage, so the next visit opens on your account. Nothing here sends your save to the Leaderboard. See [[Privacy and security]] for exactly what is stored and what is sent.

The top of the page shows "Player Backup From" with the time of the save it loaded.

### Keep your save fresh

The planner can only see what the game last synced. A plan starts **now** by default, and the planner catches your farm up from the save's time to now at its current rate, the same credit the game gives for time away. That catch-up stops at what your silos hold.

- A save-age box says how fresh your save is: green "Up to date", yellow "Getting old" from half the time your silos hold, red "Out of date" from nine tenths of it. Past that, the answers won't be accurate. See [[My runs]].
- If you bought anything since the save, it isn't in the plan.
- To refresh: open Egg, Inc., let it sync, then come back and press **Load latest save** (in Setup, under Your save) or reload the page.

On **Single run**, the button that rebuilds the plan is **Generate Plan**, or **Update Plan** once a plan is there. It always rebuilds from scratch.

## The screens

Two tabs always show at the top: **Manual Planner** and **Auto Planner**. **My runs** shows once the account has something on it: a route you follow, an instant answer or saved answer, a kept search result, a saved run, or a Leaderboard run seen there before. It also shows while a search runs. Two more, **Leaderboard** and **Science**, are off until you turn them on in Setup › How the site shows things (**Show the Leaderboard tab**, **Show the Science tab**). The choice is kept in this browser. A link to one of them (a shared link, or a button such as "When should I start? ›") still opens it, for that visit only.

- **Manual Planner.** Plan an ascension step by step yourself: research, habs, vehicles, egg shifts. It also has Plan Future Ascension, Continue Current Ascension and Reconcile Plan.
- **Auto Planner.** Three screens: Fastest to 490 TE, Highest TE by a date and Single run. A new player, once the first save loads, lands on Highest TE by a date with Egg Day picked. A returning player gets the last tab they used.
  - **Single run** (Joo's Classic planner). Type the TEs you want to ascend at and it lays out every ascension from your start, with the weekly Research Sale and the Monday 2× earnings boost in it. Its **Artifacts & Stones** section lets you pick the earnings set, the delivery set and the stones to plan with, instead of what your save holds, and each ascension can take its own choice.
  - **Fastest to 490 TE.** Finds the stops that get you to your target soonest. The name follows your Final target TE, so it reads "Fastest to 400 TE" if you set 400.
  - **Highest TE by a date.** The highest TE you can reach by a date you pick. See [[Highest TE by a date]].
- **My runs.** Where you are now (your save's age and whether the server has a newer one, a switch between Fastest to 490 TE, Egg Day and any other date you planned for (each named by its date), the route you follow, **Next step** and **Next shifts** worked out on your loaded save, the [[Build-up tracker]], the full timeline, hours ahead or behind, Building or Producing, Try next, your eggs, silos and gear, your saved answers with How sure), then all your runs: the latest, the ones on the Leaderboard (hidden ones too), what this browser saved, and results not sent yet. See [[My runs]].
- **Leaderboard** (when turned on). Egg Day, Fastest to 490 TE, All runs, Other dates (Highest TE by a date answers for any date but Egg Day), Your latest run (now one line pointing to My runs), and Insights (charts from everybody's shared runs). See [[Leaderboard]].
- **Science** (when turned on). How it works (how the planner finds routes and how it was checked), What we need to check (runs the Leaderboard still needs), Submit a sweep (upload a sweep's files), and When should I start? (one route priced from every hour of the next week).

A copy of the site with no leaderboard behind it never shows Leaderboard or Science, and their boxes in Setup are greyed out.

### Help improve the planner

Once a save is loaded, a box titled **Help improve the planner** sits just under the tabs, open, until you answer. **Hide** folds it to a slim strip with **Choose…** and **No thanks**, for this visit only. An answer saved online (see "Saved online" below) counts as answered, so another browser doesn't ask again. On a phone the box is shorter, with the ticks behind "Choose what to share ›". It has four ticks, all unticked when the box opens:

- Share my runs on the leaderboard when I press a share button
- Send my CSV with them (public)
- Send private diagnostics with them
- Share my search results (private, anonymous)

It also has **Credit me as** (with a name) or **Stay anonymous**. Every choice starts unticked, and **Yes, help improve it** stays off until you tick at least one (**No thanks** is always there); **Yes to all** ticks all four, also turns on **Share my instant answer with my runs** and the Leaderboard tick under Run, and says yes in one press. Yes turns on what you ticked, for the account on screen only. Anything you leave unticked stays off. **No thanks** changes nothing and the box doesn't come back in this browser. **Credit me as** or **Stay anonymous** is one setting for the account: the same choice shows in Before you send and goes with each send. Either way, change or withdraw your answer later in Setup › Help improve the planner. See [[Privacy and security]] for what this sends.

Fastest and Highest TE by a date have the same layout: the [[Instant answer]] first, then one **Search** card with three choices: **Fast** and **Exact** (see [[Fast and Exact|Search nearby]]) and **Custom** (see [[Custom|Exhaustive]]). Until Oct 22, 2026 these were the Nearby routes and Exhaustive tabs.

## Setup and the dock

On every Auto Planner screen, and on My runs, there is a floating **Setup** button at the bottom right. You can drag it anywhere; double-click the handle to put it back. The gear opens Setup. The **−** and **+** beside it change the number of workers without opening anything.

There is one setup for all three Auto Planner screens. Change it once and Single run, Fastest and Highest TE by a date all use it. While a search runs, the plan start, Awake hours, No prestige days and Time off are locked, because they change which route is fastest. Stop the search (your best so far is kept), change them, and press Run again.

What is in it:

- **Your save.** Your TE, save age, soul eggs, epic research and colleggtibles, and **Load latest save**.
- **When the plan starts.** If you don't set a start, the plan is timed from right now, which moves every time you reload. Set a date and time before a long run.
- **First ascension.** What happens to the ascension you are in now: Soonest (the default; it tries the others and takes the quickest), Continue my build-up, Finish without buying, or Prestige now. See [[Build-up and low-TE accounts]].
- **Awake hours.** When you are on the virtue farm and able to shift or prestige. "Any hour" (the default) prestiges the moment each stop is reached, day or night. Or choose **Awake hours** and pick a daily window (7 am to 11 pm to start with) and the days you play: each egg shift and each prestige then happens only inside it, and one that falls outside waits for your next hour. You are still on the virtue farm while it waits, so the farm keeps laying and the TE it reaches counts; the wait counts in that ascension's time. Single run doesn't plan around Awake hours yet; Fastest to 490 TE and Highest TE by a date do.
- **No prestige days.** Days you stay on the virtue farm but won't prestige (press **Add days**; the first day added is tomorrow). Egg shifts still happen on them. A prestige that would land on one waits for the next allowed time (inside your Awake hours, if you set them), and the farm keeps laying while it waits, until its silos run out (Setup gives the time with your save's silos). The instant answer keeps them, and so do Fast, Exact and Custom. Single run doesn't plan around them yet.
- **Time off.** Days off the virtue farm, on the home farm: up to 8 stretches (Egg Day is the usual one). Nothing is earned on virtue while you are away. The ascension you are in ends when the time off starts and keeps the TE it reached, and coming back is a complete rebuild toward the same stop. The searches price every route with the time off in it.
- **This computer.** Workers (half your cores, at most 12, until you pick a number; your pick is remembered), presets (Background, Balanced, Overnight), what to do when the tab is in the background, and **Keep my computer awake while a search runs** (on by default). Its fold **Memory · detail kept for N routes** has **Keep per-ascension detail for [N] fastest routes** (0 keeps all; the default depends on the computer's memory). Past that number, the per-ascension detail of the other routes still goes to this computer's disk as the run goes, so Download CSV has every route's detail; a line there says when this browser can't do that (a private window, for example). See [[Long runs]].
- **Artifacts** the plan uses, **Help improve the planner** (your answer to the box above, with Change and Withdraw; after No thanks it lists only the sharing you turned on by hand), and **Sharing** (**Share my search results**, off by default, and **Share my instant answer with my runs**), with what is saved online.
- **Experimental.** **Prestige by…**: a line under the instant answer saying how long your next prestige can wait before the answer gets worse. Still being checked, so treat it as a hint.
- **How the site shows things.** **Show dates as**: your browser's format, or year-month-day. **Show the Leaderboard tab** and **Show the Science tab** (both off to start with).

### Remembered for each account

Awake hours (and whether shifts wait for them), Time off, No prestige days and first ascension are remembered in this browser **for each account**, filed under a scrambled form of the account (never the player ID). Load another account and it gets its own setup. Setup shows "Remembered for this account" with the date, and **Reset to defaults**.

Some things are not remembered per account, on purpose: the plan start (it stays "now" or the time you set), and the workers, which stay one per browser because they describe the computer, not the account. Your pick of Fast, Exact or Custom, and Prefer fewer ascensions, are remembered for each screen in this browser. Opening a saved run or answer puts its settings back for that run without changing what is remembered.

### Saved online

When the planner's server can be reached, part of this is also saved online for the account, so a new browser, a private window or another device starts with it once you enter your player ID:

- **Setup:** Awake hours (the window, the days, and whether they are on), Time off, No prestige days, the target TE and the time zone.
- **Your sharing choices:** the Help improve the planner answer, the sharing ticks, and Credit me as (the name only if you chose to be credited by name).

It is saved a couple of seconds after you change something, never just because a page loaded, and read when the account loads; the newer of the saved copy and this browser's wins. It is filed under a code made from your player ID, never the ID itself, the same code as the route you follow. Anyone who knows your player ID can make the same code, so they could read and change these values. There is no switch to turn this off. Not saved online: This computer (workers, memory and the detail setting), whether shifts wait for your Awake hours, the first ascension, the Stepping away? options and Prefer fewer ascensions. If the server can't be reached, everything still works in this browser. See [[Privacy and security]].

Two settings live outside the dock:

- **Final target TE** (490 unless you change it). Pick Fast or Exact and open **Settings** on the Search card; it is under **Start from a different route**. Custom's settings have it too.
- **Limits.** The instant answer has an **Ascensions from … to …** filter (any number by default). Fast and Exact's **Settings** has **Fewest ascensions** and **Most ascensions**, counted including your final target. Until you set them, they run from 3 to one more than the instant answer's count (5 and 8 before there is an instant answer). See the [[FAQ]].

## Your first run on Fastest

1. Open **Auto Planner**, then **Fastest to 490 TE**.
2. **The instant answer** appears within a few seconds. It looks your routes up in ascensions simulated ahead of time, so it covers every number of ascensions at once. It shows a route and a row for each number of ascensions. With **Prefer fewer ascensions** at its default, the route shown is the one with the fewest ascensions that finishes within 12 h of the fastest; a line says so, with **Show the fastest instead ›**.
3. The instant answer is an estimate, and it never changes by itself. To price routes on your own save, use the **Search** card under it. Pick **Fast** (picked to start with), **Exact** or **Custom**, and press **Run** (the button reads Run Fast, Run Exact or Run Custom). Nothing runs until you do. The tick under it, **Send the result to the Leaderboard when it finishes**, starts ticked if you said yes to sharing and unticked otherwise; ticked with sharing off, it opens **Before you send** instead of starting. Fast searches the routes near the instant answer's; in players' runs so far it took about 5 to 10 minutes on an 8-core computer. Exact is a wider search near it, and Custom tries every route in boxes you set. Each says how long it should take on your computer. Its result shows in the card, and the instant answer points to it ("Fast found … See it ↓"). Until Release 6 a **Check exactly** button and a four-level bar (Light, Fast, Exact, Very high) did this job; both are gone.
4. After a search on Fastest, if the instant answer has a route with a different number of ascensions that may finish sooner, an amber note says so. Its **Price this route** button puts that route in Custom's first box; press **Run Custom** to price it.
5. **Follow this route**, on the instant answer, each row and a search's result, makes [[My runs]]' Right now follow that route. The first answer for Fastest to 490 TE and for Egg Day 2027 is followed by itself if you follow nothing yet. With the planner's server reachable, the route you follow is also saved online, so another device that loads the same account sees it, and My runs keeps its **Earlier versions** with **Restore**. See [[My runs]].
6. **Simulate this plan** opens a route in **Single run** (Joo's original planner) and simulates every shift on your save: when each TE arrives, and each ascension's dates and purchases.
7. Ascend at the times the plan shows. A few hours either side of the weekly Research Sale (it ends Saturday 9:00 am Pacific) can move a route by days.

Each result says which Awake hours and Time off it was priced with, for example "Priced with any hour, no time off". Under a search's result, **Dig deeper into your plan ›** opens [[My runs]] at Your runs, where the latest run shows each of its routes step by step.

### The progress bar

While a search runs, one dark progress bar sits under the tabs and stays in view as you scroll, on every tab. It is the only progress display. It shows how far the run is, about how long is left, and the best so far, with **Stop & keep best** beside it. On the run's own screen its button says **Jump to it**; elsewhere **Show it** takes you back. The details that used to sit in the page (the first guess, time per route and the rest) are under the bar's **Details**.

After each real ascension, load your latest save and run it again. Several routes are often near-ties, and the best pick can change.

## Where your saved runs and answers live

Everything below is kept in this browser, for each player ID. Clearing site data deletes it. (The route you follow, Setup and your sharing choices are the exceptions: they are also saved online when the server is reachable; see above and [[My runs]].) [[My runs]] gathers it in one place, under Your runs: the latest run, Saved on this computer, and Not sent yet.

- **Saved for later** (was Saved runs; Fast, Exact and Custom runs): the list is in Custom, and in My runs. Up to 20; past that, the oldest is dropped. Saving the same run again refreshes its entry (the button says "Saved ✓"). Each keeps the save it was priced from, and an unfinished Custom run can carry on.
- **Saved answers** (Highest TE by a date): **Save this answer** next to the result, then Open or Delete from the list. Saving the same answer again refreshes its entry ("Saved ✓"). They are in My runs too.
- **Results not sent yet**: finished results that never reached the Leaderboard, with **Send it now**, in My runs.
- **Setup** and your consent choices: remembered for each account, and partly saved online (see above, and [[Leaderboard]]).
- **The last instant answer** for the same save and setup shows at once on your next visit ("Saved from …"), with **Work it out again**.
- **Single run**'s plans are in the plan library on the Manual Planner.

## See also

- [[Home]]
- [[Instant answer]]
- [[Fast and Exact|Search nearby]]
- [[Custom|Exhaustive]]
- [[Highest TE by a date]]
- [[Build-up and low-TE accounts]]
- [[Long runs]]
- [[Leaderboard]]
- [[My runs]]
- [[Privacy and security]]
- [[FAQ]]
