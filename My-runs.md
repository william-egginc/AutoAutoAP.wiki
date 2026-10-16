My runs shows where you are now, from your save and the answers already worked out, and then all your runs: the latest, the ones on the leaderboard, what this browser saved, and results not sent yet.

## Where it is

- **My runs** is a top tab, between [[Leaderboard]] and Science. Its address is `#/myruns`.
- The same page is also the fourth button in the Auto Planner's row, after Single run, Fastest to 490 TE and Highest TE by a date.
- Old links to the Leaderboard's "My plans" view land here. My plans only listed one target's runs, so a tester who sent an Egg Day answer found nothing there.
- A copy of the planner with no leaderboard behind it has no My runs tab.

**Nothing is calculated on this page.** It runs no instant answer, no Check exactly and no search. It reads your save and the answers this browser (or the board) already holds. The buttons open the screen that does the work, set up, and you press Find there. Your setup is the floating button in the corner.

From the top, the page has: the save-age strip, Right now, Your eggs, two saved-answer tiles, Try next, and Your runs.

## The save-age strip

Every time on the page comes from your save, so the first line says how old it is:

- **Green**, under 6 hours old: "Your save is from Oct 16 at 2:40 pm (2 hours ago)." with **Load a fresh one ›**.
- **Amber**, 6 to 24 hours old: "Times below may have drifted." with **Load a fresh save ›**.
- **Red**, over 24 hours old: the times "are from that save and probably wrong now: some of them have already passed", with **Load a fresh save before you rely on them ›**.

The link fetches your save again and stays on My runs. With no save loaded, the page asks you to load one.

## Right now

Right now shows the plan you are on. The plan is the instant answer kept after **Check exactly** finished, so its times are the simulator's on your account. It is kept for a day. Computers run Check exactly by themselves; on a phone, press it. Without one, the card says so and offers **Work out my plan ›**.

Which plan it shows, in order: a plan from the save you loaded, then one priced with your current hours and time off, then the goal (Fastest to 490 first, then your own target, then Egg Day). The header says when it was calculated, whether it was Check exactly or only the instant answer, what hours it was priced with, and which save it came from. If your setup changed since, it says **Your setup changed since this plan** with **Work it out again ›**. If the plan came from an older save, it says that too.

The card shows:

- **The egg** you are on, with its picture, which ascension of the plan you are in, and your TE so far.
- **On track or not.** When the plan came from an older save, a chip compares your save with where the plan expected you: "On plan" (within half an hour), "5 h ahead of plan", or "Behind by 5 h" with **Check again ›**. On the save it was made from, it says "Made from this save". If it can't tell (for example the plan was kept without its timeline), it says why.
- **Next step**, for example "Shift to Humility today at 4:00 pm (in 1 h 20 m), then Kindness tomorrow at 9:15 am", with **Add to calendar**.
- **Gear** (see below).
- **The events table**: What, When, How far, and an **Add** button. Each row has the date, the time and how far away it is ("today, in 1 h 20 m", "in 2 days"). The next event is highlighted. The last one that passed stays, greyed, marked "passed". A passed prestige says when the plan had you prestige and asks you to load a newer save. The table shows what is ahead up to the next prestige (at most 6 events), then the goal. For a date, the goal row also shows the time to spare.
- **Full timeline**, folded: every ascension of the plan, step by step. See "The route timeline" on [[Instant answer]].

Two shifts in the same minute show as one row. The usual case is Joo's H1 step: "Shift to Humility (Joo's H1 step: artifact swap), then straight to Kindness". The plan shifts to Humility only to swap to the production set, then shifts on to Kindness at once. Both shifts still count in the shift total below.

### Calendar reminders

Each upcoming shift and prestige has **Add**, and **Add all n upcoming to calendar** adds them together. Each opens two choices:

- **Download .ics (Apple, Outlook).** A calendar file. Google Calendar can import it too (Settings › Import).
- **Add to Google Calendar**, for a single event: it opens Google Calendar's own "new event" page, filled in.

