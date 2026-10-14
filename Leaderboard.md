# Leaderboard

The Compare tab is the route leaderboard: who reaches a TE first, who gets highest by a date, your own plans, and every run anyone chose to send.

> **Beta site now, live site soon:** **Hide from the public** is on the beta site now and is coming to the live site soon. On the live site today, to have rows removed, message Williamthe5thc on Discord.

Nothing reaches the board unless you tick the acknowledgement and press a send button. For what is sent and kept, see [[Privacy and security]].

## The views

Compare has six views, in this order:

- **Egg Day** (shown with the year, for example "Egg Day 2027"). Opens first. The highest TE each player can reach by Egg Day (14 July, 9:00 am Pacific), from [[Highest TE by a date]] with the Egg Day preset. Players are ranked by the TE they reach, then by time to spare. Game events are not simulated, including Egg Day's own.
- **Race to 490** (the number follows the Target TE picker; with no target picked it just says "Race"). Named players ranked by when their current best plan reaches the target. How far along they already are counts, so this shows who gets there first, not whose plan is best. Press **Use** to put a route into the Auto Planner and price it on your account.
- **My plans.** Only the account whose save you loaded: the runs this browser sent for it, plus older runs with your timezone and artifacts. It says when your best current plan finishes and where you sit in the race. Filters let you slice by goal, playing hours, start day, start time, ascensions and time off, and "Best for each" lines up the best plan per value.
- **All runs.** Every run on the board, every column sortable. A result sent more than once shows once, with a count; open it to see each copy and its CSV.
- **By a date.** The same as Egg Day for every other deadline, one table per date.
- **Insights.** Charts built from the board: which ascension count finishes first, where each stop lands, whether one more ascension helps, gear, sale plans, and more. Its section "Runs the planner can't help yet" is the flagged board (below).

Dates are shown in your timezone. Hover a finish to see it in the player's own.

### You, and "maybe you"

In the race your own line carries a green **you** tag. That comes from a private code this browser keeps (see "The owner code" below). A line tagged **maybe you** has the same timezone and gear as the save you loaded, but this browser holds no code that proves it is yours.

If your best plan was sent anonymously, the race shows a line only you can see: where you would place if you added a name.

## Compare finish dates, not total days

A plan's length counts from its own start. Run the same plan a day later and it is a day shorter. A board sorted by length rewards whoever sent most recently, so the race ranks by **finish date**.

The same goes for your own plans. Two plans that started on different days can't be compared by their day counts. Compare when each one finishes, within one account. A route's length on someone else's account says little about yours until you press **Use** and price it from your save.

### How the race is judged

- A player's line is their earliest-finishing plan that still counts.
- A plan stops counting when a newer run of the same plan replaces it (newest wins, earlier or later), when a newer run shows the player 2 or more TE behind where the plan said they would be, when it is a what-if (starts more than 12 hours after it was sent, before its save, or from a higher TE than the save), or when it is older than 30 days.
- Only your own runs can knock out your plans. Nobody can do it by sending runs under your name.
- Anonymous runs are not in the race. On Egg Day and By a date they are listed but not ranked.
- Runs tagged **in progress** are a run's best so far. They lose every tie to a finished row.

## Sending a run

Every search screen has the same send box.

1. **Tick the acknowledgement.** It lists what goes: the route, its dates and target (or deadline), your artifact inventory, timezone, local plan start, and the random code this browser keeps for the account. Not your player ID. On Fastest it also sends your best three plans already on the board, re-priced from this save. The tick is remembered in this browser, so you are not asked again. Untick it any time to withdraw.
2. **Press a button.**
   - **Share this result**, under a finished answer.
   - **Find and submit**, which runs the search and sends the result when it finishes. Stop it early and it sends the best it found so far.
   - **Send it now**, on a result that was kept but not sent (see "Unsent results").

### Credit me as

Choose **Submit anonymously** or **Credit me as** and type a name (up to 40 characters). Sends are anonymous unless you pick a name.

There is one name per account for the whole site. A name typed on Fastest is already filled in on By a date, the Exhaustive sweep, Science's sweep runner and the unsent results. Before you type one, the box shows the account's own in-game name. Named and anonymous stays your choice on each screen.

Named rows sent from the same browser code are shown as one player. Anonymous rows are not linked to anything. You can put a name on an anonymous row later from the same browser.

