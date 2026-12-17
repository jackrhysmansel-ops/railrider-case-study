# Bike + TfL App: Research Brief

*Compiled 23 June 2026*

## 1. TfL official rules — when and where you can bring a bike

The focus here is non-folding bikes — standard road, hybrid, mountain, and cargo bikes that can't be collapsed into hand luggage. (Folded bikes are exempt from nearly everything below and aren't the focus of this app; noted briefly for completeness.)

**Folding bikes, folded:** allowed on every TfL service, any time, free — the one universal exception. Not discussed further in this brief.

**Non-folding e-bikes:** Banned across the entire TfL network (Tube, Overground, Elizabeth line, DLR) since 31 March 2025, following fire-safety incidents linked to batteries and conversion kits. Only folding e-bikes are now permitted.

**Non-folding standard bikes — Tube:** Only allowed on specific lines/sections, and only outside peak hours (before 07:30, 09:30–16:00, after 19:00 Mon–Fri; any time on weekends/bank holidays). Permitted sections:

| Line | Where |
|---|---|
| Circle, District, Hammersmith & City, Metropolitan | Anywhere |
| Bakerloo | Queen's Park ↔ Harrow & Wealdstone |
| Central | Leyton/Epping/Newbury Park (via Hainault); White City/Ealing Broadway/West Ruislip |
| Jubilee | Stratford ↔ Canning Town; Finchley Road ↔ Stanmore |
| Northern | Golders Green ↔ Hendon Central; Colindale ↔ Edgware; East Finchley/Mill Hill East ↔ High Barnet |
| Piccadilly | Oakwood ↔ Cockfosters; Barons Court/Hounslow West ↔ Uxbridge |
| Victoria, Waterloo & City | Never |

Deep-tunnel "real Tube" sections never allow non-folding bikes at all — only the sub-surface and above-ground stretches do.

**London Overground:** Same peak-hour blackout pattern (07:30–09:30, 16:00–19:00 Mon–Fri banned; otherwise fine, weekends open). Exception: trains leaving Liverpool Street toward Chingford/Enfield Town/Cheshunt 07:30–09:30, and arriving at Liverpool Street from those branches 16:00–19:00, are also banned regardless.

**Elizabeth line:** Banned 07:30–09:30 and 16:00–19:00 Mon–Fri network-wide, with a few directional exceptions around Paddington and Liverpool Street (e.g. westbound trains *leaving* Paddington in the morning peak, or eastbound trains *arriving* at Paddington in the evening peak, are fine). You also cannot interchange with a non-folded bike at Tottenham Court Road, Bond Street, Paddington, Liverpool Street, or Stratford onto the Tube lines there.

**DLR:** Off-peak only (same Mon–Fri pattern), weekends open. Bank station only ever accepts folded bikes, at any time.

**National Rail into London:** Each terminus and operator sets its own rule, generally mirroring the same peak blackout. Euston bans full-size bikes 07:00–09:59 arriving / 16:00–18:59 departing; Waterloo bans 07:15–10:00 arriving / 16:45–19:00 departing. Some operators (LNER, East Midlands Railway, South Western on certain routes) require a compulsory advance reservation for a bike space, which a same-day "improvise your route" app can't promise.

**Buses, trams:** Non-folded bikes never allowed. River services and the cable car are generally fine.

The full official reference is TfL's [Cycles on public transport](https://tfl.gov.uk/modes/cycling/cycles-on-public-transport) page and its [downloadable line map](https://tfl.gov.uk/cdn/static/cms/documents/cycles-on-public-transport-map.pdf).

**Why this is hard to hold in your head — the dimensions that have to be modelled simultaneously for a non-folding bike:**

- *Line* — which Tube line you're on (some never allow it: Victoria, Waterloo & City).
- *Section* — even on a permitted line, only specific stretches qualify (e.g. Northern line only Golders Green↔Hendon Central, not the whole line).
- *Direction* — the Elizabeth line and Liverpool Street Overground branches flip the rule depending on which way you're travelling at peak time.
- *Time* — the same Mon–Fri 07:30–09:30 / 16:00–19:00 blackout recurs everywhere but isn't universal (DLR and Overground core network follow it; some Elizabeth line peak exceptions don't).
- *Day* — weekends and bank holidays lift almost all restrictions.
- *Interchange point* — a handful of stations (Tottenham Court Road, Bond Street, Paddington, Liverpool Street, Stratford) block a non-folded bike from changing onto specific connecting lines even when both legs are individually "allowed."
- *Operator* — once you're off TfL and onto National Rail, the rules reset per train operator, with some requiring a compulsory advance reservation a same-day app can't guarantee.

