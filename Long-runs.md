How to run a long search (Very high, a big Exhaustive sweep, a long By a date run) so that it finishes: workers, memory, big-box warnings, background tabs, crash recovery, watching from your phone, and the command line.

Every search runs in your own browser, on your own computer's cores. Nothing runs on a server. So a long run needs the tab open, the computer awake, and enough memory.

## Workers

A **worker** is one copy of the simulator running on one core.

- **Default: half your computer's logical cores, at least 1 and at most 12.** On an 8-core (8-thread) computer that is 4; on a 20-thread PC, 10.
- Set it in Your setup › This computer, with the slider "How much of this computer to use" (1 up to every logical core). Once you set it, your count is remembered in this browser, above 12 too.
- You can move the slider during a run. The change takes effect within about a minute, and no route in progress is lost.
- More is not always faster. On the one 20-thread PC measured so far, 12 workers were as fast as 19 (about 120 to 140 routes a minute either way).
- Three presets sit above the slider: **Background** (a quarter of your cores, a small cache), **Balanced** (every core but one), **Overnight** (every core, and per-leg detail kept for far more routes).

**Above 16 workers**, a long run shows a warning beside Find: "More than 16 workers may run out of browser memory on long runs (each tab's workers share about 4 GB). It may work. If the tab crashes, the routes already priced are kept and you can carry on." It is a warning, never a block. It shows for By a date, Exhaustive, Very high, or any run estimated over about 2 hours.

## Faster since release 4: one build, many last stops

Most of an ascension's time goes into simulating its build: the start through the C3 research sale. That part doesn't depend on where the ascension ends. Before release 4, every last stop a search tried from the same start built the farm again. Now each worker keeps its last 8 builds and reuses one when the next route starts from the same point, the same save, hours and settings. The results are identical; only the time changes.

- It helps most where a search tries many last stops from one start: Highest TE by a date (it homes in on the exact last stop) and big Exhaustive sweeps.
- On one test save, 6 targets from one start went from about 51 seconds to 7. A small command-line By a date run went from 171 seconds to 49.
- On two long By a date Exhaustive runs on the same 19-worker PC (different boxes, one before and one after), each ascension simulated about twice as fast; whole routes were 23% faster on that box. Two runs, so a rough figure.
- Exhaustive's time estimate uses this computer's own measured speed when it has one, so after a run (or Benchmark my PC) it reflects the faster builds. The typical times quoted for each level were measured before this change.

## Big boxes ask first

An Exhaustive box can hold far more routes than it looks. Since release 4 the page warns and asks before a very big one starts, on Fastest's Exhaustive and on Highest TE by a date's.

- **Above 300,000 routes**, a note sits under the estimate: "Big box: N routes, about H hours on this computer (estimated from about R routes an hour on W workers, …)". It points to the command line, which runs the same search without a browser tab open. With no estimate yet it says "many hours".
- **Above 100,000 routes**, pressing Find asks once, with the same words, before anything starts. Cancel is the default; Esc or a click outside also cancels.
- **Above 500,000 routes**, a second question follows the first yes: "This is a very big box: about H hours. Are you sure?"
- A no to either starts nothing. Widen and run again asks the same way.

Highest TE by a date's suggested boxes are also kept to 20,000 sets of early stops (about 80,000 routes, a few hours on a typical computer), with coarser steps when needed. A box you type yourself is never cut down.

## Stopping a run

**Stop & keep best** keeps the best route so far, but the routes already handed to the workers finish first. While that happens, a line under the button says "Stopping: finishing the routes already started (up to about a minute)." Mid-run it is usually about 15 seconds; early in a run or on a phone it can be a minute or more.

## Memory

- Each tab's workers share one memory budget of about 4 GB, and every worker holds its own copy of the simulator and its memory of legs. More workers use more memory.
- When a tab runs out, the browser closes the page itself. In Safari the page can go white while the workers keep running; check Activity Monitor.
- Nothing priced is lost. The next time the page opens, a notice says "Last time, this page stopped without finishing", what it was doing, whether the tab was hidden, how much memory was in use where the browser reports it, and the likely cause. Then you can carry on.
- If it keeps happening, carry on with fewer workers. "Carry on by itself after a crash" (below) does that for you.
- Under Your setup › This computer › Memory, "Keep per-leg detail for N fastest routes" limits how many runners-up keep their per-leg timings. Every route keeps its total time whatever this says. 0 keeps everything, which on a run of hundreds of thousands of routes is how a tab gets killed overnight.
- "Let the instant answer run during a search" uses more memory, so a big run could crash. Unticked, it warns you first.

**Safari** reports no memory figures, so the page can't warn you before it runs short. For runs longer than a few hours in Safari, the page suggests about 60% of your cores (at most 12), turning off extensions that change web pages for this site, keeping the window open rather than minimised, and keeping the Mac plugged in and awake.

## The progress bar

