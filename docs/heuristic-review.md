# Bike TfL — Nielsen Heuristic Review

Reviewed: `index.html`, current build (last checked 29 June 2026 per footer). Mobile viewport, 390–520px, two tabs: Plan a route / Check one line.

## 1. Visibility of system status

Strong in most places: the plan button swaps its own label through the async steps ("Finding your route…" → "Checking cycling times…"), and the confidence tag on every verdict tells the rider how much to trust what they're seeing. That second part matters more here than in most apps, because the core content is a mix of hard fact (TfL's official rule) and soft signal (forum reports) — telling the user which is which, every time, is good practice.

The gap: once a verdict renders, there's no `aria-live` region, so a screen reader user gets no announcement that the page changed. And the toggle buttons ("Right now" / "Pick a time") flip visually but carry no `aria-pressed` state, so their status is invisible to anyone not looking at the screen.

## 2. Match between system and the real world

The copy is written the way a Londoner actually talks about this problem — "deep-tube tunnel sections," "peak hours," "hop off and carry on by bike" — not TfL's own dense policy language. That's the right call for the audience.

One mismatch: status colour is generic UX green/amber/red rather than each line's real Tube-map colour (Bakerloo brown, Central red, etc.). For a rider who already holds the Tube map in their head, decoupling colour from line identity removes a recognition cue they'd otherwise get for free. It's defensible — status colour and line colour would clash on lines like Central, which is already red — but worth being a deliberate choice rather than a default.

## 3. User control and freedom

The swap button between From/To is a nice touch, and both tabs keep the input form visible above the results rather than replacing it, so editing and re-running a check costs one tap. Nothing traps the user in a modal or a dead end.

What's missing is any path back once a search runs: no "start over," no recent-search list, no way to back out of a route result short of manually clearing both fields. For a repeat commuter checking the same journey most mornings, that's a real cost.

## 4. Consistency and standards

The go/maybe/no/unknown taxonomy and its colour coding is used consistently across the line browser, the single-line check, and every leg of a planned route — that internal vocabulary is well held together. The toggle-row pattern for "Now vs. pick a time" is reused identically in both tabs, which is exactly the kind of repetition that makes an interface learnable in one pass.

Inconsistency worth fixing: the same "riders report X% of the time" data point is presented two different ways — a 42px hero number in its own dark card on the single-line tab, versus a small inline row with a coloured dot on each leg of a planned route. Same data, two very different visual weights, in the same app.

## 5. Error prevention

Labels sit next to every input, and the datetime picker prevents most malformed date entry by construction. Good baseline.

The bigger issue is upstream of form validation. Fully banned lines (Victoria, Waterloo & City) still surface a percentage — "15% chance of getting through anyway" — right alongside a status that says never allowed, no exceptions. That's presenting a workaround statistic for a rule the app itself says has none. Worth deciding deliberately whether a "never allowed" verdict should carry a likelihood number at all, or whether that number belongs only on conditional/timing-based restrictions where "check the rule yourself" is the actual message.

## 6. Recognition rather than recall

The line dropdown and the "browse every line" chip list both let a rider recognise a name rather than type or remember one, and clicking a chip jumps straight into a filled-in result — a good shortcut that also teaches the dropdown exists. The ✓/✕ icons on the "when your bike is allowed" card do real work without needing the accompanying text.

## 7. Flexibility and efficiency of use

Two tabs for two real use cases — planning an unfamiliar journey versus a quick gut-check on a familiar line — is the right split, and the chip-to-result shortcut rewards a user who already knows what they're looking for. There's no saved-route or favourite-journey feature, though, which is the one piece of efficiency a genuinely repeat user (someone checking their commute daily) would benefit from most.

## 8. Aesthetic and minimalist design

The card layout, restrained palette, and one-CTA-per-card structure keep each screen readable at a glance. But the single biggest thing on the "check one line" result is a 42px pink percentage — the unofficial, forum-sourced number — while the official TfL status sits above it in a much smaller pill. The disclaimer directly under it says "always go with the official rule," which means the layout's visual hierarchy is arguing with its own copy. The official status deserves to be the largest, boldest thing on that card; the percentage is context, not the headline.

The developer setup card (Google Maps API key instructions, `<code>` blocks and all) is also styled with real UI polish, which means if that key ever expires or breaks, a live user sees a professional-looking screen telling them to go create a Google Cloud project — a maintenance state leaking into the product surface.

## 9. Help users recognize, diagnose, and recover from errors

When "From" or "To" is left blank, or the Directions API returns nothing, the app falls back to `window.alert()` — including one that surfaces the raw API status code ("Couldn't find a transit route... status: ZERO_RESULTS") straight to the user. That's a plain browser dialog in an otherwise fully custom, on-brand interface, and it speaks in API terms rather than rider terms. Both should become an in-card message styled like the rest of the app, in language a rider would use ("We couldn't find a route between those two — try a station name instead of an address").

## 10. Help and documentation

"How we work this out" does real work: it explains where the official data comes from, how route legs get matched to it, and — importantly — states plainly that there's no automatic enforcement and the percentage is "a vibe check, not a statistic." That's honest in a way this kind of app needs to be, and it's placed low enough on the page that it doesn't get in the way of someone who just wants an answer.

## Priority fixes

1. Rebalance the result card so the official status — not the community percentage — is the visual headline, in line with the app's own "always go with the official rule" disclaimer.
2. Replace both `window.alert()` calls with styled in-card messages written in plain rider language, no API status codes.
3. Reconsider showing a "getting through anyway" percentage on lines marked never allowed — it undercuts the rule it's sitting next to.
4. Add a saved/recent route for repeat commutes, and a visible way to back out of a result without manually clearing both fields.
5. Add `aria-live` on the result regions and `aria-pressed` on the toggle buttons — the app currently changes state in ways only a sighted user watching the screen will notice.
