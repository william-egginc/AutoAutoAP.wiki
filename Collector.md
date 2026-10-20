# Collector

The collector is one Cloudflare Worker (`collector/worker.js`, plus `collector/watch.js` for the phone watch) that takes results from the planner, keeps them in one KV namespace, serves the public leaderboard and its JSON, and holds a few private records nobody can read through it.

This page is the technical layer for [[Leaderboard]] and [[Privacy and security]]. Paths are relative to `wasmegg/ascension-planner`. The long-form source is `collector/README.md` (section 2), which also lists the KV cost of every request; this page follows the code where the two differ.

## What it is

- **One Worker, no build step, no dependencies.** `collector/worker.js` is a single file (the leaderboard page is inlined as `LEADERBOARD_HTML`). `collector/wrangler.toml` names it `ascension-chain-collector`, `main = "worker.js"`.
- **Storage: one KV namespace and one D1 database.**
  - KV, binding `SUBMISSIONS`: every board row, CSV, snapshot, counter and private record.
  - D1, binding `WATCH` (database `aap-watch`, schema in `collector/migrations/0001_watch.sql`): only the phone-watch heartbeats. D1 because a watched run writes about 290 times a day and KV's free plan allows 1,000 writes a day for the whole account (`watch.js` header).
  - No R2, on purpose: a gzipped CSV fits KV's 25 MB value limit (measured 15.3 MB of CSV to 0.66 MB gzipped, about 23x), and R2 would need a payment method (`wrangler.toml` comment).
- **One secret, `CSV_UPLOAD_KEY`.** It signs upload tokens and the `acct` tag. Without it the collector still takes rows but refuses every CSV upload with `503` and no row carries `acct`.
- **One cron**, `*/5 * * * *` (see "The cron" below).
- **Why KV and not a database:** "the whole dataset is a few thousand small JSON objects" (`worker.js` header). Everything is shaped around the free plan: about 10 ms of CPU a request, 1,000 KV writes, deletes and lists a day, and 1,000 KV operations per invocation.

## Endpoints

| Method and path | Auth or gate | Limits | What it does |
|---|---|---|---|
| `POST /submit` | None needed. `x-owner-token` optional (required for a provisional row) | 10 a minute per IP (shared with `/claim`, `/hide`); provisional rows 25 min apart and 48 a UTC day per owner code | Validates, quarantines or stores one row, patches the board snapshot. Answers `{ok, id, uploadToken}` and more (below) |
| `POST /submit?quarantine=1` | as above | as above | Same, but a quarantined send answers `200 {ok, quarantined: true, ...}` instead of `422` |
| `POST /claim` | `x-owner-token` whose SHA-256 equals the row's `owner` | 10 a minute per IP | `{id, nickname}`: puts a name on your own row. `403` not yours, `404` unknown id, `400` bad or empty name |
| `POST /hide` | `x-owner-token` (one code), checked on the full hash per row | 10 a minute per IP; 50 rows a call; 200 row changes a UTC day per code | `{ids: [...]}` or `{all: true}` with `hidden: true/false`. Hides or shows your rows on every public read. Deletes nothing |
| `POST /csv?id=` | `x-upload-token` from `/submit` | 8 MB gzipped a request; write-once (`409`) | Stores a row's gzipped CSV, then flips `hasCsv` in the snapshot |
| `POST /csv?id=&part=n&parts=m` | same token | `2 <= m <= 8`, 8 MB a part | A CSV over 8 MB, cut into gzip byte slices. Parts `1..m-1` first, part 0 last seals it (`422` with `missing` otherwise) |
| `POST /csv?id=&run=&deltas=k&len=&crc=` | the provisional row's `csvp:` token plus `x-delta-token` | write-once | The head of a "CSV so far" made of deltas; checks deltas `0..k-1` exist (`422` with `missing`) |
| `POST /csvd?run=&seq=&len=&crc=&count=` | `x-upload-token` = the run's `deltaToken` | `seq` 0 to 255 (`MAX.CSV_DELTAS`), 8 MB a delta; write-once (`409` returns the stored `count`) | One delta of a running run's CSV so far. One write, no snapshot patch |
| `GET /csv?id=` | Public, except a hidden row's CSV: only with its owner code (`403` for anyone else) | none | The CSV as `application/gzip`, `chains-<id>.csv.gz`. Parts and deltas are streamed back as one file |
| `GET /all` (`?final=490`) | Public | Edge-cached 60 s | Every public row on the main board, By a date answers included |
| `GET /leaderboard` (`?final=&limit=`) | Public | Edge-cached 60 s; `limit` default 50, at most 200 | One line per distinct result, copies folded, By a date rows (`deadline` set) left out |
| `GET /mine` | `x-owner-token`, comma list, up to 20 codes (`MAX.OWNER_TOKENS`) | Never cached (`private, no-store`) | The caller's own rows from both boards, anonymous and hidden ones included, each with `yours: true` |
| `POST /instant` | `x-owner-token` required | 8 KB body; 30 a UTC day per code | One opt-in instant answer record, stored privately under `inst:` and never served |
| `GET /flagged` | Public, anonymised; your own rows named when you send your code | Not edge-cached | The flagged board: nickname, note and `acct` removed except on your own rows |
| `POST /watch` | The watch id; content sealed by the browser | 2 KB; one write a minute per id (status changes after 2 s); `503` past 5,000 rows | A sealed heartbeat `{id, iv, ct, status, notify?}`, or `{id, status}` alone (D1) |
| `GET /watch?id=` | Knowing the id | none | `{iv, ct, status, updated, now}`; `404` unknown or expired |
| `GET /` (or `/index.html`) | Public | none | The leaderboard page, inlined in the Worker |
| `OPTIONS *` | none | none | CORS preflight |

