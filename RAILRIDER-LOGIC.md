# RailRider master logic

Version 1.0, written 11 November 2026.

This is the one place that says how RailRider works out a route. It has three jobs: record what the app does today, record where that falls short, and set out the logic we are moving to.

How it sits with the other files:

- ROUTING.md is the short list of fixed requirements that scenario-tests.js enforces before a deploy. It stays.
- This document is the full picture. When the two disagree, fix this one first, then bring ROUTING.md and the tests into line.
- Lime mode is out of scope here.

Status labels used below: BUILT means it is in dist/index.html today. Section 5 lists what is agreed but not yet coded.

## 0. Where the code lives

There is one copy of RailRider: the GitHub repo jackrhysmansel-ops/railrider. The app is dist/index.html. Merging to main publishes it to railrider.pages.dev.

Until 11 November 2026 there were two copies, GitHub and a Mac folder called BIKE TFL, each with its own way of deploying. Each deploy overwrote the other. On 7 October that took Lime mode off the live site, and on 11 November it took the quickest legal route rules off. The two were merged into v31 that night.

Rules to stop it happening again:

- Deploy by merging a pull request. Do not run Deploy Railrider.command from the Mac folder.
- The version number in dist/sw.js only goes up. node check-version.js compares it with the live site and fails if it is lower. It runs on every pull request.

Three things from the 11 November hardening work are part of the routing logic:

- Rush hour, weekend and bank holiday checks run on London time, whatever zone the phone is in.
- A TfL lookup that fails is tried again on the next search. It is not remembered as failed for the whole session.
- Only one search runs at a time.

## 1. The promise

RailRider shows the quickest door-to-door journey a rider can legally make with a non-folding bike, leaving when they said they would leave.

Four things follow from that.

1. Every rail service that takes bikes at that moment is in the running: Tube, Overground, Elizabeth line, DLR and National Rail.
2. A route is legal only if the rider will not be asked to get off at any point. Every minute on board counts, plus a 10 minute delay buffer.
3. Time decides the order. Nothing quicker is hidden because it is further away, on a smaller line, or behind the rider on a map.
4. The rider is told what they gain, for example how much quicker a route is than the one from their nearest station.

## 2. The rulebook

### 2.1 Days and hours

- Weekends and England bank holidays have no restrictions on any service below. Bank holidays are listed by hand in ENGLAND_BANK_HOLIDAYS and run to the end of 2027.
- TfL rush hours are Monday to Friday, 07:30 to 09:30 and 16:00 to 19:00.
- National Rail operators set their own hours. See 2.4.
- Every day and hour check runs on London time, whatever time zone the phone is set to. Added 11 November 2026.

### 2.2 TfL services (BUILT)

Checked against tfl.gov.uk/modes/cycling/cycles-on-public-transport on 11 November 2026. No change since the 3 November check.

| Service | Where | When |
|---|---|---|
| Circle, District, Hammersmith and City, Metropolitan | Whole line | Outside rush hour |
| Bakerloo | Queen's Park to Harrow and Wealdstone | Outside rush hour |
| Central | Leyton to Epping. Leyton to Newbury Park via Hainault only. White City to Ealing Broadway. White City to West Ruislip | Outside rush hour |
| Jubilee | Stratford to Canning Town. Finchley Road to Stanmore | Outside rush hour |
| Northern | Golders Green to Hendon Central. Colindale to Edgware. East Finchley to High Barnet and Mill Hill East | Outside rush hour |
| Piccadilly | Oakwood to Cockfosters. Barons Court to Uxbridge. Acton Town to Hounslow West | Outside rush hour |
| Victoria, Waterloo and City | Nowhere | Never |
| Overground, all six lines | Whole network | Outside rush hour |
| Weaver line exception | Trains leaving Liverpool Street for Chingford, Enfield Town or Cheshunt | Also 07:30 to 09:30 |
| Weaver line exception | Trains arriving at Liverpool Street from those branches | Also 16:00 to 19:00 |
| Elizabeth line, Shenfield branch | Arriving Liverpool Street | Not 07:30 to 09:30 |
| Elizabeth line, Shenfield branch | Leaving Liverpool Street | Not 16:00 to 19:00 |
| Elizabeth line, west | Arriving Paddington | Not 07:30 to 09:30 |
| Elizabeth line, west | Leaving Paddington | Not 16:00 to 19:00 |
| Elizabeth line, Paddington to Abbey Wood | Both directions | Outside rush hour |
| DLR | Everywhere except to or from Bank | Outside rush hour |
| Buses, trams | Nowhere | Never |

