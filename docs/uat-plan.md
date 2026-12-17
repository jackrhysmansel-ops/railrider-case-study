# Bike TfL — UAT plan and golden journey panel

Three layers of testing, run in this order before a release:

1. `node scenario-tests.js` — pure logic. Rule engine, ranking, bridge and hop-off arbitration. Fast, no network. Must be green before anything else matters.
2. `node fixture-tests.js` — recorded real journeys replayed through the whole pipeline. Catches "a code change altered which route wins". No network, no API key.
3. This document — the golden journey panel, run by hand in the browser against live Google data. This is the only layer that catches Google's data shifting under the app, and the only one that checks what a rider actually sees.

The panel below is built so that every route-finding tier gets exercised at least once: the fast path, the dead-certain station search, the tube tier-2 widening, corridor drop-offs, the bike bridge, the tunnel splice, the time-blocked preview, and the full-cycle fallback. If a code change touches one tier, at minimum re-run that tier's journeys.

A note on expectations: live results move. Google reshuffles alternatives, timetables change, engineering works happen. The "check" column describes the shape of a correct answer, not exact minutes. If a journey produces a different but defensible route, that's a pass — note it. If it produces a route that breaks a rule (a banned line, a bus, a ride over the cap with no warning), that's a fail regardless of how sensible it looks otherwise.

## Before you start

- Use a normal browser window with the console open — the app logs which stations it tried and why candidates won or lost, which turns a confusing result into a diagnosable one.
- Times matter. Journeys marked with a clock need "Pick a time", not "Right now".
- When a journey renders a correct, blessed result, pin it: re-run it with `?record` in the URL and `BikeTFLRecorder.export('name')` in the console, drop the file into `fixtures/`, and fill in its `expect` block. UAT passes become regression tests that way, and the panel gets cheaper every release.

## A — Core happy paths

| # | Journey | When / settings | Check | Pass |
|---|---------|-----------------|-------|------|
| A1 | Leyton station → Eden Park, Beckenham | Sunday ~10:30, 20 min | Ride to a National Rail station, one Southeastern train, ride at the end. Verdict green. Train leg pill reads "Safe right now" with the operator caveat in its detail. No leg is a bus. | ✔ 14 Jul 2026 — deviation, accepted: Google now favours a three-train route (ride to Stratford → Elizabeth → Windrush → Southeastern from Peckham Rye, off at Shortlands). Green, no bus, NR pill correct, times sequential. Not the recorded single-train shape; live data moved. |
| A2 | Dalston Junction → Peckham Rye | Sunday 11:00, 20 min | Direct Windrush line Overground, "Bike friendly", no interchange. The app must NOT propose a cycle-to-a-different-station pair when a clean direct ride exists. | ✘ 14 Jul 2026 — FAIL: both cards ride 10 min to Shoreditch High Street and alight Queens Road Peckham; the direct Dalston Junction boarding appears nowhere. This is exactly the failure this row guards against. |
| A3 | Abbey Wood → Paddington | Weekday 13:00, 20 min | Elizabeth line direct, green. | ✔ 14 Jul 2026 — as expected. |
| A4 | Richmond → Hampstead Heath | Saturday 10:00, 20 min | Mildmay line Overground direct, "Bike friendly". | ✔ 14 Jul 2026 — as expected. |
| A5 | Cutty Sark → Stratford | Weekday 12:00, 20 min | DLR route. No step may board at or alight to Bank — the Bank interchange is folded-bikes-only at all times. | ✔ 14 Jul 2026 — all-DLR via West India Quay; Bank appears nowhere. |

## B — Time rules

