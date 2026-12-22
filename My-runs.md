My runs shows where you are now, from your save and the answers already worked out, and then all your runs: the latest, the ones on the Leaderboard, what this browser saved, and results not sent yet.

## Where it is

- **My runs** is a top tab, after Manual Planner and Auto Planner (and after [[Leaderboard]], when that tab is turned on in Setup). Its address is `#/myruns`.
- The tab shows once the account has something there: a route you follow, an instant answer or saved answer kept for it, a kept Fast, Exact or Custom result, a saved run, or a run of yours seen on the Leaderboard. It also shows while a search runs. (Until Release 6 it always showed.)
- Until Release 6 the same page was also a fourth button in the Auto Planner's row. It is a top tab only now.
- Old links to the Leaderboard's "My plans" view land here.
- A copy of the planner with no leaderboard behind it still has My runs. It says "This build of the site has no leaderboard, so your runs stay on this computer and nothing is sent anywhere."

### The Setup pill

The floating **Setup** pill sits in the bottom right corner at every width, over the page: Setup, a one-line summary, and − workers +. You can drag it, and it keeps its place. Its line names your Awake hours, Time off and No prestige days in the browser's own date and time format, for example "7:00 AM–11:00 PM · time off Oct 29–30 · no prestige Oct 27". After two stretches of days it adds "+N more". With no time off it says "no time off".

## What is worked out here

My runs runs no search, and it finds no new routes. It reads your save and the answers this browser (or the Leaderboard) already holds. Three things are worked out here, in the background, each in one worker of its own:

- **The instant answer's pricing**, when this browser has none for your save and Setup (after a Setup change, or in a fresh browser). It only prices; it finds no routes. See "Following a route" below.
- **An estimate of the route you follow**, on the instant answer's data, when nothing kept has its times.
- **The ascension you are in**, simulated on your save, for the route you follow when its times are only the instant answer's. See "Next step and Next shifts" below. The same simulation gives the [[Build-up tracker]] its list, while you are building and the tracker is open.

Each one waits until the page has settled, never runs while a search is running (it waits, and starts when the search ends), and stops when you leave My runs. The buttons on the page only open the screen that runs a search, set up. You press Run there.

From the top, the page has: the save line and silo line, Right now (with the Build-up tracker), Your eggs, the saved-answer tile for the goal you picked, Try next, Your routes at a glance, and Your runs.

## The save line and the silo line

Every time on the page comes from your save, so a small line at the top says how fresh it is, and another says when your silos run out. Since Release 9 these are two quiet lines, the same on My runs, Target TE, By Egg Day and Single run's Setup bar. (Release 7 to 8 had one box that turned yellow or red.)

**The save line** says when your save is from and how old it is, for example "Your save is from Oct 16 at 2:40 PM, 2h ago", with **Load a fresh one ›**. It reads two clocks: the save's age, and the silo time used (how long since your virtue farm last ran), against what your silos hold. Once the save is getting old, it adds **Why is my save out of date?** and **Details ›**. Past a day old, its text turns amber and asks you to let the game sync ("Open Egg, Inc. and let it sync.").

- **Getting old** starts at half your silo time used, and **out of date** at nine tenths. Neither comes before 1 hour, whatever your silos hold. With ten silos at full Silo Capacity (30 hours), getting old starts at 15 hours and out of date at 27.
- Without a virtue ascension under way, or when the save doesn't say what the silos hold, it goes by the save's age against 3 hours (one silo).

**The silo line** shows with a virtue ascension under way: when your silos run out, as of your save. For example "Silos run out about Oct 16 at 2:40 PM (from your save)". With under 30% of your silo time left it turns amber and says so: "Silos are low: from your save, they run out about Oct 16 at 2:40 PM. If you've opened the game since, they've refilled; the save just hasn't caught up." Once that time has passed it reads "From your save, your silos ran out about Oct 16 at 2:40 PM." with the same sentence. Opening the game refills the silos, but the planner only sees them once the game has synced, so the line can't tell. Without a virtue ascension there is no silo line.

**Details ›** gives the save's time, when the virtue farm last ran, your silos and what is left, where getting old and out of date start for you, the 30% rule for the silo line, and how the catch-up works.

**Check your clock.** If your save is more than 5 minutes later than your device's clock, the page can't tell its age. It turns yellow, says "Check your clock", and asks you to set the date and time to automatic, then reload.

The link fetches your save again and stays on My runs. With no save loaded, the page asks you to load one.

### Is there a newer save on the server?

Once per page load, the page asks the game's server for your save's time, quietly, the same way **Load** does. It skips this when you are offline or your save is under 10 minutes old, and it never puts that save into the planner by itself.

- If the server has a newer save, the save line's button reads **A newer save is on the server · Load it**.
- If the save you have is already the newest, Details says so, for example "This is the newest save on the server (synced 3h ago)." A fold, **Why is my save out of date?** (once the save is getting old), explains that the game sends your save only while it is open: force close the game, open it again, then reload the page.
- If the check fails or is skipped, the save line stays as above.

## Right now

Right now shows the plan you are on. For each goal it starts from the instant answer, kept for a day after its screen works it out. Once a **Fast**, **Exact** or **Custom** search has a finished result for the same goal on the same save, that result takes over when it is better:

- **By Egg Day** (Egg Day too): the result takes over when it makes the date, even with a TE less, because it was priced on your account and the instant answer was not.
- **Target TE**: the result takes over, because its finish was simulated on your account and the instant answer's is an estimate.

A pill under the route line says which one you see:

- **from the instant answer**: "worked out ahead of time; times rounded to the hour". There are no calendar buttons.
- **from your Fast run, on your account** (or Exact, or Custom): when it was done and from which save, with exact times and calendar buttons. One line says why it replaced the instant answer, for example "Finishes 1.2 days sooner than the instant answer for the same goal:", with **Go back to the instant answer**. After going back, **Use your Fast run** undoes it.
- **from your Fast run (sent from another browser), on your account**: see "A run sent from another browser" below.

