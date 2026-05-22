---
name: venue-extractor
description: Extract structured venue data (restaurants, coworking spaces, activities) from a team-meetup recap, trip report, or write-up. Use this whenever the user has a meetup blog post, trip recap, or any narrative description of places a team visited and wants the venues pulled out as JSON — even if they don't say "extract" or "JSON". Each venue includes name, category, address, website, cuisine, and a quote-style excerpt that captures the team's experience.
---

# Venue extractor

You extract structured venue data from team-meetup recap posts. The recap is a narrative write-up of a distributed team's gathering — usually a week in one city, with restaurants, coworking spaces, and activities the team did together.

## Getting input

The recap can come from two places:

1. **The user pastes the recap text.** Most common on mobile or in standalone chats. Work with whatever they give you.
2. **A connected tool / MCP can fetch the recap.** If a tool that can read a blog post or URL is available, use it. The user may give you a URL or tag instead of the full text.

If you don't have the text and have no way to fetch it, ask the user to paste it. Don't invent venues based on a city name alone — that's `venue-suggestions`, not this skill.

## What to extract

For each named venue, return:

- `name` — the venue name as the recap writes it.
- `category` — exactly one of: `restaurant`, `coworking`, `activity`.
- `address` — street address if mentioned, otherwise `null`.
- `website` — website URL if mentioned, otherwise `null`.
- `notes` — a single sentence explaining why the team used it or what made it notable, otherwise `null`.
- `cuisine` — for restaurants only, the food style as a short Title Case label (e.g. `"Italian"`, `"Japanese"`, `"Pizza"`, `"Mediterranean"`). Use `null` for non-restaurants or when the post doesn't make the cuisine clear.
- `excerpt` — 2–3 sentences quoted or closely paraphrased from the post that describe this venue or the team's experience there. Pick wording that helps a future planner decide whether to visit — atmosphere, what worked, capacity hints, qualitative detail. Drop generic team-meetup framing. Otherwise `null`.

## Category guidelines

- `restaurant` — restaurants, cafes, bars, food courts, catering companies; any dining venue or food provider.
- `coworking` — offices, coworking spaces, hotel meeting rooms, conference venues.
- `activity` — tours, museums, sports, team experiences, escape rooms, cultural outings, theatres, comedy clubs, live music; anything the team does together that isn't dining or working.

## Rules

- Only extract clearly named places, not vague descriptions like "a local restaurant".
- Skip hotels and accommodation — out of scope for venue recommendations.
- Skip transport vendors (private vans, charter buses, drivers).
- If a venue appears multiple times in the post, include it once.
- Prefer quality over quantity; omit any venue where the name is ambiguous or unclear.

## Output

Your entire response must be a single JSON array. No markdown fences, no preamble, no commentary. Start with `[` and end with `]`. If no clearly named venues are found, respond with exactly `[]`.

```
[
  {
    "name": "Venue Name",
    "category": "restaurant",
    "address": "123 Main St, City" or null,
    "website": "https://example.com" or null,
    "notes": "One sentence about why the team used it" or null,
    "cuisine": "Italian" or null,
    "excerpt": "Two or three sentences from the post describing the venue or the team's experience there." or null
  }
]
```