### 2.3 Changes that are never allowed (BUILT)

A non-folding bike cannot change between the Elizabeth line and the Tube at:

- Tottenham Court Road (Central, Northern)
- Bond Street (Jubilee)
- Paddington (Bakerloo)
- Liverpool Street (Central, Northern)
- Stratford (Central)

Riding between two different stations is always fine.

### 2.4 National Rail (BUILT, v32. Booked trains v38)

Each operator is judged on its own rules. They are about the train: which way it is going and when it reaches or leaves its London terminal. A train going against the rush is fine on every operator except Thameslink. Hours were read from the operators' own pages on 11 November 2026 unless the last column says otherwise.

| Operator | Blocked trains, Monday to Friday | Extra rules | Confidence |
|---|---|---|---|
| Thameslink | Any train near central London 07:00 to 10:00 or 16:00 to 19:00, in either direction | Its trains run through London, so "towards" and "away" swap halfway. Treated as closed both ways | High on hours. Both ways is our cautious reading |
| Southern | Due into Victoria, London Bridge or Kensington Olympia 07:00 to 10:00. Leaving them 16:00 to 19:00 | None | High |
| Gatwick Express | Due into Victoria 07:00 to 10:00. Leaving Victoria 16:00 to 19:00 | None | High |
| Great Northern | Due into London 07:00 to 09:30. Leaving London 16:00 to 19:00 | Never at Moorgate, Old Street, Essex Road or Highbury and Islington | High |
| Southeastern | Due into London 07:00 to 10:00. Leaving London 16:00 to 19:00 | None | High on hours, medium on which stations count as London |
| South Western Railway | Due into Waterloo 07:15 to 10:00. Leaving Waterloo 16:45 to 19:00 | Every SWR train between 07:30 and 09:15 is treated as closed, because SWR also shuts inner stations around Clapham Junction and we do not hold that station list | High on Waterloo hours. The both-ways morning block is cautious |
| London Northwestern | Due into Euston 07:00 to 10:00. Leaving Euston 16:00 to 19:00 | None | High |
| c2c | Due into Fenchurch Street 07:14 to 09:30. Leaving 16:30 to 18:35 | Same hours used for its Liverpool Street trains | High |
| Greater Anglia | Due into Liverpool Street or Stratford 07:45 to 09:45. Leaving them 16:30 to 18:30 | Stansted Express never. Norwich intercity trains need a booked bike space, so a train showing Norwich is never offered. A train into London between two intercity stops (Stratford to Liverpool Street, say) could be one, so its leg says so | High for Liverpool Street, medium for Stratford |
| Chiltern | Due into Marylebone 07:45 to 10:00. Leaving Marylebone 16:30 to 19:30 | None | High |
| GWR | Due into Paddington 07:30 to 09:45. Leaving Paddington 16:00 to 19:00 | Intercity Express Trains need a booked bike space, even for a short trip. A train showing Bristol, Cardiff, Swansea, Carmarthen, Pembroke, Plymouth, Penzance, Paignton, Exeter, Taunton, Weston-super-Mare, Cheltenham, Gloucester, Worcester, Great Malvern, Hereford, Newbury, Bedwyn or Oxford is never offered. Oxford is a cautious call. A train into Paddington between two intercity stops (Paddington, Ealing Broadway, Slough, Reading, Didcot Parkway) could be one, so its leg says so | Low on hours. Sources disagree, so this is the widest of them |
| Heathrow Express | Heading for Paddington 06:30 to 10:00. Leaving Paddington 16:30 to 19:00 | None | High |
| Avanti, LNER, EMR, Hull Trains, Lumo, Grand Central, CrossCountry, sleepers | Never offered | They need a booked bike space or take no bikes | Decision |
| A rail service we cannot name | 07:00 to 10:00 and 16:00 to 19:00, both ways | None | Cautious fallback |

