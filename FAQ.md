Short answers to the questions testers ask most, each checked against the planner's code.

New here? Start with [[Getting started]].

## The instant answer and the searches

### Does the instant answer check every option?

Nearly. It tries a stop at every TE (not every 5th), for 1 up to 12 ascensions, from fresh ascensions simulated ahead of time at every start TE from 120 to 489 and every hour of the week, each with 1, 2 or 3 sale weeks, with and without tier 13. To stay fast it keeps up to 6 unbeaten arrivals at each TE for each number of ascensions, and no route carries on from a stop above TE 360, since builds there already lay at full rate. It uses gear like yours when one has been built, otherwise maxed gear scaled to your delivery rate. A brute-force check of every route up to 4 ascensions found the same best TE. It doesn't try a fourth sale week. More in [[Instant answer]].

### Whose gear is the instant answer built for?

It takes the first that fits: a table built for gear exactly like yours; else, since Release 10, the closest of the tables built for 13 delivery sets (metronome, compass and gusset), moved to your gear, which it names on the card; else the fully maxed answer moved to your gear. The closest table is the one whose gear is nearest yours among those that cover your TE, and the next closest takes over above its last TE. See [[Instant answer]] and [[Releases]].

### What is "Tell the maintainer which table answered"?

A tick in Setup › Sharing, on to start (since Release 10.1). When the instant answer is worked out, your browser tells the planner's maintainer which kind of table answered (yours, one for your gear, your delivery set's, or the main one), which delivery set it was, your delivery set, whether no table exists for your set, your TE range (such as 150-199), and the app version. At most once a day per browser for each answer. No code for your account, never your player ID or your save. Only daily counts are kept, never shown publicly, to help build the tables people need. It is not sent if your browser sends Global Privacy Control or Do Not Track, and your tick is saved online with your other choices, so another device you enter your ID on starts with the same answer. Untick it to stop; Withdraw and No thanks on the first-visit banner turn it off too. The artifact and stone details are separate, under **Share my search results**, and need your yes. See [[Privacy and security]].

### Why does it say there is no instant answer for my account? What is Get a quick estimate?

The instant answer was simulated ahead of time for start TEs from 120 to 489 (from 75 for the delivery sets listed under Release 10 on [[Releases]]). Below the lowest TE a table covers for you (or when no instant answer exists for your TE yet) there is nothing to look up, so the card says "No instant answer below TE 120." or "No instant answer for your TE yet." Everything else still works.

In its place, By Egg Day has a **Get a quick estimate (about 10-15 min)** button. It runs a quick scan of 1 to 5 ascensions, then a Fast search near the scan's best route, held to about 15 minutes on your machine. Stop keeps the best so far. It's a quick estimate: Widen and run again or Custom look further. On Target TE, an **Open By Egg Day** button takes you there. See [[Build-up and low-TE accounts]].

### Where did Check exactly, Light and the level bar go?

They were replaced on Oct 22 and 23, 2026. The instant answer now shows its own estimate only, and its numbers never change by themselves. Under it is one **Search** card with three choices: **Fast**, **Exact** and **Custom**. Pick one and press **Run** (it reads Run Fast, Run Exact or Run Custom); nothing runs by itself. Find and submit is gone too: tick **Send the result to the Leaderboard when it finishes** under Run instead. Fast and Exact search the routes near the instant answer's (Exact more widely), and Custom (once called Exhaustive) tries every route in boxes you set. Once a search has a result for the same goal, the instant answer points to it ("Fast found … See it ↓").

- To price the instant answer's own route on your account, run **Fast**: it starts from that route.
- On Fastest, after a search, an amber note can offer **Price this route** for an instant-answer route with another number of ascensions. It puts that route in Custom's first box; press **Run Custom** to price it.
- Very high is switched off. Older runs may still say "This run used Exact (wider)." (Very high), "Instant answer" (Light) or "simulator check" (Check exactly).

See [[Fast and Exact|Search nearby]] and [[Custom|Exhaustive]].

### What are Awake hours, No prestige days and Time off?

Setup has three kinds of "not now", one name each:

