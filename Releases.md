# Releases

What changed on the planner at <https://egg.williamstest.fyi/>, newest first, with the tab names as they were at the time.

Dates and times are Mountain time (MDT until Nov 1, 2026, MST after). Each dated heading is when the update went live on the site. The numbered releases are the bigger updates from Oct 15, 2026 on. Smaller updates before them are listed by date.

## Release 11.2: Dec 22, 2026

> Changed: Diagnostics are no longer sent

- **Diagnostics.** The planner no longer asks to send diagnostics with a run, and this site sends none, whatever you chose before. (The beta site still has the choice.) Ones already sent are kept until they expire (180 days).

## Release 11.1: Dec 22, 2026

> New: A small fix for loading another account while a run is going

- **Another account loaded mid-run.** A run keeps its own account: if you load another account while it runs, nothing of the run goes under the other account's name, its sharing choice or its code.

## Release 11: Dec 18, 2026, 5:02 PM

> New: Fewer check-ins in the Build-up tracker, "Next check-in" under Now, and a new Humility option, "Wait for ships, then shift"

- **Fewer check-ins.** Research buys close together are now one check-in, so there are fewer, with "Next check-in" under Now. See [[Build-up tracker]].
- **Humility stops.** The choice is on [[My runs]], above the Build-up tracker. The options are No ships, Ships, then shift, Wait for ships, then shift, and Next TE, then leave. The last two change your route, and every later date moves.
- Kept answers are worked out again once.

## Release 10.18: Dec 12, 2026, about 4:10 PM

> Fixed: the tracker and Right now could keep a plan from a half-loaded farm

- **After a newer save or switching accounts**, the tracker and Right now could keep a plan made from a half-loaded farm. Once after this update, Right now shows "Working out your shifts" for a while.

## Release 10.15: Dec 9, 2026

> New: The Build-up tracker times buying from a played-through run

- Research is a bit quicker, and habs, vehicles, train cars, silos and artifact swaps now count too.

## Release 10.14: Dec 7, 2026

> New: Instant answers match your gear the same way every time; tracker timing; choices saved on leave

- **Instant answers** match your gear the same way every time, and some gear sets get more accurate dates.
- **The Build-up tracker** allows a couple of seconds per research, warns 30 minutes before a sale ends, and folds missed check-ins into one "Due now" list.
- **Choices you change just before leaving the page** are now saved.

## Release 10.12: Dec 5, 2026

> New: Low-TE instant answers, tracker re-time, a line for a run that was not sent, and the calendar starts ticked

- **Instant answers** cover more gear at lower TE, including weaker earnings sets from TE 60.
- **The Build-up tracker** re-times the buys you have not made from each newer save, and lists the buys in each check-in in the game's research order.
- **A run that finishes without being sent to the Leaderboard** now says so, with Send it now.
- **Put my plan in my calendar** starts ticked in Setup. Nothing is shared and no link is made until you press Get link, and unticking it stops every link.

## Releases 10.5 to 10.7: Dec 4, 2026

> New: Next step leads with a shift that is due, and several plan fixes

- **Next step** leads with a shift that is due ("Shift to ... now"). The Build-up tracker no longer says you are behind on skipped optional buys or check-ins, and the first Curiosity stop keeps its Kindness time.
- **Right now and My runs** show "Prestige now" on a fresh start and follow your newest save, not the old run's shift times.
- **A followed route** plans to finish your current ascension. A fresh start is offered only if it is over an hour sooner.
- **Continue my build-up** no longer adds Kindness or Integrity shifts you have already done, and a Humility farm past the opening keeps the gear it wears.
- Odd lines like "73 billion days sooner" are gone, and the "best by Egg Day" box compares like with like.

## Release 10.3: Nov 26, 2026, 3:01 PM

> New: Two small fixes to the tour pictures

- **Tour pictures.** The Instant Answer picture on a phone is taller so its caption fits without scrolling, and the undimmed My Runs slide no longer shows a copy of the tab row.

