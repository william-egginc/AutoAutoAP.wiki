# Joo fork: Find a run

A second site, live at <https://egg-joo.williamstest.fyi/>, that runs Joo's own planner unchanged and adds one tab, **Find a run**, with an instant answer and an exact check on Joo's simulator.

## What it is

- **Joo's planner, as Joo ships it.** The Manual Planner and Auto Planner tabs are Joo's current code, including his newer simulator changes from PR #717 (a different opening order, and unlocking Tier 12 during the build if it isn't already). The code is the `joo-fork` branch of the AutoAutoAP repository on GitHub.
- **Plus Find a run.** A third tab that gives an instant answer for your save: the best route for each number of ascensions, in seconds.
- **Plus Saved runs.** A list at the top of the Auto Planner tab with the routes you saved from Find a run.

It is for players who want Joo's planner and its results, with a quick way to pick the stops. The main planner at <https://egg.williamstest.fyi/> has the full set of searches. Find a run links to it under "Want to dive deeper?".

## How it differs from the main planner

**A different simulator.** The main planner's Single run is Joo's planner with a few marked edits around it (see [[Single run vs Joos Auto AP]]). Since Oct 21, 2026 the main planner also runs Joo's newer code, but with those edits (its opening, for example, takes PR #717's rounds by default). So the two sites can give different times for the same route.

**Different inputs can matter more.** On Oct 18, 2026, a test account's route came out about three months apart on the two sites. The cause was the inputs, not the code: one run started from the TE already claimed, leaving out the TE still waiting to be claimed. Given the same inputs, the two simulators finished within about two minutes of each other. If the sites disagree, check the start TE and the save's time first.

**Its own instant answer.** Find a run's routes come from a precomputed table built for maxed gear, from TE 75 to TE 339. Spot checks of 51 of its cells, across that range and at five hours of the week, matched Joo's simulator exactly (Oct 19, 2026). Your own delivery rate is scaled in, as on the main planner's [[Instant answer]].

## What it shares with the main planner

- The idea of the instant answer: a route for each number of ascensions, priced from a table, then checked on the full simulator.
- The first ascension: whichever is sooner, finishing your current ascension without buying anything, or a fresh start.
- Notes when your save is old, and when it is older than your silos hold.
- A note when your gear is not the table's: below about TE 340, the answer can be a few percent off either way.
- The calendar file and Google Calendar links for your next shifts.

## What it does not have

- **No hours or time off.** Every route is "any hour": each ascension starts on the next whole hour after the last one ends, day or night. Joo's planner does not plan around playing hours yet.
- **Filters are coming.** The Filters box (number of ascensions, no starts between 10:00 PM and 5:00 AM, dates to avoid, gear) is shown but switched off until Joo's planner supports playing hours.
- **No searches beyond the instant answer.** No Fast, Exact or Custom search, no Prestige by, and no Try waiting before each prestige.
- **No leaderboard.** The site sends nothing to the main planner's Leaderboard and reads nothing from it.
- **No answer outside the table.** Below TE 75 or above TE 339 the card says there is no instant answer yet. The Auto Planner tab still works as always.

## How to use it

1. **Load your save** with your player ID, as on Joo's planner.
2. **Open Find a run** (the third tab).
3. **Pick a goal** under "I want to…": **Reach 490 TE**, or **Get the most TE by a date**. The date starts on Egg Day. The deadline is 9:00 AM that day, in your time zone.
4. **Check the setup line.** It says how old your save is, and that the setup is any hour with no time off. **Edit setup** opens Joo's own form on the Auto Planner tab (start time, time zone).
5. **Read the rows.** Each row is one number of ascensions: the route, when it finishes (or the TE it reaches by your date), and how far it is behind the best row. The times are estimates until you check a route exactly.
6. **Open a row** to see each ascension's start and end.
7. **Press Check exactly** (Find a run's own button; the main planner retired its Check exactly in Release 6) to run Joo's own simulator on that route. It takes about a minute on a computer and a few minutes on a phone (keep the page open). The estimates are then replaced by exact times, with the instant answer's estimate and the difference shown beside them. The first ascension uses the row's build. Later ones use Joo's pick, the fastest build. In one browser test on Oct 19, 2026, the result matched Joo's own Auto Planner to the second on all four ascensions.
8. **Pick what to do next:**
   - **Import into the planner** puts the route into Joo's Target TE boxes on the Auto Planner tab and runs it there.
   - **Save this plan** adds it to Saved runs.
   - **Add shifts to calendar** offers a .ics file (with a 10-minute alert) or Google Calendar links. It runs the exact check first if needed. Only the current ascension's shifts are included, because later ones move as you play.

## Saved runs

- At the top of the Auto Planner tab, kept in this browser only, for this account. Up to 50.
- Each entry shows the goal, the route and its times, marked estimate or exact. Once a route has been checked exactly, it also shows your next shift.
- **Open in the planner** runs the route in Joo's Auto Planner. **Delete** and **Clear all** ask you to tap twice.

## See also

- [[Single run vs Joos Auto AP]]: what the main planner adds to Joo's planner
- [[Instant answer]]: how the instant answer is built
- [[Home]]
