My runs puts everything of yours in one place: your latest search, your runs on the leaderboard (hidden ones too), what this browser saved, and results that were not sent yet.

## Where it is

- **My runs** is a top tab, between [[Leaderboard]] and Science. Its address is `#/myruns`.
- The same page is also the fourth button in the Auto Planner's row, after Single run, Fastest to 490 TE and Highest TE by a date. It is there so you can reach it from where you just ran something.
- Old links to the Leaderboard's "My plans" view land here. My plans was replaced by My runs, because it only listed one target's runs: a tester who sent an Egg Day answer found nothing there.
- A copy of the planner with no leaderboard behind it has no My runs tab.

## What is on the page

From the top:

1. **Next steps and six cards.** The cards are Egg Day, Race to 490, the soonest other date still ahead, Saved, Last run, and Your hours. Next steps suggests one thing to do per item, for example "no Egg Day run yet", a best run priced with other hours or time off than your setup has now, a run sent more than a week ago, or results waiting to be sent. Each has a button that opens the right screen, set up.
2. **Your latest run.** The newest search on this account (see "Dig deeper" below).
3. **Your runs on the board.** Every run of yours on the [[Leaderboard]], of every kind and target.
4. **Saved on this computer** (or "this phone"). The saved runs from Fastest and the saved answers from Highest TE by a date. **Open** puts one back on its screen.
5. **Not sent yet.** Finished results this browser kept because they never reached the board, each with **Send it now**.

Each part is open when it has something in it and folded when it is empty.

## The filters

Your runs on the board has one row of filters. On a phone they fold under one line, "Filters (n active)".

- **Kind:** All, Egg Day (with the year), Race to a target TE, or By a date (every other date).
- **Target TE:** shown when Kind is Race. Any, or one target.
- **Awake hours:** either, any time of day, or my awake hours (runs planned around a daily window).
- **Ascensions:** any, or 1 to 12.
- **Stops:** type numbers such as `200 250`. Only routes that stop at every number you typed are shown.
- **Sort:** Best first, Newest, Fewest ascensions, or Finish date.

**Clear** puts the filters back. If nothing matches, the list says which filters narrowed it to nothing and offers **Show them all**.

"Best first" keeps each kind together: Egg Day first, then other dates (soonest first), then races by target. For a date, best means the highest TE, then the most time to spare. For a race, best means the earliest finish. A result sent more than once shows once, tagged "sent ×n".

## How the planner decides a run is yours

A run counts as yours in one of two ways.

**Proved yours.** The run was sent from this browser with the private code it keeps for your account (see "The owner code" on [[Leaderboard]]). These show with no tag.

**Looks like yours.** The run is tagged **maybe you** when all of these hold:

- Its timezone and artifacts match your account. The planner compares them with the save you loaded now, with the earlier combinations this browser has seen for the account (up to 12, so a run sent before you changed gear or timezone still matches), and with your proved runs.
- If it was sent from another browser or site (it carries a different code), it must also be sent under a name this account uses: your in-game name, the name you credit runs to, or a name on your proved runs. An anonymous run from another browser stays out, because nothing ties it to you.
- It does not start from a higher TE than your save. A save is never at a higher TE earlier, so such a run can't be yours.

Without a loaded save, only proved runs are listed. The remembered combinations are kept in this browser, filed under a scrambled form of your account, and never sent.

A "maybe you" run may be someone else's. The cards show it, labelled, but Next steps never raises a step because of one.

## "A run of yours isn't here?"

Under the list there is a folded box, **A run of yours isn't here?** Type the run's id. The first 8 characters are enough, and you need at least 6. The id is in the run's CSV link on the Leaderboard.

It then says in plain words why the run is or isn't listed:

- It is listed: this browser sent it.
- It is listed as "maybe you": its timezone and gear match.
- It was sent from another browser or site under a name this account doesn't use here.
- It was sent with another timezone, or its gear differs from your save's (it names what differs).
- It starts from a TE above your save's.
- No run on the public board has that id. A hidden run is only listed for the browser that sent it.
- This browser has never sent a run for this account, so nothing can be proved yours.

The usual reason a run is missing: owner codes are per browser and per site. The planner and its beta each keep their own, so runs sent from another computer or the other site only show if they match by gear, timezone and name. The check fetches nothing new. It reads the rows the page already has.

## Dig deeper

Under a result on Fastest (Nearby routes or Exhaustive) and on Highest TE by a date there is a link, **Dig deeper into your plan ›**. It opens My runs, where **Your latest run** shows:

- the routes of your newest search, each with an arrow that opens a timeline: when each stop happens, and for each ascension when each egg reaches its TE, on its first and last shift;
- for Fastest, its other options and charts;
- for Highest TE by a date, its best route for each number of ascensions and its top 50 routes, and the top routes so far while it runs.

Your latest run is per account. It only shows a run made for the account you have loaded. Switch to another account and its own latest run shows, or none. Switch back and yours returns.

Light is not a search (it prices the instant answer's own routes), so it does not appear here. Its results are on the instant answer's rows and the Stronger check's lines. See [[Search nearby]].

## Hidden runs

Every run of yours on the board has **Hide from the public** in its details, here and on the Leaderboard.

- A hidden run stays in My runs, muted and tagged **hidden**. Open it to see **Show again**.
- The **Who sees your runs** box has **Hide all my runs from the public** and **Show all again**, and lists your hidden runs, each with its own **Show again**.
- Only you and the planner's maintainer see a hidden run. Nothing is deleted.
- You can still download a hidden run's CSV from here. The browser fetches it with its code.

The Who sees your runs box only appears when this browser holds the code for the account. Without the code, nothing could prove the runs are yours, so they can't be hidden from here.

## What is public and what is only yours

- **Public:** your runs on the board and their CSVs, while they are not hidden. Anyone can see those on the Leaderboard.
- **Only on this browser:** Saved on this computer, Not sent yet, Your latest run, your remembered setup (the Your hours card), the remembered gear and timezone combinations, and the "you" and "maybe you" tags. The summary and the "isn't here?" check are worked out in your browser.
- **Only you and the maintainer:** hidden runs.

Your player ID is not sent to the board. It only picks which of this browser's codes to ask with; it is scrambled on your computer and never sent. See [[Privacy and security]].

## See also

- [[Leaderboard]]
- [[Getting started]]
- [[Highest TE by a date]]
- [[Search nearby]]
- [[Privacy and security]]
- [[Home]]
