# Build-up and low-TE accounts

This page covers how the planner handles the ascension you're part-way through, and what it does for accounts that can't buy their habs quickly (most of them below TE 120), including the quick estimate when there is no instant answer.

## Your first ascension

Your first ascension starts from the farm you have now, so it's worked out from your save, not looked up. Your setup offers four choices.

### Fastest (the default)

Fastest works out all three ways to finish: keep building from where your farm is, stop buying and just lay, or prestige now. It takes whichever reaches the first stop sooner. A tie goes to prestiging now over the build-up, and just laying has to be strictly sooner to win.

Your setup starts on this one, and the [[Instant answer]] and the searches all read the same setting. So unless you pick another, they all assume Fastest.

### Continue my build-up

Continue my build-up finishes the standard build from where your farm is. It was added on 10 Oct 2026, and Joo's Classic planner doesn't have it.

- Each build step buys toward a goal: research maxed, every hab a Chicken Universe, every vehicle slot a full hyperloop, enough silos. What your farm already owns isn't bought again.
- A step whose purchases you can afford within half an hour is done where you are, without switching eggs. In the game a shift resets your chickens and cash, so this skips a shift you don't need.
- A step that would take longer runs exactly as a fresh build runs it, shift and all.
- The opening research step only runs if your farm hasn't bought a hab or a vehicle yet.
- Then the sale-timed buying carries on as usual.

If just laying from here is sooner (your build is already done), it does that instead.

### Finish without buying

This is Joo's "Continue Asc.". The farm stays as it is and lays its way to the first stop at today's rate, with no more purchases. That's fine when your build is done and slow when it's half done.

- If that finishes within a week, it is taken outright.
- After a week, a fresh start that is strictly faster still wins.
- Past about six months (183 days) on one farm, it isn't used at all.

### Prestige now

The first ascension is a fresh build straight away. Finishing the current one is never considered.

### Why it matters

On a test account part-way through a build (10 Oct 2026), the first ascension took:

- **70.1 days** continuing the build-up;
- **72.4 days** prestiging now;
- **86.5 days** finishing without buying.

By Egg Day that was TE 248 with the build-up against 247 prestiging now. These are full-simulator numbers from one account.

### How the instant answer handles it

The instant answer uses the same setting. Finishing your current ascension (with or without the build-up) is simulated from your save on a background worker, which takes a few seconds. It only simulates the build-up when your setting is Fastest or Continue my build-up and your save has a farm. A fresh first ascension is looked up and moved onto your real egg counts. Every later ascension is a fresh one the instant answer already has. On one check of the test account, the first ascension came out the same in the instant answer and the full simulator (47.34 days), and the whole route within 0.7 hours.

### Plans that start later

A plan that starts more than an hour from now has no ascension to continue, so it's priced as a fresh build, as Single run (Joo's Classic planner) does.

### A first ascension of 0 days

If your save is older than the plan start, the planner catches your farm up to the plan start. Sometimes the ascension you're in has already passed its first stop by then, so continuing it takes 0 days. Since 15 Oct 2026 the leaderboard accepts a run like that. Before, it quarantined such a send (stored privately, not shown) as "a leg takes no time". Only the first ascension, and only when it continues the one under way, may be 0 days.

## Accounts that can't max their habs quickly

### The problem

Some accounts don't earn enough yet to buy their habs quickly. A fresh build reaches the Integrity shift (where it buys habs), shipping almost nothing, and sits there saving up. A healthy account is through that in under an hour. Accounts that stall can sit there for days, months, or longer. This happens most below TE 120, but weak gear can cause it higher up too.

### What the planner does: Joo's opening and rounds

Since 21 Oct 2026 the planner runs Joo's latest planner. Every fresh build, at any TE, starts with one pass of:

1. research (about 30 minutes),
2. vehicles,
3. habs, capped at 4 hours.

If every hab is a Chicken Universe after that, the build carries on as usual. If not, the build keeps going in rounds of research, vehicles and habs (each hab step capped at 4 hours) until every hab is maxed. The 10th round's hab step has no cap, so the opening always ends with every hab maxed. A step in a round that would buy nothing is skipped.

