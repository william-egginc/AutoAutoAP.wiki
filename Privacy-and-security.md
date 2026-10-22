# Privacy and security

Your save stays in your browser, nothing goes to the leaderboard unless you press a button, and your player ID is never sent to it. This page has the details.

This is an unofficial fan tool, built on Joo's Auto Ascension Planner and the wasmegg tools. It is not affiliated with, or endorsed by, Auxbrain. The short version is on the site's own About and privacy page (about.html); this page goes further.

## Where your save comes from

The planner fetches your save from the game's server through a small relay that Williamthe5thc runs on Cloudflare (a Cloudflare worker of their own; the live site's build sets it). The relay passes your player ID to the game server and your save back to your browser. It stores nothing, logs nothing, and only talks to the game's servers. Cloudflare, as the host, keeps ordinary request statistics.

The planner does not send your save or your player ID anywhere else.

## What stays in your browser

The planner runs in your browser. It keeps these in the browser's own storage on your computer:

- **Your save and player ID.** The latest save is kept so the page opens quickly. Saves that a saved run or saved answer needs are kept with it (at most 30 saves or 40 MB; the oldest go first).
- **Your plans**, the plan library and the plan you are working on.
- **Settings**: search choices, filters, workers, the Stronger check level, which sections are folded, date style, which of the Leaderboard and Science tabs show (`aap.tabs`), and the Leaderboard's "Show runs from older simulators" switch.
- **Your setup, per account**: your hours, hold shifts, time off and first ascension, kept for each account under a key made from a SHA-256 hash of its player ID (`aap-setup:` and the hash), never the ID itself. Your setup says "Remembered for this account" with a **Reset to defaults** link. The plan start is never remembered, and workers and the Stronger check level stay one per browser, since they describe the computer, not the account.
- **Saved runs and saved answers**, unfinished runs, check history, and up to 3 unsent results with their CSVs.
- **Sharing choices, per account**: your yes to the acknowledgement, "Send my CSV too", diagnostics, "Keep sharing my checks", the Stepping away? options, a science sweep's "I understand", and your "Credit me as" name. The choices are kept under `aap-consent:` and the same kind of hash, never the player ID. Choices this browser used to keep for every account were moved once to the first account that loaded, then deleted, so a second account never inherits them.
- **Your answer to Help improve the planner** (`aap.study`, one per browser; see below). It holds Yes, No thanks or withdrawn, when you answered, the four ticks, whether you chose a name or anonymous, and, for each account that answered, the same kind of SHA-256 hash as above with that account's yes, no, or a withdraw still to apply. No player ID and no name. The name itself is your **Credit me as** name, kept with the sharing choices above.
- **The owner code**: a random code per account (see below).
- **What My runs remembers**: up to 12 timezone and gear combinations seen for each account, so your own runs are still recognised after your gear changes. Filed under a scrambled form of the account, never sent. See [[My runs]].

Nothing expires them. They stay until you clear them.

### How to clear it

There is no "delete my data" button in the planner. Use your browser instead:

- **Chrome / Edge:** click the icon left of the address, then **Site settings** (or **Cookies and site data**) and **Delete data**.
- **Firefox:** click the padlock, then **Clear cookies and site data**.
- **Safari:** Settings, **Privacy**, **Manage Website Data**, find the site, **Remove**.

This removes your saves, plans, settings, saved runs and the owner code. After that this browser gets a new owner code, and rows you already sent can't be claimed or hidden from it.

## What is sent, and only when you press a button

Nothing goes to the leaderboard until you tick the box that says you understand what is sent, then press **Share this result**, **Find and submit** or **Send it now**. Light's result has its own **Share this result** box too ([[Search nearby]]). See [[Leaderboard]] for the buttons. A Yes in **Help improve the planner** (below) ticks that box for you, for the account on screen, but you still press a button to send a run.

Every consent box works the same way:

- **Per account.** Your yes belongs to the account it was given for. Switching account loads that account's own choices, and a yes is never carried from one account to another.
- **Remember my choice for this account.** On, the yes is kept in this browser until you withdraw it. Off, it lasts for this visit only.
- **Folds to one line.** A remembered yes shows as one line with a tick and **Change**. Unticking that line turns it off in one click.
- **Withdraw stops sends at once.** Withdrawing (or unticking) takes the yes back straight away. A run's final send, Send best so far, automatic progress sends, a run carried on after a crash, and kept unsent results all check the live choice, so nothing more is sent.
- **A remembered yes sends nothing by itself.** You still press a button.

