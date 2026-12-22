# Build-up tracker

The **Build-up tracker** is a folded list on [[My runs]], under Right now's Next step and Next shifts. It lists what to buy in the build-up of the ascension you are in, check-in by check-in, for the route you follow. It was added in Release 7.

## When it shows what

The fold is closed by default. It opens by itself while you are in a build-up, once per account and ascension; after that, if you close it, it stays closed for that ascension. A new ascension opens it again.

The closed fold has one line, for example "47 of 208 check-ins done · next 12:17 PM (in 14 min)". Other states say:

- **No save:** "Load your save to see your build-up here."
- **No route followed:** "Follow a route on Right now and its build-up shows here." If you follow a route for another goal (Egg Day 2027, say), it names that goal and gives a **Show Egg Day 2027** button, which switches Right now to it.
- **Not building:** "Nothing to buy until your next prestige: the build-up list shows while you build."
- **Finishing without buying:** when Right now follows finishing the ascension without buying (see "Keep building or Finish without buying" on [[My runs]]), the tracker says so and points to **Keep building** on Right now.
- **Working:** "Working out your build-up (it can take a few minutes). Right now's shifts still hold meanwhile."
- **Failed:** "The build-up list could not be worked out", with the reason, or "The plan was stopped before it finished." Both have **Try again**.

## Where the list comes from

The list is the simulator's own build-up for the ascension you are in, worked out on your loaded save in the background. It is asked for only while the fold is open and you are building, never during a search. The first plan of an ascension is kept in this browser for the account, tied to the save it came from, so a newer save does not replace it by itself (see "Re-plan from this save" below).

The page does not run the simulator again to make the check-ins. It groups the simulator's buys by their planned times:

- A check-in takes everything due by its time. The next check-in is at least 1 minute later. Nothing is ever earlier than the simulator planned.
- So a buy can move up to about a minute later than planned, and the page assumes it is still affordable then.
- The weekly Research Sale and the Monday 2x earnings event come from the game's calendar (Pacific time), shown in your time zone.
- With Awake hours set, no check-in falls outside them. A sale buy that your hours would push past the sale's end stays where it is, with an amber line: "This sale buy is outside your hours: do it before the sale ends at …".

## The list

Above the days:

- "Now … · your save … (N old). Load a newer save to tick off what you bought."
- "Plan from your save of … · check-ins at least 1 min apart · lines tick themselves from your save; tick the rest by hand."
- The buy rule: "Buys follow Smart Buy, set to 3 sales (the Manual Planner's 70% Return card with its stepper on 3)". The number is the plan's own sale count (1, 2 or 3). A plan that only finishes the ascension, with no buying, has no such line.

Then one section per day, in your time zone. Each day says how many check-ins it has and how many of its lines are done. A day on which the clocks change says so ("clocks go back 1 h at 2:00 AM"). Today and the next day with check-ins start open; other days show only their bold lines, their event lines and the first line not done yet, with **Show all N**.

Each check-in has one line per kind of thing to do, in the order to do it, with its time:

- **Research** is one line, with each research written the way the Manual Planner writes it, from the level before to the level after: "buy Neural Linking (24 → 26), Comfortable Nests (0 → 7), …". Two researches with the same name show their tier first: "Internal Hatchery Expansion (tier 5) (0 → 15)". Research that costs 10 seconds of the farm's income or less (the rule of the opening's cheap sweep) is marked "(cheap sweep)": once at the end of a line that is all sweep, or after each sweep name on a line that mixes both.
- **Shifts, vehicles and trains, habs, silos, the set swap and the prestige** are bold lines of their own. Vehicles bought in one moment through several tiers show only each slot's last vehicle.
- **The set swap** happens only on Humility. A swap the simulator planned on another egg is left out, with a note: "set swap left out: sets are swapped only on Humility". The set worn at the start of a fresh ascension is said on the prestige line.
- **Waiting for the sale:** "wait for the sale: offline until …". When the wait is longer than your silos hold, the line adds what to do, for example "(open the farm once a day; nothing to buy)".
- **Sale starts and ends** are lines of their own. The foot of the list says every sale buy must be done before the sale ends.
- Each check-in's last line ends with how long you are offline until the next one.

Times are 12-hour with am/pm, rounded down to the minute.

## Stages

The list is split into three stages, named in a band where a stage starts ("Focus on ROI from 11:16 AM", with the day when it starts on another day) and in the header ("now: Buying to Tier 13"). Each stage has its own colour, and a key explains them.

- **Buying to Tier 13:** every research buy up to and including the one that unlocks Tier 13, wherever the plan unlocks it. The check-in that holds that buy reads Buying to Tier 13 whatever else it buys. No such stage when Tier 13 is already open at the start or never reached.
- **Focus on ROI:** the research bought for the best return, everything that is neither of the other two.
- **Delivery research:** the unbroken last run of research buys that raise delivery, from no earlier than the start of the sale that holds the last buy.

