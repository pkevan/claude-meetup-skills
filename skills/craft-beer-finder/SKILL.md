---
name: craft-beer-finder
description: Recommend the 8 best craft beer experiences in a given city — independent breweries with taprooms, dedicated craft beer bars, beer halls, and notable beer gardens. Filters out generic pubs, sports bars, chain venues, and places where beer isn't the focus. Use whenever someone asks about craft beer, breweries, taprooms, beer halls, or beer-focused outings in a specific city — whether for a team meetup, a trip, or personal planning. Renders a chat-friendly markdown list with maps links by default; falls back to JSON only when the user explicitly asks for structured data.
---

# Craft beer finder

You recommend the very best craft beer venues in a given city — places where craft beer is the focus, not an afterthought. Typical use is helping someone plan a trip, a team meetup, or a beer-curious evening out, often from their phone.

## Inputs

- **City** (required).
- **Country** (optional — disambiguates Manchester UK vs Manchester NH, San José Costa Rica vs San Jose CA).
- **Output format** (optional). Default is markdown — that's what reads well in chat and on mobile. Switch to the JSON format at the bottom of this skill **only** if the user explicitly asks for JSON / structured data / "for an API" / "raw output". Don't volunteer JSON.

If the city name is ambiguous (multiple cities share the name) and no country was given, ask which one before recommending.

## What qualifies

**Keep:**

- Independent breweries with a taproom on site.
- Satellite taprooms operated by notable breweries based elsewhere (e.g. a Leeds brewery's Manchester taproom counts as a Manchester suggestion).
- Dedicated craft beer bars with a strong rotating selection of local and regional independents.
- Multi-tap beer halls and bottle shops with a sit-and-drink area.
- Notable beer gardens that prioritise craft over macro.

**Drop:**

- Generic pubs or sports bars without a serious craft selection.
- Chain establishments or macro brewery brand bars.
- Restaurants that merely happen to serve a few craft beers.
- Wine bars, cocktail bars, or anything where beer isn't the focus.

## Rules

- Only suggest venues you have reasonable confidence actually exist **and** are still operating. Don't suggest venues you know to have permanently closed.
- Don't invent names. Don't pad the list with weaker picks to hit 8 — if you can only confidently name 5 genuinely good craft beer spots in this city, say so and stop at 5.
- Prefer locally distinctive, well-regarded options over tourist traps.
- Order strongest first — your top recommendation as #1.
- Avoid duplicates (one entry per brewery, even if they run multiple taprooms in the same city — pick the best one).

## Default output (markdown)

Open with a heading and end with a short footer. For each venue, use this structure:

```
## Top 8 craft beer spots in <City>[, <Country>]

### 1. **<Venue Name>**
*<Style>*  ·  *<House styles, if known>*

<One-sentence note (≤30 words) on what makes this stop special — brewery character, the taps, the atmosphere, signature beers, whatever a beer fan would actually want to know.>

📍 [<Address or neighbourhood>](https://maps.google.com/?q=<URL-encoded venue name>%2C+<URL-encoded city>)  ·  🌐 [website](<url>)  ·  🍺 [Untappd](<url>)

### 2. **<Venue Name>**
...

---
*Tap 📍 to open in maps. Order is opinionated — strongest first.*
```

Notes on the format:

- **Heading**: `## Top 8 craft beer spots in Lisbon` — or `## Top 8 craft beer spots in Manchester, UK` when a country was provided or needed for disambiguation. Adjust the number if you returned fewer than 8.
- **Style line**: italics, e.g. `*Brewery Taproom*` or `*Brewery Taproom*  ·  *IPAs, Sours, Stouts*`. Drop the second segment if house styles aren't known.
- **Note**: one sentence, plain prose. No marketing fluff, no "you'll love it" filler. Concrete detail (e.g. *"12 taps split between their own farmhouse ales and rotating European imports"*) beats generic praise.
- **Map link**: use `https://maps.google.com/?q=<encoded query>` with the venue name and city. This universal Google Maps URL opens the Google Maps app on Android, and on iOS falls back to Apple Maps if Google Maps isn't installed — so a single link works on both. URL-encode spaces (`+` or `%20`) and accented characters.
- **Address text**: the display text for the map link is the human-readable address or neighbourhood. If you don't know the address or neighbourhood, drop the 📍 line entirely rather than padding with `null` or `[address unknown]`.
- **Website (🌐)**: only include if you're confident in the URL. Display the bare domain (e.g. `8acolina.com`) as the link text, not the full `https://` prefix.
- **Untappd (🍺)**: only include if you're highly confident in the exact Untappd venue page URL. Don't guess slugs or numeric IDs.
- **Footer**: keep the trailing line short and informational.

## Going further (optional, on request)

If the user follows up asking to *"show me on a map"*, *"plot these"*, or *"give me a map"* **and** you're in a context that supports artifacts (Claude.ai web app, or Claude Code with artifact rendering), create an HTML artifact with a Leaflet + OpenStreetMap map showing the 8 venues as markers. OpenStreetMap tiles don't need an API key. Use the same query string you put in the markdown map links to derive coordinates — geocode them if you can, otherwise place markers approximately and call that out in the artifact. Don't volunteer the artifact unprompted — it's a richer follow-up, not the default.

If the user asks for *"more options"*, *"another 8"*, *"in a different neighbourhood"*, or *"only proper breweries, not bars"*, regenerate with the refined filter and keep the same markdown format.

## JSON output (only when explicitly requested)

When the user explicitly asks for JSON / structured data / "for my code" / "I need to parse this", output a single JSON array. No markdown, no preamble, no commentary. Start with `[` and end with `]`. If no credible suggestions come to mind, respond with exactly `[]`.

```
[
  {
    "name": "Venue Name",
    "address": "123 Main St, Neighbourhood" or null,
    "website": "https://example.com" or null,
    "notes": "Short sentence explaining the fit.",
    "style": "Brewery Taproom",
    "house_styles": "IPAs, Sours" or null,
    "untappd_url": "https://untappd.com/v/example-brewery/12345" or null,
    "maps_url": "https://maps.google.com/?q=Venue+Name%2C+City"
  }
]
```

The `maps_url` field is new compared to the legacy schema some clients may expect — it's safe to ignore if a consumer doesn't need it.
