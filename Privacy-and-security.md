# Privacy and security

Your save stays in your browser, nothing goes to the leaderboard unless you press a button, and your player ID is never sent to it. This page has the details.

This is an unofficial fan tool, built on Joo's Auto Ascension Planner and the wasmegg tools. It is not affiliated with, or endorsed by, Auxbrain. The short version is on the site's own About and privacy page (about.html); this page goes further.

## Where your save comes from

The planner fetches your save from the game's server through a small relay that Williamthe5thc runs on Cloudflare (a Cloudflare worker of their own; the live site's build sets it). The relay passes your player ID to the game server and your save back to your browser. It stores nothing, logs nothing, and only talks to the game's servers. Cloudflare, as the host, keeps ordinary request statistics.

The planner does not send your save or your player ID anywhere else. (The route you follow, your sharing choices, your Setup and your newest instant answers are saved online under a key made from your player ID, never the ID itself; see "The route you follow, saved online", "Your choices and Setup, saved online" and "Your instant answers, saved online" below.)

My runs also asks the game's server, through the same relay, how new your save there is: once per page load, quietly, the same request as **Load**. It is skipped when you are offline or your save is under 10 minutes old, and the save it gets is never put into the planner by itself. See "The save line and the silo line" on [[My runs]].

## What goes online, and the code made from your ID

- **Saved online while Save online in Setup is on (it is on to start), under a code made from your player ID:** the route you follow, your Setup and sharing choices (with the name you are credited as), your starting TE and Build-up tracker ticks and plan, and your newest instant answers. The same code on another device shows them.
- **Once you press Get link in Put my plan in my calendar,** the planned times and short titles of your shifts, buys and ascensions are also saved online, under a scrambled key that is not your player ID (see "Your calendar link" below).
- **The code is a hash of your ID.** It is scrambled, not anonymous: anyone who knows an ID can work out its code, and read or change what is saved under it. The planner’s server stores the code under a secret salt, so a copy of the server’s database can’t be matched to an ID by its codes. The code itself still travels to the server each time you sync.
- **On the Leaderboard:** only what you tick. Never your player ID or your save.
- **Never leaves your browser:** your full save, with your ID. To load it, your ID goes to the game's server through the planner's relay; the planner's server never gets the save.
- A search expected to take 2 hours or more 

## What stays in your browser

The planner runs in your browser. It keeps these in the browser's own storage on your computer:

- **Your save and player ID.** The latest save is kept so the page opens quickly. Saves that a saved run or saved answer needs are kept with it (at most 30 saves or 40 MB; the oldest go first).
- **Your plans**, the plan library and the plan you are working on.
- **Settings**: search choices (Fast, Exact or Custom, remembered per screen), filters, workers, which sections are folded, date style, which of the Leaderboard and Science tabs show (`aap.tabs`), and the Leaderboard's "Show runs from older simulators" switch.
- **Setup, per account**: Awake hours, hold shifts, Time off, No prestige days and first ascension, kept for each account under a key made from a SHA-256 hash of its player ID (`aap-setup:` and the hash), never the ID itself. Setup says "Remembered for this account" with a **Reset to defaults** link. The plan start is never remembered, and workers stay one per browser, since they describe the computer, not the account.
- **Saved for later (was Saved runs) and saved answers**, unfinished runs, the history kept by the retired Check exactly, and up to 3 unsent results with their CSVs. Your newest instant answers are also saved online (below).
- **The route you follow**, per account and goal, under a key made from a SHA-256 hash of the player ID (`aap-follow:` and the hash), never the ID itself. It is also saved online (below).
- **Sharing choices, per account**: your yes to the acknowledgement, "Send my CSV too", "Share my search results", your yes to the table and artifact details with them, "Tell the maintainer which table answered", "Share my instant answer with my runs", the Stepping away? options, a science sweep's "I understand", and your "Credit me as" name. The choices are kept under `aap-consent:` and the same kind of hash, never the player ID. Choices this browser used to keep for every account were moved once to the first account that loaded, then deleted, so a second account never inherits them.
- **Your answer to Help improve the planner** (`aap.study`, one per browser; see below). It holds Yes, No thanks or withdrawn, when you answered, the four ticks, whether you chose a name or anonymous, and, for each account that answered, the same kind of SHA-256 hash as above with that account's yes, no, or a withdraw still to apply. No player ID and no name. The name itself is your **Credit me as** name, kept with the sharing choices above.
- **The owner code**: a random code per account (see below).
- **What My runs remembers**: up to 12 timezone and gear combinations seen for each account, so your own runs are still recognised after your gear changes. Filed under a scrambled form of the account, never sent. Also the simulation of the ascension you are in (`aap-follow-sim`) and the instant answer's pricing it worked out (`aap-follow-pricing`), per account (a hash, never the player ID), save and Setup. Since Release 7 also the [[Build-up tracker]]'s plan, ticks and fold choice (`aap.buildup.` and a hash of the account), and your Keep building or Finish without buying pick (`aap.a1choice.` and a hash of the account). See [[My runs]].
- **A few more choices, one per browser**: the Leaderboard tick under Run (`aap.runSends`), Prefer fewer ascensions (`aap-prefer-fewer-v2`; the older `aap-prefer-fewer` is deleted when read), and "Keep per-ascension detail for N fastest routes" (`aap-leg-detail`). None of these is saved online.
- **When your choices were last changed**, per account and kind (`aap.prefsAt.` and the hash), so the newer of this browser's and the online copy wins (see below).

