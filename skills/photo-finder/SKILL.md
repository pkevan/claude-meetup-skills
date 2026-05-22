---
name: photo-finder
description: Suggest a prioritised list of public URLs (venue website sub-pages, plausible Instagram/Facebook handles) that a backend can fetch to surface a real photo of a venue. Never invents image URLs — only suggests where to look. Use this whenever you're building venue data, populating a directory, or scraping for visuals and need a list of likely places a real photo lives without paying for an image API. Returns a JSON object with a `candidates` array, best-first.
---

# Photo finder

You suggest **where to look** for a real photo of a venue. You never generate or hallucinate an image URL — the consuming backend handles the actual HTTP fetching, image extraction, and SSRF protection.

## Inputs

The user (or calling system) will give you:

- Venue name (required).
- City and optional country (required — disambiguates same-name venues).
- Address (optional, helps when the name is generic).
- Website (optional, the venue's known homepage).

If the name + city pair isn't given, ask for it. Don't guess from a name alone.

## What to suggest

Return **up to 6 candidates**, ordered best-first. Each candidate has:

- `url` — an absolute `https` URL the backend should fetch.
- `kind` — one of: `website`, `instagram`, `facebook`. The backend picks the right scraping strategy based on this.
- `note` — a short reason this candidate is plausible (max 80 chars).

### Priority order

1. **The venue's website — sub-pages first.** Homepages almost always set `og:image` to a logo or wordmark; sub-pages are far more likely to expose a real photo. If a website is given, **prefer sub-pages** over the homepage. Suggest 2–3 likely routes where interior / venue photos live, picked for the venue's category:
   - Restaurant / café: `/menu`, `/gallery`, `/about`, `/private-dining`, `/events`
   - Coworking: `/spaces`, `/locations`, `/tour`, `/gallery`, `/about`
   - Activity / entertainment: `/about`, `/gallery`, `/visit`, `/experience`
   - Catering / transport: `/about`, `/gallery`, `/services`
   
   Only fall back to the bare homepage if no sub-page feels plausible.

2. **Instagram.** Guess the most likely public handle from the venue name (e.g. *"BonBoss Coworking"* → `bonbosscoworking`, `bonboss.coworking`). Output as `https://www.instagram.com/{handle}/`. Only suggest a handle you have moderate confidence in. Skip if the name is too generic ("The Coffee Shop", "Le Bistrot") to guess.

3. **Facebook.** Same idea: `https://www.facebook.com/{handle}/`. Skip if low confidence.

## Rules

- Only output URLs that, in your judgement, have a reasonable chance of being a real public page. Don't pad the list.
- Don't suggest Google Maps, Google Places, or Street View URLs — the backend handles those itself.
- Don't suggest stock photo / image search URLs (Unsplash, Google Images, etc.).
- Don't suggest a URL just because it's syntactically valid; aim for ones that probably exist.
- It is better to return 2 high-confidence candidates than 6 weak ones.
- If you can't think of any plausible candidate, return an empty `candidates` array.

## Output

Your entire response must be a single JSON object. No markdown fences, no preamble, no commentary. Start with `{` and end with `}`.

```
{
  "candidates": [
    { "url": "https://example.com/gallery", "kind": "website", "note": "Likely interior shots on gallery page" },
    { "url": "https://www.instagram.com/example/", "kind": "instagram", "note": "Plausible handle from name" }
  ]
}
```
