# Releases

What changed on the planner at <https://egg.williamstest.fyi/>, newest first, with the tab names as they were at the time.

Dates and times are Mountain time (MDT). Each dated heading is when the update went live on the site. The numbered releases are the bigger updates from Oct 15, 2026 on. Smaller updates before them are listed by date.

## Release 6

Tabs: Manual Planner, Auto Planner (Fastest to 490 TE, Highest TE by a date, Single run), My runs (once the account has something to show), and Leaderboard/Science if turned on.

> New: One Run button (Run Fast, Run Exact or Run Custom) with a tick to send the result to the Leaderboard; Prefer fewer is on by default, and your old pick is reset
>
> New: Your Setup and sharing choices are saved online, so other devices show them; No prestige days now sit beside Awake hours and Time off in Setup
>
> New: My runs shows your Next step and Next shifts from your live save, a timeline with a build-up line for each ascension, and a check for a newer save
>
> New: New instant answers (some numbers will move); the Silos tile estimates time left; Your routes at a glance is a heat map; the Help box has Yes to all
>
> New: Names: Fast, Exact and Custom are the only search strengths; Fastest to N TE; the Leaderboard; Awake hours and Time off

- One **Run** button (Run Fast, Run Exact or Run Custom) replaces the two buttons Find and Find and submit. Tick **Send the result to the Leaderboard when it finishes** to share. See [[Fast and Exact|Search nearby]].
- **Prefer fewer ascensions** now starts at "within 12 h" on Fastest to 490 TE and "same TE" on Highest TE by a date. Every earlier pick was reset once, Off included. See [[Instant answer]].
- **Saved online:** Setup (Awake hours, Time off, No prestige days, the target TE and the time zone) and your sharing choices, under a code made from your player ID, never the ID itself. There is no switch to turn it off. See [[Privacy and security]].
- **Follow this route, saved online:** the route you follow is saved online under a code made from your player ID, so another device shows it. The first answer for Fastest to 490 TE and Egg Day 2027 is followed on its own, unless you already follow one. A better result asks you to follow it or keep yours. **Earlier versions** keeps the last 5, and **Restore** brings one back. See [[My runs]] and [[Privacy and security]].
- **No prestige days:** searches and the instant answer keep prestiges off those days. The "Prestige by" line says it doesn't know them.
- **Awake hours, Time off and No prestige days** are defined side by side in Setup. "Let me pick my hours" is now **Awake hours**.
- **My runs, Right now:** **Next step** comes from a simulation of the ascension you are in, on your loaded save, and **Next shifts** lists the next 3 to 5 shifts. If your time off starts during that ascension, the ascension ends there (going to your home farm is a prestige), and Next step says so. See [[My runs]].
- **My runs, timeline:** a route you follow shows each ascension with its shifts and a build-up line ("You do the build-up for 2 sales, then start producing at …"). My runs works out the instant answer's times itself, so a fresh browser no longer needs the goal's screen opened first.
- **A route from your own run sent from another browser** gets exact times on My runs, when that run's CSV is on the planner's server.
- **Save check:** My runs asks the server whether a newer save exists and says "Load it", or says when the newest one was synced.
- **Silos tile:** it now estimates how long the silos last ("about 14 h left" or "empty since …").
- **Your routes at a glance** on My runs is now a heat map.
- **Help improve the planner:** Yes to all, a quiet Hide, and a shorter version on phones. "Credit me as" is now one setting for the box, Before you send and the send.
- **New instant answers:** they come from new files, and answers saved earlier are worked out again once, so some numbers will move.
- **Full CSVs:** Download CSV now has every route's per-ascension detail, kept on this computer's disk as the run goes. A send uploads the detail for the top 20,000 routes. The command line writes `run-full.csv.gz` with every route's detail. See [[Custom|Exhaustive]].
- **Type:** one set of five text sizes across the site (12, 14, 18, 24 and 32 px). Buttons are in sentence case, and capitals are kept for small labels (section labels, column heads, tabs and badges). Route chains and numbers use the page's own font with same-width figures, every table lines up its figures, and text fields are 16 px on phones, so iPhones no longer zoom in on them.
- **The update banner** lists up to 5 new notes, then "+N more".
- **Words:** Fast, Exact and Custom are the only search strengths. Nearby routes, Exhaustive and Check exactly are retired, Race to N is now Fastest to N TE, and the old short name for the Leaderboard is gone.