- **Awake hours.** You are on the virtue farm but can shift or prestige only inside these hours (a daily window and the days you play). A shift or prestige that falls outside waits for your next hour, and the farm keeps laying meanwhile, so the TE it reaches counts.
- **No prestige days.** Days you stay on the virtue farm but won't prestige (press **Add days**). Egg shifts still happen. A prestige that would land on one waits for the next allowed time (inside your Awake hours, if you set them), and the farm keeps laying until its silos run out.
- **Time off.** Days off the virtue farm, on the home farm (Egg Day is the usual one). Nothing is earned on virtue while you are away: the ascension in progress ends when the time off starts, keeping its TE, and coming back is a complete rebuild.

The instant answer keeps Awake hours and No prestige days, but not Time off; Fast, Exact and Custom price all three. The "Prestige by" line doesn't know No prestige days, and Single run doesn't plan around Awake hours or No prestige days yet. All three are remembered for each account in this browser, and saved online with your Setup, so another device shows them (see "Are my Setup and choices saved online?" below). See [[Getting started]].

### Why do Awake hours change the instant answer?

With Awake hours set, the instant answer gets a **Works inside my awake hours** box, ticked by default (once you untick it, it stays unticked). Ticked, each prestige waits for your Awake hours and the times shown include the wait; with your shifts waiting for them too (the default), the egg shifts inside each ascension wait as well. Those waits make the times longer. A stop reached late in your day can wait for the next morning. When an ascension's first shifts take longer than your Awake hours last, the card says the answer is less certain. Fast, Exact and Custom simulate every wait in full, so run one when routes are close. See [[Instant answer]].

### Why is my Fast result different from the Leaderboard, or from Single run?

