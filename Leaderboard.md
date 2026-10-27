# Leaderboard

The Leaderboard tab is the route leaderboard: who reaches a TE first, who gets highest by a date, and every run anyone chose to send.

The tab was called Compare until mid-October 2026. Its address is still `#/compare`, and `#/leaderboard` works too. Your own runs now have a tab of their own, [[My runs]].

## Turning the tab on

The Leaderboard tab is off to start with. Turn it on in Setup › How the site shows things › **Show the Leaderboard tab** (Setup is the floating button on the Auto Planner and My runs). The choice is kept in this browser. A link to the Leaderboard still opens it, for that visit only, without changing the setting. A copy of the site with no leaderboard behind it never shows the tab.

Nothing reaches the Leaderboard unless you tick the acknowledgement and press a send button, or Run with the Leaderboard tick. For what is sent and kept, see [[Privacy and security]].

## The views

The Leaderboard has six views, in this order:

- **Egg Day** (shown with the year, for example "Egg Day 2027"). Opens first. The highest TE each player can reach by Egg Day (July 14, 9:00 am Pacific), from [[Highest TE by a date]] with the Egg Day preset. Players are ranked by the TE they reach, then by time to spare. Game events are not simulated, including Egg Day's own.
- **Fastest to 490 TE** (the number follows the Target TE picker; with no target picked it says "Fastest to a target TE"). Named players ranked by when their current best plan reaches the target. How far along they already are counts, so this shows who gets there first, not whose plan is best. Press **Use** to put a route into the Auto Planner and price it on your account.
- **All runs.** Every run on the Leaderboard, every column sortable. A result sent more than once shows once, with a count; open it to see each copy and its CSV.
- **Other dates.** The same as Egg Day for every other date (Highest TE by a date answers), one table per date.
- **Your latest run.** One line now: "Your latest run is now in My runs ›". The block itself moved to [[My runs]], and it only shows a run made for the account you have loaded.
- **Insights.** Charts built from the Leaderboard's runs: which ascension count finishes first, where each stop lands, whether one more ascension helps, gear, sale plans, and more. Its section "Runs the planner can't help yet" is the flagged list (below).

Dates are shown in your timezone. Hover a finish to see it in the player's own.

To open a row, click anywhere on its name or route, not just the small arrow. A click on a link or button in the row (Use, CSV, Hide) does that thing instead, and selecting text to copy a route opens nothing. The arrow is still the keyboard way in.

The old **My plans** view is gone. Your own runs, with filters, are on [[My runs]], and old links to My plans land there.

### You, and "maybe you"

On Fastest to 490 TE your own line carries a green **you** tag. That comes from a private code this browser keeps (see "The owner code" below). A line tagged **maybe you** has the same timezone and gear as the save you loaded, but this browser holds no code that proves it is yours.

If your best plan was sent anonymously, Fastest to 490 TE shows a line only you can see: where you would place if you added a name.

## Which simulator priced a run

Every run carries a stamp of the simulator that priced it (runs sent before Oct 13, 2026 carry none). Finish times from two simulators don't compare exactly, so each finish and TE on the Leaderboard, and the runs table and top plans in Insights, have a small chip:

- **sim: current**: priced by the simulator this site runs.
- **older simulator** (or **newer simulator**): another stamp, placed by its date.
- **sim: unknown (before Oct 13)**: no stamp.
- **other simulator**: a stamp with no date the page can read.

Hover the chip, or tap it on a phone, to see the stamp itself.

**Show runs from older simulators**, above the views, is on to start with. Turn it off to keep only runs priced by this site's own simulator, on every view including Insights. A line then says how many were hidden, for example "12 runs from older simulators are hidden". The choice is kept in this browser. [[My runs]] always lists all of your own runs, whatever this switch says.

## What a public row shows

Each column and detail below comes from what the run sent:

- **On the Leaderboard:** the name (or anonymous), the route, when it finishes (or the TE by the date and the time to spare), the starting TE, the simulator chip, and **Schedule**: the hours window the run was planned around (days and hours; hover for the full text with its timezone), or "any time".
- **In the run's details:** the plan start and length, starting and target TE, the artifacts (earnings and delivery sets) and stones, whether shifts were held, what the first ascension did, the level that found it, what was searched, routes priced, runners-up, re-checks, the note, and the CSV link.

