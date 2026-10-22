# Releases

What changed on the planner at <https://egg.williamstest.fyi/>, newest first, with the tab names as they were at the time.

Dates and times are Mountain time (MDT). Each dated heading is when the update went live on the site. The numbered releases are the bigger updates from 15 Oct 2026 on. Smaller updates before them are listed by date.

## Release 5

Status: live on egg-beta, coming to the main site.

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), My runs, and Leaderboard/Science if turned on.

> New: Joo's latest planner (artifacts and stones per ascension, fewer empty shifts); hours ahead or behind on My runs; simulator labels on the Leaderboard; turn on Leaderboard and Science in Setup

- **Joo's latest planner.** The simulator behind the Auto Planner now runs Joo's newest Auto Planner code. Shifts that would buy nothing are dropped. When a build's first pass can't fill its habs, it takes more opening rounds at any TE (the old rule that only did this below TE 120 is gone). Finish times can change, most for builds that can't fill their habs early, so runs are now stamped with the new simulator.
- **Artifacts and stones per ascension.** Single run has an **Artifacts & Stones** section (Joo's editor): pick the earnings set, the delivery set and the stones to plan with instead of what your save holds, and change them for one ascension or for later ones too.
- **Hours ahead or behind.** My runs says how your latest save compares with your plan: "On schedule (within an hour)" or "5 hours behind, as of 3:42 pm", marked "(estimate)" for an unchecked instant answer, and rougher (leg by leg) when the plan didn't keep each shift's TE. It is on Right now and on every saved run and saved answer. See [[My runs]].
- **Simulator labels.** Each finish on the Leaderboard, and in Insights' runs table and top plans, carries a chip saying which simulator priced it ("sim: current", "older simulator", "sim: unknown (before Oct 13)"). **Show runs from older simulators** is on to start with; turn it off to see only runs from this simulator. See [[Leaderboard]].
- **Leaderboard and Science are optional.** Both tabs are off until you tick them in Setup › How the site shows things. Links to them still open them for that visit. My runs always shows.
- **Help improve the planner.** A box under the tabs asks once in each browser whether to turn on the site's sharing choices for the account on screen, with a name or anonymous. Change or withdraw it in Setup. See [[Privacy and security]].
- **Wait for TE fixes.** On the Manual Planner, the TE count is held between 1 and 98 minus the egg's current TE, and a wait that would take over a year at the farm's current rate is refused. Bulk Wait for TE says why Apply is greyed out.

## Release 4: 19 Oct 2026, 6:37 pm

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **Prefer fewer ascensions.** A new setting on Fastest to 490 TE and Highest TE by a date. It puts the route with the fewest ascensions first, as long as it is within a margin of the best (a time on Fastest, a number of TE on By a date). Presets, or a custom margin.
- **Try waiting before each prestige.** After Check exactly, a button prices the route with a wait of 1 to 24 hours before each prestige, the old farm laying meanwhile. It suggests a wait only when it gains more than half an hour and being 2 hours off costs less than three times the gain. See [[Why stops are whole TE]].
- **A quick estimate for low-TE accounts.** When there is no instant answer for your save, a **Get a quick estimate** button starts a quick scan and a capped Nearby routes search. On By a date this fallback is held to about 15 minutes.
- **Big searches ask first.** Exhaustive asks you to confirm a box above 100,000 routes, and again above 500,000. Above 300,000 it shows a note with the estimated hours. The suggested box never builds more than 20,000 sets. The command line asks the same.
- **Faster By a date searches.** Routes tried from the same start now share that ascension's build, so it is simulated once.
- **My runs chart.** "Your routes at a glance" shows your routes as points, one goal at a time. "Missing for a perfect set", under Gear, lists what each set still lacks.
- **Smaller changes.** A search that is stopping says why it takes a while (it finishes the routes already started, up to about a minute). My runs shows what each search looked at. Science has a new "When should I start?" tab for before your first ascension.

## Release 3: 16 Oct 2026, 3:26 pm

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **Switch between goals on My runs.** Race to 490, Egg Day or By a date. The page and its calendar events follow the goal you pick.
- **Follow any route you like.** Pick the route My runs follows, saved per account and goal. It is priced from saved exact results, or with a Price it button.
- **Building or Producing.** A badge on your egg's line says whether the farm is still building or already producing, with your rate. A card shows when you are not on a virtue farm, and a Recalculate button updates the page.
- **Hours fix.** With your hours on, Check exactly and Light also price each count's next-best route, and the exact winner leads.

## Release 2: 16 Oct 2026, 9:15 am

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **My runs "Right now".** Where you are now: the plan you follow, its next events with calendar reminders, your eggs, and tiles for your saved answers.
- **How sure.** Each saved answer says how sure it is, with what to try next.
- **Step by step.** Each ascension's timeline lists its shifts in order (C1, I1, K1, and so on), with start, length and TE, like Single run.
- **Fixes.** My runs reads every TE and egg from the save itself, also after an account switch. Simulate this plan says when it opens the instant answer's estimate.

## Release 1: 15 Oct 2026, 8:31 pm

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **New My runs tab.** Everything about your own account in one place, inside the Auto Planner row.
- **New names.** Compare is now **Leaderboard**. Your plan is now **Single run**.
- **Route timelines.** Arrows show when each stop and each egg shift happens.
- **Maxed-gear what-if.** "What if you had maxed gear?" under the instant answer's table of counts.
- **Light results can be shared** on the Leaderboard. Each row records the level that found it.
- **Remembered choices.** Your setup and the agreement to send are remembered per account in this browser.

## 14 Oct 2026, 10:52 pm

Tabs: Manual Planner, Auto Planner (Your plan, Fastest to 490 TE, Highest TE by a date), Compare, Science.

- Your name choice (Credit me as) is remembered.
- The running notice sits in the run bar.
- Other options and charts moved to Compare, Your latest run.
- Tags on the level buttons.

## 14 Oct 2026, 6:42 pm

Tabs: as above.

- **Hide from the public** on your own runs, and Show again.
- A new **About and privacy** page, linked from every screen.
- Light prices the instant answer's routes at once, on your hours.
- Your hours no longer make the instant answer worse: prestiges wait for your hours instead of dropping routes.
- Search limits follow the instant answer unless you set them.

## 14 Oct 2026, 3:05 pm

Tabs: as above.

- Light says it is waiting for Check exactly, then pricing your routes, with a button to search with Fast.
- Counts of ascensions that nearly tie are marked "about the same".

## 14 Oct 2026, 2:04 pm

Tabs: as above.

- The instant answer sits on top, with two tabs under it: Search nearby and Exhaustive.
- Each Stronger check level says what it is for.
- No more pointless 489 to 490 plans: the instant answer has no stops above TE 360.
- Tabs stay put.
- On the board, a look-alike row is shown as "maybe you", never more.

## See also

- [[Home]]
- [[Getting started]]
- [[My runs]]
- [[FAQ]]
