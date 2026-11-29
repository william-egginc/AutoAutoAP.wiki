# Ascension planner wiki

A planner for Egg, Inc. virtue ascensions, with searches that look for the fastest route to a Truth Egg (TE) target. This wiki explains how it works in more detail than the site does.

It is an unofficial fan tool, built on **Joo's Auto Ascension Planner** and the **wasmegg tools**. It is not affiliated with, or endorsed by, Auxbrain, the makers of Egg, Inc. The maintainer is **Williamthe5thc** (Discord).

## What it does

You reach a TE target by ascending at a stop, prestiging, ascending at a higher one, and so on. A **route** is that list of stops, like `195 219 248 286 327 490`. Two routes to the same target can finish days apart, so the choice of stops matters.

The planner gives you:

- **Target TE**: the stops that get you to your target soonest;
- **By Egg Day**: how much TE you can have by a date, such as Egg Day;
- on both, an **instant answer**: a fast estimate of the best routes for your save, in seconds;
- under it, one **Search** card that prices routes with the full simulator on your save. Pick **Fast** (a search near the instant answer's route, usually close to the best), **Exact** (a wider one, a second opinion) or **Custom** (every route in boxes you set, when you want an answer that is proven inside them), then press **Run** (the button reads Run Fast, Run Exact or Run Custom). Tick **Send the result to the Leaderboard when it finishes** to share the result;
- **Follow this route**: [[My runs]] keeps the route you follow and, when the planner's server is reachable, saves it online so your other devices see it. Right now on My runs shows your **Next step** and **Next shifts**, worked out on your loaded save, and the [[Build-up tracker]] lists what to buy in your build-up, check-in by check-in.

Everything runs in your browser. Nothing goes to the Leaderboard until you agree and press a button. Your Setup and sharing choices are saved online under a code made from your player ID, so another device shows them (see [[Privacy and security]]).

## The tabs

Names on the page: since Release 9.1 the page calls the two goals **Target TE** (this wiki's older name is "Fastest to 490 TE") and **By Egg Day** (the older name is "Highest TE by a date", still the name of its wiki page), and writes Instant Answer and My Runs with capitals. They are the same screens. This wiki now uses the page's names; the by-date goal's wiki page keeps its old address (Highest TE by a date), and older Releases entries use the names of their day.


**Manual Planner** and **Auto Planner** (Target TE, By Egg Day, Single run) always show. **My runs** shows once the account has something on it, such as a route you follow or a saved answer. **Leaderboard** and **Science** are off until you turn them on in Setup › How the site shows things. A link to either still opens it for that visit. See [[Getting started]].

## Start here

- [[Getting started]]: load a save, set your Awake hours, Time off and No prestige days, find the screens.
- [[Instant answer]]: how the instant answer is built, what it leaves out, and why a search can still beat it.
- [[FAQ]]: short answers to the questions testers ask most.

## All pages

| Page | What it covers |
|---|---|
| [[Releases]] | What's new: each release, newest first |
| [[Getting started]] | Loading a save, the tabs and which ones show, Help improve the planner, Setup |
| [[Instant answer]] | How it works, what it does not model, no-prestige days, and pricing a route on your account |
| [[Fast and Exact|Search nearby]] | The Search card: Fast and Exact, and what each finds |
| [[Why stops are whole TE]] | Why stops are whole TE, waiting before a prestige, and ending a build early |
| [[Custom|Exhaustive]] | Custom: boxes, cost, and what it proves |
| [[By Egg Day|Highest TE by a date]] | The by-date screen, its search, and Prestige by (experimental) |
| [[Build-up and low-TE accounts]] | Continue my build-up, Finish without buying, low-TE starts |
| [[Single run vs Joos Auto AP]] | What Single run adds to Joo's Auto Ascension Planner, and what it does not do |
| [[Leaderboard]] | The Leaderboard tab (turned on in Setup), what a public row shows, simulator labels, sending runs, CSVs, Hide from the public |
| [[Build-up tracker]] | My runs' list of what to buy in your build-up: check-ins, ticks from your save, the silo trick, Re-plan from this save |
| [[Game rules the planner follows]] | The game's rules on eggs, shifts, artifacts and the silo trick, and where the simulator doesn't follow them yet |
| [[My runs]] | Where you are now: a switch between your goals, the route you follow (saved online, with Earlier versions and Restore), Next step and Next shifts, the full timeline, hours ahead or behind, Building or Producing, your eggs, saved answers with How sure; then all your runs, filters, "maybe you", hidden runs |
| [[Mission optimizer]] | The rocket planner in the Manual Planner, its awake-hours answer, and the My runs row for your Humility stop |
| [[Long runs]] | Workers, memory, hidden tabs, carry-on, the phone watch |
| [[Would a GPU make it faster]] | Why graphics cards don't fit, and what does speed things up |
| [[Privacy and security]] | What stays on your computer, what is sent, Help improve the planner, retention |
| [[FAQ]] | Common questions |
| [[Joo fork Find a run]] | The Joo fork site: Joo's planner plus Find a run, that site's own Check exactly, and Saved runs |
| [[Technical overview]] | How it is built: architecture, tables, searches, reliability, the planner's server, upstream sync |

## About the numbers

Where this wiki gives a time or a result, it says how it was measured. Most figures come from players' runs so far, and the samples are small. The planner's Science tab (How it works; turn the tab on in Setup) holds the dated checks, and `FOR_MATH_NERDS.md` in the repository has the search math.

## Links

- The planner: <https://egg.williamstest.fyi/>
- Source: <https://github.com/william-egginc/AutoAutoAP>
- Upstream: <https://github.com/wasmegg-carpet/egg>
- Report a problem: see `/.well-known/security.txt` on the site, or open a GitHub issue.