Some fields are sent with the run but not listed on the page:

- **Time-off dates.** The Leaderboard doesn't list them. It only uses whether a run had time off: Egg Day and Other dates have a **Time off** filter (with or without time off), Insights leaves runs with time off out unless you include them, and a run with time off never replaces one without.
- Others, such as each egg's TE, the epic research and colleggtibles summary, the save's age, and the computer's cores and workers, feed Insights' charts or aren't displayed at all.

All of these are still in the public row data the Leaderboard downloads (anyone can read every public row), and time off is also written in the CSV's header. So treat everything in a row as public.

## Compare finish dates, not total days

A plan's length counts from its own start. Run the same plan a day later and it is a day shorter. A leaderboard sorted by length rewards whoever sent most recently, so Fastest to 490 TE ranks by **finish date**.

The same goes for your own runs. Two plans that started on different days can't be compared by their day counts. Compare when each one finishes, within one account. A route's length on someone else's account says little about yours until you press **Use** and price it from your save.

### How Fastest to 490 TE is judged

- A player's line is their earliest-finishing plan that still counts.
- A plan stops counting when a newer run of the same plan replaces it (newest wins, earlier or later), when a newer run shows the player 2 or more TE behind where the plan said they would be, when it is a what-if (starts more than 12 hours after it was sent, before its save, or from a higher TE than the save), or when it is older than 30 days.
- Only your own runs can knock out your plans. Nobody can do it by sending runs under your name.
- Anonymous runs are not ranked on Fastest to 490 TE. On Egg Day and Other dates they are listed but not ranked.
- Runs tagged **in progress** are a run's best so far. They lose every tie to a finished row.
- A row from the retired Light level (now labelled "Instant answer") and a searched row of the same plan never replace each other. Light priced a route at once rather than searching, so the two are different measurements. Only a newer row of the same kind replaces an older one.

## Sending a run

Every search screen has the same send box.

A result says which Awake hours and Time off it was priced with, for example "Priced with awake hours 9 am to 11 pm on Mon–Fri, time off Oct 20–22" or "Priced with any hour, no time off". It names the run's own settings, not Setup as it is now, which may have changed since.

1. **Tick the acknowledgement**, in the fold **Before you send** under Run. It lists what goes: the route, its dates and target (or deadline), your artifact inventory, timezone, local plan start, and the random code this browser keeps for the account. Not your player ID. On Fastest it also sends your best three plans already on the Leaderboard, re-priced from this save. The row also carries the Awake hours window and time-off dates the run was priced with (see "What a public row shows").

If you said yes in the **Help improve the planner** box (see [[Getting started]]), its ticks are these same choices, already set for the account. You still press a button to send a run.
2. **Press a button.**
   - **Share this result**, under a finished answer.
   - **Run** (Run Fast, Run Exact or Run Custom) with **Send the result to the Leaderboard when it finishes** ticked: it runs the search and sends the result when it finishes. Stop it early and it sends the best it found so far. The tick starts ticked for an account that said yes to sharing and unticked otherwise, and your own tick or untick is remembered in this browser. With sharing off it never sends: ticking it opens Before you send instead. Until Release 6 this was a second button, Find and submit.
   - **Send it now**, on a result that was kept but not sent (see "Unsent results").

### Your yes is remembered per account