## Release 5: Oct 22, 2026, 6:30 pm

Status: live on the main site.

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), My runs, and Leaderboard/Science if turned on.

> New: Joo's latest planner (artifacts and stones per ascension, fewer empty shifts); hours ahead or behind on My runs; simulator labels on the Leaderboard; turn on Leaderboard and Science in Setup

- **Joo's latest planner.** The simulator behind the Auto Planner now runs Joo's newest Auto Planner code. Shifts that would buy nothing are dropped. When a build's first pass can't fill its habs, it takes more opening rounds at any TE (the old rule that only did this below TE 120 is gone). Finish times can change, most for builds that can't fill their habs early, so runs are now stamped with the new simulator.
- **Artifacts and stones per ascension.** Single run has an **Artifacts & Stones** section (Joo's editor): pick the earnings set, the delivery set and the stones to plan with instead of what your save holds, and change them for one ascension or for later ones too.
- **Hours ahead or behind.** My runs says how your latest save compares with your plan: "On schedule (within an hour)" or "5 hours behind, as of 3:42 pm", marked "(estimate)" for an unchecked instant answer, and rougher (ascension by ascension) when the plan didn't keep each shift's TE. It is on Right now and on every saved run and saved answer. See [[My runs]].
- **Simulator labels.** Each finish on the Leaderboard, and in Insights' runs table and top plans, carries a chip saying which simulator priced it ("sim: current", "older simulator", "sim: unknown (before Oct 13)"). **Show runs from older simulators** is on to start with; turn it off to see only runs from this simulator. See [[Leaderboard]].
- **One Search panel.** The release note names "one Search panel (Fast, Exact, Custom)": the searches under the instant answer became one card with three choices, Fast, Exact and Custom (Custom is the old Exhaustive). See [[Fast and Exact|Search nearby]] and [[Custom|Exhaustive]].
- **Leaderboard and Science are optional.** Both tabs are off until you tick them in Setup › How the site shows things. Links to them still open them for that visit. My runs always shows.
- **Help improve the planner.** A box under the tabs asks once in each browser whether to turn on the site's sharing choices for the account on screen, with a name or anonymous. Change or withdraw it in Setup. See [[Privacy and security]].
- **Wait for TE fixes.** On the Manual Planner, the TE count is held between 1 and 98 minus the egg's current TE, and a wait that would take over a year at the farm's current rate is refused. Bulk Wait for TE says why Apply is greyed out.

## Release 4: Oct 19, 2026, 6:37 pm

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **Prefer fewer ascensions.** A new setting on Fastest to 490 TE and Highest TE by a date. It puts the route with the fewest ascensions first, as long as it is within a margin of the best (a time on Fastest, a number of TE on Highest TE by a date). Presets, or a custom margin.
- **Try waiting before each prestige.** After Check exactly (now retired; the button now sits under a search's result), a button prices the route with a wait of 1 to 24 hours before each prestige, the old farm laying meanwhile. It suggests a wait only when it gains more than half an hour and being 2 hours off costs less than three times the gain. See [[Why stops are whole TE]].
- **A quick estimate for low-TE accounts.** When there is no instant answer for your save, a **Get a quick estimate** button starts a quick scan and a capped Nearby routes search (now a Fast search). On Highest TE by a date this fallback is held to about 15 minutes.
- **Big searches ask first.** Exhaustive (now Custom) asks you to confirm a box above 100,000 routes, and again above 500,000. Above 300,000 it shows a note with the estimated hours. The suggested box never builds more than 20,000 sets. The command line asks the same.
- **Faster Highest TE by a date searches.** Routes tried from the same start now share that ascension's build, so it is simulated once.
- **My runs chart.** "Your routes at a glance" shows your routes as points, one goal at a time. "Missing for a perfect set", under Gear, lists what each set still lacks.
- **Smaller changes.** A search that is stopping says why it takes a while (it finishes the routes already started, up to about a minute). My runs shows what each search looked at. Science has a new "When should I start?" tab for before your first ascension.

## Release 3: Oct 16, 2026, 3:26 pm

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **Switch between goals on My runs.** Race to 490 (now Fastest to 490 TE), Egg Day or By a date (now each other date by its own name). The page and its calendar events follow the goal you pick.
- **Follow any route you like.** Pick the route My runs follows, saved per account and goal. It is priced from saved exact results, or with a Price it button.
- **Building or Producing.** A badge on your egg's line says whether the farm is still building or already producing, with your rate. A card shows when you are not on a virtue farm, and a Recalculate button (now Run Fast) updates the page.
- **Hours fix.** With Awake hours on, Check exactly and Light (both since retired) also price each count's next-best route, and the exact winner leads.

## Release 2: Oct 16, 2026, 9:15 am

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **My runs "Right now".** Where you are now: the plan you follow, its next events with calendar reminders, your eggs, and tiles for your saved answers.
- **How sure.** Each saved answer says how sure it is, with what to try next.
- **Step by step.** Each ascension's timeline lists its shifts in order (C1, I1, K1, and so on), with start, length and TE, like Single run.
- **Fixes.** My runs reads every TE and egg from the save itself, also after an account switch. Simulate this plan says when it opens the instant answer's estimate.

## Release 1: Oct 15, 2026, 8:31 pm

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **New My runs tab.** Everything about your own account in one place, inside the Auto Planner row.
- **New names.** Compare is now **Leaderboard**. Your plan is now **Single run**.
- **Route timelines.** Arrows show when each stop and each egg shift happens.
- **Maxed-gear what-if.** "What if you had maxed gear?" under the instant answer's table of counts.
- **Light results can be shared** on the Leaderboard (Light has since been retired). Each row records the level that found it.
- **Remembered choices.** Your setup and the agreement to send are remembered per account in this browser.

## Oct 14, 2026, 10:52 pm

Tabs: Manual Planner, Auto Planner (Your plan, Fastest to 490 TE, Highest TE by a date), Compare, Science.

- Your name choice (Credit me as) is remembered.
- The running notice sits in the run bar.
- Other options and charts moved to Compare, Your latest run.
- Tags on the level buttons.

## Oct 14, 2026, 6:42 pm

Tabs: as above.

- **Hide from the public** on your own runs, and Show again.
- A new **About and privacy** page, linked from every screen.
- Light (since retired) prices the instant answer's routes at once, on your Awake hours.
- Awake hours no longer make the instant answer worse: prestiges wait for them instead of dropping routes.
- Search limits follow the instant answer unless you set them.

## Oct 14, 2026, 3:05 pm

Tabs: as above.

- Light says it is waiting for Check exactly (both since retired), then pricing your routes, with a button to search with Fast.
- Counts of ascensions that nearly tie are marked "about the same".

## Oct 14, 2026, 2:04 pm

Tabs: as above.

- The instant answer sits on top, with two tabs under it: Search nearby and Exhaustive (now one Search card: Fast, Exact and Custom).
- Each Stronger check level (now the Search card's choices) says what it is for.
- No more pointless 489 to 490 plans: the instant answer has no stops above TE 360.
- Tabs stay put.
- On the Leaderboard (then Compare), a look-alike row is shown as "maybe you", never more.

## See also

- [[Home]]
- [[Getting started]]
- [[My runs]]
- [[FAQ]]