Notes on the table:

- **Rate gate** (`floodGate`): `gate:<IP>` holds `{n, until}` with a 60-second window carried in the value, written with a 120-second TTL. It is committed only after a request has done real work, so a refused body costs no write. A `429` carries `retryAfter` in the body because a cross-origin page cannot read `Retry-After`. `/csv`, `/csvd` and `/instant` have no IP gate: a CSV needs a token that only `/submit` hands out, and `/instant` is capped per owner code.
- **`/submit`'s reply** can also carry `duplicate: 'exact' | 'result'`, `dupOf`, `firstAt`, `nickname`, `renamed`, `hidden`, `flagged`, `deltaToken`, and for a `replaces` body `replaced` or `replaceRefused`. A refused provisional send is `429` with `tooSoon: true` (and `dailyCap: true` at the cap).
- **Upload tokens** are HMACs, not stored values (`uploadToken`, `hmacHex`): `csv:<id>` for a final row, `csvp:<id>` for a provisional row, `csvq:<id>` for a quarantined one, `csvd:<run>` for deltas. A signature needs no KV read, which matters because KV is eventually consistent and the CSV follows its row within milliseconds.

## Key prefixes and retention

| Key | What | TTL / retention | Served? |
|---|---|---|---|
| `sub:<finalTE>:<dur>:<id>` | A main-board row. `<dur>` is `round(days * 10000)` zero-padded to 10, so a prefix list is already in duration order | None. Kept until replaced (provisional rows) or deleted by hand | Yes, through the snapshot |
| `flag:<finalTE>:<dur>:<id>` | A flagged-board row (carries `flags`) | None | Yes, anonymised, via `/flagged` |
| `csv:<id>` | A row's gzipped CSV (or a CSV so far, or the head of a delta CSV; metadata `{parts}` or `{run, deltas, crc, len}`) | None. Deleted with a replaced row, or by the sweep as an orphan | Yes, `GET /csv` (owner only when hidden) |
| `csv:<id>:p<n>` | Parts 1..m-1 of a CSV in parts | None. Orphan parts swept after 24 h | Joined into `GET /csv` |
| `csvd:<run>:<seq>` | One delta of a CSV so far, metadata `{len, crc, count, at}` | None. Deleted when a send replaces the row without the same `csvRun`; orphans swept a day old | Stitched into `GET /csv` |
| `extra:<id>` | Private extras: diagnostics, run block, beats | 180 days | Never |
| `inst:<UTC day>:<id>` | Instant answer record | 180 days | Never |
| `instn:<owner 12 hex>:<UTC day>` | Daily count for `/instant` | 2 days | Never |
| `quar:<UTC day>:<id>` | Quarantined send `{row, reasons, extras}`, metadata `{r: codes}` | 180 days | Never |
| `quarcsv:<id>` (and `:p<n>`) | A quarantined send's CSV | 180 days | Never |
| `hidn:<owner 12 hex>:<UTC day>` | Daily count for `/hide` | 2 days | Never |
| `gate:<IP>` | Rate gate | 120 seconds | Never |
| `snap:sub`, `snap:flag` | Board snapshots (below) | None | Line 1 only |
| `gc:state` | The sweep's list cursors and "first seen" times | None | Never |