| What | When | Who sees it |
|---|---|---|
| A leaderboard row | You press a send button | Public |
| The CSV of every route priced | With a row, if "Send my CSV too" is ticked (starts ticked once you agree); always on the Science sweep page | Public |
| Private diagnostics | Only if you tick "Also send diagnostics" | Never shown publicly |
| Instant-answer checks | Only if you turn on "Share this check" or "Keep sharing my checks" | Never shown publicly |
| Progress sends | Only if you press "Send best so far" or turn on "Send my progress every N" | Public, marked in progress, replaced by the final |
| Phone watch status | Only if you turn on the phone watch ([[Long runs]]) | Encrypted; only your phone link can read it |

Sends are anonymous unless you type a name into the **Credit me as** box.

### Help improve the planner

Once a save is loaded, a box under the tabs, **Help improve the planner**, asks once in each browser. It only shows on a copy of the site with a leaderboard behind it. It adds nothing new to what can be sent. Its four ticks are the sharing choices above, all ticked when the box opens:

- Share my runs on the leaderboard when I press a share button
- Send my CSV with them (public)
- Send private diagnostics with them
- Keep sharing my checks (private, anonymous)

It also asks **Credit me as** (a name) or **Stay anonymous**.

- Every choice starts unticked. **Yes, help improve it** stays off until you tick at least one (the box says "Tick at least one to say yes, or press No thanks."). Yes turns on the choices you ticked, and your credit, for the account on screen only. Anything you leave unticked stays off, and you can turn it on later in Setup.
- After Yes, the box doesn't come back in this browser, also after a reload or in a new tab. Another account loaded later gets a one-line strip instead: "Use the same choices for this account?", with **Yes, for this account** and **Not this account**. Nothing is set for that account until you press one.
- **No thanks** changes nothing and is not asked again in this browser.
- Nothing goes until you press a button, except the checks you agreed to keep sharing.
- Change or withdraw it in Setup › Help improve the planner. Withdrawing stops what is sent from then on. It turns off sharing for every account in this browser that said yes in the box (the account on screen at once, the others the next time they load). An account that agreed under a share button keeps that choice. What was already sent stays. The CSV choice is left as it is (with sharing off, no CSV can go).

The answer is kept in `aap.study` (see "What stays in your browser" above).

### What a leaderboard row contains

- **The plan:** the route and its times, the days each leg takes, your starting TE and target (or deadline).
- **When:** your start and end times and your time zone.
- **Your hours and time off:** the hours window the run was planned around (or "any time"), whether shifts were held, and the time-off dates it was priced with.
- **What it was simulated with:** your artifacts, stones and research that the plan uses.
- **The search:** its settings, how long it ran, and on what kind of computer (cores, workers, minutes).
- **How it was found:** the level that found it (Light, Fast, Exact, Very high or Exhaustive). A Light row also says whether it was priced ascending at once and where its route came from (the instant answer, your earlier routes, or one TE lower).
- **Who:** the name you chose to be credited as, if any, and the scrambled owner code (never shown).

The Leaderboard shows most of this. Some fields, such as the time-off dates and each egg's TE, are not listed on the page, but they are in the public row data anyone can download, and time off is also in the CSV. See "What a public row shows" on [[Leaderboard]].

Names and notes you type are public, so keep them free of anything personal. The time zone, start time, hours, time off and inventory can also point to one account if someone knows that account well.

### Calendar reminders

My runs can add your plan's shifts and prestiges to a calendar. The planner builds them in your browser and sends nothing. **Download .ics** is a file download. **Add to Google Calendar** opens Google's own page with the event's title and words in its address, so Google sees those when you open it. The words say which shift or prestige and when, and which save it came from. Anything shaped like a player ID is taken out first.

### What is never sent to the leaderboard

- **Your player ID.** It is not a field in anything that is sent. The planner and the server both remove anything shaped like one from names and notes, and the planner removes it from the CSV before compressing it.
- **Your game save.**

## The owner code