How the direction and time are worked out:

- If the rider gets off at the terminal, the arrival time is the train's time into London. If they board at the terminal, the departure time is used.
- Otherwise the direction comes from the train's destination board, or from whether the stops are getting closer to the terminal.
- If the rider gets off before the terminal, RailRider cannot see when the train reaches it. It assumes up to 40 minutes later and blocks the train if that range touches the morning hours. Evening departures work the same way in reverse.
- The hours start 5 minutes early, to cover a train running slightly ahead of or behind its time.

Booked trains are told apart by the train's destination board, which is all Google gives us. Trains heading out of London show where they're going, so they're caught. Trains heading in all show the London terminal, so RailRider can't tell an intercity from a stopping train there and warns instead of blocking. Booking rules apply every day, weekends included. Checked against Greater Anglia's and GWR's published rules on 12 November 2026.

Two rules apply to all operators. Staff can refuse a bike on a crowded train at any time, and rail replacement buses never take bikes.

## 3. How a search runs (BUILT, v33)

1. Fast look. One rail-only Google transit query, door to door. Its routes join the pool and compete like any other. Nothing from it goes on screen. Until v41 a legal route from this step was shown straight away as a provisional answer, then replaced when the full search finished. That made one journey appear and vanish, and its headline time left out the waits (a 53 minute journey read as 27). From v42 the results area shows the destination and a waiting line until the cards are ranked, and the last search's cards come down when a new search starts.
2. Full direct search. Four more door-to-door transit queries with different preferences, plus a no-bike benchmark and a short-trip check (ride or walk the whole way).
3. Station pool. Every station in tfl-stations.json within the ride setting of each end. The radius is the ride setting times 250 m, so 5 km at the default 20 minutes.
4. Shortlist, per end. Stations with no usable bike line are removed. Stations whose lines are all closed to bikes at the travel time are set aside. From the rest, the 6 quickest to reach are kept, then one station is added for every other line in range, TfL lines first and rail operators after, up to 14 stations. Up to 2 of the closed stations ride along at the back, so the "leave later" hint has something to compare.
   A line counts as closed only when rush hour covers the travel time and the half hour after it. Lines whose rule depends on direction always count as open: the Weaver line, the Elizabeth line and every rail operator except Thameslink.
   Then one Routes API matrix call fetches the real cycling time to each shortlisted start station. If that call fails, the straight-line estimate is used.
5. Train lookups. Up to 36 Google queries, rail only, each timed from leave time plus the ride plus 2 minutes.
   First, up to 10 go from a start station straight to the destination door. Every line near the rider gets Google's best answer on where to get off. The route is cut at its last train and the rest is ridden. These are skipped when the rider has pinned an end station on the map.
   The rest are station-to-station pairs, in this order:
   - pairs that share a TfL line a bike can ride between them on (same open stretch for the part-open Tube lines), up to 18
   - each start station with its 2 best end stations
   - each end station with its best start station
   - everything else by distance
   - long shots last. A long shot is a pair with a closed station, or one where an end can only ride a short open Tube stretch and the other end is not on it, such as Leyton to Liverpool Street on the Central line.
6. Rules check. Every train leg is judged against section 2. A route is kept only if every leg is legal.
7. Hop-offs. For each legal route, check whether getting off early and riding the rest is quicker.
8. First sort. Station routes and hop-offs are sorted by when the last train gets in plus the ride at the end, wait for the first train included. Direct routes are still sorted by rides plus train time.
9. Real timings. The top 8, plus the top 3 of each kind, plus the best from the nearest station (14 at most) get real cycling times from Google.
10. Catchable check. If the real ride means the first train is missed, the next legal train is looked up once from the true platform time, for up to 4 routes per search. The route is only removed if that fails.
    Direct routes work the other way round. Google times them for someone walking to the station, so the bike usually gets there first. When the real ride reaches the platform 3 minutes or more before the first train, RailRider asks again from the bike's platform time, from the same boarding stop to the same last stop, for up to 3 direct routes per search. The new version replaces the old one only if it gets in at least a minute sooner and every leg is still legal. It is then timed and shown like a station route. Added in v39.