Nothing serves `extra:`, `inst:`, `quar:` or `quarcsv:`: no route takes a key from a request, and every board read is built from `sub:`, `flag:`, `csv:` and `snap:`. The maintainer reads them with `wrangler kv key get/list --remote`.

## What is stored: the whitelist

The app builds a row by whitelist (`src/search/submission.ts`), and the Worker picks it again by whitelist (`pickSubmission` in `worker.js`). An unknown top-level field never becomes part of the public row; it goes to `extra:<id>` (below) or nowhere.

Stored row fields: `schema`, `nickname`, `note`, `chain`, `ascensions`, `durationDays`, `startLocal`, `endLocal`, `timezone`, `currentTE`, `finalTE`, `effort`, `window`, `holdShifts`, `forceContinue`, `firstAscension`, `firstLeg`, `firstLegOtherHours`, `mode`, `waitingHours`, `artifacts` (best piece per family, labels only), `delivery`, `earnings`, `stones` (with counts), `run`, `epicResearch`, `colleggtibles`, `space`, `proof`, `legs`, `seed`, `chainsPriced`, `startWeekday`, `deliveryScore`, `clothedTE`, `teByEgg`, `backupAgeHours`, `sweep`, `machine`, `source`, `flags`, `integrityMinutes`, `timeOff`, `backupTE`, `build`, `simVersion`, `startUtc`, `endUtc`, `rechecks`, `deadline`, `deadlineAscendAt` (schema 8 only), `provisional`, `progress`, `submittedAt`, `level`, `searched`, and on Light rows only `atOnce` and `lightFrom`.

The Worker then adds `owner` (SHA-256 of the owner code), `receivedAt` (its own clock), sometimes `dupOf` and `hidden`, and privately `provSeq` and `csvRun` on provisional rows.

- **Schemas.** `SCHEMA = 8`; `ACCEPTED_SCHEMAS` is 2 to 8, stored as sent. Why: "the app and the Worker deploy separately", and an exact match once refused every send while 3 shipped first (`worker.js`, comment on `ACCEPTED_SCHEMAS`).
- **Bounds** are in `MAX`. `DURATION_DAYS: 100000` is load-bearing: a huge value once sorted to the top of the key order (`1e24` was stored as `sub:490:000001e+28:...`).
- **Validation is duplicated on purpose**: `validateSubmission` exists in the app and the Worker, and "if they drift, the Worker's copy is the one that matters".
- **`level`** (15 Oct 2026, optional, no schema bump) is the Stronger check level that found the row: one of `light`, `quick`, `normal`, `thorough`, `exhaustive` (`SUBMISSION_LEVELS` in `worker.js` and `src/search/submission.ts`; players read `quick`/`normal`/`thorough` as Fast/Exact/Very high, and `exhaustive` is a sweep or a By a date box run). Anything else is dropped, nothing is refused. A **Light row** (`level: 'light'`, or `effort: 'light'` on a Fastest row; `isLightRow`) may also keep `atOnce` (boolean) and `lightFrom` (`instant`, `earlier` or `lower-te`, where its route came from); on any other row those two are dropped. Light rows exist since the same day: Light's result can be sent with "Share this result" (`src/components/auto/LightShare.vue`), as effort `light` on schema 7 (Fastest) or effort `deadline` on schema 8 (By a date), with no rechecks and no `replaces`.
- **`searched`** (18 Oct 2026, release 4, optional, no schema bump; commit `a22739ce`) is what the search looked at, one line in the CLI's box notation, for example `195-197:2; 209-240:1; 230-260:1; last 300-320; ascensions: 5` (format in `src/search/searched.ts`). `pickSubmission` keeps it only when it is a string: control characters dropped, run through `text()` (so `EI` ids are redacted), cut to `MAX.SEARCHED` = 600 characters, never refused. A non-string is dropped. Old rows have none, and it is never guessed. It is served on `/all` and `/mine` like any row field and is not part of the copy test (the fingerprint and `searchSig` do not read it). The app cleans it the same way before sending (`cleanSearched`: one line, ids redacted, box tokens dropped from the end with `…` when too long, the ascension counts kept). The same text is the CSV's `# searched:` and `# ascensions:` comment lines and the run details' **What was searched**.
- **`simVersion`** (13 Oct 2026, no schema bump) is kept only if it is a plain stamp, `/^[0-9A-Za-z._-]{1,40}$/` (`stamp`). The app sends `SIM_VERSION` from `src/search/simVersion.ts` next to `build`. On instant records it is `simVersion` (the page's simulator) and `gear.tableSim` (the table's, or null), each a string of at most 40 characters (`INSTANT_RECORD`).