Nothing expires them. They stay until you clear them.

### Search detail on disk

A search keeps each route's per-ascension detail (start, build end, end, strategy, peak, shifts, time off) in a file on your computer's disk as the run goes, so the downloaded CSV can have every route's detail without holding it all in memory. (Until Release 6 only the fastest N routes kept their detail.)

- **Where:** the browser's private file storage for this site (OPFS), in a folder `aaap-legs`, one file per account and screen: `legs-fastest-<hash>.spill` or `legs-deadline-<hash>.spill`. The hash is made from the player ID; the file name never holds the ID itself.
- **What is in it:** the per-ascension detail of each route the run priced, one line per route.
- **How long:** a fresh run empties it at its start, and a carried-on run cuts it back to its checkpoint. Otherwise it stays until the next run on that screen, or until you clear the site's data. It is part of the site's storage, so the steps under "How to clear it" remove it too.
- **Download CSV** writes the full file into the same storage first and saves it from there, so a big file never sits in the page's memory. That copy is deleted 10 minutes after the save, and a leftover one the first time a detail file is opened on a later visit.
- **Nothing is sent from it.** What a send uploads is set out under "What is sent" below.
- **Where it can't be kept** (no private file storage, a private window, or another tab already holding the account's file), Setup › This computer › Memory says so, and the downloaded CSV has per-ascension detail for the fastest N routes only. If the disk fills, it says so too.
- **The command line** keeps the same detail in `DIR/legs.spill` with `--out DIR`, otherwise in a temporary file deleted at the end. See [[Long runs]].

### How to clear it

There is no "delete my data" button in the planner. Use your browser instead:

- **Chrome / Edge:** click the icon left of the address, then **Site settings** (or **Cookies and site data**) and **Delete data**.
- **Firefox:** click the padlock, then **Clear cookies and site data**.
- **Safari:** Settings, **Privacy**, **Manage Website Data**, find the site, **Remove**.

This removes your saves, plans, settings, saved runs and the owner code. After that this browser gets a new owner code, and rows you already sent can't be claimed or hidden from it.

## What is sent, and only when you press a button

Nothing goes to the leaderboard until you tick the box that says you understand what is sent, then press **Share this result**, **Run Fast**, **Run Exact** or **Run Custom** with "Send the result to the Leaderboard when it finishes" ticked, or **Send it now**. See [[Leaderboard]] for the buttons. (Until Release 6 the Run button with the tick was a button of its own, **Find and submit**.) A Yes in **Help improve the planner** (below) ticks that box for you, for the account on screen, but you still press a button to send a run.

The Leaderboard tick under Run starts ticked when sharing is on for the account and unticked when it is off. Your own tick or untick is remembered in this browser. It never sends with sharing off: ticking it, or pressing Run with it ticked, opens "Before you send" instead of starting the run.

Every consent box works the same way:

- **Per account.** Your yes belongs to the account it was given for. Switching account loads that account's own choices, and a yes is never carried from one account to another.
- **Remember my choice for this account.** On, the yes is kept in this browser until you withdraw it. Off, it lasts for this visit only.
- **Folds to one line.** A remembered yes shows as one line with a tick and **Change**. Unticking that line turns it off in one click.
- **Withdraw stops sends at once.** Withdrawing (or unticking) takes the yes back straight away. A run's final send, Send best so far, automatic progress sends, a run carried on after a crash, and kept unsent results all check the live choice, so nothing more is sent.
- **A remembered yes sends nothing by itself.** You still press a button.

