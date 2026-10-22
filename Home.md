# Ascension planner wiki

A planner for Egg, Inc. virtue ascensions, with searches that look for the fastest route to a Truth Egg (TE) target. This wiki explains how it works in more detail than the site does.

It is an unofficial fan tool, built on **Joo's Auto Ascension Planner** and the **wasmegg tools**. It is not affiliated with, or endorsed by, Auxbrain, the makers of Egg, Inc. The maintainer is **Williamthe5thc** (Discord).

## What it does

You reach a TE target by ascending at a stop, prestiging, ascending at a higher one, and so on. A **route** is that list of stops, like `195 219 248 286 327 490`. Two routes to the same target can finish about twelve days apart on a plan that runs roughly two years, so the choice of stops matters.

The planner gives you:

- an **instant answer**: a fast estimate of the best routes for your save, in seconds;
- **Check exactly**: the full simulator priced on your save, to confirm it;
- a **Stronger check** (Light, Fast, Exact, Very high) that looks near the instant answer for something faster;
- **Exhaustive**: every route in boxes you set, when you want an answer that is proven inside them;
- **Highest TE by a date**: how much TE you can have by a date, such as Egg Day.

Everything runs in your browser. Nothing goes to the leaderboard until you agree and press a button.

## The tabs

**Manual Planner**, **Auto Planner** (Single run, Fastest to 490 TE, Highest TE by a date, and a shortcut to My runs) and **My runs** always show. **Leaderboard** and **Science** are off until you turn them on in Setup › How the site shows things. A link to either still opens it for that visit. See [[Getting started]].

## Start here

- [[Getting started]]: load a save, set up your hours, find the screens.
- [[Instant answer]]: how the instant answer is built, what it leaves out, and why a search can still beat it.
- [[FAQ]]: short answers to the questions testers ask most.

## All pages

| Page | What it covers |
|---|---|
| [[Releases]] | What's new: each release, newest first |
| [[Getting started]] | Loading a save, the tabs and which ones show, Help improve the planner, Your setup |
| [[Instant answer]] | How it works, Check exactly, what it does not model |
| [[Search nearby]] | Light, Fast, Exact, Very high, and what each finds |
| [[Why stops are whole TE]] | Why stops are whole TE, waiting before a prestige, and ending a build early |
| [[Exhaustive]] | Boxes, cost, and what it proves |
| [[Highest TE by a date]] | The by-date screen and Prestige by (experimental) |
| [[Build-up and low-TE accounts]] | Continue my build-up, Finish without buying, low-TE starts |
| [[Single run vs Joos Auto AP]] | What Single run adds to Joo's Auto Ascension Planner, and what it does not do |
| [[Leaderboard]] | The Leaderboard tab (turned on in Setup), what a public row shows, simulator labels, sending runs, CSVs, Hide from the public |
| [[My runs]] | Where you are now: a switch between your goals, the route you follow, your next shifts with calendar reminders, hours ahead or behind, Building or Producing, your eggs, saved answers with How sure; then all your runs, filters, "maybe you", hidden runs |
| [[Long runs]] | Workers, memory, hidden tabs, carry-on, the phone watch |
| [[Would a GPU make it faster]] | Why graphics cards don't fit, and what does speed things up |
| [[Privacy and security]] | What stays on your computer, what is sent, Help improve the planner, retention |
| [[FAQ]] | Common questions |
| [[Joo fork Find a run]] | The Joo fork site: Joo's planner plus Find a run, Check exactly and Saved runs |
| [[Technical overview]] | How it is built: architecture, tables, searches, reliability, the collector, upstream sync |

## About the numbers

Where this wiki gives a time or a result, it says how it was measured. Most figures come from players' runs so far, and the samples are small. The planner's Science tab (How it works; turn the tab on in Setup) holds the dated checks, and `FOR_MATH_NERDS.md` in the repository has the search math.

## Links

- The planner: <https://egg.williamstest.fyi/>
- Source: <https://github.com/william-egginc/AutoAutoAP>
- Upstream: <https://github.com/wasmegg-carpet/egg>
- Report a problem: see `/.well-known/security.txt` on the site, or open a GitHub issue.