### Scrubbing player IDs

- No payload has a player ID field. `scrubText` replaces `EI\d{16}` with `EI[redacted]` in every text field the Worker keeps (`text()`), including `nickname` (40 chars) and `note` (500 chars).
- Private extras (`cleanExtra`, `pickExtras`) drop any key that looks like an id (`idLikeKey`: `id`, `eiid`, anything containing `playerid` or `userid`), redact `EI` ids in strings, cap depth at 6, `diagnostics` at 4 KB and the whole extras at 16 KB.
- The CSV is gzip, so the Worker cannot scan it without spending the CPU it avoids. The app scrubs before compressing. (Since release 4 the CSV's fixed comment wording has no commas, so spreadsheet apps keep each comment on one cell; the Worker never reads the CSV's contents either way.) A hand-made gzip posted to `/csv` is not swept, only size-capped and checked for gzip magic (`1f 8b`).
- Instant records refuse an id-like field and sweep text too.

## Owner code, `owner` and `acct`

- The app keeps a random code per account in the browser (`src/search/owner.ts`) and sends it as `x-owner-token`. The Worker stores only its SHA-256 as `owner` on the record, never served. The snapshots keep the first 12 hex (`OWNER_HEX`) in a private index.
- Uses: your own rows on `/mine` and `/flagged`, `/claim`, naming a row by sending it again with a name, folding a repeated send, replacing your own provisional row, `/hide`, and the private hidden-CSV read. A copy of someone else's row can never rename, replace or merge into theirs.
- **`acct`** is the first 12 hex of `HMAC(CSV_UPLOAD_KEY, 'acct:' + owner hash)` (`acctSigner`). It is on main-board rows that have **both** a nickname and an owner code, and nowhere else. Why: it tells one browser account from someone typing the same name, without the hash leaving KV, and keeping it off anonymous rows stops a reader linking a player's unnamed runs to their name. `/flagged` deletes it. Instant records carry `owner` (12 hex) and `acct` so they line up with board rows.

## Copies, `dupOf` and the fold

A result's fingerprint (`fingerprint`, identical to `contentFingerprint` in `src/lib/leaderboardRank.ts`) is target, chain, plan start to the minute, duration to 1e-4 day, timezone, artifacts, starting TE, window, held shifts, first-ascension setting and time off. The search signature (`searchSig`) is effort, searched space, chains priced, stopped-early, and `provisional` when set; on a Light row it also carries `light`, `atOnce` and `lightFrom`, so a Light row is never an exact copy of a searched row of the same route (other rows' digests did not move).

Between rows from the **same sender** (same owner code, or no code on either side and the same nickname; `sameSender`), `/submit` lists `<board>:<final>:<dur>:` once and compares KV metadata (`metaOf`: `fp`, `s`, `o`, `n`, `at`, `p`, `h`), with no reads:

- **Exact copy** (same fingerprint and search): nothing is stored. The reply names the stored row (`duplicate: 'exact'`, `firstAt`, `nickname`). If both carry the same code and the stored row has no CSV, it gets an `uploadToken` so a failed CSV can follow. If the stored row is anonymous and this copy is named, the stored row takes the name (`renamed: true`).
- **Same result, other search:** stored as its own row (`duplicate: 'result'`). `dupOf` points at the first copy only when both are named or both anonymous, and never at a provisional or hidden row. Why: `dupOf` is public, and a link between a named and an anonymous row would say whose the anonymous run is.
- **Different senders:** stored as usual.