11. Twins merged. The same trains from the same platform count as one journey, however many station pairs led to them.
12. Ranking. By door-to-door minutes including the wait. A dead certain route wins a tie in the same minute.
13. Cards. Up to 4. The fastest always gets one. Each card after that must board at a different station or start on a different line from every card above it, and be no more than 15 minutes slower than the fastest. A later train from the same platform is not a different route. Nor is the same train joined at another station. The Fastest card carries the saving against the nearest station and a "leave later" hint where it applies.
14. Fallbacks. Ride between two lines (only when nothing else arrives), the rush-hour preview with a replan button, the tunnel-boundary splice, and cycling the whole way.

Settings:

| Setting | Value |
|---|---|
| Ride speed for estimates | 15 km/h on the straight line, times 1.3 where it competes with train time |
| Time to get through a station | 2 minutes |
| Delay buffer on TfL legality | 10 minutes |
| Terminal reach assumed on National Rail | 40 minutes |
| Shortlist per end | 6 nearest plus one per line, 14 at most |
| Train lookups per search | 36, rail only. Up to 10 station-to-door, the rest pairs |
| Ride times to start stations | Real, one Routes API matrix call. Estimate if it fails |
| Line counted as closed | Rush hour now and for the next 30 minutes |
| Missed-train relookups per search | 4 |
| Earlier-train relookups for direct routes | 3 per search, when the bike reaches the platform 3 minutes or more before the train |
| Candidates given real timings | 14 at most |
| Cards shown | Up to 4, each a different start, within 15 minutes of the fastest |
| Saving shown against nearest station | From 2 minutes |
| Later hint shown | From 5 minutes |
| Ride the whole way beats trains, over the ride setting | By 15 minutes or more |

## 4. What was wrong, and what v32 changed

Found on 11 November 2026 by reading the code and then running real searches on the preview site (Leyton and Wood Street to Liverpool Street, 12:52 on a Thursday).

| # | Problem | Status |
|---|---|---|
| 0 | Any search with two or more train options crashed before the ranked cards were drawn. The rider was left with only the first walk-up route Google gave. In place since 3 November. This was the main reason quicker local routes never appeared | Fixed |
| 1 | National Rail judged on TfL's hours in both directions. Some trains that could refuse a bike were passed, and legal trains against the rush were thrown away | Fixed |
| 2 | Great Northern read as the Northern line and blocked every time. A Southern route with "Victoria" in its name could be read as the Victoria line | Fixed |
| 3 | A missed first train deleted the whole station from the results | Fixed |
| 4 | Station lookups let Google answer with a bus. Seen live: every Leyton Midland Road lookup came back with bus routes | Fixed |
| 5 | Lookup budget spent on pairs a bike cannot ride. Seen live: over half of 36 lookups went on Central line stations whose trains run straight into the tunnel | Fixed by asking long shots last |
| 6 | "Shares a line" treated two stations of the same rail operator as directly linked | Fixed |
| 7 | Only 4 extra stations for uncovered lines, with rail operators counted as lines | Fixed |
| 8 | The first sort ignored the wait for the first train | Fixed for station routes. Direct and hop-off routes still use the old sum |
| 9 | Direct routes are timed for someone walking to the station, so an earlier train a rider could catch is missed | Fixed in v39. See step 10 |
| 10 | Two cards can hide a close third | Fixed. Up to 4 cards, decided 11 November 2026 |
| 11 | The same train could appear as both Fastest and Alternative. Seen live | Fixed |
| 12 | Rail cards showed Google's route name ("St Albans City - Sutton") instead of the operator. A route name containing a Tube line's name, such as "London Euston - Manchester Piccadilly", could be read as that Tube line. Found 12 November 2026 | Fixed in v40 |

## 5. Still to build

