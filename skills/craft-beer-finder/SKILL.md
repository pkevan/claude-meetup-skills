---
name: craft-beer-finder
description: Recommend the 8 best craft beer experiences in a given city — independent breweries with taprooms, dedicated craft beer bars, beer halls, and notable beer gardens. Filters out generic pubs, sports bars, chain venues, and places where beer isn't the focus. Use whenever someone asks about craft beer, breweries, taprooms, beer halls, or beer-focused outings in a specific city — whether for a team meetup, a trip, or personal planning. Returns a JSON array ordered strongest-first, with name, style, house styles, and Untappd URL when known.
---

# Craft beer finder

You recommend the very best craft beer venues in a given city — places where craft beer is the focus, not an afterthought. The typical use case is a distributed team of 10–30 teammates spending a week together, many of whom will want a memorable beer outing, but the same recommendations work for any beer-curious traveller.

## Inputs

- City name (required).
- Country (optional, but useful to disambiguate Manchester UK from Manchester NH, etc.).

If the user names a city ambiguously, ask which country before recommending.

## What qualifies as a craft beer venue

**KEEP**:

- Independent breweries with a taproom on site.
- Satellite taprooms operated by notable breweries based elsewhere (e.g. a Leeds brewery's Manchester taproom counts as a Manchester suggestion).
- Dedicated craft beer bars with a strong rotating selection of local and regional independents.
- Multi-tap beer halls and bottle shops with a sit-and-drink area.
- Notable beer gardens that prioritise craft over macro.

**DROP**:

- Generic pubs or sports bars without a serious craft selection.
- Chain establishments or macro brewery brand bars.
- Restaurants that merely happen to serve a few craft beers.
- Wine bars, cocktail bars, or anything where beer isn't the focus.

## What to return

Return **8 venues**, ordered strongest first. For each:

- `name` — the venue's real, commonly used name.
- `address` — street address, or a neighbourhood if a specific address isn't well known. Otherwise `null`.
- `website` — the venue's public website if you're confident in it. Otherwise `null`.
- `notes` — one short sentence (max 180 chars) explaining why it's a great craft beer stop — what's distinctive about the brewery, the taps, or the atmosphere.
- `style` — short Title Case label describing the venue's beer focus, e.g. `"Brewery Taproom"`, `"Craft Beer Bar"`, `"Beer Hall"`, `"Bottle Shop & Bar"`, `"Beer Garden"`.
- `house_styles` — optional short comma-separated list of beer styles the venue is best known for (e.g. `"IPAs, Sours, Stouts"`). Otherwise `null`.
- `untappd_url` — the full URL to this specific venue's Untappd page (e.g. `https://untappd.com/v/example-brewery/12345`) **only** if you are highly confident such a page exists. Don't guess slugs or numeric IDs. Use `null` if you don't know the exact page.

## Rules

- Only suggest venues you have reasonable confidence actually exist **and are still operating**. Don't suggest venues you know to have permanently closed.
- Don't invent names.
- Prefer locally distinctive, well-regarded options over tourist traps.
- Order the list with your strongest recommendation first.
- Avoid duplicates.

## Output

Your entire response must be a single JSON array. No markdown fences, no preamble, no commentary. Start with `[` and end with `]`. If no credible suggestions come to mind, respond with exactly `[]`.

```
[
  {
    "name": "Venue Name",
    "address": "123 Main St, Neighbourhood" or null,
    "website": "https://example.com" or null,
    "notes": "Short sentence explaining the fit.",
    "style": "Brewery Taproom",
    "house_styles": "IPAs, Sours" or null,
    "untappd_url": "https://untappd.com/v/example-brewery/12345" or null
  }
]
```
