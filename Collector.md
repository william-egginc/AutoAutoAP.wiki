# Collector

The collector is one Cloudflare Worker (`collector/worker.js`, plus `collector/watch.js` for the phone watch, `collector/follow.js` for the routes players follow, `collector/prefs.js` for each account's sharing choices and Setup, `collector/answers.js` for each account's newest instant answers, `collector/sync.js` for synced records and the one-call forget, `collector/cal.js` for calendar feeds, `collector/pin.js` for the optional PIN, `collector/acct.js` for salted account keys, `collector/tablepick.js` for the table count, and `collector/buildcount.js` for the build count) that takes results from the planner, keeps them in one KV namespace, serves the public leaderboard and its JSON, holds a few private records nobody can read through it, and keeps each player's followed route, sharing choices and Setup online.

This page is the technical layer for [[Leaderboard]] and [[Privacy and security]]. Paths are relative to `wasmegg/ascension-planner`. The long-form source is `collector/README.md` (section 2), which also lists the KV cost of every request; this page follows the code where the two differ.

## What it is

- **One Worker, no build step, no dependencies.** `collector/worker.js` is a single file (the leaderboard page is inlined as `LEADERBOARD_HTML`). `collector/wrangler.toml` names it `ascension-chain-collector`, `main = "worker.js"`.
- **Storage: one KV namespace and one D1 database.**
  - KV, binding `SUBMISSIONS`: every board row, CSV, snapshot, counter and private record.
  - D1, binding `WATCH` (database `aaap-watch`, schema in `collector/migrations/`): the phone-watch heartbeats (`0001_watch.sql`), the followed routes (`0002_follow.sql`), the daily build counts (`0003_buildcount.sql`) the saved sharing choices and Setup (`0004_prefs.sql`, table `prefs`) and the saved instant answers (`0006_answers.sql`, table `answers`), the synced records (`0008_synced.sql`, table `synced`), the calendar links (`0009_cal_feeds.sql`, table `cal_feeds`), the optional PIN (`0010_pin.sql`, table `pin`) and the table count (`0011_table_picks.sql`), nothing from the Leaderboard. D1 because a watched run writes about 290 times a day and KV's free plan allows 1,000 writes a day for the whole account, shared with the Leaderboard's rows (`watch.js` and `follow.js` headers).
  - No R2, on purpose: a gzipped CSV fits KV's 25 MB value limit (measured 15.3 MB of CSV to 0.66 MB gzipped, about 23x), and R2 would need a payment method (`wrangler.toml` comment).