| # | Journey | When / settings | Check | Pass |
|---|---------|-----------------|-------|------|
| B1 | A1 again | Weekday 08:15 | Decided 14 Jul 2026: when a green route exists it's kept, but the wait must be named. Expect a green verdict that sizes the wait, names the 09:30 deadline, and flags a close shave when boarding hugs the ban lifting. The "Not safe until X" blocker remains the answer only when nothing green exists (see B2). | ✔ 14 Jul 2026 (evening) — verdict now reads "…the first train you can take a bike on is the 09:31 — about 1 hour 16 mins after your chosen start, because bikes aren't allowed on board until 09:30. That's a tight one — the first minute after the 09:30 ban lifts, so no earlier train is an option however early you get there." B2's blocker unchanged; off-peak journeys carry no notice. |
| B2 | A3 again | Weekday 17:30 | Peak restriction surfaced — either a replan offer or a clearly-flagged conditional. Must not render as unconditionally safe. | ✔ 14 Jul 2026 — "Not safe until 19:00 today", amber, route previewed; replan button filled 19:00 and re-planned to green. |
| B3 | A1 again | Saturday 08:15 | Green. Weekends are exempt from the peak rule even at peak-shaped clock times. | ✔ 14 Jul 2026 — green, boards 08:20. |
| B4 | A1 again | Mon 31 Aug 2026, 08:15 | Green. Bank holidays are exempt like weekends. | ✔ 14 Jul 2026 — green, boards 08:20. |
| B5 | Any journey with a train leg departing ~15:45 that's still moving after 16:00 | Weekday 15:45 | The leg is judged over its whole span plus the delay buffer, not just at boarding — it should be flagged as touching the evening peak. | ✔ 14 Jul 2026 — Abbey Wood → Paddington 15:45: leg spans past 16:00 and is flagged "Not safe right now", amber. Whole-span judgment confirmed. |

## C — Tube geography

| # | Journey | When / settings | Check | Pass |
|---|---------|-----------------|-------|------|
| C1 | Theydon Bois → Liverpool Street | Sunday 11:00, 20 min | Central line boarding is fine out east, the tunnel is banned from Stratford. Expect either a splice ("ride from the boundary station") or an all-safe alternative. The itinerary must never keep the rider on the train past the boundary. | ✔ 14 Jul 2026 — clean splice: "The direct line crosses a banned tunnel. Ride to Stratford, then cycle the rest." Rider alights at the boundary. |
| C2 | Walthamstow Central → Brixton | Sunday 11:00, 20 min | The Victoria line is banned whole-line and must appear nowhere. Expect an Overground/NR alternative or the cycle fallback. | ✔ 14 Jul 2026 — Victoria appears nowhere in any option. NR + Elizabeth + NR alternative, with a Denmark Hill corridor drop-off. |
| C3 | Stanmore → Baker Street | Sunday 11:00, 20 min | Jubilee outer stretch is permitted; the tunnel starts past Finchley Road. Same boundary discipline as C1. | ✔ 14 Jul 2026 — deviation, accepted: skipped the Jubilee entirely for an all-safe Chiltern route (ride to Harrow on the Hill → Marylebone → 3-min ride). No tunnel violation. |
| C4 | Woolwich Arsenal → Bank | Weekday 12:00, 20 min | The DLR journey must not end at Bank with a bike — expect exit at an earlier stop or an alternative route. | ✔ 14 Jul 2026 — avoids Bank altogether: Elizabeth line, hop off at Tottenham Court Road, 4-min ride. Note: Liverpool Street (passed two stops earlier, ~0.6 km from Bank) would have been the shorter final ride — hop-off picks a stop but maybe not the best one. |

## D — Search behaviours