A run's progress is one floating bar that stays at the top of the page on every tab, so you can look at the [[Leaderboard]] or [[My runs]] while it goes. It shows what is running, how far it has got, about how long is left, and the best so far, with **Stop & keep best** beside it (and **Send best so far** when the run can send one). **Jump to it** scrolls to the run's panel, and from another tab **Show it** takes you back to the run's screen. A folded **Details** line holds what the panel's own progress used to add, such as the measured seconds per route, the first guess (By a date) and the legs simulated. There is no second progress bar inside the panel any more.

## Hidden tabs and sleep

**A hidden tab runs several times slower.** Browsers throttle and sometimes freeze tabs you can't see. Measured on one Edge run, speed fell from about 125 routes a minute to 10-20 while hidden (6 to 12 times slower). On 4 of 9 Safari runs that report it, frozen time was 22% to 59% of the whole run.

- Keep the run in its own window, in front, not minimised.
- **When this tab is in the background** (Your setup › This computer): "keep full speed", or "slow to N workers" so you can use the computer and get full speed back when you return. It takes effect within about a minute. The browser can still freeze a hidden tab whatever this says.
- **Keep my computer awake while a search runs** is on by default. If the computer sleeps, every worker freezes until you wake it. It can't stop a laptop sleeping when the lid is closed.

## Browser tips

The page shows the advice for the browser you're using. In short:

| Browser | Keep the tab awake | Allow pop-ups (for the watcher tab) |
|---|---|---|
| Chrome | `chrome://settings/performance`, "Always keep these sites active" (under Memory Saver), Add this site | `chrome://settings/content/popups`, Add next to "Allowed to send pop-ups" |
| Edge | `edge://settings/system`, "Never put these sites to sleep", Add this site | `edge://settings/content/popups`, Add next to Allow |
| Firefox | Keep the tab visible. Firefox doesn't put tabs to sleep by default, but may unload one when memory runs low | Settings › Privacy & Security › Permissions › Block pop-up windows › Exceptions |
| Safari | No setting. Keep the window visible (not minimised, not on another Space), the Mac awake and plugged in | Safari › Settings › Websites › Pop-up Windows, set this site to Allow |

Chrome and Edge handle long background runs better than Safari.

## Stepping away?

A box beside Find on every search, with four helpers for runs left going for hours. All are **off** until you tick them. Each is remembered per account in this browser ("Remember my choice for this account"), and once remembered it folds to one line with its own tick and a Change link, so one click turns it off or on again. A second account on the same browser starts with all four off. None of them slows the run.

1. **Carry on by itself after a crash.** If the browser closes the page mid-run, the next time it opens it counts down 10 seconds (with a Cancel button) and carries on with fewer workers: about a quarter fewer, at least one fewer. It won't do this more than 3 times an hour, or for a run unfinished for over 24 hours. A page you reload or close on purpose is not carried on by itself.
2. **Watch this run from a second tab and reopen it if it crashes.** Opens a small watcher tab that checks in about once a minute. If the run goes quiet for 2 minutes, it reopens the run's page (at most 3 times an hour), and the page carries on. Keep both tabs open. If the browser blocks the watcher as a pop-up, the box says how to allow it.
3. **Watch this run from your phone.** See below.
4. **Send my progress every 1 hour** (or 2 to 6 hours) **while this runs.** Puts your best so far on the [[Leaderboard]] as an in-progress row, with the CSV so far if "Send my CSV too" is ticked and diagnostics if "Also send diagnostics" is. Only when something new was priced. The finished run replaces it all. It asks for your OK when a run starts, unless you started with Find and submit.

## Carrying on after a crash or refresh

What is saved as the run goes, in this browser:

- every route priced so far and its time;
- the best route and its per-leg detail;
- the settings, target, schedule, time off and plan start;
- the save the run started with, so both halves are priced on the same farm.

Carrying on replays every route already priced without simulating it again, then continues. The page puts your settings and plan start back to the run's, and says so. Starting a different search moves the unfinished run aside rather than deleting it (up to 3 are kept). Finished runs go in **Saved runs** (up to 20 per player).

## Run log, black box and diagnostics

- **Run log (for checking):** on Nearby routes, a folded list of every stage and every accepted move, in order. Handy for bug reports.
- **The black box:** a few KB in this browser that records what the page was doing every beat of a run (phase, progress, workers, tab hidden or not, memory where reported; the last 40 beats). It is how the page can tell you what happened after a crash. "Download the black box" saves it as a file. It isn't sent anywhere by itself.
- **Download diagnostics** (Exhaustive): a small file of what the run was given. Attach it to a report.
- **Also send diagnostics** (off unless you tick it, or tick "Tick this by default from now on"): memory readings, how many workers ran (and, since release 4, the worker-hours the whole run had, so a run whose worker count changed can still be compared fairly), any crash or carry-on, the run's size and time, the app version, and your browser and system. It goes with a result you share or a progress send, privately to Williamthe5thc, never on the board, no player ID and no save. Kept for 180 days. See [[Privacy and security]].

