# Helping build tables

Some players lend a Windows PC to build the planner's instant-answer tables. Each table is the answer for one set of gear: about 415 start points, each simulated for all 168 hours of the week. It runs by itself once started. You can stop and carry on later. No player ID or save of yours is needed: everything is in the kit the maintainer sends you.

This page is for helpers. For how the tables work, see [[Tables and the route finder]].

## What you need

- A Windows PC with Node **v23.10.0**. Other versions can round numbers differently, and the tool will not accept them.
- The kit, a zip of about 1.7 MB that the maintainer sends you.
- You do not need git, pnpm or the repository. The kit holds the exact builder our machines use. It is a special build with one cache switched off, a fix from 7 Dec 2026, and no branch you could clone gives the same numbers. Use the kit.

## 1. Check Node

Open PowerShell and type:

```powershell
node -v
```

It should print `v23.10.0`. If it prints something else (for example v26), you do not need to change your Node. Use the portable copy:

1. Download https://nodejs.org/dist/v23.10.0/node-v23.10.0-win-x64.zip.
2. Unzip it into `Downloads\EI AAP\`, so you get the folder `Downloads\EI AAP\node-v23.10.0-win-x64` next to the kit (step 2).

The run script looks for that folder next to the kit or inside it, uses its `node.exe` in place of yours, and prints which Node it is using. It refuses any Node that is not v23.10.0. Nothing else on your PC changes.

If you would rather install v23.10.0 (this replaces the Node you have), use https://nodejs.org/dist/v23.10.0/node-v23.10.0-x64.msi, then open a **new** PowerShell window and check again.

**Fallback, if the script does not find the folder.** Put it first on the path for that window only (give the full path to the folder):

```powershell
$env:Path = "<folder>\node-v23.10.0-win-x64;" + $env:Path
node -v
```

`node -v` must then print `v23.10.0`. Run the `$env:Path` line again in every new window before `run-list.ps1`.

## 2. Unzip the kit and check it

Unzip the kit into `Downloads\EI AAP\`. You get one folder. Go into it (put its real name in place of `<kit folder>`):

```powershell
cd "$HOME\Downloads\EI AAP\<kit folder>"
(Get-FileHash .\dist-nc\precompute.js).Hash
```

It must print the hash the maintainer's message gives for that kit (for the 10 Dec 2026 kit: `CFE7175F4B6F27C1EA0F47763EFB9F8F171E08C74CE7A6553B4B87E56E2937DE`). The run script checks it too.

## 3. Run the job list

```powershell
powershell -ExecutionPolicy Bypass -File .\run-list.ps1
```

- **What it does:** works down `jobs.txt`, running several jobs side by side with up to 16 workers in all, at below-normal priority, so the PC stays usable.
- **Progress:** it prints a line as each job starts and ends. Finished rows appear as `out\<job>\te-NNN.jsonl`.
- **Stopping and resuming:** close the window to stop. Run the same command later and finished rows are kept and skipped.
- **Fewer cores:** change `$MAXW = 16` at the top of `run-list.ps1` (for example to 8).
- **When it prints ALL DONE:** zip the `out` folder and send it to the maintainer. If anything said "error", send the `logs` folder too.

## How long it takes

A rough guide for 16 workers, an estimate from our machines' per-core rates, not a measurement on yours: a few hours for a short job and about 10 to 15 hours for a full list. The lowest start points are the slowest rows.

## How your work is checked

Every table you send back gets the same test ours do. Our machines rebuild 24 sample cells (14 at the edges and 10 random) from scratch and compare them byte for byte with yours, on two machines. Only tables that match go to the beta site. Nothing goes live without Jordan.

## What to send

Send only the `out` folder (and `logs` if asked). Nothing in the kit holds a player ID, and your own save and ID are not needed for any step.

## See also

- [[Tables and the route finder]], for how the tables are used and the generator's options.
- [[Privacy and security]], for what the planner stores.