The acknowledgement, and the other yes/no boxes (Send my CSV too, the diagnostics default, Share my search results, Share my instant answer with my runs, the Stepping away? options, a Science sweep's "I understand"), all work the same way:

- Your choice is kept **for each account**, in this browser, filed under a scrambled form of the account, never under the player ID. A yes for one account is never carried to another.
- The sharing choices (the acknowledgement, Send my CSV too, the diagnostics default, Share my search results and Share my instant answer with my runs) are also saved online for the account, under a code made from your player ID, so another browser starts with them. The Stepping away? options and a sweep's "I understand" stay in this browser. See "Saved online" on [[Getting started]].
- Once agreed, the box has **Remember my choice for this account** (on to start with), **Withdraw** and **Done**. With Remember off, the yes lasts for this visit only.
- A remembered yes folds to **one line**: a tick, a short summary, and **Change**. Untick that line to turn it off in one click.
- **Withdrawing applies at once.** It stops a Run's final send, Send best so far, the automatic progress sends, a run carried on after a crash, and kept unsent results from going on that yes.
- A remembered yes never sends anything by itself. Something is only sent when you press a button, or when a run you started with the Leaderboard tick or "Send my progress every" finishes or reaches its next send.

### Follow this route

Runs on the Leaderboard, and your own runs on My runs, have **Follow this route** next to them. It makes Right now on [[My runs]] follow that run's route for its goal (an Egg Day run under Egg Day, another date under that date, a Fastest to N TE run under its own target), with the stops you have already passed dropped. Right now uses a timeline it already has for that route, or prices the route on the instant answer's data; a run from **Try next** there gets a result on your account. If you follow your own Fast, Exact or Custom run that was sent from another browser, and its CSV is on the planner's server, My runs reads that CSV once per page load and shows the route's exact times. A run sent without its CSV stays on the instant answer's times. On a copy of the site with the planner's server, the route you follow is also saved online under a key made from your player ID, so your other devices follow it too. It is never put on the Leaderboard. See "Follow this route, saved online" on [[My runs]] and [[Privacy and security]].

### Every row records its level

Each row records which level found it: **quick** (Fast), **normal** (Exact) or **exhaustive** (Custom, or Highest TE by a date's boxes). Older rows can also say **light** (the retired Light level, which priced routes at once rather than searching) or **thorough** (Very high, now switched off). The Level column shows these as Fast, Exact, Custom (**Custom · partial** for a sweep cut short), **Fast or Exact** for a Highest TE by a date row that doesn't say which, and for older rows **Instant answer** (Light), **Exact (wider)** (Very high) or **Balanced (retired)**. A re-check line made from a later run says **re-check**. The level is how the Leaderboard tells a Light row from a searched one (see "How Fastest to 490 TE is judged").

### Credit me as

Choose **Submit anonymously** or **Credit me as** and type a name (up to 40 characters). Sends are anonymous unless you pick a name.

There is one name per account for the whole site. A name typed on Fastest is already filled in on Highest TE by a date, Custom, Science's sweep runner and the unsent results. Before you type one, the box shows the account's own in-game name. Named or anonymous is one setting for the account too: the Help improve the planner box, every Before you send and the send itself use the same choice, and it is saved online with your other sharing choices. A run carried on after a crash keeps the name it started with.

Named rows sent from the same browser code are shown as one player. Anonymous rows are not linked to anything. You can put a name on an anonymous row later from the same browser.

### The CSV

**Send my CSV too** sends every route the search priced, best first, compressed before it leaves your computer. Every route has its row with its total; the per-ascension rows are for the top 20,000 routes (fewer if the file would be too big to upload). Download CSV is the full file, with every route's per-ascension detail where this browser can keep it on disk.

- Nothing is sent until you tick the agreement. Once you have, the CSV box starts ticked. Untick it to send the headline alone.
- The CSV is **public**. Anyone can download the CSV of a row from the Leaderboard.
- The Science sweep runner always sends one.

### Private diagnostics

**Also send diagnostics** sends memory readings, how many workers ran, any crash or carry-on, the run's size and time, the app version, and your browser and system. They go privately to the planner's maintainer and are never shown on the Leaderboard. Off unless you tick it. "Tick this by default from now on" saves the choice.

### Sharing search results with the maintainer

At the bottom of the Search card, once a Fast, Exact or Custom search has a result:

- **Share this result** (anonymous) sends that result and the instant answer for the same goal to the planner's maintainer.
- **Share my search results** does that for every result from now on. The same setting is in Setup › Sharing.

These help make the instant answer more accurate. They never include your player ID, are never shown on the Leaderboard, and go at most once an hour per save. Both start off. Until Oct 23, 2026 these were **Share this check** and **Keep sharing my checks**, beside the retired Check exactly button. See [[Instant answer]].

### Share my instant answer with my runs

A separate, public choice, on My runs and in Setup › Sharing. With it on, each run you send to the Leaderboard also carries your instant answer for it (the route, the finish date, the TE and when it was worked out), shown on your public run so others can compare. Same rules as sending a run: never your player ID, never your save.

## Progress sends

For a long run you can send the best so far while it is still going:

- **Send best so far** sends it once, while the run goes on.
- **Send my progress every** 1 to 6 hours (default 1 hour) sends it by itself, only when something new was priced since the last send. It is in the step-away options and starts off.

Each progress send is a row marked **in progress**, plus the CSV so far if "Send my CSV too" is ticked. When the run finishes, its final row **replaces** the in-progress one and its CSV. The collector also spaces these out (about 25 minutes apart at least, and at most 48 a day per account).

The phone watch, which shows a long run's progress on your phone, is covered on [[Long runs]].

## Unsent results

If the page closes before a send lands, or nothing sent a finished result, the planner keeps it on this computer with its CSV. You see "This result wasn't sent to the leaderboard:" and a **Send it now** button. If you have not agreed yet, you tick first and choose a name or anonymous, as usual.

It only sends when you press the button. The newest 3 are kept until they are sent or dismissed. They are also listed on [[My runs]], under Not sent yet.

## The owner code

The first time this browser sends for an account, it makes a random code and keeps it in the browser. It is not made from your player ID, it is never shown to anyone, and the server stores only a scrambled version (a hash).

It is what lets the Leaderboard:

- show your own rows in [[My runs]] and tag you on Fastest to 490 TE, anonymous ones included;
- store the same result once when you send it twice;
- let you put a name on a run you sent anonymously;
- let your later runs replace your own older and in-progress plans, which nobody else's can;
- show your flagged runs to you as yours;
- let you hide your rows (below).

Clearing this site's data in your browser makes a new code. The old rows stay on the Leaderboard but can no longer be claimed or hidden from this browser.

## Flagged runs and refused results

Some runs come from accounts the planner can't help yet: a first ascension that sits on the Integrity shift for over an hour, or a plan longer than ten years. These go on a separate **flagged list**, shown in Insights under "Runs the planner can't help yet". They are anonymous to everyone except the browser that sent them. A run sent without the details the checks need (its starting TE, each ascension's TE and days, and its start and end times) also goes there, flagged **unverified**, and is not ranked; the planner itself always sends them, so this mostly catches hand-made sends.

A result that cannot be true is refused for the leaderboard but stored privately so the bug can be found. Examples: ascensions that don't add up to the total, a finish before its start, a plan to one TE whose route ends at another, a start a year ahead, a save more than 90 days old, a plan that starts over an hour before the save it was made from and from a lower TE than that save had ("backdated"), impossibly fast TE gains, or more than 60 results from one account in a day. You see:

> Refused for the leaderboard, but stored. Contact Williamthe5thc on Discord with this code: ...

followed by the reasons, in plain words. For a backdated plan, for example: "it starts 30 hours before the save it was made from, and from TE 240 when that save already had TE 245". Send that code to Williamthe5thc on Discord. Refused results are deleted after 180 days.

## Hide from the public

**Hide from the public** is one click on your own rows, in the row details here or in [[My runs]].

- It hides them from every public view (Fastest to 490 TE, All runs, Egg Day, Other dates, the flagged list) and stops other people downloading their CSV.
- You and the planner's maintainer still see them. Nothing is deleted.
- **Show again** undoes it.
- A hidden row leaves the public lists within about a minute.

[[My runs]] has a "Who sees your runs" box with **Hide all my runs from the public** and **Show all again**, and lists your hidden runs, each with its own Show again. Hidden runs stay in your My runs list, tagged **hidden**. You need the owner code this browser holds for the account, so this works only from the browser that sent the runs.

Rows and CSVs are public while they show, so someone may have saved a copy before you hid them. To remove anything else, message Williamthe5thc on Discord.

## See also

- [[My runs]], your own runs, filters and hidden runs
- [[Highest TE by a date]] and [[Fast and Exact|Search nearby]], the searches that feed the Leaderboard
- [[Custom|Exhaustive]]
- [[Long runs]], including the phone watch
- [[Privacy and security]]
- [[FAQ]]
- [[Home]]