## What the CSV says about a long run

A run's CSV starts with comment lines. Since release 4 they also say:

- **`# searched:`** the boxes the run looked at, and **`# ascensions:`** the range of ascension counts (and the minimum gap, if set). The same words show in a run's details on My runs and the Leaderboard as **What was searched**.
- **`# workers:`** on Highest TE by a date runs: how many workers it had over its life, for example "19 from the start; 5 from …; 19 from …", then the worker-hours and whether the tab was ever hidden.

The fixed words in those lines no longer contain commas, so Numbers and Excel don't split them into columns.

## Watching from your phone

Tick **Watch this run from your phone** in Stepping away?. When the run starts you get a private link and a QR code. Scan it, then bookmark it or Add to Home Screen. You can close the phone page; it keeps updating when you open it.

- **What it shows:** progress, time left, the best route so far with its TE and finish date (days to spare on By a date), when it last reported, and your optional label. If a run stops reporting for 15 minutes, it says so.
- **How often:** your tab sends every 5 minutes, and at once when the run starts, finishes, stops or fails. The phone page checks every minute.
- **Encrypted:** progress is locked with a key that lives only in the part of the link after `#`, which browsers never send to a server. The server stores data it can't read. Never your save, player ID or name. Only someone with the link or QR code can see it, so keep it private.
- **Kept 7 days:** a run is forgotten 7 days after its last report.
- A carry-on keeps the same link.
- It needs the site's collector. A copy of the planner without one can't offer it.

**Optional ntfy notifications.** Tick "Also notify my phone", install the free ntfy app and subscribe to the random topic shown. You get a note when the run finishes or fails, and if it stops reporting for 15 minutes. Progress notes come every 3 hours by default (never, or 1 to 6 hours). Notes only say what happened unless you tick "Include results in notifications". Anyone who knows a topic can read it, so keep it random.

## Phones

On a phone, the page says beside Find: "Searches run much faster on a computer. This phone can still run short ones." On phones and small computers the instant answer also keeps to the answer itself and uses less memory. For a long run, use a computer and watch it from your phone.

## The command line

For a box of many hours, the command line (`node dist-search/fastsearch.js`, see the README's "The command line") runs the same search with no browser tab. Release 4 made long runs there safer:

- **Big boxes ask first** there too: above 100,000 routes it asks `Continue? [y/N]`, and again above 500,000. `--yes` skips the question. With no terminal to answer and no `--yes`, it stops and says to add `--yes`. `--dry-run` only prints the size and never asks.
- **Memory readout.** Every progress line shows this process's heap against Node's limit ("heap 612 of 4,144 MB") and the computer's free memory.
- **Clean stop before the limit.** At 80% of the heap limit the run stops the way Ctrl+C stops it: the best so far and the checkpoint are kept, and the message says to run the same command again (no `--fresh`) with a larger `NODE_OPTIONS=--max-old-space-size=…` (about twice as high). Without `--out` there is no checkpoint, so it says to use `--out DIR` or split the box.
- **Each worker has its own memory ceiling** (2 GB by default), so one worker that runs away fails on its own instead of taking the whole run down.
- **A worker that leaves mid-run is a fault.** Before, a worker that quietly exited could leave the run waiting until Node ended it with no message. Now any exit nobody asked for is reported as a crash, the checkpoint is kept, and the run says how to carry on. If the run ever stops with nothing left running, it prints "the run stopped unexpectedly", the last progress line, and how to carry on, and exits with code 1.
- **`last-progress.txt`.** With `--out DIR`, the last progress line and when it was written are kept in that folder, so you can see how far a run got after the window closed.

Killed or restarted? Run the same command again: with `--out` it carries on from its checkpoint.

## Before an overnight run

- [ ] Plug in the computer and turn off sleep, or leave "Keep my computer awake" ticked. Don't close a laptop lid.
- [ ] Use Chrome or Edge if you can, and add the site to the keep-awake list (table above).
- [ ] Give the run its own window, in front, not minimised.
- [ ] Workers: the default (half your cores, at most 12) is a good start. Above 16, expect memory trouble.
- [ ] Check the page's own time estimate. On Exhaustive, press Benchmark my PC first.
- [ ] Tick "Carry on by itself after a crash". Add the watcher tab if pop-ups are allowed.
- [ ] Optional: "Watch this run from your phone", and "Send my progress every…" so a crash loses less.
- [ ] Close other heavy tabs and apps.
- [ ] In the morning: if a notice says the page stopped, press Carry on.

## See also

[[Would a GPU make it faster]] · [[Search nearby]] · [[Exhaustive]] · [[Highest TE by a date]] · [[Privacy and security]] · [[Leaderboard]] · [[My runs]] · [[FAQ]] · [[Home]]
