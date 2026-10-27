*This page was formerly called "Search nearby". Old links to it still work.*

Fast and Exact are two of the three choices on the Search card under the instant answer: both price routes near the instant answer's route on your own save, Exact more widely than Fast.

## Where it is

On Fastest to 490 TE and [[Highest TE by a date]], the page shows the **Instant answer** first, then one **Search** card. The card has a "How it works ›" link, a short intro ("Checks the instant answer harder, with the full simulator on your save. Pick how hard to look; your choice is remembered."), and three choices under "How to search":

| Choice | The card's tag | What it is |
|---|---|---|
| **Fast** (the default) | "usually close to the best" | A search of the routes near the instant answer's route |
| **Exact** | "a second opinion" | The same search, wider |
| **Custom** | "you set the boxes", "to prove it in your boxes" | Every route in boxes you set |

Custom has its own page: [[Custom|Exhaustive]]. Fast and Exact are the same search at two strengths. Each choice shows the time it should take on this computer. Your pick is remembered on each screen in this browser; before your first pick it is Fast. The choice is locked while a search runs ("Stop it to change"). Nothing runs by itself: you press **Run** (it reads Run Fast, Run Exact or Run Custom, after the choice picked).

For Fast or Exact the card shows three lines (what it does, how long, what it finds) and a folded box, "What this does and does not promise".

## The two strengths at a glance

These are the Fastest to 490 TE versions. Highest TE by a date is covered further down.

| Choice | What it adds | Reference time |
|---|---|---|
| Fast | Moves one stop at a time, up to 8 TE either way, then gives the other ascension counts in your limits a quick try | About 5-10 minutes on an 8-core computer, a few minutes on 16 |
| Exact | Fast, plus neighbouring stops moved in pairs, then one ascension more or fewer | About 20-30 minutes on 8 cores, 10-20 on 16 or more |

Both price every route they try with the full simulator on your save, so their times are the simulator's own numbers for your save.

## Fast

Fast starts from the instant answer's route and:

1. **Fine-tunes the last stop.** Tries every TE for the last stop in a window 12 TE either side, widened 12 at a time (up to 36) while the best sits on the edge.
2. **Nudges each stop.** Moves one stop at a time, up to 8 TE either way, and fine-tunes the last stop again after every move that helps. Repeats until nothing moves, for at most 6 passes.
3. **Tries the other ascension counts.** Every other count inside your limits that the instant answer has a route for starts from that route. Its last stop is fine-tuned and, unless it is more than two days behind by then, it gets one pass of nudges. The winning count is then fine-tuned in full.

Why 8 TE: as you move a stop one TE at a time, the finish improves for 3 to 5 TE and then jumps about 3 days later when the build misses the weekly Research Sale (Saturday 9:00 am Pacific). An 8 TE window covers a whole run of good values and the jump that ends it. When the search was replayed over a 4,913-route box where every route's time was known, 4 TE either side was nearly enough and 7 was exact.

## Exact

"A wider search than Fast; its times are priced the same way, with the full simulator." Fast, plus:

- **Pairs.** For each pair of neighbouring stops, every combination of the two (17 × 17), for moves that only pay off together.
- **One more or one fewer.** Drop a stop or add one, within your limits, then fine-tune and nudge again. If the count changed, it does it again from the new count, until the count stops changing or reaches your limits. This adds roughly 10 to 15% more routes. (Fast skips this step and does its quick pass over the other counts instead.)

Measured accuracy: on 1 account, Exact matched the best of all 4,913 routes tested in full around it (a box that held the first two stops, the count and the target fixed). The other accounts have no proven answer to check against. In players' runs so far, Exact rarely found more than Fast did.

Under Exact the card says "For a full sweep, use Custom."

### Very high (retired)

Older versions had a third strength, Very high, which added groups of three neighbouring stops (13 × 13 × 13). It is switched off. A run that used it is now labelled **Exact (wider)** and says "This run used Exact (wider).", and older rows on the [[Leaderboard]] show the same label. Older rows may also be labelled "Instant answer": that was the retired Light level, which priced known routes without searching.

## How long it takes

The reference times come from players' runs up to Oct 13, 2026. The card also works out an estimate for your own computer and shows it under each choice.

- Fast rests on 3 runs (all 8-core Macs). The 8-core and 16-core figures are estimates fitted from all the timed runs, not measured on those machines.
- Speed was about 70 routes a minute on 8 cores (7 workers), about 100 on 12 workers, and 120 to 140 on 16 to 19. Machines vary by about 30% either way.
- On a 7-ascension route, Fast prices about 606 routes before its other-count pass (each other count adds a few hundred), and Exact about 2,274.
- **Keep the tab in front.** A hidden tab runs several times slower. On one Edge run it went from about 125 routes a minute to 10-20 while hidden. See [[Long runs]].
- **Shared builds (since release 4).** Most of an ascension's time is its build, up to and through the C3 research phase, and that part doesn't depend on the TE you stop at. So when a search tries several last stops from the same start, it builds once and reuses it for each one. The results don't change: on a test save every ascension came out identical with and without it. It helps most on Highest TE by a date, which tries many last stops for each set of early stops, and on [[Custom|Exhaustive]]. On one test save, pricing 6 last stops from one start went from 50.6 to 7.1 seconds. The reference times above were measured before this change.

## What players' runs have shown so far

From the analytics of Oct 13, 2026, from only a handful of real players. That is a small sample.

- **On Fastest, Fast is where the gain is.** In players' runs before Oct 23, on about 5 accounts, a short Fast search often found a route at least a day sooner than the instant answer's.
- **Treat that as an upper bound.** Part of the gap came from how the old instant answer was priced (on the hour), and it has not been measured again since.
- **Going bigger rarely added more.** On one save, Fast, Exact and the retired Very high (664, 1,805 and 5,237 routes) all ended on the same route.
- **Highest TE by a date: no search beat the instant answer's TE** up to Oct 13, so expect a search to confirm it. That rests on only 2 like-for-like runs from one save.

