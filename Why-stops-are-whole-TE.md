# Why stops are whole TE

Every stop the planner tries is a whole number of Truth Eggs, because stopping short of a TE always cost more than it saved in testing, while waiting a few hours past a stop can sometimes help a little.

## What a stop is

A **stop** is the TE at which you ascend. The planner only tries whole numbers: 250, 251, 252, never 250.6. When a route reaches a stop, the searches prestige at once. The [[Instant answer]] starts each fresh ascension on the next whole hour (with Awake hours set, the first whole hour from which its opening fits inside them).

Players often ask about two other ideas:

- **Stop short:** prestige a little before the next whole TE, so the next build starts sooner.
- **Wait past the stop:** keep the old farm laying until the last useful moment, then prestige, so the new build starts right at the Research Sale. The extra eggs are not lost: partial progress toward the next TE carries over, egg by egg.

Both were tested.

## What carries over when you ascend

- **Your eggs delivered, for each egg.** These carry over exactly, including the part toward that egg's next TE. The next time you lay that egg, its next TE comes sooner.
- **Your whole TE.** Only the TE you have actually passed.
- **Not the farm.** Chickens, research, habs, vehicles and money start again from one chicken.

So eggs laid past a whole TE are never wasted. But they only make a later TE cheaper. They do not make the next build any stronger.

## Why a whole TE matters so much

On the Path of Virtue, your earnings and your internal hatchery rate are each multiplied by 1.1 for every **whole** TE you hold. Part of a TE counts for nothing here.

A build that starts at 250.99 TE earns like a 250 build: about 10% less money, all build long, than a 251 build. That loss is bigger than the hours you save by starting early.

## How it was tested

- **When:** Oct 18, 2026.
- **What:** a test account's Oct 1 save, on a five-ascension route to Egg Day 2027. Prestiging at once, the route ended with 28.14 hours to spare.
- **How:** the planner's own simulator. One prestige was moved at a time, and every later ascension was simulated again and picked its own builds.
- **Waiting past a stop:** from half an hour up to 48 hours, at each of the four prestiges.
- **Stopping short:** 1 to 24 hours before each stop, keeping the partial eggs.
- **Check of the method:** the eggs credited for a wait matched the simulator laying on by itself, at 6 and 24 hours, on every prestige.

This is one route on one account, so treat the sizes as examples, not rules.

## What was found

**Stopping short never helped.**

- Prestiging 1 to 24 hours before a stop cost about 18 to 31 hours of spare at the third and fourth stops, and 1 to 27 hours at the second stop.
- Before the first stop it cost over 100 hours. That ascension was the build-up already in progress, and the build after it was one where earnings matter most.

**Waiting past a stop sometimes helped, by a few hours.**

- The best single wait: 20 hours after the first stop, so the next build started inside Friday's sale. It gave 3.6 more hours of spare.
- Waiting 5 hours after the third stop, so the next build started at the sale, gave 1.9 more hours.
- At the other two prestiges, waiting only lost time.

**It is sharp.**

- Waiting 12 hours instead of 20 after the first stop lost 25.7 hours, because a later prestige then landed on the wrong side of a sale.
- Waits that ran past a Saturday sale end pushed later ascensions back a week, and lost 50 to 120 hours.
- Mid-week, waiting lost time.

**Why waiting can help at all.** A fresh build ends at the end of its last Research Sale (Saturday 9:00 AM Pacific), however early it starts. So the first hours of a new build earn very little, while the old farm is laying at its best. When a stop comes just before a Friday sale, those hours are worth more on the old farm.

## What the planner does

- **It searches whole-TE stops only.** Stopping short lost in every case tested, so a part-TE stop would only make every search bigger for nothing. This is true of the instant answer, Fast, Exact, Custom and [[By Egg Day|Highest TE by a date]]. See [[Searches in detail]].
- **It credits waits your Awake hours force.** If your Awake hours, or a No prestige day set in Setup, make you wait to prestige, the eggs the farm lays meanwhile count toward your next ascension. On a no-prestige day they count only up to the farm's silo time; a wait for Awake hours alone counts in full.
- **Since release 4, it can try waiting on purpose, when asked.** Under a search's result (a Fast or Exact result on Target TE, any result on By Egg Day), a button **Try waiting before each prestige** prices that route with a wait of 1 to 24 hours before each prestige. Until Release 6 the button sat under Check exactly, which is retired. It takes several minutes or more, because it runs the full simulator a few hundred times.
- **It suggests a wait only when it is safe.** A wait must gain more than half an hour, and being 2 hours off either way must cost less than three times the gain. Otherwise it says to prestige as soon as you reach the stop.
- **Set your Awake hours first.** Without them, the waits assume you can shift eggs at any hour. Waits are not added to the bigger searches: trying them at every prestige of every route would multiply the cost many times over.

**Later checks with Awake hours (Oct 18, 2026, the same test account).** These come from the first runs of the wait button's search:

- Priced at any hour, the best waits together gained about 9 hours.
- With the player's Awake hours on, the same idea gained only 44 minutes.
- A wait 2 hours off the best cost 17 to 92 hours.

So, for most players, the advice is:

- Never prestige before a stop.
- Mid-week, prestige as soon as you reach it.
- If a stop comes in the day before a Friday sale, a short wait might gain a few hours. Only a priced check will tell you.

## A related idea: ending a build early

A second test, also Oct 18, 2026, asked whether a build should sometimes end before its last sale and start producing.

- **From about TE 350 (somewhere between 300 and 350 on both test accounts), it can help.** By then every delivery research is bought within 3 to 7 hours. The farm then waits on Curiosity, at about 38% of its peak laying rate, until Friday's sale. Ending the build at that point saved 1 to 3.6 days per ascension in those tests.
- **Below that, it lost.** On the tested Egg Day routes, the build was not finished before the sale. The days on Curiosity were waiting for the discount on research that still raised peak laying. Ending early cost 80 to 570 hours there.
- **It was not added.** It would only help late in a run to 490, and the tables behind the instant answer would all need rebuilding. So it was dropped. Today every build still ends at a sale's end.

These figures are from two test accounts and a grid of start TEs and hours, so they are estimates of the size, not promises.

## See also

- [[Instant answer]]: how routes are priced
- [[Searches in detail]]: how each search walks the stops
- [[By Egg Day|Highest TE by a date]]: Egg Day and other deadlines
- [[FAQ]]
