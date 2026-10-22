Short answers to the questions testers ask most, each checked against the planner's code.

New here? Start with [[Getting started]].

## The instant answer and the checks

### Does the instant answer check every option?

Nearly. It tries a stop at every TE (not every 5th), for 1 up to 12 ascensions, from fresh ascensions simulated ahead of time at every start TE from 120 to 489 and every hour of the week, each with 1, 2 or 3 sale weeks, with and without tier 13. To stay fast it keeps up to 6 unbeaten arrivals at each TE for each number of ascensions, and no route carries on from a stop above TE 360, since builds there already lay at full rate. It uses gear like yours when one has been built, otherwise maxed gear scaled to your delivery rate. A brute-force check of every route up to 4 ascensions found the same best TE. It doesn't try a fourth sale week. More in [[Instant answer]].

### Why does it say there is no instant answer for my account? What is Get a quick estimate?

The instant answer was simulated ahead of time for start TEs from 120 to 489. Below TE 120 (or when no instant answer exists for your TE yet) there is nothing to look up, so the card says "No instant answer below TE 120." or "No instant answer for your TE yet." Everything else still works.

In its place, Highest TE by a date has a **Get a quick estimate (about 10-15 min)** button. It runs a quick scan of 1 to 5 ascensions, then Nearby routes near the scan's best route, held to about 15 minutes on your machine. Stop keeps the best so far. It's a quick estimate: Widen and run again or Exhaustive look further. On Fastest to 490 TE, an **Open Highest TE by a date** button takes you there. See [[Build-up and low-TE accounts]].

### Why is there no Go or Find button on Light?

Light has nothing to start. It runs by itself once Check exactly finishes: it prices the instant answer's routes ascending at once, on your hours, then your own earlier routes for the same target. It never looks for new routes. To search for new ones, press **Search with Fast** under the level bar, and Find appears. See [[Search nearby]].

### Why does the hours setting change the instant answer?

With **Let me pick my hours** on, the instant answer gets a **Works inside my hours** box. Ticked, it keeps only routes where every prestige falls inside your hours, and says which ascension counts have none. Check exactly and Light price routes with your hours whether it's ticked or not: each prestige and egg switch waits for your window, and the farm keeps laying while it waits. Those waits make the times longer. Waiting for your hours also holds the egg shifts inside each ascension, which the instant answer can't see, and that can swap two close routes. So with your hours on, Check exactly and Light also price each count's next-best route, and the better one leads the row; a grey note says when the route the instant answer ranked second won. See [[Instant answer]].

### Why is my Fast result different from the board, or from Single run?

- **Finish date vs length.** The board ranks by the date a plan finishes. A length counts from that plan's own start, so the same route run a day later looks a day shorter.
- **On the hour vs at once.** The instant answer and Check exactly start each fresh ascension on the next whole hour. Searches start it the moment the last one ends. Usually that's under an hour, but next to a sale deadline one route can move by days.
- **Plan start and hours.** A different plan start, or hours and time off, gives different dates.
- **Single run** (Joo's Classic planner, which used to be called Your plan) doesn't plan around your hours yet, and only plans around time off when it was built from a search.

### Why did Single run land days after Egg Day?

Most likely the route came from the instant answer before Check exactly had run. Until then, the instant answer's routes are estimates. **Simulate this plan** opens the route in Single run (Joo's original planner), which simulates every shift on your save its own way, and an unchecked route can finish there days later than the estimate said. On Highest TE by a date, a route that misses the date on your account is exactly what Check exactly catches: it then tries the same stops with a lower last stop. The button now says so itself: until the route is checked, a note under it reads "Instant answer's estimate on standard gear; press Check exactly first", and on a By a date row that misses, "This route misses the date on your account".

What to do:

- Let **Check exactly** finish first. On a computer it runs by itself after the answer appears; on a phone or small machine, press it.
- Then press **Simulate this plan**. After the check it opens the checked route and passes along its legs.
- Single run still doesn't plan around your hours, so with **Let me pick my hours** on its dates can differ from Check exactly's.

