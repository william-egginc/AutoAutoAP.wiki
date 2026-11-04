# Game rules the planner follows

Egg, Inc. has rules about where and when things can be done on the Eggs of Virtue. This page lists the ones the maintainer has confirmed, what each means for a plan, and where the planner's simulator does not follow them yet.

## 1. Each purchase happens only on its own egg

| What | Egg |
|---|---|
| Silos | Resilience |
| Habs | Integrity |
| Research | Curiosity |
| Vehicles and train cars | Kindness |
| Artifacts and ships | Humility |

Nothing can be bought on another egg. To buy habs, for example, the farm must first shift to Integrity, which costs soul eggs and starts the farm again from one chicken with no cash.

**What the simulator does.** A fresh ascension follows this rule: each build step shifts to its own egg before it buys (vehicles on Kindness, habs on Integrity, research on Curiosity, silos on Resilience, the delivery set on Humility).

**Where it does not, yet.** Continue my build-up (see [[Build-up and low-TE accounts]]) has a shortcut: a build step whose buys take 30 minutes or less is done on whatever egg the farm is on, without the shift. That covers vehicles, habs, research, train cars and silos. In the game those buys need the shift first, with its soul-egg cost and its reset of cash and chickens. So a build-up's times can be a little too good, and the [[Build-up tracker]] can list a buy on an egg where the game won't allow it. A fix is planned after Release 7.

## 2. One free shift at the start of an ascension

Shifts are counted 0, 1, 2 and so on. An ascension starts at shift 0, on an egg you choose. Going from shift 0 to shift 1 costs soul eggs, like every later shift. A prestige at shift 0 costs nothing and resets it. So a player can shift to Humility, change artifacts, prestige, and start again on another egg (Curiosity, say) without paying for a shift.

**What the simulator does.** Every fresh ascension starts on Curiosity with no shift paid for that start, and puts on the earnings set as it starts. That matches a start on Humility (to swap artifacts) followed by the free move to Curiosity. The counts and prices of the paid shifts follow the shift-cost formula on [[My runs]].

**Where it does not, yet.** The simulator never tries starting on another egg (for example Kindness, to buy vehicles first without a shift). That is an option it doesn't look at, not a wrong price.

## 3. Artifacts change only on Humility

Artifacts (and ships) can be changed only while the farm is on Humility. Artifacts you wear stay in effect on every other egg.

**What the simulator does.** A fresh ascension wears the earnings set from its start, then swaps to the delivery set at its Humility step (H1). Since Release 7, a plan that carries on the ascension you are in keeps the set your save wears until that plan reaches Humility; before, it priced the farm as if it wore the earnings set (or the best delivery set) from the start. So for a save that is off Humility, the times of the ascension you are in can differ from Release 6.

The [[Build-up tracker]] leaves out any set swap the simulator planned on another egg, with a note.

## 4. The silo trick

The weekly 2x earnings event runs from Monday 9:00 am to Tuesday 9:00 am Pacific. Cash earned while you are away is paid at 2x if you come back inside the event. So: make your last check-in on Sunday, then stay offline until a check-in inside Monday's event, with silos that hold long enough to cover the gap. It is wasted if you come online again on Sunday (the time away is cut short), or if the silos run out before you are back (the farm stops laying).

**What the planner does.** The [[Build-up tracker]] advises it: before each 2x event in your build-up it says when to go offline and when to come back, keeping 45 minutes of silo time spare, or says why the trick doesn't fit that week.

**What the simulator does not do.** The simulator does not plan the silo trick. Its times assume you check in as planned, so the trick's gain is not in any finish date.

## 5. A prestige takes about 30 seconds

There is no waiting time between prestiges. A prestige means cycling through the Edible egg to Enlightenment, which takes about 30 seconds, so a player can't prestige instantly. That doesn't matter for planning. The simulator prestiges in 0 seconds.

## Silos while you are away

Your silos are what keep the farm laying while you are away. They run down from your last check-in, and once they run out the farm earns nothing until you open the game.

**Where the simulator does not follow this inside a plan.** The waits inside a planned ascension are not capped by your silos. A plan assumes you check in often enough that the silos never run out. The silo cap is used only to catch your farm up from your save's time to the plan's start. The save-age box on [[My runs]] uses your silo time to say how old is too old.

## See also

- [[Build-up tracker]]
- [[Build-up and low-TE accounts]]
- [[My runs]]
- [[Instant answer]]
- [[FAQ]]