- **Finish date vs length.** The Leaderboard ranks by the date a plan finishes. A length counts from that plan's own start, so the same route run a day later looks a day shorter.
- **On the hour vs at once.** The instant answer starts each fresh ascension on the next whole hour. Searches start it the moment the last one ends. Usually that's under an hour, but next to a sale deadline one route can move by days.
- **Plan start, Awake hours, No prestige days and Time off.** A different plan start, or different settings for these, gives different dates.
- **Single run** (Joo's Classic planner, which used to be called Your plan) doesn't plan around Awake hours or No prestige days yet, and only plans around Time off when it was built from a search.

### Why did Single run land days after Egg Day?

Most likely the route came from the instant answer. Its routes are estimates, worked out ahead of time. **Simulate this plan** opens the route in Single run (Joo's original planner), which simulates every shift on your save its own way, and an estimate can finish there days later than the card said. On By Egg Day, a route can even miss the date on your account.

What to do:

- Run **Fast** (or Exact or Custom) first. It prices routes with the full simulator on your save, and its result is the number to plan around.
- Then open the result in Single run with **Simulate this plan** on the result card.
- Single run still doesn't plan around Awake hours or No prestige days, so with those set its dates can differ from the search's.

Until Release 6, a **Check exactly** button priced the instant answer's rows first and a note under Simulate this plan said when a route was only an estimate. Both are gone. See [[Instant answer]].

## Limits and targets

### What are the default limits, and can they be removed?

- The instant answer's **Ascensions from … to …** filter starts blank on both ends, which means any number. Clear a box to remove that end. Your choice is remembered in this browser. (It was "At most N ascensions" until Release 6.)
- Fast and Exact's **Fewest ascensions** and **Most ascensions** (in the Search card's Settings on Fastest) are counted including your final target. Until you set them, they run from 3 to one more than the instant answer's count; with no instant answer, 5 and 8. On Fastest you can set Fewest down to 2 and Most up to 12, but there is no "no limit" choice. By Egg Day's Fast and Exact have the same kind of range, with **Use the instant answer's range** to follow it again.
- Custom has a minimum gap between stops. It starts at 0, which means no limit.

### Why did plans like "… 428 489 490" disappear from the instant answer?

Those were padded plans: 8 to 10 ascensions that only added a pointless stop just under 490, such as `… 428 489 490` or `414 428 477 489 490`. The route finder no longer continues from a stop above 360 TE (`USEFUL_STOP_MAX = 360` in `src/search/routeFinder.ts`). By about TE 340 a build already lays at its full rate, so one more ascension cannot help, a point Carpet made. A route can still end above 360; it just doesn't carry on from there.

The counts table shows rows up to one count past the best, and **Show more ascension counts** opens the rest. Plans to a 489 target are a separate thing: the Leaderboard's Target TE tab shows one target at a time and starts on your own Final target TE, so runs to 489 only show when you pick 489 (or "all") under **Target TE**. See [[Instant answer]] and [[Leaderboard]].

## Strategy

### Why can "one fewer prestige" be the better choice?

Every ascension is a full rebuild, and every build is timed to end when the weekly Research Sale ends (Saturday 9:00 AM Pacific). So moving a stop doesn't change the finish smoothly. It forms a sawtooth: a few TE get steadily better, then a jump of about 3 days where a build misses a sale end. An extra prestige pays another rebuild and can land on the wrong side of a sale. A badly timed prestige can cost up to a week. Past about TE 340, a build already lays at full rate, so an extra stop only adds a prestige. Near the end of a route, one TE costs about two days at TE 240-340. More in [[Build-up and low-TE accounts]].

### What does "First ascension" mean?

It's what happens to the ascension you are in now. **Soonest** (the default; formerly called Fastest) tries the others and takes the quickest. **Continue my build-up** finishes the build from where your farm is. **Finish without buying** lays to the first stop without buying anything. **Prestige now** starts fresh. Since Release 7 a build-up that would buy nothing is never used, and a build-up must be strictly sooner than finishing without buying to win. See [[Build-up and low-TE accounts]].

On [[My runs]], when your save's build isn't finished and building on would end the ascension later than just laying, Right now asks you to pick **Keep building** or **Finish without buying**. It starts on the sooner one, and your pick never changes Setup.

### What is the Build-up tracker?

A fold on [[My runs]], under Next step, that lists what to buy in the build-up of the ascension you are in, check-in by check-in, for the route you follow. Lines tick themselves when you load a newer save that shows the buys. When your save falls more than an hour behind it, or has bought things it buys later, it offers **Re-plan from this save**. It also says when the silo trick fits before a Monday 2x event. See [[Build-up tracker]].

### What rules of the game does the planner follow?

Purchases only on their own egg, one free shift at the start of an ascension, artifacts changed only on Humility, and the silo trick, with where the simulator doesn't follow them yet. See [[Game rules the planner follows]].

### Does it account for start day and time, and does it try waiting?

**Start time, yes.** Every build is timed to end when the weekly Research Sale ends, so the hour of the week an ascension starts changes how long it takes. That's why the instant answer was simulated for every hour of the week. It starts each ascension on the next whole hour (inside the sale, at once when that ends sooner). Searches start each one the moment the last one ends.

**Waiting on purpose, only when you ask.** Apart from waiting for your Awake hours or No prestige days when you set them, the instant answer and the searches never hold a prestige back. **Try waiting before each prestige** (under a search's result) prices waits on request; see the next question. Whether waiting pays was first tested on Oct 3 and 4, 2026, with the simulator on one test account. That is one account and a small sample:

- Waiting 1, 6 or 24 hours before each prestige gave no gain.
- Delaying a prestige while the eggs keep accruing saved at most 0.036 days (under an hour). Moving a prestige off a Friday cost 4 to 7 days.
- Prestiging only on a Thursday or Friday at every ascension, eggs accruing while it waits, was 3.4 hours better over a whole route to 490 TE.
- By weekday, on that account (some figures from the full simulator, the rest from the instant answer's estimates): Thursday or Friday was best, then Friday only, Thursday only, Wednesday, Monday, Tuesday, Saturday, and Sunday last (about 5.6 days behind Thursday or Friday).
- An Egg Day scan: moving the first prestige to a Friday reached the same TE with about 1 day more to spare.

So waiting rarely pays, but the first prestige's day can. To look at your own:

- **Science › When should I start?** prices one route from every hour of the next week. The tab is offered only before your first ascension (when your save isn't on virtue yet), for example when coming back after a break. Turn the Science tab on in Setup, or use **When should I start? ›** on [[My runs]], which opens it for that visit.
- **Prestige by (experimental)** says how long your next prestige can wait before you lose a TE. See [[By Egg Day|Highest TE by a date]].
- **Try waiting before each prestige** prices a wait of a few hours before each prestige on your own route.

### What does Try waiting before each prestige do, and is it safe?

A search's result card has a **Try waiting before each prestige** button (on Fastest, under a Fast or Exact result). Until Release 6 it sat on the instant answer's card. It prices your route with a wait of 1 to 24 hours before each prestige, the old farm laying meanwhile, then the waits together. It takes several minutes or more, so it only runs when you press it. Your stops stay whole TE.

It is built to be safe. It uses the Awake hours in Setup, and warns if none are set. It suggests a wait only when it gains more than half an hour and being 2 hours off costs less than three times the gain. Otherwise it says "prestige as soon as you reach it" and why. Waits are sharp: on one test save, the best waits gained 44 minutes while a wait 2 hours off cost 17 to 92 hours. Treat a suggestion as a hint. The command line has the same check (`--try-delays`). More on [[Instant answer]].

### What does Prefer fewer ascensions do?

It's a line above the instant answer's rows, and it is on by default: the green card leads with the route with the fewest ascensions that is still within your margin of the best:

- **Target TE:** a margin in time (**within 12 h** to start with, 1 day, 2 days, custom, or Off).
- **By Egg Day:** a margin in TE (**same TE** to start with, within 1 TE, 2 TE, custom, or Off). "Same TE" means fewer ascensions with no TE lost.

Your own pick, Off included, is remembered in this browser for each screen. With Release 6 the defaults changed from Off, and every earlier pick was reset once, so set Off again if you want it.

A line says what it costs and saves, and **Show the fastest instead ›** (or "Show the highest TE instead ›") switches back for now. It only changes which route the card shows, never what is priced. What follows the card's route: until you set them, the search's ascension limits follow the count it leads with, and the "Prestige by" line and My runs' Right now (while it shows the instant answer) use that route. See [[Instant answer]].

### Does it include events?

The weekly Research Sale and the Monday 2× earnings boost, yes. Other game events aren't simulated. Your artifacts stay the same for the whole plan, though in practice you'll craft as you go.

## Running searches

### Why is a run slow?

- **Hidden tab.** A tab in the background runs several times slower, and some browsers freeze background tabs. Keep it in front, or set "When this tab is in the background" in Setup.
- **Workers.** More isn't always faster: on one 20-thread PC that was measured, 12 workers were as fast as 19.
- **Safari** can't report memory use, so the page can't warn you before it runs short. Use fewer workers for long runs.
- **Box size.** Custom's time follows how many routes are in your boxes.
- **Stopping takes a moment.** After Stop, the routes the workers already have finish first (this can take a few minutes, longer on a phone), and the page says so.

See [[Long runs]].

### Why do I get a warning for a big Custom box?

Because it will take hours. Above 300,000 routes, a note under the estimate gives about how many hours it takes on your computer, and points to the command line, which runs the same search without a browser tab open. Starting a box above 100,000 routes asks first ("Start this big box?"), and above 500,000 it asks a second time ("A very big box"). Cancel starts nothing. The command line asks the same way, and `--yes` skips the questions. Suggest a space keeps its own boxes small, so this is mostly for boxes you type or widen. See [[Custom|Exhaustive]].

### Would a graphics card (GPU) make it faster?

Not as things stand. An ascension's time is almost all branchy decision logic that needs exact 64-bit numbers, which graphics cards do slowly (and browsers can't use at all). More CPU threads do help. Since release 4, searches also share each ascension's build (through the C3 research phase) across the last stops tried from the same start, which mostly speeds up By Egg Day and Custom, with the same results. The reasons and the measurements are on [[Would a GPU make it faster]].

### Why does the planner say my save is old?

The plan starts now, and your farm is caught up from the save's time at its current rate, counting all the time since the sync. The longer ago it synced, the less the answers can be trusted. Since Release 9, a quiet save line says how old your save is and a silo line says when your silos run out, as of the save (amber when under 30% of your silo time is left), on My runs, both Auto Planner goal screens and Single run's Setup bar. Past a day old, the save line turns amber. Open Egg, Inc., let it sync, then press **Load latest save** in Setup or reload the page. On [[My runs]], the page also asks the server once per page load: if it has a newer save, the button reads "A newer save is on the server · Load it"; if not, Details says when the newest one was synced, with **Why is my save out of date?** (the game syncs only while it is open, so force close it and open it again).

If the save line says **Check your clock**, your save is later than your device's clock, so its age can't be told. Set your device's date and time to automatic, then reload.

### Why does an answer say "(older version), checking…"?

Since Release 7, answers, estimates and build-up plans kept in this browser carry the version of the code that worked them out. After an update that changes that code, the page works them out again. Until the new one is in, the old one shows as "From … (older version), checking…", and How sure is Low ("worked out by an older version of this page"). Saved runs and saved answers are kept as they are.

## Your data

### Is my data safe? What is sent?

Your save is fetched from the game's server through a relay and kept in your browser. Nothing goes to the Leaderboard unless you agree in **Before you send** and then press a send button or Run with **Send the result to the Leaderboard when it finishes** ticked, and sends never include your player ID. Results are anonymous unless you fill in **Credit me as**. Details: [[Privacy and security]].

### What is the "Help improve the planner" box?

A box under the tabs that asks once in each browser, after a save is loaded. Its three ticks are sharing choices the site already had: share your runs when you press a share button, send your CSV with them (public), and share your search results (private, anonymous), which since Release 10 also asks to share which table answered and your delivery and earnings artifacts with their stones (it asks once more if you ticked it before). They are all unticked when the box opens; tick the ones you want, or press **Yes to all** (it also turns on Share my instant answer with my runs and the Leaderboard tick under Run). **Hide** folds the box for this visit. It also asks whether to credit you by a name or keep you anonymous.

- **Yes, help improve it** turns on what you ticked, for the account on screen only. All the choices start unticked, and Yes stays off until one is ticked. Anything left unticked stays off, except the which-table count, which is already on until you press No thanks or untick it in Setup › Sharing; the box says so. Another account loaded later is asked with a one-line strip.
- **No thanks** turns off the which-table count (the one anonymous count that is already on) and changes nothing else. The box isn't shown again in this browser. Setup › Help improve the planner then lists only the sharing you turned on by hand, or says "Nothing is shared from this account."
- Nothing goes until you press a button, except the search results you agreed to share.
- Change or withdraw it any time in Setup › Help improve the planner. Withdrawing stops what is sent from then on (for every account in this browser that said yes in the box; an account that agreed under a share button keeps that choice). What was already sent stays.

Your answer is kept in this browser as `aap.study`. It holds scrambled forms (hashes) of the accounts that answered and the ticks, with no player ID and no name. The account's answer and ticks are also saved online (next question), so another browser doesn't ask again. See [[Privacy and security]].

### Is the route you follow saved online, and can an older one come back?

Yes, when the planner's server is reachable. Pressing **Follow this route** also saves the route online, under a key made from your player ID (a scrambled form of it; the ID itself is never sent with it). Another device that loads the same account reads it, and the newer of the saved route and this browser's one is followed. The first answer for Target TE and for Egg Day 2027 is followed and saved by itself if you follow nothing yet; after that, a better answer only asks (**Follow it** or **Keep mine**). Every other goal is saved when you press Follow this route. Also, when a page loads, a route followed in this browser that is newer than the saved one is saved too, once, so the newest follow wins on every device.

- If a press couldn't be saved (offline, say), Right now on [[My runs]] says "Not saved online yet: your other devices don't see this route." with **Save it online**, and it is saved on the next load unless something newer is online by then.
- **Earlier versions**, under the followed route on My runs › Right now, lists the last 5 versions for each goal. **Restore** puts one back and saves it again as the newest.
- What is saved with the route: the route, the goal, when and where it came from, the plan start and finish, TE and time to spare, the Awake hours window, and the simulator and planner version. Never your player ID or a name. The route's record holds no days, Time off or No prestige days; those are saved separately, with your Setup (next question).
- Anyone who knows your player ID can work out the same key, so can see and change the route you follow. Un-following is kept in this browser only.

See [[My runs]] and [[Privacy and security]].

### Are my Setup and choices saved online? Can I turn that off?

Yes, when the planner's server can be reached, and there is no switch to turn it off. Two things are saved for the account, under the same code as the route you follow (made from your player ID, never the ID itself):

- **Setup:** Awake hours (the window, the days, and whether they are on), Time off, No prestige days, the target TE and the time zone.
- **Your sharing choices:** the Help improve the planner answer, the sharing ticks (share runs, send the CSV, Share my search results, Share my instant answer with my runs), and Credit me as, with the name only if you chose one.

They are saved a couple of seconds after you change something, never on a page load, and read when the account loads; the newer copy wins. There is no time limit; the last 5 versions are kept, for each of the two, and at most 30 changes an hour are saved. Anyone who knows your player ID can make the same code, so they could read and change these values. Not saved online: This computer (workers, memory, the detail setting), the Stepping away? options and Prefer fewer ascensions. If the server can't be reached, your choices still work on that device. See [[Getting started]] and [[Privacy and security]].

### Does Download CSV have every route's ascensions?

Yes, in most browsers. The page keeps each route's per-ascension detail in memory only for the fastest routes (Setup › This computer › **Keep per-ascension detail for [N] fastest routes**) and writes the rest to this computer's disk as the run goes, so Download CSV has every route's detail. In a private window or a browser without that storage, or with the same account's search open in another tab, routes past that number have blank per-ascension cells, and Setup › Memory says so. A CSV sent to the Leaderboard from Fastest has the detail for the top 20,000 routes. See [[Custom|Exhaustive]].

### Where did the Leaderboard and Science tabs go?

They are off until you turn them on: Setup › How the site shows things › **Show the Leaderboard tab** and **Show the Science tab**. Setup is the floating button on the Auto Planner and My runs. A link to either tab still opens it for that visit. Manual Planner and Auto Planner always show, and My runs shows once the account has something on it. See [[Getting started]].

### What does the "older simulator" chip on the Leaderboard mean?

Each run says which simulator priced it. Runs priced before the simulator changed show **older simulator**, and their finish times may differ a little from what this site gives now. **Show runs from older simulators** (on to start with) hides them when you turn it off. See [[Leaderboard]].

### How do I hide or remove my rows?

Press **Hide from the public** on one of your rows (in [[My runs]], or in a run's details on the Leaderboard), or **Hide all my runs from the public** on My runs. A hidden row leaves the public Leaderboard but stays visible to you and the maintainer, and you can show it again. This only works for rows sent from this browser. To remove a row for good, or one sent from another browser, ask Williamthe5thc on Discord. See [[Leaderboard]].

### Where do I find my player ID?

In the game: Settings, then Privacy & Data, at the very bottom. The "Where do I find my ID?" tip under the ID box says the same. Since Release 7 the box turns a lower-case "ei" into "EI" as you type or paste. Don't post your ID publicly.

### Can I share a downloaded save?

Since Release 7, **Download this save** writes no player ID (every ID is replaced by a stand-in of zeros) and blanks the save's device IDs. It still holds your in-game name and the rest of your game. Loading it back puts it under the account on screen; with no account on screen it loads without one, and your own instant answer, Follow, Saved answers and anything saved online or sent to the Leaderboard are off until you enter your player ID. See [[Privacy and security]].

## See also

- [[Home]]
- [[Getting started]]
- [[Instant answer]]
- [[Fast and Exact|Search nearby]]
- [[Custom|Exhaustive]]
- [[By Egg Day|Highest TE by a date]]
- [[Build-up and low-TE accounts]]
- [[Leaderboard]]
- [[My runs]]
- [[Long runs]]
- [[Privacy and security]]