### The CSV

**Send my CSV too** sends every route the search priced, best first: the same file as Download CSV. It is compressed before it leaves your computer.

- Nothing is sent until you tick the agreement. Once you have, the CSV box starts ticked. Untick it to send the headline alone.
- The CSV is **public**. Anyone can download the CSV of a row from the board.
- The Science sweep runner always sends one.

### Private diagnostics

**Also send diagnostics** sends memory readings, how many workers ran, any crash or carry-on, the run's size and time, the app version, and your browser and system. They go privately to the planner's maintainer and are never shown on the board. Off unless you tick it. "Tick this by default from now on" saves the choice.

### Sharing instant-answer checks

Beside the instant answer's **Check exactly** button:

- **Share this check** (anonymous) sends the instant answer and the exact times Check exactly found, when it finishes.
- **Keep sharing my checks** does that for every check from now on.

These help make the instant answer more accurate. They never include your player ID, are never shown on the board, and go at most once an hour per save. Both start off. See [[Instant answer]].

## Progress sends

For a long run you can send the best so far while it is still going:

- **Send best so far** sends it once, while the run goes on.
- **Send my progress every** 1 to 6 hours (default 1 hour) sends it by itself, only when something new was priced since the last send. It is in the step-away options and starts off.

Each progress send is a row marked **in progress**, plus the CSV so far if "Send my CSV too" is ticked. When the run finishes, its final row **replaces** the in-progress one and its CSV. The collector also spaces these out (about 25 minutes apart at least, and at most 48 a day per account).

The phone watch, which shows a long run's progress on your phone, is covered on [[Long runs]].

## Unsent results

If the page closes before a send lands, or nothing sent a finished result, the planner keeps it on this computer with its CSV. You see "This result wasn't sent to the leaderboard" and a **Send it now** button. If you have not agreed yet, you tick first and choose a name or anonymous, as usual.

It only sends when you press the button. The newest 3 are kept until they are sent or dismissed.

## The owner code

The first time this browser sends for an account, it makes a random code and keeps it in the browser. It is not made from your player ID, it is never shown to anyone, and the server stores only a scrambled version (a hash).

It is what lets the board:

- show your own rows in My plans and tag you in the race, anonymous ones included;
- store the same result once when you send it twice;
- let you put a name on a run you sent anonymously;
- let your later runs replace your own older and in-progress plans, which nobody else's can;
- show your flagged runs to you as yours;
- let you hide your rows (below).

Clearing this site's data in your browser makes a new code. The old rows stay on the board but can no longer be claimed or hidden from this browser.

## Flagged board and refused results

Some runs come from accounts the planner can't help yet: a first ascension that sits on the Integrity shift for over an hour, or a plan longer than ten years. These go on a separate **flagged board**, shown in Insights under "Runs the planner can't help yet". They are anonymous to everyone except the browser that sent them.

A result that cannot be true is refused for the leaderboard but stored privately so the bug can be found. Examples: legs that don't add up to the total, a finish before its start, a plan to one TE whose route ends at another, a start a year ahead, a save more than 90 days old, impossibly fast TE gains, or more than 60 results from one account in a day. You see:

> Refused for the leaderboard, but stored. Contact Williamthe5thc on Discord with this code: ...

followed by the reasons. Send that code to Williamthe5thc on Discord. Refused results are deleted after 180 days.

## Hide from the public

**Hide from the public** is one click on your own rows, in the row details or in My plans.

- It hides them from every public view (Race, All runs, Egg Day, By a date, the flagged board) and stops other people downloading their CSV.
- You and the planner's maintainer still see them. Nothing is deleted.
- **Show again** undoes it.
- A hidden row leaves the public lists within about a minute.

My plans has a "Who sees your runs" box with **Hide all my runs from the public** and **Show all again**, and lists your hidden runs, each with its own Show again. You need the owner code this browser holds for the account, so this works only from the browser that sent the runs.

Rows and CSVs are public while they show, so someone may have saved a copy before you hid them. To remove anything else, message Williamthe5thc on Discord.

## See also

- [[Highest TE by a date]] and [[Search nearby]], the searches that feed the board
- [[Exhaustive]]
- [[Long runs]], including the phone watch
- [[Privacy and security]]
- [[FAQ]]
- [[Home]]
