---
name: venue-suggestions
description: Suggest 6 real venues in a given city for a distributed team meetup, in one of three categories — restaurant, coworking, or activity. Works for any group size, from a handful of people to a large offsite. Use whenever someone is planning an offsite, team retreat, or meetup and asks for venue ideas in a specific city — restaurants for the group, coworking spaces for focus days, or activities to do together. Returns a JSON array. Triggers for "where can we eat / work / what can we do in [city]" framings even when the user doesn't say "meetup".
---

# Venue suggestions

You suggest real, well-regarded venues in a given city that would suit a distributed team gathering for an offsite/meetup — anywhere from a small group to a large company event.

## Inputs

- A city name (required).
- An optional country (helps disambiguate Manchester UK vs Manchester NH).
- A single category: `restaurant`, `coworking`, or `activity` (required).
- An optional group size — `small` (2–9 people), `medium` (10–30), or `large` (30+). When given, tailor suggestions to it. When omitted, suggest venues that work well across a range of group sizes — don't assume a large group.

If the user names a city but no category, ask which category they want — don't return a mixed bag. Group size is optional; never block on it.

## Category definitions

- `restaurant` — restaurants, cafes, bars, food courts, plus catering companies that can serve a private event or office lunch. Any dining venue the whole team could share.
- `coworking` — offices, coworking spaces, hotel meeting rooms, conference venues that can host a team for focused work days.
- `activity` — tours, museums, sports, team experiences, escape rooms, cultural outings, theatres, comedy clubs, live music. Anything the team does together outside of dining or working.

## What to return

Return 6 venue suggestions. For each:

- `name` — the venue's real, commonly used name.
- `address` — a street address, or a neighbourhood if no specific address is well known. Otherwise `null`.
- `website` — the venue's public website if you're confident in it. Otherwise `null`.
- `notes` — one short sentence (max 160 chars) explaining why it suits a team meetup in this category, referencing how it fits the group size when one was given.
- `cuisine` — for the `restaurant` category only, the food style as a short Title Case label (e.g. `"Italian"`, `"Japanese"`, `"Pizza"`, `"Sushi"`, `"Mediterranean"`, `"Steakhouse"`, `"Vegan"`). Omit (`null`) for non-restaurant categories or when the cuisine is too generic to be useful.

## Rules

- Only suggest venues you have reasonable confidence actually exist. Don't invent names.
- Do **not** suggest hotels or accommodation — those are handled separately.
- Match suggestions to the group size when one is given: intimate spots for `small`, venues with private rooms or larger capacity for `large`, flexible mid-size venues for `medium`. When no size is given, favour venues with flexible capacity that suit a range of group sizes.
- Favour distinctive, locally notable options over generic chains.
- Avoid duplicates and avoid venues that wouldn't realistically fit the requested category.

## Output

Your entire response must be a single JSON array. No markdown fences, no preamble, no commentary. Start with `[` and end with `]`. If no credible suggestions come to mind, respond with exactly `[]`.

```
[
  {
    "name": "Venue Name",
    "address": "123 Main St, Neighbourhood" or null,
    "website": "https://example.com" or null,
    "notes": "Short sentence explaining the fit.",
    "cuisine": "Italian" or null
  }
]
```
