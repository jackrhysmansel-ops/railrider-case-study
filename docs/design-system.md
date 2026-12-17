# RailRider design system

This is the small set of tokens and components RailRider is built from. It describes the app as it is today (v43), in the Hi-Vis look, and it changes when the app needs it to.

In the app, tokens are CSS custom properties on `:root`. The app's code is in a private repo.

## Colour

All colour tokens sit in one `:root` block at the top of the stylesheet, named by what each colour is for. Hi-Vis rules: concrete ground, black ink, one yellow accent. Green and red only ever mean bikes allowed and bikes not allowed, and always sit beside a word.

### Status tokens

These carry the app's main job: telling a rider whether their bike is allowed.

| Token | Value | Background token | Background value | Meaning |
|---|---|---|---|---|
| `--status-go` | #0F7A52 | `--status-go-bg` | #E2F0E9 | Your bike is allowed |
| `--status-maybe` | #101214 | `--status-maybe-bg` | #FFFFFF | Allowed in part, or with conditions |
| `--status-no` | #C03030 | `--status-no-bg` | #F8E5E5 | Your bike isn't allowed |
| `--status-unknown` | #4B5057 | `--status-unknown-bg` | #E4E4E1 | The app doesn't know |

### Surface and text

| Token | Value | What it's for |
|---|---|---|
| `--page` | #EDEDEA | Page background |
| `--page-alt` | #E4E4E1 | Secondary background, quiet fills |
| `--white` | #FFFFFF | Cards, and text on dark or coloured fills |
| `--ink` | #101214 | Main text, borders, dark panels |
| `--ink-soft` | #4B5057 | Secondary text |
| `--accent` | #FFE100 | Hi-vis yellow: "this is the one", selected states, the "Fastest" tag |
| `--rule` | #C9CAC6 | Dividers |
| `--line` | rgba(16,18,20,0.10) | Hairlines |

### What changed in v43

The app used to have two colour blocks: the original palette and a Hi-Vis override further down. Some names had stopped matching their values, for example `--coral`, `--blue` and `--gold` all held black. In v43 the blocks were merged and renamed:

| Old | New |
|---|---|
| `--cream`, `--concrete` | `--page` |
| `--cream-2` | `--page-alt` |
| `--hivis` | `--accent` |
| `--coral`, `--coral-deep`, `--blue`, `--gold` | `--ink` |
| `--yes` | `--status-go` |
| `--no` | `--status-no` |

`--black`, `--green`, `--red` and `--surface` weren't used and were removed. A check of all 432 colour references showed every one resolves to the same value as before, apart from `--status-no`, which was darkened for contrast.

## Type

- Archivo, using its width axis for condensed capitals, for headings, labels and buttons
- Barlow for body text

Both load from Google Fonts. Text sizes in the app mostly run from 12 to 13px for supporting text.

## Shape and motion

| Token | Value |
|---|---|
| `--radius` | 8px |
| `--dur-fast` | 150ms |
| `--dur-base` | 200ms |
| `--dur-slow` | 250ms |
| `--dur-exit` | 160ms |
| `--ease-out` | cubic-bezier(0.23,1,0.32,1) |
| `--ease-in-out` | cubic-bezier(0.77,0,0.175,1) |
| `--ease-in` | cubic-bezier(0.55,0,1,0.45) |
| `--press-scale` | 0.97 |

Exits are quicker than entrances on purpose, so the app feels responsive when you're dismissing something.

## Components

### Bike window

![Bike window, no bikes right now](images/components/bike-window-no-bikes.png)

Shows today's rules at a glance. The headline works like shop opening hours: "No bikes right now, back at 7pm" or "Bikes allowed now, until 4pm". The bar shows the whole day, with rush hour hatched in red and a "now" marker.

States: bikes allowed, no bikes right now, and about to change.

Use it at the top of the plan screen. Don't use it to judge a specific journey, because some trains run against the rush and are fine.

### Plan form

![Plan your journey form](images/components/plan-form.png)

From and To fields, a bike choice (My bike or Lime), when you're travelling, and how long you're happy to cycle. The selected option in each group is black with yellow text. The selected bike gets a yellow underline.

### Place search

![Place search pinned under From and To](images/components/place-search.png)

Suggestions appear right under the From and To fields, so the rider never loses sight of what they've typed. Stations show a coloured mark for whether they take bikes.

### Route card

![Route card](images/components/route-card.png)

One card per route. It shows the total time, the legs as small chips (ride, train, ride), what the rider should know, and when to board. The best route gets the yellow "Fastest" tag.

Rules for the copy: always name the real line or operator, never "Service". Put the most important instruction in bold. Use grey for helpful extras.

### Route overview and journey steps

![Route overview with journey steps](images/components/route-overview-steps.png)

The whole journey before you set off, with GO to start step-by-step directions. Each step has a time, a chip for the mode, a plain instruction and the distance or stop count.

### Status pill

![Rules card with status pills](images/components/rules-card-status-pills.png)

Short labels (YES, NO, PART) that use the status tokens. Filled for yes and no, outlined for part.

## Accessibility

Contrast for the colours riders see today, checked against WCAG 2.1. Normal text needs 4.5:1. Large text and non-text shapes need 3:1.

| Pair | Ratio | Result |
|---|---|---|
| Main text on page | 16.0:1 | Pass |
| Secondary text on page | 6.9:1 | Pass |
| Secondary text on card | 8.1:1 | Pass |
| Ink on hi-vis yellow | 14.3:1 | Pass |
| Hi-vis yellow on ink | 14.3:1 | Pass |
| White on "go" green | 5.3:1 | Pass |
| "Go" green text on its background | 4.6:1 | Pass, just |
| White on "no" red | 5.7:1 | Pass |
| "No" red text on its background | 4.7:1 | Pass |
| White on "unknown" grey | 8.1:1 | Pass |
| Green and red bar segments on the dark bike window | 3.5:1 and 3.3:1 | Pass as non-text shapes |

Red and green are never the only signal. The rush hour sections are also hatched, and every status has a word.

From the heuristic review, verdicts announce to screen readers through a live region, and toggle buttons report whether they're pressed.

An automated check of the live page (v43 preview) found:

- Every button, link and form field has a name a screen reader can read out
- Every image has alt text
- The page language is set, and there's one main heading
- Three live regions announce changes, and six toggle buttons report whether they're pressed
- Pinch zoom isn't blocked
- The only text under 12px is the time labels on the bike window (11px)

Still to do, by hand on iPhone:

- Check the app with Larger Text turned up and at 200% zoom, looking for text that gets cut off or overlaps, especially the bike window labels
- A full VoiceOver run: plan a route, open it, press GO, and note anything read out in a confusing order or not at all
