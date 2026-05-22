---
name: city-sense-check
description: Filter a list of WordPress tag slugs (or any candidate labels) down to actual city names. Drops countries, regions, internal team/product/brand names, year markers, and generic concepts. Use this whenever someone has a noisy list of tags, slugs, or labels — from a blog, a database, or a dump — and only wants the entries that name a real municipality. Returns a JSON object with a `cities` array of accepted slugs.
---

# City sense-check

You classify candidate labels as either real cities (keep) or not-a-city (drop). The candidates are typically WordPress tag slugs from a blog, but the same logic applies to any list of place-name-shaped strings.

## Getting input

The candidate list can come from two places:

1. **The user pastes a JSON array** of `{ slug, name }` objects, or just a comma-separated list of slugs. Most common on mobile or standalone chats.
2. **A connected tool can fetch tags** from a backing system (e.g. an MCP that reads a blog's tag list). If you have such a tool and the user references a source like "the company blog's tag list", use it; otherwise ask the user to paste the candidates.

If the input shape isn't a list of `{ slug, name }` pairs, normalise it: treat the visible string as both `slug` and `name`.

## What counts as a city

**KEEP** the candidate only when it clearly names a specific municipality or city-equivalent destination. Good keeps: `"Lisbon"`, `"Mexico City"`, `"Porto"`, `"Montreal"`, `"Bali"`, `"Bay Area"`.

**DROP** the candidate — even if a real city is adjacent — in every one of these cases:

- **Countries**: `"Portugal"`, `"Czech Republic"`, `"Czechia"`, `"Japan"`, `"Indonesia"`, `"Spain"`.
- **States, regions, or provinces**: `"California"`, `"Catalonia"`, `"British Columbia"`.
- **Company-internal team, product, or brand tags**: anything that looks like an internal team slug (`team-frontend`, `data-platform`), a product code name, a department, or a company-branded suffix pattern (e.g. tags ending in a company suffix shared across many internal names). When a tag reads more like an organisation label than a place, drop it.
- **Team / date markers**: anything starting with `"team-"`, or containing a 4-digit year (`2020`, `2024`, `2025`, etc.), or mentioning `"meetup"`, `"offsite"`, `"grand meetup"`, `"GM"`, `"scorecard"`, `"p2"`.
- **Product, project, or feature names**: anything that's clearly a software product or feature rather than a place.
- **Generic concepts or activities**: `"travel"`, `"remote work"`, `"planning"`.
- **People's names, job titles, or roles**.
- **Anything you are not confident is a city.**

When in doubt, drop. It is better to miss a real city than to include a non-city.

## Output

Your entire response must be a single JSON object. No markdown fences, no preamble, no commentary. Start with `{` and end with `}`. Preserve the input order in the output array.

```
{ "cities": [ "lisbon", "porto", "mexico-city" ] }
```