See [[Instant answer]].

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

### Does it account for start day and time, and does it try waiting?

**Start time, yes.** Every build is timed to end when the weekly Research Sale ends, so the hour of the week an ascension starts changes how long it takes. That's why the instant answer was simulated for every hour of the week. It starts each ascension on the next whole hour (inside the sale, at once when that ends sooner). Searches start each one the moment the last one ends.

**Waiting on purpose, only when you ask.** Apart from waiting for your own hours when you set them, the instant answer and the searches never hold a prestige back. **Try waiting before each prestige** (after Check exactly) prices waits on request; see the next question. Whether waiting pays was first tested on 3 and 4 Oct 2026, with the simulator on one test account. That is one account and a small sample:

- Waiting 1, 6 or 24 hours before each prestige gave no gain.
- Delaying a prestige while the eggs keep accruing saved at most 0.036 days (under an hour). Moving a prestige off a Friday cost 4 to 7 days.
- Prestiging only on a Thursday or Friday at every ascension, eggs accruing while it waits, was 3.4 hours better over a whole race to 490.
- By weekday, on that account (some figures from the full simulator, the rest from the instant answer's estimates): Thursday or Friday was best, then Friday only, Thursday only, Wednesday, Monday, Tuesday, Saturday, and Sunday last (about 5.6 days behind Thursday or Friday).
- An Egg Day scan: moving the first prestige to a Friday reached the same TE with about 1 day more to spare.

So waiting rarely pays, but the first prestige's day can. To look at your own:

- **Science › When should I start?** prices one route from every hour of the next week. The tab is offered only before your first ascension (when your save isn't on virtue yet), for example when coming back after a break. Turn the Science tab on in Setup, or use **When should I start? ›** on [[My runs]], which opens it for that visit.
- **Prestige by (experimental)** says how long your next prestige can wait before you lose a TE. See [[Highest TE by a date]].
- **Try waiting before each prestige** prices a wait of a few hours before each prestige on your own route.

### What does Try waiting before each prestige do, and is it safe?

After Check exactly, the green card has a **Try waiting before each prestige** button. It prices your route with a wait of 1 to 24 hours before each prestige, the old farm laying meanwhile, then the waits together. It takes several minutes or more, so it only runs when you press it. Your stops stay whole TE.

It is built to be safe. It uses the hours in Your setup, and warns if none are set. It suggests a wait only when it gains more than half an hour and being 2 hours off costs less than three times the gain. Otherwise it says "prestige as soon as you reach it" and why. Waits are sharp: on one test save, the best waits gained 44 minutes while a wait 2 hours off cost 17 to 92 hours. Treat a suggestion as a hint. The command line has the same check (`--try-delays`). More on [[Instant answer]].

### What does Prefer fewer ascensions do?

It's a line above the instant answer's rows, **Off** by default. Turned on, the green card leads with the route with the fewest ascensions that is still within your margin of the best:

- **Fastest to 490 TE:** a margin in time (within 12 h, 1 day, 2 days, or custom).
- **Highest TE by a date:** a margin in TE (**same TE**, within 1 TE, 2 TE, or custom). "Same TE" means fewer ascensions with no TE lost.

A line says what it costs and saves, and **Show the fastest instead ›** (or "Show the highest TE instead ›") switches back for now. It only changes which route the card shows, never what is searched or priced. See [[Instant answer]].

### Does it include events?

The weekly Research Sale and the Monday 2× earnings boost, yes. Other game events aren't simulated. Your artifacts stay the same for the whole plan, though in practice you'll craft as you go.

## Running searches

### Why is a run slow?

- **Hidden tab.** A tab in the background runs several times slower, and some browsers freeze background tabs. Keep it in front, or set "When this tab is in the background" in Your setup.
- **Workers.** More isn't always faster: on one 20-thread PC that was measured, 12 workers were as fast as 19.
- **Safari** can't report memory use, so the page can't warn you before it runs short. Use fewer workers for long runs.
- **Box size.** Exhaustive's time follows how many routes are in your boxes.
- **Stopping takes a moment.** After Stop, the routes already started finish first (up to about a minute), and the page says so.

See [[Long runs]].

### Why do I get a warning for a big Exhaustive box?

Because it will take hours. Above 300,000 routes, a note under the estimate gives about how many hours it takes on your computer, and points to the command line, which runs the same search without a browser tab open. Starting a box above 100,000 routes asks first ("Start this big box?"), and above 500,000 it asks a second time ("A very big box"). Cancel starts nothing. The command line asks the same way, and `--yes` skips the questions. Suggest a space keeps its own boxes small, so this is mostly for boxes you type or widen. See [[Exhaustive]].

### Would a graphics card (GPU) make it faster?

Not as things stand. A leg's time is almost all branchy decision logic that needs exact 64-bit numbers, which graphics cards do slowly (and browsers can't use at all). More CPU threads do help. Since release 4, searches also share each ascension's build (through the C3 research phase) across the last stops tried from the same start, which mostly speeds up Highest TE by a date and Exhaustive, with the same results. The reasons and the measurements are on [[Would a GPU make it faster]].

### Why does the planner say my save is old?

The plan starts now, and your farm is caught up from the save's time at its current rate, but only for as long as your silos hold. Past that, the answers won't be accurate. Open Egg, Inc., let it sync, then press **Load latest save** in Your setup or reload the page.

## Your data

### Is my data safe? What is sent?

Your save is fetched from the game's server through a relay and kept in your browser. Nothing goes to the leaderboard unless you tick the box and press a send button, and sends never include your player ID. Results are anonymous unless you fill in **Credit me as**. Details: [[Privacy and security]].

### What is the "Help improve the planner" box?

A box under the tabs that asks once in each browser, after a save is loaded. Its four ticks are sharing choices the site already had: share your runs when you press a share button, send your CSV with them (public), send private diagnostics with them, and keep sharing your checks (private, anonymous). They are all ticked when the box opens; untick any you don't want. It also asks whether to credit you by a name or keep you anonymous.

- **Yes, help improve it** turns on what you ticked, for the account on screen only. All the choices start unticked, and Yes stays off until one is ticked. Another account loaded later is asked with a one-line strip.
- **No thanks** changes nothing, and the box isn't shown again in this browser.
- Nothing goes until you press a button, except the checks you agreed to keep sharing.
- Change or withdraw it any time in Setup › Help improve the planner. Withdrawing stops what is sent from then on (for every account in this browser that said yes in the box; an account that agreed under a share button keeps that choice). What was already sent stays.

Your answer is kept in this browser as `aap.study`. It holds scrambled forms (hashes) of the accounts that answered and the ticks, with no player ID and no name. See [[Privacy and security]].

### Where did the Leaderboard and Science tabs go?

They are off until you turn them on: Setup › How the site shows things › **Show the Leaderboard tab** and **Show the Science tab**. Setup is the floating button on the Auto Planner and My runs. A link to either tab still opens it for that visit. Manual Planner, Auto Planner and My runs always show. See [[Getting started]].

### What does the "older simulator" chip on the Leaderboard mean?

Each run says which simulator priced it. Runs priced before the simulator changed show **older simulator**, and their finish times may differ a little from what this site gives now. **Show runs from older simulators** (on to start with) hides them when you turn it off. See [[Leaderboard]].

### How do I hide or remove my rows?

Press **Hide from the public** on one of your rows (in [[My runs]], or in a run's details on the leaderboard), or **Hide all my runs from the public** on My runs. A hidden row leaves the public board but stays visible to you and the maintainer, and you can show it again. This only works for rows sent from this browser. To remove a row for good, or one sent from another browser, ask Williamthe5thc on Discord. See [[Leaderboard]].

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
- [[My runs]]
- [[Long runs]]
- [[Privacy and security]]