KV is eventually consistent, so two copies seconds apart can both land. `/leaderboard`'s `foldCopies` is the backstop: one line per fingerprint, `copies: n`, and only the earliest copy's sender may stand for or name the group.

On the page, a newer row of the same plan replaces an older one in the board's ranking only when both are the same kind of measurement: both Light or both searched (`sameMeasurement` in `src/lib/leaderboardRank.ts`, 15 Oct 2026). Why: Light prices a route ascending at once from routes it was handed, a search prices what it found, and the two prices of one route differ, so a Light row never replaces a searched one (or the other way round).

## Provisional rows and their replacement

"Send best so far" and "Send my progress every ..." send `provisional: true` with `progress: {done, total}`.

- A provisional send needs an owner code (`400` without), at least 25 minutes since the sender's last one (`PROVISIONAL_GAP_MS`, read from both snapshots' owner index), and at most 48 a UTC day per code (`PROVISIONAL_PER_DAY`, counted from `provSeq` with no KV operation). The app waits 30 minutes.
- Its upload token is `csvp:`, so its CSV is a "CSV so far" (`partial: true`). The board page labels it, and Insights reads only final rows' CSVs.
- The run's next send or its final row carries `replaces: <id>`. **Only the same sender** (full owner hash equal) may replace, and **only a provisional row**. A valid replace stores the new row, then deletes the old row's key, its `csv:` (and parts) and its `extra:`, and its deltas unless the new row has the same `csvRun` (`deleteRow`). A refused replace stores the new row anyway and says why in `replaceRefused`.
- A crashed run can name a row already replaced: each provisional row remembers the last 4 rows its chain replaced (`PROVISIONAL_HOPS`), and the Worker follows the chain to the row still up (`successorOf`).
- A final row is never folded into the provisional row it replaces, and never gets `dupOf` to one. There is no expiry: an abandoned run leaves its provisional row up, tagged "in progress".

## Hidden rows (`/hide`)

The contract, from `worker.js` ("hidden rows") and `worker.spec.js`:

- The record gets `hidden: true` and key metadata `h: 1`; in the snapshot the row moves to the private second line (`hid`). Line 1, which is the `/all` body and the source of `/leaderboard`, `/flagged` and every app view, never holds it, and `count` and `finals` do not count it.
- **Gone from `/all` within about a minute**: the edge cache is dropped at once; KV's own read cache can serve the old snapshot for up to 60 s elsewhere.
- **The CSV answers `403`** to anyone without the row's owner code (`200`, `private, no-store` with it).
- **Caps:** 50 rows a call (`MAX.HIDE_IDS`; `all: true` past that answers `more: true`), 200 row changes a UTC day per code (`HIDE_PER_DAY`, key `hidn:`), plus the 10-a-minute IP gate. A call that changes nothing writes only the gate.
- A row that is not yours and an id nobody sent both come back in `missing`, so the call cannot test whether someone else's row exists.
- Still sees it: `/mine` (with `hidden: true`), `/claim`, `replaces`, the progress ration, the 60-a-day count and the sweep. A copy of a hidden result stays hidden; a row replacing a hidden progress row is stored hidden. Only `hidden: false` shows it again.
- Rolling the Worker back to before `/hide` would show hidden rows again.

## Quarantine

Since 11 Oct 2026 a send that passes validation but "cannot be true" is quarantined (`quarantineReasons`, thresholds in `QUAR`). A rule only reads fields the row carries.