A check-in with no research (habs, vehicles, silos, shifts, waits, the swap) takes the stage of the one before it, and stages only move forward. A research tier that unlocks shows as a line, and in Compact as a chip with the check-in's time. Compact splits a day by stage.

## The silo trick

Before each Monday 2x earnings event, the tracker checks whether the silo trick fits. The trick: after your last check-in before the event, stay offline until a check-in inside the event, with silos that hold long enough. The cash earned while away is paid at 2x when you come back inside the event. It is wasted if you come online again before the event (the time away is cut), or if the silos run out first.

When it fits, the tracker adds a line such as "last Sunday check-in: collect, then go offline until Mon 10:01 AM (26 h 15 min)" with "27 h of silos, 45 min spare", and a "back online inside the 2x event" line. It keeps 45 minutes of silo time spare.

When it does not fit, an amber line says why, and a strip at the top counts them ("The silo trick does not fit this plan once: see the amber lines"):

- the plan has a check-in inside the stretch you would need to be offline: "No silo trick this week: … Stay with the plan.";
- your silos don't hold long enough: "Your silos hold 9 h: going offline … does not reach … No silo trick this week: check in as planned.";
- your silo time is not known: load your save to plan it.

The simulator itself does not plan the silo trick: its times assume you check in as the list says. See [[Game rules the planner follows]].

## Ticks

Lines tick themselves from your save. Load a newer save and every line whose buys the save already holds is ticked:

- research at or past the planned level, a hab of that tier or better in its slot, a vehicle of that tier or better (a train with enough cars), silos owned, the shifts and prestige you are past, and a set swap when the save wears that set;
- a line partly bought says "3 of 5 bought" in amber, with the bought research names struck through;
- a fully bought line says "bought" in green.

Waits, sale lines, the silo trick and notes never tick themselves.

The save can't tick anything when it is older than the plan's start ("This save is older than the plan's start, so nothing is ticked from it.") or from before the plan's prestige.

Your own box always wins, both ways: tick a line the save doesn't show, or untick one it does. Each box's label says where its tick came from ("from your save", "ticked by you", "unticked by you"). **use save** puts a line back to what the save says. A tap anywhere on a line's words ticks its box.

Ticks are kept in this browser, per account and ascension, under a scrambled form of the account, never the player ID.

## Re-plan from this save

The plan is fixed to the save it came from. When a newer save shows you are off it, an amber strip offers **Re-plan from this save**:

- "You are 2 h 10 min behind this plan." (shown when over 1 hour behind), or
- "Your save has bought things this plan buys later, or not at all: …", naming up to three of them.

Pressing it works out a new plan from the loaded save. The old plan stays on screen meanwhile ("Re-planning… (about half a minute)"; about 33 seconds was measured on the beta site). The new plan replaces the kept one, and your own ticks carry over for lines that are still in it ("This keeps your ticks that still match."). If it fails, the old plan stays and the strip says why.

This is the tracker's own button. Right now has a button with the same name for a route that no longer matches your save (see [[My runs]]).

## After an update

A kept plan worked out by an older version of the page is dropped once and worked out again, from the save loaded when the fold next opens while you build. Your ticks stay; those for lines that are still in the new plan apply again.

## What it does not do yet

- It doesn't replay the farm. The times are the simulator's, grouped into check-ins, so they can be a little optimistic: in the measurements behind the tracker, a replay that waited for each buy to be affordable came out 1.3 to 17.5 minutes later per ascension (median 3.5).
- It follows the simulator's buys, including the build-up's in-place buys, which are not always on the right egg yet. See [[Game rules the planner follows]].
- Nothing from it is saved online. Another device works out its own plan.

## See also

- [[My runs]]
- [[Build-up and low-TE accounts]]
- [[Game rules the planner follows]]
- [[Releases]]

## Changes since Release 10.3 (live as of Release 11.1)

The sections above describe the tracker as it was at Release 10.3. Since then ([[Releases]]):

- **Timing.** The tracker times buying from a played-through run: research is a bit quicker, and habs, vehicles, train cars, silos and artifact swaps count too (Release 10.15). It allows a couple of seconds per research and warns 30 minutes before a sale ends (Release 10.14).
- **Re-timing.** Each newer save re-times the buys you have not made, and the buys in a check-in are listed in the game's research order (Release 10.12).
- **Check-ins.** Missed check-ins fold into one "Due now" list (Release 10.14). Research buys close together are one check-in, so there are fewer of them, with "Next check-in" under Now (Release 11). The "at least 1 minute apart" rule above is the older grouping.
- **Humility ships.** A "send your ships" line at each Humility stop follows the Humility stops choice on [[My runs]].
- After a newer save or an account switch, a plan from a half-loaded farm is no longer kept (Release 10.18).
