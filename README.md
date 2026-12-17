# RailRider

Hello! RailRider plans London journeys where your bike comes with you. Ride to a station that takes bikes, take the train, ride the last leg.

<img src="docs/images/hero.gif" alt="RailRider planning a route from Leyton to Goldsmiths" width="360">

[Try RailRider](https://railrider.pages.dev) · [How routing works](RAILRIDER-LOGIC.md) · [Research brief](docs/research-brief.md) · [Heuristic review](docs/heuristic-review.md) · [How it's tested](docs/uat-plan.md)

> This repo is the RailRider case study: the story, the design decisions, the design system and the research. The app's code is kept in a private repo while I work towards the App Store. You can try the app itself at [railrider.pages.dev](https://railrider.pages.dev).

## Why I made this

Google Maps and every other London journey planner will route you by bike or by train, never both. There's no "take my bike on the train" option.

That matters more than it sounds. Plenty of Londoners live a 20-minute walk or more from their nearest station, and face another long walk at the other end. A bike fixes both ends, as long as you know which trains will let it on. Those rules change by line, by section and by time of day. Get it wrong and you can be told to get off halfway through your journey.

So I designed and built a planner for people with bikes. It started as an app on my own phone. I'd now like other riders to use it.

Before building further, I showed RailRider to London cyclists who ride with the train, or had tried to. Their feedback was positive across the board, and what they told me shaped the app:

- Some had stopped taking their bike on the train because they could never remember when it was allowed. That's why the bike window reads like opening hours.
- They wanted to find a better station, not just the closest one, which is how the planner now works.
- Above all, they needed to know they wouldn't be told to get off halfway. That became the one rule the app can't break.
- One asked whether it could plan the way home too. A return journey warning is next on the list.
- One said they use Lime more than their own bike and asked if RailRider could help with that. So I designed and built Lime mode.

Riders on public cycling forums say the same:

- "The whole bike on trains thing is incredibly confusing" ([road.cc forum](https://road.cc/?p=26440))
- One rider asked for a planner that routes them "on trains which allow carrying my bike" ([RailUK Forums](https://www.railforums.co.uk/threads/is-there-a-planner-that-i-can-route-myself-with-a-bike-on-trains-where-i-can-bring-my-bike-on-it.233353/latest))
- After working out a three-train route across London by hand: "It's a bit of a faff, but do-able." ([road.cc forum](https://road.cc/?p=24551))

That's who RailRider is for: people who already cycle and already use the train, but give up on doing both because working out the rules takes too long.

## What it does

- Plans routes across the Tube, Overground, Elizabeth line, DLR and National Rail, using only services that take non-folding bikes at the time you'll actually be on the train
- Shows today's bike window, so you can tell at a glance whether bikes are allowed right now and when that changes
- Treats every station you can reach by bike as a way into the network, so it might send you a bit further to a better line
- Uses the bike to bridge rail legs that don't connect. You might cycle to Walthamstow Central, take the train to Bethnal Green, ride over to Rotherhithe and finish on the train to New Cross.
- Gives you a handful of routes worth considering, then an overview of the one you pick, then step-by-step directions

## How I made design decisions

These are the calls that shaped RailRider, and why. I've written them down so I can test them, and so you can tell me where I've got them wrong.

### 1. Never put a rider somewhere their bike isn't allowed

This is the one rule the app can't break. Legality is checked across the whole leg of the journey, with a buffer for delays, and the planner knows about bank holidays. Lines that never take bikes, like the Victoria and Waterloo & City lines, don't appear at all. They're even left out of the line squiggle on the launch screen.

I also read TfL's rules as broadly as TfL writes them. Being stricter than the rules would send people on slower journeys for no reason.

### 2. Fail honestly

RailRider never caches answers from TfL or Google. A cached answer could show a green "go" for a journey that's no longer legal. If you're offline, the planner tells you it can't help rather than answering from yesterday.

Every verdict also shows how sure the app is. Some of what it knows is official TfL rules, and some comes from riders' reports. You should always know which one you're looking at.

### 3. Say it the way riders say it

The bike window reads like shop opening hours: "Bikes allowed now, until 4pm" or "No bikes right now, back at 7pm". You shouldn't need to work out what "off-peak" means at a ticket barrier. For the same reason, the app says "rush hour" instead of "peak", and I dropped the word "guaranteed" from the headline because no planner can promise that.

### 4. Borrow the flow people already know

Route results follow a pattern people already know from Citymapper: a list of routes, an overview, then GO. I'd rather spend novelty on the bike-specific parts and keep everything else familiar.

### 5. Bold where it matters, calm at the door

RailRider uses a hi-vis look: concrete grey, near-black and Tour de France yellow, with condensed capitals. It's built to be read at a glance on a station platform, and yellow is saved for the things you act on, like the fastest route and the GO button.

The splash screen is where I'm trying something softer. It's the first thing you see, so I want it to feel calm and welcoming before the app gets down to business.

## The design system

RailRider's design system is small on purpose. It holds what the app actually uses, and it changes when the app needs it to.

The most important part is the status tokens, because they carry the app's main job. Each one is named by what it means, not by what it looks like:

| Token | Meaning |
|---|---|
| status-go | Your bike is allowed |
| status-maybe | Allowed with conditions, or worth checking |
| status-no | Your bike isn't allowed |
| status-unknown | The app doesn't know |

Each status has a matching background token, so cards, the bike window and route steps all use the same four signals.

The rest of the palette follows the same rule: `--page`, `--page-alt`, `--ink`, `--ink-soft`, `--accent` and `--rule`. Earlier versions had two colour blocks with names that had drifted from their values (one called "coral" held black). In v43 I merged them into one block, renamed every token by purpose, and checked that all 432 colour references in the app still resolved to the same colour.

The full system, with every token, the type, motion and each component, is in [docs/design-system.md](docs/design-system.md).

![Route card](docs/images/components/route-card.png)


## Testing and review

RailRider is checked in three layers before each release:

1. 310 scenario tests that check the rule engine, route ranking and edge cases, with no network needed
2. Fixture tests that replay recorded real journeys through the whole planner, to catch a change quietly altering which route wins
3. A golden journey panel run by hand against live data, built so every type of route the planner can produce gets tried at least once

I also ran a heuristic review of the interface against Nielsen's ten usability heuristics. It led to clearer in-card errors, favourites, a "plan another journey" option and better screen reader support. See [docs/heuristic-review.md](docs/heuristic-review.md) and [docs/uat-plan.md](docs/uat-plan.md).

Colour contrast is checked against WCAG 2.1 in the [design system](docs/design-system.md#accessibility), and every text pairing passes. In v43 I darkened the "no" red so red text on its pale background passes too. Red and green are never the only signal: rush hour is also hatched and every status has a word. An automated check found every control has a name a screen reader can read out.

Next up is hands-on testing on iPhone: larger text sizes, 200% zoom, and a full VoiceOver run.

## How routing works

[RAILRIDER-LOGIC.md](RAILRIDER-LOGIC.md) is the full picture of how RailRider works out a route: what's built, where it falls short, and the logic it's moving to. [ROUTING.md](ROUTING.md) is the short list of fixed requirements the tests enforce. The top one is simple: the first card is always the quickest door-to-door journey you can legally make with a bike.

Bike rules were last checked on 4 October 2026. They come from [TfL's cycles on public transport page](https://tfl.gov.uk/modes/cycling/cycles-on-public-transport) and each National Rail operator's own cycle policy, including Southeastern, Southern, Thameslink, Great Northern, South Western Railway, Greater Anglia, London Northwestern, Chiltern, Gatwick Express and Heathrow Express. The working data is in [tfl_bike_policy_data.json](tfl_bike_policy_data.json) and [docs/tfl_bike_policy_research.md](docs/tfl_bike_policy_research.md).

## Known limits

I'd rather you knew these up front:

- Non-folding e-bikes have been banned across TfL since March 2025, and RailRider doesn't plan e-bike journeys
- Some Elizabeth line and Overground exceptions in rush hour aren't modelled yet. This means the app sometimes says no when the answer is yes, but never the other way round.
- It doesn't yet warn you when you can get there but can't bring your bike home in the evening rush hour
- Rail replacement buses aren't picked up yet, and bikes can't go on them
- National Rail operators near Euston and Waterloo run their own rules, and some need booked bike spaces. Check with the operator before you travel.

## What's next

- A return journey warning
- Lime mode, which shows where to park a Lime bike safely before, between and after your train legs
- A calmer splash screen
- A public release on the App Store

## Tell me what you think

If you ride in London and something in RailRider is wrong, confusing or missing, I'd really like to hear about it. [Open an issue](../../issues) or get in touch through [jackhaydon.me](https://jackhaydon.me). Corrections to bike rules are especially welcome, with the line, station and time if you can.


## Built with

A single HTML file and plain JavaScript, installable on your phone as a web app, with a service worker for the app shell. Routes, places and maps come from Google Maps Platform. Station data comes from TfL. Tests run in Node. Hosted on Cloudflare Pages. Designed and built by me, with AI coding tools for parts of the build.


## Small print

RailRider isn't affiliated with or endorsed by Transport for London, Lime or any train operator. Bike rules change, so check official TfL and National Rail guidance before you travel. Saved favourites stay on your phone. Your searches go to Google to plan the route.

© 2026 Jack H. All rights reserved. You're welcome to read the code and learn from it, but please don't copy, change or reuse it without asking me first.

## About me

I'm Jack, a product and service designer in London. I've spent ten years on content and experience for humanitarian, public sector and automotive teams, and these days I design and build tools like this one. See more of my work at [jackhaydon.me](https://jackhaydon.me).