Each event has a **10-minute alert** in the .ics. Google's page has no alert setting, so your calendar's default applies there. The event says "from your save of …" and when the plan was calculated, and to add it again after a new check if the plan changes. The same event added twice keeps the same id, so a calendar that honours that updates it instead of doubling it.

The events are built in your browser and nothing is sent by the planner. The .ics is a download. The Google link puts the event's title and words in the address of Google's page, so Google sees them when you open it. Anything shaped like a player ID is taken out of the words first.

## Your eggs and gear

**Gear · from your save** has three rows, each with four artifact icons and a short line. Each unfolds into every artifact and its stones.

- **Equipped now**: what the save has on.
- **Earnings set**: the set from your inventory with the most Clothed TE, and how many Clothed TE more than you have equipped.
- **Production set**: the set that ships the most eggs. The plan swaps to it at its H1 step.

The two sets are worked out from your save the same way the instant answer works them out. If the maxed-gear what-if was worked out for this save and kept with the answer, a line says what maxed gear would give, for example "With maxed gear: 3.2 days sooner".

**Your eggs · from your save** shows each virtue egg's TE and a bar to its next TE. Only the egg being laid gets a time: "next TE in 9 h at your save's rate". The others say "after a shift", because moving to another egg starts the farm again from one chicken.

Then six facts: **Shifts done**, **Next shift cost** (in soul eggs), **All planned shifts**, **Silos** (time left), **Habs** (how full) and **Clothed TE** (with your earnings set, and what is equipped).

### The planned-shift total

**All planned shifts** counts the plan's shifts after your save's time and prices them "at today's soul eggs". The formula, for shift number N (the first shift ever is N = 1) with SE soul eggs:

- basis = SE × (0.02 × ((N − 1) / 120)³ + 0.0001)
- cost = 10¹¹ + 0.6 × basis + (0.4 × basis)^0.9

The next shift is N = shifts done + 1. The total pays each planned shift out of today's soul eggs, earning none on the way. The formula comes from the community and reproduces a shift-cost report from Discord. It is an estimate: you will have more soul eggs by the later shifts, so they will cost more. Without a plan kept with its timeline it says "Can't tell".

## The saved-answer tiles

Two tiles: **Fastest to 490** and **Egg Day** (with the year). Each shows the best answer already worked out for your save: the date (or the TE and time to spare), the number of ascensions, the route, when it was calculated, from which save, and how it was priced (instant answer, Check exactly, Light, Fast, Exact, Very high or Exhaustive).

The answers come from the instant answer kept after Check exactly, the last checked answer, Check exactly's history, your runs on the board, and Highest TE by a date answers saved here. Which one leads:

1. An answer from the save you loaded (or one up to 2 hours older, or newer) before any other.
2. One priced with your hours and time off as they are now, even if another finishes sooner.
3. Checked or searched before the instant answer alone.
4. The best for the goal: the soonest finish, or the most TE and then the most time to spare.

A better answer priced with other hours shows as a second line, for example "With any hour (before your hours changed): 7 ascensions, 490 TE on Sep 17, 2028". An answer from an older save says **Older save than the one you loaded** with **Work it out again ›**. A board run sent from another browser says so.

Under it, the tile says where you stand on the board ("Race to 490: 3rd of 12 named players", or "would be" for a run not sent), and **See the routes ›** takes you to Your runs.

### How sure

Each tile has **How sure: High**, **Medium** or **Low**, with one reason. It is never a percentage, because a real probability needs data that is still being collected. The first rule that matches wins.

**Low** when:

- it was priced by an older simulator;
- it was priced before your hours changed;
- for Egg Day, it has under 2 hours to spare;
- the save or the answer is more than 14 days old;
- your TE has moved since (your save's TE is not the one the answer started from).

**High** when:

- it is an Exhaustive run that finished, or a finished Exhaustive run agrees;
- for Egg Day: Check exactly (or a search) confirms the instant answer's TE, with at least 6 hours to spare, and the next-best route more than 2.4 hours behind (or making less TE);
- for Egg Day: a Fast or stronger search agrees on the TE;
- for Fastest: an Exact or stronger search agrees (finishing within an hour of it), and the next route is more than 24 hours behind.

**Medium** for everything else. In particular:

- The instant answer alone is Medium at best, on both goals. In one case the instant answer said 248 and Check exactly put that route at 247. Fastest's tile then offers **Run Fast ›** ("a short search usually finds a sooner route"); Egg Day's offers **Check exactly ›**.
- Fastest with an Exact or stronger search, but the next route within 24 hours, or not known.
- Egg Day where the exact check moved the instant answer's TE, has under 6 hours to spare, or the next route is within 2.4 hours.

A search "agrees" when it ran on the same save (within 10 minutes) and reached the same TE by the date, or for Fastest a finish within an hour. When the next route is under 0.05 hours behind, the reason says "another route ties it", or "ties it exactly" with its route when the finish, TE and spare are the same.

## Try next

Up to four buttons, each opening its screen set up. You press Find there.

- **Egg Day, Fast**, when Egg Day has no search behind it yet.
- **Exact on my 490 route**, when the race has no Exact or stronger search yet.
- **Exhaustive (around n asc)**, when the race has no Exhaustive yet. You set the boxes on the screen.
- **Check exactly (Egg Day)** or **Check exactly (490)**, when a tile shows the instant answer only.

Under them, one line can say when one more TE would come, for example "One more TE by Egg Day 2027 (249, on Kindness) would come Jul 15, 2027 at 3:10 am, after the deadline, so it isn't counted." It uses only the egg being laid at the end of the route. Another egg would need a shift first.

## Your runs

One section with three buttons:

- **Latest Fastest to 490 TE run** (your target's name): your newest Fastest search.
- **Latest Egg Day run** (or **Latest Highest TE by a date run** for another date).
- **All my runs (n)**: your runs on the board, Saved on this computer (or "this phone"), and Not sent yet.

It opens on the latest Fastest run; with none, the latest By a date run; with neither, All my runs. Once you pick one it stays. **Dig deeper into your plan ›** and a tile's **See the routes ›** land here.

### Latest

The latest run shows:

- the routes of your newest search, each with an arrow that opens its timeline (see [[Instant answer]]);
- for Fastest (Nearby routes or Exhaustive), its other options and charts;
- for Highest TE by a date, its best route for each number of ascensions and its top 50 routes, and the top routes so far while it runs.

A route whose times weren't kept has **Work them out**: one route on one worker, about half a minute, with Cancel.

The latest run is per account. It only shows a run made for the account you have loaded. Switch accounts and that account's own run shows, or none; switch back and yours returns.

Light is not a search (it prices the instant answer's own routes), so it does not appear here. Its results are on the instant answer's rows and the Stronger check's lines. See [[Search nearby]].

### All my runs

- **Your runs on the board.** Every run of yours on the [[Leaderboard]], of every kind and target.
- **Saved on this computer.** The saved runs from Fastest and the saved answers from Highest TE by a date. **Open** puts one back on its screen.
- **Not sent yet.** Finished results this browser kept because they never reached the board, each with **Send it now**.

Each part is open when it has something in it and folded when it is empty.

Under the list, folded, are **Next steps** and the **six cards** (Egg Day, Race to 490, the soonest other date still ahead, Saved, Last run, and Your hours). Next steps suggests one thing per item, for example "no Egg Day run yet", a run priced with other hours than your setup has now, or results waiting to be sent. It opens by itself when results are waiting to be sent.

### The filters

Your runs on the board has one row of filters. They change this list only, not Right now. On a phone they fold under one line, "Filters (n active)".

- **Kind:** All, Egg Day (with the year), Race to a target TE, or By a date (every other date).
- **Target TE:** shown when Kind is Race. Any, or one target.
- **Awake hours:** either, any time of day, or my awake hours (runs planned around a daily window).
- **Ascensions:** any, or 1 to 12.
- **Stops:** type numbers such as `200 250`. Only routes that stop at every number you typed are shown.
- **Sort:** Best first, Newest, Fewest ascensions, or Finish date.

**Clear** puts the filters back. If nothing matches, the list says which filters narrowed it to nothing and offers **Show them all**.

"Best first" keeps each kind together: Egg Day first, then other dates (soonest first), then races by target. For a date, best means the highest TE, then the most time to spare. For a race, best means the earliest finish. A result sent more than once shows once, tagged "sent ×n".

## Which runs count as yours

A run counts as yours in one of two ways.

**Proved yours.** The run was sent from this browser with the private code it keeps for your account (see "The owner code" on [[Leaderboard]]). These show with no tag.

**Looks like yours.** The run is tagged **maybe you** when all of these hold:

- **Timezone and gear.** The planner compares the run's timezone and best artifact in each family with your account's: the save you loaded now, the combinations this browser has seen for the account before (up to 12, so a run sent before you changed gear or timezone still matches), and those of your proved runs.
- **A name, if it came from another browser.** A run that carries a different code was sent from another browser or site. It counts only if it was sent under a name this account uses. Those names are: the name saved with this account in the planner's player ID box, your in-game name (when the loaded save is this account's), your **Credit me as** name, and the names on your proved runs. Letter case doesn't matter. An anonymous run from another browser stays out, because nothing ties it to you.
- **One difference is allowed under your name.** A run sent under one of your names may differ by one step: another timezone with the same gear, or one gear item changed with the same timezone. A run without one of your names needs an exact match, because many maxed players look alike.
- **Not from a higher TE.** It must not start from a TE above your save's. A save is never at a higher TE earlier, so such a run can't be yours.

Without a loaded save, only proved runs are listed. The remembered combinations are kept in this browser, filed under a scrambled form of your account, and never sent.

To have runs from your other computer or browser show here, set the same **Credit me as** name in both.

A "maybe you" run may be someone else's. The cards show it, labelled, but Next steps never raises a step because of one.

## "A run of yours isn't here?"

Under the list there is a folded box, **A run of yours isn't here?** Type the run's id. The first 8 characters are enough, and you need at least 6. The id is in the run's CSV link on the Leaderboard.

It then says in plain words why the run is or isn't listed:

- It is listed: this browser sent it.
- It is listed as "maybe you": its timezone and gear match.
- It was sent from another browser or site under a name this account doesn't use here. Set the same Credit me as name in both browsers.
- It was sent with another timezone, or its gear differs from your save's (it names what differs). Under your name, one difference is allowed.
- It starts from a TE above your save's. If the other browser had a newer save, load a fresh one.
- No run on the public board has that id. A hidden run is only listed for the browser that sent it.
- This browser has never sent a run for this account, so nothing can be proved yours.

The usual reason a run is missing: owner codes are per browser and per site. The planner and its beta each keep their own. The check fetches nothing new. It reads the rows the page already has.

## Hidden runs

Every run of yours on the board has **Hide from the public** in its details, here and on the Leaderboard.

- A hidden run stays in My runs, muted and tagged **hidden**. Open it to see **Show again**.
- The **Who sees your runs** box has **Hide all my runs from the public** and **Show all again**, and lists your hidden runs, each with its own **Show again**.
- Only you and the planner's maintainer see a hidden run. Nothing is deleted.
- You can still download a hidden run's CSV from here. The browser fetches it with its code.

The Who sees your runs box only appears when this browser holds the code for the account. Without the code, nothing could prove the runs are yours, so they can't be hidden from here.

## What is public and what is only yours

- **Public:** your runs on the board and their CSVs, while they are not hidden. Anyone can see those on the Leaderboard.
- **Only on this browser:** everything above Your runs (Right now, your eggs, the tiles, Try next), Saved on this computer, Not sent yet, the latest run, your remembered setup, the remembered gear and timezone combinations, and the "you" and "maybe you" tags. The page and the "isn't here?" check are worked out in your browser.
- **Only you and the maintainer:** hidden runs.

Your player ID is not sent to the board. It only picks which of this browser's codes to ask with; it is scrambled on your computer and never sent. See [[Privacy and security]].

## See also

- [[Instant answer]], for the route timeline and what the shift codes mean
- [[Highest TE by a date]]
- [[Search nearby]]
- [[Leaderboard]]
- [[Getting started]]
- [[Privacy and security]]
- [[Home]]