The first time this browser sends something for an account, it makes a random code and keeps it in your browser. It is not made from your player ID. The server stores only a scrambled version (a hash).

It is how you find your own rows (anonymous ones too), how a later run replaces your "best so far" row, how you put a name on an anonymous row later, and how you hide your rows. Rows sent under a name from the same code are shown as one player. Anonymous rows are not linked this way.

## Where it is stored, and for how long

Sent data goes to a small service on Cloudflare (a Cloudflare Worker with Cloudflare's storage). The planner's pages are served separately.

| What | Where | Kept for |
|---|---|---|
| Your save, plans, settings, saved runs, owner code | Your browser | Until you clear site data |
| Leaderboard rows and their CSVs | The collector | No time limit. They stay until removed by hand. Hiding takes them off public view but does not delete them. |
| Private diagnostics | The collector, never served | 180 days |
| Instant-answer checks | The collector, never served | 180 days |
| Refused results and their CSVs | The collector, never served | 180 days |
| Phone-watch messages | The collector (encrypted) | 7 days after the last update |
| Your IP address | Not in any record | Used only to slow floods of requests, held for 2 minutes in a temporary key |

Cloudflare, as the host, may keep its own logs. Neither the maintainer nor the planner controls or sees those.

## What the collector does

- **Checks every send.** A send that is malformed is rejected. A send that is well formed but cannot be true (legs that don't add up, a finish before its start, a start a year ahead, a save over 90 days old, a plan backdated to before its save from a lower TE than the save had, impossibly fast TE gains, more than 60 results from one account in a day) is **quarantined**: stored privately, shown nowhere, deleted after 180 days. You are told "Refused for the leaderboard, but stored. Contact Williamthe5thc on Discord with this code" and given the code and the reasons.
- **Keeps a flagged board** for accounts the planner can't help yet (a long stall on the first ascension, a plan past ten years). It is anonymous except to the browser that sent the run.
- **Folds copies.** The same result sent twice is stored once.
- **Sweeps up once an hour.** It deletes leftover CSV pieces whose row is gone and old counters. Phone-watch messages not updated in 7 days are deleted on the same schedule.
- **Limits floods.** At most 10 sends a minute from one connection. Progress sends at least about 25 minutes apart and at most 48 a day per account. Instant-answer checks at most 30 a day per account. Hides and shows at most 200 a day per account.

## Hide from the public

**Hide from the public** is one click on your own rows (in the row details, or in [[My runs]]). It hides them from every public view and stops other people downloading their CSV. You and the planner's maintainer can still see them, and **Show again** undoes it. A hidden row leaves the public lists within about a minute.

For anything else, message **Williamthe5thc** on Discord and say which rows are yours (your name on the board, or the row's ID). Rows and CSVs are public while they show, so someone may have saved a copy before you hid them.

## Cookies, ads and counters

- No cookies. No ads. No accounts.
- Two page-view counters run on the main planner page. **GoatCounter** (the counter of the upstream wasmegg tools, run by Carpet) is a simple visit counter that says it does not use cookies. **Cloudflare Web Analytics** is cookie-free too and gives this site's owner aggregated page views. Both see the page address you open and what a browser normally sends, such as your IP address and browser. If you open a link with your player ID in its address, they would see that address, so don't share links like that.
- Pages also load pictures and event data from other sites (artifact and egg images, and the event list from GitHub). The cat picture in the plan summary loads only after you click for it.
- If you turn on phone notifications for the phone watch, short notes go through ntfy.sh, and anyone who knows your topic can read them.

## Security

The site sends standard security headers on every response:

- **No content-type guessing** (`X-Content-Type-Options: nosniff`).
- **A referrer policy** that sends only the site's address, not the full page, to other sites.
- **HTTPS only** (Strict-Transport-Security, 180 days).
- **No framing by other sites** (`X-Frame-Options: SAMEORIGIN`).

The pages also carry a **strict script policy** (Content-Security-Policy). Scripts can run only from the site itself, GoatCounter's counter and Cloudflare's analytics beacon. Inline scripts must match a known fingerprint, and there is no `eval`. The page can only fetch from a short list of places: the collector and save relay, GitHub (events), ntfy.sh, and the two counters. Plugins are blocked, and forms can only post back to the site.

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