## Where it starts, and why

The search starts from the instant answer's fastest route inside your limits. The instant answer has already looked at every route, so starting there puts the search on the right "hill" far more often than a rough guess. It matters: on one test, the best route reachable from different first stops varied by days, and the penalty was jagged, with nothing to follow downhill.

Under **Settings › Start from a different route** you can pick another of the instant answer's routes, one of your earlier routes, or type one (leave the final target off; it is added for you). A route you pick wins over the default. With no instant answer for your TE, Fast or Exact on Fastest starts from a route spaced out from your TE (the quick estimate is on Highest TE by a date; see below). The search moves stops and changes the count only a step at a time, so a route with far too few stops can't reach a much longer answer.

Limits, in Settings:

- **Fewest ascensions** and **Most ascensions** (2 to 12, counting the final target). They bound Fast's check of other counts and Exact's one-more-or-fewer step.
- **Lock the first** N stops, for stops you have already committed to in the game. It is also the cheapest speedup, since moving the first stop re-simulates every ascension after it.
- The search keeps the last stop at least 150 TE below a 490 target. A very short final ascension pays for a full rebuild with little time to earn.

## What a search can miss

- It is a strong nearby answer, never a proven best. It never tries every route.
- Fast can miss a better route where several stops have to move together, or one far from the instant answer's.
- Exact can still miss one where three or more stops have to move together.
- A poor starting route can leave it near a poor answer, and it can't tell. To check, run twice from different starting routes and compare, or prove a region with [[Custom|Exhaustive]].
- The accuracy figures come from very few accounts, and only one has a proven best to check against. That's why the site gives no confidence percentages.

## A longer route might win: Price this route

When a search finishes, an amber note may say that the instant answer has a route with another number of ascensions that may finish sooner, or that your best route uses the most ascensions you searched. Its buttons:

- **Start from N ascensions** starts the next search from that count.
- **Price this route** puts the instant answer's route into Custom's first box and opens Custom. The note then says the first box is set to this route. Press **Run Custom** to price it with the full simulator.

## Run, Stop, and the best so far

The run controls are the same for Fast, Exact and Custom:

- **Run** (Run Fast, Run Exact or Run Custom) runs the choice you picked. Under it, **Send the result to the Leaderboard when it finishes** sends the result to the [[Leaderboard]] too. The tick starts ticked if you said yes to sharing for the account, and unticked otherwise; your own tick or untick is remembered in this browser. It never sends with sharing off: ticking it then, or pressing Run with it ticked, opens **Before you send** (the acknowledgement and its ticks, the name and the note) instead of starting the run. Once you have said yes, Before you send stays folded as one line, for example "Sharing: on, anonymous · Change". Unticked, Run only finds. Until Release 6 the send was a second button, Find and submit.
- While it runs, the choice can't change, and the other screen's search waits.
- **Stop & keep best** stops it at any point. You keep the best route priced so far, with what the finished steps found. While it stops, a line says "Stopping: finishing the routes the workers already have. This can take a few minutes, longer on a phone or on Fastest, where each route is long. Your best so far is kept."
- **Send best so far** can post the best route to the Leaderboard as an "in progress" row. The final result replaces it.
- A finished result says which Awake hours and Time off it was priced with, for example "Priced with awake hours 9 am to 11 pm on Mon–Fri, no time off" or "Priced with any hour, no time off". It names the run's own settings, not what Setup says now, since you may have changed those since.
- Fast, Exact and Custom also keep your No prestige days: a prestige that would land on one waits for the next allowed time. See [[Getting started]].
- **Follow this route** on the result card makes it the route [[My runs]] follows.
- Rows sent to the Leaderboard record what found them. The Leaderboard's Level column shows Fast, Exact or Custom (and, for older rows, Exact (wider), Balanced (retired) or Instant answer).

## Refresh, crash and Saved for later

- **A refresh is safe.** Progress is saved as it goes. When you come back, "Carry on from where it stopped" replays every route already priced without simulating it again, then continues.
- **Saved for later** (was Saved runs) keeps up to 20 runs in this browser, per player, for Fast, Exact and Custom. A saved run keeps the save it was priced from, so you can go back to it after the game has moved on.
- For overnight runs, crash recovery and watching from your phone, see [[Long runs]].
- **Dig deeper into your plan ›** under the result card opens [[My runs]], where the latest run shows each of its routes' timelines, step by step (see "The route timeline" on [[Instant answer]]).

## On Highest TE by a date

The same two strengths, sized differently. For each number of ascensions the instant answer has, Fast tries every route with each early stop up to 3 TE either side of the answer's route (fewer on long routes). Exact uses one more TE either side. Each last stop is found to the exact TE.

Fast is sized to stay under about 25 minutes and Exact about 2 hours. These are caps, not measurements. The card also has **Ascensions** from and to, "Use the instant answer's range", and **Open in Custom**, which opens Custom with these boxes filled in. More on [[Highest TE by a date]].

**With no instant answer for your TE** (below TE 120, for example), the page offers **Get a quick estimate (about 10-15 min)**: a quick scan of 1 to 5 ascensions places the boxes, then the Fast and Exact search looks near its best, and one small widening round follows if the best sits on an edge and time is left. See [[Build-up and low-TE accounts]].

## See also

[[Instant answer]] · [[Custom|Exhaustive]] · [[Highest TE by a date]] · [[Long runs]] · [[Leaderboard]] · [[My runs]] · [[FAQ]] · [[Home]]