- **One secret, `CSV_UPLOAD_KEY`.** It signs upload tokens and the `acct` tag. Without it the collector still takes rows but refuses every CSV upload with `503` and no row carries `acct`.
- **One cron**, `*/5 * * * *` (see "The cron" below).
- **One plain variable**, `RANK_NEEDS_EVIDENCE = "1"` (`[vars]` in `wrangler.toml`): rows without the fields the checks need are flagged `unverified` instead of ranked (see "The flagged board"). Deleting the line turns the rule off without a code change; a collector without the variable (a fork, the older specs) behaves as before.
- **Edge rate-limit bindings** (`[[ratelimits]]` in `wrangler.toml`, Cloudflare's Workers rate-limit binding, on since Oct 21, 2026): per address and per endpoint, counted at the edge, not in KV or D1, so a refused request costs no read or write. `period` can only be 10 or 60 s, and the counts are per Cloudflare location and approximate: a brake on a flood, not a quota. A missing binding means no per-address limit (`edgeLimited` in `worker.js`). See "Edge rate limits" below.
- **Why KV and not a database:** "the whole dataset is a few thousand small JSON objects" (`worker.js` header). Everything is shaped around the free plan: about 10 ms of CPU a request, 1,000 KV writes, deletes and lists a day, and 1,000 KV operations per invocation.

## Endpoints

| Method and path | Auth or gate | Limits | What it does |
|---|---|---|---|
| `POST /submit` | None needed. `x-owner-token` optional (required for a provisional row) | 20 a minute per address at the edge (`SUBMIT_LIMITER`), then 10 a minute per IP (shared with `/claim`, `/hide`); provisional rows 25 min apart and 48 a UTC day per owner code | Validates, quarantines or stores one row, patches the main board's snapshot. Answers `{ok, id, uploadToken}` and more (below) |
| `POST /submit?quarantine=1` | as above | as above | Same, but a quarantined send answers `200 {ok, quarantined: true, ...}` instead of `422` |
| `POST /claim` | `x-owner-token` whose SHA-256 equals the row's `owner` | 20 a minute per address at the edge, then 10 a minute per IP | `{id, nickname}`: puts a name on your own row. `403` not yours, `404` unknown id, `400` bad or empty name |
| `POST /hide` | `x-owner-token` (one code), checked on the full hash per row | 20 a minute per address at the edge, then 10 a minute per IP; 50 rows a call; 200 row changes a UTC day per code | `{ids: [...]}` or `{all: true}` with `hidden: true/false`. Hides or shows your rows on every public read. Deletes nothing |
| `POST /csv?id=` | `x-upload-token` from `/submit` | 8 MB gzipped a request; write-once (`409`); 120 a minute per address at the edge (`UPLOAD_LIMITER`, counted apart from `/csvd`) | Stores a row's gzipped CSV, then flips `hasCsv` in the snapshot |
| `POST /csv?id=&part=n&parts=m` | same token | `2 <= m <= 8`, 8 MB a part | A CSV over 8 MB, cut into gzip byte slices. Parts `1..m-1` first, part 0 last seals it (`422` with `missing` otherwise) |
| `POST /csv?id=&run=&deltas=k&len=&crc=` | the provisional row's `csvp:` token plus `x-delta-token` | write-once | The head of a "CSV so far" made of deltas; checks deltas `0..k-1` exist (`422` with `missing`) |
| `POST /csvd?run=&seq=&len=&crc=&count=` | `x-upload-token` = the run's `deltaToken` | `seq` 0 to 255 (`MAX.CSV_DELTAS`), 8 MB a delta; write-once (`409` returns the stored `count`); 120 a minute per address at the edge (`UPLOAD_LIMITER`) | One delta of a running run's CSV so far. One write, no snapshot patch |
| `GET /csv?id=` | Public, except a hidden row's CSV: only with its owner code (`403` for anyone else) | 120 units a minute per address at the edge (`READ_LIMITER`; one a request, more for a file joined from parts or deltas) | The CSV as `application/gzip`, `chains-<id>.csv.gz`. Parts and deltas are streamed back as one file |
| `GET /all` (`?final=490`) | Public | Edge-cached 60 s; a cache miss counts against `READ_LIMITER` (120 a minute per address) | Every public row on the main board, By Egg Day answers included |
| `GET /leaderboard` (`?final=&limit=`) | Public | Edge-cached 60 s, misses as `/all`; `limit` default 50, at most 200 | One line per distinct result, copies folded, By Egg Day rows (`deadline` set) left out |
| `GET /mine` | `x-owner-token`, comma list, up to 20 codes (`MAX.OWNER_TOKENS`) | Never cached (`private, no-store`) | The caller's own rows from both boards, anonymous and hidden ones included, each with `yours: true` |
| `POST /instant` | `x-owner-token` required | 8 KB body; 20 a minute per address at the edge (`INSTANT_LIMITER`); 30 a UTC day per address (`INSTANT_PER_IP_DAY`, the address hashed) and 60 a UTC day for the whole collector (`INSTANT_PER_DAY_ALL`) | One opt-in instant answer record, stored privately under `inst:` and never served |
| `GET /flagged` | Public, anonymised; your own rows named when you send your code | Not edge-cached | The flagged board: nickname, note and `acct` removed except on your own rows |
| `POST /watch` | The watch id and, on every post after the first, the watch proof (below); content sealed by the browser | 2 KB; one write a minute per id (status changes after 2 s); `503` past 5,000 rows; 20 a minute per address with the `WATCH_LIMIT` binding | A sealed heartbeat `{id, iv, ct, status, notify?}`, or `{id, status}` alone (D1) |
| `GET /watch?id=` | Knowing the id | 20 a minute per address with `WATCH_LIMIT` (counted apart from POST) | `{iv, ct, status, updated, now}`; `404` unknown or expired |
| `GET /follow?k=` | Knowing the key (below) | 60 a minute per IP with the `FOLLOW_LIMIT` binding | The newest version of every goal for that key: `{goals: {<goal>: {value, version, updatedAt}}, now}` (D1) |
| `PUT /follow` | Knowing the key | 6 KB body, 4 KB stored value (`FOLLOW_MAX_VALUE`); 30 changes an hour per key (`FOLLOW_WRITES_PER_HOUR`); 8 goals per key (`FOLLOW_MAX_GOALS`); 20,000 keys in all; 60 a minute per IP with the binding | `{k, goal, value}`: stores a new version of one goal's followed route and keeps the last 5 (`FOLLOW_VERSIONS`). A value equal to the newest is not stored again (`unchanged: true`) |
| `GET /follow/history?k=&goal=` | Knowing the key | as `GET /follow` | The last 5 versions of one goal, newest first: `{versions: [{version, updatedAt, value}], now}`. A restore is a `PUT` of an old value |
| `GET /prefs?k=` | Knowing the key (the same key as `/follow`) | 60 a minute per address with the `FOLLOW_LIMIT` binding, counted apart from `/follow` and from `PUT` | The newest saved value of each kind: `{prefs: {consent?, setup?}, now}`, each `{value, version, updatedAt}`; a kind never saved is absent (D1) |
| `PUT /prefs` | Knowing the key | 6 KB body, 4 KB stored value (`413` over either); 30 changes an hour per key, counted apart from `/follow`'s; 20,000 keys in all; 60 a minute per address with the binding | `{k, kind, value}` with `kind` `consent` or `setup`: stores a new version of that kind and keeps the last 5. A value equal to the newest is not stored again (`unchanged: true`) |
| `GET /prefs/history?k=&kind=` | Knowing the key | as `GET /prefs` | The last 5 versions of one kind, newest first. A restore is a `PUT` of an old value |
| `GET /answers?k=`, `GET /answers/get?k=&e=`, `PUT /answers?k=&e=&at=`, `DELETE /answers?k=&e=` | Knowing the key (the same key as `/follow`) | 64 KB gzip body (`413`; `411` without `content-length`); 8 entries per key; 30 writes an hour per key, counted apart; 20,000 entries in all; 60 a minute per address with `FOLLOW_LIMIT`, `GET` and writes counted apart | The account's instant answers: the list without bodies, one gzip body as sent, a write that replaces one entry (a ninth evicts the least recently written, `evicted: 1`), a delete (D1) |
| `GET /sync?k=`, `GET /sync/get?k=&kind=&slot=`, `PUT /sync?k=&kind=&slot=&at=`, `DELETE /sync?k=[&kind=&slot=]` | Knowing the key (the same key as `/follow`); a PIN session when the account has a PIN | Bodies: override 512 bytes, ticks 16 KB, plan 96 KB gzip, `cal` 24 KB, `callink` 512 bytes (`413`; `411` without `content-length`); 60 writes an hour per key; 6,000 writes and 100 new keys a UTC day for the collector; 3,000 keys and 150 MB in all; the `FOLLOW_LIMIT` edge binding per address (60 a minute, reads and writes counted apart) | The synced records (below): list, read, write (last write wins by `at`) and delete one record or all of a key's |
| `DELETE /forget?k=&all=1` | Knowing the key; a PIN session when the account has a PIN | 10 an hour per key; the `FOLLOW_LIMIT` binding per address | "Delete everything saved online for this account": the key's follows, prefs, answers, synced records and calendar links (and its PIN row, when there is one) in one call. Answers `{ ok, deleted: { follows, prefs, answers, synced, calFeeds, pin? } }` (row counts). The budget rows stay. It does not reach results shared with the leaderboard, the private instant records or CSVs (those are under the owner code) |
| `POST /cal/new` | `{ k }` in the body (never in the address); a PIN session when the account has a PIN | 3 live links per account (`409`); 5 new a day per account; 20 a day per address (keyed hash); 20,000 links in all; 60 a minute per address with the `FOLLOW_LIMIT` binding (kind `cal-new`) | Makes a calendar link and answers `{ ok, url }` once: only the token's SHA-256 is stored |
| `GET /cal/<token>.ics` (and `HEAD`) | None: the 22-character token in the address is the secret | 300 fetches a day per link; 60 a minute per address with the `FOLLOW_LIMIT` binding (kind `cal-get`) | The calendar as `text/calendar`, printed from the account's stored `cal` record. `ETag` and `304`; `cache-control: private, max-age=900`. An unknown, revoked or expired link is `404` with an empty body; over the day's fetches is `429` with `retry-after` |
| `POST /cal/revoke` | `{ token }`, or `{ k, all: true }` (a PIN session for the second form) | 60 a minute per address with the `FOLLOW_LIMIT` binding (kind `cal-revoke`) | Revokes one link (always `200`, even for an unknown token), or every link of the account and its stored encrypted link (`callink`) |
| `GET /pin/status?k=`, `POST /pin/set`, `/pin/verify`, `/pin/refresh`, `/pin/change`, `/pin/remove`, `/pin/recover`, `/pin/reset`, `/pin/reset/cancel`, `POST /pin/admin/clear` | The key in the query (`status`) or body; most routes need a PIN session (below). **Off on the live collector for now:** `PIN_ENABLED = "0"`, so every `/pin/*` route answers `404` | 512-byte body; the `FOLLOW_LIMIT` binding per address; guessing and reset caps below | The optional PIN (below) |
| `POST /tablepick` | None. A text body, so `navigator.sendBeacon` works | 256-byte body; every field checked against a whitelist; 20 a day per address (a keyed hash, dropped after 3 days), 2,000 a day for the whole collector (`TABLEPICK_PER_DAY`), and the `FOLLOW_LIMIT` edge binding per address | "Which table answered" (`collector/tablepick.js`, D1 table `table_picks` from `migrations/0011_table_picks.sql`, Release 10.1, Nov 26, 2026): see below. A good ping, and one dropped by a cap, are `204`; a bad one is `400` and writes nothing |
| `GET /tablepick/report` | The owner only: header `x-admin-token` equal to `TABLEPICK_ADMIN_TOKEN`, else `RUNS_ADMIN_TOKEN` (`403` for a wrong token; `404` when neither is set) | none | Counts only, summed over the window (`?days=N` from 1 to 3650, or `all`; default 30), with `?bands=coarse` (default) or `fine` |
| `POST /v` | None | 64-byte body; 10 a minute per address with the `BUILD_LIMIT` binding; at most `BUILD_DAY_CAP` = 200 different builds a UTC day | "Which build is in use" (`collector/buildcount.js`, Oct 24, 2026): the body is one build id, the page's hashed entry script without folder and `.js` (`index-BGv8tSVu`), checked against `BUILD_ID` (a lowercase entry name, a dash and a 6 to 16 character hash, 33 characters at most, so an 18-character player ID cannot fit). One upsert adds 1 to the row for (UTC day, build) in D1 `build_counts`. Answers `{ok, counted}`; `counted: false` past the day's cap. `400` for anything else, `413` over 64 bytes, `405` for other methods, `503` without D1 |
| `GET /` (or `/index.html`) | Public | none | The leaderboard page, inlined in the Worker |
| `OPTIONS *` | none | none | CORS preflight |

Notes on the table:

- **Rate gate** (`floodGate`): `gate:<IP>` holds `{n, until}` with a 60-second window carried in the value, written with a 120-second TTL. It is committed only after a request has done real work, so a refused body costs no write. A `429` carries `retryAfter` in the body because a cross-origin page cannot read `Retry-After`. `/csv`, `/csvd` and `/instant` have no KV IP gate: a CSV needs a token that only `/submit` hands out, and `/instant` has its own daily counters per hashed address and for the whole collector (the cap was per owner code until Oct 21, 2026, but an owner code is any hex a script can invent).
- **`/submit`'s reply** can also carry `duplicate: 'exact' | 'result'`, `dupOf`, `firstAt`, `nickname`, `renamed`, `hidden`, `flagged`, `deltaToken`, and for a `replaces` body `replaced` or `replaceRefused`. A refused provisional send is `429` with `tooSoon: true` (and `dailyCap: true` at the cap).
- **`/follow`** (`collector/follow.js`, D1 tables `follows` and `follow_rate`). The key `k` is the SHA-256, in lowercase hex, of the fixed prefix `aaap-follow-v1:` plus the player ID in upper case, computed in the browser (`src/lib/followCloud.ts`). The collector never sees the ID: a body or query that contains one (`EI` + 16 digits) is refused with `400`. Anyone who knows a player ID can compute the same key, so can read and change that player's followed route; the limits bound the damage, and the last 5 versions let an old one be put back. A goal is `race490`, `eggday2027`, `bydate:<unix seconds>` or `target:<TE>`. The value is whitelisted field by field (`readValue`): the route's stops (`chain`, 1 to 16 whole TE, increasing), `planStart`, `source` (`instant`, `fast`, `exact`, `custom` or `manual`), `at`, and optionally `finish`, `endTE`, `spareSeconds`, `hours`, `saveTime`, `simVersion` and `build`; a bad field refuses the write with its name, an unknown one is dropped. The app writes when a route becomes the one followed (Follow this route, Follow it, Restore, or the first answer for Target TE or Egg Day 2027). There is no delete: un-following is kept in that browser only. The routes are removed after 180 days with no use of the account (see "Removal after 180 days without use" below); nothing else prunes them.
- **`/prefs`** (`collector/prefs.js`, D1 table `prefs` from `migrations/0004_prefs.sql`, Oct 26, 2026). Each account's sharing choices and Setup, so a new browser or a private window has them once the player enters their ID. It is a separate endpoint, not extra goals in `/follow`, so `/follow` answers exactly as before. Same key and same trade-off as `/follow`: SHA-256 of `aaap-follow-v1:` plus the player ID in upper case, made in the browser (`src/lib/prefsCloud.ts` `prefsKey`); a body or query holding `EI` + 16 digits is refused with `400`. Each kind is whitelisted field by field:
  - `consent` (`readConsent`): `at` (required), `answeredAt`, `study` (`yes`, `no` or `later`), `ticks` (at most 16 named true/false values), `credit` (`name` or `anonymous`) and `nickname` (at most 40 characters, kept only with `credit: 'name'`).
  - `setup` (`readSetup`): `at` (required), `hours` (`{start, end, days?, scheduleEnabled?}` or null), `timeOff` and `noPrestigeDays` (each at most 16 `{from, to}` stretches), `targetTE` (1 to 490, or null) and `timezone`.
  - A bad field refuses the write with its name; an unknown one is dropped. The hourly budget reuses D1 `follow_rate` under the key `prefs|<key>`. The collector stores every write and does not compare the values' `at`: the app keeps whichever is newer. There is no delete and no time limit; the last 5 versions are kept, per kind (the 180-day removal does not touch this table). Without D1 it answers `503`; a collector from before Oct 26, 2026 answers `404`, which the app treats as "nothing saved online".
- **`/answers`** (`collector/answers.js`, D1 table `answers` from `migrations/0006_answers.sql`, Oct 27, 2026). The page's instant answer and its pricing record, gzipped by the app after it scrubs every player ID; the collector does not inflate the body, so it checks only the gzip bytes, the size and the query (an `EI` + 16 digits there is `400`). The entry key `e` is opaque (1 to 96 of `[A-Za-z0-9._:-]`); last write wins. No time limit and no history; the cron does not touch the table. Without D1 `503`; an older collector `404`, which the app reads as "nothing saved online".
- **Edge rate limits** (`wrangler.toml` `[[ratelimits]]`, `edgeLimited` in `worker.js`, Oct 21, 2026; the key is `<endpoint>|<address>`, so each endpoint is counted apart):

  | Binding | Covers | Limit |
  |---|---|---|
  | `SUBMIT_LIMITER` | `POST /submit`, `/claim`, `/hide`, in front of the KV gate (`floodGate` costs a KV read even when it refuses; this costs none) | 20 a minute |
  | `UPLOAD_LIMITER` | `POST /csv`, `POST /csvd` (room for an 8-part CSV with retries and a long run's deltas) | 120 a minute |
  | `INSTANT_LIMITER` | `POST /instant` (the app sends at most one an hour per save) | 20 a minute |
  | `READ_LIMITER` | `GET /all` and `/leaderboard` cache misses, `GET /csv` | 120 a minute |
  | `WATCH_LIMIT` | `POST /watch` and `GET /watch`, counted apart (`watch.js`) | 20 a minute each |
  | `FOLLOW_LIMIT` | `GET` and `PUT /follow` (`follow.js`), `GET` and `PUT /prefs` (`prefs.js`), and `GET` and `PUT`/`DELETE /answers` (`answers.js`), each counted apart | 60 a minute each |
  | `BUILD_LIMIT` | `POST /v` (`buildcount.js`) | 10 a minute |

  A refused request is `429` with `retryAfter: 60` in the body. A limiter that throws lets the request through, so a binding fault never takes the endpoint down.
- **Upload tokens** are HMACs, not stored values (`uploadToken`, `hmacHex`): `csv:<id>` for a final row, `csvp:<id>` for a provisional row, `csvq:<id>` for a quarantined one, `csvd:<run>` for deltas. A signature needs no KV read, which matters because KV is eventually consistent and the CSV follows its row within milliseconds.

## Which table answered (`/tablepick`)

The page tells the collector, once a day per browser for each answer, which instant answer table it used. It is on unless the player unticks it in Setup › Sharing, and what the player is told is in [[Privacy and security]]. The ping is anonymous: no player ID, no owner code, no address, no save, no stamp hash, no time of day.

- **The body** is JSON, at most 256 bytes: `{ kind, answered?, delivery?, noTable?, te, build }`. `kind` is `own`, `gear`, `delivery` or `maxed` (`maxed` is the main table, the fallback). `answered` is the delivery key whose table answered (letters, digits, `_` or `-`, 1 to 24): required for `kind` `delivery`, refused on any other. `delivery` is the player's own delivery key (metronome, compass and gusset; no stones), sent on every kind when known. `noTable` is true or false: whether no table is listed for their set. `te` must be one of 0, 50, 75, 100, 125, 150, 200, 250, 300, 340 or 400, the largest at or below the player's TE. `build` is the page's build stamp (1 to 40 characters). A key or build that holds an `EI` + 16 digits is refused.
- **Storage** is D1, never KV (the Free plan allows 1,000 KV writes a day): one counter per UTC day, kind, answered, own, `no_table`, TE edge and build, raised by one upsert a ping. There is no row per request. Nothing deletes the counts automatically: they are anonymous daily counts.
- **What a count means:** answers shown, about browser-days, never players.
- **Caps:** the three limits in the endpoints table. A ping over a cap writes nothing and still answers `204`; a bad ping is not counted. The address is only counted, under a keyed hash (HMAC with `CSV_UPLOAD_KEY`) in `follow_rate`, and dropped with the other budget rows after 3 days.
- **The report** returns `{ days, bands, total, kinds, fallback, hiddenCells, note }`. `kinds` is the total per kind. `fallback` has one cell per kind (`own`, the baseline when their own table answered, `gear` and `maxed`, the two answers with no table of their own for the set), the player's own delivery key, TE range and whether no table is listed for their set. `delivery` pings count in `kinds` only. Cells are sorted by count; cells under 3 are hidden and counted in `hiddenCells`; it never shows a day, a build or an address. The coarse bands are 0-74, 75-149, 150-339 and 340+; `fine` keeps the stored edges, so more cells fall under 3.
- **The instant record** (`POST /instant`, for players who agreed to share search results) also takes the answering table (`gear.answer`, `delivery:<key>` for a delivery-set table), the player's own delivery key (`gear.delivery`) and, only after the player agrees to the table and artifact details, the artifact and stone details; see `collector/README.md` for the exact fields.

## Account keys and the salt (`acct.js`)

The page's account code `k` is the SHA-256 of `aaap-follow-v1:` plus the player ID in upper case, computed in the browser; the collector never sees the ID and refuses an `EI` + 16 digits (any case) in a query or a JSON body. With the Worker secret `ACCOUNT_KEY_SALT` set, the collector stores every account's rows (`follows`, `prefs`, `answers`, `synced`, `cal_feeds`, `pin` and their budget rows) under `s1:` plus HMAC-SHA-256 of `k` with that secret, never under `k` itself. A stored key cannot be sent back as a code (it has the prefix and is not 64 hex), so a copy of the database is not a list of working codes. The first request for an account moves its raw-keyed rows to the salted key, and the hourly cron (`rekeyLegacy`) moves up to 50 raw-keyed accounts a run. Without the secret the collector uses `k` itself, unless salted rows already exist, when it refuses (it would otherwise split an account's data). The secret cannot be rotated by a sweep: keep it. What the salt does not hide: `k` in a request's address while it is in flight. The PIN needs the salt.

## Removal after 180 days without use

Live 6 Dec 2026 (migration `0012_redteam_1206.sql`, table `key_use`; `collector/retention.js`).

- **What counts as use:** the owner of an account code reading or writing `/follow`, `/prefs` or `/sync`, for a code that holds something. It is recorded in `key_use` at most once a day per code, so a busy page costs no extra writes. A request for a code that holds nothing records nothing, so random codes cannot fill the table. A calendar fetch protects the account but is not itself use.
- **The cron:** once a day, in the 04:00 UTC hour, `pruneIdleAccounts` takes up to 30 codes whose last use is over 180 days old and deletes their `follows` and `synced` rows and the `key_use` row, in one D1 batch. Each delete checks the use record again inside the batch, so an owner who came back meanwhile keeps everything. A big first backlog is worked off over days.
- **Kept:** prefs (Setup and consent), saved instant answers (no time limit), and calendar links (`cal_feeds`, which have their own 90-day rule). An account with a calendar link, or with a follow or synced row written in the last 180 days, is skipped whole.
- **Start:** the migration stamped every existing code with the deploy moment, so nothing is removed before 180 days after it (about Jun 4, 2027).
- **Caps unchanged:** 20,000 follow keys, 3,000 synced keys.

## Synced records (`/sync`, `/forget`)

`collector/sync.js`, D1 table `synced` (`0008_synced.sql`; key, kind, slot, `at`, `updated`, `bytes`, `enc`, `data`), specs `sync.spec.js`. Records the planner keeps in the browser and saves online under the account key, so every browser agrees. A player ID in a query or JSON body is `400`.

| Kind | Slot | Holds | Cap |
|---|---|---|---|
| `override` | `0` | The starting-TE override: the five eggs' claimed TE (0 to 98 each) and optionally `saveTE` (0 to 490), or the tombstone `{ removed: true }` | 512 bytes |
| `ticks` | the ascension's start, unix seconds (9 to 11 digits) | `{ ticked: [...], unticked?: [...] }`: at most 300 line keys each, 1 to 120 characters, no control characters | 16 KB |
| `plan` | as `ticks` | The tracker's kept plan, gzip bytes (checked only for the gzip header) | 96 KB |
| `cal` | `0` | The events list for the calendar feed (below), checked by `readCal` | 24 KB |
| `callink` | `0` | The calendar link, encrypted in the browser (`{ v: 1, iv, ct }`, AES-GCM with a key the collector never sees; `iv` 12 bytes, `ct` 17 to 300 bytes) | 512 bytes |

- **Last write wins by `at`**, the client's milliseconds since 1970 (2020 to 2100, at most 10 minutes ahead of the collector's clock). An older `at` is `409` with the stored record's meta, and its value for the JSON kinds. A tie is accepted. The same content again answers `unchanged` and writes nothing. No history: one row per record.
- **Slots:** at most 3 ascensions of `ticks` and of `plan` per key; a fourth evicts the lowest slot.
- **Budgets:** 60 writes an hour per key (`follow_rate` under `sync|<key>`), counted before the collector's day budgets (`SYNC_PUTS_PER_DAY` 6,000; `SYNC_NEW_KEYS_PER_DAY` 100, plus a per-address new-key budget), then, for a new key, 3,000 keys and `SYNC_MAX_TOTAL_BYTES` (150 MB; the total is read at most once a minute per isolate, so the cap is soft by about a minute of writes). A refused write is `429` with `retryAfter`.
- **Retention:** a record stays until the player deletes it (`DELETE /sync`, `/forget`), the reset in "The optional PIN" runs, or the account goes 180 days with no use (below). The caps (3,000 keys, 150 MB) are unchanged.
- **Reads** send `x-sync-at` and `x-sync-updated`; a plan comes back as `application/octet-stream`, not `content-encoding: gzip`.
- **`DELETE /forget?k=&all=1`** is the page's "Delete everything saved online for this account" (see the endpoints table). `all=1` is required; 10 a hour a key.

## Calendar feeds (`/cal`)

`collector/cal.js`, D1 table `cal_feeds` (`0009_cal_feeds.sql`: `token_hash`, `key`, `created`, `last_fetch`, `fetches`), specs `cal.spec.js`, `callink.spec.js`. A player makes a secret link, subscribes to it in a calendar app, and sees the planned shifts, buys and ascensions. The browser builds the events and saves them as the `cal` record; the collector validates that list and prints it as an `.ics`, adding no words of its own to an event.

- **The link** is `<origin>/cal/<token>.ics`, with a random 22-character token (16 random bytes, base64url). It is shown once; the collector keeps only its SHA-256, so not even the maintainer can rebuild a link. The row holds the account key (salted when the salt is set), never a player ID. The browser also saves the link encrypted (`callink`) so every browser shows the same one; the collector holds only the ciphertext.
- **What the feed serves:** the account's `cal` record as `text/calendar`: `{ v: 1, asOf, window: { from, to }, src, events }`, at most 100 events. Each event has `uid` (1 to 80 characters), `seq`, `start`, optional `end` (after start, at most 7 days later), `kind` (`shift`, `buy`, `prestige`, `route` or `note`), `title` (1 to 80 characters), optional `notes` (300 characters), `lead` (alarm, 0 to 10,080 minutes), `critical` and `quiet`. Control, invisible and line-separator characters are refused in a title and in notes (a fake `END:VEVENT` could otherwise be injected), and so is an `EI` + 16 digits. The calendar's description is one fixed line saying times may be up to a day old. Headers: a one-hour refresh hint (`REFRESH-INTERVAL` and `X-PUBLISHED-TTL` of `PT1H`), `ETag`, `private, max-age=900`.
- **Limits:** 3 live links per account (`409`, reset one first); 5 new a day per account; 20 a day per address (an HMAC of the address, IPv6 grouped by its /64, held as a budget row); 20,000 links in all; 300 fetches a day per link (`429`). `last_fetch` is written at most once an hour.
- **Expiry:** a link not fetched for 90 days is dropped (the clock runs from the last fetch, or from creation if it was never fetched), and the hourly cron (`pruneCal`) also deletes a link that has **never been fetched after 7 days** (`CAL_UNFETCHED_DAYS`). It also removes a stored encrypted link whose account has no link left.
- **Revoke:** `POST /cal/revoke` with `{ token }` or `{ k, all: true }`; the second form also deletes the stored encrypted link. `/forget` deletes the links with the account's other rows. Setting a PIN revokes the account's links (below).
- **Access:** anyone who knows a player ID can make a link for it and read the plan they could already read through `/sync`; the link only avoids putting the account code in an address a calendar app stores.

## The optional PIN (`/pin`)

`collector/pin.js`, D1 table `pin` (`0010_pin.sql`), specs `pin.spec.js`, `pin.callink.spec.js`. An optional lock, per account and off until the player sets one, on everything saved online for that account.

**State on the live collector:** deployed, but **off**: `PIN_ENABLED = "0"` in `wrangler.toml`, so every `/pin/*` route answers `404` and no account can have a PIN. It also needs `ACCOUNT_KEY_SALT`. If the flag is turned off while a PIN row exists, that account answers `503` and is never open, so a rollback cannot unlock accounts: do not turn it off again while PIN rows exist.

- **What it locks:** every cloud request for the account (`/follow`, `/prefs`, `/answers`, `/sync`, `/forget`, `/cal/new` and `/cal/revoke` with `all`) needs the header `x-aaap-session`, else `401 { error: 'pin required', pin: true }`. Reading a calendar feed by its token does not need a session.
- **What the server keeps** (`pin` table, under the salted key): `proof` (an HMAC, with the salt secret, of the browser's slow hash of the PIN, `pk`, 64 hex), `rec_proof` (the same for the recovery code), `epoch`, `created`, the wrong-try counters and the reset timers. The PIN itself never reaches the server and a `pk`, recovery code or session is never put in an address or logged.
- **Routes:** `status` (`{ pin, resetAt? }`); `set` (first PIN: answers a session, the recovery code once, and `revokedLinks`; setting a PIN deletes the account's calendar links and the stored encrypted link; 20 a day per address); `verify` (`pk` in, session out); `refresh`, `change` (a new PIN, every older session dies), `remove` (these three need a session); `recover` (the recovery code sets a new PIN and gives a new recovery code); `reset` (start the 7-day wait-and-delete reset, no sign-in needed) and `reset/cancel` (needs a session; no new reset for 7 days).
- **Sessions:** `v1.<expires>.<epoch>.<mac>`, valid 30 days, tied to the PIN's epoch and creation time, so a change or recovery ends every older session at once.
- **Guessing:** 5 free wrong tries, then one an hour, at most 10 a day per account, a right PIN resets the count; the try is reserved before the comparison so parallel guesses cannot slip under the cap; 30 tries an hour per address (an HMAC of the address). A correct recovery code always works; only a wrong one spends (10 a day per address, with a high per-account backstop of 1,000 a day).
- **Reset:** `reset` starts a 7-day wait (3 asks a day per address, 50 a day for the collector). When it passes, the hourly cron (`pinResetsDue`, up to 50 a run, only while the PIN is on) or the account's next request deletes everything saved online for the account, PIN row last. `reset/cancel` stops it.
- **Owner admin:** `POST /pin/admin/clear` with `{ k }` and the secret `PIN_ADMIN_TOKEN` in `x-admin-token` removes only the account's PIN row (never reads one); `404` when the secret is not set; a wrong token spends 10 a day per address.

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
| `instn:<IP hash 12 hex>:<UTC day>`, `instn:all:<UTC day>` | Daily counts for `/instant`, per hashed address and for the whole collector | 2 days | Never |
| `quar:<UTC day>:<id>` | Quarantined send `{row, reasons, extras}`, metadata `{r: codes}` | 180 days | Never |
| `quarcsv:<id>` (and `:p<n>`) | A quarantined send's CSV | 180 days | Never |
| `hidn:<owner 12 hex>:<UTC day>` | Daily count for `/hide` | 2 days | Never |
| `gate:<IP>` | Rate gate | 120 seconds | Never |
| `snap:sub`, `snap:flag` | Board snapshots (below) | None | Line 1 only |
| `gc:state` | The sweep's list cursors and "first seen" times | None | Never |

Nothing serves `extra:`, `inst:`, `quar:` or `quarcsv:`: no route takes a key from a request, and every board read is built from `sub:`, `flag:`, `csv:` and `snap:`. The maintainer reads them with `wrangler kv key get/list --remote`.

## What is stored: the whitelist

The app builds a row by whitelist (`src/search/submission.ts`), and the Worker picks it again by whitelist (`pickSubmission` in `worker.js`). An unknown top-level field never becomes part of the public row; it goes to `extra:<id>` (below) or nowhere.

Stored row fields: `schema`, `nickname`, `note`, `chain`, `ascensions`, `durationDays`, `startLocal`, `endLocal`, `timezone`, `currentTE`, `finalTE`, `effort`, `window`, `holdShifts`, `forceContinue`, `firstAscension`, `firstLeg`, `firstLegOtherHours`, `mode`, `waitingHours`, `artifacts` (best piece per family, labels only), `delivery`, `earnings`, `stones` (with counts), `run`, `epicResearch`, `colleggtibles`, `space`, `proof`, `legs`, `seed`, `chainsPriced`, `startWeekday`, `deliveryScore`, `clothedTE`, `teByEgg`, `backupAgeHours`, `sweep`, `machine`, `source`, `flags`, `integrityMinutes`, `timeOff`, `backupTE`, `build`, `simVersion`, `startUtc`, `endUtc`, `rechecks`, `deadline`, `deadlineAscendAt` (schema 8 only), `provisional`, `progress`, `submittedAt`, `level`, `searched`, and on Light rows only `atOnce` and `lightFrom` (Light rows were sent from Oct 15 to 23, 2026; the app no longer sends them).

The Worker then adds `owner` (SHA-256 of the owner code), `receivedAt` (its own clock), sometimes `dupOf` and `hidden`, and privately `provSeq` and `csvRun` on provisional rows.

- **Schemas.** `SCHEMA = 8`; `ACCEPTED_SCHEMAS` is 2 to 8, stored as sent. Why: "the app and the Worker deploy separately", and an exact match once refused every send while 3 shipped first (`worker.js`, comment on `ACCEPTED_SCHEMAS`).
- **Bounds** are in `MAX`. `DURATION_DAYS: 100000` is load-bearing: a huge value once sorted to the top of the key order (`1e24` was stored as `sub:490:000001e+28:...`).
- **Validation is duplicated on purpose**: `validateSubmission` exists in the app and the Worker, and "if they drift, the Worker's copy is the one that matters".
- **`level`** (Oct 15, 2026, optional, no schema bump) is the search level that found the row: one of `light`, `quick`, `normal`, `thorough`, `exhaustive` (`SUBMISSION_LEVELS` in `worker.js` and `src/search/submission.ts`). Players read `quick` and `normal` as Fast and Exact; `thorough` is Very high, switched off since Oct 22, 2026 (`SHOW_VERY_HIGH = false` in `src/lib/veryHigh.ts`), so only older rows carry it; `exhaustive` is Custom (in code: the exhaustive search, either a Fastest sweep or a By Egg Day box run). Anything else is dropped, nothing is refused. A **Light row** (`level: 'light'`, or `effort: 'light'` on a Fastest row; `isLightRow`) may also keep `atOnce` (boolean) and `lightFrom` (`instant`, `earlier` or `lower-te`, where its route came from); on any other row those two are dropped. Light rows were sent from Oct 15, 2026 until Light was removed in Release 6: its result could be sent with "Share this result" (the removed `LightShare.vue`), as effort `light` on schema 7 (Fastest) or effort `deadline` on schema 8 (By Egg Day), with no rechecks and no `replaces`. The Worker still accepts and keeps these fields, so the older rows stay as they were.
- **`searched`** (Oct 18, 2026, release 4, optional, no schema bump; commit `a22739ce`) is what the search looked at, one line in the CLI's box notation, for example `195-197:2; 209-240:1; 230-260:1; last 300-320; ascensions: 5` (format in `src/search/searched.ts`). `pickSubmission` keeps it only when it is a string: control characters dropped, run through `text()` (so `EI` ids are redacted), cut to `MAX.SEARCHED` = 600 characters, never refused. A non-string is dropped. Old rows have none, and it is never guessed. It is served on `/all` and `/mine` like any row field and is not part of the copy test (the fingerprint and `searchSig` do not read it). The app cleans it the same way before sending (`cleanSearched`: one line, ids redacted, box tokens dropped from the end with `…` when too long, the ascension counts kept). The same text is the CSV's `# searched:` and `# ascensions:` comment lines and the run details' **What was searched**.
- **`simVersion`** (Oct 13, 2026, no schema bump) is kept only if it is a plain stamp, `/^[0-9A-Za-z._-]{1,40}$/` (`stamp`). The app sends `SIM_VERSION` from `src/search/simVersion.ts` next to `build`. On instant records it is `simVersion` (the page's simulator) and `gear.tableSim` (the table's, or null), each a string of at most 40 characters (`INSTANT_RECORD`).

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

A result's fingerprint (`fingerprint`, identical to `contentFingerprint` in `src/lib/leaderboardRank.ts`) is target, route (`chain`), plan start to the minute, duration to 1e-4 day, timezone, artifacts, starting TE, window, held shifts, first-ascension setting and time off. The search signature (`searchSig`) is effort, searched space, routes priced, stopped-early, and `provisional` when set; on a Light row it also carries `light`, `atOnce` and `lightFrom`, so a Light row is never an exact copy of a searched row of the same route (other rows' digests did not move).

Between rows from the **same sender** (same owner code, or no code on either side and the same nickname; `sameSender`), `/submit` lists `<board>:<final>:<dur>:` once and compares KV metadata (`metaOf`: `fp`, `s`, `o`, `n`, `at`, `p`, `h`), with no reads:

- **Exact copy** (same fingerprint and search): nothing is stored. The reply names the stored row (`duplicate: 'exact'`, `firstAt`, `nickname`). If both carry the same code and the stored row has no CSV, it gets an `uploadToken` so a failed CSV can follow. If the stored row is anonymous and this copy is named, the stored row takes the name (`renamed: true`).
- **Same result, other search:** stored as its own row (`duplicate: 'result'`). `dupOf` points at the first copy only when both are named or both anonymous, and never at a provisional or hidden row. Why: `dupOf` is public, and a link between a named and an anonymous row would say whose the anonymous run is.
- **Different senders:** stored as usual.

KV is eventually consistent, so two copies seconds apart can both land. `/leaderboard`'s `foldCopies` is the backstop: one line per fingerprint, `copies: n`, and only the earliest copy's sender may stand for or name the group.

On the page, a newer row of the same plan replaces an older one in the Leaderboard's ranking only when both are the same kind of measurement: both Light or both searched (`sameMeasurement` in `src/lib/leaderboardRank.ts`, Oct 15, 2026). Why: Light priced a route ascending at once from routes it was handed, a search prices what it found, and the two prices of one route differ, so a Light row never replaces a searched one (or the other way round).

## Provisional rows and their replacement

"Send best so far" and "Send my progress every ..." send `provisional: true` with `progress: {done, total}`.

- A provisional send needs an owner code (`400` without), at least 25 minutes since the sender's last one (`PROVISIONAL_GAP_MS`, read from both snapshots' owner index), and at most 48 a UTC day per code (`PROVISIONAL_PER_DAY`, counted from `provSeq` with no KV operation). The app waits 30 minutes.
- Its upload token is `csvp:`, so its CSV is a "CSV so far" (`partial: true`). The leaderboard page labels it, and Insights reads only final rows' CSVs.
- The run's next send or its final row carries `replaces: <id>`. **Only the same sender** (full owner hash equal) may replace, and **only a provisional row**. A valid replace stores the new row, then deletes the old row's key, its `csv:` (and parts) and its `extra:`, and its deltas unless the new row has the same `csvRun` (`deleteRow`). A refused replace stores the new row anyway and says why in `replaceRefused`.
- A crashed run can name a row already replaced: each provisional row remembers the last 4 rows it replaced in turn (`PROVISIONAL_HOPS`), and the Worker follows them forward to the row still up (`successorOf`).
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

Since Oct 11, 2026 a send that passes validation but "cannot be true" is quarantined (`quarantineReasons`, thresholds in `QUAR`). A rule only reads fields the row carries.

| Code | Quarantined when |
|---|---|
| `contradicts-itself` | the app flagged it (an ascension's delivery under half the one before) |
| `target-not-last` | the route (`chain`) does not end at `finalTE` |
| `ascensions-disagree` | `ascensions` is not the route's length |
| `first-checkpoint-reached` | `chain[0] <= currentTE` |
| `legs-disagree` | the ascensions' TEs (`legs`) are not increasing, skip a stop, or end elsewhere |
| `leg-not-positive` | an ascension of 0 days or less. Since Oct 15, 2026 a first ascension that is a continue may be exactly 0 days: the run under way had already passed its first stop when the plan starts (a save older than the plan start). A negative ascension, or 0 on any other, is still refused |
| `legs-sum` | the ascensions' days total vs `durationDays` off by more than max(3 d, 1%) (`LEGS_SUM_DAYS`, `LEGS_SUM_FRACTION`), plus whole days of time off on the long side |
| `impossible-te-jump` | an ascension gains more than 3 TE a day (`LEG_TE_PER_DAY`), except a first-ascension continue |
| `too-fast` | `(finalTE - currentTE) / durationDays` over 2 TE a day (`PLAN_TE_PER_DAY`) |
| `no-delivery` | every ascension peaks at 0 q/hr, except By Egg Day answers |
| `delivery-collapse` | an ascension's peak under half the one before (`COLLAPSE_RATIO: 0.5`) |
| `finish-before-start` | `endUtc <= startUtc` |
| `times-disagree` | `endUtc - startUtc` vs `durationDays` off by over 1 day (`SPAN_DAYS`) |
| `start-out-of-range` | `startUtc` more than 365 days after receipt (`START_DAYS`; before is fine) |
| `after-deadline` | a schema-8 answer ending over a day after its `deadline` (`DEADLINE_DAYS`) |
| `save-age` | `abs(backupAgeHours)` over 90 days (`SAVE_AGE_HOURS`), read from the raw body |
| `backdated-start` | since Oct 16, 2026 (deployed with release 2): `backupAgeHours < -1` (the plan starts more than an hour before the save it was made from) **and** `currentTE < backupTE` (it starts from a TE below that save's own). Either alone is allowed: a start before the save alone is the what-if feature (the Leaderboard drops those), and a lower TE alone is the app's `contradicts-itself` check. Together they claim an earlier build point while the eggs laid come from the save, which finishes days sooner than any real plan. Two rows from Sep 14 did this and ranked first until the maintainer hid them; 0 of 267 live rows hit the rule when it shipped (commit `9479494f`). Reason text: "it starts N hours before the save it was made from, and from TE X when that save already had TE Y" |
| `too-many-today` | the owner code already has 60 rows on that board in the last 24 h (`ROWS_PER_DAY`; not for provisional sends) |

Each threshold was set against the live board of Oct 11, 2026 (215 rows); the README table gives the margin each had, and only `target-not-last` caught a live row (a test run). `backdated-start` came later and was checked against the 267 live rows of Oct 16, 2026. The fields it reads are sent by the app (`src/search/submission.ts`): `backupAgeHours` is signed since schema 7 (plan start minus save time, in hours, held to a year either way), and `backupTE` is the save's own TE.

- **Message**, exactly (`quarantineMessage`): "Refused for the leaderboard, but stored. Contact Williamthe5thc on Discord with this code: &lt;id&gt;".
- **Id**: 8 hex of SHA-256 over sender, fingerprint and search, so a resend gets the same code and the same day costs a read, not a write.
- **Answer**: with `?quarantine=1`, `200 {ok: true, quarantined: true, id, reasons, reasonText, message, uploadToken}`; without, `422 {error, quarantined: true, id, reasons, reasonText, problems: [message]}` and no token, because an older app would not know where its CSV went.
- Stored at `quar:<day>:<id>` with its CSV at `quarcsv:<id>`, 180 days, never served. `contradicts-itself` used to go to the flagged board.

## The flagged board

A row with `flags` goes under `flag:` instead of `sub:`, so `/all`, `/leaderboard` and every analysis on them never see it. Flags are `integrity-stall`, `decades-long` (a plan past 3,652.5 days, `DECADES_LONG_DAYS`, is flagged whatever the client sent) and, since Oct 21, 2026, `unverified`.

**Ranked only with its evidence** (`verifiable`, `UNVERIFIED` in `worker.js`, Oct 21, 2026, from the red-team review). Every quarantine rule reads only the fields a row carries, so a body that left them out had nothing to fail: a bare `{chain: [999000, 1000000], durationDays: 0.0001, ...}` went to the top of the main board unflagged. With `RANK_NEEDS_EVIDENCE = "1"` (`wrangler.toml` `[vars]`), a row ranks on the main board only when it carries `currentTE`, at least one ascension in `legs` (each with a finite `te` and `days`), `startUtc` and `endUtc`, and they agree (the quarantine rules). A row missing any of them is not refused: it goes to the flagged board with the flag `unverified` (public, unranked; its sender still sees it as theirs). It is not quarantined because real sends can lack legs: a By Egg Day carry-on whose legs stay replayed from a checkpoint sends `legs: []` (`src/search/submission.ts` `buildSubmission`), as do older apps (schemas 2-6 have no start and end). The code comment records 186 of 187 live rows at schema 7-8 carrying all four on Oct 21, 2026. Without the variable the rule is off. `/flagged` strips nickname, note and `acct` except on the caller's own rows, and leaves hidden rows out even for their owner (they are in `/mine`). Why: "a stalled account is nobody's business, except the owner's".

## Snapshots: how `/all` is composed

Each board is one value, `snap:sub` or `snap:flag`, read by every view: one KV read and no list.

- **Two lines.** Line 1 is exactly the `/all` response: `{"builtAt":…,"v":3,"settleAt":…,"finals":[490],"count":N,"rows":[…]}` (`SNAP_VERSION = 3`). Line 2 is private: `own` (id to owner 12 hex), `prov` (provisional sequence and run), `hid` (hidden rows) and `dup`. Never served.
- **Text, not JSON.** Every row is written with `id` first and `hasCsv` second, so the Worker splits, filters and patches rows as text. An unfiltered `/all`, or `/all?final=490` when every row is for 490, is sent as stored bytes. Why: parsing and re-serialising a few hundred rows would eat most of the ~10 ms CPU budget.
- **Writes patch, never re-list.** `/submit`, `/claim`, `/hide` and `/csv` read the snapshot, change one row and write it back, before answering, so a CSV or a "Put my name on it" that follows finds the row. The first version rebuilt from `list()` on every write and lost rows, because a list lags a write by up to a minute.
- **settleAt.** Every patch stamps `settleAt = now + 90 s` (`SETTLE_MS`). The first read after that settles the snapshot once: lists rows and CSV ids, reads only rows the snapshot lacks or whose name or `h` changed, flips `hasCsv`, and drops a row KV no longer lists once it is over 10 minutes old (`UNLISTED_GRACE_MS`). A snapshot untouched for a day settles anyway (`SNAP_MAX_AGE_MS`). A first build reads at most 300 rows a request (`SETTLE_MAX_GETS`) and continues on the next read. A refused snapshot write is tried once more 1.1 s later (`PUT_RETRY_MS`).
- **Caching.** `/all` and `/leaderboard` go through the Cache API for 60 s (`EDGE_CACHE_S`) and are dropped after each write's patch (`dropEdgeCache`); the browser is told `no-cache`. The Cache API works only on a custom domain; on `*.workers.dev` every view costs its KV read.
- Rows from `/all` carry `id` and `hasCsv` (from the snapshot), `receivedAt`, and where set `dupOf` and `acct`. `owner`, `provSeq`, `csvRun` and `hidden` never appear in row text (`NOT_FROM_RECORD`).

## The cron and the hourly sweep

`scheduled()` runs every 5 minutes (`wrangler.toml` `crons = ["*/5 * * * *"]`):

- **Every run:** `watchCron` (D1). A run still marked `running` that has not reported for 15 minutes and has an ntfy topic gets one note ("stopped reporting"); `alerted` is set first so it never repeats.
- **The watch proof** (live 6 Dec 2026, `watch.proof` column; `collector/watch.js`). The watch id crosses the wire on every `GET`, so a status change needs more than the id. The planner sends `proof`, the SHA-256 of `aaap-watch-proof-v1:` plus the secret in the watch link's fragment (base64url, one way: the secret cannot be recovered). The collector stores it with the row, never serves it, and requires it (constant-time compare) on every later `POST` and on `DELETE /watch` (`{ id, proof }`). A row made without one (an old page) keeps the old behaviour until it is removed, 7 days after its last post, and is never claimed by a later proof. `WATCH_PROOF_REQUIRED = "1"` will make the proof mandatory for every row in a later release. A status-only post no longer blanks the stored ntfy topic.
- **The run in the first 5 minutes of each hour** (`prune: minute < 5`): also deletes watch rows not updated in 7 days, and build-count rows older than `BUILD_KEEP_DAYS` = 30 days (`buildCountSweep`, D1).
- **Once a day, in the 04:00 UTC hour** (`pruneIdleAccounts`, `collector/retention.js`): see "Removal after 180 days without use". 30 accounts a pass, two D1 calls.
- **Also in that run:** `pruneCal` (calendar links: 90 days without a fetch, or 7 days never fetched), `pinResetsDue` (due PIN resets, only while the PIN is on), and `rekeyLegacy` (up to 50 raw-keyed accounts moved to their salted keys).
- **The run at :30 to :34 UTC:** `sweepGarbage`, one KV prefix chosen by UTC hour (`sweepPrefixOf`):

| UTC hour | Prefix | Deletes |
|---|---|---|
| 11 and 23 (`CSVD_HOURS`) | `csvd:` | a delta whose run no row on either board names (`prov` entries), once its `metadata.at` is 24 h old |
| `hour % 3 == 0` | `csv:` | a whole CSV whose row is on neither snapshot, and a part `csv:<id>:p<n>` whose `csv:<id>` was never sealed. Only after it was an orphan on two sweeps at least 24 h apart (`GC_GRACE_MS`, first-seen times in `gc:state`). A sealed orphan's parts go with it. Skipped while either snapshot is missing |
| `hour % 3 == 1` | `gate:` | counters with no expiration (only an older Worker wrote those) |
| `hour % 3 == 2` | `instn:` | the same, for instant-record counters |

Limits per run: 1 list of at most 1,000 keys (a cursor in `gc:state` walks a longer prefix an hour at a time), 1 read of `gc:state`, for `csv:` and `csvd:` the 2 snapshot reads, at most 20 reads to check part parents (`GC_MAX_READS`), at most 10 deletes (`GC_MAX_DELETES`), and 1 write only when the state changed. First-seen entries are forgotten after 7 days untouched and capped at 2,000. Rows (`sub:`, `flag:`) are never swept.

## CORS, public and private

- **CORS** (`CORS` in `worker.js`): `access-control-allow-origin: *`, methods `GET,POST,PUT,DELETE,OPTIONS`, headers `content-type, x-upload-token, x-owner-token, x-delta-token`. There is no origin allow-list. That is what lets the Explorer be hosted anywhere (GitHub Pages included).
- **Public, no code:** `GET /`, `/all`, `/leaderboard`, `/csv?id=` of a row that is not hidden, `/flagged` (anonymised), `GET /watch?id=` (ciphertext only).
- **Needs the follow key** (anyone who knows the player ID can compute it): `GET /follow`, `PUT /follow`, `GET /follow/history`, `GET /prefs`, `PUT /prefs`, `GET /prefs/history`, `GET /answers`, `GET /answers/get`, `PUT /answers`, `DELETE /answers`.
- **No code, write-only:** `POST /v` (a count; nothing is served back).
- **Needs the owner code:** `/mine`, `/claim`, `/hide`, `/instant`, a hidden row's CSV, the names on your own flagged rows.
- **Never served:** `extra:`, `inst:`, `quar:`, `quarcsv:`, `instn:`, `hidn:`, `gate:`, `gc:state`, snapshot line 2, `owner`, `provSeq`, `csvRun`, the watch row's ntfy topic, the `follow_rate` counters (for `/follow`, `/prefs` and `/answers`), the `build_counts` table (the maintainer reads it with `wrangler d1`).
- **IP addresses** are read for the rate gate, where they live as the key name `gate:<IP>` for 120 seconds, as a 12-hex keyed hash (HMAC, an IPv6 address by its /64) in the `/instant` day counter (`instn:`, 2 days), and as the key of the edge rate-limit bindings (above), which store nothing in KV or D1. The `worker.js` header comment and the code (`floodGate`) agree on 120 seconds.

## How the app finds the collector

- **Build-time `VITE_SUBMIT_URL`**, for example `https://<worker>/submit`. `src/stores/chainSearch.ts` reads it (or `globalThis.__AAP_SUBMIT_URL__`, set by the command line, below) and derives the Leaderboard's URL by dropping `/submit`. Unset, the Submit button is hidden, only "Save the file instead" is offered, and the Leaderboard (`#/compare`), My runs and Science are not shown (`src/App.vue`). `.env.local` (gitignored) usually holds it.
- **The command line** (`scripts/fastsearch.ts` `chooseCollector`, since commit `a9cfd568`, live with release 3): `--collector URL` first (normalised to end in `/submit`), then the build's `VITE_SUBMIT_URL`, then `PUBLIC_COLLECTOR`, the public Leaderboard's `/submit`, the one the live site sends to. Why: a fresh clone has no `.env.local`, so its build had no collector, and `--submit` printed "no collector configured" and quietly ended. When it falls back to the default it prints the address. A send to anything not on this machine still needs `--yes` (`src/search/offline.ts` `checkSendAllowed`); a site search with `--submit` and no `--yes` (and no `--dry-run`) stops with exit code 1 before `--out` makes its directory. Since commit `74bca782` (release 4) the `--help` text for `--collector` says so too: "default: the collector this build was made with, else the public board".
- **The Explorer (Insights, `explorer.html`)** resolves its base in order: `?collector=https://…` on the page URL (only http/https), then `VITE_SUBMIT_URL` minus `/submit`, then a box on the page (`src/explorer/collector.ts` `resolveCollectorBase`).
- **Explorer prefetch.** The Vite plugin `aap-collector-early-start` (`vite.config.ts`) writes a `<link rel="preconnect" crossorigin>` and a small script into `explorer.html` that starts `fetch(base + '/all')` while the bundle downloads, leaving it on `window.__aapEarlyAll`. `prefetchAll` adopts it (or starts its own just before mount), and `fetchAll` uses it once, for the same base, if under a minute old (`EARLY_MAX_AGE_MS`). Skipped when `?collector=` is set.

## Running its specs

The collector specs are plain JS next to the Worker: `collector/worker.spec.js`, `quarantine.spec.js`, `csvDeltas.spec.js`, `uploadParts.spec.js`, `hardening2.spec.js`, `watch.spec.js`, `follow.spec.js`, `prefs.spec.js` and `buildcount.spec.js`. `vitest.config.ts` includes `collector/**/*.spec.js`, so they run with the rest:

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