- Switch on "Routes API" for the Google key and add it to the key's allowed APIs. The older Distance Matrix API is closed to new Google Cloud projects, so v37 asks the Routes API instead. Until it is switched on, Google refuses the call and the app uses the straight-line estimate and the missed-train relookup.
- An earlier train when the real ride is quicker than the estimate by 3 minutes or more. Real ride times to start stations make this rare now.
- Real ride times at the destination end. Only the start end is fetched, to keep the cost down. The cards always show real times.
- The SWR restricted-station map, so the cautious morning block can be narrowed.

## 6. Tests

The "master logic" blocks in scenario-tests.js cover section 2.4, the Great Northern naming, the lookup order, the missed-train rule, merged twins, the clock sort and the crash in finding 0. Run them with node scenario-tests.js.

Still to write: a recorded fixture for each of the real searches above.

## 7. Decisions and open items

- GWR's hours need confirming with GWR. The widest published hours are in use.
- Live line status is shown in the app but does not affect ranking. Worth deciding whether a suspended line should drop out of the search.
- Google has marked the Directions service the app uses as legacy. It gives at least 12 months' notice before switching it off. Plan a move to the Routes API in 2027.

## 8. Sources

- TfL: https://tfl.gov.uk/modes/cycling/cycles-on-public-transport
- Thameslink: https://www.thameslinkrailway.com/contact-us/terms/cycles/
- Southern: https://www.southernrailway.com/travel-information/on-board/bringing-a-bike
- Great Northern: https://www.greatnorthernrail.com/bikes
- Southeastern: https://www.southeasternrailway.co.uk/travel-information/on-board/cycles
- South Western Railway: https://www.southwesternrailway.com/travelling-with-us/travelling-with-a-bike
- London Northwestern: https://www.londonnorthwesternrailway.co.uk/travel-information/onboard-facilities/cycle-spaces
- c2c: https://www.c2c-online.co.uk/?p=5962
- Greater Anglia: https://www.greateranglia.co.uk/travel-information/your-journey/cycling
- Chiltern: https://www.chilternrailways.co.uk/node/274
- Gatwick Express: https://www.gatwickexpress.com/travel-information/on-board/bringing-a-bike
- Heathrow Express: https://www.heathrowexpress.com/bike-scooter-information

## 9. Change log

- 11 November 2026, later. Added section 0 and the London time rule in 2.1 after a GitHub merge (pull request 7) put v21 live over v29.
- 11 November 2026, v31. Mac folder and GitHub merged into one copy. Section 0 rewritten.
- 11 November 2026. First version. Built from ROUTING.md (3 November 2026), index.html and scenario-tests.js as they stood that day. No code changed.
- 11 November 2026, v32. Routing fixes built: crash on two train options, operator rules for National Rail, Great Northern naming, rail-only lookups, missed-train relookup, shortlist by line, lookup order, clock sort, merged twins. Sections 2.4 to 7 rewritten to match.
- 11 November 2026, v32. Cards: up to 4, each a different start and within 15 minutes of the fastest.
- 11 November 2026, v33. Built the open-now filter, real ride times to start stations, and station-to-door lookups.
- 12 November 2026, v34. Open-now filter, real ride times (waiting on the Distance Matrix switch), station-to-door lookups. Place search screen for From and To. One motion system for the app.
- 12 November 2026, v37. Real ride times now come from the Routes API, because Distance Matrix cannot be enabled on this project.
- 17 November 2026, v42. The fast look no longer puts a provisional route on screen. Seen live: Leyton Midland Road to Hackney Downs at 23:25 showed a 27 minute route that was really 53 minutes door to door, then swapped it for cycling the whole way (21 minutes) and the train cards.
- 13 November 2026, v40. Rail legs show the operator (Thameslink, Southeastern) rather than Google's route name. A rail route named after a Tube station is no longer read as that Tube line.
- 12 November 2026, v39. Finding 9 fixed. Direct routes are retimed for the bike's platform time when it could catch an earlier train.
- 12 November 2026, v38. Greater Anglia's Norwich intercity trains and GWR's intercity trains need a booked bike space. Trains showing those destinations are never offered. Trains into London that could be one carry a warning.