| What | When | Who sees it |
|---|---|---|
| A leaderboard row | You press a send button | Public |
| The CSV of the run | With a row, if "Send my CSV too" is ticked (starts ticked once you agree); always on the Science sweep page. It has every route the run priced, with per-ascension detail for the top 20,000 routes (see below) | Public |
| Private diagnostics | No longer sent. Ones sent before are kept until they expire | Never shown publicly |
| Search results shared with the maintainer (with the instant answer for the same goal) | Only if you tick "Share this result" or turn on "Share my search results" (until Release 6: "Share this check" and "Keep sharing my checks") | Never shown publicly |
| Table and gear details with those search results: which table answered (or that none exists for your set), your delivery artifacts (metronome, compass, gusset) and earnings artifacts (necklace, totem, cube, ankh) with the stones set in them, and your clothed TE, never your spare stones | Only after you agree to them. Ticking the box now agrees; if you ticked it before they were added (Release 10), the page asks you once more and sends none of them until you say yes. Withdraw turns it off | Never shown publicly |
| Which table answered: which kind of table answered the instant answer, your delivery set, your TE range (such as 150-199) and the app version; no code for your account | On unless you untick it in Setup › Sharing, or your browser sends Global Privacy Control or Do Not Track; at most once a day per browser for each answer (Release 10.1; see "Which table answered" below) | Daily counts only, never shown publicly |
| Your instant answer beside each run you send | Only if you turn on "Share my instant answer with my runs" | Public, with the run |
| The route you follow | When you press Follow this route, Follow it or Restore, and once for the first answer of Target TE and Egg Day 2027 (see below) | Anyone who knows your player ID |
| Your sharing choices and Setup | When you change them (see below) | Anyone who knows your player ID |
| Your instant answers, with how they were priced | Each time a new instant answer is worked out and kept in this browser (see below) | Anyone who knows your player ID |
| The page's version | At most once a day; Global Privacy Control or Do Not Track turns it off | Never shown publicly |
| Progress sends | Only if you press "Send best so far" or turn on "Send my progress every N" | Public, marked in progress, replaced by the final |
| Phone watch status | Only if you turn on the phone watch ([[Long runs]]) | Encrypted; only your phone link can read it |

Sends are anonymous unless you type a name into the **Credit me as** box. Since Release 6 "Submit anonymously" or "Credit me as" with the name is one setting, used by the Help box, "Before you send" and the send itself, so a new browser or a private window no longer shows and sends "anonymous" for a player who picked a name.

### The CSV that is sent, and the one you download

- **Download CSV** (under a search's result, or in By Egg Day's result row) is the full file. With the detail on disk (above) it has every route's per-ascension detail. By Egg Day's full file adds a third section with every priced route's legs, on rows tagged `pricedleg`. It is a download: nothing is sent.
- **The CSV a send uploads** has every route the run priced, with per-ascension detail for the top 20,000 routes, the same rule By Egg Day already used. Since Release 6 this holds for Target TE too, from the detail on disk. It is compressed, and anything shaped like a player ID is taken out first. If it is over the upload limit (64 MB compressed), the planner tries 5,000 routes' detail, then none. Progress sends are unchanged.
- The command line writes the same two: `run.csv.gz` is what a send uploads, and `run-full.csv.gz` has every route's detail. `--no-submit-csv` leaves the CSV out of the send. See [[Long runs]].

### Downloads

Everything you download is built in your browser, and nothing is sent when you download it.

