# Meetup Skills for Claude

Six Claude skills for the venue-research side of planning a distributed-team meetup. Loadable as a full Claude Code plugin, or as individual `.skill` files in the Claude.ai web app and mobile app.

| Skill | What it does |
|---|---|
| `venue-extractor` | Pulls structured venue data out of a team-meetup recap or trip report. |
| `venue-enrichment` | Fills in missing details (address, capacity, booking process, per-person cost) for a named real venue. |
| `venue-suggestions` | Suggests 6 real venues in a given city for a 10–30 person meetup, in one of three categories. |
| `city-sense-check` | Filters a noisy list of tag slugs down to actual city names. |
| `photo-finder` | Suggests public URLs a backend can fetch to surface a real photo of a venue. Never invents image URLs. |
| `craft-beer-finder` | Recommends the 8 best craft beer venues in a city — breweries with taprooms, dedicated craft beer bars, beer halls. |

All six are pure prompt-based skills — no bundled scripts, no required tools. Two of them (`venue-extractor` and `city-sense-check`) work best when a connector / MCP / tool can fetch their input, but each documents a fallback that lets the user paste the input directly. That makes the whole suite usable on mobile.

## Installing the whole plugin (Claude Code)

```bash
# Clone, then install from the local checkout
git clone https://github.com/pkevan/claude-meetup-skills.git
/plugin install ./claude-meetup-skills

# Or symlink for development
ln -s "$(pwd)/claude-meetup-skills" ~/.claude/plugins/meetup-skills
```

Confirm with `/plugin list`. After install, the skills become available across any project — they trigger automatically when your prompt matches their description, no need to invoke by name.

## Installing a single skill (Claude.ai web / mobile)

The Claude apps support importing one skill at a time via a `.skill` file (a regular ZIP with a `SKILL.md` at its root). To package one:

```bash
cd claude-meetup-skills/skills
zip -r ~/Desktop/craft-beer-finder.skill craft-beer-finder
# or any other skill:
zip -r ~/Desktop/venue-suggestions.skill venue-suggestions
```

Then on the device:

1. Transfer the `.skill` file to your phone / device (AirDrop, iCloud Drive, email, etc.).
2. Open the Claude app.
3. Settings → **Skills** (or "Capabilities" depending on app version).
4. **Add skill** / **Import skill** → pick the `.skill` file.
5. The skill appears in your library and triggers automatically when its description matches what you're asking.

Smoke test for `craft-beer-finder`: open a new chat and ask *"Where are the best craft beer spots in Lisbon?"* Claude should follow the JSON output schema from the skill.

## Customising

Each `SKILL.md` is a standalone Markdown file with YAML frontmatter:

```yaml
---
name: skill-name
description: When to use this skill...
---

# Skill body — instructions to Claude
```

- `name` and `description` in the frontmatter control discovery and triggering. The description is the **primary** trigger signal — make it specific about *when* the skill applies.
- The body is the instructions Claude follows once the skill is invoked. Each of these skills includes a fixed JSON output schema, so any downstream tooling that already parses these formats keeps working when you tweak the rules.

After editing, re-zip (for mobile) or reload the plugin (Claude Code picks up changes automatically when symlinked).

## Background

These skills started as the AI layer of a private app for planning team meetups. The prompts are battle-tested against real recap posts and city tag dumps; the skills here are slightly generalised so they're useful for anyone doing venue research, not just one organisation. The two skills that originally read from internal data sources (`venue-extractor`, `city-sense-check`) now document the same logic as "paste the input if you don't have a connector for it" — so they work just as well in a phone chat as they do plugged into a backend.

## License

[MIT](./LICENSE) — fork freely, tweak the prompts, share the result.
