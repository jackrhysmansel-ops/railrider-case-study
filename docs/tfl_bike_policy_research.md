# TfL Bike Policy Research — Official Rules vs. Unofficial Reality

Research date: 29 June 2026. Companion data file: `tfl_bike_policy_data.json` (structured, app-ready).

## 1. The official position (from tfl.gov.uk)

The app's core logic should be built around **ordinary non-folding bicycles** — that's the only category where the answer actually depends on line, time, and station, so it's where the per-line dataset and the "% likelihood" feature should live.

Two other categories are flat, static answers with no line/time logic, and have been deprioritized to a one-line footnote rather than modelled per-line:

- **Folded bikes**: always a flat "yes" — allowed everywhere, anytime, on every TfL rail mode.
- **Non-folding e-bikes** (including converted bikes): always a flat "no" — banned across the entire network at all times since 31 March 2025, following a battery fire at Rayners Lane station in Feb 2025. Penalty on prosecution: up to £1,000. This is the one rule TfL appears to actively enforce, since staff are reportedly briefed to look for it and the bikes are visually distinctive — worth surfacing as a clear warning in the app, just not as a per-line table.

**Non-folding ordinary bikes** (the main focus): allowed only on specific lines/sections of the Tube, and only outside peak hours (before 07:30, 09:30–16:00, after 19:00 Mon–Fri; anytime weekends/bank holidays). The sub-surface lines (Circle, District, Hammersmith & City, Metropolitan) allow bikes anywhere on the line because the trains are bigger. The deep-tube lines (Bakerloo, Central, Jubilee, Northern, Piccadilly) only allow bikes on the above-ground suburban ends — never in the central tunnel section. Victoria and Waterloo & City are 100% deep tunnel, so bikes are never allowed, full stop. Overground and DLR follow the same peak-hours pattern as the Tube, with a couple of named exceptions (Overground's reverse-peak Chingford/Enfield/Cheshunt trains; DLR's Bank station being folded-only at all times due to the escalator interchange). The Elizabeth line has its own, more granular, direction-based exceptions, plus a list of stations where you can't carry a non-folded bike across to a Tube interchange.

Full source: [tfl.gov.uk/modes/cycling/cycles-on-public-transport](https://tfl.gov.uk/modes/cycling/cycles-on-public-transport)

## 2. How enforcement actually works

This is the key fact for the "unofficial likelihood" feature: **there is no automatic enforcement**. Ticket gates don't detect bikes. The only thing that stops someone taking a bike where they shouldn't is a member of staff seeing it and choosing to intervene — at a gateline, on a platform, or occasionally from other passengers complaining. Multiple sources (MoneySavingExpert forum, CycleChat) confirm there's no fixed penalty fare for this; in practice staff almost always just ask the person to leave the station or get off the train. Formal prosecution under TfL byelaws is technically possible but rare for ordinary (non-electric) bikes.

This means real-world likelihood of "getting away with it" is driven by:
- **Staff presence and visibility** — quiet outer-zone stations with unstaffed wide gates have essentially no enforcement; busy central interchanges with staffed gatelines are a different story.
- **Time of day** — even on permitted lines, peak hours are where staff are most alert (and trains most crowded, so you'd be noticed).
- **Whether the line/section is sub-surface or deep tube** — deep tube is rarer to get away with because tunnels are narrower, trains smaller, and the rule is more visibly "obviously a bad idea" to staff and other passengers.
- **Bike conspicuousness** — a full-size road or mountain bike is far more noticeable than people might assume; a small folding bike, even unfolded, draws far less attention.

## 3. What the anecdotal evidence actually shows

Sample size is small — this is a handful of detailed accounts across CycleChat, MoneySavingExpert, and London Assembly Q&As, not a statistically representative survey. Notable findings:

- A cyclist riding the District line (Wimbledon–Barking) on a Saturday afternoon had no problems, just "a few funny looks."
- A cyclist on the Metropolitan line in the evening (~8pm) had no issues at all.
- The same person tried the Victoria line (fully banned, deep tube) at Highbury & Islington on a weekday afternoon and was explicitly told no by staff — they used the Overground instead.
- A cyclist riding the above-ground Piccadilly line section reported no issue and that fellow passengers with oversized luggage drew more attention than the bike did.
- Overground is repeatedly described as the most relaxed of the three modes for full-size bikes — multiple accounts of riding it with a bike propped against carriage end-panels without any staff intervention.
- One forum poster described "timing is everything" as the single biggest factor in whether you're challenged.

## 4. Caveats for the app

- The percentages in `tfl_bike_policy_data.json` are **estimates**, not measured enforcement rates. TfL does not publish enforcement statistics for ordinary cyclists (only the e-bike ban has a clear, recent enforcement narrative tied to a specific safety incident).
- Confidence is marked per line in the data file — several lines (Hammersmith & City, Waterloo & City, Elizabeth line) have little to no line-specific anecdotal evidence and the numbers are inferred from the broader pattern (sub-surface vs deep-tube, mainline vs branch).
- The app should be explicit with users that the official rule is the one to rely on for anything that matters (fines, missed trains, being turned away), and that the "% chance" figure is community-sourced colour, not a guarantee — there's real risk of being held up, missing a connection, or (for e-bikes specifically) a meaningful fine.
- Recommend periodically re-checking tfl.gov.uk, since the e-bike ban shows TfL can and does change cycle-carriage rules in response to specific incidents.

## Sources

- [Cycles on public transport — TfL](https://tfl.gov.uk/modes/cycling/cycles-on-public-transport)
- [Cycles on public transport map (PDF) — TfL](https://tfl.gov.uk/cdn/static/cms/documents/cycles-on-public-transport-map.pdf)
- [TfL announces safety ban of non-folded e-bikes — TfL press release](https://tfl.gov.uk/info-for/media/press-releases/2025/march/tfl-announces-safety-ban-of-non-folded-e-bikes-on-its-transport-network)
- [Non-folding e-bikes to be banned — Emergency Services Times](https://emergencyservicestimes.com/2025/03/27/non-folding-e-bikes-to-be-banned-on-most-tfl-services-due-to-fire-risk/)
- [Folded Bikes on Tube Lines — London Assembly Q&A](https://www.london.gov.uk/who-we-are/what-london-assembly-does/questions-mayor/find-an-answer/folded-bikes-tube-lines)
- [Non-folding bicycles on DLR trains — London Assembly Q&A](https://www.london.gov.uk/who-we-are/what-london-assembly-does/questions-mayor/find-an-answer/non-folding-bicycles-dlr-trains)
- [Taking a 'non folding' bike on the London Underground — CycleChat forum](https://www.cyclechat.net/threads/taking-a-non-folding-bike-on-the-london-underground.267925/)
- [Taking a bicycle on the London Underground — MoneySavingExpert forum](https://forums.moneysavingexpert.com/discussion/6216426/taking-a-bicycle-on-the-london-underground)
- [Bicycles allowed on DLR trains — Tower Hamlets Wheelers](https://www.towerhamletswheelers.org.uk/news/bicycles-allowed-dlr-trains)
- [You Can't Take An e-Bike On The Tube, DLR, Overground Or Elizabeth Line Unless It Can Be Folded — Londonist](https://londonist.com/london/transport/most-e-bikes-and-scooters-now-banned-on-the-tube)