| Code | Quarantined when |
|---|---|
| `contradicts-itself` | the app flagged it (a leg's delivery under half the leg before) |
| `target-not-last` | the chain does not end at `finalTE` |
| `ascensions-disagree` | `ascensions` is not the chain's length |
| `first-checkpoint-reached` | `chain[0] <= currentTE` |
| `legs-disagree` | the legs' TEs are not increasing, skip a stop, or end elsewhere |
| `leg-not-positive` | a leg of 0 days or less. Since 15 Oct 2026 a first leg that is a continue may be exactly 0 days: the run under way had already passed its first stop when the plan starts (a save older than the plan start). A negative leg, or 0 on any other leg, is still refused |
| `legs-sum` | legs total vs `durationDays` off by more than max(3 d, 1%) (`LEGS_SUM_DAYS`, `LEGS_SUM_FRACTION`), plus whole days of time off on the long side |
| `impossible-te-jump` | a leg gains more than 3 TE a day (`LEG_TE_PER_DAY`), except a first-leg continue |
| `too-fast` | `(finalTE - currentTE) / durationDays` over 2 TE a day (`PLAN_TE_PER_DAY`) |
| `no-delivery` | every leg peaks at 0 q/hr, except By a date answers |
| `delivery-collapse` | a leg's peak under half the leg before (`COLLAPSE_RATIO: 0.5`) |
| `finish-before-start` | `endUtc <= startUtc` |
| `times-disagree` | `endUtc - startUtc` vs `durationDays` off by over 1 day (`SPAN_DAYS`) |
| `start-out-of-range` | `startUtc` more than 365 days after receipt (`START_DAYS`; before is fine) |
| `after-deadline` | a schema-8 answer ending over a day after its `deadline` (`DEADLINE_DAYS`) |
| `save-age` | `abs(backupAgeHours)` over 90 days (`SAVE_AGE_HOURS`), read from the raw body |
| `backdated-start` | since 16 Oct 2026 (deployed with release 2): `backupAgeHours < -1` (the plan starts more than an hour before the save it was made from) **and** `currentTE < backupTE` (it starts from a TE below that save's own). Either alone is allowed: a start before the save alone is the what-if feature (the board drops those), and a lower TE alone is the app's `contradicts-itself` check. Together they claim an earlier build point while the eggs laid come from the save, which finishes days sooner than any real plan. Two rows from 14 Sep did this and ranked first until the maintainer hid them; 0 of 267 live rows hit the rule when it shipped (commit `9479494f`). Reason text: "it starts N hours before the save it was made from, and from TE X when that save already had TE Y" |
| `too-many-today` | the owner code already has 60 rows on that board in the last 24 h (`ROWS_PER_DAY`; not for provisional sends) |

Each threshold was set against the live board of 11 Oct 2026 (215 rows); the README table gives the margin each had, and only `target-not-last` caught a live row (a test run). `backdated-start` came later and was checked against the 267 live rows of 16 Oct 2026. The fields it reads are sent by the app (`src/search/submission.ts`): `backupAgeHours` is signed since schema 7 (plan start minus save time, in hours, held to a year either way), and `backupTE` is the save's own TE.

- **Message**, exactly (`quarantineMessage`): "Refused for the leaderboard, but stored. Contact Williamthe5thc on Discord with this code: &lt;id&gt;".
- **Id**: 8 hex of SHA-256 over sender, fingerprint and search, so a resend gets the same code and the same day costs a read, not a write.
- **Answer**: with `?quarantine=1`, `200 {ok: true, quarantined: true, id, reasons, reasonText, message, uploadToken}`; without, `422 {error, quarantined: true, id, reasons, reasonText, problems: [message]}` and no token, because an older app would not know where its CSV went.
- Stored at `quar:<day>:<id>` with its CSV at `quarcsv:<id>`, 180 days, never served. `contradicts-itself` used to go to the flagged board.

## The flagged board

A row with `flags` goes under `flag:` instead of `sub:`, so `/all`, `/leaderboard` and every analysis on them never see it. Kept flags are `integrity-stall` and `decades-long` (a plan past 3,652.5 days, `DECADES_LONG_DAYS`, is flagged whatever the client sent). `/flagged` strips nickname, note and `acct` except on the caller's own rows, and leaves hidden rows out even for their owner (they are in `/mine`). Why: "a stalled account is nobody's business, except the owner's".

## Snapshots: how `/all` is composed

Each board is one value, `snap:sub` or `snap:flag`, read by every view: one KV read and no list.

- **Two lines.** Line 1 is exactly the `/all` response: `{"builtAt":…,"v":3,"settleAt":…,"finals":[490],"count":N,"rows":[…]}` (`SNAP_VERSION = 3`). Line 2 is private: `own` (id to owner 12 hex), `prov` (provisional sequence and run), `hid` (hidden rows) and `dup`. Never served.
- **Text, not JSON.** Every row is written with `id` first and `hasCsv` second, so the Worker splits, filters and patches rows as text. An unfiltered `/all`, or `/all?final=490` when every row is for 490, is sent as stored bytes. Why: parsing and re-serialising a few hundred rows would eat most of the ~10 ms CPU budget.
- **Writes patch, never re-list.** `/submit`, `/claim`, `/hide` and `/csv` read the snapshot, change one row and write it back, before answering, so a CSV or a "Put my name on it" that follows finds the row. The first version rebuilt from `list()` on every write and lost rows, because a list lags a write by up to a minute.
- **settleAt.** Every patch stamps `settleAt = now + 90 s` (`SETTLE_MS`). The first read after that settles the board once: lists rows and CSV ids, reads only rows the snapshot lacks or whose name or `h` changed, flips `hasCsv`, and drops a row KV no longer lists once it is over 10 minutes old (`UNLISTED_GRACE_MS`). A snapshot untouched for a day settles anyway (`SNAP_MAX_AGE_MS`). A first build reads at most 300 rows a request (`SETTLE_MAX_GETS`) and continues on the next read. A refused snapshot write is tried once more 1.1 s later (`PUT_RETRY_MS`).
- **Caching.** `/all` and `/leaderboard` go through the Cache API for 60 s (`EDGE_CACHE_S`) and are dropped after each write's patch (`dropEdgeCache`); the browser is told `no-cache`. The Cache API works only on a custom domain; on `*.workers.dev` every view costs its KV read.
- Rows from `/all` carry `id` and `hasCsv` (from the snapshot), `receivedAt`, and where set `dupOf` and `acct`. `owner`, `provSeq`, `csvRun` and `hidden` never appear in row text (`NOT_FROM_RECORD`).

## The cron and the hourly sweep

`scheduled()` runs every 5 minutes (`wrangler.toml` `crons = ["*/5 * * * *"]`):

- **Every run:** `watchCron` (D1). A run still marked `running` that has not reported for 15 minutes and has an ntfy topic gets one note ("stopped reporting"); `alerted` is set first so it never repeats.
- **The run in the first 5 minutes of each hour** (`prune: minute < 5`): also deletes watch rows not updated in 7 days.
- **The run at :30 to :34 UTC:** `sweepGarbage`, one KV prefix chosen by UTC hour (`sweepPrefixOf`):

| UTC hour | Prefix | Deletes |
|---|---|---|
| 11 and 23 (`CSVD_HOURS`) | `csvd:` | a delta whose run no row on either board names (`prov` entries), once its `metadata.at` is 24 h old |
| `hour % 3 == 0` | `csv:` | a whole CSV whose row is on neither snapshot, and a part `csv:<id>:p<n>` whose `csv:<id>` was never sealed. Only after it was an orphan on two sweeps at least 24 h apart (`GC_GRACE_MS`, first-seen times in `gc:state`). A sealed orphan's parts go with it. Skipped while either snapshot is missing |
| `hour % 3 == 1` | `gate:` | counters with no expiration (only an older Worker wrote those) |
| `hour % 3 == 2` | `instn:` | the same, for instant-record counters |

Limits per run: 1 list of at most 1,000 keys (a cursor in `gc:state` walks a longer prefix an hour at a time), 1 read of `gc:state`, for `csv:` and `csvd:` the 2 snapshot reads, at most 20 reads to check part parents (`GC_MAX_READS`), at most 10 deletes (`GC_MAX_DELETES`), and 1 write only when the state changed. First-seen entries are forgotten after 7 days untouched and capped at 2,000. Rows (`sub:`, `flag:`) are never swept.

## CORS, public and private

- **CORS** (`CORS` in `worker.js`): `access-control-allow-origin: *`, methods `GET,POST,OPTIONS`, headers `content-type, x-upload-token, x-owner-token, x-delta-token`. There is no origin allow-list. That is what lets the Explorer be hosted anywhere (GitHub Pages included).
- **Public, no code:** `GET /`, `/all`, `/leaderboard`, `/csv?id=` of a row that is not hidden, `/flagged` (anonymised), `GET /watch?id=` (ciphertext only).
- **Needs the owner code:** `/mine`, `/claim`, `/hide`, `/instant`, a hidden row's CSV, the names on your own flagged rows.
- **Never served:** `extra:`, `inst:`, `quar:`, `quarcsv:`, `instn:`, `hidn:`, `gate:`, `gc:state`, snapshot line 2, `owner`, `provSeq`, `csvRun`, the watch row's ntfy topic.
- **IP addresses** are read only for the rate gate and live as the key name `gate:<IP>` for 120 seconds. The `worker.js` header comment says a 60-second TTL; the code (`floodGate`) uses 120.

## How the app finds the collector

- **Build-time `VITE_SUBMIT_URL`**, for example `https://<worker>/submit`. `src/stores/chainSearch.ts` reads it (or `globalThis.__AAP_SUBMIT_URL__`, set by the command line, below) and derives the board URL by dropping `/submit`. Unset, the Submit button is hidden, only "Save the file instead" is offered, and the Leaderboard (`#/compare`), My runs and Science are not shown (`src/App.vue`). `.env.local` (gitignored) usually holds it.
- **The command line** (`scripts/fastsearch.ts` `chooseCollector`, since commit `a9cfd568`, live with release 3): `--collector URL` first (normalised to end in `/submit`), then the build's `VITE_SUBMIT_URL`, then `PUBLIC_COLLECTOR`, the public board's `/submit`, the one the live site sends to. Why: a fresh clone has no `.env.local`, so its build had no collector, and `--submit` printed "no collector configured" and quietly ended. When it falls back to the default it prints the address. A send to anything not on this machine still needs `--yes` (`src/search/offline.ts` `checkSendAllowed`); a site search with `--submit` and no `--yes` (and no `--dry-run`) stops with exit code 1 before `--out` makes its directory. Since commit `74bca782` (release 4) the `--help` text for `--collector` says so too: "default: the collector this build was made with, else the public board".
- **The Explorer (Insights, `explorer.html`)** resolves its base in order: `?collector=https://…` on the page URL (only http/https), then `VITE_SUBMIT_URL` minus `/submit`, then a box on the page (`src/explorer/collector.ts` `resolveCollectorBase`).
- **Explorer prefetch.** The Vite plugin `aap-collector-early-start` (`vite.config.ts`) writes a `<link rel="preconnect" crossorigin>` and a small script into `explorer.html` that starts `fetch(base + '/all')` while the bundle downloads, leaving it on `window.__aapEarlyAll`. `prefetchAll` adopts it (or starts its own just before mount), and `fetchAll` uses it once, for the same base, if under a minute old (`EARLY_MAX_AGE_MS`). Skipped when `?collector=` is set.

## Running its specs

The collector specs are plain JS next to the Worker: `collector/worker.spec.js`, `quarantine.spec.js`, `csvDeltas.spec.js`, `uploadParts.spec.js` and `watch.spec.js`. `vitest.config.ts` includes `collector/**/*.spec.js`, so they run with the rest:

```bash
pnpm test                         # package.json "test": "vitest run" (everything)
pnpm vitest run collector/        # only the collector specs
```

`vitest.config.ts` sets `VITE_SUBMIT_URL: ''` for specs, so a checkout with a real collector in `.env.local` never posts to it. `worker.spec.js` uses an in-memory KV stand-in and checks, among others, that a diagnostics string appears in no served response and that each request costs what the README's cost table says. To try the Worker locally: `npx wrangler dev` from `collector/`, and `npx wrangler deploy --dry-run --config "$PWD/wrangler.toml"` to check bindings without publishing. The absolute `--config` path matters: a bare `wrangler deploy` from `collector/` finds the planner's `package.json` and offers to deploy the whole planner as a new Worker.

## See also

- [[Leaderboard]], [[My runs]] and [[Privacy and security]], the player view of the same thing (My runs reads `/all` and `/mine`; `src/search/myBoardRows.ts`)
- [[Long runs]], for progress sends and the phone watch
- [[Architecture]] and [[Technical overview]]
- [[Analytics and open questions]], what the collected data has shown
- [[Contributing and upstream sync]]