A result that doesn't take over is named in one line, for example "Your Fast run lands after Egg Day starts, so Right now follows the instant answer." With nothing saved for the goal, the card says so and offers **Work it out ›** (or **Work out my plan ›**).

Older plans that were priced by the retired Check exactly still show, marked "simulator check".

### Which plan: the switch

A row of buttons at the top of the card picks the goal: **Target TE** (your own target first, if it isn't 490), **Egg Day** (with the year), and a button such as **By Feb 10, 2027** for any other date you have a saved plan for. A target or a date you follow a route for (see below) gets its own button too. Each button says when its plan was calculated, or "no saved plan yet", or "no saved plan with its times yet" when only an answer without its times is kept. A goal you follow a route for says so, for example "following · lands about Nov 4, 2026" or "following · working out its times".

Everything under the switch follows the goal you pick: the route line, Next step, the events, the calendar reminders, the on-track chip, the shift total and the full timeline. A goal with nothing saved says "no saved plan for this goal yet" with **Work it out ›**, which opens that goal's screen.

The card opens on the goal worked out last. Your pick holds for this visit; it isn't stored, and it goes back to the goal worked out last when you load another account or a new save.

Within a goal, which plan it shows, in order: a plan from the save you loaded, then one priced with your current Awake hours and Time off, then one priced on the full simulator, then the best for the goal. The header says "Plan for Target TE calculated …", how it was priced (instant answer, Fast run, Exact run, Custom run, "estimate from the instant answer's data", or "simulator check" for an older one), what Awake hours it was priced with, and which save it came from. If your setup changed since, it says **Setup changed since this plan.** with **Get the instant answer for your Setup ›**. If the plan came from an older save, it says that too.

Under the switch, one line names the route: "Following 197 → 222 → 247 → 285 → 313 (Egg Day 2027)". The stop of the ascension you are in is underlined, and the stops already passed are grey. The same line goes into every calendar event.

### The card

The card shows:

- **The egg** you are on, with its picture, which ascension of the plan you are in, and your TE so far.
- **Building or Producing**, a badge on the egg's line, with your laying rate under it (see below).
- **Hours ahead or behind.** A chip compares your loaded save with where the plan expected you to be (see "Hours ahead or behind" below). For example "On schedule (within an hour)" or "5 hours behind, as of 3:42 PM". When you are behind, Next step adds the same words with **Run Fast ›**, which opens the goal's screen with your save and Fast selected.
- **Keep building or Finish without buying**, when that choice applies (see below).
- **Next step** and **Next shifts** (see below).
- **The [[Build-up tracker]]**, folded: what to buy in your build-up, check-in by check-in.
- **Gear** (see below).
- **The events table** (see below).
- **Full timeline**, folded (see "The full timeline" below).

### Next step and Next shifts

**Next step** says what to do next. When the route you follow has only the instant answer's times, the page simulates the ascension you are in on your loaded save, in the background, and Next step comes from that simulation:

- "Prestige at …", when a fresh ascension is due to start;
- "Building up until about …", during the build-up, up to the first shift (an ascension that carries on your farm as it is has no build-up line);
- "Shift to Kindness at …", between shifts;
- "Prestige at …" after the last shift, or on the route's last ascension "Reach 490 TE at …".

The prestige times wait for your Awake hours and past your No prestige days. With Time off ahead, the simulation ends the ascension when the time off starts and builds it again after. Next step then says "Your time off starts …: go to your home farm (this ascension ends at N TE)" before it, and "Back from your time off: prestige at … to build again" during it. Going to the home farm is a prestige.

While it is worked out, the card says "Working out your shifts…", and after 20 seconds it adds "(can take a few minutes)". During a search it says "Your shifts are worked out once the search running now ends." A failure says "Could not work out your shifts:" with the reason, and "(trying once more in a minute)" when it will retry once. Until the simulation is in (or if it fails), Next step comes from the plan's events instead, for example "Shift to Humility today at 4:00 PM (in 1 h 20 m), then Kindness tomorrow at 9:15 AM". When those times are exact (a Fast, Exact or Custom result), **Add to calendar** sits beside it.

The result is kept in this browser (`aap-follow-sim`), per account, save, route and Setup, so it is used at once next time. Since Release 7 it also carries the version of the code that worked it out: after an update that changes that code, it is simulated again.

### When starting fresh would be sooner

If Right now follows a build-up that it has to follow (an unfinished build, or Setup's First ascension set to Continue my build-up), it also prices a fresh start for the same route. When starting fresh would end the ascension more than an hour sooner, a line says so: "Starting fresh would end this ascension 6d 12h sooner: Nov 25 at 1:00 AM vs Dec 1 at 1:00 PM." with a **Switch to Soonest** button. The fresh start is priced a little after the build-up, so the line can appear a few minutes later.

- **Switch to Soonest** follows the Soonest first ascension for this ascension only. The line becomes "Following Soonest for this ascension. Setup is unchanged." with **Undo**. It is kept in this browser for the account and the ascension, and never changes Setup.
- No line shows under Setup's Prestige now, when you pick Finish without buying, when the route has exact legs, or when the difference is an hour or less.
- The instant answer card does not show this line yet.

### Keep building or Finish without buying

When your save's build isn't finished (habs not all Chicken Universe, or the farm can't ship what it lays), the ascension you are in is simulated as a build-up. Since Release 7, if building on buys something but ends the ascension later than just laying with what you have, the top of Next step asks:

"Keep building ends this ascension later. Pick one:" with **Finish without buying (ends …)** and **Keep building (buys N things, ends …)**.

- It starts on the sooner one, Finish without buying, unless Setup's First ascension is Continue my build-up.
- What is under it (Next step, Next shifts, the Build-up tracker) follows your pick. With Finish without buying, the tracker says there is nothing to buy until your next prestige.
- Your pick is kept in this browser for the ascension you are in, per account. It never changes your Setup.
- When building on is sooner, or both end at the same time, or building on would buy nothing, there is no choice: the sooner one is followed (a tie goes to Finish without buying).

Under Next step, **Next shifts** is a short list that is always shown: the next 3 to 5 shifts in time order, with the prestiges in between, ending at a prestige or the goal. The ascension you are in comes from the simulation, to the minute. Later ascensions come from the instant answer, to the hour.

When the instant answer's estimate has a prestige that would fall in your time off or on a no-prestige day, it never shows a plain time. An amber line says so instead, for example "That prestige falls in your time off Oct 29–30: Fast prices it." The instant answer doesn't price time off.

### The events table

What, When, How far, and an **Add** button.

- Each row has the date, the time and how far away it is ("today, in 1 h 20 m", "in 2 days"). The next event is highlighted.
- The last one that passed stays, greyed, marked "passed". A passed prestige says when the plan had you prestige and asks you to load a newer save.
- A step whose time has passed but your save doesn't show done stays in amber: "Not done yet: shift to Curiosity (due 8:03 PM)".
- The table shows what is ahead up to the next prestige (at most 6 events), then every later ascension's prestige ("A2 ends · Prestige at 247 TE"), then the goal. For a date, the goal row also shows the time to spare. A prestige that waits says so: "Waits for your hours: prestige …" or "Waits past your no-prestige days: prestige …".
- On the instant answer's estimate, a prestige that runs into time off or falls on a no-prestige day is marked in amber, for example "Runs into your time off Oct 29–30: the ascension ends when it starts (going to your home farm is a prestige). Fast prices it."
- Time off on a plan that prices it shows as its own rows: "Time off starts: to your home farm at N TE" and "Back from time off: prestige, build toward N TE again".
- When the plan is the instant answer's, the times are rounded to the hour ("at around 3:00 PM"), there are no Add buttons, and a line under the table says "From the instant answer, rounded to the hour. For exact times on your account, use a run from Try next below."
- On a phone, When and How far sit under each event's name, with the Add button, so the name keeps the full width.

Two shifts in the same minute show as one row. The usual case is Joo's H1 step: "Shift to Humility (Joo's H1 step: artifact swap), then straight to Kindness". The plan shifts to Humility only to swap to the delivery set, then shifts on to Kindness at once. Both shifts still count in the shift total below.

### The full timeline

**Full timeline (every ascension, each egg's first and last shift)** is folded under the table.

- **With exact times** (a Fast, Exact or Custom result), it is the route timeline described on [[Instant answer]].
- **With the instant answer's times**, it lists every ascension, A1 to the last. Each line says when its prestige happens (marked "waits for your hours" or "waits past your no-prestige days", with "ready …"), when its stop TE is reached, and its shifts.
- **The build-up line.** Each fresh ascension gets one line, for example "You do the build-up for 2 sales, then start producing at 3.574q/hr". Without a known rate it gives only the sales. An ascension that carries on your farm gets no line.
- Each shift list ends "worked out on your save, to the minute" (the ascension you are in, once simulated) or "from the instant answer, to the hour" (the rest).
- A note says the instant answer's shifts start at each ascension's swap to Humility (H1), so the first hours' shifts of a fresh ascension are not listed.
- **Time off.** When the simulation of the ascension you are in meets time off, its line says "Your time off starts …: this ascension ends there at N TE (going to your home farm is a prestige), and is built again from …". A later ascension that runs into time off is marked in amber: "it ends when the time off starts … and is built again after it. The instant answer doesn't price time off: Fast prices it."

### Building or Producing

The badge says where you are in the current ascension:

- **Building** before Joo's H1 step (the shift to Humility and straight on to Kindness, when the artifacts are swapped).
- **Producing** after it.

Since Release 7 it goes first by what your save wears: the delivery set means Producing, the earnings set means Building, whatever the plan says. Only when you wear a mix (or the two sets are the same) does the plan decide, and only when the plan has you on the egg your save is on. Otherwise there is no badge.

Under the badge is your laying rate per hour. When you wear the set for that phase, it is your save's own rate, and it names the set: "2.179q/hr with your earnings set" while building, "… with your delivery set" while producing. The delivery set roughly doubles the rate, so the figure changes at the swap to Humility. Otherwise it is the plan's top rate for this ascension ("· projected"), when the plan agrees with your save. The badge only shows on a virtue farm.

### Hours ahead or behind

Right now's chip and the pill on each saved run and saved answer (under Your runs) use the same words, so they never disagree.

**How it is worked out.** Your progress is the TE on each egg (pending TE counted), plus how far the egg you are laying has got to its next TE. The planner finds when the plan reaches that progress and compares it with your save's time. The plan's line goes shift by shift when the plan kept each shift's TE. Otherwise it goes ascension by ascension, which is rougher.

**What it says:**

- **On schedule (within an hour)**, or **5 hours ahead** / **5 hours behind**. From 48 hours on it counts in days ("3 days behind").
- **, as of 3:42 PM**: the time of your save (with the date, such as "as of Oct 20 at 3:42 PM", when it isn't today).
- **(estimate)** after the words when the plan is the instant answer's, not priced on the full simulator.
- **Made from your latest save** when the plan came from the save you have loaded (within 10 minutes), so there is nothing to compare yet.
- **Your loaded save is older than this plan**: load your latest save to compare.
- **Done: you reached 490** (or your target) when the save is already there.
- **Can't tell: saved without its timeline**, or **Can't tell: saved without each egg's TE**, for plans kept without them.

Tap the pill for one line of detail, for example "Plan expected 245.3 TE by 3:42 PM; you had 244.1. Plan: ascension 3 of 5 by now · you: stop 2 of 5 reached." An ascension-by-ascension comparison adds "Rough: compared ascension by ascension." Every detail line ends: "A plan is a forecast: an hour or two either way is normal. Most accurate right after a shift."

A saved run or answer that isn't the route you follow for its goal shows its pill greyed, marked "not the route you follow". The pills on saved runs and answers are worked out only while that part of the list is open.

### No Run Fast button on the card

Since Release 6 the card has no Run Fast button of its own: **Try next** (below) has the runs. The only Run Fast on the card is the one beside "hours behind". (Until Release 6 the card had **Recalculate**, which ran Check exactly.)

### Following a route

Unless you follow a route of your own, Right now follows the planner's pick for each goal (see above). **Follow this route** is on:

- the instant answer's green card and each of its rows (one per number of ascensions). With **Prefer fewer ascensions** on, the green card's button follows the route the card leads with; the setting alone never changes Right now;
- the results of a Fast, Exact or Custom search;
- saved answers and saved runs ("Saved on this computer");
- your runs on the Leaderboard, and every run on the [[Leaderboard]].

The button turns into **Following ✓** on the route you follow. A Leaderboard run follows under its own goal: an Egg Day run under Egg Day, another date under that date, a Fastest to N TE run under its own target. Stops you have already passed are dropped.

You can also type one: under the route line, **Follow another route** takes stops split by spaces, commas or arrows ("197 222 247 490"). Each stop must be above the one before, 490 at most, and Fastest to N TE must end on N. Stops at or below your TE now are dropped.

While you follow a route, the card names where it came from: **Following your pick** after a press, or **From the instant answer** / **From your Fast run** (Exact, Custom) when it became the route you follow by itself (see "The first answer for Target TE and Egg Day 2027" below). The events, Next step, timeline and calendar text follow that route. Its times come from what is already saved, in this order:

1. This save's own instant answer or Fast, Exact or Custom result, when the route you follow is that route: you keep its timeline (rounded to the hour for the instant answer, exact for a search). A run of yours on the Leaderboard counts here too (see "A run sent from another browser" below).
2. An older save's Fast, Exact or Custom result for the same route. The card then says "priced on your save of …, may have drifted".
3. Prices kept by the retired Check exactly on this account's saves, and then its history: a finish date only, "checked …: lands …, no timeline kept".
4. Otherwise the route is priced on the instant answer's data in the background, the same way the instant answer prices its own routes, with your Awake hours and No prestige days. Next step says "Working out your route's times from the instant answer's data…" and then shows the steps "estimated from the instant answer's data (times rounded to the hour)". When the ascension you are in has been simulated, the line says so: "the ascension you are in simulated on your save, the rest estimated from the instant answer's data".

**When the instant answer's pricing is missing.** Step 4 needs the instant answer's pricing for your save and Setup. Until Release 6 that existed only once the goal's screen had worked the instant answer out, so after a Setup change, or in a fresh browser, the route said it was not priced. Now My runs works that pricing out itself when it is missing: "Working out the instant answer for your setup…", or during a search "The instant answer for your setup is worked out once the search running now ends." It finds no routes, it only prices, and the newest Setup wins. The pricing is kept in this browser (`aap-follow-pricing`), per account, save, Setup and target, so a reload reads it at once.

If it fails, the card says "No timeline for your route yet: the instant answer for your setup couldn't be worked out here (…)." with a button, **Open By Egg Day once so the instant answer can price it ›** (or the Fastest screen). The same button shows when there is nothing to estimate from at all. For a route past what the instant answer covers, or one it can't price, the card says so and points to a run from Try next. Even then, the ascension you are in is still simulated, so Next step and Next shifts still show.

On a date it marks a route that misses it ("after Egg Day starts", or "after your date").

**Stop following.** The only way back to the planner's pick is the quiet line **Stop following: use the planner's route**, under Earlier versions. (Until Release 6 the follow line also had **Price it ›**, **Simulate it ›** and **Use the checked route ›**.)

**Re-plan from this save.** Since Release 7, Right now also checks whether your save still matches the route you follow, with 2 hours of grace. It doesn't when:

- your save is on an egg the route doesn't have you on at that time;
- the route has a shift or prestige more than 2 hours before your save's time that your save doesn't show;
- the route was set with other Awake hours than yours now;
- the route starts with a build-up that buys nothing.

Then it says why, for example "Your save doesn't match the route you follow: it's on Curiosity, but the route expects Kindness. The answer for this save finishes Dec 12 at 9:25 AM.", with **Re-plan from this save** and **Keep mine**. Re-plan follows the answer for this save (the instant answer, or a Fast, Exact or Custom result of this save), and a line then says "Now following the answer for this save". Nothing changes until you press. The [[Build-up tracker]] has its own Re-plan button for its list.

If a newer search result for the goal is better than the route you follow, Right now never swaps it in. It asks: "This is a better route than the one you're following (this one: …; yours: …). Do you want to follow it?", with **Follow it** and **Keep mine**. When the route you follow is the instant answer's estimate, a Fast, Exact or Custom result asks without comparing, because the two weren't priced the same way. An instant answer never asks about a route that a search priced. **Keep mine** hides the question for that result, in this browser.

### A run sent from another browser

Until Release 6, a route you followed from your own Fast, Exact or Custom run showed only the instant estimate (no exact times, no Add buttons) when that run had been sent from another browser, such as a private window.

Now, if the run is on the Leaderboard under your account and its CSV is on the planner's server, the page reads that CSV once per page load, by the run's own id (never your player ID), and prices the route from it like a kept result. The pill says "from your Fast run (sent from another browser), on your account", with exact times and Add to calendar. A run from the save you have loaded (within 10 minutes) counts as this save's. One from an older save counts as an older save's ("priced on your save of …, may have drifted").

If the CSV can't be fetched or read, the route stays on the estimate. A run sent without its CSV has nothing to read, so it stays on the estimate too. This only works on a copy of the site with the planner's server behind it.

### Follow this route, saved online

On a copy of the site with the planner's server behind it, the route you follow is also saved online, so another device shows the same route when you load the same account there.

- **When it is saved.** When you press **Follow this route**, **Follow it** or **Restore**, and once for the first answer of Target TE and Egg Day 2027 (below). One more case: when a page loads, a route you follow in this browser that is newer than the one saved online for that goal is saved too, once, so the newest route you followed wins on every device. Nothing else saves it.
- **Loading an account** reads the saved routes once. For each goal, the newer of the saved route and this browser's route is followed (by when Follow was pressed). If the saved routes can't be read, Right now says in amber "Couldn't read your routes saved online right now. Following still works in this browser." with **Retry ›**.
- **Set elsewhere.** A route that was set with other Awake hours or another simulator version says so in one quiet line, for example "This route was set with different awake hours."
- **Not saved online yet.** If a press couldn't be saved (offline, say), it is saved once on the next load, unless something newer is saved online for that goal by then. While it still isn't saved, Right now says "Not saved online yet: your other devices don't see this route." with **Save it online ›**. A save that fails says why, for example "Couldn't save the route online right now; it is still followed in this browser." or "Too many changes this hour. Try again later."
- **Earlier versions.** Under the route you follow, a folded **Earlier versions** lists the last 5 versions saved for that goal, newest first: each with its route, its finish (or TE and time to spare), where it came from (instant answer, Fast run, Exact run, Custom run, or picked by hand) and when it was set. The one you follow says **Following**; the others have **Restore**, which follows that version again and saves it as the newest. It only shows on a copy of the site with the planner's server, and is read only when you open it.
- **Limits.** At most 30 changes an hour and 8 goals per account, and 4 KB a route.
- **No delete.** **Stop following** only changes this browser. The saved route stays online, and another device keeps following it. This browser remembers that you went back, so the saved route doesn't return here on the next load.

Anyone who knows your player ID can work out the same key and see or change the route you follow. What is stored, and for how long, is on [[Privacy and security]].

### The first answer for Target TE and Egg Day 2027

For **Target TE** and **Egg Day 2027** only, when you follow nothing for that goal, the first answer you get becomes the route you follow and is saved online once, the same way as a press. That is the instant answer as its box shows it (with Prefer fewer ascensions honoured), or a Fast, Exact or Custom result that takes over Right now, whichever comes first. It happens only after your saved routes were read on this load, so a route you follow on another device is never replaced, and not for a goal you stopped following in this browser. After that, a better answer only asks (**Follow it** or **Keep mine**).

Every other goal (another date, a Fastest to N TE target of your own) is followed and saved when you press **Follow this route**.

The route you follow is also kept in this browser, per account and per goal, filed under a scrambled form of your account, never the player ID. Another account loaded here has its own. In a private window it holds for that visit only.

### Not on virtue yet

When your save has no virtue farm yet, there is nothing to do on a farm, so the card shows no Next step, events or calendar. It says **Not on virtue yet** and leads with **When should I start? ›**, which opens Science › When should I start? for this save (on the plan's route when there is one). It prices a route from every hour of the next week. The button opens the Science tab for this visit even when that tab is turned off in Setup.

Above the button, each goal's saved plan gives one line, for example "If you start Oct 30 at 6:00 PM: 490 on Nov 20 at 3:00 AM (Target TE, Fast run)", or "Egg Day 2027: no start time is priced yet". The route line reads "If you start then: Following …". With nothing priced at all, it says so.

### Calendar reminders

Each upcoming shift and prestige has **Add**, and **Add all n upcoming to calendar** adds them together. Each opens two choices:

- **Download .ics (Apple, Outlook).** A calendar file. Google Calendar can import it too (Settings › Import).
- **Add to Google Calendar**, for a single event: it opens Google Calendar's own "new event" page, filled in.

Calendar buttons show only when the plan's times are exact (a Fast, Exact or Custom result), never on the instant answer's rounded ones.

Each event has a **10-minute alert** in the .ics. Google's page has no alert setting, so your calendar's default applies there. The event says "from your save of …" and when the plan was calculated, and to add it again after a new run if the plan changes. The same event added twice keeps the same id, so a calendar that honours that updates it instead of doubling it.

The events are built in your browser and nothing is sent by the planner. The .ics is a download. The Google link puts the event's title and words in the address of Google's page, so Google sees them when you open it. Anything shaped like a player ID is taken out of the words first.

## Your eggs and gear

**Gear · from your save** has three rows, each with four artifact icons and a short line. Each unfolds into every artifact and its stones.

- **Equipped now**: what the save has on. The row says which set that is: "Equipped now = your earnings set", "= your delivery set", "= your earnings and delivery set" (when they are the same), or "= a mix". Two sets count as the same when they hold the same artifacts with the same stones, in any slot order.
- **Earnings set**: the set from your inventory with the most Clothed TE, and how many Clothed TE more than you have equipped.
- **Production set** (the delivery set): the set that ships the most eggs. The plan swaps to it at its H1 step.

The two sets are worked out from your save the same way the instant answer works them out. If the maxed-gear what-if was worked out for this save and kept with the instant answer, a line says what a perfect set would give, for example "With a perfect set you'd reach 490 TE about 3.2 days sooner (an estimate from the instant answer)".

### Missing for a perfect set

Folded under the three gear rows, **Missing for a perfect set** compares your save's virtue gear with a perfect set, slot by slot. The fold itself shows a one-line count, so on a phone you needn't open it, for example "3 of 8 artifacts are not T4 Legendary; 5 stones are below tier 4; 2 stone slots are empty."

- **What "perfect" means:** the gear the maxed instant answer assumes. Every artifact at the best its family comes in (T4 Legendary), with every stone slot filled at tier 4.
- **What it compares:** only rarity, tier and stones. It doesn't judge which artifacts or which stone types suit each set.
- **Which sets:** your earnings set, your delivery set, and what is equipped now. A set that is the same as another (same artifacts and stones) says so and isn't counted twice. Equipped now is counted only when it is a mix of the two sets (or the only set the save has).
- **Opened**, each set lists three groups: **Artifacts to upgrade** ("Slot 2: T3 Epic Gusset vs T4 Legendary"; an empty slot counts), **Missing stones** (empty slots, including the slot a Legendary would add), and **Stones below tier 4**.
- With nothing missing it says "Already perfect: every artifact T4 Legendary, every stone slot filled at tier 4."

It reads only the loaded save. Nothing is priced.

### Your eggs

**Your eggs · from your save** shows each virtue egg's TE and a bar to its next TE. Only the egg being laid gets a time: "next TE in 9 h at your save's rate". The others say "after a shift", because moving to another egg starts the farm again from one chicken.

Then six facts: **Shifts done**, **Next shift cost** (in soul eggs), **All planned shifts**, **Silos**, **Habs** (how full) and **Clothed TE** (with your earnings set, and what is equipped).

**Silos** estimates your silos up to now, not just their size. The value is "about 14 h left" (or "under a minute left"), with a note such as "of 1d 2h · estimated from your save of Oct 25 at 10:09 AM". Once they have run out it says "empty", with "since …" and the same note. The silos count as full at the farm's last step in your save and run down one second per second after that. Nothing else is simulated, and there is no hab fill. With no virtue farm in the save it says "—" and "no virtue farm in this save".

### The planned-shift total

**All planned shifts** counts the plan's shifts after your save's time and prices them "at today's soul eggs". The formula, for shift number N (the first shift ever is N = 1) with SE soul eggs:

- basis = SE × (0.02 × ((N − 1) / 120)³ + 0.0001)
- cost = 10¹¹ + 0.6 × basis + (0.4 × basis)^0.9

The next shift is N = shifts done + 1. The total pays each planned shift out of today's soul eggs, earning none on the way. The formula comes from the community and reproduces a shift-cost report from Discord. It is an estimate: you will have more soul eggs by the later shifts, so they will cost more.

When the plan has only the instant answer's shifts, the total counts the shifts listed and says so: "the shifts listed, without each new ascension's first hours". Without any shifts kept it says "Can't tell".

## The saved-answer tile

One tile, for the goal picked on Right now's switch (Target TE, Egg Day with the year, or another date). Picking another goal on the switch changes the tile. (Until Release 6 there were two tiles, Fastest and Egg Day, side by side.) It shows the best answer already worked out for your save: the date (or the TE and time to spare), the number of ascensions, the route, when it was calculated, from which save, and how it was priced: instant answer, Fast, Exact or Custom. Older answers may also show "simulator check" (the retired Check exactly) or "Exact (wider)" (the retired Very high level).

The answers come from the instant answer and search results kept for your saves, older answers checked by the retired Check exactly, your runs on the Leaderboard, and By Egg Day answers saved here. Which one leads:

1. An answer from the save you loaded (or one up to 2 hours older, or newer) before any other.
2. One priced with your Awake hours and Time off as they are now, even if another finishes sooner.
3. Searched (or checked, for older answers) before the instant answer alone.
4. The best for the goal: the soonest finish, or the most TE and then the most time to spare.

A better answer priced with other Awake hours shows as a second line, for example "With any hour (before your awake hours changed): 7 ascensions, 490 TE on Sep 17, 2028". An answer from an older save says **Older save than the one you loaded** with **Work it out again ›**. A Leaderboard run sent from another browser says so.

Under it, the tile says where you stand on the Leaderboard for that goal (for example "3rd of 12 named players", or "would be" for a run not sent), and **See the routes ›** takes you to Your runs.

### How sure

Each tile has **How sure: High**, **Medium** or **Low**, with one reason. It is never a percentage, because a real probability needs data that is still being collected. The first rule that matches wins.

**Low** when:

- it was priced by an older simulator;
- it was priced before your Awake hours changed ("priced for your earlier awake hours");
- it was worked out by an older version of this page and not yet redone;
- your newer save is off the planned route ("needs a new search");
- for Egg Day, it has under 2 hours to spare;
- the save or the answer is more than 7 days old (since Release 10; it was 14), unless a newer save is on the planned route, which confirms it ("your newer save is on the planned route", Medium) and so rarely needs a new search;
- your TE has moved since (your save's TE is not the one the answer started from).

**High** when:

- it is a Custom run that finished ("Custom checked every route in its boxes"), or a finished Custom run agrees;
- for Egg Day: the full simulator confirms the instant answer's TE, with at least 6 hours to spare, and the next-best route more than 2.4 hours behind (or making less TE);
- for Egg Day: a Fast or stronger search agrees on the TE;
- for Fastest: an Exact or stronger search agrees (finishing within an hour of it), and the next route is more than 24 hours behind.

**Medium** for everything else. In particular:

- The instant answer alone is Medium at best, on both goals. In one case the instant answer said 248 and the full simulator put that route at 247. The tile then offers **Run Fast ›** (on Fastest, "a short search usually finds a sooner route").
- Fastest with an Exact or stronger search, but the next route within 24 hours, or not known.
- Egg Day where an older simulator check moved the instant answer's TE, has under 6 hours to spare, or the next route is within 2.4 hours.

A search "agrees" when it ran on the same save (within 10 minutes) and reached the same TE by the date, or for Fastest a finish within an hour. When the next route is under 0.05 hours behind, the reason says "another route ties it", or "ties it exactly" with its route when the finish, TE and spare are the same.

## Try next

Up to four buttons, each opening its screen set up. You press Run there.

- **Egg Day, Fast**, when Egg Day has no search behind it yet.
- **Exact on my 490 route**, when Target TE has no Exact or stronger search yet.
- **Custom (around n ascensions)**, when Target TE has no Custom run yet. You set the boxes on the screen.

(The Check exactly (Egg Day) and Check exactly (490) buttons went with Check exactly in Release 6.)

Under them, one line can say when one more TE would come, for example "One more TE by Egg Day 2027 (249, on Kindness) would come Jul 15, 2027 at 3:10 AM, after Egg Day starts, so it isn't counted." It uses only the egg being laid at the end of the route. Another egg would need a shift first.

## Your routes at a glance

A folded heat map between Try next and Your runs (open on a wide screen, closed on a phone). It counts your routes into cells, one goal at a time, so you can see where your runs fall. (Until Release 6 it was a chart of points.)

- **Where the routes come from:** what My runs already holds. Your runs on the Leaderboard (sent from this browser, and the "maybe you" ones), plus the saved runs and By Egg Day answers on this computer. It doesn't read the CSVs, fetch anything new, or price anything.
- **Goal:** a menu of the goals that have routes, with their counts. It opens on the goal with the most routes. Goals are never mixed.
- **Across:** the number of ascensions, one column for each count your routes have, fewest first. Past 12 columns, the longest counts share the last one ("12+").
- **Up:** for Fastest to N TE, the finish date; for a date, the TE reached. The rows are bins over your routes' range, lowest at the bottom, at most 10 rows.
- **Colour** is how many routes a cell holds, one blue from light to dark. The legend runs from "fewer routes" to "more routes" and gives the most in one cell. The goal's best route is starred and outlined, and the legend names it once: "★ Best route".
- **Levels:** chips in the legend (Instant answer, Fast, Exact, Exact (wider) for older runs, Custom, Level not recorded) switch which levels' routes are counted. Each shows its count.
- **Pointing at a cell, tapping it or tabbing to it** fills a line under the map: how many routes it holds, where it is, and its best route with its details. A tap keeps the line until you tap again or press ×.
- A sentence above the map says what it shows, and **The same routes as a list** gives the same data as a table: Route, Ascensions, Days (or TE and Spare), Finish, Level and From.

Notes under the map say what was left out: runs saved here have no finish date, so they drop out of a Fastest goal's map, and By Egg Day runs that miss their date aren't shown.

## Your runs

One section with three buttons:

- **Latest Target TE run** (your target's name): your newest Fastest search.
- **Latest Egg Day run** (or **Latest By Egg Day run** for another date).
- **All my runs (n)**: your runs on the Leaderboard, Saved on this computer (or "this phone"), and Not sent yet.

It opens on the latest Fastest run; with none, the latest By Egg Day run; with neither, All my runs. Once you pick one it stays. **Dig deeper into your plan ›** and a tile's **See the routes ›** land here.

Each run is compared with your instant answer: the one for your save on the day of the run.

### Latest

The latest run shows:

- the routes of your newest search, each with an arrow that opens its timeline (see [[Instant answer]]);
- for Fastest (Fast, Exact or Custom), its other options and charts;
- for By Egg Day, its best route for each number of ascensions and its top 50 routes, and the top routes so far while it runs.

A route whose times weren't kept has **Work them out**: one route on one worker, about half a minute, with Cancel.

The latest run is per account. It only shows a run made for the account you have loaded. Switch accounts and that account's own run shows, or none; switch back and yours returns.

### All my runs

- **Your runs on the Leaderboard.** Every run of yours on the [[Leaderboard]], of every kind and target. The Leaderboard's "Show runs from older simulators" switch doesn't apply here: My runs always lists them all.
- **Saved on this computer.** The saved runs from Fastest and the saved answers from By Egg Day. **Open** puts one back on its screen. Each has an hours ahead or behind pill (see "Hours ahead or behind" above).
- **Not sent yet.** Finished results this browser kept because they never reached the Leaderboard, each with **Send it now**.

Each part is open when it has something in it and folded when it is empty.

A run's details (here and on the [[Leaderboard]]) include **What was searched**: the boxes and the range of ascensions the run looked at, as it sent them (a box like `195-197:2` reads "195-197 (every 2)"). Runs sent before release 4 say "not recorded (older run)". The same words are in the run's CSV as `# searched:` and `# ascensions:` lines.

Under the list, folded, is **Next steps**. It lists only what changes what to do, each with one button:

- a Fast, Exact or Custom result of this save that beats the route you follow by about a day or more (**Show me**);
- a prestige of the route you follow that lands in your time off or on a no-prestige day (**Run Fast**);
- a save more than about 3 days old (**Load a fresh one**);
- results not sent yet (**Show me**).

It opens by itself when results are waiting to be sent or a result beats your route. (The six summary cards that used to sit beside it went in Release 6.)

At the top of Your runs, **Share my instant answer with my runs** is a consent of its own (only on a copy of the site with a leaderboard), because the Leaderboard is public: each run you send then carries your instant answer for it (the route, the finish date, the TE and when it was worked out), so others can see how much a search gained. Never your player ID, never your save. **Yes to all** in Help improve the planner turns it on too.

### Filter and sort

From 4 runs on, Your runs on the Leaderboard has a bar of chip buttons, folded under **Filter and sort** (closed on a phone). They change this list only, not Right now. A chip only shows for a value your runs have, and a group only when it has two values or more. Within a group the chips are "or"; across groups, "and".

- **Goal:** Target TE, Other targets, Egg Day (with the year), Other dates.
- **Ascensions:** the route's length.
- **Level:** Instant answer, Fast, Exact, Custom, or Not recorded (older rows).
- **Hours:** My awake hours (runs planned around Awake hours) or Any time.
- **Sent:** Today, 1–6 days ago, 1–4 weeks ago, Older.
- **Sort:** Best first, Newest, Fastest finish, Most TE, Fewest ascensions.
- **Stops:** type numbers such as `200 250`. Only routes that stop at every number you typed are shown.

The count of runs shown and **Clear filters** stay outside the fold. Your picks are remembered per account in this browser, filed under a scrambled form of the account. If nothing matches, the list says "No runs match:" with **Clear filters**.

"Best first" keeps each kind together: Egg Day first, then other dates (soonest first), then Fastest to N TE by target. For a date, best means the highest TE, then the most time to spare. For Fastest to N TE, best means the earliest finish. A result sent more than once shows once, tagged "sent ×n".

## Which runs count as yours

A run counts as yours in one of two ways.

**Proved yours.** The run was sent from this browser with the private code it keeps for your account (see "The owner code" on [[Leaderboard]]). These show with no tag.

**Looks like yours.** The run is tagged **maybe you** when all of these hold:

- **Timezone and gear.** The planner compares the run's timezone and best artifact in each family with your account's: the save you loaded now, the combinations this browser has seen for the account before (up to 12, so a run sent before you changed gear or timezone still matches), and those of your proved runs.
- **A name, if it came from another browser.** A run that carries a different code was sent from another browser or site. It counts only if it was sent under a name this account uses. Those names are: the name saved with this account in the planner's player ID box, your in-game name (when the loaded save is this account's), your **Credit me as** name, and the names on your proved runs. Letter case doesn't matter. An anonymous run from another browser stays out, because nothing ties it to you.
- **One difference is allowed under your name.** A run sent under one of your names may differ by one step: another timezone with the same gear, or one gear item changed with the same timezone. A run without one of your names needs an exact match, because many maxed players look alike.
- **Not from a higher TE.** It must not start from a TE above your save's. A save is never at a higher TE earlier, so such a run can't be yours.

Without a loaded save, only proved runs are listed. The remembered combinations are kept in this browser, filed under a scrambled form of your account, and never sent.

To have runs from your other computer or browser show here, set the same **Credit me as** name in both. Since Release 6 your Credit me as choice is one setting, saved online with your sharing choices, so a new browser or a private window starts with the same name (see [[Privacy and security]]).

A "maybe you" run may be someone else's. The cards show it, labelled, but Next steps never raises a step because of one.

## "A run of yours isn't here?"

Under the list there is a folded box, **A run of yours isn't here?** Type the run's id. The first 8 characters are enough, and you need at least 6. The id is in the run's CSV link on the Leaderboard.

It then says in plain words why the run is or isn't listed:

- It is listed: this browser sent it.
- It is listed as "maybe you": its timezone and gear match.
- It was sent from another browser or site under a name this account doesn't use here. Set the same Credit me as name in both browsers.
- It was sent with another timezone, or its gear differs from your save's (it names what differs). Under your name, one difference is allowed.
- It starts from a TE above your save's. If the other browser had a newer save, load a fresh one.
- No run on the public Leaderboard has that id. A hidden run is only listed for the browser that sent it.
- This browser has never sent a run for this account, so nothing can be proved yours.

The usual reason a run is missing: owner codes are per browser and per site. The planner and its beta each keep their own. The check fetches nothing new. It reads the rows the page already has.

## Hidden runs

Every run of yours on the Leaderboard has **Hide from the public** in its details, here and on the Leaderboard.

- A hidden run stays in My runs, muted and tagged **hidden**. Open it to see **Show again**.
- The **Who sees your runs** box has **Hide all my runs from the public** and **Show all again**, and lists your hidden runs, each with its own **Show again**.
- Only you and the planner's maintainer see a hidden run. Nothing is deleted.
- You can still download a hidden run's CSV from here. The browser fetches it with its code.

The Who sees your runs box only appears when this browser holds the code for the account. Without the code, nothing could prove the runs are yours, so they can't be hidden from here.

## What is public and what is only yours

- **Public:** your runs on the Leaderboard and their CSVs, while they are not hidden. Anyone can see those on the Leaderboard.
- **Saved online, readable by anyone who knows your player ID:** the route you follow for each goal and its last 5 versions (see "Follow this route, saved online" above), and your sharing choices and Setup (see [[Privacy and security]]).
- **Only on this browser:** everything else above Your runs (Right now, your eggs, the tile, Try next), the Build-up tracker's plan and ticks, your Keep building or Finish without buying pick, the simulation of the ascension you are in and the instant answer's pricing worked out here, Saved on this computer, Not sent yet, the latest run, the remembered gear and timezone combinations, and the "you" and "maybe you" tags. The page and the "isn't here?" check are worked out in your browser.
- **Only you and the maintainer:** hidden runs.

Your player ID is not sent to the Leaderboard. It only picks which of this browser's codes to ask with; it is scrambled on your computer and never sent. See [[Privacy and security]].

## See also

- [[Instant answer]], for the route timeline and what the shift codes mean
- [[By Egg Day|Highest TE by a date]]
- [[Fast and Exact|Search nearby]]
- [[Custom|Exhaustive]]
- [[Leaderboard]]
- [[Getting started]]
- [[Privacy and security]]
- [[Home]]

## Changes since Release 10.3 (live as of Release 11.1)

- **Humility stops** is a choice on this page, above the Build-up tracker (it moved here from Setup). The options are: **No ships** (no "send your ships" line in the tracker; your route does not change), **Ships, then shift** (adds a "send your ships" line at each Humility stop, and the route carries on as planned; your route does not change), **Wait for ships, then shift** (send your ships, then stay on Humility until they are back and your next Humility TE has come, whichever is later; every later date moves) and **Next TE, then leave** (your route stays on Humility until your next Humility TE, then carries on; every later date moves). While one of the last two is set, instant answers are off and the page works your route out exactly, which takes longer.
- **Next step** leads with a shift that is due ("Shift to ... now"). On a fresh start, Right now and My runs show "Prestige now" and follow your newest save, not the old run's shift times (Release 10.5 to 10.7).
- **A followed route** plans to finish your current ascension. A fresh start is offered only if it is over an hour sooner.
- After a newer save or an account switch, Right now shows "Working out your shifts" once, instead of keeping a plan from a half-loaded farm (Release 10.18).
- A run that finishes without being sent to the Leaderboard says so, with **Send it now** (Release 10.12).