These rounds come from a change Joo made to his planner (PR 717). Joo also wrote a second way to finish the opening, which tries eight two-round openings and keeps the best. The site uses the rounds by default, because on one maxed-gear test start at TE 75 they reached TE 120 about 12 days sooner. On other starts tested the two came out close.

For every build, at any TE, the fleet research, vehicle and silo steps after the opening are skipped when they would buy nothing. Tier 12 research is unlocked during the sale-timed buying if it wasn't already.

This applies wherever the simulator runs on this site: Single run, Nearby routes, Exhaustive, Check exactly, and Continue my build-up (when its hab step can't max the habs in 4 hours, it carries on with the same rounds).

**Before 21 Oct 2026** the rounds were used only for a fresh build below TE 120 whose hab step would take more than 4 hours. Builds at TE 120 or above, and builds that didn't stall, ran the older opening with an uncapped hab step, so a weak-gear build above TE 120 could still sit on Integrity for a long time.

### What is different from higher-TE accounts

- **No instant answer below TE 120.** The instant answer starts at TE 120, so the card says "No instant answer below TE 120." and offers a quick estimate instead (next section). The searches still work. On Fastest to 490 TE, Nearby routes starts from a route spaced out from your TE, or one you type. Exhaustive works on the boxes you set. The Prestige by line needs the instant answer, so it doesn't show either.
- **A note when your opening needs rounds.** The instant answer area says your fresh ascension goes round research, vehicles and habs some number of times, and about how long before its habs are maxed. The instant answer's ascensions use the standard opening, so their dates for those ascensions are rough. Check exactly prices the rounds. This note can show at any TE.
- **Each ascension decides for itself.** The opening is decided per fresh build, from that build's own start. Once a later ascension can max its habs in one pass, it opens with one pass.
- **The Integrity check reads differently.** When the rounds are used, they replace the long wait, so there's usually no stall warning. If all 10 rounds are needed, the last round's wait is what's measured.
- **Instant answers built before 21 Oct 2026.** Until they are rebuilt with the new simulator, the instant answer carries a notice that it was "built with simulator 2026-10-13-lowte-gate", so its routes and dates may be a little off. Check exactly confirms them with the current simulator.

### Get a quick estimate

Where the instant answer would be, Highest TE by a date shows a **Get a quick estimate (about 10-15 min)** button. Pick a date, then press it. It runs a quick scan of 1 to 5 ascensions, then Nearby routes near the scan's best route, and widens a box once by itself if the best sits on its edge and time is left. The whole thing is held to about 15 minutes on your machine, and **Stop and keep the best** ends it early with the best route so far. The result is marked "This is a quick estimate", with **Widen and run again** or Exhaustive to look further.

On Fastest to 490 TE the card points to it: "The quick estimate is on Highest TE by a date", with an **Open Highest TE by a date** button.

Why it exists: on one low-TE player's search, every early stop of the best route sat on the low edge of its box, so the real best was outside every box. The quick scan places the boxes around real routes first. Tested on one save lowered to TE 90, 100 and 115 (Egg Day, 5 workers), it took about 12 minutes.

If you then open Exhaustive there, Suggest a space centres the box on the quick estimate's best route and never builds more than 20,000 sets of early stops. Before this, a suggested box on a low-TE account could run to millions of routes without a warning. Big boxes now also ask before they start (see [[Exhaustive]]).

### What the planner will and won't do

It will:

- plan ascensions that can't max their habs in one pass with Joo's opening rounds, in Single run and every search, at any TE;
- give a quick estimate (about 15 minutes) by a date when there is no instant answer;
- warn you when a fresh ascension stalls on Integrity for over an hour, with its times including that wait;
- tell you plainly when an account can't be planned yet.

It won't:

- give an instant answer, or a Prestige by line, for a start below TE 120;
- show routes when a fresh ascension would sit on the Integrity shift for over a week. Every date would be that wait and not a plan. It shows your Clothed TE against the roughly 225 that accounts get through at, and what raises it: Truth Eggs, or a stronger earnings set (totem, ankh, necklace and their stones).

If a search finds no route that finishes at all, it says so ("No route in this space finishes"). It says the usual cause is earnings, and that a different space won't fix it.

## See also

- [[Instant answer]]
- [[Getting started]]
- [[Search nearby]]
- [[Exhaustive]]
- [[Highest TE by a date]]
- [[FAQ]]