No single TfL page lays these out as one decision tree — they're spread across a prose page, a PDF map, and (for National Rail) a separate third-party tool (PlusBike). That's the gap a routing engine can close: this is the product opportunity (see Section 4).

## 2. Community sentiment — what real cyclists say

Reddit itself was unreachable through my own tools (direct fetch and search both hard-blocked at the platform level — see prior note), but you supplied direct excerpts from r/londoncycling, r/london, and r/ukbike, which are folded in below alongside the comparable CycleChat/Cycling UK forum threads I found independently. Both sources line up closely, which is itself a useful sanity check on Section 1.

**Rules, as confirmed by riders' own experience (not just TfL's page):**
- Deep-level/small-tunnel lines (Northern, Victoria, Piccadilly, Jubilee, and the tunnelled sections of Central) are where non-folding bikes are "generally banned" — matches Section 1 exactly. ["Most of the deep level underground is off limits..."](https://www.reddit.com/r/londoncycling/comments/155zee3/comment/jsx1gua/)
- The Overground, Elizabeth line, DLR, and National Rail are consistently described as the reliable options off-peak: ["Overground, Elizabeth Line, DLR and National Rail services are all pretty good throughout."](https://www.reddit.com/r/londoncycling/comments/155zee3/comment/jsyxqzh/)
- The Victoria line is called out specifically as folding-only, no exceptions: ["Only folding cycles are allowed on the Victoria line."](https://www.reddit.com/r/ukbike/comments/xoha2k/comment/ipyp1yg/)
- Peak-hour bans are the rule riders internalise fastest: ["Can't take any bike apart from a folding bike during peak time."](https://www.reddit.com/r/london/comments/tksezp/comment/i1scwjj/), and stated precisely for the Overground: ["Between 07:30 and 09:30 and between 16:00 and 19:00 a non folding bicycle cannot be on board a London overground train."](https://www.reddit.com/r/londoncycling/comments/17araer/comment/k5esaay/)
- The Liverpool Street → Chingford/Enfield Town/Cheshunt exception from Section 1 is independently confirmed by a rider quoting the rule back almost verbatim: ["If the train you are planning to take departs the station you are beginning your journey from before 09:30 you must wait for a train that departs later. Except if headed towards Chingford, Enfield Town or Cheshunt from Liverpool St."](https://www.reddit.com/r/londoncycling/comments/17araer/comment/k5esaay/) — good cross-check that this isn't a misread of the TfL page.
- The March 2025 non-folding e-bike ban is discussed directly on r/londoncycling, with the same battery-fire rationale TfL gave: ["TfL bans most e-bikes (except folders) on trains amid concern over igniting batteries."](https://www.reddit.com/r/londoncycling/comments/1jkfnhr/tfl_bans_most_ebikes_except_folders_on_trains/)

**What actually happens if you get it wrong — this is new information, not covered by TfL's own page:**
- Drivers can refuse to move the train: ["If the tube driver catches you with an unfolded bike, they will not move the train until you get off."](https://www.reddit.com/r/londoncycling/comments/1fpbtbr/comment/lowh5he/)
- The realistic worst case is being escorted out, not a fine — but a fine is technically possible: ["Most likely is they would just escort you out... theoretically they could invalidate your ticket and give you a fine..."](https://www.reddit.com/r/londoncycling/comments/1fpbtbr/comment/lowdy55/)
- Barrier staff are usually the first checkpoint, before you even reach the platform: ["They're normally pretty strict with bikes, if you're not following the rules you probably won't even make it through the barriers..."](https://www.reddit.com/r/londoncycling/comments/155zee3/comment/jsx1gua/)
- Enforcement is inconsistent in practice — some riders report getting away with it on quiet trains: ["I've seen quite few people with non folding full size bikes on trains... I suspect the staff don't bother to do anything."](https://www.reddit.com/r/londoncycling/comments/1fpbtbr/comment/lowndd4/) and ["I've pushed it out unfolded a few times... sometimes had the Tannoy shout at me, but nothing more was done..."](https://www.reddit.com/r/londoncycling/comments/1fpbtbr/comment/loxqy6o/) — this inconsistency is itself a UX problem an app can't fully solve (it can tell you the rule, not whether today's staff will enforce it). A separate thread backs this up from the other direction — barrier staff sometimes don't intervene at all: ["I see so many people just walk through the barriers with them, no one does anything."](https://www.reddit.com/r/londoncycling/comments/1jkfnhr/comment/mjutbs2/) — though another reply suggests most riders would simply comply if told the rule, rather than need active enforcement: ["Most people, if you tell them 'this is a rule', will comply without need to take any other action."](https://www.reddit.com/r/londoncycling/comments/1jkfnhr/comment/mjwf1dr/) That's a useful signal for the app: a clear in-app rule check before departure may do more to change behaviour than any enforcement TfL provides.
- Riding during peak hours, even where technically squeezed in, creates real friction with staff and other passengers, not just a hypothetical risk: ["If you made it to the train, you'd very likely make enemies as the driver will delay the train."](https://www.reddit.com/r/londoncycling/comments/17araer/comment/k5g4rbb/)

**Practical workarounds riders actually use:**
- Route via Overground/Elizabeth/DLR/National Rail to reach the edge of where they want to cycle, rather than fighting the Tube: ["I would probably go to Chingford on the Overground and start there."](https://www.reddit.com/r/londoncycling/comments/155zee3/comment/jsyxqzh/) — i.e. people already do manually what a routing engine should automate.
- Avoid escalator-only stations, since bikes can't go on escalators: ["The general rule is, that you can't take bikes on escalators, so long as you avoid stations with escalator only..."](https://www.reddit.com/r/londoncycling/comments/155zee3/comment/jsyxqzh/)
- For short hops, several riders say it's not worth the hassle even when technically permitted: ["I would 100% ride it. Even if you can take the bike on the tube, it will be a faff."](https://www.reddit.com/r/ukbike/comments/xoha2k/comment/ipytmve/) — echoes the CycleChat finding that people default to cycling the whole way for short, central trips.
- Buses are a dead end as a fallback: ["You can't take bikes on buses."](https://www.reddit.com/r/londoncycling/comments/1czxc89/comment/l5lh5pg/)
- The gap between "technically allowed" and "actually sensible" shows up directly in how riders phrase their own questions: one post is literally titled around the worry that the official answer doesn't tell you whether it's a good idea — ["TfL says I can but is it doable or should I cycle the 5 miles having never ridden in London?"](https://www.reddit.com/r/ukbike/comments/xoha2k/taking_a_full_bike_on_the_tube/) That's precisely the question a routing app should be answering, not just the legality question TfL already answers.

*Two items from the same batch didn't make it in because they're off-topic for carriage policy rather than relevant context: a stats post on Santander Cycles (bike-share dock) movements at Waterloo, and a parking discussion near Stratford — both about bike-share/parking infrastructure, not about bringing your own non-folding bike onto a train.*

**From the CycleChat/Cycling UK threads (corroborating, slightly different angle):**
- Riders don't fully trust their own knowledge of the rules — in the CycleChat thread "[Taking a 'non folding' bike on the London Underground](https://www.cyclechat.net/threads/taking-a-non-folding-bike-on-the-london-underground.267925/)," one poster wrongly assumed the District line was a deep-level line and had to be corrected by another poster pasting the TfL link.
- Where to physically stand a full-size bike in the carriage (blocking doors vs. seats vs. the inter-carriage gap on S-stock trains) is a recurring practical worry once the legality question is settled.

**A long r/londoncycling thread that set out specifically to stress-test TfL's page against lived experience:**

The clearest evidence of the trust gap is the post itself: someone who had *already read* TfL's official rules still didn't believe them and asked the subreddit to confirm with first-hand accounts — ["After actually looking into it, TfL reckon you can take non-folding bikes on the tube on certain lines... has anyone here actually taken a non-folding bicycle on the tube?"](https://www.reddit.com/r/londoncycling/comments/12de9jt/) The replies are a useful stress-test of Section 1, line by line:

- *Confirms the static rules hold up.* Riders independently describe taking full-size bikes on the District, Metropolitan, and Circle lines without issue: ["Yeah took my bike on the District line after 19:00 once..."](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf5y1mm/), ["Yea I used to take my bike on the district line quite a bit. No problem..."](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6c733/), ["...took full bike on Metropolitan line to Liverpool Street"](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf603dm/), and the Elizabeth line again confirmed as the most permissive option, including central stations: ["For the Elizabeth line you can use all the stations with your bike even the central london ones!"](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6a9q8/)
- *Specific known-good corridors that aren't obvious from the official map alone* — riders have built up an informal mental map of exact rideable combinations: Leytonstone↔Fairlop on the Central line, with the caveat that entry/exit must be via an above-ground station and not during peak (["...as long as you're not doing it at peak times and you enter/exit via an overground station"](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf61lg6/)); Grange Hill↔Leytonstone after weekend rides (["...the last bit isn't that pleasant to ride"](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf5zb7h/)); Epping Forest back to the Central line at Stratford, and Liverpool Street to the Overground after 19:00 (["...two of my regular bike+tube combos"](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf5yp4k/)); Leyton↔Epping and Canary Wharf↔Stratford on the DLR after drinks (["...both off-peak, never had a problem"](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf69qd7/)). This is exactly the kind of route-specific tacit knowledge a routing engine should surface for everyone, not just regulars who've worked it out by trial and error.
- *Enforcement is discretionary in ways that go beyond "are staff busy today."* One rider talked their way past a barrier with a BMX because staff treated it as "basically a kids bike" rather than a proper non-folding bike: [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf67ylj/); another got let through after explaining their front wheel had been stolen: [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6wb6m/); a third pushed a bike one stop past the permitted Piccadilly-line boundary (Barons Court→Hatton Cross) and wasn't stopped: [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6087u/). Set against that, someone else was refused outright at King's Cross after 7pm: [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf7wxup/), and another was turned away at Canary Wharf with an injured wrist despite being within the rules: [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jfari8t/). Same rule, opposite outcomes depending who's on the gate that day.
- *An edge case worth designing for:* a rider with both wheels removed after a crash (effectively a frame + parts, not a rideable bike) was still turned away at London Bridge for carrying a "bike": [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6bsik/), with a follow-up noting they could've crossed to Monument instead for the District/Circle line, and that the Jubilee/Northern lines through London Bridge never allow bikes at all regardless of state: [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf7lvga/). Worth defining "non-folding bike" broadly enough in the app's logic to cover partially disassembled bikes, not just fully assembled ones.
- *Community theories on *why* the rules differ, useful context but unconfirmed by TfL:* one rider attributes the Overground/Elizabeth line leniency to them being part of the national rail network rather than purely TfL's own domain (["TfL cant completely make its own rules, the tube is fully their domain however"](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jfc43fg/)); another suggests it's down to newer step-free/fire-safety design standards (["...because of newer accessibility/fire safety standards"](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6ekks/)). Neither is sourced back to TfL directly — flagged as folk explanation, not fact, but plausible enough to watch for if TfL extends similar treatment to future infrastructure.
- *A simple rule of thumb riders use in lieu of memorising the map:* ["If the station only has escalators or thin hallways, it's a no. Anywhere else, it's worth trying off-peak."](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf613va/) — a rough heuristic that an app's station-level data should make exact rather than approximate.

**Implication for the app:** the friction isn't just "is this legal" — TfL's page and rider experience agree closely on the static rules (Section 1). The unmet needs are (1) routing — turning "Overground via Chingford, not the Tube" from something a rider has to figure out manually into something the app suggests automatically, and (2) setting expectations honestly about enforcement variability, since the rule and the lived experience of enforcement aren't quite the same thing.

## 3. Competitive landscape

**Direct precedent — proves the concept, not in London:**
- **[Not Without My Bike – Hamburg](https://www.trufi-association.org/projects/not-without-my-bike-hamburg/)** (Trufi Association, built on OpenStreetMap data) is the closest existing analogue anywhere. It plans routes that mix cycling with HVV public transport, automatically factoring in *when and where bikes are allowed* on each service, and lets you weight a route toward "more bike" or "more public transport." It's Hamburg-only and not actively localised to London.

**General journey planners — cycling-aware but not bike-restriction-aware:**
- **Citymapper** — best-in-class multimodal planner for London, includes cycling and bike-share legs, but there's no public evidence it encodes TfL's time-of-day/line-specific non-folding-bike rules into route suggestions.
- **Google Maps / TripGo / Transit app** — same gap: cycling and transit legs are planned, but peak-time bike bans on the Tube/Overground/Elizabeth line aren't modelled.
- **TfL's own Journey Planner** — has had long-standing user complaints (TfL Tech Forum, London Assembly Q&A) that it doesn't sensibly combine cycling with public transport at all; cycling tends to be offered as an all-the-way alternative rather than a first/last-mile leg.

**Pure cycle-routing tools (no transit awareness):**
- **CycleStreets**, **cycle.travel**, **Komoot**, **Beeline** — good at point-to-point cycle routing, none integrate live TfL bike-carriage rules.

**Worth a footnote, not a focus:** Brompton Bike Hire and bike-share schemes (Lime, Forest, Santander Cycles) sidestep the whole problem by not requiring *your own* bike — fine if you're happy to ride whatever's at the dock, no help if you specifically want to bring your own bike. Since this app is about non-folding-bike owners travelling with their own bike, these are adjacent alternatives rather than real competitors.

**The gap:** nothing serving London tells a non-folding bike owner the actual fastest legal way to combine cycling and rail right now, given the time of day, line, section, direction, and interchange they're using — in the way Not Without My Bike does for Hamburg. That's open territory.

## 4. Implications for the app

- The core value proposition is a rules-aware routing engine for non-folding bikes specifically: take start point, end point, departure time, and the bike isn't foldable, and return a route that's both fast and legally permitted right now — resolving the line/section/direction/interchange logic in Section 1 automatically instead of making the rider cross-reference a prose page and a PDF map.
- Folding bikes are out of scope for the core problem — they're exempt from almost every restriction, so there's no routing puzzle to solve for them. Don't let them dilute the product's focus.
- A live, rules-as-data backend matters more than a one-off scrape: TfL changed the rules as recently as March 2025 (the e-bike ban), and the restriction set needs to be maintained as structured data that can be updated when TfL changes a line or time window, not hardcoded once.
- Directional and interchange-specific exceptions (Elizabeth line at Paddington/Liverpool Street, the named no-interchange stations) are the hardest part to get right and the part most likely to be wrong in a v1 — worth dedicated test cases against TfL's source page.
- For National Rail legs feeding into TfL stations, the app should flag (not silently ignore) operator-specific compulsory reservations, since those can't be satisfied turn-up-and-go.
- Worth validating willingness-to-use with actual non-folding-bike owners directly — a short survey or interview round via Cycling UK/LCC community channels would substitute for the Reddit read this brief couldn't get.
- Seed the routing engine with the informally known-good corridors riders have already worked out by trial and error (Leytonstone↔Fairlop, Grange Hill↔Leytonstone, Epping↔Stratford via Central, Leyton↔Epping, Canary Wharf↔Stratford via DLR) rather than relying solely on the official map — these match TfL's stated rules but the *combinations* aren't obvious without local knowledge, which is exactly the value an app can add.
- Define "non-folding bike" in the app's logic broadly enough to include partially disassembled bikes (e.g. wheels removed after a breakdown) — at least one rider was turned away for this, suggesting enforcement treats "is this still a bike" generously.
- Be honest in the UI that enforcement is discretionary and can vary station-to-station and staff-to-staff even when the rule is unambiguous — the app should state the rule confidently but shouldn't promise a guaranteed-smooth journey, since real outcomes range from being waved through with a child's bike to being refused while technically compliant.

## Sources

- [Cycles on public transport – TfL](https://tfl.gov.uk/modes/cycling/cycles-on-public-transport)
- [Cycles on public transport map (PDF) – TfL](https://tfl.gov.uk/cdn/static/cms/documents/cycles-on-public-transport-map.pdf)
- [TfL announces safety ban of non-folded e-bikes – TfL press release](https://tfl.gov.uk/info-for/media/press-releases/2025/march/tfl-announces-safety-ban-of-non-folded-e-bikes-on-its-transport-network)
- [Taking your bike on the tube – London Cycling Campaign](https://lcc.org.uk/advice/taking-your-bike-on-the-train/)
- [Train Travel with Bicycles – National Rail](https://www.nationalrail.co.uk/on-the-train/train-travel-with-bicycles/)
- [Taking a 'non folding' bike on the London Underground – CycleChat Cycling Forum](https://www.cyclechat.net/threads/taking-a-non-folding-bike-on-the-london-underground.267925/)
- Reddit, r/londoncycling thread on bike+Tube routes: [comment](https://www.reddit.com/r/londoncycling/comments/155zee3/comment/jsx032k/), [comment](https://www.reddit.com/r/londoncycling/comments/155zee3/comment/jsx1gua/), [comment](https://www.reddit.com/r/londoncycling/comments/155zee3/comment/jsyxqzh/)
- Reddit, r/london thread on peak-time bike rules: [comment](https://www.reddit.com/r/london/comments/tksezp/comment/i1scwjj/), [comment](https://www.reddit.com/r/london/comments/tksezp/comment/i1saabq/)
- Reddit, r/londoncycling thread on enforcement if caught with an unfolded bike: [comment](https://www.reddit.com/r/londoncycling/comments/1fpbtbr/comment/lowh5he/), [comment](https://www.reddit.com/r/londoncycling/comments/1fpbtbr/comment/lowdy55/), [comment](https://www.reddit.com/r/londoncycling/comments/1fpbtbr/comment/loxqy6o/), [comment](https://www.reddit.com/r/londoncycling/comments/1fpbtbr/comment/lowndd4/)
- Reddit, r/ukbike thread on Victoria line and whether it's worth it: [comment](https://www.reddit.com/r/ukbike/comments/xoha2k/comment/ipyp1yg/), [comment](https://www.reddit.com/r/ukbike/comments/xoha2k/comment/ipytmve/)
- Reddit, r/londoncycling thread on buses: [comment](https://www.reddit.com/r/londoncycling/comments/1czxc89/comment/l5lh5pg/)
- Reddit, r/londoncycling thread on Overground peak-time rule and Chingford/Enfield Town/Cheshunt exception: [comment](https://www.reddit.com/r/londoncycling/comments/17araer/comment/k5esaay/), [comment](https://www.reddit.com/r/londoncycling/comments/17araer/comment/k5g4rbb/)
- Reddit, r/londoncycling thread on the March 2025 e-bike ban: [post](https://www.reddit.com/r/londoncycling/comments/1jkfnhr/tfl_bans_most_ebikes_except_folders_on_trains/), [comment](https://www.reddit.com/r/londoncycling/comments/1jkfnhr/comment/mjutbs2/), [comment](https://www.reddit.com/r/londoncycling/comments/1jkfnhr/comment/mjwf1dr/)
- Reddit, r/ukbike, "Taking a full bike on the tube": [post](https://www.reddit.com/r/ukbike/comments/xoha2k/taking_a_full_bike_on_the_tube/)
- Reddit, r/londoncycling, "After actually looking into it, TfL reckon you can take non-folding bikes...": [post](https://www.reddit.com/r/londoncycling/comments/12de9jt/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6a9q8/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jfc43fg/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf5y1mm/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6c733/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf67ylj/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6ekks/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf61lg6/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf5zb7h/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf5yp4k/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf69qd7/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6i8my/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6wb6m/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf603dm/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf5yck4/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6087u/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf613va/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf6bsik/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf7lvga/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jf7wxup/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jfari8t/), [comment](https://www.reddit.com/r/londoncycling/comments/12de9jt/comment/jffkcs0/)
- [Not Without My Bike – Hamburg – Trufi Association](https://www.trufi-association.org/projects/not-without-my-bike-hamburg/)
- [Citymapper](https://citymapper.com/london?lang=en)
- [CycleStreets journey planner](https://www.cyclestreets.net/mobile/)
- [Brompton Bike Hire](https://bromptonhire.com/)
- [Forest or Lime? A commuter's guide to London's e-bike providers – Cyclesaver](https://cyclesaver.co.uk/blog/forest-or-lime-a-commuters-guide-to-londons-two-biggest-e-bike-providers)
- [Tube strikes drove record bike-share use – Cycling Weekly](https://www.cyclingweekly.com/news/moments-like-these-reinforce-how-vital-shared-bikes-have-become-lime-forest-and-santander-cycles-record-spike-in-use-amid-london-tube-strikes)