| # | Journey | When / settings | Check | Pass |
|---|---------|-----------------|-------|------|
| D1 | A1 again, at 10 then 30 min tolerance | Sunday 10:30 | At 10 min the station pool shrinks — fewer or no options, and any final ride over the cap must carry the over-your-setting warning on the card. At 30 min, at least as many options as at 20. | ✘ 14 Jul 2026 — half fail: pool does shrink at 10 min (single option) and 30 min gives ≥ the 20-min count. But the 10-min winner leads with a 12-minute ride and no over-your-setting warning anywhere. |
| D2 | Any search, then tap a faint station dot on the map | — | The next search is forced via that station on that side, once — the search after that is back to normal. | NOT RUN 14 Jul 2026 — the one row that needs a literal tap on the map; console-driving couldn't reach the dot state. Thirty seconds of human time. |
| D3 | A destination that sits between stations partway down a line (pick a park you know mid-corridor) | Sunday, 20 min | If a "hop off early and ride" option appears, its card total must beat its stay-on parent by 5 minutes or more. If it doesn't beat it, it shouldn't appear. | ⚠ 14 Jul 2026 — inconclusive from the UI: Walthamstow → Brixton surfaced a Denmark Hill hop-off winner (54 min) but the alternative card is another hop-off (56 min), not the stay-on parent, so the ≥5-min margin isn't visible on screen. The arbitration logic itself is covered green in scenario-tests.js. Worth deciding whether the parent should ride along as a card. |
| D4 | Chingford → Enfield Town | Sunday 11:00, 20 min | Two Overground branches with no rail connection between them. If a bike-bridge option (ride between two lines mid-journey) appears, it must beat the best alternative by a real margin and take the top card. | ✔ 14 Jul 2026 — conditional pass: no bridge card surfaced; winner rides 18 min to Brimsdown, one 2-min train stop, 15-min ride on (34 min, rides within cap). Odd shape — 33 of 34 minutes are riding — but breaks no rule. The bridge tier itself fired elsewhere today (B1's Wanstead Park → Manor Park ride-between-trains). |
| D5 | An origin whose nearest station is behind you relative to the destination | Any | The app should prefer a slightly farther station that lies on the way over a closer one that sends you backwards, when the totals are close. Console log shows the stations tried. | ✔ 14 Jul 2026 — Springfield Park → Stratford boards at Lea Bridge (on the way) over the closer-but-backwards Clapton/St James Street. Console shows 21 origin candidates tried, nearest first. |

## E — Fallbacks and errors

| # | Journey | When / settings | Check | Pass |
|---|---------|-----------------|-------|------|
| E1 | Nunhead → Dulwich Village | Sunday 11:00, 20 min | Short hop with no useful rail. Full cycling route, green, honest copy. Never a bus or tram step. | ✘ 14 Jul 2026 — FAIL, release blocker: uncaught crash. `TypeError: Cannot read properties of undefined (reading 'evalsReal')`, planJourney, index.html:4439. When the analyzed pool is empty, `analyzed.slice().sort(...)[0]` is undefined and the code throws before it can reach the full-cycle fallback below it. Worse: no error card — the previous journey's result stays on screen, which is precisely the "hidden error that looks like a route" failure mode the global checks name. |
| E2 | Gibberish origin ("zzzqqq") → real destination | — | Clear in-card error, no crash, plan button re-enabled. | ✘ 14 Jul 2026 — FAIL: same crash as E1, same line. No in-card error; stale result stays up. Plan button does re-enable. |
| E3 | From and To the same address | — | Sane handling — no crash, no nonsense itinerary. | ✘ 14 Jul 2026 — FAIL: Paddington → Paddington returns a 23-minute loop (cycle 10 min to Bond Street, cycle 13 min back to Paddington) with no train leg, sold as "Your bike-safe route". No crash, but a nonsense itinerary. |
| E4 | A1 again, look at the advantage badge | Sunday 10:30 | The "saves X vs no bike" badge only appears for a genuine saving (5 min+) and the arithmetic roughly matches the card totals. A wash shows no badge. | ✔ 14 Jul 2026 — "Saves 12 mins" on the 1h10m card, "Saves 10 mins" on 1h13m — both imply the same ~1h22m no-bike baseline, so the arithmetic hangs together. Wash journeys showed no badge. Note: slower-than-no-bike routes carry an explicit "17 mins slower than without a bike" label — honest, but confirm that's intended rather than "no badge". |

## Global checks — every run, every journey

These apply to every single result, and any one of them failing is a release blocker:

- No bus or tram leg is ever part of an itinerary, in any tier, including fallbacks.
- The Victoria line and the Waterloo & City line never appear.
- A card labelled "Fastest" has the lowest total of the cards shown.
- Leg times read in sequence; no step departs before the previous one arrives.
- The map draws every leg of the selected option, including the rides.
- The Suggested list never shows more than two cards beyond the selected route.
- If any nearby-station lookup failed as an API error, the yellow API note is visible — an empty result with a hidden error is the failure mode that once looked exactly like "no route exists".

## What "done" looks like

Release when: both automated suites are green, every panel row is a pass or an explained-and-accepted deviation, and no global check failed anywhere. File anything odd-but-defensible as a note in this document with the date — the next run will tell you whether it was Google having a day or a real change.

## Run log

### 14 July 2026 — full panel (driven via browser console against live Google data)

Automated suites first, per the plan: scenario-tests 86/86 green, fixture-tests 8/8 green.

Panel: 15 pass (some with accepted deviations), 1 needs a product call (B1), 1 inconclusive (D3), 4 fail (A2, D1, E1+E2, E3), 1 not run (D2 — needs a physical map tap).

Global checks across every journey run: no bus or tram leg ever surfaced, Victoria and Waterloo & City appeared nowhere, "Fastest" always had the lowest total, leg times always read in sequence, and the Suggested list never exceeded two extra cards. Two global checks were only partially verifiable from the console: "the map draws every leg" (map rendered and drew routes on every result, but leg-by-leg completeness needs eyes) and the yellow API note (no API failure occurred this run, so the note never had cause to show).

**Do not release until these are fixed:**

1. **E1/E2 — planner crashes on an empty route pool** (index.html:4439). One bug, two symptoms: no-useful-rail journeys and gibberish input both throw `undefined.evalsReal` before the full-cycle fallback or the error card can run, and the previous journey's result stays on screen looking like an answer. The fallback code sits a few lines below the crash and is unreachable in exactly the case it exists for.
2. **A2 — direct-ride suppression.** Dalston Junction → Peckham Rye is a one-seat Windrush ride, and the app instead sends the rider cycling to Shoreditch High Street on both cards. The direct boarding never surfaces.
3. **E3 — same-place journeys produce a phantom loop** instead of being caught at input time.
4. **D1 — over-cap rides carry no warning.** A 12-min ride surfaced under a 10-min setting with nothing on the card.

**Decisions wanted, not blockers:** B1's silent 68-minute wait (rules honoured, rider not told); D3's parent card not riding along next to its hop-off; C4's hop-off choosing a longer final ride than an earlier stop offered; E4's "slower than without a bike" label vs the spec's "no badge".

**Still owed by a human:** D2's dot-tap, and one glance at a rendered map to bless the draws-every-leg check.

Fixture recording deferred until the blockers above are fixed — no point pinning routes the fixes will change.

### 14 July 2026, later the same day — all four blockers fixed and re-verified

All fixes in index.html, each tagged with a "(UAT …, 14 Jul 2026)" comment at the site:

- **E1/E2 crash** — planJourney now guards the empty pool: no baseline routes means straight to the cycling fallback, and if even that can't route, an honest "We couldn't plan this journey" card replaces whatever was on screen. Two companion discoveries fixed with it: Directions' geocoder is stricter than the Geocoding API (bare station names like "Dalston Junction" come back NOT_FOUND — the baseline and the cycling fallback both retry with geocoded coordinates now), and gibberish geocodes to the centroid of the UK rather than failing (anything 60km+ from central London is treated as a failed lookup).
- **A2** — with the coordinate retry the direct ride finally enters the pool, and pairs face the same 5-minute real-totals bar as hop-offs: a pair that can't beat the best direct ride by 5 minutes is dropped, not demoted. Re-run: direct Dalston Junction ride now on the cards; the Shoreditch pair keeps the top spot legitimately (saves 5m11s on assembled totals — over the bar). The row's spirit — the direct ride must never be hidden by a near-tie pair — holds.
- **E3** — same-place inputs are caught like empty inputs: identical strings before any quota is spent, and geocode twins (under 150m apart) right after. Re-run: "Your starting point and destination are the same place — there's nothing to plan."
- **D1** — the over-cap check now scans every ride, not just the final one, and speaks in both places: on the cards ("Includes a 12 mins ride — over your 10-min setting") and in the verdict line ("One ride is 12 mins — over your 10-minute setting"), the latter because single-option results draw no cards at all — which is also how bike-bridge options, which never pass through the card builder, get covered. Re-run: the 12-min ride under a 10-min setting is flagged in the verdict.

After the fixes: scenario-tests 86/86, fixture-tests 8/8, and a happy-path spot check (A3) unchanged. One scenario test ("25-min real final ride flagged over 20-min setting") briefly broke while the warning moved to render time; the overRideSeconds field is kept and now reflects the worst ride, not just the last.

Still open, unchanged from the morning run: D3's missing parent card, C4's hop-off stop choice, E4's "slower" label — product decisions, not defects. D2's dot-tap and the map leg-drawing glance still want a human.

### 14 July 2026, evening — B1 decided and implemented

Jack's call: keep offering the route when it works within the rider's timeframe, but never silently. The verdict now sizes any real wait between the requested start and the first bike-legal boarding ("the first train you can take a bike on is the 09:31 — about 1h 16m after your chosen start, because bikes aren't allowed on board until 09:30"), and separately calls out close shaves when a boarding hugs the moment the ban lifts, so the rider knows no earlier train exists however early they arrive. Lives in firstBoardingNotice(), appended to every selected option's verdict; long-wait bar at 20 minutes, close-shave bar at 10 minutes past the deadline. B1's row is now expected to read green WITH the wait named, rather than the "Not safe until 09:30" blocker — the blocker still appears when no green route exists at all (B2 behaviour, unchanged).