## Release 10.2: Nov 26, 2026, 2:22 PM

> New: Tour fixes: the Goals slide rings both choices, the Instant Answer ring frames its heading and card, My Runs is not dimmed

- **Tour fixes.** The Goals slide rings both **Target TE** and **By Egg Day**, each with its own arrow. The Instant Answer slide's ring now runs from its heading down through its card. The My Runs slide shows the whole page, with only the tab ringed. The pictures' descriptions for screen readers say what is shown.

## Release 10.1: Nov 26, 2026, 2:09 PM

> New: Which table answered: an anonymous daily count, on by default, with a tick in Setup to turn it off

- **Which table answered.** When the instant answer is worked out, the page tells the maintainer which kind of table answered (yours, one for your gear, your delivery set's, or the main one), which delivery set it was, your delivery set, whether no table exists for your set, your TE range (such as 150-199) and the app version. At most once a day per browser for each answer. It carries no code for your account, never your player ID or your save. Only daily counts are kept, never shown publicly, to help build the tables people need. It is on to start. **Tell the maintainer which table answered** in Setup › Sharing turns it off; **Withdraw**, and a No on the first-visit banner, turn it off too, and an account that loads later in a browser that said No starts with it off. This is separate from the artifact and stone details under **Share my search results**. See [[Privacy and security]] and [[Collector]].

## Release 10: Nov 26, 2026, 12:46 PM

Tabs: Manual Planner, Auto Planner (Target TE, By Egg Day, Single run), My runs, and Leaderboard/Science if turned on.

> New: Instant answers for more gear sets: 13 delivery sets, and for everyone else the closest table that covers your TE
>
> New: The mission optimizer (PipSqueak's tool) is in the Manual Planner, knows your awake hours, and has a row on My runs for your Humility stop
>
> New: Short ascensions are priced more honestly
>
> New: Old results are out of date after a week, and a newer save on the planned route confirms one

- **More instant answers.** The instant answer has a table for 13 delivery sets (metronome / compass / gusset; the fourth slot does not matter). From the top down, T4 unless marked: TE 150-339, four sets (Legendary / Legendary / Epic; Legendary / Epic / Epic; Legendary / Epic / Legendary; Epic / Epic / Legendary). TE 75-339, eight more (Epic / Legendary / Legendary; Epic / Rare / Common; Rare / Rare / Common; Epic / Rare / T2 Epic; T3 Epic / Epic / T4 Epic; T3 Epic / Rare / Epic; T3 Epic / Epic / T2 Epic; T3 Epic / no compass / T2 Epic). TE 75-149, one set (T3 Rare / T4 Rare / T2 Epic). Everyone else gets the closest table that covers their TE, moved to their gear, and the page says which. See [[Instant answer]] and [[Tables and the route finder]].
- **The closest table.** When your gear has no table of its own, the page picks, among the delivery-set tables that cover your TE, the one whose gear is closest to yours, moves it to your gear, and carries on with the next closest above its last TE, ending on the maxed table. If none covers your TE, the maxed answer moved to your gear answers, as before. With any table it no longer reads slow when your earnings artifacts are stronger than the table's. Science › Help check says which case you are in.
- **Short ascensions.** A route is priced again only where starting a little late would make you miss a sale, so the times for a short ascension are closer to what the full simulator gives. **Prestige-window hint** (Setup › More options, off by default): on a short ascension (25 TE or less, starting at TE 240 or more) the steps say the latest time to start.
- **Old results.** A result is out of date after 7 days. A newer save that is on the planned route confirms it, so you rarely need a new search; a newer save off the route says it needs a new search.
- **The mission optimizer.** See [[Mission optimizer]]. In the Manual Planner it knows your awake hours and shows two answers side by side: **Best**, and **Fits your awake hours**, which sends no launch in your hours off. On My runs, under Next step, **Plan the rockets for your Humility stop** shows the ships for the stop you are on, read-only, with a link to stage it in the Manual Planner. Time on Humility is filled in from the stop. A warning says when ships you already have out will still be away when the plan starts, because the plan treats all three slots as free from the start.
- **Sharing.** If you share your search results, the page also asks to share which table answered and your delivery and earnings artifacts with the stones set in them. If you ticked **Share my search results** before, it asks you once more, and nothing extra is sent until you say yes. Never your spare stones or your player ID. **Withdraw** turns it off.
- **Awake hours.** Your weekly awake hours sync to your account the next time you change them or follow a route.
- **Fixes.** **Put my name on it** works on By Egg Day results too, as on Target TE. Fixes from a code review, mostly to how runs are tracked.

## Release 9.1: Nov 21, 2026, 12:33 AM

> New: A simpler By Egg Day goal, a clearer tour, and Instant Answer and My Runs labels

- **By Egg Day.** The by-a-date goal is named **By Egg Day** on the page, and its screen opens on Egg Day with a small **Pick another date** link and, once you pick one, **Back to Egg Day**, in place of the two big cards. The fastest-to-a-TE goal is **Target TE**. Before this release they were called Fastest to 490 TE and Highest TE by a date; the older entries below use the names of their day.
- **The tour.** The Goals card and the By Egg Day card are re-shot, the Quick tour is 7 slides (the load slide is gone), and Instant Answer and My Runs read with capitals.
- **Share tick.** The label reads **Share my Instant Answer with my runs**.
- No reload was asked for.

## Release 9: Nov 19, 2026, 7:41 PM

Tabs: Manual Planner, Auto Planner (Fastest to 490 TE, Highest TE by a date, Single run), My runs, and Leaderboard/Science if turned on.

> New: Quick and Full tours
>
> New: My runs follows the plan on your newest save
>
> New: Put my plan in my calendar
>
> New: Instant answers on the newest simulator (sim5) where rebuilt

- **Tours.** A Quick tour (7 slides) and a Full tour (42, or fewer when it carries on from the Quick tour), in More and in the page footer. **Show the tour again** is in Setup.
- **My runs follows your newest save.** It opens on the route you follow, says plainly when that route now misses its date and offers **Look for a better route**, and says "worked out on your save from…" for an older answer. Next step shows your next prestige time. Each ascension's row in **You are here** opens to its shifts and dates, and the Full timeline box is gone. Your eggs' "to goal" view has a picker (A1 · A2 · A3 · goal). A box shows when the best for your date is below the TE you follow. See [[My runs]].
- **Put my plan in my calendar.** On in Setup: a private link for Google or Apple Calendar with your shifts, buys and ascensions, and a cloud calendar that updates itself; it may be a day behind. The link is saved with your account, scrambled on your device first, so all your browsers show the same link. **Reset link** and **Delete everything saved online** remove it. See [[Privacy and security]].
- **Instant answers on sim5.** Instant answers use the newest simulator (sim5) where rebuilt, with a yellow note where one still comes from an older simulator. Answers can differ by about a week on a 490 route.
- **Save age.** The save line says how old your save is. The silo warning shows only when your save is fresh and your silos are low. A warning says when your silo buys wait for your awake hours (1 silo overnight), and Monday's 2× line says to check in during it.
- **Setup.** Setup shows **When the route starts**, and on a smaller screen it is a round gear button at the bottom. Setup names hours and time off. Target TE(s) checks your numbers, and Ascensions from/to keep your edits.
- **By a date.** A close answer offers **Check this date with Fast**. Insights says which simulator each number was measured on.
- **Long searches.** Searches expected to take 2 hours or more always tell the planner's server when they start and stop, so an update can wait. Only a random code and the search's size and times; see About.
- **Smaller changes.** A fresh Safari start uses fewer workers so the tab stays up, and Setup says how many started. The Privacy text says your code is a hash of your ID, stored under a secret salt.

## Release 8: Nov 9, 2026, 11:14 PM

Tabs: Manual Planner, Auto Planner (Fastest to 490 TE, Highest TE by a date, Single run), My runs, and Leaderboard/Science if turned on.

> New: A simpler page: your answer and Follow come first on every screen; the rest is in one More box
>
> New: A first-visit tour with a welcome box and a picture on each step
>
> New: One Save online switch in Setup, which now also keeps your starting TE and Build-up tracker ticks and plan; one button deletes everything saved online
>
> New: Plans and the Build-up tracker use your real TE again, so no more wrong "prestige now" or "shift now"
>
> New: Searches of 2 hours or more tell the maintainer they started and ended, so site updates can wait for them; Setup has an off switch

- **A simpler page.** Each screen shows your answer and **Follow this route** first, with a line saying what to do now. Everything else is in one **More** box at the bottom, closed to start and remembered; its line names what is inside and any setting inside that is not at its default. **Show everything** in Setup › More options opens every More box. Your eggs and the Full timeline on My runs sit above More (the timeline starts closed). Buttons have instant tips, with an "i" beside them on a phone.
- **The first-visit tour.** New visitors get a welcome box, then a picture on each step: loading your save, the goal tabs, the instant answer, Simulate this plan, Follow this route, My runs and the tracker, where Setup is and what is inside it, More, and the Fast and Custom searches. **Skip tour**, a **Remind me later** tick and **Show the tour again** (footer and Setup) are always there. Saves with no player ID see the first five steps.
- **Save online.** One switch in Setup covers your followed routes, Setup and sharing choices, saved answers, and now your starting TE, the Build-up tracker's ticks and its kept plan, so every device shows the same. It is on to start and per device. **Delete everything saved online for this account** removes all of it. See [[Privacy and security]] and [[Build-up tracker]].
- **A typed starting TE.** A banner tells you when your answers start from a TE you typed instead of your save's, with **Use my save's TE**; when another device set a starting TE it offers **Use it**. A run that starts from a typed TE is sent to the Leaderboard as "not ranked".
- **Real TE.** A TE you have not claimed yet is no longer counted as claimed, so plans, buy times and the tracker use your claimed TE. When your build-up cannot be worked out, the first step says not to prestige and to reload.
- **The Build-up tracker.** No longer stuck on "working it out" (it says why after a few minutes and offers Try again), says "max" for maxed research, groups cheap buys, warns when a sale buy is due just before the sale ends, and has a **Compact** view beside the List.
- **Fast's estimate.** The time before you press Run uses what Fast typically prices on your device, with the most it can check in brackets; the instant answer says it is an estimate.
- **Long searches.** A search expected to take 2 hours or more tells the planner's server that it started and ended, with a random code for that search, its kind, its estimated time, the page version, when it started and why it ended. Nothing about you is sent. Only the maintainer sees it, so updates can wait for a running search; a banner asks you to message the maintainer if an update is planned while your search runs. You can turn it off in Setup. See [[Privacy and security]].
- **Smaller changes.** Dates read "on Nov 14 at 9:52 AM", empty footers are hidden, a held prestige shows the time you would actually press it, and the Setup fold that lists what is saved online is called "What is saved online".

## Release 7: Nov 4, 2026, 11:00 AM

Tabs: Manual Planner, Auto Planner (Fastest to 490 TE, Highest TE by a date, Single run), My runs (once the account has something to show), and Leaderboard/Science if turned on.

> New: Build-up tracker on My runs: what to buy, check-in by check-in, ticked off from your save, with the silo trick and Re-plan from this save
>
> New: Keep building or Finish without buying, when building on ends your ascension later; Re-plan from this save when your save no longer matches the route you follow
>
> New: One save-age box (green, yellow or red) on every screen; downloaded saves carry no player ID and no device IDs
>
> New: Download for Excel (.xlsx); saving the same answer or run twice no longer makes two entries
>
> New: Answers worked out by an older version of the page are worked out again after an update; the update banner lists only what is new to you

- **Build-up tracker.** A new fold on [[My runs]], under Next step and Next shifts, lists the build-up of the ascension you are in, check-in by check-in: research, vehicles, habs, silos, shifts, the set swap and the sale waits, with times in your zone. Lines tick themselves when a newer save shows the buys, and your own tick or untick always wins. See [[Build-up tracker]].
- **What the tracker buys.** A line under the plan says which rule the buys follow: "Buys follow Smart Buy, set to N sales" (the Manual Planner's 70% Return card with its stepper on N). Research cheap enough for the opening's cheap sweep is marked "(cheap sweep)", once at the end of a line that is all sweep.
- **The silo trick.** Before each Monday 2x event, the tracker says when to go offline after your last check-in and when to come back inside the event, or why the trick doesn't fit that week. The simulator itself doesn't plan it. See [[Game rules the planner follows]].
- **Re-plan from this save, in the tracker.** When a newer save is over an hour behind the plan, or has bought things the plan buys later or not at all, the tracker offers a new plan from that save. The old plan stays on screen until the new one is in, and your ticks carry over where they still match. A plan that was stopped says so, with **Try again**.
- **When starting fresh would be sooner.** If Right now has to follow a build-up and a fresh start would end the ascension more than an hour sooner, a line says so with both dates and a **Switch to Soonest** button (**Undo** takes it back; Setup is never changed). See [[My runs]].
- **The instant answer says it is an estimate.** A line under its date: "An estimate worked out ahead of time: a Fast search on your save often lands a few days either side." See [[Instant answer]].
- **Research levels in the tracker** are written like the Manual Planner's summary: "Comfortable Nests (0 → 7)".
- **Keep building or Finish without buying.** When your save's build isn't finished and building on would end the ascension you are in later than just laying, Right now asks which you want. It starts on the sooner one. Your pick is kept for that ascension in this browser and never changes your Setup. See [[My runs]].
- **Re-plan from this save, on Right now.** When your save doesn't match the route you follow (it is on another egg, it hasn't made a shift or prestige the route expected more than 2 hours ago, the route was set with other Awake hours, or the route starts with a build-up that buys nothing), Right now says why and offers **Re-plan from this save**, which follows the answer for your save. **Keep mine** keeps your route.
- **Building or Producing** now goes first by the set your save wears: the delivery set means Producing, the earnings set Building. The plan decides only for a mix, and only when it agrees with your save's egg.
- **Artifacts change only on Humility.** A plan that carries on the ascension you are in now keeps the set your save wears while the farm is off Humility. For a save off Humility, the ascension you are in can finish a little later because of it.
- **No empty build-ups.** A build-up that would buy nothing is no longer offered, and a build-up that isn't strictly sooner than finishing without buying loses to it. See [[Build-up and low-TE accounts]].
- **One save-age box.** My runs, Fastest to 490 TE, Highest TE by a date and Single run's Setup bar show the same box: green "Up to date", yellow "Getting old" or red "Out of date", from your save's age and your silo time. If your device's clock is behind your save, it says "Check your clock" instead of "just now". See [[My runs]].
- **Downloaded saves are scrubbed.** "Download this save" writes no player ID and blanks the save's device IDs. A downloaded save loads back into the account on screen, and with no account on screen it still loads, with the features that need an account turned off. See [[Privacy and security]].
- **The player ID box** takes a lower-case "ei" and turns it to upper case, and refuses the stand-in ID that downloaded saves carry.
- **Download for Excel (.xlsx)**, beside Download CSV on a finished Fastest or Highest TE by a date result: the same table with every column wide enough and the header row kept in view. Offered up to 200,000 rows.
- **No more duplicates.** Saving the same answer (Highest TE by a date) or the same run again refreshes its entry instead of adding one; the button then says "Saved ✓". Duplicates saved before are folded on the next read.
- **Worked out again after an update.** Answers, estimates and build-up plans kept in this browser now carry the version of the code that worked them out. After an update that changes that code, they are worked out again; meanwhile they show as "From … (older version), checking…", and How sure is Low. Saved runs and saved answers are kept as they are. See [[Instant answer]].
- **The update banner** lists only the notes new to your tab, at most 3, then "+N more". When no note is new, there is no banner. The small one says "No need to reload: you'll get it on your next visit."
- **My runs opens on the goal you follow**, unless another goal has a plan from the save you loaded. Before, a route followed for Egg Day with no plan kept opened on Fastest to 490 TE, and the Build-up tracker said to follow a route first.
- **Phones.** Every number of ascensions table names each value on a phone, the tracker's whole line is a tap target, the update banner wraps long notes, and the BETA badge has stronger contrast.
- **For the maintainer:** a build now warns in a box when the code changed since the last release note, because without a new note open tabs show no update banner.

## Release 6: Oct 29, 2026, 4:54 PM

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

## Release 5: Oct 22, 2026, 6:30 PM

Status: live on the main site.

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), My runs, and Leaderboard/Science if turned on.

> New: Joo's latest planner (artifacts and stones per ascension, fewer empty shifts); hours ahead or behind on My runs; simulator labels on the Leaderboard; turn on Leaderboard and Science in Setup

- **Joo's latest planner.** The simulator behind the Auto Planner now runs Joo's newest Auto Planner code. Shifts that would buy nothing are dropped. When a build's first pass can't fill its habs, it takes more opening rounds at any TE (the old rule that only did this below TE 120 is gone). Finish times can change, most for builds that can't fill their habs early, so runs are now stamped with the new simulator.
- **Artifacts and stones per ascension.** Single run has an **Artifacts & Stones** section (Joo's editor): pick the earnings set, the delivery set and the stones to plan with instead of what your save holds, and change them for one ascension or for later ones too.
- **Hours ahead or behind.** My runs says how your latest save compares with your plan: "On schedule (within an hour)" or "5 hours behind, as of 3:42 PM", marked "(estimate)" for an unchecked instant answer, and rougher (ascension by ascension) when the plan didn't keep each shift's TE. It is on Right now and on every saved run and saved answer. See [[My runs]].
- **Simulator labels.** Each finish on the Leaderboard, and in Insights' runs table and top plans, carries a chip saying which simulator priced it ("sim: current", "older simulator", "sim: unknown (before Oct 13)"). **Show runs from older simulators** is on to start with; turn it off to see only runs from this simulator. See [[Leaderboard]].
- **One Search panel.** The release note names "one Search panel (Fast, Exact, Custom)": the searches under the instant answer became one card with three choices, Fast, Exact and Custom (Custom is the old Exhaustive). See [[Fast and Exact|Search nearby]] and [[Custom|Exhaustive]].
- **Leaderboard and Science are optional.** Both tabs are off until you tick them in Setup › How the site shows things. Links to them still open them for that visit. My runs always shows.
- **Help improve the planner.** A box under the tabs asks once in each browser whether to turn on the site's sharing choices for the account on screen, with a name or anonymous. Change or withdraw it in Setup. See [[Privacy and security]].
- **Wait for TE fixes.** On the Manual Planner, the TE count is held between 1 and 98 minus the egg's current TE, and a wait that would take over a year at the farm's current rate is refused. Bulk Wait for TE says why Apply is greyed out.

## Release 4: Oct 19, 2026, 6:37 PM

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **Prefer fewer ascensions.** A new setting on Fastest to 490 TE and Highest TE by a date. It puts the route with the fewest ascensions first, as long as it is within a margin of the best (a time on Fastest, a number of TE on Highest TE by a date). Presets, or a custom margin.
- **Try waiting before each prestige.** After Check exactly (now retired; the button now sits under a search's result), a button prices the route with a wait of 1 to 24 hours before each prestige, the old farm laying meanwhile. It suggests a wait only when it gains more than half an hour and being 2 hours off costs less than three times the gain. See [[Why stops are whole TE]].
- **A quick estimate for low-TE accounts.** When there is no instant answer for your save, a **Get a quick estimate** button starts a quick scan and a capped Nearby routes search (now a Fast search). On Highest TE by a date this fallback is held to about 15 minutes.
- **Big searches ask first.** Exhaustive (now Custom) asks you to confirm a box above 100,000 routes, and again above 500,000. Above 300,000 it shows a note with the estimated hours. The suggested box never builds more than 20,000 sets. The command line asks the same.
- **Faster Highest TE by a date searches.** Routes tried from the same start now share that ascension's build, so it is simulated once.
- **My runs chart.** "Your routes at a glance" shows your routes as points, one goal at a time. "Missing for a perfect set", under Gear, lists what each set still lacks.
- **Smaller changes.** A search that is stopping says why it takes a while (it finishes the routes already started, up to about a minute). My runs shows what each search looked at. Science has a new "When should I start?" tab for before your first ascension.

## Release 3: Oct 16, 2026, 3:26 PM

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **Switch between goals on My runs.** Race to 490 (now Fastest to 490 TE), Egg Day or By a date (now each other date by its own name). The page and its calendar events follow the goal you pick.
- **Follow any route you like.** Pick the route My runs follows, saved per account and goal. It is priced from saved exact results, or with a Price it button.
- **Building or Producing.** A badge on your egg's line says whether the farm is still building or already producing, with your rate. A card shows when you are not on a virtue farm, and a Recalculate button (now Run Fast) updates the page.
- **Hours fix.** With Awake hours on, Check exactly and Light (both since retired) also price each count's next-best route, and the exact winner leads.

## Release 2: Oct 16, 2026, 9:15 AM

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **My runs "Right now".** Where you are now: the plan you follow, its next events with calendar reminders, your eggs, and tiles for your saved answers.
- **How sure.** Each saved answer says how sure it is, with what to try next.
- **Step by step.** Each ascension's timeline lists its shifts in order (C1, I1, K1, and so on), with start, length and TE, like Single run.
- **Fixes.** My runs reads every TE and egg from the save itself, also after an account switch. Simulate this plan says when it opens the instant answer's estimate.

## Release 1: Oct 15, 2026, 8:31 PM

Tabs: Manual Planner, Auto Planner (Single run, Fastest to 490 TE, Highest TE by a date, My runs), Leaderboard, Science.

- **New My runs tab.** Everything about your own account in one place, inside the Auto Planner row.
- **New names.** Compare is now **Leaderboard**. Your plan is now **Single run**.
- **Route timelines.** Arrows show when each stop and each egg shift happens.
- **Maxed-gear what-if.** "What if you had maxed gear?" under the instant answer's table of counts.
- **Light results can be shared** on the Leaderboard (Light has since been retired). Each row records the level that found it.
- **Remembered choices.** Your setup and the agreement to send are remembered per account in this browser.

## Oct 14, 2026, 10:52 PM

Tabs: Manual Planner, Auto Planner (Your plan, Fastest to 490 TE, Highest TE by a date), Compare, Science.

- Your name choice (Credit me as) is remembered.
- The running notice sits in the run bar.
- Other options and charts moved to Compare, Your latest run.
- Tags on the level buttons.

## Oct 14, 2026, 6:42 PM

Tabs: as above.

- **Hide from the public** on your own runs, and Show again.
- A new **About and privacy** page, linked from every screen.
- Light (since retired) prices the instant answer's routes at once, on your Awake hours.
- Awake hours no longer make the instant answer worse: prestiges wait for them instead of dropping routes.
- Search limits follow the instant answer unless you set them.

## Oct 14, 2026, 3:05 PM

Tabs: as above.

- Light says it is waiting for Check exactly (both since retired), then pricing your routes, with a button to search with Fast.
- Counts of ascensions that nearly tie are marked "about the same".

## Oct 14, 2026, 2:04 PM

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
