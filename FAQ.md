Short answers to the questions testers ask most, each checked against the planner's code.

New here? Start with [[Getting started]].

> **Beta site now, live site soon:** Hide from the public, Light pricing at once, and the hours-filter fix are on the beta site now and are coming to the live site soon. On the live site today, to have rows removed, message Williamthe5thc on Discord.

## The instant answer and the checks

### Does the instant answer check every option?

Nearly. It tries a stop at every TE (not every 5th), for 1 up to 12 ascensions, from fresh ascensions simulated ahead of time at every start TE from 120 to 489 and every hour of the week, each with 1, 2 or 3 sale weeks, with and without tier 13. To stay fast it keeps up to 6 unbeaten arrivals at each TE for each number of ascensions, and no route carries on from a stop above TE 360, since builds there already lay at full rate. It uses gear like yours when one has been built, otherwise maxed gear scaled to your delivery rate. A brute-force check of every route up to 4 ascensions found the same best TE. It doesn't try a fourth sale week. More in [[Instant answer]].

### Why is there no Go or Find button on Light?

Light has nothing to start. It runs by itself once Check exactly finishes: it prices the instant answer's routes ascending at once, on your hours, then your own earlier routes for the same target. It never looks for new routes. To search for new ones, press **Search with Fast** under the level bar, and Find appears. See [[Search nearby]].

### Why does the hours setting change the instant answer?

With **Let me pick my hours** on, the instant answer gets a **Works inside my hours** box. Ticked, it keeps only routes where every prestige falls inside your hours, and says which ascension counts have none. Check exactly and Light price routes with your hours whether it's ticked or not: each prestige and egg switch waits for your window, and the farm keeps laying while it waits. Those waits make the times longer.

### Why is my Fast result different from the board, or from Your plan?

- **Finish date vs length.** The board ranks by the date a plan finishes. A length counts from that plan's own start, so the same route run a day later looks a day shorter.
- **On the hour vs at once.** The instant answer and Check exactly start each fresh ascension on the next whole hour. Searches start it the moment the last one ends. Usually that's under an hour, but next to a sale deadline one route can move by days.
- **Plan start and hours.** A different plan start, or hours and time off, gives different dates.
- **Your plan** doesn't plan around your hours yet, and only plans around time off when it was built from a search.

## Limits and targets

### What are the default limits, and can I remove them?

- The instant answer's **At most N ascensions** starts at "any number of". It counts your current ascension too. Set it back to "any number of" to remove it. Your choice is remembered in this browser.
- Nearby routes' **Fewest ascensions** and **Most ascensions** start at 5 and 8, counted including your final target. You can set Fewest down to 2 and Most up to 12, but there is no "no limit" choice.
- Exhaustive has a minimum gap between stops. It starts at 0, which means no limit.

### Why did plans like "… 428 489 490" disappear from the instant answer?

Those were padded plans: 8 to 10 ascensions that only added a pointless stop just under 490, such as `… 428 489 490` or `414 428 477 489 490`. The route finder no longer continues from a stop above 360 TE (`USEFUL_STOP_MAX = 360` in `src/search/routeFinder.ts`). By about TE 340 a build already lays at its full rate, so one more ascension cannot help, a point Carpet made. A route can still end above 360; it just doesn't carry on from there.

The counts table shows rows up to one count past the best, and **Show more ascension counts** opens the rest. Plans to a 489 target are a separate thing: the Race on the leaderboard shows one target at a time and starts on your own Final target TE, so runs to 489 only show when you pick 489 (or "all") under **Target TE**. See [[Instant answer]] and [[Leaderboard]].

## Strategy

### Why can "one fewer prestige" be the better choice?

Every ascension is a full rebuild, and every build is timed to end when the weekly Research Sale ends (Saturday 9:00 am Pacific). So moving a stop doesn't change the finish smoothly. It forms a sawtooth: a few TE get steadily better, then a jump of about 3 days where a build misses a sale end. An extra prestige pays another rebuild and can land on the wrong side of a sale. A badly timed prestige can cost up to a week. Past about TE 340, a build already lays at full rate, so an extra stop only adds a prestige. Near the end of a route, one TE costs about two days at TE 240-340. More in [[Build-up and low-TE accounts]].

### What does "First ascension" mean?

It's what happens to the ascension you are in now. **Fastest** (the default) tries the others and takes the quickest. **Continue my build-up** finishes the build from where your farm is. **Finish without buying** lays to the first stop without buying anything. **Prestige now** starts fresh. See [[Build-up and low-TE accounts]].

### Does it include events?

The weekly Research Sale and the Monday 2× earnings boost, yes. Other game events aren't simulated. Your artifacts stay the same for the whole plan, though in practice you'll craft as you go.

## Running searches

### Why is a run slow?

- **Hidden tab.** A tab in the background runs several times slower, and some browsers freeze background tabs. Keep it in front, or set "When this tab is in the background" in Your setup.
- **Workers.** More isn't always faster: on one 20-thread PC we measured, 12 workers were as fast as 19.
- **Safari** can't report memory use, so the page can't warn you before it runs short. Use fewer workers for long runs.
- **Box size.** Exhaustive's time follows how many routes are in your boxes.

See [[Long runs]].

### Why does the planner say my save is old?

The plan starts now, and your farm is caught up from the save's time at its current rate, but only for as long as your silos hold. Past that, the answers won't be accurate. Open Egg, Inc., let it sync, then press **Load latest save** in Your setup or reload the page.

## Your data

### Is my data safe? What is sent?

Your save is fetched from the game's server through a relay and kept in your browser. Nothing goes to the leaderboard unless you tick the box and press a send button, and sends never include your player ID. Results are anonymous unless you fill in **Credit me as**. Details: [[Privacy and security]].

### How do I hide or remove my rows?

On the leaderboard, press **Hide from the public** on one of your rows (in My plans, or in a run's details), or **Hide all my runs from the public** on My plans. A hidden row leaves the public board but stays visible to you and the maintainer, and you can show it again. This only works for rows sent from this browser. To remove a row for good, or one sent from another browser, ask Williamthe5thc on Discord. See [[Leaderboard]].

### Where do I find my player ID?

In the game: Settings, then Privacy & Data, at the very bottom. It's case-sensitive. The "Where do I find my ID?" tip under the ID box says the same. Don't post your ID publicly.

## See also

- [[Home]]
- [[Getting started]]
- [[Instant answer]]
- [[Search nearby]]
- [[Exhaustive]]
- [[Highest TE by a date]]
- [[Build-up and low-TE accounts]]
- [[Leaderboard]]
- [[Long runs]]
- [[Privacy and security]]