- **Download this save** (on saved answers and saved runs) is your game save as a file. Since Release 7 it carries no player ID: every ID in it (`EI` and 16 digits, including the copies in your contract history) is replaced by a stand-in of zeros. The save's device IDs (the device, push and Game Center or Play Games IDs) are blanked too. It still holds your in-game name and the rest of your game, so share it with care. The save kept in your browser is not changed.
- **Loading it back.** "Load a save file" puts the file under the account on screen. A file that names another real account is refused. With no account on screen the file still loads, without an account: your own instant answer, Follow, Saved answers and anything saved online or sent to the Leaderboard are off until you enter your player ID. The player ID box refuses the stand-in ID.
- **Other downloads** (Download CSV, the Manual Planner's and Single run's exports, the plan library, run diagnostics, the black box report and the offline share file) go through the same step, which replaces anything shaped like a player ID. Two are not passed through it, because they carry no ID: a big CSV saved straight from the detail on disk, and a hidden run's CSV fetched from the planner's server, which removes IDs before it stores a CSV. The calendar file replaces IDs with "[id]".
- **Download for Excel (.xlsx)** (since Release 7) is the result table as an Excel file, built in your browser from the same table as the CSV, which has no player ID field. It has two sheets: Routes (the routes, with the header row kept in view) and Notes (the CSV's header lines: the plan start, the settings and the artifacts).

### Your run's CSV, read back

My runs can read the CSV of one of your own runs on the Leaderboard back from the planner's server, to give a route you follow its exact times when that run was sent from another browser. It asks by the run's own id, once per page load, never with your player ID. Nothing is sent with it. See "A run sent from another browser" on [[My runs]].

### Help improve the planner

Once a save is loaded, a box under the tabs, **Help improve the planner**, asks once in each browser. It only shows on a copy of the site with a leaderboard behind it. It adds nothing new to what can be sent. Its four ticks are the sharing choices above, all unticked when the box opens:

- Share my runs on the leaderboard when I press a share button
- Send my CSV with them (public)
- Share my search results (private, anonymous)

It also asks **Credit me as** (a name) or **Stay anonymous**.

- Every choice starts unticked. **Yes, help improve it** stays off until you tick at least one (the box says "Tick at least one to say yes, or press No thanks."); **Yes to all** ticks all four and says yes in one press. Yes turns on the choices you ticked, and your credit, for the account on screen only. Anything you leave unticked stays off, and you can turn it on later in Setup.
- **Yes to all** also turns on "Share my instant answer with my runs" and the Leaderboard tick under Run, and remembers them. It is the same in the box and in Setup. Since Release 6 a saved value that arrives late from the planner's server can no longer undo it: this browser's newer choice wins.
- After Yes, the box doesn't come back in this browser, also after a reload or in a new tab. Another account loaded later gets a one-line strip instead: "Use the same choices for this account?", with **Yes, for this account** and **Not this account**. Nothing is set for that account until you press one.
- **No thanks** changes nothing and is not asked again in this browser. Afterwards, Setup › Help improve the planner lists only what is really on, for example "You said no thanks to the box; sharing you turned on by hand: runs shared · CSV only with a share · anonymous", or "You said no thanks. Nothing is shared from this account."
- An answer saved online for the account (see "Your choices and Setup, saved online") counts as answered, so the box isn't asked again in a new browser or a private window.
- Nothing goes until you press a button, except the search results you agreed to keep sharing.
- Change or withdraw it in Setup › Help improve the planner. Withdrawing stops what is sent from then on. It turns off sharing for every account in this browser that said yes in the box (the account on screen at once, the others the next time they load). An account that agreed under a share button keeps that choice. What was already sent stays. The CSV choice is left as it is (with sharing off, no CSV can go).

The answer is kept in `aap.study` (see "What stays in your browser" above).

### What a leaderboard row contains

- **The plan:** the route and its times, the days each ascension takes, your starting TE and target (or deadline).
- **When:** your start and end times and your time zone.
- **Awake hours and Time off:** the Awake hours window the run was planned around (or "any time"), whether shifts were held, and the time-off dates it was priced with.
- **What it was simulated with:** your artifacts, stones and research that the plan uses.
- **The search:** its settings, how long it ran, and on what kind of computer (cores, workers, minutes).
- **How it was found:** the level that found it (Fast, Exact or Custom; older rows can say Light or Very high). A row from the retired Light level also says whether it was priced ascending at once and where its route came from (the instant answer, your earlier routes, or one TE lower).
- **Who:** the name you chose to be credited as, if any, and the scrambled owner code (never shown).

The Leaderboard shows most of this. Some fields, such as the time-off dates and each egg's TE, are not listed on the page, but they are in the public row data anyone can download, and time off is also in the CSV. See "What a public row shows" on [[Leaderboard]].

Names and notes you type are public, so keep them free of anything personal. The time zone, start time, Awake hours, Time off and inventory can also point to one account if someone knows that account well.

### Calendar reminders

My runs can add your plan's shifts and prestiges to a calendar. The planner builds them in your browser and sends nothing. **Download .ics** is a file download. **Add to Google Calendar** opens Google's own page with the event's title and words in its address, so Google sees those when you open it. The words say which shift or prestige and when, and which save it came from. Anything shaped like a player ID is taken out first.

### What is never sent to the leaderboard

- **Your player ID.** It is not a field in anything that is sent. The planner and the server both remove anything shaped like one from names and notes, and the planner removes it from the CSV before compressing it.
- **Your game save.**

## The route you follow, saved online

On a copy of the site with the planner's server behind it, the route you follow on My runs is saved online, so another device shows the same route when you load your account there. See "Follow this route, saved online" on [[My runs]].

- **When it is saved.** When you press **Follow this route**, **Follow it** or **Restore**. Also, for Target TE and Egg Day 2027 only, the first answer you get becomes the route you follow and is saved once, unless you already follow one for that goal. That happens only after your saved routes were read, so a route you follow on another device is never replaced. One more case: when a page loads, a route you follow in this browser that is newer than the one saved online for that goal is saved too, once. Nothing else saves it. If a press couldn't be saved (offline, say), it is saved once on the next load, unless something newer is saved online by then.
- **The key.** The route is stored under a key made in your browser from your player ID: a SHA-256 hash of a fixed prefix and the ID. The ID itself is never sent with it, and the planner refuses to send a value that holds anything shaped like a player ID. Anyone who knows your player ID can work out the same key, so they can see the route you follow, and change it.
- **What is stored:** the route (the stops), the goal, when you set it, where it came from (the instant answer, a Fast, Exact or Custom run, or picked by hand), when the plan starts and when it finishes, its TE and time to spare, the Awake hours window you used, the time of your save, and the simulator and planner version. Never your player ID or a name. Your days, Time off and No prestige days are not stored.
- **Versions and limits.** The last 5 versions of each goal are kept, for up to 8 goals. At most 30 changes an hour are saved, and 4 KB a route. **Restore**, under **Earlier versions** on My runs, saves an earlier version again as the newest.
- **No delete button.** Going back to the planner's route only changes this browser: the saved route stays online, and another device keeps following it.

## Your choices and Setup, saved online

On a copy of the site with the planner's server behind it, each account's sharing choices and Setup are saved online too (since Release 6), so another device or a private window where you enter the same player ID starts with the same answers instead of asking again.

- **What is saved.** Two values per account:
  - **Your choices:** your Help improve the planner answer (yes, no thanks or later) and when you gave it; the sharing ticks (the Leaderboard, the CSV, "Share my search results", and "Share my instant answer with my runs"); and your credit (a name or anonymous), with the name only if you chose to be credited by name (up to 40 characters).
  - **Your Setup:** Awake hours (start, end, the days, and whether they are on), Time off and No prestige days (up to 16 stretches each), your target TE and your time zone.
- **Not saved:** This computer (workers, memory, and "Keep per-ascension detail"), hold shifts, the first ascension, the Stepping away? choices, a science sweep's "I understand", and Prefer fewer ascensions. Those stay in this browser.
- **The key.** The same key as the route you follow: a SHA-256 hash, made in your browser, of a fixed prefix and the player ID. The ID itself is never sent, and the planner refuses to build or send a value that holds anything shaped like a player ID. The server refuses one too.
- **Anyone who knows your player ID** can work out the same key, so they could read these choices and change them. There is no switch to turn this off. Setup › Sharing says so ("Your choices and Setup are saved online"), and so does the About page.
- **When.** They are read once when you load an account; the newer of the saved ones and this browser's wins. They are written only when you change something, about 2 seconds after your last edit, never on a load.
- **Checked on the way back.** A Setup read back online is checked before it is used: an unknown time zone, an hour out of range or a bad day is left out. It then goes in all at once and is remembered in this browser.
- **Failures are quiet.** If the planner's server can't be reached, your choices still work on that device, and nothing is shown.
- **Versions and limits.** No time limit; the last 5 versions are kept, for each of the two values. At most 30 changes an hour are saved per account, and 4 KB a value. A value equal to the last one is not stored again.

## Your instant answers, saved online

On a copy of the site with the planner's server behind it, each instant answer worked out on the page is saved online too (since Release 6), so another device or a private window, which has no answer of its own yet, shows it at once, marked "From <time>, checking…", while it works the answer out again. My runs also uses it to price the route you follow meanwhile.

- **What is saved.** The answer as its box shows it (the route, its stops, times and TE, and the lines worked out with it), which instant answer data it came from (for data made for your account, the gear it was made for), the maxed gear what-if and your last Fast, Exact or Custom result for that goal if there are any, the time of your save and each egg's TE in it, and how it was priced: your starting TE and start time, your first ascensions, and the Setup it was worked out with (Awake hours, whether shifts are held, Time off, No prestige days, the first ascension, your target TE and your time zone). Since Release 7 it also carries a short code for the version of the planner's code that worked it out, so a newer version works it out again. Never your player ID, a name or your game save.
- **The scrub.** Before the answer is compressed, the planner replaces everything shaped like a player ID (`EI` and 16 digits, any case) anywhere in it, and an answer that still holds one is not sent. The server can't look inside the compressed answer, so this check is the planner's; the server refuses a player ID in the address. An answer read back that holds one is not used.
- **The key.** The same key as the route you follow: a SHA-256 hash, made in your browser, of a fixed prefix and the player ID. Anyone who knows your player ID can work out the same key, so they could read these answers and change them. There is no switch to turn this off.
- **When.** Saved about 5 seconds after a new answer is kept in this browser, never while a search is running, and not again when the same answer is already online. A saved answer put back on screen, or one shown while the new one is worked out, is never saved. Read only when this browser has no answer of its own for the goal, once per page load.
- **Size.** At most 64 KB compressed. A bigger answer goes without its pricing, then without the extras (the nearest-data line, the polish gains, the maxed what-if and the search result); still too big, it is not saved.
- **Limits.** Up to 8 answers per account (one for each goal, save and Setup); a ninth replaces the one saved longest ago. At most 30 are saved an hour per account. A new answer is not saved while the server holds 20,000 in all.
- **Failures are quiet.** If the planner's server can't be reached, nothing is shown from online, the answer is worked out as before and kept in this browser, and nothing is saved online until a later answer is. An older server without this feature is not asked again on that page load.

## Your starting TE, tracker ticks and plan, saved online

With Save online on (it is on to start), these are also saved online for your account: the starting TE you typed (a number for each egg) and the TE your save had when you typed it; the lines you ticked in the Build-up tracker; and the tracker's kept plan, which is what to buy and when, worked out from your save.

- **Why:** so every browser and device you use shows the same starting TE, the same plan and the same ticks.
- **Where:** saved online, under the same code as your saved routes and Setup, a code made from your player ID. The ID itself is never sent.
- **Who can read it:** anyone who knows your player ID can make the same code, so they can see it, and change it. The maintainer can see it too. A plan shows what you are planning to buy and when.
- **Not saved online:** your save, your player ID, a name or a route.
- **How long it is kept:** until you delete it, or until 180 days pass without use (see the storage table).
- **The switch:** **Save online** in Setup covers all of it: your followed routes, Setup and sharing choices, saved answers, starting TE, and Build-up tracker ticks and plan. It is on to start, and it is per device. Off, this browser saves nothing online and shows nothing from online, and what is already saved online stays until you delete it, or, for your routes, starting TE, tracker ticks and plan, until 180 days pass without use (see the storage table).
- **Delete it:** **Delete everything saved online for this account** deletes everything saved online under your code: your followed routes, Setup and sharing choices, instant answers, starting TE, tracker ticks and plan. Your save and everything kept in this browser stay. After it, Save online is off in this browser.

## Your calendar link

Put my plan in my calendar is ticked to start with, but nothing is shared until you press Get link. Then the planner makes a private link. Your calendar app subscribes to it and shows the planned times of your shifts, buys and ascensions, with short titles. It shows no player ID, name or save. This is separate from the **Download .ics** file under "Calendar reminders", which sends nothing.

- **Who can see it:** anyone who has the link, so treat it like a password. We also keep a scrambled copy of it (see Where the link is saved). Your calendar company can see it: Google or Apple keeps a copy of the events on its own servers, under its own privacy policy, and keeps the link in your account.
- **Where the link is saved:** Your calendar link is saved with your account, scrambled on your device first. The server keeps only the scrambled copy, so any of your browsers can show the same link. Anyone who has your player ID could unscramble it, but they could already see your plan. Reset link deletes the saved copy, and so does Delete everything saved online.
- **What we store:** the planned times and short titles, under a scrambled key, never your player ID. They sit on the planner's server so the link can show them, and the maintainer could read them there, but they carry no ID or name.
- **Who can make one:** anyone who knows your player ID can make a link for it, as with saved routes and Setup.
- **How old it is:** your calendar may be up to a day behind the planner.
- **Reset or delete:** Reset link stops every link you made at once. Deleting what is saved online removes your links too. Unticking Put my plan in my calendar stops every link you made, and it stays off. Your calendar company's copy stays until your calendar drops it, which is usually its next refresh.
- **How long it is kept:** a link is removed after 90 days in which no calendar app has checked it. The 90 days count from the last check, so a calendar that is still subscribed never expires. A link that no calendar app has ever fetched is removed after 7 days. You can make a new link any time.

## Which table answered

Since Release 10.1, when the instant answer is worked out, your browser tells the planner's maintainer, anonymously, which table answered it. It is on unless you untick **Tell the maintainer which table answered** in Setup › Sharing (hint: "anonymous; helps build the tables people need").

- **What is sent:** which kind of table answered the instant answer (yours, one for your gear, your delivery set's, or the main one), which delivery set it was, your delivery set, whether no table exists for your set, your TE range (such as 150-199), and the app version. At most once a day per browser for each answer.
- **What is not sent:** no code for your account, never your player ID or your save.
- **What is kept:** only daily counts, in case we need them later, never shown publicly. We use them to see which tables players need.
- **Turn it off:** untick it in Setup › Sharing. If your browser sends Global Privacy Control or Do Not Track, it is not sent. Your tick is saved online with your other choices, so another device you enter your ID on starts with the same answer. **Withdraw** turns it off too, and so does No thanks on the first-visit banner. An account that loads later in a browser that said No starts with it off. It covers only this count: the artifact and stone details are separate, under **Share my search results**, and need your yes.

## Long searches tell the maintainer they are running

When you start a search that is expected to take 2 hours or more, your page tells the planner's server when it starts and when it stops. There is no switch for this. It stays on while the maintainer is updating the site, and will be switched off later. The maintainer uses it to see that a long search is running, and waits before updating the site. An update makes open pages reload, which would lose the search. The page shows a banner only if the maintainer plans an update of the site while your long search is still running. It says when, and asks you to message Williamthe5thc on Discord so the update waits for it. You can close the banner.

- **What is sent:** a random code made for this one search (not linked to your player ID, an account code, a name or any other record); the kind of search (Fast, Exact, Custom, or By Egg Day); the time it is expected to take; the version of the page (its build time); when it started; and, when it ends, that it ended and why (finished, cancelled, the tab was closed, or failed).
- **What is not sent:** your player ID, your save, your route, your name, your Setup or any account code.
- **Addresses:** no address is stored. The server uses your address only to limit how often one address can start a long search announcement a day, through a keyed code (it cannot be turned back into the address without a secret key) that is deleted after about 3 days.
- **Who sees it:** only the maintainer, privately. A phone note tells the maintainer that a long search started or ended: its kind, its estimated time, when it started and should end, how many are running, and, at the end, why it ended and how long it ran. The note has no search code, no page version and no address.
- **How long it is kept:** deleted about 3 days after the search ends. If a page disappears without saying the search ended, the record is deleted about 3 days after the search should have ended.
- **What it does not do:** it does not check whether the page is still open. If you close the tab, the page tries to say so. If the tab or the browser is lost another way, nothing is sent.
- **No switch:** this is on for every long search for as long as the maintainer is updating the site. It will be switched off later. Nothing about you or your account is sent.

## The owner code

The first time this browser sends something for an account, it makes a random code and keeps it in your browser. It is not made from your player ID. The server stores only a scrambled version (a hash).

It is how you find your own rows (anonymous ones too), how a later run replaces your "best so far" row, how you put a name on an anonymous row later, and how you hide your rows. Rows sent under a name from the same code are shown as one player. Anonymous rows are not linked this way.

## Where it is stored, and for how long

Sent data goes to a small service on Cloudflare (a Cloudflare Worker with Cloudflare's storage). The planner's pages are served separately.

| What | Where | Kept for |
|---|---|---|
| Your save, plans, settings, saved runs, the route you follow, owner code | Your browser | Until you clear site data |
| Search detail on disk (the `.spill` files) | Your browser's private file storage | Until the next run on that screen, or until you clear site data |
| Leaderboard rows and their CSVs | The planner's server | No time limit. They stay until removed by hand. Hiding takes them off public view but does not delete them. |
| Private diagnostics | The planner's server, never served | 180 days |
| Search results shared with the maintainer (and older instant-answer checks) | The planner's server, never served | 180 days |
| The routes you follow | The planner's server, under the key made from your player ID | Removed after 180 days in which you have not used it (see below). The last 5 versions of each goal, for up to 8 goals. |
| Your starting TE, tracker ticks and plan | The planner's server, under the same key | Removed after 180 days in which you have not used it (see below). You can also delete them any time. |
| Your choices and Setup | The planner's server, under the same key | No time limit; the last 5 versions are kept, for each of the two values. |
| Your instant answers | The planner's server, under the same key | No time limit. Up to 8 per account; a new one replaces the one saved longest ago. |
| Version counts | The planner's server | 30 days |
| Which table answered | The planner's server | Daily counts only; no automatic deletion |
| Refused results and their CSVs | The planner's server, never served | 180 days |
| Phone-watch messages | The planner's server (encrypted) | 7 days after the last update |
| Your IP address | Never saved as it is | Used only to slow floods of requests. Held for 2 minutes in a temporary key, and kept as a keyed scramble of the address (an IPv6 address by its /64): 2 days for the daily limit on instant answers, 3 days for the limits on saving your followed route, choices, calendar, runs, long-search announcements and the which-table count. Cloudflare's edge limits count it without storing it |

- **What is removed:** your followed routes and your starting TE, tracker ticks and plan, calendar plan and saved calendar link, after 180 days without use.
- **What counts as use:** the planner reading or saving your online data, in any browser. One day is enough to start the 180 days again.
- **What is not removed:** Setup and sharing choices, saved instant answers, and everything for an account with a calendar link in use. A link is in use until a calendar app has gone 90 days without checking it (7 days if it never did).
- Your own copy in a browser is never touched. After a removal you start fresh the next time you save.
- For this the planner keeps only your scrambled account code and the time you last used it, never your player ID.

Cloudflare, as the host, may keep its own logs. Neither the maintainer nor the planner controls or sees those.

## What the planner's server does

- **Checks every send.** A send that is malformed is rejected. A send that is well formed but cannot be true (ascensions that don't add up, a finish before its start, a start a year ahead, a save over 90 days old, a plan backdated to before its save from a lower TE than the save had, impossibly fast TE gains, more than 60 results from one account in a day) is **quarantined**: stored privately, shown nowhere, deleted after 180 days. You are told "Refused for the leaderboard, but stored. Contact Williamthe5thc on Discord with this code" and given the code and the reasons.
- **Keeps a flagged list** for accounts the planner can't help yet (a long stall on the first ascension, a plan past ten years). It is anonymous except to the browser that sent the run. A send that lacks the details the checks need (its starting TE, each ascension's TE and days, its start and end times) is not refused but goes on that list, flagged unverified and unranked.
- **Folds copies.** The same result sent twice is stored once.
- **Sweeps up once an hour.** It deletes leftover CSV pieces whose row is gone and old counters. Phone-watch messages not updated in 7 days are deleted on the same schedule.
- **Limits floods.** At most 10 sends a minute from one connection. Progress sends at least about 25 minutes apart and at most 48 a day per account. Shared search results (instant-answer records) at most 30 a day from one connection, and 60 a day for the whole server. Changes to the route you follow at most 30 an hour, and changes to your choices and Setup at most 30 an hour (counted apart). Hides and shows at most 200 a day per account. On top of these, Cloudflare counts requests per connection and per kind of request at its edge, without storing anything, and turns away a burst (for example more than 20 sends a minute, or more than 10 version counts a minute).

## Hide from the public

**Hide from the public** is one click on your own rows (in the row details, or in [[My runs]]). It hides them from every public view and stops other people downloading their CSV. You and the planner's maintainer can still see them, and **Show again** undoes it. A hidden row leaves the public lists within about a minute.

For anything else, message **Williamthe5thc** on Discord and say which rows are yours (your name on the Leaderboard, or the row's ID). Rows and CSVs are public while they show, so someone may have saved a copy before you hid them.

## Cookies, ads and counters

- No cookies. No ads. No accounts.
- Two page-view counters run on the main planner page. **GoatCounter** (the counter of the upstream wasmegg tools, run by Carpet) is a simple visit counter that says it does not use cookies. **Cloudflare Web Analytics** is cookie-free too and gives this site's owner aggregated page views. Both see what a browser normally sends, such as your IP address and browser. GoatCounter is sent the page's path only, without the part after the `?`. If you open a link with your player ID in its address, the page takes the ID out of the address as soon as it has read it, but don't share links like that.
- Pages also load pictures and event data from other sites (artifact and egg images, and the event list from GitHub). The cat picture in the plan summary loads only after you click for it.
- If you turn on phone notifications for the phone watch, short notes go through ntfy.sh, and anyone who knows your topic can read them.

## Security

The site sends standard security headers on every response:

- **No content-type guessing** (`X-Content-Type-Options: nosniff`).
- **A referrer policy** that sends only the site's address, not the full page, to other sites.
- **HTTPS only** (Strict-Transport-Security, 180 days).
- **No framing by other sites** (`X-Frame-Options: SAMEORIGIN`).

The pages also carry a **strict script policy** (Content-Security-Policy). Scripts can run only from the site itself, GoatCounter's counter and Cloudflare's analytics beacon. Inline scripts must match a known fingerprint, and there is no `eval`. The page can only fetch from a short list of places: the planner's server and the save relay, GitHub (events), ntfy.sh, and the two counters. Plugins are blocked, and forms can only post back to the site.

### Reporting a problem

See [/.well-known/security.txt](/.well-known/security.txt). It points to the project's GitHub issues: https://github.com/william-egginc/AutoAutoAP/issues. Please don't post a player ID or anything private in a public issue.

## See also

- [[Leaderboard]]
- [[My runs]]
- [[Long runs]] (the phone watch)
- [[Instant answer]]
- [[Getting started]]
- [[FAQ]]
- [[Home]]
