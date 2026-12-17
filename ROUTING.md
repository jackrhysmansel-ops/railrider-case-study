# RailRider routing requirements

These are fixed. Any change to routing in `index.html` has to keep every one of them, and `node scenario-tests.js` has to pass before it ships. The deploy script runs those tests and stops if any fail.

Agreed 3 November 2026.

## 1. The quickest legal route comes first

The top card is the quickest door-to-door journey the rider can legally make with a bike at the time they travel. Door to door means the ride to the station, the wait, every train, every change and the ride at the end.

"Dead certain" routes (every line allows bikes everywhere) only win a tie in the same minute. They never beat a faster route.

## 2. No quicker route is ever dropped

There used to be a rule that deleted a cycle-to-another-station route unless it beat the direct route by 5 minutes. That rule is gone and must not come back. A route is only removed when it isn't legal or the rider can't catch its first train.

At least the top 3 of each kind (direct, station pair, hop-off) and the top 8 overall get real ride and train times before anything is ranked, so the rough estimate can't hide the real fastest.

## 3. Stations are picked by how quick they are to reach, not by map direction

A short ride "backwards" to a faster line counts. The backtrack penalty is light and only used to choose which stations get a train lookup. Every rail line within riding range gets at least one station tried. Station pairs with a direct train between them (a bike-legal line serving both) get looked up first. Stations where no line takes bikes, like Old Street on the Northern line inside the banned tunnel, are skipped.

## 4. Trains are timed from when the rider reaches the platform

Train lookups for a station start at leave time plus the ride there plus 2 minutes to get through the station. A route whose first train leaves before the rider could reach it on the bike is not offered. Direct routes, which Google times for someone walking, are asked again from the bike's platform time when the bike gets there 3 minutes or more before the train, so an earlier train the rider can catch isn't missed.

## 5. Every mode competes

Overground (Lioness, Mildmay, Windrush, Weaver, Suffragette, Liberty), Tube, Elizabeth line, DLR and National Rail stations are all in the main search. Stations served only by the Victoria or Waterloo & City lines are skipped. Trams never.

## 6. The whole time on board must be legal

A leg is legal only if every minute from boarding to getting off, plus a 10-minute delay buffer, sits inside an allowed window, on an allowed section and in an allowed direction. Changes between lines must be allowed too (no Elizabeth line to Tube changes at Tottenham Court Road, Bond Street, Paddington, Liverpool Street or Stratford).

Direction rules, read as broadly as TfL's wording allows:

- Weaver line: rush-hour bikes allowed on trains leaving Liverpool Street 07:30 to 09:30, and on trains arriving there 16:00 to 19:00.
- Elizabeth line: heading out from Liverpool Street or Paddington is fine in the morning rush. Heading in is fine in the evening rush. The central section (Paddington to Abbey Wood) keeps both windows.
- DLR: never to or from Bank.

Source: https://nile.tfl.gov.uk/modes/cycling/cycles-on-public-transport (checked 3 Nov 2026, date also in the DATA block).

## 7. Riders see the time they saved

When the Fastest route boards somewhere other than the nearest station, the card says how much quicker it is ("10 mins quicker than Leyton"), from 2 minutes up. When a route blocked only by rush hour would be 5 or more minutes quicker later, the card says when ("Leave after 7pm and the Mildmay line saves you 9 mins").

## 8. When trains are hours away, ride

Cycling the whole way comes first when it beats the best train by 15 minutes or more, even if the ride is over the rider's max-ride setting. The card flags it as over the setting.

## 9. Rail operators are judged on their own rules

A National Rail train is checked against its own operator's hours and direction, never TfL's. Great Northern is a rail operator, not the Northern line. A rail route whose name includes a Tube line's name ("London Euston - Manchester Piccadilly") is not that Tube line. Rail legs are shown by operator name. Great Northern never takes bikes between Drayton Park and Moorgate. Long-distance trains that need a booked bike space are never offered. That includes Greater Anglia's Norwich intercity trains and GWR's intercity trains, on any day. When a train into London could be one of them and RailRider can't tell, the leg says so. The full table is in RAILRIDER-LOGIC.md, section 2.4.

## 10. A missed train never deletes a station

If the real ride means the rider misses the first train, the next legal train is looked up from the true platform time. The route only goes if that fails.

## 11. Station lookups ask for rail only

A bus is never legal, so station-to-station lookups never ask for one. Pairs that share a TfL line a bike can ride on are asked first. Sharing a rail operator does not count as sharing a line.

## 12. One journey, one card

The same trains from the same platform are one journey. They never appear as both Fastest and Alternative.

Up to four cards are shown. Each card after the fastest must board at a different station or start on a different line from every card above it, and be no more than 15 minutes slower than the fastest.

## 13. Lookups go to lines that are open

A station whose lines are all closed to bikes at the travel time is asked about last. A line whose rule depends on direction counts as open. Each open start station also gets one lookup straight to the destination door.

## 14. Trains are timed for the real ride

The ride to each shortlisted start station comes from Google's cycling times when they are available, and the train lookup starts from then. The straight-line estimate is only the fallback.

## Tests that guard this

The "quickest legal route" and "master logic" blocks in `scenario-tests.js`.
